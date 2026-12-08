<template>
  <section class="analytics-page">
    <v-progress-linear v-if="loading" color="#d1283a" indeterminate />

    <article class="panel trend-panel">
      <h2>Orders &amp; Customers Trend</h2>

      <div class="chart-area">
        <div class="y-axis">
          <span v-for="tick in trendTicks" :key="tick">{{ tick }}</span>
        </div>

        <div class="bars">
          <div v-for="item in monthly" :key="item.key" class="bar-set">
            <div class="bars-inner">
              <i
                class="orders"
                :title="`${item.orders} orders`"
                :style="{ height: (item.orders / trendMax) * 100 + '%' }"
              />
              <i
                class="customers"
                :title="`${item.customers} new customers`"
                :style="{ height: (item.customers / trendMax) * 100 + '%' }"
              />
            </div>
            <span>{{ item.month }}</span>
          </div>
        </div>
      </div>

      <div class="legend">
        <span><i /> Orders</span>
        <span><i /> New Customers</span>
      </div>
    </article>

    <div class="bottom-grid">
      <article class="panel category-panel">
        <h2>Units Sold by Category</h2>

        <p v-if="!loading && categoryData.length === 0" class="empty-note">
          No delivered orders yet.
        </p>

        <div class="horizontal-chart">
          <div v-for="(item, index) in categoryData" :key="item.name" class="category-row">
            <span>{{ item.name }}</span>
            <div>
              <i
                :title="`${item.value} units`"
                :style="{ width: (item.value / categoryMax) * 100 + '%', background: categoryColor(index) }"
              />
            </div>
          </div>
        </div>

        <div class="axis">
          <span v-for="tick in categoryTicks" :key="tick">{{ tick }}</span>
        </div>
      </article>

      <article class="panel summary">
        <h2>Monthly Summary</h2>
        <p class="period">{{ summaryPeriod }}</p>

        <div v-for="item in summary" :key="item.label" :class="item.color">
          <span>{{ item.label }}</span>
          <strong>{{ item.value }}</strong>
        </div>
      </article>
    </div>

    <article class="panel forecast-panel">
      <div class="forecast-head">
        <div>
          <h2>Income Forecast</h2>
          <p class="period">Prediction for {{ nextMonthLabel }} and the months after, based on delivered orders</p>
        </div>
        <span :class="['forecast-badge', forecastLevel]">{{ forecastBadge }}</span>
      </div>

      <div class="forecast-grid">
        <div class="forecast-main">
          <span>Predicted income for {{ nextMonthLabel }}</span>
          <strong>{{ forecast ? formatCurrency(forecast.value) : 'Not enough data yet' }}</strong>
          <small v-if="forecast">
            Likely between {{ formatCurrency(forecast.low) }} and {{ formatCurrency(forecast.high) }}
          </small>
          <small v-else>Needs at least 1 finished month with delivered orders.</small>

          <ul v-if="forecastMonths.length > 1" class="forecast-list">
            <li v-for="point in forecastMonths.slice(1)" :key="point.label">
              <span>{{ point.label }}</span>
              <b>{{ formatCurrency(point.value) }}</b>
            </li>
          </ul>
        </div>

        <div class="forecast-progress">
          <span>Data collected</span>
          <strong>{{ monthsOfData }} of {{ MIN_GOOD }} months</strong>
          <div class="progress-track"><i :style="{ width: progressPercent + '%' }" /></div>
          <small>{{ progressNote }}</small>
        </div>
      </div>

      <div class="chat">
        <p class="chat-title">Ask the assistant</p>

        <div ref="chatBox" class="chat-messages">
          <div v-for="(message, index) in chatMessages" :key="index" :class="['chat-bubble', message.role, { failed: message.error }]">
            {{ message.text }}
          </div>
          <div v-if="chatLoading" class="chat-bubble bot typing">Thinking...</div>
        </div>

        <div class="chat-chips">
          <button
            v-for="question in QUESTIONS"
            :key="question.id"
            type="button"
            :disabled="chatLoading"
            @click="ask(question)"
          >
            {{ question.label }}
          </button>
        </div>

        <div class="chat-input-row">
          <input
            v-model="chatInput"
            type="text"
            maxlength="500"
            placeholder="Ask about your sales, orders, products or forecast..."
            aria-label="Message to the assistant"
            :disabled="chatLoading"
            @keydown.enter.prevent="submitChat"
          />
          <button type="button" :disabled="chatLoading || !chatInput.trim()" @click="submitChat">
            <v-icon icon="mdi-send" size="20" />
            Send
          </button>
        </div>
      </div>
    </article>
  </section>
</template>

<script setup lang="ts">
import { computed, nextTick, onMounted, ref } from 'vue'
import { supabase } from '@/lib/supabaseClient'

type OrderRow = {
  id: string
  total: number | string | null
  status: string | null
  items: unknown
  date_created: string | null
  user_id: string | null
}

type ProductRow = {
  name: string
  product_type: string | null
  category: string | null
  size: string | null
}

type OrderItem = { name: string; quantity: number }

type MonthPoint = { key: string; month: string; orders: number; customers: number }

const emit = defineEmits<{ notice: [message: string] }>()

const MONTHS_SHOWN = 12

// Shades of the site's red, from darkest to lightest
const CATEGORY_COLORS = ['#8f1a28', '#b3202f', '#d1283a', '#e5505e', '#f07c87', '#f7a8b0']

function categoryColor(index: number) {
  return CATEGORY_COLORS[index % CATEGORY_COLORS.length]
}

type RevenueMonth = { key: string; label: string; revenue: number }
type ForecastPoint = { label: string; value: number; low: number; high: number }
type ChatMessage = { role: 'user' | 'bot'; text: string; error?: boolean }

// A prediction is made from even 1 finished month (rough, wide range).
// From 6 months the trend line is used as well.
const MIN_ROUGH = 1
const MIN_GOOD = 6
const FORECAST_AHEAD = 3

// Name of the Supabase Edge Function that talks to Groq (the API key stays on the server)
const CHAT_FUNCTION = 'groq-forecast'
const MAX_HISTORY = 10

const QUESTIONS = [
  { id: 'next', label: "Predict next month's income" },
  { id: 'next3', label: 'Predict the next 3 months' },
  { id: 'trend', label: 'Is my income going up or down?' },
  { id: 'best', label: 'Which month earned the most?' },
  { id: 'how', label: 'How does this work?' },
]

const loading = ref(false)
const revenueHistory = ref<RevenueMonth[]>([])
const monthToDate = ref(0)
const chatBox = ref<HTMLElement | null>(null)
const chatInput = ref('')
const chatLoading = ref(false)
const chatMessages = ref<ChatMessage[]>([
  {
    role: 'bot',
    text: "Hi! I can predict your income and answer questions about your sales, orders, customers and products. Pick a question below or type your own.",
  },
])
const monthly = ref<MonthPoint[]>([])
const categoryData = ref<{ name: string; value: number }[]>([])
const summary = ref<{ label: string; value: string; color: string }[]>([])
const summaryPeriod = ref('')

/* ---------- helpers ---------- */

function monthKey(date: Date) {
  return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}`
}

function monthLabel(date: Date) {
  return date.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
}

function normalizeText(value: string | null | undefined) {
  return (value || '').trim().replace(/\s+/g, ' ').toLowerCase()
}

function formatCurrency(value: number) {
  return `₱${value.toLocaleString(undefined, {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  })}`
}

// Same label the storefront saves in orders.items, e.g. "Tikboy Longganisa [Regular, Big]"
function productOrderLabel(product: ProductRow) {
  const variant = [product.category, product.size]
    .map((part) => (part || '').trim())
    .filter(Boolean)
    .join(', ')

  return variant ? `${product.name} [${variant}]` : product.name
}

function parseItems(raw: unknown): OrderItem[] {
  let list: unknown = raw

  if (typeof list === 'string') {
    try {
      list = JSON.parse(list)
    } catch {
      list = []
    }
  }

  if (!Array.isArray(list)) return []

  return list.map((entry) => {
    const item = (entry ?? {}) as Record<string, unknown>
    return {
      name: String(item.product_name ?? item.name ?? 'Unknown product'),
      quantity: Number(item.quantity) || 1,
    }
  })
}

// Rounds the top of a chart axis up to a clean number, split into 4 equal steps
function niceMax(value: number) {
  if (value <= 4) return 4

  const rawStep = value / 4
  const magnitude = 10 ** Math.floor(Math.log10(rawStep))
  const step = [1, 2, 2.5, 5, 10].map((m) => m * magnitude).find((s) => s >= rawStep)!

  return step * 4
}

function axisTicks(max: number, descending: boolean) {
  const ticks = [0, 1, 2, 3, 4].map((n) => Number(((max / 4) * n).toFixed(2)))
  return descending ? ticks.reverse() : ticks
}

/* ---------- chart scales ---------- */

const trendMax = computed(() =>
  niceMax(Math.max(0, ...monthly.value.flatMap((m) => [m.orders, m.customers]))),
)
const trendTicks = computed(() => axisTicks(trendMax.value, true))

const categoryMax = computed(() =>
  niceMax(Math.max(0, ...categoryData.value.map((c) => c.value))),
)
const categoryTicks = computed(() => axisTicks(categoryMax.value, false))

/* ---------- forecast (runs in the browser, free, no outside service) ---------- */

function mean(values: number[]) {
  return values.length ? values.reduce((sum, v) => sum + v, 0) / values.length : 0
}

const monthsOfData = computed(() => revenueHistory.value.length)

const forecastLevel = computed<'none' | 'rough' | 'good'>(() =>
  monthsOfData.value >= MIN_GOOD ? 'good' : monthsOfData.value >= MIN_ROUGH ? 'rough' : 'none',
)

const forecastBadge = computed(
  () => ({ none: 'Collecting data', rough: 'Rough estimate', good: 'Trend-based estimate' })[forecastLevel.value],
)

const progressPercent = computed(() => Math.min(100, Math.round((monthsOfData.value / MIN_GOOD) * 100)))

const progressNote = computed(() => {
  if (forecastLevel.value === 'good') return 'Enough history for a trend. It keeps improving as months are added.'
  if (forecastLevel.value === 'rough') return `Rough guess for now. ${MIN_GOOD - monthsOfData.value} more month(s) for a trend-based one.`
  return 'No finished month with delivered orders yet. The first one counts after this month ends.'
})

const nextMonthLabel = computed(() => {
  const now = new Date()
  return monthLabel(new Date(now.getFullYear(), now.getMonth() + 1, 1))
})

// Predicted income for the next few months, from whatever finished months exist.
// Few months: the recent average with a wide range. 6+ months: trend line blended with the average.
const forecastMonths = computed<ForecastPoint[]>(() => {
  const values = revenueHistory.value.slice(-12).map((month) => month.revenue)
  const n = values.length

  if (n < MIN_ROUGH) return []

  const recentAverage = mean(values.slice(-3))
  let predict = (_ahead: number) => recentAverage
  let spread: number

  if (n >= MIN_GOOD) {
    // Straight line through the past months, blended with the recent average to stay calm
    const xMean = (n - 1) / 2
    const yMean = mean(values)
    let top = 0
    let bottom = 0

    values.forEach((y, i) => {
      top += (i - xMean) * (y - yMean)
      bottom += (i - xMean) ** 2
    })

    const slope = bottom ? top / bottom : 0
    const intercept = yMean - slope * xMean

    predict = (ahead) => Math.max(0, (intercept + slope * (n + ahead) + recentAverage) / 2)
    spread = Math.sqrt(mean(values.map((y, i) => (y - (intercept + slope * i)) ** 2)))
  } else {
    // Little data: keep the range wide (at least 25%, or 50% with a single month)
    const average = mean(values)
    const deviation = Math.sqrt(mean(values.map((v) => (v - average) ** 2)))
    spread = Math.max(deviation, recentAverage * (n === 1 ? 0.5 : 0.25))
  }

  const now = new Date()

  return Array.from({ length: FORECAST_AHEAD }, (_, ahead) => {
    const value = predict(ahead)
    // Further months are less certain, so their range grows
    const width = spread * (1 + 0.15 * ahead)

    return {
      label: monthLabel(new Date(now.getFullYear(), now.getMonth() + 1 + ahead, 1)),
      value,
      low: Math.max(0, value - width),
      high: value + width,
    }
  })
})

const forecast = computed(() => forecastMonths.value[0] ?? null)

function trendAnswer() {
  const values = revenueHistory.value.map((month) => month.revenue)

  if (values.length < 2) return 'I need at least 2 finished months to tell if income is going up or down.'

  const size = values.length >= MIN_GOOD ? 3 : 1
  const recent = mean(values.slice(-size))
  const before = mean(values.slice(-size * 2, -size))
  const window = size === 3 ? 'the last 3 months compared with the 3 before' : 'last month compared with the month before'

  if (!before) return `Income started recently, so there is nothing earlier to compare with yet.`

  const change = ((recent - before) / before) * 100

  return Math.abs(change) < 1
    ? `Income is about the same (${window}).`
    : `Income is going ${change > 0 ? 'up' : 'down'} by about ${Math.abs(change).toFixed(1)}% (${window}).`
}

// Built-in answers. Used as a backup for the quick questions if the AI cannot be reached.
function answerFor(id: string) {
  const months = revenueHistory.value

  if (id === 'next' || id === 'next3') {
    if (!forecast.value) {
      return 'There is no finished month with delivered orders yet, so I have nothing to base a prediction on. The first rough one appears after this month ends.'
    }

    const caution =
      forecastLevel.value === 'rough'
        ? ` This is a rough guess from only ${months.length} month(s) of data, so treat it as a guide and expect it to improve as months are added.`
        : ` This follows the trend of your last ${Math.min(months.length, 12)} months.`

    if (id === 'next3') {
      const lines = forecastMonths.value
        .map((point) => `${point.label}: about ${formatCurrency(point.value)} (${formatCurrency(point.low)} to ${formatCurrency(point.high)})`)
        .join('; ')
      return `${lines}.${caution}`
    }

    const { value, low, high } = forecast.value
    return `For ${nextMonthLabel.value} I expect about ${formatCurrency(value)}, most likely between ${formatCurrency(low)} and ${formatCurrency(high)}.${caution}`
  }

  if (id === 'trend') return trendAnswer()

  if (id === 'best') {
    if (!months.length) return 'No finished month with delivered orders yet.'
    const best = months.reduce((top, month) => (month.revenue > top.revenue ? month : top))
    return `${best.label} earned the most so far: ${formatCurrency(best.revenue)}.`
  }

  return `I add up the money from delivered orders for each finished month (the current month is left out because it isn't complete). With 1 to ${MIN_GOOD - 1} months I use the recent average and give a wide range. With ${MIN_GOOD}+ months I also follow the trend line. Add more months and the guess gets better. Seasons like Christmas need about a year of data.`
}

/* ---------- chat (Groq, through a Supabase Edge Function) ---------- */

const round = (value: number) => Math.round(value * 100) / 100

// The numbers the assistant is allowed to talk about. The forecast itself is still
// calculated above, so the AI explains it and never makes up its own prediction.
function buildChatContext() {
  const now = new Date()

  return {
    today: now.toISOString().slice(0, 10),
    currency: 'PHP',
    forecastNextMonths: forecastMonths.value.map((point) => ({
      month: point.label,
      predictedIncome: round(point.value),
      likelyLow: round(point.low),
      likelyHigh: round(point.high),
    })),
    forecastQuality: forecastLevel.value,
    finishedMonthsOfData: monthsOfData.value,
    monthsNeededForTrendBasedForecast: MIN_GOOD,
    currentMonth: {
      month: monthLabel(now),
      deliveredIncomeSoFar: round(monthToDate.value),
      dayOfMonth: now.getDate(),
      daysInMonth: new Date(now.getFullYear(), now.getMonth() + 1, 0).getDate(),
      finished: false,
    },
    incomeByFinishedMonth: revenueHistory.value
      .slice(-24)
      .map((month) => ({ month: month.label, income: round(month.revenue) })),
    ordersAndNewCustomersByMonth: monthly.value.map((point) => ({
      month: point.month,
      orders: point.orders,
      newCustomers: point.customers,
    })),
    topCategoriesByUnitsSold: categoryData.value,
    currentMonthSummary: summary.value.map((item) => ({ label: item.label, value: item.value })),
  }
}

async function readFunctionError(error: unknown) {
  const response = (error as { context?: Response })?.context

  if (response && typeof response.json === 'function') {
    try {
      const body = await response.json()
      if (body?.error) return String(body.error)
    } catch {
      // fall through to the generic message
    }
  }

  return (error as { message?: string })?.message || 'Could not reach the assistant.'
}

async function scrollChatToEnd() {
  await nextTick()
  if (chatBox.value) chatBox.value.scrollTop = chatBox.value.scrollHeight
}

async function sendToAssistant(text: string, fallbackId?: string) {
  if (chatLoading.value) return

  chatMessages.value.push({ role: 'user', text })
  chatLoading.value = true
  await scrollChatToEnd()

  // Past messages, newest last. The greeting and failed answers are left out.
  const history = chatMessages.value
    .slice(1)
    .filter((message) => !message.error)
    .slice(-MAX_HISTORY)
    .map((message) => ({
      role: message.role === 'user' ? 'user' : 'assistant',
      content: message.text,
    }))

  try {
    const { data, error } = await supabase.functions.invoke(CHAT_FUNCTION, {
      body: { messages: history, context: buildChatContext() },
    })

    if (error) throw error

    const reply = typeof data?.reply === 'string' ? data.reply.trim() : ''
    if (!reply) throw new Error('The assistant sent an empty answer.')

    chatMessages.value.push({ role: 'bot', text: reply })
  } catch (error: unknown) {
    console.error('Assistant failed:', error)
    const reason = await readFunctionError(error)

    if (fallbackId) {
      chatMessages.value.push({
        role: 'bot',
        text: `The AI assistant is not reachable right now (${reason}) Here is the built-in answer instead: ${answerFor(fallbackId)}`,
        error: true,
      })
    } else {
      chatMessages.value.push({
        role: 'bot',
        text: `Sorry, I could not answer that. ${reason}`,
        error: true,
      })
    }
  } finally {
    chatLoading.value = false
    await scrollChatToEnd()
  }
}

function ask(question: { id: string; label: string }) {
  return sendToAssistant(question.label, question.id)
}

function submitChat() {
  const text = chatInput.value.trim()
  if (!text || chatLoading.value) return

  chatInput.value = ''
  return sendToAssistant(text)
}

/* ---------- data ---------- */

async function loadAnalytics() {
  loading.value = true

  try {
    const [ordersResult, productsResult] = await Promise.all([
      supabase
        .from('orders')
        .select('id, total, status, items, date_created, user_id')
        .order('date_created', { ascending: true }),
      supabase.from('products').select('name, product_type, category, size'),
    ])

    if (ordersResult.error) throw ordersResult.error
    if (productsResult.error) throw productsResult.error

    const orders = ((ordersResult.data || []) as OrderRow[]).filter(
      (o) => o.date_created && normalizeText(o.status) !== 'cancelled',
    )
    const products = (productsResult.data || []) as ProductRow[]

    const productByLabel = new Map<string, ProductRow>()
    for (const product of products) {
      productByLabel.set(normalizeText(productOrderLabel(product)), product)
    }

    // Months shown in the trend chart (oldest first, ending with the current month)
    const now = new Date()
    const points: MonthPoint[] = []
    for (let i = MONTHS_SHOWN - 1; i >= 0; i--) {
      const date = new Date(now.getFullYear(), now.getMonth() - i, 1)
      points.push({ key: monthKey(date), month: monthLabel(date), orders: 0, customers: 0 })
    }
    const pointByKey = new Map(points.map((p) => [p.key, p]))

    // Orders per month, and a customer counts as "new" in the month of their first order
    const firstOrderMonth = new Map<string, string>()
    for (const order of orders) {
      const key = monthKey(new Date(order.date_created!))
      const point = pointByKey.get(key)
      if (point) point.orders += 1

      if (order.user_id && !firstOrderMonth.has(order.user_id)) {
        firstOrderMonth.set(order.user_id, key)
      }
    }
    for (const key of firstOrderMonth.values()) {
      const point = pointByKey.get(key)
      if (point) point.customers += 1
    }
    monthly.value = points

    // Units sold by category: delivered orders only, same rule as the Sold column
    const delivered = orders.filter((o) => normalizeText(o.status) === 'delivered')
    const unitsByCategory = new Map<string, number>()
    const unitsByProductThisMonth = new Map<string, number>()
    const currentKey = monthKey(now)

    for (const order of delivered) {
      const inCurrentMonth = monthKey(new Date(order.date_created!)) === currentKey

      for (const item of parseItems(order.items)) {
        const product = productByLabel.get(normalizeText(item.name))
        const baseName = item.name.replace(/\s*\[.*\]\s*$/, '').trim()
        const category = product?.category?.trim() || product?.product_type?.trim() || baseName
        const productName = product?.product_type?.trim() || product?.name || baseName

        unitsByCategory.set(category, (unitsByCategory.get(category) || 0) + item.quantity)

        if (inCurrentMonth) {
          unitsByProductThisMonth.set(
            productName,
            (unitsByProductThisMonth.get(productName) || 0) + item.quantity,
          )
        }
      }
    }

    categoryData.value = Array.from(unitsByCategory, ([name, value]) => ({ name, value }))
      .sort((a, b) => b.value - a.value)
      .slice(0, 6)

    // Money per finished month (delivered orders), starting from the first month with sales
    const revenueByKey = new Map<string, number>()
    for (const order of delivered) {
      const key = monthKey(new Date(order.date_created!))
      revenueByKey.set(key, (revenueByKey.get(key) || 0) + (Number(order.total) || 0))
    }

    const lastFinishedKey = monthKey(new Date(now.getFullYear(), now.getMonth() - 1, 1))
    const firstKey = Array.from(revenueByKey.keys()).filter((key) => (revenueByKey.get(key) || 0) > 0).sort()[0]
    const history: RevenueMonth[] = []

    if (firstKey && firstKey <= lastFinishedKey) {
      const [startYear, startMonth] = firstKey.split('-').map(Number)

      for (let cursor = new Date(startYear, startMonth - 1, 1); monthKey(cursor) <= lastFinishedKey; cursor = new Date(cursor.getFullYear(), cursor.getMonth() + 1, 1)) {
        history.push({ key: monthKey(cursor), label: monthLabel(cursor), revenue: revenueByKey.get(monthKey(cursor)) || 0 })
      }
    }

    revenueHistory.value = history

    // Monthly summary: current month compared with the month before
    const previousKey = monthKey(new Date(now.getFullYear(), now.getMonth() - 1, 1))
    let revenueNow = 0
    let revenuePrevious = 0
    let deliveredNow = 0

    for (const order of delivered) {
      const key = monthKey(new Date(order.date_created!))
      const total = Number(order.total) || 0

      if (key === currentKey) {
        revenueNow += total
        deliveredNow += 1
      } else if (key === previousKey) {
        revenuePrevious += total
      }
    }

    monthToDate.value = revenueNow

    const growth =
      revenuePrevious > 0
        ? `${(((revenueNow - revenuePrevious) / revenuePrevious) * 100).toFixed(2)}%`
        : 'No data last month'

    const topProduct = Array.from(unitsByProductThisMonth).sort((a, b) => b[1] - a[1])[0]

    summaryPeriod.value = `${monthLabel(now)} (delivered orders)`
    summary.value = [
      { label: 'Total Revenue', value: formatCurrency(revenueNow), color: 'revenue' },
      { label: 'Growth Rate', value: growth, color: 'growth' },
      {
        label: 'Top Product',
        value: topProduct ? `${topProduct[0]} (${topProduct[1]} sold)` : 'No sales yet',
        color: 'top-product',
      },
      {
        label: 'Avg. Order Value',
        value: formatCurrency(deliveredNow ? revenueNow / deliveredNow : 0),
        color: 'average',
      },
    ]
  } catch (error: unknown) {
    console.error('Load analytics failed:', error)
    emit('notice', (error as { message?: string })?.message ?? 'Could not load analytics.')
  } finally {
    loading.value = false
  }
}

onMounted(loadAnalytics)
</script>

<style scoped>
  .analytics-page { padding:40px; }.panel { border:1px solid #e0e5ec; border-radius:20px; background:white; box-shadow:0 2px 3px rgba(11,32,62,.04); } h2 { margin:0; color:#071d3d; font-size:25px; font-weight:800; }.trend-panel { padding:34px 30px 36px; }.chart-area { display:flex; height:360px; margin:38px 5px 0 80px; border-left:2px solid #8f9bae; border-bottom:2px solid #8f9bae; background:repeating-linear-gradient(to bottom,transparent 0,transparent 88px,#e8ebef 89px,transparent 90px); }.y-axis { position:relative; left:-52px; display:flex; width:45px; flex-direction:column; justify-content:space-between; padding:0 0 0; color:#68768b; font-size:14px; text-align:right; }.bars { display:flex; flex:1; justify-content:space-around; align-items:stretch; min-width:0; }.bar-set { display:flex; flex:1; flex-direction:column; justify-content:flex-end; align-items:center; min-width:38px; }.bars-inner { display:flex; align-items:flex-end; justify-content:center; gap:5px; height:100%; width:100%; }.bars i { width:min(37%,38px); min-width:11px; border-radius:10px 10px 0 0; }.orders { background:#9f1d2c; }.customers { background:#f26b78; }.bar-set > span { position:relative; top:25px; white-space:nowrap; color:#68768b; font-size:14px; }.legend { display:flex; justify-content:center; gap:24px; margin-top:42px; color:#355173; font-size:17px; font-weight:600; }.legend span { display:flex; align-items:center; gap:5px; }.legend i { width:16px; height:13px; border-radius:4px; background:#9f1d2c; }.legend span:nth-child(2) i { background:#f26b78; }.bottom-grid { display:grid; grid-template-columns:1fr 1fr; gap:29px; margin-top:30px; }.category-panel,.summary { min-height:500px; padding:34px 30px; }.horizontal-chart { margin:38px 7px 0 80px; }.category-row { display:grid; grid-template-columns:80px 1fr; align-items:center; height:81px; }.category-row > span { position:relative; left:-10px; color:#68768b; font-size:14px; text-align:right; }.category-row > div { height:100%; border-left:2px solid #8f9bae; background:repeating-linear-gradient(to right,transparent 0,transparent 140px,#e8ebef 141px,transparent 142px); }.category-row i { display:block; height:65px; margin-top:8px; border-radius:0 11px 11px 0; background:#cf2b3e; }.axis { display:flex; justify-content:space-between; margin:0 8px 0 80px; color:#68768b; font-size:14px; }.summary > div { display:flex; min-height:110px; flex-direction:column; justify-content:center; margin-top:20px; padding:18px 20px; border-radius:17px; }.summary span,.summary strong { display:block; }.summary strong { margin-top:8px; font-size:29px; }.revenue { background:#e2fbe9; color:#008a3e; }.growth { background:#e5f0ff; color:#154fdb; }.top-product { background:#f3e9ff; color:#6d10bb; }.top-product strong { font-size:22px; }.average { background:#fff0da; color:#ce5000; }@media(max-width:1100px){.analytics-page{padding:28px}.bottom-grid{grid-template-columns:1fr}.bar-set:nth-child(2n){display:none}}@media(max-width:540px){.analytics-page{padding:18px 15px}.trend-panel,.category-panel,.summary{padding:25px 18px}.chart-area{height:260px;margin-left:48px}.y-axis{left:-46px}.bar-set:nth-child(3n){display:none}.bar-set > span{font-size:11px}.horizontal-chart,.axis{margin-left:50px}.category-row{grid-template-columns:50px 1fr}.category-row > span{font-size:12px}}

.empty-note { margin: 24px 0 0; color: #68768b; font-size: 15px; }
.period { margin: 6px 0 0; color: #68768b; font-size: 14px; }
.category-row > div { background: linear-gradient(to right, #e8ebef 1px, transparent 1px) 0 0 / 25% 100% repeat-x; border-left: 2px solid #8f9bae; }

.forecast-panel { margin-top:29px; padding:34px 30px; }
.forecast-head { display:flex; align-items:flex-start; justify-content:space-between; gap:16px; }
.forecast-badge { padding:6px 12px; border-radius:999px; background:#f1f3f6; color:#355173; font-size:13px; font-weight:700; white-space:nowrap; }
.forecast-badge.rough { background:#fff7c9; color:#b47b00; }
.forecast-badge.good { background:#d9fae7; color:#009a48; }
.forecast-grid { display:grid; grid-template-columns:1.2fr 1fr; gap:20px; margin-top:24px; }
.forecast-main,.forecast-progress { padding:20px; border-radius:17px; }
.forecast-main { background:#fff1f2; }
.forecast-progress { background:#f6f8fa; }
.forecast-main > span,.forecast-progress > span { display:block; color:#62738d; font-size:13px; font-weight:700; letter-spacing:.04em; text-transform:uppercase; }
.forecast-main strong { display:block; margin-top:8px; color:#d1283a; font-size:32px; }
.forecast-progress strong { display:block; margin-top:8px; color:#071d3d; font-size:22px; }
.forecast-main small,.forecast-progress small { display:block; margin-top:8px; color:#60708a; font-size:13px; }
.forecast-list { display:flex; flex-wrap:wrap; gap:10px; margin:16px 0 0; padding:14px 0 0; border-top:1px solid #f4c3c9; list-style:none; }
.forecast-list li { display:flex; flex-direction:column; gap:2px; min-width:120px; padding:8px 12px; border-radius:11px; background:#fff; }
.forecast-list li span { color:#62738d; font-size:12px; font-weight:600; }
.forecast-list li b { color:#071d3d; font-size:16px; }
.progress-track { height:10px; margin-top:12px; overflow:hidden; border-radius:10px; background:#dfe6ee; }
.progress-track i { display:block; height:100%; border-radius:inherit; background:linear-gradient(90deg,#b3202f,#e5505e); transition:width .3s ease; }
.chat { margin-top:26px; padding-top:22px; border-top:1px solid #e8ecf1; }
.chat-title { margin:0 0 12px; color:#62738d; font-size:13px; font-weight:700; letter-spacing:.04em; text-transform:uppercase; }
.chat-messages { display:flex; flex-direction:column; gap:10px; max-height:320px; overflow-y:auto; padding:4px 2px; scrollbar-width:none; -ms-overflow-style:none; }
.chat-messages::-webkit-scrollbar { display:none; }
.chat-bubble { max-width:82%; padding:11px 15px; border-radius:14px; font-size:15px; line-height:1.5; white-space:pre-wrap; overflow-wrap:anywhere; }
.chat-bubble.bot { align-self:flex-start; border:1px solid #dfe5ec; background:#fff; color:#0a1830; }
.chat-bubble.bot.failed { border-color:#f4c3c9; background:#fff5f6; }
.chat-bubble.bot.typing { color:#62738d; font-style:italic; }
.chat-bubble.user { align-self:flex-end; background:#d42e40; color:#fff; }
.chat-chips { display:flex; flex-wrap:wrap; gap:10px; margin-top:16px; }
.chat-chips button { height:40px; padding:0 16px; border:1px solid #d0d9e4; border-radius:999px; background:#fff; color:#0a1830; font:inherit; font-size:14px; font-weight:600; cursor:pointer; }
.chat-chips button:hover:not(:disabled) { border-color:#d42e40; background:#fff5f6; color:#d42e40; }
.chat-chips button:disabled { opacity:.6; cursor:not-allowed; }
.chat-input-row { display:flex; gap:10px; margin-top:16px; }
.chat-input-row input { flex:1; min-width:0; height:46px; padding:0 16px; border:1px solid #d0d9e4; border-radius:11px; outline:none; background:#fff; color:#0a1830; font:inherit; font-size:15px; }
.chat-input-row input::placeholder { color:#8a96a8; }
.chat-input-row input:focus { border-color:#d42e40; }
.chat-input-row input:disabled { background:#f6f8fa; }
.chat-input-row button { display:flex; align-items:center; gap:8px; height:46px; padding:0 18px; border:0; border-radius:11px; background:#d42e40; color:#fff; font:inherit; font-size:15px; font-weight:700; cursor:pointer; }
.chat-input-row button:hover:not(:disabled) { background:#bd2636; }
.chat-input-row button:disabled { opacity:.6; cursor:not-allowed; }
@media(max-width:860px){ .forecast-grid { grid-template-columns:1fr; } .chat-bubble { max-width:100%; } .forecast-head { flex-direction:column; } }
</style>
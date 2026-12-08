<template>
  <div ref="root" class="assistant-root" @pointerenter="wake" @focusin="wake">
    <Transition name="assistant-pop">
      <section
        v-if="open"
        class="assistant-panel"
        role="dialog"
        aria-label="Tikboy assistant"
        @pointerdown="bumpActivity"
        @keydown="bumpActivity"
      >
        <header class="assistant-header">
          <div>
            <strong>Tikboy Assistant</strong>
            <span>Sales, orders, products and forecasts</span>
          </div>
          <button class="assistant-minimize" type="button" aria-label="Minimize assistant" @click="close">
            <v-icon icon="mdi-chevron-down" size="22" />
          </button>
        </header>

        <v-progress-linear v-if="dataLoading" color="#d42e40" indeterminate height="3" />

        <div ref="chatBox" class="assistant-messages">
          <div
            v-for="(message, index) in messages"
            :key="index"
            :class="['assistant-bubble', message.role, { failed: message.error }]"
          >
            {{ message.text }}
          </div>
          <div v-if="chatLoading" class="assistant-bubble bot typing">Thinking...</div>
        </div>

        <div class="assistant-chips">
          <button
            v-for="question in QUESTIONS"
            :key="question"
            type="button"
            :disabled="chatLoading"
            @click="send(question)"
          >
            {{ question }}
          </button>
        </div>

        <div class="assistant-input">
          <input
            ref="inputBox"
            v-model="chatInput"
            type="text"
            maxlength="500"
            placeholder="Ask about your sales, orders or forecast..."
            aria-label="Message to the assistant"
            :disabled="chatLoading"
            @keydown.enter.prevent="submit"
          />
          <button type="button" aria-label="Send message" :disabled="chatLoading || !chatInput.trim()" @click="submit">
            <v-icon icon="mdi-send" size="20" />
          </button>
        </div>
      </section>
    </Transition>

    <button
      class="assistant-fab"
      :class="{ tucked: tucked && !open }"
      type="button"
      :aria-label="open ? 'Minimize assistant' : 'Open assistant'"
      :aria-expanded="open"
      @click="open ? close() : openChat()"
    >
      <v-icon :icon="open ? 'mdi-chevron-down' : 'mdi-message-text-outline'" size="26" />
    </button>
  </div>
</template>

<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref } from 'vue'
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
type RevenueMonth = { label: string; revenue: number }
type ForecastPoint = { label: string; value: number; low: number; high: number }
type MonthPoint = { key: string; month: string; orders: number; customers: number }
type ChatMessage = { role: 'user' | 'bot'; text: string; error?: boolean }

// Name of the Supabase Edge Function that talks to Groq (the API key stays on the server)
const CHAT_FUNCTION = 'groq-forecast'
const MAX_HISTORY = 10

// A prediction is made from even 1 finished month (rough, wide range).
// From 6 months the trend line is used as well.
const MIN_ROUGH = 1
const MIN_GOOD = 6
const FORECAST_AHEAD = 3

// How the widget gets out of the way
const TUCK_AFTER_MS = 4000 // the red ball slides to the edge after this much idle time
const AUTO_CLOSE_MS = 90000 // the chat window minimizes after this much idle time
const REFRESH_AFTER_MS = 2 * 60 * 1000 // numbers are reloaded when the chat opens after this long

const QUESTIONS = ['Predict the next 3 months', 'Is my income going up or down?', 'What can you do?']

const root = ref<HTMLElement | null>(null)
const chatBox = ref<HTMLElement | null>(null)
const inputBox = ref<HTMLInputElement | null>(null)
const open = ref(false)
const tucked = ref(false)
const chatInput = ref('')
const chatLoading = ref(false)
const dataLoading = ref(false)
const messages = ref<ChatMessage[]>([
  {
    role: 'bot',
    text: 'Hi! I can predict your income and answer questions about your sales, orders, customers and products. Pick a question below or type your own.',
  },
])

const revenueHistory = ref<RevenueMonth[]>([])
const monthToDate = ref(0)
const monthly = ref<MonthPoint[]>([])
const categoryData = ref<{ name: string; value: number }[]>([])
const summary = ref<{ label: string; value: string }[]>([])

let loadedAt = 0
let dataPromise: Promise<void> | null = null
let tuckTimer: ReturnType<typeof setTimeout> | undefined
let closeTimer: ReturnType<typeof setTimeout> | undefined

/* ---------- getting out of the way ---------- */

function scheduleTuck() {
  clearTimeout(tuckTimer)
  if (open.value) return
  tuckTimer = setTimeout(() => {
    tucked.value = true
  }, TUCK_AFTER_MS)
}

// Touching or hovering the ball brings it back out
function wake() {
  tucked.value = false
  scheduleTuck()
}

// Any activity inside the chat window restarts the auto-minimize timer
function bumpActivity() {
  clearTimeout(closeTimer)
  if (!open.value) return

  closeTimer = setTimeout(() => {
    if (chatLoading.value) bumpActivity()
    else close()
  }, AUTO_CLOSE_MS)
}

function openChat() {
  open.value = true
  tucked.value = false
  clearTimeout(tuckTimer)
  bumpActivity()

  if (!loadedAt || Date.now() - loadedAt > REFRESH_AFTER_MS) loadData()

  nextTick(() => {
    scrollToEnd()
    inputBox.value?.focus()
  })
}

// Minimizing keeps the conversation, only the window is hidden
function close() {
  open.value = false
  clearTimeout(closeTimer)
  scheduleTuck()
}

function onOutsidePointer(event: PointerEvent) {
  if (!open.value || !root.value) return
  if (!root.value.contains(event.target as Node)) close()
}

function onKey(event: KeyboardEvent) {
  if (event.key === 'Escape' && open.value) close()
}

onMounted(() => {
  document.addEventListener('pointerdown', onOutsidePointer)
  document.addEventListener('keydown', onKey)
  scheduleTuck()
})

onBeforeUnmount(() => {
  document.removeEventListener('pointerdown', onOutsidePointer)
  document.removeEventListener('keydown', onKey)
  clearTimeout(tuckTimer)
  clearTimeout(closeTimer)
})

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
  return `₱${value.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`
}

const round = (value: number) => Math.round(value * 100) / 100

function mean(values: number[]) {
  return values.length ? values.reduce((sum, v) => sum + v, 0) / values.length : 0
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

/* ---------- the numbers the assistant can talk about ---------- */

function loadData() {
  if (dataPromise) return dataPromise

  dataLoading.value = true

  dataPromise = (async () => {
    try {
      const orderRows: OrderRow[] = []

      for (let from = 0; ; from += 1000) {
        const { data, error } = await supabase
          .from('orders')
          .select('id, total, status, items, date_created, user_id')
          .order('date_created', { ascending: true })
          .range(from, from + 999)

        if (error) throw error

        const page = (data || []) as OrderRow[]
        orderRows.push(...page)
        if (page.length < 1000) break
      }

      const { data: productData, error: productError } = await supabase
        .from('products')
        .select('name, product_type, category, size')

      if (productError) throw productError

      const orders = orderRows.filter((o) => o.date_created && normalizeText(o.status) !== 'cancelled')
      const productByLabel = new Map<string, ProductRow>()
      for (const product of (productData || []) as ProductRow[]) {
        productByLabel.set(normalizeText(productOrderLabel(product)), product)
      }

      // Orders and new customers for the last 12 months
      const now = new Date()
      const points: MonthPoint[] = []
      for (let i = 11; i >= 0; i--) {
        const date = new Date(now.getFullYear(), now.getMonth() - i, 1)
        points.push({ key: monthKey(date), month: monthLabel(date), orders: 0, customers: 0 })
      }
      const pointByKey = new Map(points.map((p) => [p.key, p]))
      const firstOrderMonth = new Map<string, string>()

      for (const order of orders) {
        const key = monthKey(new Date(order.date_created!))
        const point = pointByKey.get(key)
        if (point) point.orders += 1
        if (order.user_id && !firstOrderMonth.has(order.user_id)) firstOrderMonth.set(order.user_id, key)
      }
      for (const key of firstOrderMonth.values()) {
        const point = pointByKey.get(key)
        if (point) point.customers += 1
      }
      monthly.value = points

      // Delivered orders: categories, top product this month, income per month
      const delivered = orders.filter((o) => normalizeText(o.status) === 'delivered')
      const currentKey = monthKey(now)
      const unitsByCategory = new Map<string, number>()
      const unitsByProductThisMonth = new Map<string, number>()

      for (const order of delivered) {
        const inCurrentMonth = monthKey(new Date(order.date_created!)) === currentKey

        for (const item of parseItems(order.items)) {
          const product = productByLabel.get(normalizeText(item.name))
          const baseName = item.name.replace(/\s*\[.*\]\s*$/, '').trim()
          const category = product?.category?.trim() || product?.product_type?.trim() || baseName
          const productName = product?.product_type?.trim() || product?.name || baseName

          unitsByCategory.set(category, (unitsByCategory.get(category) || 0) + item.quantity)
          if (inCurrentMonth) {
            unitsByProductThisMonth.set(productName, (unitsByProductThisMonth.get(productName) || 0) + item.quantity)
          }
        }
      }

      categoryData.value = Array.from(unitsByCategory, ([name, value]) => ({ name, value }))
        .sort((a, b) => b.value - a.value)
        .slice(0, 6)

      const revenueByKey = new Map<string, number>()
      for (const order of delivered) {
        const key = monthKey(new Date(order.date_created!))
        revenueByKey.set(key, (revenueByKey.get(key) || 0) + (Number(order.total) || 0))
      }

      // Finished months only, starting from the first month with sales
      const lastFinishedKey = monthKey(new Date(now.getFullYear(), now.getMonth() - 1, 1))
      const firstKey = Array.from(revenueByKey.keys()).filter((key) => (revenueByKey.get(key) || 0) > 0).sort()[0]
      const history: RevenueMonth[] = []

      if (firstKey && firstKey <= lastFinishedKey) {
        const [startYear, startMonth] = firstKey.split('-').map(Number)

        for (
          let cursor = new Date(startYear, startMonth - 1, 1);
          monthKey(cursor) <= lastFinishedKey;
          cursor = new Date(cursor.getFullYear(), cursor.getMonth() + 1, 1)
        ) {
          history.push({ label: monthLabel(cursor), revenue: revenueByKey.get(monthKey(cursor)) || 0 })
        }
      }
      revenueHistory.value = history

      // This month compared with the month before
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

      const topProduct = Array.from(unitsByProductThisMonth).sort((a, b) => b[1] - a[1])[0]

      summary.value = [
        { label: 'Total Revenue (this month, delivered)', value: formatCurrency(revenueNow) },
        {
          label: 'Growth Rate vs last month',
          value: revenuePrevious > 0 ? `${(((revenueNow - revenuePrevious) / revenuePrevious) * 100).toFixed(2)}%` : 'No data last month',
        },
        { label: 'Top Product this month', value: topProduct ? `${topProduct[0]} (${topProduct[1]} sold)` : 'No sales yet' },
        { label: 'Avg. Order Value this month', value: formatCurrency(deliveredNow ? revenueNow / deliveredNow : 0) },
      ]

      loadedAt = Date.now()
    } catch (error: unknown) {
      console.error('Assistant could not load the numbers:', error)
      messages.value.push({
        role: 'bot',
        text: `I could not load your latest sales data (${(error as { message?: string })?.message ?? 'unknown error'}). My answers may be incomplete.`,
        error: true,
      })
    } finally {
      dataLoading.value = false
      dataPromise = null
    }
  })()

  return dataPromise
}

/* ---------- forecast (same method as the Analytics page) ---------- */

const monthsOfData = computed(() => revenueHistory.value.length)

const forecastLevel = computed<'none' | 'rough' | 'good'>(() =>
  monthsOfData.value >= MIN_GOOD ? 'good' : monthsOfData.value >= MIN_ROUGH ? 'rough' : 'none',
)

const forecastMonths = computed<ForecastPoint[]>(() => {
  const values = revenueHistory.value.slice(-12).map((month) => month.revenue)
  const n = values.length

  if (n < MIN_ROUGH) return []

  const recentAverage = mean(values.slice(-3))
  let predict = (_ahead: number) => recentAverage
  let spread: number

  if (n >= MIN_GOOD) {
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
    const average = mean(values)
    const deviation = Math.sqrt(mean(values.map((v) => (v - average) ** 2)))
    spread = Math.max(deviation, recentAverage * (n === 1 ? 0.5 : 0.25))
  }

  const now = new Date()

  return Array.from({ length: FORECAST_AHEAD }, (_, ahead) => {
    const value = predict(ahead)
    const width = spread * (1 + 0.15 * ahead)

    return {
      label: monthLabel(new Date(now.getFullYear(), now.getMonth() + 1 + ahead, 1)),
      value,
      low: Math.max(0, value - width),
      high: value + width,
    }
  })
})

/* ---------- chat (Groq, through a Supabase Edge Function) ---------- */

// The forecast is calculated here, so the AI explains it and never makes up its own prediction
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
    incomeByFinishedMonth: revenueHistory.value.slice(-24).map((month) => ({ month: month.label, income: round(month.revenue) })),
    ordersAndNewCustomersByMonth: monthly.value.map((point) => ({
      month: point.month,
      orders: point.orders,
      newCustomers: point.customers,
    })),
    topCategoriesByUnitsSold: categoryData.value,
    currentMonthSummary: summary.value,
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

async function scrollToEnd() {
  await nextTick()
  if (chatBox.value) chatBox.value.scrollTop = chatBox.value.scrollHeight
}

async function send(text: string) {
  if (chatLoading.value) return

  bumpActivity()
  messages.value.push({ role: 'user', text })
  chatLoading.value = true
  await scrollToEnd()

  try {
    // Wait for the numbers if they are still loading
    if (dataPromise) await dataPromise
    else if (!loadedAt) await loadData()

    // Past messages, newest last. The greeting and failed answers are left out.
    const history = messages.value
      .slice(1)
      .filter((message) => !message.error)
      .slice(-MAX_HISTORY)
      .map((message) => ({
        role: message.role === 'user' ? 'user' : 'assistant',
        content: message.text,
      }))

    const { data, error } = await supabase.functions.invoke(CHAT_FUNCTION, {
      body: { messages: history, context: buildChatContext() },
    })

    if (error) throw error

    const reply = typeof data?.reply === 'string' ? data.reply.trim() : ''
    if (!reply) throw new Error('The assistant sent an empty answer.')

    messages.value.push({ role: 'bot', text: reply })
  } catch (error: unknown) {
    console.error('Assistant failed:', error)
    messages.value.push({
      role: 'bot',
      text: `Sorry, I could not answer that. ${await readFunctionError(error)}`,
      error: true,
    })
  } finally {
    chatLoading.value = false
    bumpActivity()
    await scrollToEnd()
  }
}

function submit() {
  const text = chatInput.value.trim()
  if (!text || chatLoading.value) return

  chatInput.value = ''
  return send(text)
}
</script>

<style scoped>
.assistant-root { position:fixed; right:20px; bottom:20px; z-index:1900; display:flex; flex-direction:column; align-items:flex-end; gap:12px; }

/* The red ball */
.assistant-fab { display:grid; flex:0 0 auto; width:50px; height:50px; place-items:center; border:0; border-radius:50%; background:#d42e40; box-shadow:0 6px 16px rgba(212,46,64,.4); color:#fff; cursor:pointer; transition:transform .25s ease, opacity .25s ease, background .15s ease; }
.assistant-fab:hover { background:#bd2636; }
.assistant-fab:focus-visible { outline:3px solid #276bcc; outline-offset:3px; }
.assistant-fab.tucked { transform:translateX(30px) scale(.85); opacity:.55; }

/* The chat window */
.assistant-panel { display:flex; flex-direction:column; width:380px; max-width:calc(100vw - 40px); height:min(540px, calc(100vh - 130px)); overflow:hidden; border:1px solid #dfe5ec; border-radius:18px; background:#fff; box-shadow:0 12px 36px rgba(11,32,62,.22); }
.assistant-header { display:flex; flex:0 0 auto; align-items:center; justify-content:space-between; gap:12px; padding:14px 16px; background:#d9323f; color:#fff; }
.assistant-header strong { display:block; font-size:17px; }
.assistant-header span { display:block; margin-top:2px; color:rgba(255,255,255,.88); font-size:12px; }
.assistant-minimize { display:grid; flex:0 0 34px; width:34px; height:34px; place-items:center; border:0; border-radius:50%; background:rgba(255,255,255,.18); color:#fff; cursor:pointer; }
.assistant-minimize:hover { background:rgba(255,255,255,.3); }

.assistant-messages { display:flex; flex:1; flex-direction:column; gap:10px; min-height:0; padding:14px; overflow-y:auto; background:#fafbfc; scrollbar-width:none; -ms-overflow-style:none; }
.assistant-messages::-webkit-scrollbar { display:none; }
.assistant-bubble { max-width:88%; padding:10px 14px; border-radius:14px; font-size:14.5px; line-height:1.5; white-space:pre-wrap; overflow-wrap:anywhere; }
.assistant-bubble.bot { align-self:flex-start; border:1px solid #dfe5ec; background:#fff; color:#0a1830; }
.assistant-bubble.bot.failed { border-color:#f4c3c9; background:#fff5f6; }
.assistant-bubble.bot.typing { color:#62738d; font-style:italic; }
.assistant-bubble.user { align-self:flex-end; background:#d42e40; color:#fff; }

.assistant-chips { display:flex; flex:0 0 auto; flex-wrap:wrap; gap:8px; padding:10px 14px 0; background:#fff; }
.assistant-chips button { height:32px; padding:0 12px; border:1px solid #d0d9e4; border-radius:999px; background:#fff; color:#0a1830; font:inherit; font-size:12.5px; font-weight:600; cursor:pointer; }
.assistant-chips button:hover:not(:disabled) { border-color:#d42e40; background:#fff5f6; color:#d42e40; }
.assistant-chips button:disabled { opacity:.6; cursor:not-allowed; }

.assistant-input { display:flex; flex:0 0 auto; gap:8px; padding:12px 14px 14px; background:#fff; }
.assistant-input input { flex:1; min-width:0; height:42px; padding:0 14px; border:1px solid #d0d9e4; border-radius:11px; outline:none; background:#fff; color:#0a1830; font:inherit; font-size:14.5px; }
.assistant-input input::placeholder { color:#8a96a8; }
.assistant-input input:focus { border-color:#d42e40; }
.assistant-input input:disabled { background:#f6f8fa; }
.assistant-input button { display:grid; flex:0 0 42px; width:42px; height:42px; place-items:center; border:0; border-radius:11px; background:#d42e40; color:#fff; cursor:pointer; }
.assistant-input button:hover:not(:disabled) { background:#bd2636; }
.assistant-input button:disabled { opacity:.6; cursor:not-allowed; }

/* Open and close animation */
.assistant-pop-enter-active,.assistant-pop-leave-active { transition:opacity .2s ease, transform .2s ease; transform-origin:bottom right; }
.assistant-pop-enter-from,.assistant-pop-leave-to { opacity:0; transform:translateY(12px) scale(.96); }

@media (max-width:540px) {
  .assistant-root { right:14px; bottom:14px; }
  .assistant-panel { width:calc(100vw - 28px); max-width:none; }
}

@media (prefers-reduced-motion: reduce) {
  .assistant-fab,.assistant-pop-enter-active,.assistant-pop-leave-active { transition:none; }
}
</style>
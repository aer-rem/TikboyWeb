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
  </section>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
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

const loading = ref(false)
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
</style>
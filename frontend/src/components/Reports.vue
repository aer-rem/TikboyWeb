<template>
  <section class="reports-page">
    <article class="report-controls">
      <div class="tabs"><button v-for="tab in tabs" :key="tab.label" type="button" :class="{ active: activeTab === tab.label }" @click="activeTab = tab.label"><v-icon :icon="tab.icon" /> {{ tab.label }}</button></div>
      <div class="export-row">
        <v-menu v-model="showPeriod" location="bottom start" offset="8" :close-on-content-click="false">
          <template #activator="{ props: menuProps }">
            <button v-bind="menuProps" type="button" class="period-button" aria-label="Report period">
              <v-icon icon="mdi-calendar-blank-outline" />
              {{ periodLabel }}
              <v-icon :icon="showPeriod ? 'mdi-chevron-up' : 'mdi-chevron-down'" size="18" />
            </button>
          </template>

          <div class="filter-menu">
            <p class="filter-label">Period</p>
            <button
              v-for="option in periodOptions"
              :key="option"
              type="button"
              :class="['filter-option', { active: period === option }]"
              @click="choosePeriod(option)"
            >
              {{ option }}
              <v-icon v-if="period === option" icon="mdi-check" size="18" />
            </button>

            <p class="filter-label custom-label">Pick a month</p>
            <button type="button" class="period-field month-trigger" aria-label="Month" @click="showMonths = !showMonths">
              <span>{{ period === 'Month' ? periodLabel : 'Choose a month' }}</span>
              <v-icon :icon="showMonths ? 'mdi-chevron-up' : 'mdi-chevron-down'" size="18" />
            </button>
            <div v-if="showMonths" class="month-list">
              <button
                v-for="month in monthOptions"
                :key="month.value"
                type="button"
                :class="['month-item', { active: period === 'Month' && pickedMonth === month.value }]"
                @click="pickMonth(month.value)"
              >
                {{ month.title }}
              </button>
            </div>

            <p class="filter-label custom-label">Custom range</p>
            <div class="period-dates">
              <label>From<input v-model="draftFrom" class="period-field" type="date" /></label>
              <label>To<input v-model="draftTo" class="period-field" type="date" /></label>
            </div>
            <p class="period-help">Up to 3 years. Months in the range are shown one by one.</p>
            <button type="button" :class="['apply-btn', { active: period === 'Range' }]" @click="applyRange">
              Show this range
            </button>
          </div>
        </v-menu>
        <button class="pdf" type="button" :disabled="!ready || loading" @click="printReport"><v-icon icon="mdi-download" /> Export PDF</button>
        <button type="button" :disabled="!ready || loading" @click="exportCsv"><v-icon icon="mdi-file-document-outline" /> Export CSV</button>
        <button class="refresh" type="button" :disabled="loading" @click="loadReports"><v-icon icon="mdi-refresh" /> Refresh</button>
      </div>
      <p class="report-note">{{ rangeLabel }} · Asia/Manila · Sales: shipped or delivered orders, by order creation date.</p>
    </article>
    <v-progress-linear v-if="loading" color="#dc3042" indeterminate class="load-state" />
    <v-alert v-if="loadError" type="error" variant="tonal" class="load-state">{{ loadError }}</v-alert>
    <v-alert v-if="warning && ready" type="warning" variant="tonal" class="load-state">{{ warning }}</v-alert>
    <template v-if="ready">
      <div class="kpis"><article v-for="kpi in kpis" :key="kpi.label" :class="kpi.color"><span><v-icon :icon="kpi.icon" /></span><strong>{{ kpi.value }}</strong><p>{{ kpi.label }}</p><small>{{ kpi.note }}</small></article></div>
      <template v-if="activeTab === 'Inventory Report'">
        <article class="panel stock-levels"><h2>Stock Levels by Product</h2>
          <div class="stock-bars"><div v-for="product in products" :key="product.id"><i :class="stockClass(product.stock)" :style="{ height: percent(product.stock, maxStock) + '%' }" /><span>{{ product.name }}</span></div></div>
          <div v-if="!products.length" class="empty">No products found.</div>
          <div class="stock-legend"><span><i class="healthy" /> In Stock (≥30)</span><span><i class="low" /> Low Stock (1–29)</span><span><i class="critical" /> Out of Stock (≤0)</span></div>
        </article>
        <article class="panel inventory-summary"><h2>Inventory Summary Report</h2><p class="panel-note">Stock is current. Sales are matched completed-order quantities for the selected period. Sell-through requires opening stock and replenishment history.</p>
          <div class="table-wrap"><table><thead><tr><th>Product</th><th>Category</th><th>Current Stock</th><th>Units Sold</th><th>Sell-Through Rate</th><th>Status</th></tr></thead>
            <tbody><tr v-for="product in products" :key="product.id"><td><strong>{{ product.name }}</strong><small class="variant">{{ product.size }}</small></td><td>{{ product.category || '—' }}</td><td><b>{{ product.stock }}</b></td><td>{{ unitsAvailable ? soldById.get(product.id) || 0 : 'Unavailable' }}</td><td><span class="muted">Not available</span></td><td><em :class="product.stock <= 0 ? 'out-stock' : product.stock < 30 ? 'low-stock' : 'good-stock'">{{ product.stock <= 0 ? 'Out of Stock' : product.stock < 30 ? 'Low Stock' : 'In Stock' }}</em></td></tr><tr v-if="!products.length"><td colspan="6">No products found.</td></tr></tbody>
          </table></div>
        </article>
      </template>
      <template v-else-if="activeTab === 'Customer Report'">
        <v-alert v-if="customerError" type="warning" variant="tonal" class="load-state">{{ customerError }}</v-alert>
        <div class="customer-kpis"><article v-for="item in customerKpis" :key="item.label" :class="item.color"><p>{{ item.label }}</p><strong>{{ item.value }}</strong><small>{{ item.note }}</small></article></div>
        <article class="panel acquisition"><h2>Customer Acquisition Trend</h2><p class="panel-note acquisition-note">New customers per month, counted from each customer's first order in the selected period.</p><div v-if="customerList.length" class="acquisition-chart"><div class="trend-bars"><div v-for="row in monthly" :key="row.key"><i class="t-customers" :style="{ height: percent(row.newCustomers, maxNewCustomers) + '%' }" :title="`${row.newCustomers} new customers`" /><span>{{ row.short }}</span></div></div></div><div v-else class="empty customer-empty">No customers found yet.</div></article>
        <article class="panel segments"><h2>Customer Segments</h2><div class="segment-grid"><div v-for="segment in segmentSummary" :key="segment.name"><span :class="segment.color"><v-icon icon="mdi-account-group-outline" /></span><h3>{{ segment.name }}</h3><strong>{{ segment.count }}</strong><p>{{ segment.rule }}</p></div></div></article>
      </template>
      <template v-else-if="activeTab === 'Product Report'">
        <div class="product-charts">
          <article class="panel product-revenue"><h2>Revenue by Product</h2><div v-for="product in chartProducts" :key="product.key" class="product-bar"><span>{{ product.name }}</span><i :style="{ width: percent(product.revenue, maxProductRevenue) + '%', background: product.color }" :title="money(product.revenue)" /></div><div v-if="!chartProducts.length" class="empty">No completed-order item revenue available.</div><div class="product-axis"><span v-for="fraction in [0, 0.25, 0.5, 1]" :key="fraction">{{ compact(maxProductRevenue * fraction) }}</span></div></article>
          <article class="panel share"><h2>Units Sold Share</h2><div class="donut" :style="{ background: unitsGradient }" /><div class="share-key"><span v-for="product in chartProducts" :key="product.key"><i :style="{ background: product.color }" />{{ product.name }}</span><span v-if="otherUnits > 0"><i :style="{ background: OTHER_COLOR }" />Other products</span></div><p v-if="!unitsAvailable" class="report-note">Known valid quantities only; item data is incomplete.</p></article>
        </div>
        <article class="panel performance"><h2>Product Performance</h2><p class="panel-note">Item revenue = historical unit price × quantity. Delivery charges and order-level discounts may cause differences from order totals.</p><div class="table-wrap"><table><thead><tr><th>#</th><th>Product</th><th>Category</th><th>Units Sold</th><th>Revenue</th><th>Stock</th><th>Revenue Share</th></tr></thead><tbody><tr v-for="product in performance" :key="product.key"><td><b class="rank">{{ product.rank }}</b></td><td><strong>{{ product.name }}</strong></td><td>{{ product.product?.category || '—' }}</td><td>{{ product.sold }}</td><td class="money">{{ money(product.revenue) }}<small v-if="product.missingPrices" class="variant">Partial</small></td><td><em :class="product.product && product.product.stock < 30 ? 'low-stock' : 'good-stock'">{{ product.product?.stock ?? 'Not in inventory' }}</em></td><td><div class="share-value"><div class="mini-track"><i :style="{ width: percent(product.revenue, itemRevenue) + '%' }" /></div><span>{{ itemRevenue && !product.missingPrices ? percent(product.revenue, itemRevenue).toFixed(1) + '%' : '—' }}</span></div></td></tr><tr v-if="!performance.length"><td colspan="7">No valid item quantities in completed orders.</td></tr></tbody></table></div></article>
        <div class="charts"><article class="panel customer-trend"><h2>Orders &amp; Customers Trend</h2><div class="trend-bars"><div v-for="row in monthly" :key="row.key"><div class="trend-pair"><i class="t-orders" :style="{ height: percent(row.orders, maxOrders) + '%' }" :title="`${row.orders} orders`" /><i class="t-customers" :style="{ height: percent(row.newCustomers, maxOrders) + '%' }" :title="`${row.newCustomers} new customers`" /></div><span>{{ row.short }}</span></div></div><div class="legend"><span><i class="l-orders" /> Orders</span><span><i class="l-customers" /> New Customers</span></div></article><article class="panel category"><h2>Units Sold by Category</h2><div v-for="(category, index) in categories" :key="category.name" class="bar"><span>{{ category.name }}</span><i :style="{ width: percent(category.value, maxCategory) + '%', background: shade(index) }" :title="`${category.value} units`" /></div><div class="axis"><span v-for="fraction in [0, .25, .5, .75, 1]" :key="fraction">{{ Math.round(maxCategory * fraction) }}</span></div></article></div>
      </template>
      <template v-else>
        <article class="panel revenue"><header><h2>Revenue Over Time</h2><span><i /> Revenue</span></header>
          <div class="line-chart"><div class="chart-y"><span v-for="fraction in [1, .75, .5, 0]" :key="fraction">{{ compact(maxRevenue * fraction) }}</span></div><svg viewBox="0 0 900 250" preserveAspectRatio="none" role="img" aria-label="Monthly completed-order revenue"><defs><linearGradient id="report-fill" x1="0" x2="0" y1="0" y2="1"><stop stop-color="#dc3042" stop-opacity=".27" /><stop offset="1" stop-color="#dc3042" stop-opacity=".01" /></linearGradient></defs><path :d="areaPath" fill="url(#report-fill)" /><path :d="linePath" fill="none" stroke="#d52d40" stroke-width="4" /><circle v-for="point in coordinates" :key="point.key" :cx="point.x" :cy="point.y" r="4" fill="#d52d40"><title>{{ point.label }}: {{ money(point.revenue) }}</title></circle></svg></div><div class="months"><span v-for="row in monthly" :key="row.key">{{ row.label }}</span></div>
        </article>
        <article class="panel breakdown"><h2>Monthly Breakdown</h2><div class="table-wrap"><table><thead><tr><th>Month</th><th>Revenue</th><th>Orders</th><th>New Customers</th><th>Avg Order Value</th><th>Growth</th></tr></thead><tbody><tr v-for="row in monthly" :key="row.key"><td><strong>{{ row.label }}</strong></td><td class="money">{{ money(row.revenue) }}</td><td>{{ row.orders }}</td><td>{{ row.newCustomers }}</td><td>{{ money(row.completed ? row.revenue / row.completed : 0) }}</td><td :class="row.change !== null && row.change < 0 ? 'down' : 'up'">{{ growthText(row.change) }}</td></tr></tbody></table></div><p class="panel-note">New customers are counted from each customer's first order. Average order value uses shipped/delivered orders only. Growth compares monthly revenue with the previous calendar month.</p></article>
        <div class="charts"><article class="panel category"><h2>Units Sold by Category</h2><div v-for="(category, index) in categories" :key="category.name" class="bar"><span>{{ category.name }}</span><i :style="{ width: percent(category.value, maxCategory) + '%', background: shade(index) }" :title="`${category.value} units`" /></div><div v-if="!categories.length" class="empty">No category sales available.</div><div class="axis"><span v-for="fraction in [0, .25, .5, .75, 1]" :key="fraction">{{ Math.round(maxCategory * fraction) }}</span></div></article><article class="panel customer-trend"><h2>Orders &amp; Customers Trend</h2><div class="trend-bars"><div v-for="row in monthly" :key="row.key"><div class="trend-pair"><i class="t-orders" :style="{ height: percent(row.orders, maxOrders) + '%' }" :title="`${row.orders} orders`" /><i class="t-customers" :style="{ height: percent(row.newCustomers, maxOrders) + '%' }" :title="`${row.newCustomers} new customers`" /></div><span>{{ row.short }}</span></div></div><div class="legend"><span><i class="l-orders" /> Orders</span><span><i class="l-customers" /> New Customers</span></div></article></div>
      </template>
    </template>
  </section>
</template>

<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue'
import { supabase } from '@/lib/supabaseClient'

type Raw = Record<string, unknown>
type Item = { productId: string; name: string; quantity: number | null; price: number | null }
type Order = { id: string; userId: string; total: number | null; status: string; date: string; items: Item[]; validItems: boolean }
type Product = { id: string; name: string; productType: string; category: string; size: string; stock: number; price: number }
type Profile = { id: string; name: string; role: string }
type Sales = { key: string; name: string; sold: number; revenue: number; missingPrices: number; product: Product | null }
const emit = defineEmits<{ notice: [message: string] }>()
const activeTab = ref('Sales Report')
const period = ref('This Year')
const showPeriod = ref(false)
const showMonths = ref(false)
const periodOptions = ['This Year', 'This Month', 'Last Month', 'Last 3 Months', 'Last Year']
const MONTH_NAMES = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December']
// A month picked from the list ("2026-03"), or a custom range (first and last day, "2026-03-05")
const pickedMonth = ref('')
const appliedFrom = ref('')
const appliedTo = ref('')
const draftFrom = ref('')
const draftTo = ref('')
const MAX_RANGE_MONTHS = 36
function choosePeriod(option: string) {
  period.value = option
  pickedMonth.value = ''
  appliedFrom.value = ''
  appliedTo.value = ''
  draftFrom.value = ''
  draftTo.value = ''
  showPeriod.value = false
}
function pickMonth(value: string) {
  showMonths.value = false
  period.value = 'Month'
  pickedMonth.value = value
  appliedFrom.value = ''
  appliedTo.value = ''
  draftFrom.value = ''
  draftTo.value = ''
  showPeriod.value = false
}
function applyRange() {
  const from = draftFrom.value
  const to = draftTo.value
  if (!from || !to) { emit('notice', 'Pick both a From and a To date.'); return }
  if (from > to) { emit('notice', 'The From date must be on or before the To date.'); return }
  const months = (Number(to.slice(0, 4)) - Number(from.slice(0, 4))) * 12 + Number(to.slice(5, 7)) - Number(from.slice(5, 7)) + 1
  if (months > MAX_RANGE_MONTHS) { emit('notice', 'Choose a range of up to 3 years.'); return }
  period.value = 'Range'
  pickedMonth.value = ''
  appliedFrom.value = from
  appliedTo.value = to
  showPeriod.value = false
}
// Opening the menu shows the range that is currently applied
watch(showPeriod, (open) => {
  if (open) { draftFrom.value = appliedFrom.value; draftTo.value = appliedTo.value }
  else showMonths.value = false
})
const tabs = [
  { label: 'Sales Report', icon: 'mdi-currency-usd' },
  { label: 'Product Report', icon: 'mdi-cube-outline' },
  { label: 'Customer Report', icon: 'mdi-account-group-outline' },
  { label: 'Inventory Report', icon: 'mdi-view-grid-outline' },
]
// Same rules as the Users page
const STAFF_ROLES = new Set(['admin', 'owner', 'employee', 'staff', 'manager', 'rider'])
const VIP_MIN_ORDERS = 10
const VIP_MIN_SPENT = 5000
// Shades of the site's red, darkest to lightest
const palette = ['#8f1a28', '#b3202f', '#d1283a', '#e5505e', '#f07c87', '#f7a8b0']
const OTHER_COLOR = '#fbd5d9'
function shade(index: number) { return palette[index % palette.length] || '#d1283a' }
const loading = ref(false)
const ready = ref(false)
const loadError = ref('')
const itemError = ref('')
const orders = ref<Order[]>([])
const profiles = ref<Profile[]>([])
const customerError = ref('')
const products = ref<Product[]>([])
const today = ref(dateKey(new Date().toISOString()))
// Months to pick from: from the first order (at least the last 24 months) up to this month
const monthOptions = computed(() => {
  const nowYear = Number(today.value.slice(0, 4))
  const nowMonth = Number(today.value.slice(5, 7)) - 1
  const dates = orders.value.map(o => o.date).filter(Boolean).sort()
  const first = dates[0] || today.value
  const sinceFirst = (nowYear - Number(first.slice(0, 4))) * 12 + nowMonth - (Number(first.slice(5, 7)) - 1) + 1
  const count = Math.min(120, Math.max(24, sinceFirst))
  return Array.from({ length: count }, (_, i) => {
    const date = new Date(Date.UTC(nowYear, nowMonth - i, 1))
    return { title: `${MONTH_NAMES[date.getUTCMonth()]} ${date.getUTCFullYear()}`, value: `${date.getUTCFullYear()}-${String(date.getUTCMonth() + 1).padStart(2, '0')}` }
  })
})
const periodLabel = computed(() => {
  if (period.value === 'Range') return 'Custom range'
  if (period.value === 'Month') return monthOptions.value.find(m => m.value === pickedMonth.value)?.title || 'Pick a month'
  return period.value
})
function addDays(key: string, days: number) {
  const date = new Date(key + 'T00:00:00Z')
  date.setUTCDate(date.getUTCDate() + days)
  return date.toISOString().slice(0, 10)
}

function num(value: unknown): number | null {
  if (value === null || value === undefined || value === '' || typeof value === 'boolean') return null
  const result = Number(value)
  return Number.isFinite(result) ? result : null
}
function str(value: unknown) { return typeof value === 'string' ? value.trim() : '' }
function id(value: unknown) { return typeof value === 'string' || typeof value === 'number' ? String(value) : '' }
function norm(value: string) { return value.trim().replace(/\s+/g, ' ').toLowerCase() }
function dateKey(value: string) {
  const date = new Date(value)
  if (Number.isNaN(date.getTime())) return ''
  const parts = new Intl.DateTimeFormat('en-US', { timeZone: 'Asia/Manila', year: 'numeric', month: '2-digit', day: '2-digit' }).formatToParts(date)
  const get = (type: string) => parts.find(p => p.type === type)?.value || ''
  return `${get('year')}-${get('month')}-${get('day')}`
}
function monthKey(year: number, month: number) { return new Date(Date.UTC(year, month, 1)).toISOString().slice(0, 10) }
function money(value: number) { return new Intl.NumberFormat('en-PH', { style: 'currency', currency: 'PHP' }).format(value) }
function compact(value: number) { return value >= 1e6 ? `₱${(value / 1e6).toFixed(1)}M` : value >= 1e3 ? `₱${(value / 1e3).toFixed(1)}K` : `₱${value.toFixed(0)}` }
function percent(value: number, max: number) { return max > 0 ? Math.max(0, Math.min(100, value / max * 100)) : 0 }
function stockClass(stock: number) { return stock <= 0 ? 'critical' : stock < 30 ? 'low' : 'healthy' }
function change(current: number, previous: number): number | null { return previous === 0 ? current === 0 ? 0 : null : (current - previous) / Math.abs(previous) * 100 }
function growthText(value: number | null) { return value === null ? 'N/A' : `${value > 0 ? '+' : ''}${value.toFixed(1)}%` }
function completed(order: Order) { return order.status === 'shipped' || order.status === 'delivered' }
const range = computed(() => {
  const thisYear = Number(today.value.slice(0, 4))
  const month = Number(today.value.slice(5, 7)) - 1

  // A custom range can start and end on any day, even in different years
  if (period.value === 'Range' && appliedFrom.value && appliedTo.value) {
    const [fromYear, fromMonth] = appliedFrom.value.split('-').map(Number)
    const [toYear, toMonth] = appliedTo.value.split('-').map(Number)
    const to = addDays(appliedTo.value, 1)
    const days = Math.round((Date.parse(to) - Date.parse(appliedFrom.value)) / 86400000)
    return { year: fromYear, start: fromMonth - 1, length: (toYear - fromYear) * 12 + toMonth - fromMonth + 1, from: appliedFrom.value, to, previous: addDays(appliedFrom.value, -days) }
  }

  let year = thisYear
  let start = 0
  let length = 12
  if (period.value === 'This Month') { start = month; length = 1 }
  else if (period.value === 'Last Month') { start = month - 1; length = 1 }
  else if (period.value === 'Last 3 Months') { start = month - 2; length = 3 }
  else if (period.value === 'Last Year') year = thisYear - 1
  else if (period.value === 'Month' && pickedMonth.value) {
    const [pickedYear, pickedNumber] = pickedMonth.value.split('-').map(Number)
    year = pickedYear
    start = pickedNumber - 1
    length = 1
  }
  return { year, start, length, from: monthKey(year, start), to: monthKey(year, start + length), previous: monthKey(year, start - length) }
})
const rangeLabel = computed(() => {
  const end = new Date(range.value.to + 'T00:00:00Z')
  end.setUTCDate(end.getUTCDate() - 1)
  return `${range.value.from} – ${end.toISOString().slice(0, 10)}`
})
const filteredOrders = computed(() => orders.value.filter(o => o.date >= range.value.from && o.date < range.value.to))
const completedOrders = computed(() => filteredOrders.value.filter(completed))
const revenue = computed(() => completedOrders.value.reduce((sum, o) => sum + (o.total ?? 0), 0))
const priorRevenue = computed(() => orders.value.filter(o => o.date >= range.value.previous && o.date < range.value.from && completed(o)).reduce((sum, o) => sum + (o.total ?? 0), 0))
const unitsAvailable = computed(() => !itemError.value && completedOrders.value.every(o => o.validItems))
const unitsSold = computed(() => completedOrders.value.reduce((sum, o) => sum + o.items.reduce((total, i) => total + (i.quantity ?? 0), 0), 0))
const kpis = computed(() => [
  { label: 'Total Revenue', value: money(revenue.value), note: `${completedOrders.value.length} shipped/delivered orders`, icon: 'mdi-currency-usd', color: 'green' },
  { label: 'Total Orders', value: filteredOrders.value.length.toLocaleString(), note: 'All statuses in selected period', icon: 'mdi-cart-outline', color: 'blue' },
  { label: 'Units Sold', value: unitsAvailable.value ? unitsSold.value.toLocaleString() : 'Unavailable', note: 'Completed-order item quantities', icon: 'mdi-cube-outline', color: 'purple' },
  { label: 'Growth Rate', value: growthText(change(revenue.value, priorRevenue.value)), note: 'vs previous full calendar period', icon: 'mdi-trending-up', color: 'pink' },
])
const customerList = computed(() => {
  const count = new Map<string, number>()
  const spent = new Map<string, number>()
  const first = new Map<string, string>()
  for (const order of orders.value) {
    if (!order.userId || order.status === 'cancelled') continue
    count.set(order.userId, (count.get(order.userId) || 0) + 1)
    if (completed(order)) spent.set(order.userId, (spent.get(order.userId) || 0) + (order.total ?? 0))
    if (order.date && (!first.get(order.userId) || order.date < first.get(order.userId)!)) first.set(order.userId, order.date)
  }
  return profiles.value
    .filter(p => !STAFF_ROLES.has(p.role.toLowerCase()))
    .map(p => {
      const orderCount = count.get(p.id) || 0
      const total = spent.get(p.id) || 0
      const status = orderCount >= VIP_MIN_ORDERS || total >= VIP_MIN_SPENT ? 'VIP' : orderCount === 0 ? 'New' : 'Regular'
      return { ...p, orders: orderCount, spent: total, status, firstOrder: first.get(p.id) || '' }
    })
})
const customersReady = computed(() => !customerError.value)
const customerKpis = computed(() => {
  const total = customerList.value.length
  const vip = customerList.value.filter(c => c.status === 'VIP').length
  const repeat = customerList.value.filter(c => c.orders >= 2).length
  const pct = (value: number) => total ? `${(value / total * 100).toFixed(1)}%` : '0%'
  return [
    { label: 'Total Customers', value: total.toLocaleString(), note: 'Registered customer accounts', color: 'customer-green' },
    { label: 'VIP Customers', value: vip.toLocaleString(), note: `${pct(vip)} of customers`, color: 'customer-purple' },
    { label: 'Retention Rate', value: total ? `${Math.round(repeat / total * 100)}%` : '0%', note: 'Customers with 2+ orders', color: 'customer-blue' },
  ]
})
const segmentSummary = computed(() => [
  { name: 'VIP', color: 'violet', count: customerList.value.filter(c => c.status === 'VIP').length, rule: `${VIP_MIN_ORDERS}+ orders or ${money(VIP_MIN_SPENT)}+ spent` },
  { name: 'Regular', color: 'royal', count: customerList.value.filter(c => c.status === 'Regular').length, rule: 'Has ordered, below the VIP level' },
  { name: 'New', color: 'emerald', count: customerList.value.filter(c => c.status === 'New').length, rule: 'Registered, no orders yet' },
])
const monthly = computed(() => {
  let previous = orders.value.filter(o => o.date.slice(0, 7) === monthKey(range.value.year, range.value.start - 1).slice(0, 7) && completed(o)).reduce((sum, o) => sum + (o.total ?? 0), 0)
  return Array.from({ length: range.value.length }, (_, index) => {
    const key = monthKey(range.value.year, range.value.start + index).slice(0, 7)
    const all = filteredOrders.value.filter(o => o.date.slice(0, 7) === key)
    const done = all.filter(completed)
    const total = done.reduce((sum, o) => sum + (o.total ?? 0), 0)
    const date = new Date(key + '-01T00:00:00Z')
    const row = { key, label: date.toLocaleDateString('en-PH', { month: 'short', year: 'numeric', timeZone: 'UTC' }), short: date.toLocaleDateString('en-PH', { month: 'short', timeZone: 'UTC' }), orders: all.length, newCustomers: customerList.value.filter(c => c.firstOrder.slice(0, 7) === key).length, completed: done.length, revenue: total, change: change(total, previous) }
    previous = total
    return row
  })
})
const maxRevenue = computed(() => Math.max(1, ...monthly.value.map(r => r.revenue)))
const maxOrders = computed(() => Math.max(1, ...monthly.value.map(r => Math.max(r.orders, r.newCustomers))))
const maxNewCustomers = computed(() => Math.max(1, ...monthly.value.map(r => r.newCustomers)))
const maxStock = computed(() => Math.max(1, ...products.value.map(p => p.stock)))
const coordinates = computed(() => monthly.value.map((row, index, rows) => ({ ...row, x: rows.length === 1 ? 450 : index / (rows.length - 1) * 900, y: 245 - row.revenue / maxRevenue.value * 240 })))
const linePath = computed(() => coordinates.value.map((p, index) => `${index ? 'L' : 'M'} ${p.x} ${p.y}`).join(' '))
const areaPath = computed(() => {
  const first = coordinates.value[0]
  const last = coordinates.value[coordinates.value.length - 1]
  return first && last ? `${linePath.value} L ${last.x} 250 L ${first.x} 250 Z` : ''
})
function parseItems(value: unknown) {
  let raw = value
  if (typeof raw === 'string') { try { raw = JSON.parse(raw) } catch { return { items: [] as Item[], valid: false } } }
  if (!Array.isArray(raw)) return { items: [] as Item[], valid: false }
  let valid = raw.length > 0
  const items: Item[] = []
  for (const entry of raw) {
    if (!entry || typeof entry !== 'object') { valid = false; continue }
    const row = entry as Raw
    const qty = num(row.quantity)
    const quantity = qty !== null && Number.isSafeInteger(qty) && qty > 0 ? qty : null
    if (quantity === null) valid = false
    const price = num(row.price)
    items.push({ productId: id(row.product_id), name: str(row.product_name) || 'Unnamed product', quantity, price: price !== null && price >= 0 ? price : null })
  }
  return { items, valid }
}
// Finds the inventory product an order line belongs to. Order lines come in several styles:
// "Tikboy Longganisa: Regular - Big [Regular, Big]", "Tikboy Longganisa [Regular, Big]" and older ones like
// "Tikboy Embutido [Pork · Small]", so the product id, the exact name, the name without the bracket, and the
// variant words inside the bracket are tried in that order. A line that fits several products stays unmatched.
// Older orders spell "longganisa" in other ways
const SPELLING: Record<string, string> = { longanisa: 'longganisa', longaniza: 'longganisa', longganiza: 'longganisa' }
function words(value: string) { return norm(value).split(/[^a-z0-9]+/).filter(Boolean).map(word => SPELLING[word] || word) }
function typeWords(product: Product) { return words(product.productType || product.name.split(':')[0] || '').filter(word => word !== 'tikboy') }
function variantWords(product: Product) { return words([product.category, product.size].filter(Boolean).join(' ')) }
function matchProduct(item: Item) {
  if (item.productId) {
    const byId = products.value.find(p => p.id === item.productId)
    if (byId) return byId
  }
  const key = norm(item.name)
  const base = norm(item.name.replace(/\s*[\[(].*$/, ''))
  const bracket = item.name.match(/[\[(]([^\])]*)[\])]?/)?.[1] || ''

  const exact = products.value.filter(p => {
    const parts = [p.category, p.size].filter(Boolean)
    const variant = parts.length ? ` [${parts.join(', ')}]` : ''
    const labels = [p.name, `${p.name}${variant}`, `${p.productType || p.name}${variant}`, `${p.name} (${parts.join(' – ')})`, `${p.name} (${parts.join(', ')})`]
    return labels.some(label => norm(label) === key)
  })
  if (exact.length === 1) return exact[0] || null

  const byFullName = products.value.filter(p => norm(p.name) === base)
  if (byFullName.length === 1) return byFullName[0] || null

  const sameName = products.value.filter(p => norm(p.name) === base || (p.productType && norm(p.productType) === base))
  if (sameName.length === 1) return sameName[0] || null
  if (sameName.length > 1) {
    const plain = sameName.filter(p => !p.category && !p.size)
    if (plain.length === 1) return plain[0] || null

    // The variant words of one product are all inside the bracket, e.g. "[Pork · Small]"
    const inBracket = new Set(words(bracket))
    const fits = sameName.filter(p => {
      const own = words([p.category, p.size].filter(Boolean).join(' '))
      return own.length > 0 && own.every(word => inBracket.has(word))
    })
    if (fits.length === 1) return fits[0] || null
  }

  // Last try, for names like "Longanisa (Pork) [Regular, Small]" or "Longanisa Chicken [Regular, Small]":
  // the product family and its variant words are all somewhere in the item name
  const all = new Set(words(item.name))
  // Before Embutido was split into Pork and Chicken, the plain one was the pork Embutido
  if (all.has('embutido') && all.has('regular') && !all.has('pork') && !all.has('chicken')) all.add('pork')
  const nameOnly = new Set(words(item.name.replace(/\[[^\]]*\]?/g, ' ')))
  const family = products.value.filter(p => { const type = typeWords(p); return type.length > 0 && type.every(word => all.has(word)) })
  const fits = family.filter(p => { const own = variantWords(p); return own.length > 0 && own.every(word => all.has(word)) })
  if (fits.length === 1) return fits[0] || null
  if (fits.length > 1) {
    // a word written outside the bracket, like "Chicken", decides between them
    const named = fits.filter(p => variantWords(p).some(word => nameOnly.has(word)))
    if (named.length === 1) return named[0] || null
  }
  return null
}
const performance = computed(() => {
  const totals = new Map<string, Sales>()
  for (const order of completedOrders.value) for (const item of order.items) {
    if (item.quantity === null) continue
    const product = matchProduct(item)
    const key = product ? `id:${product.id}` : item.productId ? `unmatched-id:${item.productId}` : `name:${norm(item.name)}`
    const name = product ? [product.name, product.category, product.size].filter(Boolean).join(' — ') : item.name
    const row = totals.get(key) || { key, name, sold: 0, revenue: 0, missingPrices: 0, product }
    row.sold += item.quantity
    if (item.price === null) row.missingPrices++
    else row.revenue += item.price * item.quantity
    totals.set(key, row)
  }
  return [...totals.values()].sort((a, b) => b.revenue - a.revenue || b.sold - a.sold).map((p, index) => ({ ...p, rank: index + 1, color: palette[index % palette.length] || '#cf2b3e' }))
})
const chartProducts = computed(() => performance.value.slice(0, 6))
const itemRevenue = computed(() => performance.value.reduce((sum, p) => sum + p.revenue, 0))
const maxProductRevenue = computed(() => Math.max(1, ...chartProducts.value.map(p => p.revenue)))
const otherUnits = computed(() => performance.value.slice(6).reduce((sum, p) => sum + p.sold, 0))
const unitsGradient = computed(() => {
  const total = performance.value.reduce((sum, p) => sum + p.sold, 0)
  if (!total) return '#edf0f4'
  let start = 0
  const values = [...chartProducts.value.map(p => ({ units: p.sold, color: p.color })), { units: otherUnits.value, color: OTHER_COLOR }]
  const segments = values.filter(p => p.units > 0).map(p => {
    const end = start + p.units / total * 100
    const result = `${p.color} ${start}% ${end}%`
    start = end
    return result
  })
  return `conic-gradient(${segments.join(',')})`
})
const soldById = computed(() => new Map(performance.value.filter(p => p.product).map(p => [p.product!.id, p.sold])))
const categories = computed(() => {
  const totals = new Map<string, number>()
  for (const product of performance.value) {
    const category = product.product ? product.product.category || 'Uncategorized' : 'Not in inventory'
    totals.set(category, (totals.get(category) || 0) + product.sold)
  }
  return [...totals].map(([name, value]) => ({ name, value })).sort((a, b) => b.value - a.value)
})
const maxCategory = computed(() => Math.max(1, ...categories.value.map(c => c.value)))
const warning = computed(() => {
  const messages: string[] = []
  if (itemError.value) messages.push(itemError.value)
  const invalidDates = orders.value.filter(o => !o.date).length
  const invalidTotals = completedOrders.value.filter(o => o.total === null).length
  const invalidItems = completedOrders.value.filter(o => !o.validItems).length
  const invalidPrices = completedOrders.value.reduce((sum, o) => sum + o.items.filter(i => i.price === null).length, 0)
  // Sold items that are not in the inventory any more (a product you removed, like an old "Hotdog") are just
  // shown as "Not in inventory". Only an item that fits SEVERAL current products is worth a warning.
  const ambiguous = performance.value.filter(p => {
    if (p.product) return false
    const itemWords = new Set(words(p.name))
    return products.value.some(prod => { const type = typeWords(prod); return type.length > 0 && type.every(word => itemWords.has(word)) })
  })
  if (invalidDates) messages.push(`${invalidDates} orders excluded: missing/invalid creation date.`)
  if (invalidTotals) messages.push(`${invalidTotals} completed orders have invalid totals; revenue is partial.`)
  if (invalidItems) messages.push(`${invalidItems} completed orders have missing/invalid quantities. Product charts and tables show known quantities only.`)
  if (invalidPrices) messages.push(`${invalidPrices} item lines have invalid prices; item revenue is partial.`)
  if (ambiguous.length) {
    const shown = ambiguous.slice(0, 8).map(p => p.name).join('; ') + (ambiguous.length > 8 ? `; and ${ambiguous.length - 8} more` : '')
    messages.push(`${ambiguous.length} sold item${ambiguous.length === 1 ? '' : 's'} could fit more than one current product (${shown}), so they are not counted in the inventory rows. Their sales still count in revenue and totals.`)
  }
  return messages.join(' ')
})
function errorText(error: unknown) { return error && typeof error === 'object' && 'message' in error ? String(error.message) : String(error) }
async function readPages(table: 'orders' | 'products' | 'profiles', columns: string): Promise<Raw[]> {
  const rows: Raw[] = []
  for (let offset = 0; ; offset += 500) {
    const { data, error } = await supabase.from(table).select(columns).order('id').range(offset, offset + 499)
    if (error) throw error
    const page = (data || []) as unknown as Raw[]
    rows.push(...page)
    if (page.length < 500) return rows
  }
}
async function loadReports() {
  if (loading.value) return
  loading.value = true
  ready.value = false
  loadError.value = ''
  itemError.value = ''
  try {
    // product_type is used to match old order lines; it is skipped if the column does not exist
    const readProducts = async () => {
      try { return await readPages('products', 'id, name, product_type, category, size, stock, price') }
      catch (error: unknown) {
        if ((error as { code?: string })?.code === '42703') return readPages('products', 'id, name, category, size, stock, price')
        throw error
      }
    }
    const [base, inventory] = await Promise.all([readPages('orders', 'id, user_id, total, status, date_created'), readProducts()])
    const items = new Map<string, unknown>()
    try {
      for (const row of await readPages('orders', 'id, items')) items.set(id(row.id), row.items)
    } catch (error: unknown) { itemError.value = `Order items unavailable: ${errorText(error)}` }
    orders.value = base.map(row => {
      const parsed = parseItems(items.get(id(row.id)))
      return { id: id(row.id), userId: id(row.user_id), total: num(row.total), status: str(row.status).toLowerCase() || 'pending', date: dateKey(str(row.date_created)), items: parsed.items, validItems: parsed.valid }
    })
    products.value = inventory.map(row => ({ id: id(row.id), name: str(row.name), productType: str(row.product_type), category: str(row.category), size: str(row.size), stock: num(row.stock) ?? 0, price: num(row.price) ?? 0 }))
    customerError.value = ''
    try {
      profiles.value = (await readPages('profiles', 'id, full_name, role')).map(row => ({ id: id(row.id), name: str(row.full_name) || 'Unnamed customer', role: str(row.role) || 'customer' }))
    } catch (error: unknown) {
      profiles.value = []
      customerError.value = `Customer data unavailable: ${errorText(error)}`
    }
    today.value = dateKey(new Date().toISOString())
    ready.value = true
  } catch (error: unknown) { loadError.value = errorText(error); emit('notice', loadError.value) }
  finally { loading.value = false }
}
function exportRows(): (string | number)[][] {
  const meta: (string | number)[][] = [
    ['Tikboy', activeTab.value], ['Period', rangeLabel.value], ['Timezone', 'Asia/Manila'],
    ['Sales definition', 'Shipped or delivered; grouped by order creation date'],
    ['Inventory definition', 'Current snapshot; not historical stock'],
    ['Data warnings', warning.value || 'No detected order-item issues'],
    ['Customer metrics', customerError.value || 'From profiles and orders; staff roles excluded'], [],
  ]
  if (activeTab.value === 'Inventory Report') return [...meta, ['Product', 'Category', 'Size', 'Current Stock', 'Matched Period Units Sold', 'Sell-through'], ...products.value.map(p => [p.name, p.category, p.size, p.stock, unitsAvailable.value ? soldById.value.get(p.id) || 0 : 'Unavailable', 'Unavailable'])]
  if (activeTab.value === 'Product Report') return [...meta, ['Product', 'Category', 'Units Sold', 'Known Item Revenue', 'Missing Price Lines', 'Current Stock'], ...performance.value.map(p => [p.name, p.product?.category || '', p.sold, p.revenue, p.missingPrices, p.product?.stock ?? 'Not in inventory'])]
  if (activeTab.value === 'Customer Report') return [...meta, ['Customer', 'Role', 'Orders', 'Total Spent', 'Segment'], ...customerList.value.map(c => [c.name, c.role, c.orders, c.spent, c.status])]
  return [...meta, ['Month', 'Revenue', 'All Orders', 'New Customers', 'Completed Orders', 'Avg Completed Order Value', 'Revenue Change'], ...monthly.value.map(r => [r.label, r.revenue, r.orders, r.newCustomers, r.completed, r.completed ? r.revenue / r.completed : 0, growthText(r.change)])]
}
function exportCsv() {
  const cell = (value: string | number) => {
    let text = String(value)
    if (typeof value === 'string' && /^[=+@\-\t\r]/.test(text)) text = "'" + text
    return `"${text.replace(/"/g, '""')}"`
  }
  const csv = '\uFEFF' + exportRows().map(row => row.map(cell).join(',')).join('\r\n')
  const url = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8;' }))
  const link = document.createElement('a')
  link.href = url
  link.download = `tikboy-${activeTab.value.toLowerCase().replace(/ /g, '-')}-${range.value.from}.csv`
  document.body.appendChild(link); link.click(); link.remove()
  setTimeout(() => URL.revokeObjectURL(url), 1000)
  emit('notice', 'Report CSV exported.')
}
function printReport() {
  const popup = window.open('', '_blank')
  if (!popup) { emit('notice', 'Allow popups to open the printable report.'); return }
  const escape = (value: string | number) => String(value).replace(/[&<>"']/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' })[c] || c)
  popup.document.write(`<!doctype html><html><head><meta charset="utf-8"><title>Tikboy ${escape(activeTab.value)}</title><style>body{font:12px Arial;color:#172b49;margin:24px}h1{color:#dc3042}table{border-collapse:collapse;width:100%}td{padding:8px;border:1px solid #ddd}tr{break-inside:avoid}@page{size:A4 landscape;margin:12mm}</style></head><body><h1>Tikboy ${escape(activeTab.value)}</h1><table>${exportRows().map(row => `<tr>${row.map(c => `<td>${escape(c)}</td>`).join('')}</tr>`).join('')}</table></body></html>`)
  popup.document.close(); popup.focus()
  setTimeout(() => popup.print(), 250)
  emit('notice', 'Choose Save as PDF in the print dialog.')
}
onMounted(loadReports)
</script>

<style scoped>
/* Original page layout, spacing, colors and card styling. */
.reports-page { padding: 40px; }
.report-controls, .panel { border: 1px solid #e0e5ec; border-radius: 20px; background: #fff; box-shadow: 0 2px 3px rgba(11,32,62,.05); }
.report-controls { padding: 30px; }
.tabs { display: flex; max-width: 810px; padding: 5px; border-radius: 16px; background: #f1f2f5; }
.tabs button { display: flex; flex: 1; align-items: center; justify-content: center; gap: 11px; height: 45px; border: 0; border-radius: 12px; background: transparent; color: #3f516a; font-weight: 700; }
.tabs .active { background: #df3043; color: #fff; box-shadow: 0 5px 10px rgba(210,42,58,.25); }
.export-row { display: flex; gap: 15px; margin-top: 20px; flex-wrap: wrap; }
.export-row select, .export-row button { height: 46px; padding: 0 18px; border: 1px solid #d1d9e4; border-radius: 10px; background: #fff; font: inherit; font-weight: 700; }
.export-row button { display: flex; align-items: center; gap: 10px; }
.export-row .pdf { border: 0; background: #dc3042; color: white; }
/* Period dropdown, same style as the Orders filter dropdown */
.period-button { color: #0a1830; }
.filter-menu { width: 300px; max-width: calc(100vw - 32px); padding: 14px; border: 1px solid #dfe5ec; border-radius: 14px; background: #fff; box-shadow: 0 8px 24px rgba(11,32,62,.12); }
.filter-label { margin: 4px 0 8px; color: #62738d; font-size: 13px; font-weight: 700; letter-spacing: .04em; text-transform: uppercase; }
.filter-option { display: flex; align-items: center; justify-content: space-between; width: 100%; height: 40px; padding: 0 12px; border: 0; border-radius: 8px; background: transparent; color: #0a1830; font: inherit; font-size: 15px; font-weight: 600; text-align: left; }
.filter-option:hover { background: #f2f4f7; }
.filter-option.active { background: #fff5f6; color: #d42e40; }
.custom-label { margin-top: 14px; padding-top: 12px; border-top: 1px solid #e8ecf1; }
.period-field { width: 100%; height: 40px; padding: 0 10px; border: 1px solid #d1d9e4; border-radius: 8px; background: #fff; color: #122947; font: inherit; font-size: 15px; color-scheme: light; }
.period-field:focus { border-color: #d42e40; outline: none; }
.period-dates { display: flex; gap: 8px; }
.period-dates label { flex: 1; min-width: 0; color: #62738d; font-size: 12px; font-weight: 700; }
.period-dates .period-field { margin-top: 4px; padding: 0 6px; font-size: 14px; }
.period-help { margin: 8px 0 0; color: #718096; font-size: 12px; }
.apply-btn { width: 100%; height: 42px; margin-top: 10px; border: 0; border-radius: 10px; background: #dc3042; color: #fff; font: inherit; font-size: 15px; font-weight: 700; }
.apply-btn:hover { background: #c4283a; }
/* Period filter: readable text on a white background */
.export-row select {
  color: #122947;
  background-color: #fff;
  color-scheme: light;
}

.export-row select option {
  color: #122947;
  background-color: #fff;
}
.kpis { display: grid; grid-template-columns: repeat(4,minmax(0,1fr)); gap: 30px; margin: 30px 0; }
.kpis article { min-height: 210px; padding: 25px; border: 1px solid; border-radius: 20px; }
.kpis span { display: grid; place-items: center; width: 50px; height: 50px; border-radius: 17px; background: #fff; box-shadow: 0 2px 5px #d8d8d8; }
.kpis strong { display: block; margin-top: 19px; color: #061c3c; font-size: 29px; overflow-wrap: anywhere; }
.kpis p { margin: 9px 0; color: #526882; font-size: 17px; }
.kpis small { color: #7b8aa0; font-size: 14px; }
.green { background: #effdf4; border-color: #cff8dc !important; }
.green span { color: #00a749; }
.blue { background: #eff6ff; border-color: #d6e7ff !important; }
.blue span { color: #1864ed; }
.purple { background: #fbf4ff; border-color: #efdfff !important; }
.purple span { color: #9824f8; }
.pink { background: #fff1f2; border-color: #ffd7da !important; }
.pink span { color: #df3043; }
.revenue { padding: 33px 30px 36px; }
.revenue header { display: flex; justify-content: space-between; }
.revenue h2, .breakdown h2, .charts h2 { margin: 0; color: #071d3c; font-size: 25px; }
.revenue header span { display: flex; align-items: center; gap: 9px; color: #3c516f; }
.revenue header i { width: 16px; height: 16px; border-radius: 50%; background: #cf2b3e; }
.line-chart { position: relative; height: 250px; margin: 36px 5px 0 78px; border-left: 2px solid #95a2b5; border-bottom: 2px solid #95a2b5; background: repeating-linear-gradient(to bottom,transparent 0,transparent 73px,#e7ebef 74px,transparent 75px); }
.chart-y { position: absolute; left: -72px; display: flex; height: 100%; width: 63px; flex-direction: column; justify-content: space-between; color: #778499; font-size: 13px; text-align: right; }
.line-chart svg { position: absolute; inset: 0; width: 100%; height: 100%; overflow: visible; }
.months { display: flex; justify-content: space-between; gap: 6px; margin: 7px 0 0 78px; color: #778499; font-size: 12px; }
.months span { text-align: center; }
.breakdown { margin-top: 30px; overflow: hidden; }
.breakdown h2 { padding: 34px 30px; }
.table-wrap { overflow-x: auto; }
table { width: 100%; min-width: 880px; border-collapse: collapse; }
th { height: 65px; padding: 0 15px; background: #fafbfc; color: #122947; text-align: left; }
th:first-child, td:first-child { padding-left: 30px; }
td { padding: 22px 15px; border-top: 1px solid #e6e9ed; color: #2a4261; font-size: 16px; }
.money { color: #d82d40; font-size: 18px; font-weight: 800; }
.up { color: #00a64b; }
.down { color: #e72d40; }
.charts { display: grid; grid-template-columns: 1fr 1fr; gap: 30px; margin-top: 30px; }
.charts .panel { min-width: 0; min-height: 430px; padding: 34px 30px; }
.category .bar { display: grid; grid-template-columns: 98px 1fr; align-items: center; min-height: 82px; margin-top: 27px; }
.category .bar span { color: #68768b; text-align: right; font-size: 13px; overflow-wrap: anywhere; }
.category .bar i { display: block; height: 65px; margin-left: 10px; border-radius: 0 11px 11px 0; background: #cf2b3e; max-width: calc(100% - 10px); }
.axis { display: flex; justify-content: space-between; margin-left: 108px; color: #68768b; font-size: 14px; }
.trend-bars { display: flex; align-items: flex-end; justify-content: space-around; gap: 5px; height: 280px; margin-top: 37px; border-left: 2px solid #95a2b5; border-bottom: 2px solid #95a2b5; background: repeating-linear-gradient(to right,transparent 0,transparent 65px,#edf0f3 66px,transparent 67px); }
.trend-bars > div { position: relative; display: flex; align-items: flex-end; justify-content: center; height: 100%; flex: 1; }
.trend-bars i { display: block; width: min(70%,24px); border-radius: 10px 10px 0 0; background: #ec3546; }
.trend-pair { display: flex; align-items: flex-end; justify-content: center; gap: 4px; width: 100%; height: 100%; }
.trend-pair i { width: min(38%,20px); }
.t-orders, .l-orders { background: #9f1d2c !important; }
.t-customers, .l-customers { background: #f26b78 !important; }
.acquisition-note { margin: 10px 0 0; }
.acquisition-chart { padding-bottom: 20px; }
.trend-bars span { position: absolute; bottom: -23px; color: #8490a2; font-size: 11px; }
.legend { display: flex; justify-content: center; flex-wrap: wrap; gap: 13px; margin-top: 38px; color: #dc3345; font-size: 13px; }
.legend span { display: flex; align-items: center; gap: 5px; }
.legend i { width: 16px; height: 13px; background: #cf2b3e; }
/* Product report */
.product-charts { display: grid; grid-template-columns: 1fr 1fr; gap: 30px; }
.product-charts .panel { min-width: 0; min-height: 460px; padding: 34px 30px; }
.product-revenue h2, .share h2, .performance h2 { margin: 0; color: #071d3c; font-size: 25px; }
.product-bar { display: grid; grid-template-columns: 170px 1fr; align-items: center; min-height: 50px; margin-top: 30px; }
.product-bar span { color: #8490a2; font-size: 13px; text-align: right; overflow-wrap: anywhere; }
.product-bar i { display: block; height: 40px; margin-left: 10px; border-radius: 0 10px 10px 0; background: #cf2b3e; max-width: calc(100% - 10px); }
.product-axis { display: flex; justify-content: space-between; margin: 12px 10px 0 180px; color: #8490a2; font-size: 12px; }
.donut { width: 215px; aspect-ratio: 1; margin: 64px auto 35px; border-radius: 50%; mask: radial-gradient(transparent 0 52%,#000 53%); }
.share-key { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; color: #405574; font-size: 14px; }
.share-key span { display: flex; align-items: center; gap: 8px; }
.share-key i { width: 13px; height: 13px; flex: 0 0 13px; border-radius: 50%; }
.performance { margin-top: 30px; overflow: hidden; }
.performance h2 { padding: 34px 30px; }
.rank { display: grid; place-items: center; width: 36px; height: 36px; border-radius: 11px; background: #df3043; color: #fff; }
.performance em, .inventory-summary em { padding: 5px 10px; border-radius: 10px; font-style: normal; font-size: 14px; white-space: nowrap; }
.low-stock { background: #fff4b7; color: #a76e00; }
.good-stock { background: #d8fae5; color: #00843b; }
.out-stock { background: #ffe1e5; color: #bc2036; }
.share-value { display: flex; align-items: center; gap: 9px; }
.mini-track { width: 70px; height: 10px; border-radius: 8px; background: #f1f2f5; overflow: hidden; }
.mini-track i { display: block; height: 100%; border-radius: 8px; background: #df3043; }
/* Customer report: original layout with honest unavailable states. */
.customer-kpis { display: grid; grid-template-columns: repeat(3,1fr); gap: 30px; margin: -1px 0 30px; }
.customer-kpis article { min-height: 170px; padding: 30px; border-radius: 20px; }
.customer-kpis p { margin: 0; color: #566b86; font-size: 17px; }
.customer-kpis strong { display: block; margin: 10px 0 12px; color: #071d3c; font-size: 39px; }
.customer-kpis small { font-size: 16px; }
.customer-green { background: #effdf4; color: #00a649; }
.customer-purple { background: #fbf4ff; color: #9824f8; }
.customer-blue { background: #eff6ff; color: #1654df; }
.acquisition { padding: 34px 30px; margin-bottom: 30px; }
.acquisition h2, .segments h2 { margin: 0; color: #071d3c; font-size: 25px; }
.segments { overflow: hidden; }
.segments h2 { padding: 34px 30px; border-bottom: 1px solid #e6e9ed; }
.segment-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 20px; padding: 30px; }
.segment-grid > div { padding: 25px; border: 1px solid #edf0f3; border-radius: 18px; }
.segment-grid span { display: grid; place-items: center; width: 50px; height: 50px; border-radius: 17px; color: #fff; }
.violet { background: #9824f8; }
.royal { background: #1c67f5; }
.emerald { background: #00aa4e; }
.segment-grid h3 { margin: 20px 0 10px; color: #071d3c; font-size: 22px; }
.segment-grid strong { font-size: 38px; }
.segment-grid p { margin: 9px 0 0; color: #6f7e94; font-size: 14px; }
/* Inventory report */
.stock-levels { padding: 34px 30px; margin-bottom: 30px; }
.stock-levels h2, .inventory-summary h2 { margin: 0; color: #071d3c; font-size: 25px; }
.stock-bars { display: flex; align-items: flex-end; justify-content: space-around; gap: 10px; height: 300px; margin: 37px 5px 70px 80px; border-left: 2px solid #95a2b5; border-bottom: 2px solid #95a2b5; background: repeating-linear-gradient(to right,transparent 0,transparent 140px,#edf0f3 141px,transparent 142px),repeating-linear-gradient(to bottom,transparent 0,transparent 74px,#edf0f3 75px,transparent 76px); overflow-x: clip; }
.stock-bars > div { position: relative; display: flex; flex: 1; flex-direction: column; align-items: center; justify-content: flex-end; height: 100%; min-width: 0; }
.stock-bars i { display: block; width: min(70%,118px); border-radius: 9px 9px 0 0; }
.stock-bars span { position: absolute; top: calc(100% + 10px); width: 100%; max-width: 120px; color: #8490a2; font-size: 10px; text-align: center; overflow-wrap: anywhere; }
.healthy { background: #23c55e; }
.low { background: #f7a009; }
.critical { background: #ef4444; }
.stock-legend { display: flex; justify-content: center; flex-wrap: wrap; gap: 28px; margin-top: 42px; color: #3f516a; }
.stock-legend span { display: flex; align-items: center; gap: 9px; }
.stock-legend i { width: 16px; height: 16px; border-radius: 50%; }
.inventory-summary { overflow: hidden; }
.inventory-summary h2 { padding: 34px 30px; }
.inventory-summary td b { font-size: 18px; color: #071d3c; }
/* Data messages and interaction states */
.report-note { margin: 15px 0 0; color: #718096; font-size: 12px; line-height: 1.6; }
.panel-note { margin: -12px 30px 22px; color: #718096; font-size: 12px; line-height: 1.6; }
.load-state { margin-top: 20px; }
.variant { display: block; margin-top: 5px; font-size: 12px; color: #718096; }
.muted { color: #8490a2 !important; }
.empty { display: grid; place-items: center; min-height: 180px; color: #8490a2; text-align: center; padding: 24px; }
.customer-empty { min-height: 300px; }
button { cursor: pointer; }
button:disabled { cursor: not-allowed; opacity: .5; }
button:focus-visible, select:focus-visible { outline: 3px solid #276bcc; outline-offset: 2px; }
/* Original responsive breakpoints */
@media(max-width:1250px) {
  .reports-page { padding: 28px; }
  .kpis { grid-template-columns: repeat(2,minmax(0,1fr)); }
  .charts, .product-charts { grid-template-columns: 1fr; }
  .tabs { max-width: none; }
}
@media(max-width:900px) {
  .customer-kpis, .segment-grid { grid-template-columns: 1fr; }
}
@media(max-width:700px) {
  .reports-page { padding: 18px 15px; }
  .tabs { overflow-x: auto; }
  .tabs button { min-width: 145px; }
  .export-row { flex-wrap: wrap; }
  .kpis { grid-template-columns: 1fr; gap: 15px; }
  .kpis article { min-height: 165px; }
  .revenue, .charts .panel, .product-charts .panel, .acquisition, .stock-levels { padding: 25px 18px; }
  .line-chart, .months { margin-left: 50px; }
  .chart-y { left: -50px; width: 43px; font-size: 10px; }
  .months span:nth-child(even) { display: none; }
  .product-bar { grid-template-columns: 95px 1fr; }
  .product-axis { margin-left: 105px; }
  .share-key { grid-template-columns: 1fr; }
  .customer-kpis { gap: 15px; }
  .stock-bars { height: 220px; margin-left: 15px; }
  .stock-legend { align-items: flex-start; flex-direction: column; gap: 8px; margin-top: 35px; }
}
/* Compact period menu */
.filter-menu { width: 250px; padding: 10px; }
.filter-label { margin: 2px 0 6px; font-size: 11px; }
.filter-option { height: 34px; padding: 0 10px; font-size: 14px; }
.custom-label { margin-top: 10px; padding-top: 8px; }
.period-field { height: 34px; padding: 0 8px; font-size: 14px; }
.period-dates .period-field { padding: 0 4px; font-size: 13px; }
.period-dates label { font-size: 11px; }
.period-help { margin: 6px 0 0; font-size: 11px; }
.apply-btn { height: 36px; margin-top: 8px; font-size: 14px; }
.month-list { max-height:150px; margin-top:4px; padding:4px; overflow-y:auto; border:1px solid #e3e8ef; border-radius:8px; }
.month-item { display:block; width:100%; height:30px; padding:0 8px; border:0; border-radius:6px; background:transparent; color:#0a1830; font:inherit; font-size:14px; text-align:left; }
.month-item:hover { background:#f2f4f7; }
.month-item.active { background:#fff5f6; color:#d42e40; font-weight:700; }
.month-trigger { display:flex; align-items:center; justify-content:space-between; text-align:left; }
</style>
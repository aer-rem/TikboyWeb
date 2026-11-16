<template>
  <section class="orders-page">
    <div class="order-toolbar">
      <v-menu v-model="showFilter" :close-on-content-click="false" location="bottom start" offset="8">
        <template #activator="{ props: menuProps }">
          <button v-bind="menuProps" :class="{ selected: filterActive }">
            <v-icon icon="mdi-filter-outline" />
            Filter
            <v-icon :icon="showFilter ? 'mdi-chevron-up' : 'mdi-chevron-down'" size="18" />
          </button>
        </template>

        <div class="filter-menu">
          <p class="filter-label">Status</p>
          <button
            v-for="option in statusOptions"
            :key="option.value"
            type="button"
            :class="['filter-option', { active: statusFilter === option.value }]"
            @click="statusFilter = option.value"
          >
            {{ option.label }}
            <v-icon v-if="statusFilter === option.value" icon="mdi-check" size="18" />
          </button>

          <p class="filter-label">Sort by date</p>
          <button
            v-for="option in sortOptions"
            :key="option.value"
            type="button"
            :class="['filter-option', { active: sortOrder === option.value }]"
            @click="sortOrder = option.value"
          >
            {{ option.label }}
            <v-icon v-if="sortOrder === option.value" icon="mdi-check" size="18" />
          </button>

          <button type="button" class="filter-reset" @click="resetFilter">Reset filter</button>
        </div>
      </v-menu>
      <button @click="showDate = true">
        <v-icon icon="mdi-calendar-blank-outline" />
        Date Range
      </button>
    </div>

    <v-progress-linear v-if="loading" color="primary" indeterminate />

    <div class="orders-table-wrap">
      <table>
        <thead>
          <tr>
            <th>Order ID</th>
            <th>Customer</th>
            <th>Items</th>
            <th>Address</th>
            <th>Amount</th>
            <th>Status</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="order in filteredOrders" :key="order.id">
            <td>
              <strong>{{ order.orderNumber }}</strong>
              <small>{{ order.date }}</small>
            </td>
            <td>
              <div class="customer">
                <b>{{ order.initial }}</b>
                <div>
                  <strong>{{ order.customerName }}</strong>
                  <small>
                    <v-icon icon="mdi-account-outline" size="16" />
                    {{ order.email || 'No email' }}
                  </small>
                </div>
              </div>
            </td>
            <td>
              <ul class="items-list">
                <li v-for="item in order.items" :key="item.id">
                  {{ item.quantity }}× {{ item.name }}
                </li>
              </ul>
            </td>
            <td>
              <span class="address-text">{{ order.address }}</span>
            </td>
            <td class="amount">{{ order.total }}</td>
            <td>
              <span :class="['status', order.status]">
                <v-icon :icon="statusIcon(order.status)" size="16" />
                {{ order.status }}
              </span>
            </td>
            <td>
              <div class="row-actions">
                <button aria-label="View order" title="View order" @click="openOrder(order)">
                  <v-icon icon="mdi-eye-outline" />
                </button>
                <button
                  v-if="order.status === 'confirmed'"
                  class="check-btn"
                  aria-label="Mark as delivered"
                  title="Mark as delivered"
                  @click="markDelivered(order)"
                >
                  <v-icon icon="mdi-check-circle-outline" />
                </button>
                <button
                  v-if="order.status === 'delivered'"
                  class="delete-btn"
                  aria-label="Delete order"
                  title="Delete order"
                  @click="askDelete(order)"
                >
                  <v-icon icon="mdi-trash-can-outline" />
                </button>
              </div>
            </td>
          </tr>
          <tr v-if="!loading && filteredOrders.length === 0">
            <td class="empty" colspan="7">No orders match your search.</td>
          </tr>
        </tbody>
      </table>
    </div>

    <v-dialog v-model="showDelete" max-width="420" :persistent="deleting">
      <v-card class="date-dialog">
        <v-card-title>Delete order {{ deleteTarget?.orderNumber }}?</v-card-title>
        <v-card-text>This permanently removes the delivered order. It cannot be undone.</v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn :disabled="deleting" @click="showDelete = false">Cancel</v-btn>
          <v-btn class="red-action" variant="flat" :loading="deleting" @click="confirmDelete">Delete</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-dialog v-model="showDate" max-width="420">
      <v-card class="date-dialog">
        <v-card-title>Date Range</v-card-title>
        <v-card-text>
          <v-text-field v-model="dateFrom" label="From" type="date" variant="outlined" />
          <v-text-field v-model="dateTo" label="To" type="date" variant="outlined" />
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn :disabled="loading" @click="showDate = false">Cancel</v-btn>
          <v-btn class="red-action" variant="flat" :loading="loading" @click="applyDate">Apply</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </section>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { supabase } from '@/lib/supabaseClient'

type OrderRow = {
  id: string
  total: number | string | null
  status: string | null
  address: string | null
  items?: unknown
  date_created: string | null
}

type OrderItem = {
  id: string
  name: string
  quantity: number
  price: number
}

type Order = {
  id: string
  orderNumber: string
  date: string
  createdAt: string
  customerName: string
  email: string | null
  address: string
  items: OrderItem[]
  total: string
  status: string
  initial: string
}

const props = defineProps<{ search: string }>()
const emit = defineEmits<{ notice: [message: string] }>()

const orders = ref<Order[]>([])
const loading = ref(false)
const showFilter = ref(false)
const statusFilter = ref<'all' | 'undelivered' | 'delivered'>('all')
const sortOrder = ref<'newest' | 'oldest'>('newest')
const showDelete = ref(false)
const deleting = ref(false)
const deleteTarget = ref<Order | null>(null)

const statusOptions = [
  { value: 'all', label: 'All' },
  { value: 'undelivered', label: 'Not delivered' },
  { value: 'delivered', label: 'Delivered' },
] as const

const sortOptions = [
  { value: 'newest', label: 'Newest first' },
  { value: 'oldest', label: 'Oldest first' },
] as const

const filterActive = computed(
  () => statusFilter.value !== 'all' || sortOrder.value !== 'newest',
)
function isDeliveredGroup(status: string) {
  return status === 'delivered' || status === 'confirmed'
}

const showDate = ref(false)
const dateFrom = ref('')
const dateTo = ref('')

const filteredOrders = computed(() => {
  let list = orders.value

  // "Confirmed" orders are grouped with "Delivered" in this filter
  if (statusFilter.value === 'delivered') {
    list = list.filter((o) => isDeliveredGroup(o.status))
  } else if (statusFilter.value === 'undelivered') {
    list = list.filter((o) => !isDeliveredGroup(o.status))
  }

  if (dateFrom.value) {
    const from = new Date(dateFrom.value)
    list = list.filter((o) => new Date(o.createdAt) >= from)
  }

  if (dateTo.value) {
    const to = new Date(dateTo.value)
    to.setHours(23, 59, 59, 999)
    list = list.filter((o) => new Date(o.createdAt) <= to)
  }

  const q = props.search.toLowerCase().trim()
  if (q) {
    list = list.filter(
      (o) =>
        o.orderNumber.toLowerCase().includes(q) ||
        o.customerName.toLowerCase().includes(q) ||
        o.items.some((it) => it.name.toLowerCase().includes(q)),
    )
  }

  const direction = sortOrder.value === 'newest' ? -1 : 1
  return [...list].sort(
    (a, b) => direction * (new Date(a.createdAt).getTime() - new Date(b.createdAt).getTime()),
  )
})

function resetFilter() {
  statusFilter.value = 'all'
  sortOrder.value = 'newest'
}

function askDelete(order: Order) {
  deleteTarget.value = order
  showDelete.value = true
}

async function confirmDelete() {
  const order = deleteTarget.value
  if (!order) return

  deleting.value = true

  try {
    // Only delivered orders can be deleted
    const { data, error } = await supabase
      .from('orders')
      .delete()
      .eq('id', order.id)
      .eq('status', 'delivered')
      .select('id')

    if (error) throw error

    if (!data || data.length === 0) {
      emit('notice', 'Could not delete the order. Check the delete permission (policy) on the orders table.')
      return
    }

    orders.value = orders.value.filter((o) => o.id !== order.id)
    showDelete.value = false
    emit('notice', `Order ${order.orderNumber} deleted.`)
  } catch (error: unknown) {
    console.error('Delete order failed:', error)
    emit('notice', (error as { message?: string })?.message ?? 'Could not delete the order.')
  } finally {
    deleting.value = false
  }
}

function formatCurrency(value: number | string | null) {
  const num = Number(value) || 0
  return `₱${num.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`
}

function statusIcon(status: string) {
  return (
    {
      delivered: 'mdi-check-circle-outline',
      confirmed: 'mdi-check-decagram-outline',
      shipped: 'mdi-truck-outline',
      processing: 'mdi-clock-outline',
      pending: 'mdi-alert-outline',
    } as Record<string, string>
  )[status] ?? 'mdi-circle-outline'
}

// The items column stores JSON like:
// [{ "price": 170, "quantity": 1, "product_name": "Tikboy Longganisa [Regular, Big]" }]
function normalizeItems(raw: unknown, orderId: string): OrderItem[] {
  let list: unknown = raw

  // If Supabase returns the JSON as text, parse it first
  if (typeof list === 'string') {
    try {
      list = JSON.parse(list)
    } catch {
      list = []
    }
  }

  if (!Array.isArray(list)) return []

  return list.map((entry, index) => {
    const item = (entry ?? {}) as Record<string, unknown>

    return {
      id: `${orderId}-${index}`,
      name: String(item.product_name ?? item.name ?? 'Unknown product'),
      quantity: Number(item.quantity) || 1,
      price: Number(item.price) || 0,
    }
  })
}

function mapOrder(row: OrderRow): Order {
  const orderNumber = row.id.slice(0, 8).toUpperCase()
  const date = row.date_created ? new Date(row.date_created).toLocaleDateString() : ''
  const status = (row.status || 'pending').toLowerCase()
  const items = normalizeItems(row.items, row.id)
  const customerName = 'Customer'
  const initial = customerName.charAt(0).toUpperCase()

  return {
    id: row.id,
    orderNumber,
    date,
    createdAt: row.date_created || '',
    customerName,
    email: null,
    address: row.address || 'No address',
    items,
    total: formatCurrency(row.total),
    status,
    initial,
  }
}

async function loadOrders() {
  loading.value = true

  try {
    const { data, error } = await supabase
      .from('orders')
      .select('id, total, status, address, items, date_created')
      .order('date_created', { ascending: false })

    if (error) {
      console.error('Supabase orders error:', error)
      throw error
    }

    orders.value = ((data || []) as OrderRow[]).map(mapOrder)
  } catch (error: unknown) {
    const message =
      (error as { message?: string })?.message ?? 'Could not load orders.'
    console.error('Load orders failed:', error)
    emit('notice', message)
  } finally {
    loading.value = false
  }
}

type ProductLookup = {
  id: string
  name: string
  category: string | null
  size: string | null
  sold: number | null
}

function normalizeText(value: string | null | undefined) {
  return (value || '').trim().replace(/\s+/g, ' ').toLowerCase()
}

// Builds the same label the storefront saves in orders.items,
// e.g. "Tikboy Longganisa [Regular, Big]"
function productOrderLabel(product: ProductLookup) {
  const variant = [product.category, product.size]
    .map((part) => (part || '').trim())
    .filter(Boolean)
    .join(', ')

  return variant ? `${product.name} [${variant}]` : product.name
}

// Adds the delivered quantities to products.sold
async function addToSold(order: Order) {
  const { data, error } = await supabase
    .from('products')
    .select('id, name, category, size, sold')

  if (error) throw error

  const products = (data || []) as ProductLookup[]
  const soldToAdd = new Map<string, number>()
  const unmatched: string[] = []

  for (const item of order.items) {
    const match = products.find(
      (product) => normalizeText(productOrderLabel(product)) === normalizeText(item.name),
    )

    if (!match) {
      unmatched.push(item.name)
      continue
    }

    soldToAdd.set(match.id, (soldToAdd.get(match.id) || 0) + item.quantity)
  }

  for (const [productId, quantity] of soldToAdd) {
    const product = products.find((p) => p.id === productId)!
    const { error: updateError } = await supabase
      .from('products')
      .update({ sold: (Number(product.sold) || 0) + quantity })
      .eq('id', productId)

    if (updateError) throw updateError
  }

  return unmatched
}

async function markDelivered(order: Order) {
  if (!confirm(`Mark order ${order.orderNumber} as delivered?`)) return

  loading.value = true

  try {
    // Only update if it is not already delivered, so sold is never counted twice
    const { data: updated, error } = await supabase
      .from('orders')
      .update({ status: 'delivered' })
      .eq('id', order.id)
      .neq('status', 'delivered')
      .select('id')

    if (error) throw error

    const target = orders.value.find((o) => o.id === order.id)
    if (target) target.status = 'delivered'

    if (!updated || updated.length === 0) {
      emit('notice', `Order ${order.orderNumber} was already delivered.`)
      return
    }

    let unmatched: string[] = []

    try {
      unmatched = await addToSold(order)
    } catch (soldError: unknown) {
      console.error('Updating sold failed:', soldError)
      emit(
        'notice',
        `Order ${order.orderNumber} was delivered, but the Sold count could not be updated: ${
          (soldError as { message?: string })?.message ?? 'unknown error'
        }`,
      )
      return
    }

    emit(
      'notice',
      unmatched.length
        ? `Order ${order.orderNumber} delivered. No matching product found for: ${unmatched.join(', ')}`
        : `Order ${order.orderNumber} marked as delivered.`,
    )
  } catch (error: unknown) {
    emit(
      'notice',
      (error as { message?: string })?.message ?? 'Could not update order status.',
    )
  } finally {
    loading.value = false
  }
}

function openOrder(order: Order) {
  emit('notice', `Viewing order ${order.orderNumber}`)
}

function applyDate() {
  showDate.value = false
  emit('notice', 'Date range applied.')
}

onMounted(loadOrders)
</script>

<style scoped>
/* Page */
.orders-page {
  padding: 39px 34px;
}

/* Toolbar */
.order-toolbar {
  display: flex;
  gap: 16px;
  margin-bottom: 30px;
}

.order-toolbar button {
  display: flex;
  align-items: center;
  gap: 10px;
  height: 45px;
  padding: 0 16px;
  border: 1px solid #d0d9e4;
  border-radius: 10px;
  background: #fff;
  color: #0a1830;
  font-weight: 700;
  cursor: pointer;
}

.order-toolbar .selected {
  border-color: #d42e40;
  color: #d42e40;
}

/* Table */
.orders-table-wrap {
  overflow-x: auto;
  border: 1px solid #dfe5ec;
  border-radius: 20px;
  background: #fff;
  box-shadow: 0 2px 3px rgba(11, 32, 62, 0.05);
}

table {
  width: 100%;
  min-width: 1120px;
  border-collapse: collapse;
}

th {
  height: 64px;
  padding: 0 15px;
  background: #fafbfc;
  color: #071b39;
  font-size: 16px;
  text-align: left;
}

th:first-child,
td:first-child {
  padding-left: 30px;
}

th:last-child,
td:last-child {
  padding-right: 30px;
}

td {
  padding: 25px 15px;
  border-top: 1px solid #e1e6ec;
  color: #263f5f;
  font-size: 16px;
  vertical-align: middle;
}

td > strong,
td > small {
  display: block;
}

td strong {
  color: #081d3d;
  font-size: 18px;
}

td small {
  margin-top: 5px;
  color: #62738d;
  font-size: 14px;
}

/* Customer cell */
.customer {
  display: flex;
  align-items: center;
  gap: 15px;
}

.customer > b {
  display: grid;
  place-items: center;
  width: 51px;
  height: 51px;
  border-radius: 50%;
  background: #df3043;
  color: #fff;
  font-size: 19px;
}

/* Items list */
.items-list {
  margin: 0;
  padding: 0 0 0 18px;
  color: #2f496b;
  font-size: 15px;
}

.items-list li {
  margin-bottom: 4px;
}

/* Address */
.address-text {
  display: block;
  max-width: 220px;
  color: #2f496b;
  font-size: 15px;
}

/* Amount */
.amount {
  color: #d52d40;
  font-size: 19px;
  font-weight: 800;
  white-space: nowrap;
}

/* Status badge */
.status {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 11px;
  border-radius: 10px;
  font-size: 14px;
  font-weight: 600;
}

.delivered {
  background: #d9fae7;
  color: #009a48;
  border: 1px solid #a8efca;
}

.confirmed {
  background: #f0e2ff;
  color: #7b2fd0;
  border: 1px solid #dcc0f8;
}

.shipped {
  background: #e0edff;
  color: #1459df;
  border: 1px solid #c1dcff;
}

.processing {
  background: #fff7c9;
  color: #c68b00;
  border: 1px solid #f8df69;
}

.pending {
  background: #fff0d9;
  color: #df5b00;
  border: 1px solid #ffd19f;
}

/* Row actions */
.row-actions {
  display: flex;
  gap: 20px;
}

.row-actions button {
  display: grid;
  place-items: center;
  width: 36px;
  height: 36px;
  padding: 0;
  border: 1px solid #d0d9e4;
  border-radius: 10px;
  background: #fff;
  color: #4c5c72;
  cursor: pointer;
}

.row-actions button:hover {
  background: #f2f4f7;
}

.row-actions .check-btn {
  color: #009a48;
}

.row-actions .check-btn:hover {
  border-color: #a8efca;
  background: #f0fdf5;
}

.row-actions .delete-btn {
  color: #d42e40;
}

.row-actions .delete-btn:hover {
  border-color: #e999a3;
  background: #fff5f6;
}

/* Filter dropdown */
.filter-menu {
  min-width: 230px;
  padding: 14px;
  border: 1px solid #dfe5ec;
  border-radius: 14px;
  background: #fff;
  box-shadow: 0 8px 24px rgba(11, 32, 62, 0.12);
}

.filter-label {
  margin: 4px 0 8px;
  color: #62738d;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.filter-label:not(:first-child) {
  margin-top: 16px;
}

.filter-option {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  height: 40px;
  padding: 0 12px;
  border: 0;
  border-radius: 8px;
  background: transparent;
  color: #0a1830;
  font-size: 15px;
  font-weight: 600;
  text-align: left;
  cursor: pointer;
}

.filter-option:hover {
  background: #f2f4f7;
}

.filter-option.active {
  background: #fff5f6;
  color: #d42e40;
}

.filter-reset {
  width: 100%;
  height: 40px;
  margin-top: 14px;
  border: 0;
  border-radius: 10px;
  background: #d42e40;
  color: #fff;
  font-weight: 700;
  cursor: pointer;
}

.filter-reset:hover {
  background: #bd2636;
}

/* Empty state */
.empty {
  padding: 40px;
  text-align: center;
  color: #62738d;
}

/* Dialog */
.date-dialog {
  border-radius: 16px;
}

.red-action {
  background: #d42e40 !important;
  color: #fff !important;
}

/* Responsive */
@media (max-width: 860px) {
  .orders-page {
    padding: 25px 20px;
  }
}

@media (max-width: 540px) {
  .orders-page {
    padding: 18px 15px;
  }
}
</style>
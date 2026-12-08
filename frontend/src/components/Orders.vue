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

      <v-menu v-model="showDate" :close-on-content-click="false" location="bottom start" offset="8">
        <template #activator="{ props: menuProps }">
          <button v-bind="menuProps" :class="{ selected: dateActive }">
            <v-icon icon="mdi-calendar-blank-outline" />
            {{ dateLabel }}
            <v-icon :icon="showDate ? 'mdi-chevron-up' : 'mdi-chevron-down'" size="18" />
          </button>
        </template>

        <div class="filter-menu date-menu">
          <p class="filter-label">Date range</p>

          <label class="date-field">
            <span>From</span>
            <input v-model="dateFrom" type="date" :max="dateTo || undefined" />
          </label>

          <label class="date-field">
            <span>To</span>
            <input v-model="dateTo" type="date" :min="dateFrom || undefined" />
          </label>

          <p v-if="dateFrom && dateTo && dateFrom > dateTo" class="date-warning">
            The From date is after the To date.
          </p>

          <button type="button" class="filter-reset" @click="resetDates">Reset dates</button>
        </div>
      </v-menu>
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
              <span :class="['status', order.stage]">
                <v-icon :icon="statusIcon(order.stage)" size="16" />
                {{ stageLabel(order.stage) }}
              </span>
              <small v-if="order.riderId && order.stage !== 'ready'" class="rider-line">
                <v-icon icon="mdi-moped-outline" size="16" />
                {{ order.riderName }}
              </small>
            </td>
            <td>
              <button class="manage-btn" type="button" @click="openOrder(order)">
                Manage
                <v-icon icon="mdi-chevron-right" size="18" />
              </button>
            </td>
          </tr>
          <tr v-if="!loading && filteredOrders.length === 0">
            <td class="empty" colspan="7">No orders match your search.</td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- ORDER SLIDE-IN PANEL -->
    <Teleport to="body">
      <v-theme-provider theme="light">
        <Transition name="panel-fade">
          <div v-if="showDetails" class="panel-overlay" @click="closePanel" />
        </Transition>

        <Transition name="panel-slide">
          <aside v-if="showDetails && detailOrder" class="order-drawer" role="dialog" aria-label="Order details">
            <header class="drawer-header">
              <div>
                <h3>Order {{ detailOrder.orderNumber }}</h3>
                <p>{{ detailOrder.dateTime }}</p>
              </div>
              <button class="drawer-close" type="button" aria-label="Close order panel" @click="closePanel">
                <v-icon icon="mdi-close" />
              </button>
            </header>

            <div class="drawer-body">
              <span :class="['status', 'panel-status', detailOrder.stage]">
                <v-icon :icon="statusIcon(detailOrder.stage)" size="16" />
                {{ stageLabel(detailOrder.stage) }}
              </span>

              <div class="info-block">
                <p class="filter-label">Customer</p>
                <strong>{{ detailOrder.customerName }}</strong>
                <small v-if="detailOrder.email">{{ detailOrder.email }}</small>
              </div>

              <div class="info-block">
                <p class="filter-label">Delivery address</p>
                <strong>{{ detailOrder.address }}</strong>
              </div>

              <div class="info-block" v-if="detailOrder.riderId">
                <p class="filter-label">{{ detailOrder.stage === 'delivered' ? 'Delivered by' : 'Assigned rider' }}</p>
                <strong>{{ detailOrder.riderName }}</strong>
              </div>

              <div class="info-block">
                <p class="filter-label">Order</p>
                <div class="details-items">
                  <div v-for="item in detailOrder.items" :key="item.id" class="details-item">
                    <span>{{ item.quantity }}× {{ item.name }}</span>
                    <b>{{ formatCurrency(item.quantity * item.price) }}</b>
                  </div>
                  <p v-if="!detailOrder.items.length" class="details-none">No items saved for this order.</p>
                </div>

                <div class="details-total">
                  <span>Total</span>
                  <strong>{{ detailOrder.total }}</strong>
                </div>
              </div>

              <div class="next-step">
                <p class="filter-label">What to do next</p>

                <template v-if="detailOrder.stage === 'pending'">
                  <p class="step-text">A new order. Accept it to start preparing, or decline it.</p>
                  <button class="step-btn accept wide" type="button" :disabled="busyId === detailOrder.id" @click="acceptOrder(detailOrder)">
                    Accept order
                  </button>
                  <button class="step-btn decline wide" type="button" :disabled="busyId === detailOrder.id" @click="declineOrder(detailOrder)">
                    Decline order
                  </button>
                </template>

                <template v-else-if="detailOrder.stage === 'preparing'">
                  <p class="step-text">This order is being prepared. Tap the button when it is ready.</p>
                  <button class="step-btn accept wide" type="button" :disabled="busyId === detailOrder.id" @click="finishPreparing(detailOrder)">
                    Done preparing
                  </button>
                </template>

                <template v-else-if="detailOrder.stage === 'ready'">
                  <p class="step-text">Choose a driver for this delivery.</p>

                  <div class="rider-list">
                    <div v-for="rider in riderCards" :key="rider.id" :class="['rider-card', { busy: rider.full }]">
                      <div>
                        <strong>{{ rider.name }}</strong>
                        <small :class="rider.full ? 'busy-text' : 'free-text'">
                          {{ rider.full
                            ? `Full · ${rider.active} of ${riderLimit} deliveries`
                            : rider.active > 0
                              ? `Available · ${rider.active} of ${riderLimit} deliveries`
                              : 'Available' }}
                        </small>
                      </div>
                      <button
                        type="button"
                        class="step-btn assign"
                        :disabled="rider.full || assigning"
                        @click="assignRider(rider)"
                      >
                        {{ assigning ? 'Assigning...' : 'Assign' }}
                      </button>
                    </div>

                    <p v-if="!riders.length" class="details-none">
                      No riders found. Riders are users whose role is "rider".
                    </p>
                    <p v-else-if="!riderCards.some((rider) => !rider.full)" class="details-none">
                      Every rider has reached the limit of {{ riderLimit }} deliveries. You can assign once one finishes a delivery, or raise the limit in Settings.
                    </p>
                  </div>
                </template>

                  <template v-else-if="detailOrder.stage === 'out_for_delivery'">
                    <p class="step-text">
                      {{ detailOrder.riderName }} is delivering this order. The rider will mark it as delivered in their app.
                    </p>
                  </template>

                <template v-else-if="detailOrder.stage === 'delivered'">
                  <p class="step-text">This order was delivered. Nothing more to do.</p>
                  <button class="step-btn decline wide" type="button" @click="askDelete(detailOrder)">
                    Delete order
                  </button>
                </template>

                <p v-else class="step-text">This order was cancelled. Nothing more to do.</p>
              </div>
            </div>

            <footer class="drawer-footer">
              <button class="cancel-btn" type="button" @click="closePanel">Close</button>
            </footer>
          </aside>
        </Transition>
      </v-theme-provider>
    </Teleport>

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
  </section>
</template>

<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { supabase } from '@/lib/supabaseClient'

type OrderRow = {
  id: string
  total: number | string | null
  status: string | null
  address: string | null
  items?: unknown
  date_created: string | null
  user_id?: string | null
  rider_id?: string | null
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
  dateTime: string
  userId: string
  riderId: string
  riderName: string
  customerName: string
  email: string | null
  address: string
  items: OrderItem[]
  total: string
  status: string
  // The status exactly as it is saved in the database (any capital letters, or empty).
  // Updates match on this, so they still work if the saved text is "Pending" and not "pending".
  rawStatus: string | null
  stage: string
  initial: string
}

const props = defineProps<{ search: string }>()
const emit = defineEmits<{ notice: [message: string] }>()

const orders = ref<Order[]>([])
const loading = ref(false)
const showFilter = ref(false)
const statusFilter = ref<string>('all')
const sortOrder = ref<'newest' | 'oldest'>('newest')
const showDelete = ref(false)
const deleting = ref(false)
const deleteTarget = ref<Order | null>(null)
const showDetails = ref(false)
const detailId = ref('')

// Always the newest copy of the order, so the panel changes as soon as the step changes
const detailOrder = computed(() => orders.value.find((order) => order.id === detailId.value) ?? null)

const statusOptions = [
  { value: 'all', label: 'All' },
  { value: 'pending', label: 'New orders' },
  { value: 'preparing', label: 'Preparing' },
  { value: 'ready', label: 'Ready' },
  { value: 'out_for_delivery', label: 'Out for delivery' },
  { value: 'delivered', label: 'Delivered' },
  { value: 'cancelled', label: 'Cancelled' },
]

// Order steps: pending > preparing > ready > out_for_delivery > delivered (or cancelled)
// Older status words from the old flow are shown under the closest new step.
function stageOf(status: string) {
  if (status === 'processing') return 'preparing'
  if (status === 'shipped' || status === 'confirmed') return 'out_for_delivery'
  if (['pending', 'preparing', 'ready', 'out_for_delivery', 'delivered', 'cancelled'].includes(status)) return status
  return 'pending'
}

function stageLabel(stage: string) {
  return (
    {
      pending: 'New order',
      preparing: 'Preparing',
      ready: 'Ready',
      out_for_delivery: 'Out for delivery',
      delivered: 'Delivered',
      cancelled: 'Cancelled',
    } as Record<string, string>
  )[stage] ?? stage
}

const sortOptions = [
  { value: 'newest', label: 'Newest first' },
  { value: 'oldest', label: 'Oldest first' },
] as const

const filterActive = computed(
  () => statusFilter.value !== 'all' || sortOrder.value !== 'newest',
)

const showDate = ref(false)
const dateFrom = ref('')
const dateTo = ref('')

const dateActive = computed(() => Boolean(dateFrom.value || dateTo.value))

function shortDate(value: string) {
  const date = new Date(`${value}T00:00:00`)
  return Number.isNaN(date.getTime())
    ? value
    : date.toLocaleDateString(undefined, { month: 'short', day: 'numeric', year: 'numeric' })
}

const dateLabel = computed(() => {
  if (dateFrom.value && dateTo.value) return `${shortDate(dateFrom.value)} – ${shortDate(dateTo.value)}`
  if (dateFrom.value) return `From ${shortDate(dateFrom.value)}`
  if (dateTo.value) return `Until ${shortDate(dateTo.value)}`
  return 'Date Range'
})

function resetDates() {
  dateFrom.value = ''
  dateTo.value = ''
}

const filteredOrders = computed(() => {
  let list = orders.value

  if (statusFilter.value !== 'all') {
    list = list.filter((o) => o.stage === statusFilter.value)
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
  showDetails.value = false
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
      .ilike('status', 'delivered')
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
      pending: 'mdi-bell-outline',
      preparing: 'mdi-chef-hat',
      ready: 'mdi-package-variant-closed',
      out_for_delivery: 'mdi-truck-delivery-outline',
      delivered: 'mdi-check-circle-outline',
      cancelled: 'mdi-close-circle-outline',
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
  const status = (row.status || 'pending').trim().toLowerCase()
  const items = normalizeItems(row.items, row.id)
  const customerName = 'Customer'
  const initial = customerName.charAt(0).toUpperCase()

  return {
    id: row.id,
    orderNumber,
    date,
    createdAt: row.date_created || '',
    dateTime: row.date_created
      ? new Date(row.date_created).toLocaleString(undefined, { dateStyle: 'medium', timeStyle: 'short' })
      : '—',
    userId: row.user_id || '',
    riderId: row.rider_id || '',
    riderName: row.rider_id ? 'Rider (name not found)' : 'Not assigned yet',
    customerName,
    email: null,
    address: row.address || 'No address',
    items,
    total: formatCurrency(row.total),
    status,
    rawStatus: row.status,
    stage: stageOf(status),
    initial,
  }
}

async function loadOrders(quiet = false) {
  if (!quiet) loading.value = true

  try {
    const readOrders = (columns: string) =>
      supabase.from('orders').select(columns).order('date_created', { ascending: false })

    let result = await readOrders('id, total, status, address, items, date_created, user_id, rider_id')

    // Works even if user_id / rider_id don't exist yet
    if (result.error?.code === '42703') {
      result = await readOrders('id, total, status, address, items, date_created')
    }

    if (result.error) {
      console.error('Supabase orders error:', result.error)
      throw result.error
    }

    const mapped = ((result.data || []) as unknown as OrderRow[]).map(mapOrder)
    await attachNames(mapped)
    orders.value = mapped
  } catch (error: unknown) {
    const message =
      (error as { message?: string })?.message ?? 'Could not load orders.'
    console.error('Load orders failed:', error)
    emit('notice', message)
  } finally {
    if (!quiet) loading.value = false
  }
}

// Looks up customer and rider names in the profiles table
async function attachNames(list: Order[]) {
  const ids = [...new Set(list.flatMap((o) => [o.userId, o.riderId]).filter(Boolean))]
  if (!ids.length) return

  try {
    const names = new Map<string, string>()

    for (let i = 0; i < ids.length; i += 100) {
      const { data, error } = await supabase
        .from('profiles')
        .select('id, full_name')
        .in('id', ids.slice(i, i + 100))

      if (error) throw error
      for (const row of (data || []) as { id: string; full_name: string | null }[]) {
        if (row.full_name?.trim()) names.set(row.id, row.full_name.trim())
      }
    }

    for (const order of list) {
      const customer = names.get(order.userId)
      if (customer) {
        order.customerName = customer
        order.initial = customer.charAt(0).toUpperCase()
      }
      const rider = names.get(order.riderId)
      if (rider) order.riderName = rider
    }
  } catch (error: unknown) {
    // Names are optional: the table still works without them
    console.error('Loading names failed:', error)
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

  showDetails.value = false

  loading.value = true

  try {
    // Only update if it is not already delivered, so sold is never counted twice
    const { data: updated, error } = await supabase
      .from('orders')
      .update({ status: 'delivered' })
      .eq('id', order.id)
      .or('status.is.null,status.neq.delivered')
      .select('id')

    if (error) throw error

    const target = orders.value.find((o) => o.id === order.id)
    if (target) {
      target.status = 'delivered'
      target.rawStatus = 'delivered'
      target.stage = 'delivered'
    }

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

// ---- Order steps handled by the admin ----

const busyId = ref('')
const assigning = ref(false)
const riders = ref<{ id: string; name: string }[]>([])

// How many deliveries a rider can carry at once (set on the Settings page, 10 if not set)
const riderLimit = ref(10)

async function loadRiderLimit() {
  try {
    const { data } = await supabase.from('store_settings').select('rider_max_deliveries').eq('id', 1).maybeSingle()
    const limit = Number((data as { rider_max_deliveries?: number } | null)?.rider_max_deliveries)
    if (Number.isFinite(limit) && limit > 0) riderLimit.value = Math.floor(limit)
  } catch {
    // keep the default
  }
}

// Moves an order to the next step, only if nobody changed it in the meantime.
// It matches the status exactly as saved in the database (rawStatus), so it also works
// when the saved text has capital letters or is empty.
async function advance(order: Order, fields: Record<string, unknown>, stage: string, message: string) {
  busyId.value = order.id

  try {
    let query = supabase.from('orders').update(fields).eq('id', order.id)
    query = order.rawStatus === null ? query.is('status', null) : query.eq('status', order.rawStatus)

    const { data, error } = await query.select('id')

    if (error) throw error

    if (!data || data.length === 0) {
      emit(
        'notice',
        `Order ${order.orderNumber} could not be updated. Either someone else changed it, or the database did not allow the change (your account needs a staff role). The list was refreshed.`,
      )
      await loadOrders(true)
      return false
    }

    const target = orders.value.find((o) => o.id === order.id)
    if (target) {
      target.status = String(fields.status)
      target.rawStatus = String(fields.status)
      target.stage = stage
      if (fields.rider_id) target.riderId = String(fields.rider_id)
    }

    emit('notice', message)
    return true
  } catch (error: unknown) {
    console.error('Order update failed:', error)
    const text = (error as { message?: string })?.message ?? 'Could not update the order.'
    emit(
      'notice',
      /check constraint/i.test(text)
        ? `The orders table does not allow the status "${String(fields.status)}" yet. Ask me for the SQL that allows it.`
        : text,
    )
    return false
  } finally {
    busyId.value = ''
  }
}

function acceptOrder(order: Order) {
  return advance(order, { status: 'preparing' }, 'preparing', `Order ${order.orderNumber} accepted. It is now being prepared.`)
}

async function declineOrder(order: Order) {
  if (!confirm(`Decline order ${order.orderNumber}? The customer's order will be cancelled.`)) return
  if (await advance(order, { status: 'cancelled' }, 'cancelled', `Order ${order.orderNumber} declined.`)) closePanel()
}

async function finishPreparing(order: Order) {
  if (await advance(order, { status: 'ready' }, 'ready', `Order ${order.orderNumber} is ready. Choose a driver.`)) {
    await loadRiders()
  }
}

// As soon as the open order is ready, show the riders
watch(
  () => (showDetails.value ? detailOrder.value?.stage : ''),
  (stage) => {
    if (stage === 'ready') loadRiders()
  },
)

function closePanel() {
  if (!assigning.value) showDetails.value = false
}

async function loadRiders() {
  await loadRiderLimit()

  try {
    const { data, error } = await supabase.from('profiles').select('id, full_name, role').ilike('role', 'rider')
    if (error) throw error

    riders.value = ((data || []) as { id: string; full_name: string | null }[]).map((row) => ({
      id: row.id,
      name: row.full_name?.trim() || 'Unnamed rider',
    }))
  } catch (error: unknown) {
    console.error('Loading riders failed:', error)
  }
}

// A rider can take more orders until they reach the limit of deliveries out at the same time
const riderCards = computed(() =>
  riders.value
    .map((rider) => {
      const active = orders.value.filter((o) => o.riderId === rider.id && o.stage === 'out_for_delivery').length
      return { ...rider, active, full: active >= riderLimit.value }
    })
    .sort((a, b) => a.active - b.active || a.name.localeCompare(b.name)),
)

async function assignRider(rider: { id: string; name: string }) {
  const order = detailOrder.value
  if (!order) return

  assigning.value = true

  const done = await advance(
    order,
    { status: 'out_for_delivery', rider_id: rider.id },
    'out_for_delivery',
    `Order ${order.orderNumber} assigned to ${rider.name}.`,
  )

  if (done) {
    const target = orders.value.find((o) => o.id === order.id)
    if (target) target.riderName = rider.name
    showDetails.value = false
  }

  assigning.value = false
}

function openOrder(order: Order) {
  detailId.value = order.id
  showDetails.value = true
  if (order.stage === 'ready') loadRiders()
}

// Orders changed by customers or riders show up without refreshing
let ordersChannel: ReturnType<typeof supabase.channel> | null = null

onMounted(() => {
  loadOrders()
  ordersChannel = supabase
    .channel('orders-page')
    .on('postgres_changes', { event: '*', schema: 'public', table: 'orders' }, () => loadOrders(true))
    .subscribe()
})

onBeforeUnmount(() => {
  if (ordersChannel) supabase.removeChannel(ordersChannel)
})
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

.preparing {
  background: #fff7c9;
  color: #c68b00;
  border: 1px solid #f8df69;
}

.ready {
  background: #e0edff;
  color: #1459df;
  border: 1px solid #c1dcff;
}

.out_for_delivery {
  background: #f0e2ff;
  color: #7b2fd0;
  border: 1px solid #dcc0f8;
}

.cancelled {
  background: #f1f3f6;
  color: #62738d;
  border: 1px solid #dfe5ec;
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

/* Date range dropdown */
.date-menu { min-width: 260px; }

.date-field {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 12px;
}

.date-field span {
  color: #355173;
  font-size: 14px;
  font-weight: 700;
}

.date-field input {
  height: 44px;
  padding: 0 12px;
  border: 1px solid #d0d9e4;
  border-radius: 10px;
  background: #fff;
  color: #0a1830;
  font: inherit;
  font-size: 15px;
  font-weight: 600;
}

.date-field input:focus {
  border-color: #d42e40;
  outline: none;
}

.date-warning {
  margin: 0 0 4px;
  color: #d42e40;
  font-size: 13px;
  font-weight: 600;
}

/* Order details dialog */
.details-card {
  overflow: hidden;
  border-radius: 20px;
}

.details-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 18px 24px;
  background: #d9323f;
  color: #fff;
}

.details-header h3 {
  margin: 0;
  font-size: 20px;
}

.details-header small {
  color: rgba(255, 255, 255, 0.85);
  font-size: 14px;
}

.details-header .status {
  background: #fff;
}

.details-body {
  padding: 22px 24px 24px;
}

.details-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px 20px;
  margin-bottom: 22px;
}

.details-grid .wide {
  grid-column: 1 / -1;
}

.details-grid strong {
  color: #081d3d;
  font-size: 16px;
}

.details-body .filter-label {
  margin: 0 0 6px;
}

.details-items {
  margin-bottom: 16px;
  padding: 6px 14px;
  border: 1px solid #dfe5ec;
  border-radius: 12px;
  background: #fafbfc;
}

.details-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 10px 0;
  border-bottom: 1px solid #e8ecf1;
  color: #2f496b;
  font-size: 15px;
}

.details-item:last-child {
  border-bottom: 0;
}

.details-item b {
  color: #081d3d;
  white-space: nowrap;
}

.details-none {
  margin: 10px 0;
  color: #62738d;
}

.details-total {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
  color: #355173;
  font-size: 16px;
  font-weight: 700;
}

.details-total strong {
  color: #d52d40;
  font-size: 24px;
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

/* Manage button (one button per row) */
.order-toolbar .manage-btn,
.manage-btn {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  height: 38px;
  padding: 0 12px 0 16px;
  border: 1px solid #d0d9e4;
  border-radius: 10px;
  background: #fff;
  color: #0a1830;
  font: inherit;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
}

.manage-btn:hover { border-color: #d42e40; background: #fff5f6; color: #d42e40; }

/* Slide-in order panel */
.panel-overlay { position: fixed; inset: 0; z-index: 1400; background: rgba(7, 29, 60, 0.35); }

.order-drawer {
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  z-index: 1500;
  display: flex;
  flex-direction: column;
  width: min(480px, 100vw);
  background: #fff;
  box-shadow: -12px 0 32px rgba(11, 32, 62, 0.18);
}

.drawer-header { display: flex; align-items: flex-start; justify-content: space-between; gap: 16px; padding: 22px 24px; background: #d9323f; color: #fff; }
.drawer-header h3 { margin: 0; font-size: 22px; }
.drawer-header p { margin: 4px 0 0; color: rgba(255, 255, 255, 0.88); font-size: 14px; }
.drawer-close { display: grid; flex: 0 0 36px; place-items: center; width: 36px; height: 36px; border: 0; border-radius: 50%; background: rgba(255, 255, 255, 0.18); color: #fff; cursor: pointer; }
.drawer-close:hover { background: rgba(255, 255, 255, 0.3); }
.drawer-body { display: flex; flex: 1; flex-direction: column; gap: 18px; padding: 24px; overflow-y: auto; }
.drawer-footer { display: flex; padding: 18px 24px; border-top: 1px solid #e1e6ec; background: #fafbfc; }
.cancel-btn { flex: 1; height: 48px; border: 1px solid #d0d9e4; border-radius: 10px; background: #fff; color: #0a1830; font-size: 15px; font-weight: 700; cursor: pointer; }
.cancel-btn:hover { background: #f2f4f7; }

.panel-slide-enter-active, .panel-slide-leave-active { transition: transform 0.28s ease; }
.panel-slide-enter-from, .panel-slide-leave-to { transform: translateX(100%); }
.panel-fade-enter-active, .panel-fade-leave-active { transition: opacity 0.28s ease; }
.panel-fade-enter-from, .panel-fade-leave-to { opacity: 0; }

.panel-status { align-self: flex-start; }
.info-block strong { display: block; color: #081d3d; font-size: 16px; }
.info-block small { display: block; margin-top: 3px; color: #62738d; font-size: 14px; }
.info-block .filter-label { margin: 0 0 6px; }
.next-step { padding: 16px; border: 1px solid #f4c3c9; border-radius: 14px; background: #fff5f6; }
.next-step .filter-label { margin: 0 0 8px; }
.step-text { margin: 0 0 12px; color: #2f496b; font-size: 15px; line-height: 1.5; }
.step-btn.wide { display: block; width: 100%; height: 46px; margin-top: 10px; font-size: 15px; }

/* Order step buttons */
.row-actions {
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
}

.row-actions .step-btn,
.step-btn {
  width: auto;
  height: 36px;
  padding: 0 14px;
  border: 0;
  border-radius: 10px;
  color: #fff;
  font: inherit;
  font-size: 14px;
  font-weight: 700;
  white-space: nowrap;
  cursor: pointer;
}

.row-actions .step-btn.accept,
.step-btn.accept { background: #009a48; }
.row-actions .step-btn.accept:hover,
.step-btn.accept:hover { background: #008a40; }
.row-actions .step-btn.assign,
.step-btn.assign { background: #d42e40; }
.row-actions .step-btn.assign:hover,
.step-btn.assign:hover { background: #bd2636; }
.row-actions .step-btn.decline,
.step-btn.decline { border: 1px solid #e999a3; background: #fff; color: #d42e40; }
.row-actions .step-btn.decline:hover,
.step-btn.decline:hover { background: #fff5f6; }
.step-btn:disabled { cursor: not-allowed; opacity: .5; }

.rider-line { display: flex; align-items: center; gap: 5px; }

.rider-list { display: flex; flex-direction: column; gap: 10px; margin-bottom: 8px; }

.rider-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 12px 14px;
  border: 1px solid #dfe5ec;
  border-radius: 12px;
  background: #fff;
}

.rider-card.busy { background: #fafbfc; }
.rider-card strong { display: block; color: #081d3d; font-size: 16px; }
.rider-card small { display: block; margin-top: 3px; font-size: 13px; font-weight: 600; }
.free-text { color: #009a48; }
.busy-text { color: #df5b00; }
.filter-reset:disabled { cursor: not-allowed; opacity: .5; }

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
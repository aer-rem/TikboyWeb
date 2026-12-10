<template>
  <section class="customers-page">
    <v-progress-linear v-if="loading" color="#d1283a" indeterminate class="page-loader" />

    <div class="customer-stats">
      <article v-for="stat in stats" :key="stat.label">
        <p>{{ stat.label }}</p>
        <strong>{{ stat.value }}</strong>
        <small :class="stat.positive ? 'positive' : ''">{{ stat.note }}</small>
      </article>
    </div>

    <article v-if="iAmAdmin" class="pw-panel">
      <div class="pw-head">
        <h2>Password requests</h2>
        <span v-if="pendingRequests.length" class="pw-count">{{ pendingRequests.length }} waiting</span>
        <button v-if="!pwCollapsed" type="button" class="pw-refresh" :disabled="pwLoading" @click="loadRequests">
          <v-icon icon="mdi-refresh" size="18" /> {{ pwLoading ? 'Checking...' : 'Refresh' }}
        </button>
        <button
          type="button"
          :class="['pw-toggle', { alone: pwCollapsed }]"
          :aria-expanded="!pwCollapsed"
          :title="pwCollapsed ? 'Show password requests' : 'Minimize password requests'"
          @click="togglePwPanel"
        >
          <v-icon :icon="pwCollapsed ? 'mdi-chevron-down' : 'mdi-chevron-up'" size="20" />
          {{ pwCollapsed ? '' : '' }}
        </button>
      </div>

      <template v-if="!pwCollapsed">

      <p v-if="!pwReady" class="pw-error" role="alert">
        One-time setup needed: run <strong>password-requests.sql</strong> in the Supabase SQL editor, then refresh this page.
      </p>
      <p v-else-if="pwError" class="pw-error" role="alert">{{ pwError }}</p>

      <p v-if="pendingRequests.length" class="pw-help">
        These people forgot their password and chose a new one. Before you approve, make sure it is really them (call or message them).
        Approving lets them log in with the password they chose.
      </p>
      <p v-else-if="pwReady && !pwError" class="pw-none">No requests are waiting.</p>

      <ul v-if="pendingRequests.length" class="pw-list">
        <li v-for="request in pendingRequests" :key="request.id">
          <div class="pw-who">
            <b>{{ request.initial }}</b>
            <div>
              <strong>{{ request.name }}</strong>
              <small>{{ request.email }} · <span class="cap">{{ request.role }}</span></small>
              <small>Requested {{ request.when }}</small>
            </div>
          </div>
          <div class="pw-actions">
            <button type="button" class="pw-reject" :disabled="decidingId === request.id" @click="decideRequest(request, false)">
              Don't approve
            </button>
            <button
              type="button"
              class="pw-approve"
              :disabled="decidingId === request.id || request.userId === myId"
              :title="request.userId === myId ? 'Another admin has to approve your own request' : ''"
              @click="decideRequest(request, true)"
            >
              {{ decidingId === request.id ? 'Working...' : 'Approve' }}
            </button>
          </div>
        </li>
      </ul>

      <div v-if="handledRequests.length" class="pw-handled">
        <p class="section-label">Recently handled</p>
        <ul>
          <li v-for="request in handledRequests" :key="request.id">
            <span>{{ request.name }}</span>
            <span :class="['pw-status', request.status]">{{ request.status === 'approved' ? 'Approved' : 'Not approved' }}</span>
            <small>{{ request.when }}</small>
          </li>
        </ul>
      </div>
          </template>
    </article>

    <article class="customer-panel">
      <div class="panel-head">
        <h2>User List</h2>

        <v-menu v-model="showFilter" location="bottom end" offset="8">
          <template #activator="{ props: menuProps }">
            <button v-bind="menuProps" type="button" :class="['filter-button', { selected: roleFilter !== 'all' }]">
              <v-icon icon="mdi-filter-outline" />
              {{ filterLabel }}
              <v-icon :icon="showFilter ? 'mdi-chevron-up' : 'mdi-chevron-down'" size="18" />
            </button>
          </template>

          <div class="filter-menu">
            <p class="filter-label">Show</p>
            <button
              v-for="option in filterOptions"
              :key="option.value"
              type="button"
              :class="['filter-option', { active: roleFilter === option.value }]"
              @click="chooseFilter(option.value)"
            >
              <span>{{ option.label }}</span>
              <v-icon v-if="roleFilter === option.value" icon="mdi-check" size="18" />
            </button>
          </div>
        </v-menu>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Customer</th>
              <th>Email</th>
              <th>Role</th>
              <th>Orders</th>
              <th>Total Spent</th>
              <th>Status</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="customer in filteredCustomers" :key="customer.id">
              <td>
                <div class="customer-name">
                  <b>{{ customer.initial }}</b>
                  <div>
                    <strong>{{ customer.name }}</strong>
                    <small>Updated {{ customer.updated }}</small>
                  </div>
                </div>
              </td>
              <td>{{ customer.email || '—' }}</td>
              <td><span class="role-pill">{{ customer.role }}</span></td>
              <td class="orders">{{ customer.orders }}</td>
              <td class="spent">{{ customer.spent }}</td>
              <td>
                <span v-if="customer.isStaff" class="no-status">—</span>
                <span v-else :class="['status', customer.status.toLowerCase()]">{{ customer.status }}</span>
              </td>
              <td>
                <div class="actions">
                  <button aria-label="View customer" title="View details" @click="openDetails(customer.id)">
                    <v-icon icon="mdi-eye-outline" />
                  </button>
                  <button
                    aria-label="Send a message"
                    title="Send a message"
                    :disabled="customer.id === myId"
                    @click="openChat(customer.id)"
                  >
                    <v-icon icon="mdi-message-outline" />
                  </button>
                </div>
              </td>
            </tr>
            <tr v-if="!loading && !filteredCustomers.length">
              <td class="empty" colspan="7">
                {{ customers.length ? 'No users match your search.' : 'No users found yet.' }}
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </article>

    <!-- USER DETAILS SLIDE-IN PANEL -->
    <Teleport to="body">
      <v-theme-provider theme="light">
        <Transition name="panel-fade">
          <div v-if="selected" class="panel-overlay" @click="closeDetails" />
        </Transition>

        <Transition name="panel-slide">
          <aside v-if="selected" class="details-drawer" role="dialog" aria-label="User details">
            <header class="drawer-header">
              <div class="drawer-person">
                <b>{{ selected.initial }}</b>
                <div>
                  <h3>{{ selected.name }}</h3>
                  <p>{{ selected.email || 'No email on file' }}</p>
                </div>
              </div>
              <button class="drawer-close" type="button" aria-label="Close details" @click="closeDetails">
                <v-icon icon="mdi-close" />
              </button>
            </header>

            <div class="drawer-body">
              <div class="chip-row">
                <span class="role-pill">{{ selected.role }}</span>
                <span v-if="!selected.isStaff" :class="['status', selected.status.toLowerCase()]">{{ selected.status }}</span>
              </div>

              <div v-if="selected.isRider" class="mini-stats">
                <div><span>Delivered</span><strong>{{ riderDeliveries.length }}</strong></div>
                <div><span>Still on the way</span><strong>{{ riderActive }}</strong></div>
                <div class="wide"><span>Value of delivered orders</span><strong>{{ riderDeliveredValue }}</strong></div>
              </div>

              <div v-if="!selected.isStaff" class="mini-stats">
                <div><span>Orders</span><strong>{{ selected.orders }}</strong></div>
                <div><span>Total spent</span><strong>{{ selected.spent }}</strong></div>
                <div><span>Avg. order</span><strong>{{ selectedAverage }}</strong></div>
                <div><span>Last order</span><strong>{{ selectedLastOrder }}</strong></div>
              </div>

              <section>
                <p class="section-label">Account</p>
                <dl class="info-list">
                  <div><dt>Full name</dt><dd>{{ selected.name }}</dd></div>
                  <div><dt>Email</dt><dd>{{ selected.email || '—' }}</dd></div>
                  <div><dt>Role</dt><dd class="cap">{{ selected.role }}</dd></div>
                  <div><dt>Profile updated</dt><dd>{{ selected.updated }}</dd></div>
                  <div><dt>User ID</dt><dd class="mono">{{ selected.id }}</dd></div>
                </dl>

                <div v-if="canEditRole" class="role-editor">
                  <label for="role-select">Change role</label>
                  <div class="role-row">
                    <select id="role-select" v-model="roleDraft" :disabled="savingRole">
                      <option v-for="option in roleOptions" :key="option.value" :value="option.value">{{ option.label }}</option>
                    </select>
                    <button type="button" class="role-save" :disabled="savingRole || !roleChanged" @click="saveRole">
                      {{ savingRole ? 'Saving...' : 'Save role' }}
                    </button>
                  </div>
                  <small>Only admins can change roles. Choose Admin to let this person manage the shop too.</small>
                </div>
              </section>

              <section v-if="selected.isRider">
                <p class="section-label">Delivered orders</p>
                <p v-if="!riderDeliveries.length" class="muted">
                  No delivered orders are linked to this rider yet.
                </p>
                <ul v-else class="order-list rider-list">
                  <li v-for="order in riderDeliveries" :key="order.id">
                    <div>
                      <strong>{{ order.customer }}</strong>
                      <small>ORD-{{ order.id.slice(0, 8).toUpperCase() }} · {{ formatDay(order.date_created) }}</small>
                    </div>
                    <span class="o-status delivered">delivered</span>
                    <b>{{ formatCurrency(Number(order.total) || 0) }}</b>
                  </li>
                </ul>
              </section>

              <section v-if="!selected.isStaff">
                <p class="section-label">Recent orders</p>
                <p v-if="!selectedOrders.length" class="muted">This user has not placed any orders yet.</p>
                <ul v-else class="order-list">
                  <li v-for="order in selectedOrders" :key="order.id">
                    <div>
                      <strong>ORD-{{ order.id.slice(0, 8).toUpperCase() }}</strong>
                      <small>{{ formatDay(order.date_created) }}</small>
                    </div>
                    <span :class="['o-status', (order.status || 'pending').toLowerCase()]">{{ order.status || 'pending' }}</span>
                    <b>{{ formatCurrency(Number(order.total) || 0) }}</b>
                  </li>
                </ul>
              </section>
            </div>

            <footer class="drawer-footer">
              <button class="close-btn" type="button" @click="closeDetails">Close</button>
              <button v-if="selected.id !== myId" class="msg-btn" type="button" @click="openChat(selected.id)">
                <v-icon icon="mdi-message-outline" size="18" /> Send message
              </button>
            </footer>
          </aside>
        </Transition>

        <!-- SEND A MESSAGE PANEL -->
        <Transition name="panel-fade">
          <div v-if="chatUser" class="panel-overlay chat-overlay" @click="closeChat" />
        </Transition>

        <Transition name="panel-slide">
          <aside v-if="chatUser" class="details-drawer chat-drawer" role="dialog" aria-label="Send a message">
            <header class="drawer-header">
              <div class="drawer-person">
                <b>{{ chatUser.initial }}</b>
                <div>
                  <h3>{{ chatUser.name }}</h3>
                  <p><span class="cap">{{ chatUser.role }}</span><template v-if="chatUser.email"> · {{ chatUser.email }}</template></p>
                </div>
              </div>
              <button class="drawer-close" type="button" aria-label="Close messages" @click="closeChat">
                <v-icon icon="mdi-close" />
              </button>
            </header>

            <div ref="chatBox" class="chat-body">
              <p v-if="chatLoading" class="muted">Loading messages...</p>
              <p v-else-if="chatError" class="chat-error" role="alert">{{ chatError }}</p>
              <p v-else-if="!chatItems.length" class="muted">No messages yet. Write the first one below.</p>

              <div v-for="item in chatItems" :key="item.id" :class="['bubble-row', { mine: item.mine }]">
                <div class="bubble">
                  <span>{{ item.text }}</span>
                  <small>{{ item.time }}</small>
                </div>
              </div>
            </div>

            <form class="chat-form" @submit.prevent="sendChat">
              <textarea
                v-model="chatText"
                rows="2"
                placeholder="Write a message..."
                aria-label="Message"
                :disabled="chatSending"
                @keydown.enter.exact.prevent="sendChat"
              />
              <button type="submit" class="chat-send" :disabled="chatSending || !chatText.trim()">
                <v-icon icon="mdi-send" size="18" /> {{ chatSending ? 'Sending...' : 'Send' }}
              </button>
            </form>
          </aside>
        </Transition>
      </v-theme-provider>
    </Teleport>
  </section>
</template>

<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { supabase } from '@/lib/supabaseClient'

type ProfileRow = {
  id: string
  full_name: string | null
  email?: string | null
  role: string | null
  updated_at: string | null
}

type OrderRow = {
  id: string
  date_created: string | null
  rider_id?: string | null
  user_id: string | null
  total: number | string | null
  status: string | null
}

type Customer = {
  id: string
  initial: string
  name: string
  email: string
  role: string
  updated: string
  orders: number
  spentValue: number
  spent: string
  status: 'VIP' | 'Regular' | 'New'
  isStaff: boolean
  isRider: boolean
}

const props = defineProps<{ search: string }>()
const emit = defineEmits<{ notice: [message: string] }>()

// Roles that belong to the team, not to shoppers (no VIP / Regular / New label for them)
const STAFF_ROLES = new Set(['admin', 'owner', 'employee', 'staff', 'manager', 'rider'])
// A customer is VIP with this many orders or this much spent
const VIP_MIN_ORDERS = 10
const VIP_MIN_SPENT = 5000

const showFilter = ref(false)
const roleFilter = ref<'all' | 'customers' | 'employees'>('all')
const loading = ref(false)
const customers = ref<Customer[]>([])
const ordersByUser = ref<Record<string, OrderRow[]>>({})
const ordersByRider = ref<Record<string, OrderRow[]>>({})
const selectedId = ref<string | null>(null)

function formatCurrency(value: number) {
  return `₱${value.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`
}

function formatMonth(value: string | null) {
  if (!value) return '—'
  const date = new Date(value)
  return Number.isNaN(date.getTime())
    ? '—'
    : date.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
}

function customerStatus(orders: number, spent: number): Customer['status'] {
  if (orders >= VIP_MIN_ORDERS || spent >= VIP_MIN_SPENT) return 'VIP'
  if (orders === 0) return 'New'
  return 'Regular'
}

// Reads every row of a table, 1000 at a time (Supabase's page limit)
async function readAll<T>(table: string, columns: string): Promise<T[]> {
  const rows: T[] = []

  for (let from = 0; ; from += 1000) {
    const { data, error } = await supabase
      .from(table)
      .select(columns)
      .range(from, from + 999)

    if (error) throw error

    const page = (data || []) as unknown as T[]
    rows.push(...page)
    if (page.length < 1000) return rows
  }
}

// Uses the email column when it exists, and works without it until you add it
async function readProfiles() {
  try {
    return await readAll<ProfileRow>('profiles', 'id, full_name, email, role, updated_at')
  } catch (error: unknown) {
    if ((error as { code?: string })?.code === '42703') {
      return readAll<ProfileRow>('profiles', 'id, full_name, role, updated_at')
    }
    throw error
  }
}

// Uses the rider_id column when it exists
async function readOrders() {
  try {
    return await readAll<OrderRow>('orders', 'id, user_id, rider_id, total, status, date_created')
  } catch (error: unknown) {
    if ((error as { code?: string })?.code === '42703') {
      return readAll<OrderRow>('orders', 'id, user_id, total, status, date_created')
    }
    throw error
  }
}

async function loadCustomers() {
  loading.value = true

  try {
    const [profiles, orders] = await Promise.all([
      readProfiles(),
      readOrders(),
    ])

    // Orders and money spent per customer (orders.user_id = profiles.id)
    const orderCount = new Map<string, number>()
    const spentTotal = new Map<string, number>()

    const grouped: Record<string, OrderRow[]> = {}
    for (const order of orders) {
      if (!order.user_id) continue
      ;(grouped[order.user_id] ||= []).push(order)
    }
    ordersByUser.value = grouped

    const byRider: Record<string, OrderRow[]> = {}
    for (const order of orders) {
      if (!order.rider_id) continue
      ;(byRider[order.rider_id] ||= []).push(order)
    }
    ordersByRider.value = byRider

    for (const order of orders) {
      if (!order.user_id) continue

      const status = (order.status || '').trim().toLowerCase()
      if (status === 'cancelled') continue

      orderCount.set(order.user_id, (orderCount.get(order.user_id) || 0) + 1)

      // Every order that is not cancelled counts toward Total Spent
      spentTotal.set(order.user_id, (spentTotal.get(order.user_id) || 0) + (Number(order.total) || 0))
    }

    customers.value = profiles
      .map((profile) => {
        const name = (profile.full_name || '').trim() || 'Unnamed customer'
        const orderTotal = orderCount.get(profile.id) || 0
        const spent = spentTotal.get(profile.id) || 0

        return {
          id: profile.id,
          initial: name.charAt(0).toUpperCase(),
          name,
          email: (profile.email || '').trim(),
          role: (profile.role || 'customer').trim() || 'customer',
          updated: formatMonth(profile.updated_at),
          orders: orderTotal,
          spentValue: spent,
          spent: formatCurrency(spent),
          status: customerStatus(orderTotal, spent),
          isStaff: STAFF_ROLES.has((profile.role || '').trim().toLowerCase()),
          isRider: (profile.role || '').trim().toLowerCase() === 'rider',
        }
      })
      .sort((a, b) => b.spentValue - a.spentValue || a.name.localeCompare(b.name))
  } catch (error: unknown) {
    console.error('Load customers failed:', error)
    emit('notice', (error as { message?: string })?.message ?? 'Could not load customers.')
  } finally {
    loading.value = false
  }
}

const stats = computed(() => {
  // Shoppers only for the customer numbers; employees are counted in Total Users
  const shoppers = customers.value.filter((customer) => !customer.isStaff)
  const total = shoppers.length
  const vip = shoppers.filter((customer) => customer.status === 'VIP').length
  const spent = shoppers.reduce((sum, customer) => sum + customer.spentValue, 0)
  const repeat = shoppers.filter((customer) => customer.orders >= 2).length
  const percent = (value: number) => (total ? `${((value / total) * 100).toFixed(1)}%` : '0%')
  const team = customers.value.length - total

  return [
    { label: 'Total Users', value: String(customers.value.length), note: `${total} customers · ${team} team`, positive: false },
    { label: 'VIP Customers', value: String(vip), note: `${percent(vip)} of customers`, positive: false },
    { label: 'Avg. Lifetime Value', value: formatCurrency(total ? spent / total : 0), note: 'Per customer', positive: false },
    { label: 'Retention Rate', value: total ? `${Math.round((repeat / total) * 100)}%` : '0%', note: 'Customers with 2+ orders', positive: repeat > 0 },
  ]
})

const filterOptions = computed(() => [
  { value: 'all' as const, label: 'All users', count: customers.value.length },
  { value: 'customers' as const, label: 'Customers', count: customers.value.filter((c) => !c.isStaff).length },
  { value: 'employees' as const, label: 'Employees', count: customers.value.filter((c) => c.isStaff).length },
])

const filterLabel = computed(
  () => filterOptions.value.find((option) => option.value === roleFilter.value)?.label ?? 'All users',
)

function chooseFilter(value: 'all' | 'customers' | 'employees') {
  roleFilter.value = value
  showFilter.value = false
}

const filteredCustomers = computed(() => {
  const list = customers.value.filter((customer) =>
    roleFilter.value === 'all' ? true : roleFilter.value === 'employees' ? customer.isStaff : !customer.isStaff,
  )

  const query = props.search.toLowerCase().trim()
  if (!query) return list

  return list.filter((customer) =>
    `${customer.name} ${customer.email} ${customer.role} ${customer.status}`.toLowerCase().includes(query),
  )
})

const notice = (message: string) => emit('notice', message)

function formatDay(value: string | null) {
  if (!value) return '—'
  const date = new Date(value)
  return Number.isNaN(date.getTime())
    ? '—'
    : date.toLocaleDateString(undefined, { month: 'short', day: 'numeric', year: 'numeric' })
}

const selected = computed(() => customers.value.find((customer) => customer.id === selectedId.value) || null)

// Newest first; cancelled orders are listed (with their status) but not counted in the totals above
const selectedOrders = computed(() => {
  if (!selected.value) return []
  return [...(ordersByUser.value[selected.value.id] || [])]
    .sort((a, b) => new Date(b.date_created || 0).getTime() - new Date(a.date_created || 0).getTime())
    .slice(0, 10)
})

const selectedAverage = computed(() =>
  selected.value && selected.value.orders ? formatCurrency(selected.value.spentValue / selected.value.orders) : '—',
)

const selectedLastOrder = computed(() => {
  const first = selectedOrders.value.find((order) => (order.status || '').trim().toLowerCase() !== 'cancelled')
  return first ? formatDay(first.date_created) : '—'
})

const isDelivered = (order: OrderRow) => (order.status || '').trim().toLowerCase() === 'delivered'

const riderOrders = computed(() => (selected.value?.isRider ? ordersByRider.value[selected.value.id] || [] : []))

const riderDeliveries = computed(() =>
  riderOrders.value
    .filter(isDelivered)
    .sort((a, b) => new Date(b.date_created || 0).getTime() - new Date(a.date_created || 0).getTime())
    .map((order) => ({
      ...order,
      customer: customers.value.find((customer) => customer.id === order.user_id)?.name || 'Unknown customer',
    })),
)

const riderActive = computed(
  () => riderOrders.value.filter((order) => !isDelivered(order) && (order.status || '').trim().toLowerCase() !== 'cancelled').length,
)

const riderDeliveredValue = computed(() =>
  formatCurrency(riderDeliveries.value.reduce((sum, order) => sum + (Number(order.total) || 0), 0)),
)

function openDetails(id: string) {
  selectedId.value = id
}

function closeDetails() {
  selectedId.value = null
}

/* ---------- who is logged in, and changing roles (admins only) ---------- */

const myId = ref('')
const myRole = ref('')
const iAmAdmin = computed(() => ['admin', 'owner'].includes(myRole.value))

async function loadMe() {
  try {
    const { data } = await supabase.auth.getUser()
    if (!data.user) return
    myId.value = data.user.id

    const { data: row } = await supabase.from('profiles').select('role').eq('id', data.user.id).maybeSingle()
    myRole.value = String((row as { role?: string | null } | null)?.role ?? '').trim().toLowerCase()
  } catch (error: unknown) {
    console.error('Could not read my account:', error)
  }
}

const baseRoles = [
  { value: 'customer', label: 'Customer' },
  { value: 'employee', label: 'Employee' },
  { value: 'rider', label: 'Rider' },
  { value: 'admin', label: 'Admin' },
]

const roleDraft = ref('')
const savingRole = ref(false)

// An account with another role word (staff, manager...) keeps it in the list
const roleOptions = computed(() => {
  const current = (selected.value?.role || '').trim().toLowerCase()
  if (current && !baseRoles.some((role) => role.value === current)) {
    return [{ value: current, label: current.charAt(0).toUpperCase() + current.slice(1) }, ...baseRoles]
  }
  return baseRoles
})

watch(
  selected,
  (user) => {
    roleDraft.value = user ? user.role.trim().toLowerCase() : ''
  },
  { immediate: true },
)

const canEditRole = computed(() => iAmAdmin.value && !!selected.value && selected.value.id !== myId.value)
const roleChanged = computed(
  () => !!selected.value && !!roleDraft.value && roleDraft.value !== selected.value.role.trim().toLowerCase(),
)

async function saveRole() {
  const user = selected.value
  const role = roleDraft.value
  if (!user || !role || !roleChanged.value) return

  const wasAdmin = ['admin', 'owner'].includes(user.role.trim().toLowerCase())
  if (role === 'admin' && !confirm(`Make ${user.name} an admin? They will be able to manage orders, inventory, users and settings.`)) return
  if (wasAdmin && role !== 'admin' && !confirm(`Remove admin access from ${user.name}?`)) return

  savingRole.value = true

  try {
    const { data, error } = await supabase.from('profiles').update({ role }).eq('id', user.id).select('id')
    if (error) throw error

    if (!data || !data.length) {
      throw new Error('The role was not changed. Run user-roles.sql in Supabase (only admins may change roles), then try again.')
    }

    emit('notice', `${user.name} is now ${role}.`)
    await loadCustomers()
  } catch (error: unknown) {
    console.error('Change role failed:', error)
    emit('notice', (error as { message?: string })?.message ?? 'Could not change the role.')
    roleDraft.value = user.role.trim().toLowerCase()
  } finally {
    savingRole.value = false
  }
}

/* ---------- sending a message to a user ---------- */

type ChatItem = { id: string; text: string; mine: boolean; time: string; at: number }

const STAFF_TABLE = 'staff_messages'
const SUPPORT_TABLE = 'support_messages'
// A support_messages row whose sender is the shop team is our own reply
const STAFF_SENDER = /admin|staff|support|owner|manager|employee|agent|store|shop|business|tikboy|seller|rider/i
const ZONE_AT_END = /(Z|[+-]\d{2}(:?\d{2})?)$/i

const chatId = ref<string | null>(null)
const chatUser = computed(() => customers.value.find((customer) => customer.id === chatId.value) || null)
const chatItems = ref<ChatItem[]>([])
const chatLoading = ref(false)
const chatError = ref('')
const chatText = ref('')
const chatSending = ref(false)
const chatBox = ref<HTMLElement | null>(null)

// The customer app saves times without a timezone (already local time), so those are read as local time
function readTime(value: unknown) {
  let text = String(value ?? '').trim()
  if (!text) return 0
  if (/^\d{4}-\d{2}-\d{2}[ T]\d{2}:\d{2}/.test(text) && !ZONE_AT_END.test(text)) text = text.replace(' ', 'T')
  const time = new Date(text).getTime()
  return Number.isNaN(time) ? 0 : time
}

function showTime(at: number) {
  return at
    ? new Date(at).toLocaleString(undefined, { month: 'short', day: 'numeric', hour: 'numeric', minute: '2-digit' })
    : ''
}

function localStamp() {
  const d = new Date()
  const p = (n: number, size = 2) => String(n).padStart(size, '0')
  return `${d.getFullYear()}-${p(d.getMonth() + 1)}-${p(d.getDate())}T${p(d.getHours())}:${p(d.getMinutes())}:${p(d.getSeconds())}.${p(d.getMilliseconds(), 3)}`
}

function scrollChat() {
  nextTick(() => {
    if (chatBox.value) chatBox.value.scrollTop = chatBox.value.scrollHeight
  })
}

async function openChat(id: string) {
  if (!id || id === myId.value) return

  chatId.value = id
  chatItems.value = []
  chatText.value = ''
  chatError.value = ''
  chatLoading.value = true

  try {
    const user = customers.value.find((customer) => customer.id === id)
    if (!user) throw new Error('This user was not found.')

    if (user.isStaff) {
      if (!myId.value) await loadMe()

      const { data, error } = await supabase
        .from(STAFF_TABLE)
        .select('*')
        .or(`and(sender_id.eq.${myId.value},recipient_id.eq.${id}),and(sender_id.eq.${id},recipient_id.eq.${myId.value})`)
        .order('created_at', { ascending: true })

      if (error) throw error

      chatItems.value = ((data || []) as Record<string, unknown>[]).map((row) => {
        const at = readTime(row.created_at)
        return { id: `s-${String(row.id)}`, text: String(row.body ?? ''), mine: row.sender_id === myId.value, time: showTime(at), at }
      })

      // Messages they sent are now read
      await supabase.from(STAFF_TABLE).update({ is_read: true }).eq('sender_id', id).eq('recipient_id', myId.value).eq('is_read', false)
    } else {
      const { data, error } = await supabase.from(SUPPORT_TABLE).select('*').eq('user_id', id)
      if (error) throw error

      const items: ChatItem[] = []
      for (const row of (data || []) as Record<string, unknown>[]) {
        const at = readTime(row.created_at)
        const text = String(row.message ?? row.content ?? row.text ?? row.body ?? '').trim()
        const mine = STAFF_SENDER.test(String(row.sender ?? ''))
        if (text) items.push({ id: `c-${String(row.id)}`, text, mine, time: showTime(at), at })

        // A reply saved on the customer's own row
        const reply = String(row.reply ?? '').trim()
        if (reply) {
          const replyAt = readTime(row.replied_at) || at
          items.push({ id: `r-${String(row.id)}`, text: reply, mine: true, time: showTime(replyAt), at: replyAt })
        }
      }
      chatItems.value = items.sort((a, b) => a.at - b.at)
    }
  } catch (error: unknown) {
    console.error('Load chat failed:', error)
    chatError.value = (error as { message?: string })?.message ?? 'Could not load the messages.'
  } finally {
    chatLoading.value = false
    scrollChat()
  }
}

function closeChat() {
  if (!chatSending.value) chatId.value = null
}

async function sendChat() {
  const user = chatUser.value
  const text = chatText.value.trim()
  if (!user || !text || chatSending.value) return

  chatSending.value = true

  try {
    if (user.isStaff) {
      if (!myId.value) await loadMe()

      const { data, error } = await supabase
        .from(STAFF_TABLE)
        .insert({ sender_id: myId.value, recipient_id: user.id, body: text })
        .select('*')

      if (error) throw error
      if (!data || !data.length) throw new Error('The message was not sent. Run staff-messages.sql in Supabase, then try again.')

      const row = data[0] as Record<string, unknown>
      const at = readTime(row.created_at) || Date.now()
      chatItems.value = [...chatItems.value, { id: `s-${String(row.id)}`, text, mine: true, time: showTime(at), at }]
    } else {
      // Use the same sender word and time style the Messages page uses for the shop's replies
      const { data: sample } = await supabase.from(SUPPORT_TABLE).select('*').order('created_at', { ascending: false }).limit(30)
      const rows = (sample || []) as Record<string, unknown>[]
      const earlier = rows.find((row) => STAFF_SENDER.test(String(row.sender ?? '')))
      const sender = earlier ? String(earlier.sender) : 'admin'
      const times = rows.map((row) => String(row.created_at ?? '').trim()).filter(Boolean)
      const localTimes = times.length > 0 && !times.some((time) => ZONE_AT_END.test(time))

      const { data, error } = await supabase
        .from(SUPPORT_TABLE)
        .insert({
          user_id: user.id,
          sender,
          user_name: 'Admin',
          message: text,
          ...(localTimes ? { created_at: localStamp() } : {}),
        })
        .select('*')

      if (error) throw error
      if (!data || !data.length) throw new Error('The message was not sent. Run support-messages-setup.sql in Supabase, then try again.')

      const row = data[0] as Record<string, unknown>
      const at = readTime(row.created_at) || Date.now()
      chatItems.value = [...chatItems.value, { id: `c-${String(row.id)}`, text, mine: true, time: showTime(at), at }]

      // The customer's earlier messages now count as answered
      await supabase.from(SUPPORT_TABLE).update({ replied: true, replied_at: new Date().toISOString(), is_read: true }).eq('user_id', user.id)
    }

    chatText.value = ''
    chatError.value = ''
    scrollChat()
  } catch (error: unknown) {
    console.error('Send message failed:', error)
    emit('notice', (error as { message?: string })?.message ?? 'Could not send the message.')
  } finally {
    chatSending.value = false
  }
}

/* ---------- forgot-password requests (admins approve them) ---------- */

type PasswordRequest = {
  id: string
  userId: string
  name: string
  email: string
  role: string
  initial: string
  status: string
  when: string
}

const pwRequests = ref<PasswordRequest[]>([])
const PW_COLLAPSED_KEY = 'tikboy:password-requests-collapsed'

function readPwCollapsed() {
  try {
    return window.localStorage.getItem(PW_COLLAPSED_KEY) === 'true'
  } catch {
    return false
  }
}

const pwCollapsed = ref(readPwCollapsed())

function togglePwPanel() {
  pwCollapsed.value = !pwCollapsed.value
  try {
    window.localStorage.setItem(PW_COLLAPSED_KEY, String(pwCollapsed.value))
  } catch {
    // it still works without browser storage
  }
}

const pwReady = ref(true)
const pwLoading = ref(false)
const pwError = ref('')
const decidingId = ref('')
let pwChannel: ReturnType<typeof supabase.channel> | null = null

const pendingRequests = computed(() => pwRequests.value.filter((request) => request.status === 'pending'))
const handledRequests = computed(() => pwRequests.value.filter((request) => request.status !== 'pending').slice(0, 5))

function whenText(value: unknown) {
  const date = new Date(String(value ?? ''))
  return Number.isNaN(date.getTime())
    ? '—'
    : date.toLocaleString(undefined, { month: 'short', day: 'numeric', hour: 'numeric', minute: '2-digit' })
}

async function loadRequests() {
  if (!iAmAdmin.value) return

  pwLoading.value = true
  pwError.value = ''

  const { data, error } = await supabase
    .from('password_requests')
    .select('id, user_id, email, full_name, role, status, requested_at, decided_at')
    .order('requested_at', { ascending: false })
    .limit(30)

  pwLoading.value = false

  if (error) {
    pwReady.value = !(error.code === '42P01' || error.code === 'PGRST205')
    if (pwReady.value) {
      console.warn('Could not load password requests:', error)
      pwError.value = `Could not load the requests: ${error.message}`
    }
    return
  }

  pwReady.value = true
  pwRequests.value = ((data || []) as Record<string, unknown>[]).map((row) => {
    const name = String(row.full_name ?? '').trim() || String(row.email ?? '')
    const status = String(row.status ?? 'pending')
    return {
      id: String(row.id),
      userId: String(row.user_id),
      name,
      email: String(row.email ?? ''),
      role: String(row.role ?? 'staff'),
      initial: name.charAt(0).toUpperCase(),
      status,
      when: whenText(status === 'pending' ? row.requested_at : row.decided_at || row.requested_at),
    }
  })
}

async function decideRequest(request: PasswordRequest, approve: boolean) {
  const question = approve
    ? `Approve the new password for ${request.name}? They will be able to log in with it, and any device they are logged in on will be signed out.`
    : `Don't approve the request from ${request.name}? Their password stays as it is.`
  if (!confirm(question)) return

  decidingId.value = request.id

  try {
    const { error } = await supabase.rpc('decide_password_request', { p_id: request.id, p_approve: approve })
    if (error) throw error

    emit('notice', approve ? `${request.name}'s new password was approved.` : `${request.name}'s request was not approved.`)
    await loadRequests()
  } catch (error: unknown) {
    console.error('Password request failed:', error)
    emit('notice', (error as { message?: string })?.message ?? 'Could not handle the request.')
    await loadRequests()
  } finally {
    decidingId.value = ''
  }
}

function onKeydown(event: KeyboardEvent) {
  if (event.key !== 'Escape') return
  if (chatId.value) closeChat()
  else if (selectedId.value) closeDetails()
}

onMounted(async () => {
  loadCustomers()
  window.addEventListener('keydown', onKeydown)

  await loadMe()
  if (iAmAdmin.value) {
    await loadRequests()
    pwChannel = supabase
      .channel('password-requests')
      .on('postgres_changes', { event: '*', schema: 'public', table: 'password_requests' }, () => loadRequests())
      .subscribe()
  }
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeydown)
  if (pwChannel) supabase.removeChannel(pwChannel)
})
</script>

<style scoped>

  .customers-page { padding:39px 40px; }.customer-stats { display:grid; grid-template-columns:repeat(4,1fr); gap:30px; margin-bottom:39px; }.customer-stats article { min-height:166px; padding:31px; border:1px solid #e0e5ec; border-radius:20px; background:white; }.customer-stats p { margin:0; color:#355173; font-size:17px; }.customer-stats strong,.customer-stats small { display:block; }.customer-stats strong { margin:11px 0 11px; color:#061c3c; font-size:38px; letter-spacing:.5px; }.customer-stats small { color:#64728a; font-size:14px; }.customer-stats .positive { color:#00a64b; }.customer-panel { overflow:hidden; border:1px solid #e0e5ec; border-radius:20px; background:white; box-shadow:0 2px 3px rgba(11,32,62,.05); }.customer-panel h2 { margin:0; padding:34px 30px; color:#071d3c; font-size:25px; }.table-wrap { overflow-x:auto; }table { width:100%; min-width:1000px; border-collapse:collapse; }th { height:64px; background:#fafbfc; color:#071b39; font-size:16px; text-align:left; }th:first-child,td:first-child { padding-left:30px; }th:last-child,td:last-child { padding-right:30px; }td { padding:20px 15px; border-top:1px solid #e1e6ec; color:#2f496b; font-size:16px; }td strong,td small { display:block; }.customer-name { display:flex; align-items:center; gap:15px; }.customer-name > b { display:grid; place-items:center; width:51px; height:51px; border-radius:50%; background:#df3043; color:white; font-size:19px; }.customer-name strong { color:#071d3c; font-size:19px; }.customer-name small { margin-top:4px; color:#64738a; font-size:14px; }.orders { color:#071d3c; font-size:18px; font-weight:700; text-align:center; }.spent { color:#d42d40; font-size:19px; font-weight:800; }.status { display:inline-block; padding:5px 11px; border-radius:10px; font-size:14px; }.vip { background:#f1e5ff; color:#9625e9; }.regular { background:#f1f3f6; color:#243a5c; }.new { background:#dfecff; color:#1957dc; }.actions { display:flex; gap:18px; }.actions button { border:0; background:transparent; color:#4b5b71; }.empty { padding:40px; text-align:center; }@media(max-width:1300px){.customers-page{padding:28px}.customer-stats{grid-template-columns:repeat(2,1fr);gap:20px}}@media(max-width:540px){.customers-page{padding:18px 15px}.customer-stats{grid-template-columns:1fr}.customer-stats article{min-height:140px}.customer-panel h2{padding:25px 20px}}

/* Filter */
.panel-head { display:flex; align-items:center; justify-content:space-between; gap:16px; padding-right:30px; }.panel-head h2 { padding-right:0; }
.filter-button { display:flex; align-items:center; gap:10px; height:45px; padding:0 16px; border:1px solid #d0d9e4; border-radius:10px; background:#fff; color:#0a1830; font:inherit; font-weight:700; cursor:pointer; }
.filter-button.selected { border-color:#d42e40; color:#d42e40; }
.filter-menu { min-width:230px; padding:14px; border:1px solid #dfe5ec; border-radius:14px; background:#fff; box-shadow:0 8px 24px rgba(11,32,62,.12); }
.filter-label { margin:4px 0 8px; color:#62738d; font-size:13px; font-weight:700; letter-spacing:.04em; text-transform:uppercase; }
.filter-option { display:flex; align-items:center; justify-content:space-between; width:100%; height:40px; padding:0 12px; border:0; border-radius:8px; background:transparent; color:#0a1830; font:inherit; font-size:15px; font-weight:600; text-align:left; cursor:pointer; }
.filter-option small { color:#62738d; font-weight:600; }
.filter-option:hover { background:#f2f4f7; }
.filter-option.active { background:#fff5f6; color:#d42e40; }
.filter-option.active small { color:#d42e40; }
.no-status { color:#8490a2; padding-left:11px; }.page-loader { margin-bottom:20px; }.role-pill { display:inline-block; padding:5px 11px; border-radius:10px; background:#f1f3f6; color:#243a5c; font-size:14px; text-transform:capitalize; }.customer-stats article { box-shadow:0 2px 3px rgba(11,32,62,.05); }

/* User details slide-in */
.panel-overlay { position:fixed; inset:0; z-index:1400; background:rgba(7,29,60,.35); }
.details-drawer { position:fixed; top:0; right:0; bottom:0; z-index:1500; display:flex; flex-direction:column; width:min(460px,100vw); background:#fff; box-shadow:-12px 0 32px rgba(11,32,62,.18); }
.drawer-header { display:flex; align-items:flex-start; justify-content:space-between; gap:16px; padding:22px 24px; background:#d9323f; color:#fff; }
.drawer-person { display:flex; align-items:center; gap:14px; min-width:0; }
.drawer-person > b { display:grid; flex:0 0 52px; width:52px; height:52px; place-items:center; border-radius:50%; background:rgba(255,255,255,.22); font-size:21px; }
.drawer-person h3 { margin:0; font-size:21px; overflow-wrap:anywhere; }
.drawer-person p { margin:3px 0 0; color:rgba(255,255,255,.88); font-size:14px; overflow-wrap:anywhere; }
.drawer-close { display:grid; flex:0 0 36px; place-items:center; width:36px; height:36px; border:0; border-radius:50%; background:rgba(255,255,255,.18); color:#fff; cursor:pointer; }
.drawer-close:hover { background:rgba(255,255,255,.3); }
.drawer-body { display:flex; flex:1; flex-direction:column; gap:22px; padding:24px; overflow-y:auto; }
.chip-row { display:flex; flex-wrap:wrap; gap:8px; }
.mini-stats { display:grid; grid-template-columns:1fr 1fr; gap:12px; }
.mini-stats div { padding:14px; border:1px solid #e0e5ec; border-radius:12px; background:#fafbfc; }
.mini-stats .wide { grid-column:1 / -1; }
.mini-stats span { display:block; color:#62738d; font-size:13px; }
.mini-stats strong { display:block; margin-top:4px; color:#071d3c; font-size:18px; }
.section-label { margin:0 0 10px; color:#62738d; font-size:13px; font-weight:700; letter-spacing:.04em; text-transform:uppercase; }
.info-list { margin:0; border:1px solid #e0e5ec; border-radius:12px; }
.info-list > div { display:flex; justify-content:space-between; gap:16px; padding:12px 14px; }
.info-list > div + div { border-top:1px solid #e8ecf1; }
.info-list dt { color:#62738d; font-size:14px; }
.info-list dd { margin:0; color:#071d3c; font-size:15px; font-weight:600; text-align:right; overflow-wrap:anywhere; }
.info-list .cap { text-transform:capitalize; }
.info-list .mono { font-family:monospace; font-size:12px; }
.muted { margin:0; color:#718096; font-size:14px; }
.order-list { margin:0; padding:0; list-style:none; border:1px solid #e0e5ec; border-radius:12px; }
.order-list li { display:grid; grid-template-columns:1fr auto auto; align-items:center; gap:12px; padding:12px 14px; }
.order-list li + li { border-top:1px solid #e8ecf1; }
.order-list strong,.order-list small { display:block; }
.order-list strong { color:#071d3c; font-size:15px; }
.order-list small { margin-top:2px; color:#64738a; font-size:13px; }
.order-list b { color:#d42d40; font-size:15px; }
.o-status { padding:4px 10px; border-radius:9px; background:#f1f3f6; color:#243a5c; font-size:12px; font-weight:600; text-transform:capitalize; }
.o-status.delivered { background:#d9fbe7; color:#009848; }
.o-status.shipped { background:#e2edff; color:#1458de; }
.o-status.processing,.o-status.confirmed { background:#fff7c9; color:#b47b00; }
.o-status.pending { background:#fff0d9; color:#d86500; }
.o-status.cancelled { background:#ffe3e3; color:#d92e40; }
.drawer-footer { padding:18px 24px; border-top:1px solid #e1e6ec; background:#fafbfc; }
.close-btn { width:100%; height:48px; border:1px solid #d0d9e4; border-radius:10px; background:#fff; color:#0a1830; font:inherit; font-size:15px; font-weight:700; cursor:pointer; }
.close-btn:hover { background:#f2f4f7; }
.panel-slide-enter-active,.panel-slide-leave-active { transition:transform .28s ease; }
.panel-slide-enter-from,.panel-slide-leave-to { transform:translateX(100%); }
.panel-fade-enter-active,.panel-fade-leave-active { transition:opacity .28s ease; }
.panel-fade-enter-from,.panel-fade-leave-to { opacity:0; }

/* Role editor */
.role-editor { margin-top:14px; padding:14px; border:1px solid #e0e5ec; border-radius:12px; background:#fafbfc; }
.role-editor label { display:block; margin-bottom:8px; color:#183455; font-size:14px; font-weight:700; }
.role-row { display:flex; gap:10px; }
.role-row select { flex:1; min-width:0; height:44px; padding:0 12px; border:1px solid #d0d9e4; border-radius:10px; background:#fff; color:#0a1830; font:inherit; font-size:15px; font-weight:600; }
.role-row select:focus { border-color:#d42e40; outline:none; }
.role-save { height:44px; padding:0 18px; border:0; border-radius:10px; background:#d42e40; color:#fff; font:inherit; font-size:15px; font-weight:700; cursor:pointer; }
.role-save:hover:not(:disabled) { background:#bd2636; }
.role-save:disabled { cursor:not-allowed; opacity:.5; }
.role-editor small { display:block; margin-top:8px; color:#62738d; font-size:13px; }

/* Footer buttons and the message panel */
.drawer-footer { display:flex; gap:12px; }
.close-btn { flex:1; width:auto; }
.msg-btn { display:inline-flex; flex:1.4; align-items:center; justify-content:center; gap:8px; height:48px; border:0; border-radius:10px; background:#d42e40; color:#fff; font:inherit; font-size:15px; font-weight:700; cursor:pointer; }
.msg-btn:hover { background:#bd2636; }
.actions button:disabled { cursor:not-allowed; opacity:.35; }
.chat-overlay { z-index:1600; }
.chat-drawer { z-index:1700; }
.chat-drawer .cap { text-transform:capitalize; }
.chat-body { display:flex; flex:1; flex-direction:column; gap:10px; padding:20px 24px; overflow-y:auto; background:#f6f8fb; }
.bubble-row { display:flex; }
.bubble-row.mine { justify-content:flex-end; }
.bubble { max-width:80%; padding:10px 14px; border-radius:14px; background:#fff; color:#0a1830; font-size:15px; line-height:1.45; box-shadow:0 1px 2px rgba(11,32,62,.08); overflow-wrap:anywhere; white-space:pre-wrap; }
.bubble small { display:block; margin-top:4px; color:#62738d; font-size:12px; }
.bubble-row.mine .bubble { background:#d42e40; color:#fff; }
.bubble-row.mine .bubble small { color:rgba(255,255,255,.8); }
.chat-error { margin:0; color:#c42a39; font-size:14px; font-weight:500; }
.chat-form { display:flex; flex-direction:column; gap:10px; padding:16px 24px; border-top:1px solid #e1e6ec; background:#fff; }
.chat-form textarea { box-sizing:border-box; width:100%; min-height:64px; padding:12px 14px; border:1px solid #d0d9e4; border-radius:10px; background:#fff; color:#0a1830; font:inherit; font-size:15px; resize:vertical; }
.chat-form textarea:focus { border-color:#d42e40; outline:none; }
.chat-send { display:inline-flex; align-items:center; justify-content:center; gap:8px; height:46px; border:0; border-radius:10px; background:#d42e40; color:#fff; font:inherit; font-size:15px; font-weight:700; cursor:pointer; }
.chat-send:hover:not(:disabled) { background:#bd2636; }
.chat-send:disabled { cursor:not-allowed; opacity:.5; }

/* Password requests */
.pw-panel { margin-bottom:30px; padding:28px 30px; border:1px solid #f4c3c9; border-radius:20px; background:#fff; box-shadow:0 2px 3px rgba(11,32,62,.05); }
.pw-head { display:flex; align-items:center; gap:14px; }
.pw-panel h2 { margin:0; padding:0; color:#071d3c; font-size:22px; }
.pw-toggle { display:inline-flex; align-items:center; gap:4px; height:36px; padding:0 12px; border:1px solid #d0d9e4; border-radius:10px; background:#fff; color:#0a1830; font:inherit; font-size:14px; font-weight:700; cursor:pointer; }
.pw-toggle:hover { background:#f2f4f7; }
.pw-toggle.alone { margin-left:auto; }
.pw-refresh { display:inline-flex; align-items:center; gap:6px; height:36px; margin-left:auto; padding:0 14px; border:1px solid #d0d9e4; border-radius:10px; background:#fff; color:#0a1830; font:inherit; font-size:14px; font-weight:700; cursor:pointer; }
.pw-refresh:hover:not(:disabled) { background:#f2f4f7; }
.pw-refresh:disabled { cursor:not-allowed; opacity:.6; }
.pw-error { margin:10px 0 0; padding:10px 14px; border:1px solid #f4c3c9; border-radius:10px; background:#fff5f6; color:#9d1f2d; font-size:14px; }
.pw-count { padding:4px 12px; border-radius:999px; background:#d42e40; color:#fff; font-size:13px; font-weight:700; }
.pw-help { margin:10px 0 0; padding:12px 14px; border:1px solid #f4c3c9; border-radius:12px; background:#fff5f6; color:#7a1a26; font-size:14px; line-height:1.5; }
.pw-none { margin:10px 0 0; color:#718096; font-size:14px; }
.pw-list { margin:16px 0 0; padding:0; list-style:none; border:1px solid #e0e5ec; border-radius:14px; }
.pw-list li { display:flex; align-items:center; justify-content:space-between; gap:16px; flex-wrap:wrap; padding:16px 18px; }
.pw-list li + li { border-top:1px solid #e8ecf1; }
.pw-who { display:flex; align-items:center; gap:14px; min-width:0; }
.pw-who > b { display:grid; flex:0 0 46px; width:46px; height:46px; place-items:center; border-radius:50%; background:#df3043; color:#fff; font-size:18px; }
.pw-who strong,.pw-who small { display:block; overflow-wrap:anywhere; }
.pw-who strong { color:#071d3c; font-size:17px; }
.pw-who small { margin-top:2px; color:#64738a; font-size:13px; }
.pw-who .cap { text-transform:capitalize; }
.pw-actions { display:flex; gap:10px; }
.pw-approve,.pw-reject { height:42px; padding:0 18px; border-radius:10px; font:inherit; font-size:15px; font-weight:700; cursor:pointer; }
.pw-approve { border:0; background:#009a48; color:#fff; }
.pw-approve:hover:not(:disabled) { background:#008a40; }
.pw-reject { border:1px solid #e999a3; background:#fff; color:#d42e40; }
.pw-reject:hover:not(:disabled) { background:#fff5f6; }
.pw-approve:disabled,.pw-reject:disabled { cursor:not-allowed; opacity:.5; }
.pw-handled { margin-top:18px; }
.pw-handled ul { margin:0; padding:0; list-style:none; }
.pw-handled li { display:flex; align-items:center; gap:12px; padding:6px 0; color:#2f496b; font-size:14px; }
.pw-handled small { margin-left:auto; color:#64738a; }
.pw-status { padding:3px 10px; border-radius:999px; font-size:12px; font-weight:700; }
.pw-status.approved { background:#d9fbe7; color:#009848; }
.pw-status.rejected { background:#ffe3e3; color:#d92e40; }
</style>
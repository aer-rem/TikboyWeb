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
                  <button aria-label="View customer" @click="notice('Viewing ' + customer.name)">
                    <v-icon icon="mdi-eye-outline" />
                  </button>
                  <button aria-label="Message customer" @click="notice('Opening chat with ' + customer.name)">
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
  </section>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { supabase } from '@/lib/supabaseClient'

type ProfileRow = {
  id: string
  full_name: string | null
  email?: string | null
  role: string | null
  updated_at: string | null
}

type OrderRow = {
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

async function loadCustomers() {
  loading.value = true

  try {
    const [profiles, orders] = await Promise.all([
      readProfiles(),
      readAll<OrderRow>('orders', 'user_id, total, status'),
    ])

    // Orders and money spent per customer (orders.user_id = profiles.id)
    const orderCount = new Map<string, number>()
    const spentTotal = new Map<string, number>()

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

onMounted(loadCustomers)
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
</style>
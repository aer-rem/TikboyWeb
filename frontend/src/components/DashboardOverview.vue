<template>
  <div class="dashboard" :class="{ 'sidebar-collapsed': sidebarCollapsed }">
    <aside id="dashboard-sidebar" class="sidebar" aria-label="Admin sidebar">
      <div class="brand">
        <div class="brand-placeholder">T</div>
        <div class="brand-text">
          <strong>TIKBOY</strong>
          <span>Admin Dashboard</span>
        </div>
      </div>

      <nav aria-label="Dashboard navigation">
        <button
          v-for="item in navigation"
          :key="item.label"
          :title="item.label"
          :aria-label="item.label"
          :aria-current="activeNav === item.label ? 'page' : undefined"
          :class="{ active: activeNav === item.label }"
          type="button"
          @click="goTo(item.label)"
        >
          <v-icon :icon="item.icon" size="25" />
          <span>{{ item.label }}</span>
          <b v-if="navBadge(item.label)" class="nav-badge" :aria-label="`${navBadge(item.label)} new`">
            {{ navBadge(item.label) > 99 ? '99+' : navBadge(item.label) }}
          </b>
        </button>
      </nav>

      <div class="sidebar-bottom">
        <button class="target" type="button" title="Monthly target" aria-label="Monthly target" @click="openTarget">
          <span>Monthly Target</span>
          <strong>{{ formatCurrency(monthlyTarget) }}</strong>
          <em>{{ monthlyTargetPercent }}%</em>
          <span class="target-track"><i :style="{ width: `${monthlyTargetPercent}%` }" /></span>
        </button>

        <button class="logout" type="button" title="Log Out" aria-label="Log Out" @click="emit('logout')">
          <v-icon icon="mdi-logout" />
          <span>Log Out</span>
        </button>
      </div>
    </aside>

    <main class="content">
      <header class="topbar">
        <div class="topbar-heading">
          <button
            class="sidebar-toggle"
            type="button"
            :aria-label="sidebarCollapsed ? 'Expand dashboard sidebar' : 'Minimize dashboard sidebar'"
            :title="sidebarCollapsed ? 'Expand sidebar' : 'Minimize sidebar'"
            :aria-expanded="!sidebarCollapsed"
            aria-controls="dashboard-sidebar"
            @click="toggleSidebar"
          >
            <v-icon :icon="sidebarCollapsed ? 'mdi-menu' : 'mdi-menu-open'" size="25" />
          </button>
          <div class="topbar-title">
            <h1>{{ pageTitle }}</h1>
            <p>{{ todayLabel }}</p>
          </div>
        </div>

        <div class="top-actions">
          <label class="search">
            <v-icon icon="mdi-magnify" />
            <input v-model="search" placeholder="Search..." />
          </label>

          <v-menu v-model="showNotifications" :close-on-content-click="false" location="bottom end" offset="10">
            <template #activator="{ props: menuProps }">
              <button v-bind="menuProps" aria-label="Notifications" class="icon-button bell-button" type="button">
                <v-icon :icon="unreadCount ? 'mdi-bell-ring-outline' : 'mdi-bell-outline'" size="28" />
                <span v-if="unreadCount" class="bell-badge">{{ unreadCount > 9 ? '9+' : unreadCount }}</span>
              </button>
            </template>

            <div class="notification-panel">
              <p class="panel-label">Notifications</p>

              <div class="notification-tabs" role="tablist">
                <button
                  v-for="tab in notificationTabs"
                  :key="tab.value"
                  type="button"
                  role="tab"
                  :aria-selected="notificationFilter === tab.value"
                  :class="['notification-tab', { active: notificationFilter === tab.value }]"
                  @click="notificationFilter = tab.value"
                >
                  {{ tab.label }}
                  <span v-if="tab.unread" class="tab-count">{{ tab.unread }}</span>
                </button>
              </div>

              <div v-if="feed.length === 0" class="notification-empty">
                {{ notificationFilter === 'orders' ? 'No new orders yet.' : notificationFilter === 'inventory' ? 'All products are well stocked.' : notificationFilter === 'messages' ? 'No messages yet.' : 'No notifications.' }}
              </div>

              <button
                v-for="item in feed"
                :key="item.key"
                type="button"
                :class="['notification-item', item.kind, { unread: item.unread, out: item.out }]"
                @click="openFeedItem(item)"
              >
                <span :class="['notification-icon', item.kind, { out: item.out }]">
                  <v-icon
                    :icon="item.kind === 'order' ? 'mdi-cart-outline' : item.kind === 'message' ? 'mdi-message-outline' : item.out ? 'mdi-package-variant-remove' : 'mdi-alert-outline'"
                    size="20"
                  />
                </span>
                <span class="notification-text">
                  <span :class="['type-tag', item.kind, { out: item.out }]">
                    {{ item.kind === 'order' ? 'Order' : item.kind === 'message' ? 'Message' : item.out ? 'Inventory · Out of stock' : 'Inventory · Low stock' }}
                  </span>
                  <strong>{{ item.title }}</strong>
                  <small>{{ item.detail }}</small>
                </span>
                <i v-if="item.unread" class="unread-dot" aria-hidden="true" />
              </button>

              <button type="button" class="panel-action" :disabled="!unreadCount" @click="markEverythingRead">
                Mark all as read
              </button>
            </div>
          </v-menu>

          <button class="outline-button" type="button" :disabled="exporting" @click="exportOverview">
            <v-icon icon="mdi-download" />
            {{ exporting ? 'Exporting...' : 'Export' }}
          </button>

          <v-menu v-model="showDateFilter" :close-on-content-click="false" location="bottom end" offset="10">
            <template #activator="{ props: periodProps }">
              <button v-bind="periodProps" class="outline-button" type="button" aria-label="Dashboard period">
                {{ rangeButtonLabel }}
                <v-icon :icon="showDateFilter ? 'mdi-chevron-up' : 'mdi-chevron-down'" />
              </button>
            </template>

            <div class="period-menu">
              <p class="panel-label">Period</p>

              <button type="button" :class="['period-option', { active: periodMode === 'year' }]" @click="chooseMonth(null)">
                This Year
                <v-icon v-if="periodMode === 'year'" icon="mdi-check" size="18" />
              </button>
              <button type="button" :class="['period-option', { active: periodMode === 'this' }]" @click="chooseMonth(monthValue(0))">
                This Month
                <v-icon v-if="periodMode === 'this'" icon="mdi-check" size="18" />
              </button>
              <button type="button" :class="['period-option', { active: periodMode === 'last' }]" @click="chooseMonth(monthValue(1))">
                Last Month
                <v-icon v-if="periodMode === 'last'" icon="mdi-check" size="18" />
              </button>

              <p class="panel-label period-section">Pick a month</p>
              <button type="button" class="period-field month-trigger" aria-label="Month" @click="showMonths = !showMonths">
                <span>{{ periodMode === 'month' ? (monthOptions.find((m) => m.value === selectedMonth)?.title || 'Choose a month') : 'Choose a month' }}</span>
                <v-icon :icon="showMonths ? 'mdi-chevron-up' : 'mdi-chevron-down'" size="18" />
              </button>
              <div v-if="showMonths" class="month-list">
                <button
                  v-for="month in monthOptions"
                  :key="month.value"
                  type="button"
                  :class="['month-item', { active: selectedMonth === month.value && periodMode !== 'custom' }]"
                  @click="chooseMonth(month.value)"
                >
                  {{ month.title }}
                </button>
              </div>

              <p class="panel-label period-section">Custom range</p>
              <div class="period-dates">
                <label>From<input v-model="draftFrom" class="period-field" type="date" /></label>
                <label>To<input v-model="draftTo" class="period-field" type="date" /></label>
              </div>
              <p class="period-help">Both dates must be in the same year.</p>
              <button type="button" :class="['period-apply', { active: periodMode === 'custom' }]" @click="applyCustomRange">
                Show this range
              </button>
            </div>
          </v-menu>
        </div>
      </header>

      <Orders v-if="activeNav === 'Orders'" :search="search" @notice="notify" />
      <Users v-else-if="activeNav === 'Users'" :search="search" @notice="notify" />
      <Analytics v-else-if="activeNav === 'Analytics'" />
      <Inventory v-else-if="activeNav === 'Inventory'" @notice="notify" @changed="loadStockAlerts" />
      <Reports v-else-if="activeNav === 'Reports'" @notice="notify" />
      <Messages v-else-if="activeNav === 'Messages'" :search="search" @notice="notify" />
      <Settings v-else-if="activeNav === 'Settings'" @notice="notify" />

      <section v-else class="page-body">
        <v-alert v-if="loadError" type="error" variant="tonal" class="load-error">
          {{ loadError }}
          <template #append>
            <v-btn size="small" variant="text" color="#d1283a" @click="loadDashboard">Retry</v-btn>
          </template>
        </v-alert>

        <div class="quick-actions">
          <button type="button" @click="activeNav = 'Inventory'">
            <span class="pink"><v-icon icon="mdi-plus" /></span>
            Add Product
          </button>
          <button type="button" @click="activeNav = 'Orders'">
            <span class="blue"><v-icon icon="mdi-cart-outline" /></span>
            View Orders
          </button>
          <button type="button" @click="activeNav = 'Users'">
            <span class="purple"><v-icon icon="mdi-account-group-outline" /></span>
            Users
          </button>
          <button type="button" @click="exportOverview">
            <span class="green"><v-icon icon="mdi-download" /></span>
            Export Data
          </button>
          <button type="button" @click="activeNav = 'Reports'">
            <span class="orange"><v-icon icon="mdi-chart-bar" /></span>
            View Reports
          </button>
        </div>

        <v-progress-linear v-if="loading" color="#d1283a" indeterminate class="dashboard-loader" />

        <div class="stat-grid">
          <article v-for="stat in stats" :key="stat.label" class="stat-card">
            <div :class="['stat-icon', stat.color]"><v-icon :icon="stat.icon" /></div>
            <p>{{ stat.label }}</p>
            <strong>{{ stat.value }}</strong>
            <small>{{ stat.help }}</small>
          </article>
        </div>

        <div class="chart-grid">
          <article class="panel revenue-panel">
            <div class="panel-heading">
              <h2>Revenue Trend</h2>
              <span class="panel-subtitle">Completed orders only</span>
            </div>
            <div v-if="revenuePoints.length" class="revenue-chart-wrap">
              <div class="chart-y-labels">
                <span>{{ formatCompactCurrency(chartMax) }}</span>
                <span>{{ formatCompactCurrency(chartMax * 0.75) }}</span>
                <span>{{ formatCompactCurrency(chartMax * 0.5) }}</span>
                <span>{{ formatCompactCurrency(chartMax * 0.25) }}</span>
                <span>₱0</span>
              </div>
              <svg class="revenue-chart" viewBox="0 0 900 280" preserveAspectRatio="none" role="img" aria-label="Revenue trend chart">
                <defs>
                  <linearGradient id="revenue-fill" x1="0" x2="0" y1="0" y2="1">
                    <stop stop-color="#e63749" stop-opacity=".31" />
                    <stop offset="1" stop-color="#e63749" stop-opacity=".01" />
                  </linearGradient>
                </defs>
                <path :d="chartAreaPath" fill="url(#revenue-fill)" />
                <path :d="chartLinePath" fill="none" stroke="#d1283a" stroke-width="4" stroke-linecap="round" stroke-linejoin="round" />
                <circle v-for="point in chartCoordinates" :key="point.label" :cx="point.x" :cy="point.y" r="4" fill="#d1283a" />
              </svg>
            </div>
            <div v-else class="empty-chart">No completed-order revenue exists in the selected period.</div>
            <div class="chart-labels">
              <span v-for="point in revenuePoints" :key="point.label">{{ point.label }}</span>
            </div>
          </article>

          <article class="panel categories">
            <h2>Order Status</h2>
            <div class="donut" :style="{ background: statusGradient }" />
            <ul>
              <li v-for="status in statusSummary" :key="status.name">
                <i :style="{ background: status.color }" />
                {{ status.label }}
                <strong>{{ status.count }}</strong>
              </li>
            </ul>
          </article>
        </div>

        <div class="lower-grid">
          <article class="panel orders-panel">
            <div class="panel-heading">
              <h2>Recent Orders</h2>
              <button type="button" @click="activeNav = 'Orders'">View All</button>
            </div>

            <div v-if="recentOrders.length === 0" class="empty-panel">No orders found for the selected period.</div>
            <div v-for="order in filteredRecentOrders" :key="order.id" class="order">
              <span class="order-icon"><v-icon icon="mdi-cart-outline" /></span>
              <div>
                <strong>{{ order.orderNumber }}</strong>
                <small>{{ order.productSummary }}</small>
              </div>
              <div>
                <strong>{{ formatCurrency(order.total ?? 0) }}</strong>
                <em :class="order.status">{{ order.status }}</em>
              </div>
            </div>
          </article>

          <article class="panel top-products-panel">
            <h2>Top Products</h2>
            <div v-if="topProducts.length === 0" class="empty-panel">
              No product quantities found in completed orders.
            </div>
            <div v-for="product in topProducts" :key="product.name" class="top-product">
              <b>{{ product.rank }}</b>
              <div>
                <strong>{{ product.name }}</strong>
                <small>{{ product.quantity }} sold</small>
              </div>
              <em>{{ formatCurrency(product.revenue) }}</em>
            </div>
          </article>
        </div>
      </section>
    </main>

    <ChatWidget v-show="activeNav !== 'Analytics'" />

    <v-snackbar v-model="snackbar" color="#d1283a" location="top right">
      {{ notice }}
    </v-snackbar>

    <!-- MONTHLY TARGET SLIDE-IN PANEL -->
    <Teleport to="body">
      <v-theme-provider theme="light">
        <Transition name="tg-fade">
          <div v-if="showTarget" class="tg-overlay" @click="closeTarget" />
        </Transition>

        <Transition name="tg-slide">
          <aside v-if="showTarget" class="tg-drawer" role="dialog" aria-label="Monthly target">
            <header class="tg-header">
              <div>
                <h3>Monthly Target</h3>
                <p>{{ monthLabel(currentMonthKey) }}</p>
              </div>
              <button class="tg-close" type="button" aria-label="Close monthly target" @click="closeTarget">
                <v-icon icon="mdi-close" />
              </button>
            </header>

            <div class="tg-body">
              <section class="tg-progress">
                <p class="tg-label">This month so far</p>
                <strong>{{ formatCurrency(monthRevenue) }}</strong>
                <small>of {{ formatCurrency(monthlyTarget) }} · {{ monthlyTargetPercent }}% reached</small>
                <span class="tg-track"><i :style="{ width: `${monthlyTargetPercent}%` }" /></span>
                <small class="tg-note">Counts shipped and delivered orders placed this month.</small>
              </section>

              <form class="tg-form" @submit.prevent="saveTarget">
                <label for="monthly-target-input" class="tg-label">Target for {{ monthLabel(currentMonthKey) }} (₱)</label>
                <input
                  id="monthly-target-input"
                  v-model="targetDraft"
                  type="number"
                  min="1"
                  step="1"
                  inputmode="numeric"
                  :disabled="savingTarget || !canEditTarget || !targetReady"
                />
                <p v-if="!targetReady" class="tg-warning" role="alert">
                  One-time setup needed: run <strong>monthly-targets.sql</strong> in the Supabase SQL editor, then refresh this page.
                </p>
                <p v-else-if="!canEditTarget" class="tg-warning" role="alert">Only an admin can change the monthly target.</p>
                <p v-if="targetError" class="tg-error" role="alert">{{ targetError }}</p>
                <button class="tg-save" type="submit" :disabled="savingTarget || !canEditTarget || !targetReady">
                  <v-icon icon="mdi-content-save-outline" size="18" /> {{ savingTarget ? 'Saving...' : 'Save target' }}
                </button>
                <small class="tg-note"></small>
              </form>

              <section class="tg-dd">
                <button
                  class="tg-dd-toggle"
                  type="button"
                  :aria-expanded="historyOpen"
                  aria-controls="tg-history-list"
                  @click="historyOpen = !historyOpen"
                >
                  <span>Previous targets <b v-if="targetHistory.length">{{ targetHistory.length }}</b></span>
                  <v-icon :icon="historyOpen ? 'mdi-chevron-up' : 'mdi-chevron-down'" size="22" />
                </button>
                <div v-if="historyOpen" id="tg-history-list" class="tg-dd-panel">
                  <p v-if="!targetHistory.length" class="tg-empty">No earlier months yet. Each month's target is kept here.</p>
                  <ul v-else class="tg-history">
                    <li v-for="row in targetHistory" :key="row.month">
                      <div class="tg-history-top">
                        <strong>{{ monthLabel(row.month) }}</strong>
                        <span :class="['tg-chip', { reached: row.percent >= 100 }]">{{ row.percent >= 100 ? 'Reached' : 'Not reached' }}</span>
                      </div>
                      <div class="tg-history-row">
                        <span>Target {{ formatCurrency(row.target) }}</span>
                        <span>Earned {{ formatCurrency(row.earned) }} · {{ row.percent }}%</span>
                      </div>
                      <span class="tg-track small"><i :style="{ width: `${Math.min(100, row.percent)}%` }" /></span>
                    </li>
                  </ul>
                </div>
              </section>
            </div>

            <footer class="tg-footer">
              <button class="tg-cancel" type="button" @click="closeTarget">Close</button>
            </footer>
          </aside>
        </Transition>
      </v-theme-provider>
    </Teleport>
  </div>
</template>

<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { supabase } from '@/lib/supabaseClient'
import Analytics from '@/components/Analytics.vue'
import ChatWidget from '@/components/ChatWidget.vue'
import Users from '@/components/Users.vue'
import Inventory from '@/components/Inventory.vue'
import Messages from '@/components/Messages.vue'
import Orders from '@/components/Orders.vue'
import Reports from '@/components/Reports.vue'
import Settings from '@/components/Settings.vue'

type OrderItem = {
  product_name?: unknown
  quantity?: unknown
  price?: unknown
}

type DatabaseOrder = {
  id: string
  total: number | string | null
  status: string | null
  address: string | null
  date_created: string | null
}

type DashboardOrder = DatabaseOrder & {
  items: OrderItem[]
}

type OrderNotification = {
  id: string
  orderNumber: string
  total: number
  createdAt: string
}

type StockNotification = {
  id: string
  label: string
  stock: number
  out: boolean
}

type MessageAlert = {
  key: string
  name: string
  preview: string
  createdAt: string
  unread: boolean
  unreadIds: string[]
}

type NotificationFilter = 'all' | 'orders' | 'inventory' | 'messages'

type FeedItem = {
  key: string
  kind: 'order' | 'stock' | 'message'
  key2?: string
  out: boolean
  title: string
  detail: string
  unread: boolean
}

const emit = defineEmits<{ logout: [] }>()

const DEFAULT_TARGET = 300000 // used until a target is saved
const COMPLETED_STATUSES = new Set(['shipped', 'delivered'])

// Presentation preference only: existing dashboard data and navigation stay unchanged.
const SIDEBAR_STATE_KEY = 'tikboy:dashboard-sidebar-collapsed'
const sidebarCollapsed = ref(readSidebarState())

function readSidebarState() {
  try {
    return typeof window !== 'undefined' && window.localStorage.getItem(SIDEBAR_STATE_KEY) === 'true'
  } catch {
    return false
  }
}

function toggleSidebar() {
  sidebarCollapsed.value = !sidebarCollapsed.value
  try {
    window.localStorage.setItem(SIDEBAR_STATE_KEY, String(sidebarCollapsed.value))
  } catch {
    // The toggle still works when browser storage is unavailable.
  }
}

const activeNav = ref('Overview')
const search = ref('')
const snackbar = ref(false)
const notice = ref('')
const loading = ref(false)
const exporting = ref(false)
const loadError = ref('')
const showDateFilter = ref(false)
const selectedMonth = ref<string | null>(null)
const dashboardYear = ref(new Date().getFullYear())
const customFrom = ref('')
const customTo = ref('')
// What is typed in the dropdown before it is applied
const draftFrom = ref('')
const draftTo = ref('')
const showMonths = ref(false)
const appliedFrom = ref('')
const appliedTo = ref('')
const orders = ref<DashboardOrder[]>([])
const productCount = ref(0)

const LAST_SEEN_KEY = 'tikboy:notifications-last-seen'
const MAX_NOTIFICATIONS = 10
const showNotifications = ref(false)
const notifications = ref<OrderNotification[]>([])
const newOrderAlerts = ref(true)
const lastSeen = ref(readLastSeen())
let ordersChannel: ReturnType<typeof supabase.channel> | null = null

// Low-stock notifications
const lowStockLevel = ref(30) // set on the Settings page
const SEEN_STOCK_KEY = 'tikboy:stock-alerts-seen'
const stockAlerts = ref<StockNotification[]>([])
const seenStockKeys = ref<string[]>(readSeenStock())
const notificationFilter = ref<NotificationFilter>('all')
let productsChannel: ReturnType<typeof supabase.channel> | null = null

// New customer messages (from the Messages page's table)
const MESSAGES_TABLE = 'support_messages'
const STAFF_SENDER = /admin|staff|support|owner|manager|employee|agent|store|shop|business|tikboy|seller|rider/i
const messageAlerts = ref<MessageAlert[]>([])
let messagesChannel: ReturnType<typeof supabase.channel> | null = null

const unreadOrderCount = computed(() => notifications.value.filter(isUnread).length)
const unreadStockCount = computed(() => stockAlerts.value.filter(isStockUnread).length)
const unreadMessageCount = computed(() => messageAlerts.value.reduce((sum, alert) => sum + alert.unreadIds.length, 0))
const unreadCount = computed(() => unreadOrderCount.value + unreadStockCount.value + unreadMessageCount.value)

const notificationTabs = computed(() => [
  { value: 'all' as const, label: 'All', unread: unreadCount.value },
  { value: 'orders' as const, label: 'Orders', unread: unreadOrderCount.value },
  { value: 'inventory' as const, label: 'Inventory', unread: unreadStockCount.value },
  { value: 'messages' as const, label: 'Messages', unread: unreadMessageCount.value },
])

const feed = computed<FeedItem[]>(() => {
  const stockItems: FeedItem[] = stockAlerts.value.map((alert) => ({
    key: `stock-${alert.id}`,
    kind: 'stock',
    out: alert.out,
    title: `${alert.out ? 'Out of stock' : 'Low stock'}: ${alert.label}`,
    detail: alert.out ? 'No units left · Restock now' : `Only ${alert.stock} left · Needs restock`,
    unread: isStockUnread(alert),
  }))

  const orderItems: FeedItem[] = notifications.value.map((item) => ({
    key: `order-${item.id}`,
    kind: 'order',
    out: false,
    title: `New order ${item.orderNumber}`,
    detail: `${formatCurrency(item.total)} · ${timeAgo(item.createdAt)}`,
    unread: isUnread(item),
  }))

  const messageItems: FeedItem[] = messageAlerts.value.map((alert) => ({
    key: `message-${alert.key}`,
    key2: alert.key,
    kind: 'message',
    out: false,
    title: `New message from ${alert.name}`,
    detail: `${alert.preview} · ${timeAgoClock(alert.createdAt)}`,
    unread: alert.unread,
  }))

  if (notificationFilter.value === 'orders') return orderItems
  if (notificationFilter.value === 'inventory') return stockItems
  if (notificationFilter.value === 'messages') return messageItems
  return [...messageItems, ...stockItems, ...orderItems]
})

const navigation = [
  { label: 'Overview', icon: 'mdi-home-outline' },
  { label: 'Orders', icon: 'mdi-cart-outline' },
  { label: 'Users', icon: 'mdi-account-group-outline' },
  { label: 'Analytics', icon: 'mdi-chart-bar' },
  { label: 'Inventory', icon: 'mdi-view-grid-outline' },
  { label: 'Reports', icon: 'mdi-file-document-outline' },
  { label: 'Messages', icon: 'mdi-message-outline' },
  { label: 'Settings', icon: 'mdi-cog-outline' },
]

// Red number on a menu item when there is something new for that page
function navBadge(label: string) {
  if (label === 'Orders') return unreadOrderCount.value
  if (label === 'Inventory') return unreadStockCount.value
  if (label === 'Messages') return unreadMessageCount.value
  return 0
}

// Opening Orders or Inventory counts as seeing what is new there.
// Messages clear as you open each conversation on the Messages page.
function goTo(label: string) {
  activeNav.value = label
  if (label === 'Orders') markAllRead()
  else if (label === 'Inventory') markAllStockRead()
}

const monthOptions = computed(() => {
  const options: { title: string; value: string }[] = []
  const now = new Date()
  for (let offset = 0; offset < 24; offset += 1) {
    const date = new Date(now.getFullYear(), now.getMonth() - offset, 1)
    options.push({
      title: date.toLocaleDateString(undefined, { month: 'short', year: 'numeric' }),
      value: `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}`,
    })
  }
  return options
})

const todayLabel = computed(() => new Date().toLocaleDateString(undefined, {
  weekday: 'long', year: 'numeric', month: 'long', day: 'numeric',
}))

const rangeButtonLabel = computed(() => {
  if (customFrom.value || customTo.value) {
    return 'Custom range'
  }

  const option = monthOptions.value.find(
    (month) => month.value === selectedMonth.value,
  )

  return option?.title || `Jan – Dec ${dashboardYear.value}`
})

const filteredOrders = computed(() => orders.value.filter(isInsideAppliedRange))
const completedOrders = computed(() => filteredOrders.value.filter((order) => isCompleted(order.status)))

const totalRevenue = computed(() => completedOrders.value.reduce((sum, order) => sum + toNumber(order.total), 0))
const totalOrders = computed(() => filteredOrders.value.length)
const averageOrderValue = computed(() => completedOrders.value.length ? totalRevenue.value / completedOrders.value.length : 0)

/* ---------- monthly target (editable, with history) ---------- */

type TargetRow = { month: string; target: number }

const TARGETS_TABLE = 'monthly_targets'
const targetRows = ref<TargetRow[]>([])
const targetReady = ref(true)
const canEditTarget = ref(false)
const showTarget = ref(false)
const historyOpen = ref(false)
const targetDraft = ref('')
const savingTarget = ref(false)
const targetError = ref('')

function monthKeyOf(value: string | null) {
  if (!value) return ''
  const date = new Date(value)
  if (Number.isNaN(date.getTime())) return ''
  return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}`
}

const currentMonthKey = computed(() => monthKeyOf(new Date().toISOString()))

function monthLabel(key: string) {
  const [year, month] = key.split('-').map(Number)
  if (!year || !month) return key
  return new Date(year, month - 1, 1).toLocaleDateString(undefined, { month: 'long', year: 'numeric' })
}

// Shipped and delivered revenue for each month
const revenueByMonth = computed(() => {
  const totals = new Map<string, number>()
  for (const order of orders.value) {
    if (!isCompleted(order.status)) continue
    const key = monthKeyOf(order.date_created)
    if (key) totals.set(key, (totals.get(key) || 0) + toNumber(order.total))
  }
  return totals
})

// The target of a month: the one saved for it, else the latest one before it, else the default
function targetFor(month: string) {
  const exact = targetRows.value.find((row) => row.month === month)
  if (exact) return exact.target
  const earlier = targetRows.value.filter((row) => row.month < month).sort((a, b) => b.month.localeCompare(a.month))[0]
  return earlier ? earlier.target : DEFAULT_TARGET
}

const monthlyTarget = computed(() => targetFor(currentMonthKey.value))
const monthRevenue = computed(() => revenueByMonth.value.get(currentMonthKey.value) || 0)
const monthlyTargetPercent = computed(() =>
  monthlyTarget.value > 0 ? Math.min(100, Math.round((monthRevenue.value / monthlyTarget.value) * 100)) : 0,
)

// Months before this one, newest first, with what was earned in each
const targetHistory = computed(() =>
  targetRows.value
    .filter((row) => row.month < currentMonthKey.value)
    .sort((a, b) => b.month.localeCompare(a.month))
    .map((row) => {
      const earned = revenueByMonth.value.get(row.month) || 0
      return { ...row, earned, percent: row.target > 0 ? Math.round((earned / row.target) * 100) : 0 }
    }),
)

async function loadTargets() {
  try {
    const { data, error } = await supabase.from(TARGETS_TABLE).select('month, target').order('month', { ascending: false })
    if (error) throw error

    targetReady.value = true
    targetRows.value = ((data || []) as { month: string; target: number | string }[])
      .map((row) => ({ month: String(row.month), target: toNumber(row.target) }))
      .filter((row) => row.month && row.target > 0)
  } catch (error: unknown) {
    const code = (error as { code?: string })?.code
    if (code === '42P01' || code === 'PGRST205') targetReady.value = false
    else console.warn('Could not load monthly targets:', error)
  }

  try {
    const { data } = await supabase.auth.getUser()
    if (!data.user) return
    const { data: row } = await supabase.from('profiles').select('role').eq('id', data.user.id).maybeSingle()
    const role = String((row as { role?: string | null } | null)?.role ?? '').trim().toLowerCase()
    canEditTarget.value = ['admin', 'owner'].includes(role)
    targetUserId = data.user.id
  } catch {
    canEditTarget.value = false
  }
}

let targetUserId = ''

function openTarget() {
  targetDraft.value = String(monthlyTarget.value)
  targetError.value = ''
  historyOpen.value = false
  showTarget.value = true
}

function closeTarget() {
  if (!savingTarget.value) showTarget.value = false
}

async function saveTarget() {
  targetError.value = ''
  const value = Math.round(Number(targetDraft.value))

  if (!Number.isFinite(value) || value < 1) {
    targetError.value = 'Enter a target of at least ₱1.'
    return
  }

  if (value > 1000000000) {
    targetError.value = 'That target is too large.'
    return
  }

  savingTarget.value = true

  try {
    const month = currentMonthKey.value
    const { data, error } = await supabase
      .from(TARGETS_TABLE)
      .upsert({ month, target: value, updated_at: new Date().toISOString(), updated_by: targetUserId || null }, { onConflict: 'month' })
      .select('month')

    if (error) throw error
    if (!data || !data.length) throw new Error('The target was not saved. Only an admin can change it.')

    targetRows.value = [...targetRows.value.filter((row) => row.month !== month), { month, target: value }]
    notify('Monthly target saved')
    showTarget.value = false
  } catch (error: unknown) {
    console.error('Save monthly target failed:', error)
    targetError.value = (error as { message?: string })?.message ?? 'Could not save the target.'
  } finally {
    savingTarget.value = false
  }
}

const stats = computed(() => [
  { label: 'Completed Revenue', value: formatCurrency(totalRevenue.value), icon: 'mdi-cash-multiple', color: 'green', help: `${completedOrders.value.length} shipped or delivered orders` },
  { label: 'Total Orders', value: String(totalOrders.value), icon: 'mdi-cart-outline', color: 'blue', help: 'All order statuses in selected period' },
  { label: 'Products', value: String(productCount.value), icon: 'mdi-package-variant-closed', color: 'purple', help: 'Product rows in inventory' },
  { label: 'Avg Order Value', value: formatCurrency(averageOrderValue.value), icon: 'mdi-chart-line', color: 'orange', help: 'Completed orders only' },
])

// Brightest red for the biggest group, then clearly darker steps for each smaller one
const STATUS_SHADES = ['#ff3b4e', '#cf1f33', '#a1172a', '#751020', '#4d0b15', '#2b060c']

const statusSummary = computed(() => {
  const labels: Record<string, string> = {
    pending: 'Pending',
    confirmed: 'Confirmed',
    processing: 'Processing',
    shipped: 'Shipped',
    delivered: 'Delivered',
    cancelled: 'Cancelled',
  }
  const counts = new Map<string, number>()
  for (const order of filteredOrders.value) {
    const key = normalizeStatus(order.status)
    counts.set(key, (counts.get(key) || 0) + 1)
  }
  return Array.from(counts.entries())
    .map(([name, count]) => ({
      name,
      label: labels[name] || capitalize(name),
      count,
    }))
    // Largest group first
    .sort((a, b) => b.count - a.count || a.label.localeCompare(b.label))
    .map((status, index) => ({
      ...status,
      color: STATUS_SHADES[Math.min(index, STATUS_SHADES.length - 1)],
    }))
})

const statusGradient = computed(() => {
  const total = statusSummary.value.reduce((sum, status) => sum + status.count, 0)
  if (!total) return '#edf0f4'
  let start = 0
  const parts = statusSummary.value.map((status) => {
    const end = start + (status.count / total) * 100
    const segment = `${status.color} ${start}% ${end}%`
    start = end
    return segment
  })
  return `conic-gradient(${parts.join(', ')})`
})

const revenuePoints = computed(() => {
  const year = dashboardYear.value

  // Create all 12 months, even when some months have no completed orders.
  const months = Array.from({ length: 12 }, (_, monthIndex) => ({
    label: new Date(year, monthIndex, 1).toLocaleDateString(undefined, {
      month: 'short',
    }),
    total: 0,
  }))

  for (const order of completedOrders.value) {
    if (!order.date_created) continue

    const date = new Date(order.date_created)

    if (Number.isNaN(date.getTime())) continue
    if (date.getFullYear() !== year) continue

    const month = months[date.getMonth()]

    if (month) {
      month.total += toNumber(order.total)
    }
  }

  return months
})

const chartMax = computed(() => Math.max(1, ...revenuePoints.value.map((point) => point.total)))
const chartCoordinates = computed(() => {
  const points = revenuePoints.value
  if (!points.length) return []
  const width = 900
  const height = 280
  return points.map((point, index) => ({
    ...point,
    x: points.length === 1 ? width / 2 : (index / (points.length - 1)) * width,
    y: height - (point.total / chartMax.value) * (height - 12) - 6,
  }))
})
const chartLinePath = computed(() => chartCoordinates.value.map((point, index) => `${index ? 'L' : 'M'} ${point.x} ${point.y}`).join(' '))
const chartAreaPath = computed(() => {
  const points = chartCoordinates.value
  if (!points.length) return ''
  return `${chartLinePath.value} L ${points[points.length - 1].x} 280 L ${points[0].x} 280 Z`
})

const recentOrders = computed(() => [...filteredOrders.value]
  .sort((a, b) => new Date(b.date_created || 0).getTime() - new Date(a.date_created || 0).getTime())
  .slice(0, 5)
  .map((order) => ({
    ...order,
    orderNumber: `ORD-${order.id.slice(0, 8).toUpperCase()}`,
    productSummary: order.items.length
      ? order.items.map((item) => `${itemQuantity(item)}× ${itemName(item)}`).join(', ')
      : 'No item details available',
  })))

const filteredRecentOrders = computed(() => {
  const query = search.value.trim().toLowerCase()
  if (!query) return recentOrders.value
  return recentOrders.value.filter((order) =>
    `${order.orderNumber} ${order.productSummary}`.toLowerCase().includes(query),
  )
})

const topProducts = computed(() => {
  const totals = new Map<string, { quantity: number; revenue: number }>()
  for (const order of completedOrders.value) {
    for (const item of order.items) {
      const name = itemName(item)
      if (!name) continue
      const quantity = itemQuantity(item)
      const itemRevenue = toNumber(item.price) * quantity
      const current = totals.get(name) || { quantity: 0, revenue: 0 }
      current.quantity += quantity
      current.revenue += itemRevenue
      totals.set(name, current)
    }
  }
  return Array.from(totals.entries())
    .map(([name, value]) => ({ name, ...value }))
    .sort((a, b) => b.quantity - a.quantity || b.revenue - a.revenue)
    .slice(0, 5)
    .map((product, index) => ({ ...product, rank: index + 1 }))
})

const pageTitle = computed(() => ({
  Orders: 'Order Management',
  Users: 'User Management',
  Analytics: 'Sales Analytics',
  Inventory: 'Inventory Management',
  Reports: 'Business Reports',
  Messages: 'Customer Messages',
  Settings: 'Settings & Security',
} as Record<string, string>)[activeNav.value] ?? 'Dashboard Overview')

function toNumber(value: unknown) {
  const number = Number(value)
  return Number.isFinite(number) ? number : 0
}

function normalizeStatus(value: string | null) {
  return (value || 'pending').trim().toLowerCase()
}

function isCompleted(status: string | null) {
  return COMPLETED_STATUSES.has(normalizeStatus(status))
}

function capitalize(value: string) {
  return value ? value.charAt(0).toUpperCase() + value.slice(1) : 'Pending'
}

function itemName(item: OrderItem) {
  return typeof item.product_name === 'string' && item.product_name.trim() ? item.product_name.trim() : 'Unnamed product'
}

function itemQuantity(item: OrderItem) {
  const quantity = Math.floor(toNumber(item.quantity))
  return quantity > 0 ? quantity : 1
}

function parseItems(value: unknown): OrderItem[] {
  if (Array.isArray(value)) return value as OrderItem[]
  if (typeof value === 'string') {
    try {
      const parsed = JSON.parse(value)
      return Array.isArray(parsed) ? parsed as OrderItem[] : []
    } catch {
      return []
    }
  }
  return []
}

function formatCurrency(value: unknown) {
  const amount = Number(value)

  return `₱${(Number.isFinite(amount) ? amount : 0).toLocaleString(undefined, {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  })}`
}

function formatCompactCurrency(value: number) {
  if (value >= 1000000) return `₱${(value / 1000000).toFixed(1)}M`
  if (value >= 1000) return `₱${(value / 1000).toFixed(0)}K`
  return formatCurrency(value)
}

function localDateKey(date: Date) {
  const year = date.getFullYear()
  const month = String(date.getMonth() + 1).padStart(2, '0')
  const day = String(date.getDate()).padStart(2, '0')

  return `${year}-${month}-${day}`
}

function isInsideAppliedRange(order: DashboardOrder) {
  if (!order.date_created) return false

  const date = new Date(order.date_created)

  if (Number.isNaN(date.getTime())) return false

  const key = localDateKey(date)

  if (appliedFrom.value && key < appliedFrom.value) return false
  if (appliedTo.value && key > appliedTo.value) return false

  return true
}

function setYearRange(year = new Date().getFullYear()) {
  dashboardYear.value = year
  appliedFrom.value = `${year}-01-01`
  appliedTo.value = `${year}-12-31`
}

function setMonthRange(month: string | null) {
  if (!month) {
    setYearRange()
    return
  }

  const [year, monthNumber] = month.split('-').map(Number)

  if (
    !year ||
    !monthNumber ||
    monthNumber < 1 ||
    monthNumber > 12
  ) {
    setYearRange()
    return
  }

  dashboardYear.value = year

  const start = new Date(year, monthNumber - 1, 1)
  const end = new Date(year, monthNumber, 0)

  appliedFrom.value = localDateKey(start)
  appliedTo.value = localDateKey(end)
}

// "2026-03" for this month (offset 0), last month (offset 1), and so on
function monthValue(offset: number) {
  const date = new Date(new Date().getFullYear(), new Date().getMonth() - offset, 1)
  return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}`
}

// Which choice in the dropdown is active
const periodMode = computed<'year' | 'this' | 'last' | 'month' | 'custom'>(() => {
  if (customFrom.value || customTo.value) return 'custom'
  if (!selectedMonth.value) return 'year'
  if (selectedMonth.value === monthValue(0)) return 'this'
  if (selectedMonth.value === monthValue(1)) return 'last'
  return 'month'
})

// A month (or null for the whole current year) applies right away
function chooseMonth(value: string | null) {
  selectedMonth.value = value
  customFrom.value = ''
  customTo.value = ''
  draftFrom.value = ''
  draftTo.value = ''
  setMonthRange(value)
  showDateFilter.value = false
}

function applyCustomRange() {
  const from = draftFrom.value
  const to = draftTo.value

  if (!from && !to) {
    notify('Pick a From or To date first.')
    return
  }

  if (from && to && from > to) {
    notify('The From date must be on or before the To date.')
    return
  }

  // Keep the January–December chart within one year.
  if (from && to && from.slice(0, 4) !== to.slice(0, 4)) {
    notify('Choose dates within the same year for the monthly chart.')
    return
  }

  const rangeYear = Number((from || to).slice(0, 4))

  selectedMonth.value = null
  customFrom.value = from
  customTo.value = to
  dashboardYear.value = rangeYear
  appliedFrom.value = from || `${rangeYear}-01-01`
  appliedTo.value = to || `${rangeYear}-12-31`
  showDateFilter.value = false
}

// Opening the dropdown shows the range that is currently applied
watch(showDateFilter, (open) => {
  if (open) {
    draftFrom.value = customFrom.value
    draftTo.value = customTo.value
  } else {
    showMonths.value = false
  }
})

async function loadDashboard() {
  loading.value = true
  loadError.value = ''
  try {
    // The Orders page showed that selecting `items` can currently cause a 400.
    // Load the safe columns first, then attempt items separately.
    const { data: baseData, error: baseError } = await supabase
      .from('orders')
      .select('id, total, status, address, date_created')
      .order('date_created', { ascending: false })

    if (baseError) throw baseError

    let itemsById = new Map<string, OrderItem[]>()
    const { data: itemData, error: itemError } = await supabase
      .from('orders')
      .select('id, items')

    if (!itemError) {
      for (const row of itemData || []) {
        itemsById.set(row.id, parseItems(row.items))
      }
    } else {
      console.warn('Could not load order items for dashboard:', itemError)
    }

    orders.value = ((baseData || []) as DatabaseOrder[]).map((order) => ({
      ...order,
      items: itemsById.get(order.id) || [],
    }))

    const { count, error: productError } = await supabase
      .from('products')
      .select('id', { count: 'exact', head: true })

    if (productError) throw productError
    productCount.value = count || 0
    await loadStockAlerts()

    buildNotifications()
  } catch (error: unknown) {
    console.error('Dashboard load failed:', error)
    loadError.value = error instanceof Error ? error.message : 'Could not load dashboard data.'
  } finally {
    loading.value = false
  }
}

function csvEscape(value: unknown) {
  const text = String(value ?? '')
  return /[",\n]/.test(text) ? `"${text.replace(/"/g, '""')}"` : text
}

async function exportOverview() {
  exporting.value = true
  try {
    const rows = [
      ['Order ID', 'Date', 'Status', 'Total', 'Address'],
      ...filteredOrders.value.map((order) => [
        `ORD-${order.id.slice(0, 8).toUpperCase()}`,
        order.date_created || '',
        normalizeStatus(order.status),
        toNumber(order.total).toFixed(2),
        order.address || '',
      ]),
    ]
    const csv = rows.map((row) => row.map(csvEscape).join(',')).join('\n')
    const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' })
    const url = URL.createObjectURL(blob)
    const link = document.createElement('a')
    link.href = url
    link.download = `tikboy-dashboard-${new Date().toISOString().slice(0, 10)}.csv`
    link.click()
    URL.revokeObjectURL(url)
    notify('Dashboard data exported.')
  } finally {
    exporting.value = false
  }
}

function readLastSeen() {
  try {
    const saved = localStorage.getItem(LAST_SEEN_KEY)
    if (saved) return saved
  } catch {
    // browser storage can be unavailable; fall back to "now"
  }

  // First time on this browser: existing orders count as already seen
  const now = new Date().toISOString()
  saveLastSeen(now)
  return now
}

function saveLastSeen(value: string) {
  try {
    localStorage.setItem(LAST_SEEN_KEY, value)
  } catch {
    // ignore
  }
}

function toNotification(order: DatabaseOrder): OrderNotification {
  return {
    id: order.id,
    orderNumber: `ORD-${order.id.slice(0, 8).toUpperCase()}`,
    total: toNumber(order.total),
    createdAt: order.date_created || new Date().toISOString(),
  }
}

function isUnread(item: OrderNotification) {
  return new Date(item.createdAt).getTime() > new Date(lastSeen.value).getTime()
}

function timeAgo(value: string) {
  const diff = Date.now() - new Date(value).getTime()
  if (!Number.isFinite(diff) || diff < 60000) return 'Just now'

  const minutes = Math.floor(diff / 60000)
  if (minutes < 60) return `${minutes} min ago`

  const hours = Math.floor(minutes / 60)
  if (hours < 24) return `${hours} hr ago`

  return new Date(value).toLocaleDateString()
}

function markAllRead() {
  const newest = notifications.value.reduce(
    (max, item) => Math.max(max, new Date(item.createdAt).getTime()),
    Date.now(),
  )

  lastSeen.value = new Date(newest).toISOString()
  saveLastSeen(lastSeen.value)
}

function openNotification() {
  markAllRead()
  showNotifications.value = false
  activeNav.value = 'Orders'
}

// ---- Low-stock notifications ----

function readSeenStock(): string[] {
  try {
    const saved = JSON.parse(localStorage.getItem(SEEN_STOCK_KEY) || '[]')
    return Array.isArray(saved) ? saved.map(String) : []
  } catch {
    return []
  }
}

function saveSeenStock() {
  try {
    localStorage.setItem(SEEN_STOCK_KEY, JSON.stringify(seenStockKeys.value))
  } catch {
    // ignore
  }
}

// The stock number is part of the key, so a product that is restocked and later
// runs low again (or drops further) shows up as unread again.
function stockKey(alert: StockNotification) {
  return `${alert.id}:${alert.stock}`
}

function isStockUnread(alert: StockNotification) {
  return !seenStockKeys.value.includes(stockKey(alert))
}

function markAllStockRead() {
  seenStockKeys.value = stockAlerts.value.map(stockKey)
  saveSeenStock()
}

function markEverythingRead() {
  markAllRead()
  markAllStockRead()
  markMessagesRead(messageAlerts.value.flatMap((alert) => alert.unreadIds))
}

function openStockNotification() {
  markAllStockRead()
  showNotifications.value = false
  activeNav.value = 'Inventory'
}

function openFeedItem(item: FeedItem) {
  if (item.kind === 'order') openNotification()
  else if (item.kind === 'message') openMessageNotification(item)
  else openStockNotification()
}

// ---- New customer messages ----

// The customer app saves its own clock time, so the clock time as saved is used
function clockTime(raw: string) {
  const match = raw.trim().match(/^(\d{4}-\d{2}-\d{2})[ T](\d{2}:\d{2}(?::\d{2}(?:\.\d+)?)?)/)
  return match ? `${match[1]}T${match[2]}` : raw
}

function timeAgoClock(value: string) {
  const time = new Date(clockTime(value)).getTime()
  const diff = Date.now() - time
  if (!Number.isFinite(diff) || diff < 60000) return 'Just now'

  const minutes = Math.floor(diff / 60000)
  if (minutes < 60) return `${minutes} min ago`

  const hours = Math.floor(minutes / 60)
  if (hours < 24) return `${hours} hr ago`

  return new Date(time).toLocaleDateString()
}

function messagePreview(text: string) {
  if (/^https?:\/\/\S+\.(png|jpe?g|gif|webp)(\?\S*)?$/i.test(text.trim())) return 'Sent a photo'
  const clean = text.replace(/\s+/g, ' ').trim()
  return clean.length > 40 ? `${clean.slice(0, 40)}...` : clean
}

async function loadMessageAlerts() {
  const { data, error } = await supabase.from(MESSAGES_TABLE).select('*')

  if (error) {
    console.warn('Could not load message alerts:', error)
    return
  }

  const groups = new Map<string, Record<string, unknown>[]>()

  for (const row of (data || []) as Record<string, unknown>[]) {
    if (STAFF_SENDER.test(String(row.sender ?? ''))) continue
    if (row.archived) continue

    const key = String(row.user_id ?? row.id)
    groups.set(key, [...(groups.get(key) || []), row])
  }

  messageAlerts.value = Array.from(groups.entries())
    .map(([key, rows]) => {
      const sorted = [...rows].sort(
        (a, b) => new Date(clockTime(String(a.created_at ?? ''))).getTime() - new Date(clockTime(String(b.created_at ?? ''))).getTime(),
      )
      const latest = sorted[sorted.length - 1]
      const unreadIds = sorted.filter((row) => !row.is_read).map((row) => String(row.id))

      return {
        key,
        name: String(latest.user_name ?? '').trim() || 'a customer',
        preview: messagePreview(String(latest.message ?? '')),
        createdAt: String(latest.created_at ?? ''),
        unread: unreadIds.length > 0,
        unreadIds,
      }
    })
    .sort((a, b) => new Date(clockTime(b.createdAt)).getTime() - new Date(clockTime(a.createdAt)).getTime())
    .slice(0, MAX_NOTIFICATIONS)
}

// Marks messages as read for everyone (the Messages page uses the same marker)
async function markMessagesRead(ids: string[]) {
  if (!ids.length) return

  const { error } = await supabase.from(MESSAGES_TABLE).update({ is_read: true }).in('id', ids)

  if (error) {
    console.warn('Could not mark messages as read:', error)
    return
  }

  messageAlerts.value = messageAlerts.value.map((alert) => {
    const unreadIds = alert.unreadIds.filter((id) => !ids.includes(id))
    return { ...alert, unreadIds, unread: unreadIds.length > 0 }
  })
}

async function openMessageNotification(item: FeedItem) {
  const alert = messageAlerts.value.find((entry) => entry.key === item.key2)
  showNotifications.value = false
  activeNav.value = 'Messages'
  if (alert) await markMessagesRead(alert.unreadIds)
}

function subscribeToMessageChanges() {
  messagesChannel = supabase
    .channel('dashboard-message-alerts')
    .on('postgres_changes', { event: '*', schema: 'public', table: MESSAGES_TABLE }, (payload) => {
      loadMessageAlerts()

      if (payload.eventType === 'INSERT') {
        const row = payload.new as Record<string, unknown>
        if (!STAFF_SENDER.test(String(row.sender ?? ''))) {
          notify(`New message from ${String(row.user_name ?? '').trim() || 'a customer'}`)
        }
      }
    })
    .subscribe()
}

function productLabel(name: string, category: string | null, size: string | null) {
  const variant = [category, size].filter(Boolean).join(' – ')
  return variant ? `${name} (${variant})` : name
}

// The low-stock level is set on the Settings page (falls back to 30)
async function loadLowStockLevel() {
  try {
    const { data } = await supabase.from('store_settings').select('low_stock_level').eq('id', 1).maybeSingle()
    const level = Number((data as { low_stock_level?: number } | null)?.low_stock_level)
    if (Number.isFinite(level) && level > 0) lowStockLevel.value = Math.floor(level)
  } catch {
    // keep the default
  }
}

async function loadStockAlerts() {
  await loadLowStockLevel()
  const { data, error } = await supabase
    .from('products')
    .select('id, name, category, size, stock')
    .order('name')

  if (error) {
    console.warn('Could not load stock alerts:', error)
    return
  }

  stockAlerts.value = (data || [])
    .map((row) => {
      const stock = Number(row.stock) || 0
      return {
        id: String(row.id),
        label: productLabel(row.name, row.category, row.size),
        stock,
        out: stock <= 0,
      }
    })
    .filter((alert) => alert.stock < lowStockLevel.value)
    .sort((a, b) => a.stock - b.stock || a.label.localeCompare(b.label)) // emptiest first

  // Forget "seen" entries that no longer apply so the list doesn't grow forever
  const current = new Set(stockAlerts.value.map(stockKey))
  seenStockKeys.value = seenStockKeys.value.filter((key) => current.has(key))
  saveSeenStock()
}

function subscribeToStockChanges() {
  productsChannel = supabase
    .channel('dashboard-stock-alerts')
    .on('postgres_changes', { event: '*', schema: 'public', table: 'products' }, () => {
      loadStockAlerts()
    })
    .subscribe()
}

function buildNotifications() {
  if (!newOrderAlerts.value) {
    notifications.value = []
    return
  }

  notifications.value = [...orders.value]
    .filter((order) => order.date_created)
    .sort((a, b) => new Date(b.date_created!).getTime() - new Date(a.date_created!).getTime())
    .slice(0, MAX_NOTIFICATIONS)
    .map(toNotification)
}

async function loadAlertPreference() {
  try {
    const { data } = await supabase.auth.getUser()
    const meta = (data.user?.user_metadata ?? {}) as Record<string, any>
    const saved = meta.notifications?.newOrder
    if (typeof saved === 'boolean') newOrderAlerts.value = saved
  } catch (error: unknown) {
    console.warn('Could not read notification preference:', error)
  }
}

function handleNewOrder(row: Record<string, unknown>) {
  const id = String(row.id ?? '')
  if (!id || orders.value.some((order) => order.id === id)) return

  const order: DashboardOrder = {
    id,
    total: (row.total ?? null) as DatabaseOrder['total'],
    status: (row.status ?? null) as string | null,
    address: (row.address ?? null) as string | null,
    date_created: (row.date_created ?? new Date().toISOString()) as string,
    items: parseItems(row.items),
  }

  // Keep the overview numbers up to date
  orders.value = [order, ...orders.value]

  if (!newOrderAlerts.value) return

  const item = toNotification(order)
  notifications.value = [item, ...notifications.value].slice(0, MAX_NOTIFICATIONS)
  notify(`New order ${item.orderNumber} – ${formatCurrency(item.total)}`)
}

function subscribeToNewOrders() {
  ordersChannel = supabase
    .channel('dashboard-new-orders')
    .on(
      'postgres_changes',
      { event: 'INSERT', schema: 'public', table: 'orders' },
      (payload) => handleNewOrder(payload.new as Record<string, unknown>),
    )
    .subscribe()
}

function notify(message: string) {
  notice.value = message
  snackbar.value = true
}

setYearRange()

onMounted(async () => {
  await loadAlertPreference()
  await loadDashboard()
  await loadTargets()
  await loadMessageAlerts()
  subscribeToNewOrders()
  subscribeToStockChanges()
  subscribeToMessageChanges()
})

onBeforeUnmount(() => {
  if (ordersChannel) supabase.removeChannel(ordersChannel)
  if (productsChannel) supabase.removeChannel(productsChannel)
  if (messagesChannel) supabase.removeChannel(messagesChannel)
})
</script>

<style scoped>
.dashboard { display:flex; min-height:100vh; background:#f8f9fb; color:#081d3d; font-family:Roboto,sans-serif; }
button { cursor:pointer; font:inherit; }
button:disabled { cursor:not-allowed; opacity:.65; }
.sidebar { position:sticky; top:0; display:flex; flex:0 0 320px; flex-direction:column; width:320px; height:100vh; overflow:hidden; border-right:1px solid #e4e7ec; background:#fff; }
.brand { display:flex; align-items:center; gap:14px; height:125px; padding:24px; border-bottom:1px solid #eef0f3; }
.brand-placeholder { display:grid; width:64px; height:64px; place-items:center; border:1px solid #e4e7ec; border-radius:14px; color:#d1283a; font-size:30px; font-weight:900; }
.brand strong { display:block; font-size:26px; letter-spacing:.4px; }
.brand span { color:#68758b; font-size:14px; }
nav { flex:1; overflow-y:auto; padding:20px 16px; scrollbar-color:#c4cad3 transparent; }
nav button,.logout { display:flex; align-items:center; gap:15px; width:100%; min-height:52px; padding:0 18px; border:0; border-radius:13px; background:transparent; color:#44536a; font-size:16px; font-weight:600; text-align:left; }
nav button + button { margin-top:5px; }
nav button { position:relative; }
nav button:hover,.logout:hover { background:#f4f6f9; }
nav button.active { background:linear-gradient(135deg,#ea3b4b,#d8273a); box-shadow:0 10px 18px rgba(209,40,58,.2); color:#fff; }
.sidebar-bottom { padding:18px; border-top:1px solid #eef0f3; background:#fff; }
.target { position:relative; display:block; cursor:pointer; width:100%; padding:15px; border:0; border-radius:15px; background:linear-gradient(135deg,#fff1f2,#fde5e8); color:#59677c; text-align:left; }
.target:hover { box-shadow:0 6px 14px rgba(209,40,58,.14); }
.target span,.target strong { display:block; }
.target strong { margin-top:6px; color:#112746; font-size:17px; }
.target em { position:absolute; top:42px; right:15px; color:#d1283a; font-style:normal; }
.target .target-track { display:block; height:8px; margin-top:12px; overflow:hidden; border-radius:10px; background:#dfe6ee; }
.target i { display:block; height:100%; border-radius:inherit; background:linear-gradient(90deg,#db2b3e,#ee4b59); }
.logout { margin-top:14px; }
.content { min-width:0; flex:1; }
.topbar { display:flex; align-items:center; justify-content:space-between; min-height:105px; padding:18px 34px; border-bottom:1px solid #dfe3e8; background:#fff; box-shadow:0 2px 3px rgba(0,0,0,.06); }
h1,h2 { margin:0; font-weight:800; }
h1 { font-size:29px; }
h2 { font-size:23px; }
.topbar p { margin:6px 0 0; color:#6d798d; font-size:15px; }
.top-actions { display:flex; align-items:center; gap:14px; }
.search { display:flex; align-items:center; gap:10px; width:260px; height:48px; padding:0 14px; border:1px solid #d2d8e1; border-radius:12px; color:#8a96a8; }
.search input { width:100%; border:0; outline:0; color:#243855; font:inherit; }
.icon-button { border:0; background:transparent; color:#3c4b62; }
.outline-button { display:flex; align-items:center; gap:8px; height:46px; padding:0 14px; border:1px solid #d3d9e2; border-radius:11px; background:#fff; color:#111; font-weight:600; }
.outline-button:hover { background:#f8f9fb; }
.page-body { padding:34px; }
.load-error { margin-bottom:20px; }
.quick-actions { display:grid; grid-template-columns:repeat(5,minmax(150px,1fr)); gap:16px; }
.quick-actions button { display:flex; align-items:center; gap:13px; min-height:82px; padding:16px; border:1px solid #dfe4eb; border-radius:17px; background:#fff; color:#071d3d; font-size:15px; font-weight:700; text-align:left; }
.quick-actions button:hover { border-color:#cbd3de; background:#fafbfc; }
.quick-actions span,.stat-icon { display:grid; width:46px; height:46px; place-items:center; border-radius:12px; flex:0 0 auto; }
.pink { background:#fde9ed; color:#df3347; }.blue { background:#e0ecff; color:#1263ed; }.purple { background:#f0e3ff; color:#9829ff; }.green { background:#d9fbe7; color:#00ac4e; }.orange { background:#ffecd2; color:#ff5317; }
.dashboard-loader { margin:24px 0 0; }
.stat-grid { display:grid; grid-template-columns:repeat(4,1fr); gap:22px; margin-top:28px; }
.stat-card,.panel { border:1px solid #e0e5ec; border-radius:20px; background:#fff; box-shadow:0 2px 3px rgba(11,32,62,.04); }
.stat-card { min-height:190px; padding:26px; }
.stat-card p { margin:20px 0 8px; color:#355173; font-size:15px; }.stat-card strong { display:block; font-size:29px; letter-spacing:.3px; }.stat-card small { display:block; margin-top:9px; color:#718096; font-size:12px; }
.chart-grid,.lower-grid { display:grid; grid-template-columns:2fr 1fr; gap:22px; margin-top:26px; }.lower-grid { grid-template-columns:1fr 1fr; }
.panel { padding:28px 25px; }.revenue-panel,.categories { min-height:390px; }
.panel-heading { display:flex; align-items:center; justify-content:space-between; gap:16px; margin-bottom:22px; }.panel-heading button { border:0; background:transparent; color:#df263a; font-weight:600; }.panel-subtitle { color:#718096; font-size:13px; }
.revenue-chart-wrap { display:grid; grid-template-columns:70px 1fr; height:275px; }.chart-y-labels { display:flex; flex-direction:column; justify-content:space-between; padding:0 10px 0 0; color:#6d798d; font-size:12px; text-align:right; }.revenue-chart { width:100%; height:100%; border-left:2px solid #8d9ab0; background:repeating-linear-gradient(to bottom,transparent 0,transparent 67px,#e6e9ed 68px,transparent 69px); }.chart-labels { display:flex; justify-content:space-between; gap:8px; margin:10px 0 0 70px; overflow:hidden; color:#6d798d; font-size:12px; }.chart-labels span { flex:1; min-width:max-content; text-align:center; }.empty-chart,.empty-panel { display:grid; min-height:230px; place-items:center; color:#718096; text-align:center; }.empty-panel { min-height:150px; }
.donut { width:175px; aspect-ratio:1; margin:35px auto 22px; border-radius:50%; mask:radial-gradient(transparent 0 53%,#000 54%); }.categories ul { margin:0; padding:0; list-style:none; }.categories li { display:flex; align-items:center; gap:10px; margin:12px 0; color:#263f5e; font-size:14px; }.categories li i { width:13px; height:13px; border-radius:50%; }.categories li strong { margin-left:auto; color:#0a213f; }
.order { display:grid; grid-template-columns:46px 1fr auto; align-items:center; gap:13px; padding:14px 10px; border-radius:14px; }.order:nth-of-type(odd) { background:#fafbfc; }.order-icon { display:grid; width:46px; height:46px; place-items:center; border-radius:11px; background:#fde9ed; color:#e53347; }.order strong,.top-product strong { display:block; }.order small,.top-product small { display:block; margin-top:4px; color:#60708a; font-size:13px; }.order > div:last-child { text-align:right; }.order em { display:inline-block; margin-top:7px; padding:4px 9px; border-radius:9px; font-size:12px; font-style:normal; }.delivered { background:#d9fbe7; color:#009848; }.shipped { background:#e2edff; color:#1458de; }.processing { background:#fff7c9; color:#b47b00; }.pending { background:#fff0d9; color:#d86500; }
.top-products-panel h2 { margin-bottom:18px; }.top-product { display:grid; grid-template-columns:42px 1fr auto; align-items:center; gap:12px; padding:10px 0; }.top-product > b { display:grid; width:36px; height:36px; place-items:center; border-radius:11px; background:#df3144; color:#fff; }.top-product em { color:#d9283d; font-size:16px; font-style:normal; font-weight:700; text-align:right; }.date-dialog { border-radius:16px; }.date-help { margin:-4px 0 18px; color:#6d798d; font-size:13px; }
@media(max-width:1300px){.sidebar{flex-basis:265px;width:265px}.quick-actions{grid-template-columns:repeat(3,1fr)}.stat-grid{grid-template-columns:repeat(2,1fr)}.search{width:200px}.topbar{padding:18px 25px}.page-body{padding:26px}}
@media(max-width:960px){.chart-grid,.lower-grid{grid-template-columns:1fr}.top-actions{flex-wrap:wrap;justify-content:flex-end}.search{width:180px}}
@media(max-width:860px){.dashboard{display:block}.sidebar{position:static;width:100%;height:auto}.brand{height:94px;padding:16px}.brand-placeholder{width:55px;height:55px}.sidebar nav{display:flex;gap:5px;overflow:auto;padding:10px}.sidebar nav button{width:auto;min-width:max-content;min-height:43px;padding:0 12px;font-size:14px}.sidebar-bottom{display:none}.topbar{flex-direction:column;align-items:flex-start;gap:16px;height:auto;padding:22px}.top-actions{width:100%;justify-content:flex-start}.search{flex:1;width:auto}.page-body{padding:20px}.quick-actions{grid-template-columns:1fr 1fr}.chart-labels span:nth-child(even){display:none}}
@media(max-width:540px){h1{font-size:24px}.top-actions .outline-button:last-child{display:none}.quick-actions,.stat-grid{grid-template-columns:1fr}.search{width:auto}.panel{padding:22px 16px}.top-product{grid-template-columns:38px 1fr}.top-product em{grid-column:2;text-align:left}.chart-y-labels{font-size:10px}.revenue-chart-wrap{grid-template-columns:52px 1fr}.chart-labels{margin-left:52px;font-size:10px}.order{padding:12px 0}.order-icon{width:40px;height:40px}}
.bell-button { position:relative; display:grid; width:46px; height:46px; place-items:center; border-radius:11px; }
.bell-button:hover { background:#f4f6f9; }
.bell-badge { position:absolute; top:2px; right:1px; display:grid; min-width:20px; height:20px; padding:0 5px; place-items:center; border:2px solid #fff; border-radius:999px; background:#d1283a; color:#fff; font-size:11px; font-weight:700; }
.notification-panel { width:390px; max-width:calc(100vw - 32px); max-height:440px; overflow-y:auto; padding:14px; border:1px solid #dfe5ec; border-radius:14px; background:#fff; box-shadow:0 8px 24px rgba(11,32,62,.12); scrollbar-width:none; }
.notification-panel::-webkit-scrollbar { display:none; }
.panel-label { margin:4px 0 8px; color:#62738d; font-size:13px; font-weight:700; letter-spacing:.04em; text-transform:uppercase; }
.notification-empty { padding:24px 12px; color:#718096; text-align:center; }
.notification-item { display:flex; align-items:center; gap:12px; width:100%; padding:10px 12px; border:0; border-radius:8px; background:transparent; color:#0a1830; text-align:left; }
.notification-item + .notification-item { margin-top:2px; }
.notification-item:hover { background:#f2f4f7; }
.notification-item.unread { background:#fff5f6; }
.notification-icon { display:grid; flex:0 0 auto; width:38px; height:38px; place-items:center; border-radius:10px; background:#fde9ed; color:#d42e40; }
.notification-text { flex:1; min-width:0; }
.notification-text strong,.notification-text small { display:block; }
.notification-text strong { color:#0a1830; font-size:15px; font-weight:600; }
.notification-item.unread .notification-text strong { color:#d42e40; }
.notification-text small { margin-top:3px; color:#62738d; font-size:13px; }
.panel-action { width:100%; height:40px; margin-top:14px; border:0; border-radius:10px; background:#d42e40; color:#fff; font-weight:700; }
.panel-action:hover:not(:disabled) { background:#bd2636; }
.unread-dot { flex:0 0 auto; width:10px; height:10px; border-radius:50%; background:#d42e40; }

/* Collapsible sidebar: appended overrides leave the original page styles intact. */
.topbar-heading {
  display: flex;
  align-items: center;
  gap: 14px;
  min-width: 0;
}

.topbar-title {
  min-width: 0;
}

.sidebar-toggle {
  display: grid;
  place-items: center;
  flex: 0 0 42px;
  width: 42px;
  height: 42px;
  padding: 0;
  border: 1px solid #d3d9e2;
  border-radius: 11px;
  background: #fff;
  color: #44536a;
}

.sidebar-toggle:hover {
  border-color: #edbec5;
  background: #fff1f3;
  color: #d1283a;
}

.sidebar-toggle:focus-visible,
.sidebar nav button:focus-visible,
.sidebar .logout:focus-visible {
  outline: 3px solid #276bcc;
  outline-offset: 2px;
}

@media (min-width: 861px) {
  .sidebar {
    transition: width 180ms ease, flex-basis 180ms ease;
  }

  .sidebar-collapsed .sidebar {
    flex: 0 0 88px;
    width: 88px;
  }

  .sidebar-collapsed .brand {
    justify-content: center;
    padding: 16px 10px;
  }

  .sidebar-collapsed .brand-placeholder {
    flex: 0 0 48px;
    width: 48px;
    height: 48px;
    font-size: 25px;
  }

  .sidebar-collapsed .brand-text,
  .sidebar-collapsed .sidebar nav button > span,
  .sidebar-collapsed .target,
  .sidebar-collapsed .logout > span {
    display: none;
  }

  .sidebar-collapsed .sidebar nav {
    padding: 20px 12px;
  }

  .sidebar-collapsed .sidebar nav button,
  .sidebar-collapsed .logout {
    justify-content: center;
    gap: 0;
    min-width: 0;
    padding: 0;
  }

  .sidebar-collapsed .sidebar-bottom {
    padding: 14px 12px;
  }

  .sidebar-collapsed .logout {
    margin-top: 0;
  }
}

@media (max-width: 860px) {
  /* The toggle remains in the topbar even while the sidebar is hidden. */
  .sidebar-collapsed .sidebar {
    display: none;
  }

  .topbar-heading {
    width: 100%;
    gap: 12px;
  }

  .topbar-title h1 {
    overflow-wrap: anywhere;
  }
}

@media (prefers-reduced-motion: reduce) {
  .sidebar {
    transition: none;
  }
}

/* Red number on the sidebar */
.nav-badge { display:grid; flex:0 0 auto; min-width:24px; height:24px; margin-left:auto; padding:0 7px; place-items:center; border-radius:999px; background:#d1283a; color:#fff; font-size:12px; font-weight:700; line-height:1; }
nav button.active .nav-badge { background:#fff; color:#d1283a; }
.sidebar-collapsed .nav-badge { position:absolute; top:5px; right:9px; min-width:20px; height:20px; margin:0; padding:0 5px; border:2px solid #fff; font-size:11px; }
.sidebar-collapsed nav button.active .nav-badge { background:#fff; border-color:#d1283a; }

/* Period dropdown */
.period-menu { width:300px; max-width:calc(100vw - 32px); padding:14px; border:1px solid #dfe5ec; border-radius:14px; background:#fff; box-shadow:0 8px 24px rgba(11,32,62,.12); }
.period-section { margin-top:14px; padding-top:12px; border-top:1px solid #e8ecf1; }
.period-option { display:flex; align-items:center; justify-content:space-between; width:100%; height:40px; padding:0 12px; border:0; border-radius:8px; background:transparent; color:#0a1830; font-size:15px; font-weight:600; text-align:left; }
.period-option:hover { background:#f2f4f7; }
.period-option.active { background:#fff5f6; color:#d42e40; }
.period-field { width:100%; height:40px; padding:0 10px; border:1px solid #d1d9e4; border-radius:8px; background:#fff; color:#122947; font:inherit; font-size:15px; color-scheme:light; }
.period-field:focus { border-color:#d42e40; outline:none; }
.period-dates { display:flex; gap:8px; }
.period-dates label { flex:1; min-width:0; color:#62738d; font-size:12px; font-weight:700; }
.period-dates .period-field { margin-top:4px; padding:0 6px; font-size:14px; }
.period-help { margin:8px 0 0; color:#718096; font-size:12px; }
.period-apply { width:100%; height:42px; margin-top:10px; border:0; border-radius:10px; background:#d42e40; color:#fff; font-size:15px; font-weight:700; }
.period-apply:hover { background:#bd2636; }

/* Notification types */
.notification-tabs { display:flex; gap:6px; margin-bottom:10px; padding:4px; border:1px solid #dfe5ec; border-radius:12px; background:#f6f8fa; }
.notification-tab { display:flex; flex:1; align-items:center; justify-content:center; gap:5px; min-width:0; height:34px; padding:0 4px; border:0; border-radius:9px; background:transparent; color:#355173; font-size:12px; font-weight:700; }
.notification-tab.active { background:#d42e40; color:#fff; }
.tab-count { display:grid; min-width:18px; height:18px; padding:0 5px; place-items:center; border-radius:999px; background:#d42e40; color:#fff; font-size:11px; }
.notification-tab.active .tab-count { background:#fff; color:#d42e40; }

.notification-icon.order { background:#e0ecff; color:#1263ed; }
.notification-icon.message { background:#f0e3ff; color:#9829ff; }
.notification-icon.stock { background:#ffecd2; color:#e06a00; }
.notification-icon.stock.out { background:#ffe3e3; color:#d92e40; }

.type-tag { display:inline-block; margin-bottom:3px; padding:2px 8px; border-radius:999px; font-size:11px; font-weight:700; letter-spacing:.02em; }
.type-tag.order { background:#e0ecff; color:#1263ed; }
.type-tag.message { background:#f0e3ff; color:#8a1fe6; }
.type-tag.stock { background:#ffecd2; color:#c25700; }
.type-tag.stock.out { background:#ffe3e3; color:#d92e40; }

.notification-item.message.unread { background:#faf4ff; }
.notification-item.message.unread .notification-text strong { color:#8a1fe6; }
.notification-item.stock.unread { background:#fff8ee; }
.notification-item.stock.out.unread { background:#fff5f6; }
.notification-item.order.unread { background:#f3f7ff; }
.notification-item.order.unread .notification-text strong { color:#1263ed; }
.notification-item.stock.unread .notification-text strong { color:#c25700; }
.notification-item.stock.out.unread .notification-text strong { color:#d92e40; }
/* Compact period menu */
.period-menu { width:250px; padding:10px; }
.period-menu .panel-label { margin:2px 0 6px; font-size:11px; }
.period-menu .panel-label.period-section { margin-top:10px; padding-top:8px; }
.period-option { height:34px; padding:0 10px; font-size:14px; }
.period-field { height:34px; font-size:14px; }
.period-dates .period-field { padding:0 4px; font-size:13px; }
.period-dates label { font-size:11px; }
.period-help { margin:6px 0 0; font-size:11px; }
.period-apply { height:36px; margin-top:8px; font-size:14px; }
.month-list { max-height:150px; margin-top:4px; padding:4px; overflow-y:auto; border:1px solid #e3e8ef; border-radius:8px; }
.month-item { display:block; width:100%; height:30px; padding:0 8px; border:0; border-radius:6px; background:transparent; color:#0a1830; font:inherit; font-size:14px; text-align:left; }
.month-item:hover { background:#f2f4f7; }
.month-item.active { background:#fff5f6; color:#d42e40; font-weight:700; }
.month-trigger { display:flex; align-items:center; justify-content:space-between; text-align:left; }

/* Monthly target panel */
.tg-overlay { position:fixed; inset:0; z-index:1400; background:rgba(7,29,60,.35); }
.tg-drawer { position:fixed; top:0; right:0; bottom:0; z-index:1500; display:flex; flex-direction:column; width:min(460px,100vw); max-height:100vh; max-height:100dvh; overflow:hidden; background:#fff; box-shadow:-12px 0 32px rgba(11,32,62,.18); }
.tg-header { display:flex; align-items:flex-start; justify-content:space-between; gap:16px; padding:22px 24px; background:#d9323f; color:#fff; }
.tg-header h3 { margin:0; font-size:22px; }
.tg-header p { margin:4px 0 0; color:rgba(255,255,255,.88); font-size:14px; }
.tg-close { display:grid; flex:0 0 36px; place-items:center; width:36px; height:36px; border:0; border-radius:50%; background:rgba(255,255,255,.18); color:#fff; }
.tg-close:hover { background:rgba(255,255,255,.3); }
.tg-body { display:flex; flex:1 1 auto; flex-direction:column; gap:22px; min-height:0; padding:24px; overflow-y:auto; overscroll-behavior:contain; }
.tg-body > * { flex-shrink:0; }
.tg-label { margin:0 0 8px; color:#62738d; font-size:13px; font-weight:700; letter-spacing:.04em; text-transform:uppercase; }
.tg-progress { padding:18px; border:1px solid #f4c3c9; border-radius:14px; background:#fff5f6; }
.tg-progress strong { display:block; color:#071d3c; font-size:28px; }
.tg-progress small { display:block; margin-top:4px; color:#4d637f; font-size:14px; }
.tg-track { display:block; height:10px; margin-top:14px; overflow:hidden; border-radius:10px; background:#e8ecf1; }
.tg-track.small { height:8px; margin-top:10px; }
.tg-track i { display:block; height:100%; border-radius:inherit; background:linear-gradient(90deg,#db2b3e,#ee4b59); }
.tg-note { display:block; margin-top:10px; color:#718096 !important; font-size:12px !important; }
.tg-form { display:flex; flex-direction:column; }
.tg-form .tg-label { text-transform:none; letter-spacing:0; font-size:15px; color:#183455; }
.tg-form input { box-sizing:border-box; width:100%; height:48px; padding:0 16px; border:0; border-radius:10px; background:#f3f4f6; color:#0d2442; font:inherit; font-size:18px; font-weight:700; }
.tg-form input:focus { outline:2px solid #d42e40; }
.tg-form input:disabled { opacity:.6; }
.tg-save { display:flex; align-items:center; justify-content:center; gap:10px; height:46px; margin-top:14px; border:0; border-radius:10px; background:#d42e40; color:#fff; font-size:15px; font-weight:700; }
.tg-save:hover:not(:disabled) { background:#bd2636; }
.tg-warning { margin:12px 0 0; padding:10px 14px; border:1px solid #f4c3c9; border-radius:10px; background:#fff5f6; color:#9d1f2d; font-size:14px; }
.tg-error { margin:10px 0 0; color:#c42a39; font-size:14px; font-weight:500; }
.tg-dd { border:1px solid #e0e5ec; border-radius:12px; background:#fff; overflow:hidden; }
.tg-dd-toggle { display:flex; align-items:center; justify-content:space-between; width:100%; height:52px; padding:0 16px; border:0; background:#fff; color:#183455; font:inherit; font-size:15px; font-weight:700; cursor:pointer; }
.tg-dd-toggle:hover { background:#fff5f6; }
.tg-dd-toggle:focus-visible { outline:2px solid #d42e40; outline-offset:-2px; }
.tg-dd-toggle b { display:inline-block; min-width:22px; margin-left:6px; padding:1px 7px; border-radius:999px; background:#fde5e8; color:#d1283a; font-size:12px; text-align:center; }
.tg-dd-panel { padding:0 14px 14px; border-top:1px solid #e8ecf1; }
.tg-dd-panel .tg-empty { padding-top:14px; }
.tg-dd-panel .tg-history { margin-top:14px; max-height:min(340px,45vh); overflow-y:auto; overscroll-behavior:contain; }
.tg-empty { margin:0; color:#718096; font-size:14px; }
.tg-history { margin:0; padding:0; list-style:none; border:1px solid #e0e5ec; border-radius:12px; }
.tg-history li { padding:14px; }
.tg-history li + li { border-top:1px solid #e8ecf1; }
.tg-history-top { display:flex; align-items:center; justify-content:space-between; gap:10px; }
.tg-history-top strong { color:#071d3c; font-size:15px; }
.tg-history-row { display:flex; justify-content:space-between; gap:10px; flex-wrap:wrap; margin-top:6px; color:#4d637f; font-size:13px; }
.tg-chip { padding:3px 10px; border-radius:999px; background:#f1f3f6; color:#62738d; font-size:12px; font-weight:700; }
.tg-chip.reached { background:#d9fbe7; color:#009848; }
.tg-footer { flex:0 0 auto; padding:18px 24px; border-top:1px solid #e1e6ec; background:#fafbfc; }
.tg-cancel { width:100%; height:48px; border:1px solid #d0d9e4; border-radius:10px; background:#fff; color:#0a1830; font-size:15px; font-weight:700; }
.tg-cancel:hover { background:#f2f4f7; }
.tg-slide-enter-active,.tg-slide-leave-active { transition:transform .28s ease; }
.tg-slide-enter-from,.tg-slide-leave-to { transform:translateX(100%); }
.tg-fade-enter-active,.tg-fade-leave-active { transition:opacity .28s ease; }
.tg-fade-enter-from,.tg-fade-leave-to { opacity:0; }
</style>
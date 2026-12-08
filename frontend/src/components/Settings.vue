<template>
  <section class="settings-page">
    <v-progress-linear v-if="loading" color="primary" indeterminate />

    <article class="settings-card profile-card">
      <span class="profile-avatar">
        <img v-if="profile.avatar" :src="profile.avatar" alt="" />
        <template v-else>{{ (profile.name || userEmail || '?').charAt(0).toUpperCase() }}</template>
      </span>
      <div class="profile-info">
        <div v-if="!editingName" class="name-row">
          <h2>{{ profile.name || 'Your account' }}</h2>
          <button class="name-edit" type="button" :disabled="loading" @click="startEditName">
            <v-icon icon="mdi-pencil-outline" size="18" /> Edit name
          </button>
        </div>
        <form v-else class="name-form" @submit.prevent="saveName">
          <input v-model="nameDraft" type="text" maxlength="60" placeholder="Your name" aria-label="Your name" :disabled="savingName" autofocus />
          <button class="name-save" type="submit" :disabled="savingName">{{ savingName ? 'Saving...' : 'Save' }}</button>
          <button class="name-cancel" type="button" :disabled="savingName" @click="cancelEditName">Cancel</button>
        </form>
        <p>{{ userEmail || '—' }}</p>
        <span class="role-pill">{{ profile.role || '—' }}</span>
        <small>{{ roleNote }}</small>
      </div>
    </article>

    <article class="settings-card security-card">
      <div class="section-title"><span class="title-icon security"><v-icon icon="mdi-shield-outline" /></span><div><h2>Security Settings</h2><p>Manage your password and security preferences</p></div></div>
      <div class="security-actions">
        <button type="button" @click="openDialog('change')"><span class="action-icon red"><v-icon icon="mdi-lock-outline" /></span><span><strong>Change Password</strong><small>Confirm your current password first</small></span><v-icon class="arrow" icon="mdi-arrow-right" /></button>
        <button type="button" @click="openDialog('reset')"><span class="action-icon orange"><v-icon icon="mdi-key-variant" /></span><span><strong>Reset Password</strong><small>Set a new password without the current one</small></span><v-icon class="arrow" icon="mdi-arrow-right" /></button>
      </div>
      <div class="security-tip"><v-icon icon="mdi-alert-outline" /><div><strong>Security Tip</strong><p>Use a strong passcode with at least 8 characters, including numbers and special characters. Change your password regularly to keep your account secure.</p></div></div>
    </article>

    <article class="settings-card store-card">
      <div class="section-title"><span class="title-icon green"><v-icon icon="mdi-storefront-outline" /></span><div><h2>Store Controls</h2><p>Open or close the shop, set delivery and stock rules</p></div></div>

      <p v-if="!storeReady" class="setup-warning" role="alert">
        One-time setup needed: run <strong>store-settings.sql</strong> in the Supabase SQL editor, then refresh this page.
      </p>

      <label class="preference">
        <span class="preference-icon"><v-icon :icon="store.acceptingOrders ? 'mdi-store-check-outline' : 'mdi-store-off-outline'" /></span>
        <span>
          <strong>Accepting orders</strong>
          <small>{{ store.acceptingOrders ? 'The shop is open. Customers can place orders.' : 'The shop is closed. Turn this on to receive orders again.' }}</small>
        </span>
        <input type="checkbox" :checked="store.acceptingOrders" :disabled="loading || togglingOpen || !storeReady" @change="setAccepting">
        <i aria-hidden="true" />
      </label>

      <form @submit.prevent="saveStore">
        <div class="form-grid">
          <label class="field">Opens at<input v-model="store.opens" type="time" :disabled="savingStore || !storeReady" /></label>
          <label class="field">Closes at<input v-model="store.closes" type="time" :disabled="savingStore || !storeReady" /></label>
        </div>
        <div class="form-grid">
          <label class="field">Delivery fee (₱)<input v-model="store.deliveryFee" type="number" min="0" step="0.01" :disabled="savingStore || !storeReady" /></label>
          <label class="field">Minimum order (₱)<input v-model="store.minOrder" type="number" min="0" step="0.01" :disabled="savingStore || !storeReady" /></label>
        </div>
        <div class="form-grid single">
          <label class="field">Delivery areas<textarea v-model="store.areas" rows="3" placeholder="Example: Quezon City, Caloocan, Valenzuela" :disabled="savingStore || !storeReady" /></label>
        </div>
        <div class="form-grid single">
          <label class="field">
            Rider delivery limit (orders at once)
            <input v-model="store.riderLimit" type="number" min="1" step="1" :disabled="savingStore || !storeReady" />
            <small>How many deliveries a rider can have out at the same time. A rider can still be assigned while they have fewer than this.</small>
          </label>
        </div>
        <div class="form-grid single">
          <label class="field">
            Low-stock level (units)
            <input v-model="store.lowStock" type="number" min="1" step="1" :disabled="savingStore || !storeReady" />
            <small>A product is "Low Stock" when it has fewer than this many units. Used by Inventory and the notifications.</small>
          </label>
        </div>
        <button class="save-button" type="submit" :disabled="savingStore || loading || !storeReady">
          <v-icon icon="mdi-content-save-outline" /> {{ savingStore ? 'Saving...' : 'Save Store Settings' }}
        </button>
      </form>
    </article>

    <article class="settings-card business-card">
      <div class="section-title"><span class="title-icon blue"><v-icon icon="mdi-cog-outline" /></span><div><h2>Business Information</h2><p>Update your business details</p></div></div>
      <form @submit.prevent="saveBusiness">
        <label>Business Name<input v-model="business.name" :disabled="savingBusiness" /></label>
        <div class="form-grid">
          <label>Email Address<input v-model="business.email" type="email" :disabled="savingBusiness" /></label>
          <label>Phone Number<input v-model="business.phone" type="tel" :disabled="savingBusiness" /></label>
        </div>
        <button class="save-button" type="submit" :disabled="savingBusiness || loading">
          <v-icon icon="mdi-content-save-outline" /> {{ savingBusiness ? 'Saving...' : 'Save Changes' }}
        </button>
      </form>
    </article>

    <article class="settings-card notifications-card">
      <div class="section-title"><span class="title-icon purple"><v-icon icon="mdi-bell-outline" /></span><div><h2>Notification Preferences</h2><p>Choose what notifications you want to receive</p></div></div>
      <label v-for="preference in preferences" :key="preference.key" class="preference">
        <span class="preference-icon"><v-icon :icon="preference.icon" /></span>
        <span><strong>{{ preference.name }}</strong><small>{{ preference.note }}</small></span>
        <input v-model="preference.enabled" type="checkbox" :disabled="loading || savingPreferences" @change="savePreferences">
        <i aria-hidden="true" />
      </label>
    </article>

    <article class="settings-card system-card">
      <h2>System Information</h2>
      <div class="system-grid">
        <div v-for="item in systemInfo" :key="item.label"><span>{{ item.label }}</span><strong>{{ item.value }}</strong></div>
      </div>
    </article>

    <!-- CHANGE / RESET PASSWORD SLIDE-IN PANEL -->
    <Teleport to="body">
      <v-theme-provider theme="light">
        <Transition name="panel-fade">
          <div v-if="dialogOpen" class="panel-overlay" @click="closeDialog" />
        </Transition>

        <Transition name="panel-slide">
          <aside v-if="dialogOpen" class="pw-drawer" role="dialog" :aria-label="dialogType === 'change' ? 'Change password' : 'Reset password'">
            <header class="drawer-header">
              <div>
                <h3>{{ dialogType === 'change' ? 'Change Password' : 'Reset Password' }}</h3>
                <p>
                  {{ dialogType === 'change'
                    ? 'Confirm your current password, then choose a new one.'
                    : 'Choose a new password without entering the current one.' }}
                </p>
              </div>
              <button class="drawer-close" type="button" aria-label="Close password panel" @click="closeDialog">
                <v-icon icon="mdi-close" />
              </button>
            </header>

            <form class="drawer-form" @submit.prevent="savePassword">
              <div class="drawer-body">
                <label v-if="dialogType === 'change'" class="field">
                  Current password
                  <input v-model="passwordForm.current" type="password" autocomplete="current-password" :disabled="savingPassword" />
                </label>

                <label class="field">
                  New password
                  <input v-model="passwordForm.next" type="password" autocomplete="new-password" :disabled="savingPassword" />
                </label>

                <label class="field">
                  Confirm password
                  <input v-model="passwordForm.confirm" type="password" autocomplete="new-password" :disabled="savingPassword" />
                </label>

                <p class="pw-hint">Use at least 8 characters, with numbers and special characters.</p>
                <p v-if="passwordError" class="dialog-error" role="alert">{{ passwordError }}</p>
              </div>

              <footer class="drawer-footer">
                <button class="cancel-btn" type="button" :disabled="savingPassword" @click="closeDialog">Cancel</button>
                <button class="save-pw" type="submit" :disabled="savingPassword">
                  {{ savingPassword ? 'Saving...' : 'Save password' }}
                </button>
              </footer>
            </form>
          </aside>
        </Transition>
      </v-theme-provider>
    </Teleport>
  </section>
</template>

<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, reactive, ref } from 'vue'
import { supabase } from '@/lib/supabaseClient'

const emit = defineEmits<{ notice: [message: string] }>()

const DEFAULT_BUSINESS_NAME = 'TIKBOY LONGGANISA'

const loading = ref(false)
const userEmail = ref('')

/* ---------- profile ---------- */

const profile = reactive({ name: '', role: '', avatar: '' })
const userId = ref('')
const editingName = ref(false)
const nameDraft = ref('')
const savingName = ref(false)

function startEditName() {
  nameDraft.value = profile.name
  editingName.value = true
}

function cancelEditName() {
  if (!savingName.value) editingName.value = false
}

// Saves the display name on the login account and on the profiles table (Messages and Users read it from there)
async function saveName() {
  const name = nameDraft.value.trim().replace(/\s+/g, ' ')

  if (!name) {
    emit('notice', 'Enter a name.')
    return
  }

  savingName.value = true

  try {
    const { error } = await supabase.auth.updateUser({ data: { full_name: name, name } })
    if (error) throw error

    profile.name = name
    editingName.value = false

    let synced = false
    if (userId.value) {
      const { data, error: profileError } = await supabase
        .from('profiles')
        .update({ full_name: name })
        .eq('id', userId.value)
        .select('id')

      if (profileError) console.warn('Could not update the profiles name:', profileError)
      synced = !profileError && !!data && data.length > 0
    }

    emit('notice', synced ? 'Name updated' : 'Name updated. Other pages may keep showing the old name for now.')
  } catch (error: unknown) {
    console.error('Update name failed:', error)
    emit('notice', errorMessage(error, 'Could not update the name.'))
  } finally {
    savingName.value = false
  }
}

const roleNote = computed(() => {
  const role = profile.role.trim().toLowerCase()
  if (!role || role === 'no role set') return 'This account has no role yet, so it cannot read customer messages. Ask an admin to set one in the Users page.'
  if (['customer', 'user', 'rider'].includes(role)) return 'This role cannot read customer messages. Ask an admin to change it in the Users page.'
  if (['admin', 'owner'].includes(role)) return 'Full access: orders, riders, inventory, customer messages, users and settings.'
  return 'Staff access: orders, inventory and customer messages.'
})

/* ---------- store controls (shared by every admin, saved in Supabase) ---------- */

const STORE_TABLE = 'store_settings'
const storeReady = ref(true)
const savingStore = ref(false)
const togglingOpen = ref(false)
const store = reactive({ acceptingOrders: true, opens: '', closes: '', deliveryFee: '0', minOrder: '0', areas: '', lowStock: '30', riderLimit: '10' })

/* ---------- password dialog ---------- */

const dialogOpen = ref(false)
const dialogType = ref<'change' | 'reset'>('change')
const savingPassword = ref(false)
const passwordError = ref('')
const passwordForm = reactive({ current: '', next: '', confirm: '' })

/* ---------- business information ---------- */

const savingBusiness = ref(false)
const business = reactive({ name: DEFAULT_BUSINESS_NAME, email: '', phone: '' })

/* ---------- notification preferences ---------- */

const savingPreferences = ref(false)
const preferences = reactive([
  { key: 'email', name: 'Email Notifications', note: 'Receive updates via email', icon: 'mdi-message-outline', enabled: true },
  { key: 'sms', name: 'SMS Notifications', note: 'Receive urgent alerts via SMS', icon: 'mdi-message-outline', enabled: false },
  { key: 'lowStock', name: 'Low Stock Alerts', note: 'Get notified when inventory is low', icon: 'mdi-cube-outline', enabled: true },
  { key: 'newOrder', name: 'New Order Notifications', note: 'Alert for each new order', icon: 'mdi-cart-outline', enabled: true },
  { key: 'reviews', name: 'Customer Reviews', note: 'Notify when customers leave reviews', icon: 'mdi-star-outline', enabled: true },
])

/* ---------- system information ---------- */

const systemInfo = ref<{ label: string; value: string }[]>([])

/* ---------- helpers ---------- */

function errorMessage(error: unknown, fallback: string) {
  return (error as { message?: string })?.message || fallback
}

function formatDate(value: string | undefined | null) {
  if (!value) return '—'
  const date = new Date(value)
  return Number.isNaN(date.getTime())
    ? '—'
    : date.toLocaleString(undefined, { dateStyle: 'medium', timeStyle: 'short' })
}

/* ---------- load ---------- */

// Name, role and picture come from the profiles table (role: admin, staff, rider, ...)
async function loadProfile(user: { id: string; email?: string | null; user_metadata?: Record<string, unknown> }) {
  const meta = (user.user_metadata ?? {}) as Record<string, unknown>
  let row: Record<string, unknown> = {}

  try {
    const { data, error } = await supabase.from('profiles').select('*').eq('id', user.id).maybeSingle()
    if (error) throw error
    row = (data ?? {}) as Record<string, unknown>
  } catch (error: unknown) {
    console.error('Load profile failed:', error)
    profile.role = '—'
  }

  const text = (value: unknown) => String(value ?? '').trim()
  const role = text(row.role)

  if (profile.role !== '—') profile.role = role ? role.charAt(0).toUpperCase() + role.slice(1).toLowerCase() : 'No role set'
  profile.name = text(meta.full_name) || text(meta.name) || text(row.full_name) || text(row.name) || (user.email ?? '').split('@')[0]
  profile.avatar = text(meta.avatar_url) || text(meta.picture) || text(row.avatar_url) || text(row.avatar) || ''
}

function isMissingTable(error: { code?: string; message?: string }) {
  return error.code === '42P01' || error.code === 'PGRST205' || /store_settings/i.test(error.message ?? '') && /not find|does not exist/i.test(error.message ?? '')
}

async function loadStore() {
  const { data, error } = await supabase.from(STORE_TABLE).select('*').eq('id', 1).maybeSingle()

  if (error) {
    if (isMissingTable(error)) storeReady.value = false
    else console.error('Load store settings failed:', error)
    return null
  }

  storeReady.value = true
  return (data ?? null) as Record<string, unknown> | null
}

async function saveStoreFields(fields: Record<string, unknown>) {
  const { data, error } = await supabase
    .from(STORE_TABLE)
    .upsert({ id: 1, ...fields, updated_at: new Date().toISOString() }, { onConflict: 'id' })
    .select('id')

  if (error) {
    if (isMissingTable(error)) {
      storeReady.value = false
      throw new Error('Store settings need a one-time setup: run store-settings.sql in the Supabase SQL editor.')
    }
    throw error
  }

  if (!data || !data.length) {
    throw new Error('The settings were not saved. Only staff accounts can change them. Check this account\'s role.')
  }
}

async function loadSettings() {
  loading.value = true

  try {
    const { data, error } = await supabase.auth.getUser()
    if (error) throw error

    const user = data.user
    if (!user) throw new Error('You are not logged in.')

    userEmail.value = user.email ?? ''
    userId.value = user.id

    const meta = (user.user_metadata ?? {}) as Record<string, any>
    const savedBusiness = (meta.business ?? {}) as Record<string, string>
    const savedPreferences = (meta.notifications ?? {}) as Record<string, unknown>

    const shared = await loadStore()

    business.name = String(shared?.business_name ?? '') || savedBusiness.name || DEFAULT_BUSINESS_NAME
    business.email = String(shared?.email ?? '') || savedBusiness.email || userEmail.value
    business.phone = String(shared?.phone ?? '') || savedBusiness.phone || ''

    if (shared) {
      store.acceptingOrders = shared.accepting_orders !== false
      store.opens = String(shared.opening_time ?? '')
      store.closes = String(shared.closing_time ?? '')
      store.deliveryFee = String(shared.delivery_fee ?? 0)
      store.minOrder = String(shared.min_order ?? 0)
      store.areas = String(shared.delivery_areas ?? '')
      store.lowStock = String(shared.low_stock_level ?? 30)
      store.riderLimit = String(shared.rider_max_deliveries ?? 10)
    }

    for (const preference of preferences) {
      const saved = savedPreferences[preference.key]
      if (typeof saved === 'boolean') preference.enabled = saved
    }

    await loadProfile(user)

    systemInfo.value = [
      { label: 'Signed In As', value: userEmail.value || '—' },
      { label: 'Role', value: profile.role },
      { label: 'Last Login', value: formatDate(user.last_sign_in_at) },
      { label: 'Account Created', value: formatDate(user.created_at) },
    ]
  } catch (error: unknown) {
    console.error('Load settings failed:', error)
    emit('notice', errorMessage(error, 'Could not load settings.'))
  } finally {
    loading.value = false
  }
}

/* ---------- passwords ---------- */

function openDialog(type: 'change' | 'reset') {
  dialogType.value = type
  passwordForm.current = ''
  passwordForm.next = ''
  passwordForm.confirm = ''
  passwordError.value = ''
  dialogOpen.value = true
}

function closeDialog() {
  if (!savingPassword.value) dialogOpen.value = false
}

function onKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape' && dialogOpen.value) closeDialog()
}

async function savePassword() {
  passwordError.value = ''
  const isChange = dialogType.value === 'change'

  if (isChange && !passwordForm.current) {
    passwordError.value = 'Enter your current password.'
    return
  }

  if (passwordForm.next.length < 8) {
    passwordError.value = 'The new password must be at least 8 characters.'
    return
  }

  if (passwordForm.next !== passwordForm.confirm) {
    passwordError.value = 'The passwords do not match.'
    return
  }

  if (isChange && passwordForm.next === passwordForm.current) {
    passwordError.value = 'The new password must be different from the current password.'
    return
  }

  if (!userEmail.value) {
    passwordError.value = 'Could not find your account email. Please log in again.'
    return
  }

  savingPassword.value = true

  try {
    if (isChange) {
      // Confirm the current password before allowing the change
      const { error: verifyError } = await supabase.auth.signInWithPassword({
        email: userEmail.value,
        password: passwordForm.current,
      })

      if (verifyError) {
        passwordError.value = 'The current password is incorrect.'
        return
      }
    }

    const { error } = await supabase.auth.updateUser({ password: passwordForm.next })
    if (error) throw error

    dialogOpen.value = false
    passwordForm.current = ''
    passwordForm.next = ''
    passwordForm.confirm = ''
    emit('notice', 'Password updated successfully')
  } catch (error: unknown) {
    console.error('Update password failed:', error)
    passwordError.value = errorMessage(error, 'Could not update the password.')
  } finally {
    savingPassword.value = false
  }
}

/* ---------- business information ---------- */

async function saveBusiness() {
  const name = business.name.trim()
  const email = business.email.trim()
  const phone = business.phone.trim()

  if (!name) {
    emit('notice', 'Enter the business name.')
    return
  }

  if (email && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    emit('notice', 'Enter a valid email address.')
    return
  }

  savingBusiness.value = true

  try {
    await saveStoreFields({ business_name: name, email: email || null, phone: phone || null })

    business.name = name
    business.email = email
    business.phone = phone
    emit('notice', 'Business information saved')
  } catch (error: unknown) {
    console.error('Save business information failed:', error)
    emit('notice', errorMessage(error, 'Could not save the business information.'))
  } finally {
    savingBusiness.value = false
  }
}

/* ---------- store controls ---------- */

async function setAccepting(event: Event) {
  const box = event.target as HTMLInputElement
  const open = box.checked
  togglingOpen.value = true

  try {
    await saveStoreFields({ accepting_orders: open })
    store.acceptingOrders = open
    emit('notice', open ? 'The shop is now accepting orders.' : 'The shop is now closed to new orders.')
  } catch (error: unknown) {
    console.error('Toggle accepting orders failed:', error)
    box.checked = !open
    emit('notice', errorMessage(error, 'Could not change the shop status.'))
  } finally {
    togglingOpen.value = false
  }
}

async function saveStore() {
  const fee = Number(store.deliveryFee || 0)
  const min = Number(store.minOrder || 0)
  const low = Number(store.lowStock)
  const riderLimit = Number(store.riderLimit)

  if (!Number.isFinite(fee) || fee < 0) return emit('notice', 'Enter a delivery fee of 0 or more.')
  if (!Number.isFinite(min) || min < 0) return emit('notice', 'Enter a minimum order of 0 or more.')
  if (!Number.isInteger(low) || low < 1 || low > 10000) return emit('notice', 'Enter a whole low-stock level of at least 1.')
  if (!Number.isInteger(riderLimit) || riderLimit < 1 || riderLimit > 200) return emit('notice', 'Enter a whole rider delivery limit between 1 and 200.')

  savingStore.value = true

  try {
    await saveStoreFields({
      opening_time: store.opens || null,
      closing_time: store.closes || null,
      delivery_fee: fee,
      min_order: min,
      delivery_areas: store.areas.trim() || null,
      low_stock_level: low,
      rider_max_deliveries: riderLimit,
    })
    emit('notice', 'Store settings saved')
  } catch (error: unknown) {
    console.error('Save store settings failed:', error)
    emit('notice', errorMessage(error, 'Could not save the store settings.'))
  } finally {
    savingStore.value = false
  }
}

/* ---------- notification preferences ---------- */

async function savePreferences() {
  savingPreferences.value = true

  try {
    const notifications = Object.fromEntries(
      preferences.map((preference) => [preference.key, preference.enabled]),
    )

    const { error } = await supabase.auth.updateUser({ data: { notifications } })
    if (error) throw error

    emit('notice', 'Notification preferences saved')
  } catch (error: unknown) {
    console.error('Save notification preferences failed:', error)
    emit('notice', errorMessage(error, 'Could not save the notification preferences.'))
    await loadSettings() // put the checkboxes back to what is saved
  } finally {
    savingPreferences.value = false
  }
}

onMounted(() => {
  loadSettings()
  window.addEventListener('keydown', onKeydown)
})

onBeforeUnmount(() => window.removeEventListener('keydown', onKeydown))
</script>

<style scoped>

  .settings-page{padding:40px}.settings-card{margin-bottom:30px;padding:40px;border:1px solid #e0e5ec;border-radius:20px;background:#fff;box-shadow:0 2px 3px rgba(11,32,62,.05)}.section-title{display:flex;align-items:center;gap:16px}.title-icon,.action-icon{display:grid;place-items:center;border-radius:16px}.title-icon{width:60px;height:60px;font-size:28px}.security{background:#fee1e4;color:#e3283b}.blue{background:#dceaff;color:#1760eb}.purple{background:#f0e2ff;color:#9628f2}.section-title h2,.system-card h2{margin:0;color:#071d3c;font-size:29px}.section-title p{margin:5px 0 0;color:#4d637f;font-size:17px}.security-actions{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin:30px 0}.security-actions button{display:grid;grid-template-columns:64px 1fr auto;align-items:center;gap:16px;min-height:128px;padding:24px 30px;border:2px solid #e0e5ec;border-radius:18px;background:#fff;text-align:left}.security-actions button:hover{border-color:#e999a3;background:#fffafb}.action-icon{width:60px;height:60px}.action-icon.red{background:#fce9ed;color:#d72a3d}.action-icon.orange{background:#ffecd2;color:#fc580f}.security-actions strong,.security-actions small,.preference strong,.preference small{display:block}.security-actions strong,.preference strong{color:#071d3c;font-size:20px}.security-actions small,.preference small{margin-top:7px;color:#405a7c;font-size:16px}.arrow{color:#9aa8ba}.security-tip{display:flex;gap:18px;padding:24px;border:1px solid #b5d5ff;border-radius:16px;background:#eef6ff;color:#064ce5}.security-tip p{margin:8px 0 0;font-size:16px}.security-tip strong{font-size:17px}.business-card form{margin-top:32px}.business-card label{display:block;color:#183455;font-size:16px;font-weight:700}.business-card input{display:block;width:100%;height:48px;margin-top:10px;padding:0 16px;border:0;border-radius:10px;background:#f3f4f6;color:#0d2442;font:inherit}.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin-top:25px}.save-button{display:flex;align-items:center;gap:13px;margin-top:25px;height:46px;padding:0 18px;border:0;border-radius:10px;background:#df3043;color:white;font-weight:700}.preference{display:grid;grid-template-columns:40px 1fr auto;align-items:center;gap:18px;min-height:96px;margin-top:20px;padding:20px;border:1px solid #e0e5ec;border-radius:17px}.preference-icon{color:#506078}.preference input{position:absolute;opacity:0}.preference>i{position:relative;width:25px;height:25px;border:2px solid #6f7b8c;border-radius:3px}.preference input:checked+i{border-color:#9dccff;background:#9dccff}.preference input:checked+i::after{content:'✓';position:absolute;left:3px;top:-5px;color:#17334f;font-size:23px;font-style:normal;font-weight:800}.system-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:28px;margin-top:30px}.system-grid div{padding:28px;border-radius:16px;background:#fafbfc}.system-grid span,.system-grid strong{display:block}.system-grid span{color:#536a87;font-size:16px}.system-grid strong{margin-top:12px;color:#071d3c;font-size:26px}.settings-dialog{border-radius:16px}@media(max-width:900px){.settings-page{padding:28px}.security-actions,.form-grid,.system-grid{grid-template-columns:1fr}}@media(max-width:540px){.settings-page{padding:18px 15px}.settings-card{padding:25px 20px}.section-title h2,.system-card h2{font-size:24px}.security-actions button{padding:20px}.security-tip{padding:18px}.preference{grid-template-columns:30px 1fr auto;padding:18px 14px}}

  .title-icon.green{background:#d9fbe7;color:#00a94f}
  .profile-card{display:flex;align-items:center;gap:28px}.profile-avatar{display:grid;flex:0 0 auto;place-items:center;overflow:hidden;width:88px;height:88px;border-radius:50%;background:#d42e40;color:#fff;font-size:36px;font-weight:800}.profile-avatar img{width:100%;height:100%;object-fit:cover}.profile-info{min-width:0}.profile-info h2{margin:0;color:#071d3c;font-size:28px;overflow-wrap:anywhere}.profile-info p{margin:4px 0 0;color:#4d637f;font-size:17px;overflow-wrap:anywhere}.role-pill{display:inline-block;margin-top:12px;padding:5px 16px;border-radius:999px;background:#fde9ed;color:#c3293b;font-size:14px;font-weight:800;letter-spacing:.03em}.profile-info small{display:block;margin-top:10px;color:#536a87;font-size:15px;line-height:1.5}
  .store-card .preference{margin-top:28px}.store-card form{margin-top:10px}.store-card .field{display:block;color:#183455;font-size:16px;font-weight:700}.store-card .field input,.store-card .field textarea{display:block;width:100%;margin-top:10px;padding:0 16px;border:0;border-radius:10px;background:#f3f4f6;color:#0d2442;font:inherit}.store-card .field input{height:48px}.store-card .field textarea{min-height:90px;padding:12px 16px;resize:vertical}.store-card .field small{display:block;margin-top:8px;color:#62738d;font-size:14px;font-weight:500}.form-grid.single{grid-template-columns:1fr}.setup-warning{margin:22px 0 0;padding:14px 18px;border:1px solid #f4c3c9;border-radius:12px;background:#fff5f6;color:#9d1f2d;font-size:15px}
  @media(max-width:540px){.profile-card{flex-direction:column;align-items:flex-start}}
  .store-card .field input[type=time]{box-sizing:border-box;min-width:0;min-height:48px;-webkit-appearance:none;appearance:none;color-scheme:light;font-size:16px;font-weight:400;line-height:48px}.store-card .field input[type=time]::-webkit-datetime-edit{padding:0}.store-card .field input[type=time]::-webkit-calendar-picker-indicator{cursor:pointer;opacity:.7}.store-card .field input[type=time]:focus{outline:2px solid #d42e40;outline-offset:0}
  .panel-overlay{position:fixed;inset:0;z-index:1400;background:rgba(7,29,60,.35)}.pw-drawer{position:fixed;top:0;right:0;bottom:0;z-index:1500;display:flex;flex-direction:column;width:min(460px,100vw);background:#fff;box-shadow:-12px 0 32px rgba(11,32,62,.18)}.drawer-header{display:flex;align-items:flex-start;justify-content:space-between;gap:16px;padding:22px 24px;background:#d9323f;color:#fff}.drawer-header h3{margin:0;font-size:22px}.drawer-header p{margin:4px 0 0;color:rgba(255,255,255,.88);font-size:14px}.drawer-close{display:grid;flex:0 0 36px;place-items:center;width:36px;height:36px;border:0;border-radius:50%;background:rgba(255,255,255,.18);color:#fff;cursor:pointer}.drawer-close:hover{background:rgba(255,255,255,.3)}
  .drawer-form{display:flex;flex:1;flex-direction:column;min-height:0}.drawer-body{display:flex;flex:1;flex-direction:column;gap:18px;padding:24px;overflow-y:auto}.drawer-footer{display:flex;gap:12px;padding:18px 24px;border-top:1px solid #e1e6ec;background:#fafbfc}.cancel-btn{flex:1;height:48px;border:1px solid #d0d9e4;border-radius:10px;background:#fff;color:#0a1830;font-size:15px;font-weight:700;cursor:pointer}.cancel-btn:hover{background:#f2f4f7}.save-pw{flex:1.4;height:48px;border:0;border-radius:10px;background:#d42e40;color:#fff;font-size:15px;font-weight:700;cursor:pointer}.save-pw:hover:not(:disabled){background:#bd2636}.save-pw:disabled,.cancel-btn:disabled{cursor:not-allowed;opacity:.6}
  .pw-drawer .field{display:block;color:#183455;font-size:15px;font-weight:700}.pw-drawer .field input{display:block;box-sizing:border-box;width:100%;height:48px;margin-top:8px;padding:0 16px;border:0;border-radius:10px;background:#f3f4f6;color:#0d2442;font:inherit}.pw-drawer .field input:focus{outline:2px solid #d42e40}.pw-hint{margin:0;color:#62738d;font-size:14px}
  .panel-slide-enter-active,.panel-slide-leave-active{transition:transform .28s ease}.panel-slide-enter-from,.panel-slide-leave-to{transform:translateX(100%)}.panel-fade-enter-active,.panel-fade-leave-active{transition:opacity .28s ease}.panel-fade-enter-from,.panel-fade-leave-to{opacity:0}
  .dialog-error{margin:0;color:#c42a39;font-size:14px;font-weight:500}.save-button:disabled{cursor:not-allowed;opacity:.65}.system-grid strong{overflow-wrap:anywhere;font-size:20px}
  .name-row{display:flex;flex-wrap:wrap;align-items:center;gap:14px}.name-edit{display:inline-flex;align-items:center;gap:6px;height:34px;padding:0 14px;border:1px solid #d0d9e4;border-radius:999px;background:#fff;color:#243a5c;font-size:14px;font-weight:700;cursor:pointer}.name-edit:hover:not(:disabled){background:#f2f4f7}.name-edit:disabled{cursor:not-allowed;opacity:.6}
  .name-form{display:flex;flex-wrap:wrap;align-items:center;gap:10px}.name-form input{box-sizing:border-box;width:min(320px,100%);height:44px;padding:0 14px;border:0;border-radius:10px;background:#f3f4f6;color:#0d2442;font:inherit;font-size:18px;font-weight:700}.name-form input:focus{outline:2px solid #d42e40}.name-save,.name-cancel{height:44px;padding:0 20px;border-radius:10px;font-size:15px;font-weight:700;cursor:pointer}.name-save{border:0;background:#d42e40;color:#fff}.name-save:hover:not(:disabled){background:#bd2636}.name-cancel{border:1px solid #d0d9e4;background:#fff;color:#0a1830}.name-save:disabled,.name-cancel:disabled{cursor:not-allowed;opacity:.6}
</style>
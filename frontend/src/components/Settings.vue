<template>
  <section class="settings-page">
    <v-progress-linear v-if="loading" color="primary" indeterminate />

    <article class="settings-card security-card">
      <div class="section-title"><span class="title-icon security"><v-icon icon="mdi-shield-outline" /></span><div><h2>Security Settings</h2><p>Manage your password and security preferences</p></div></div>
      <div class="security-actions">
        <button type="button" @click="openDialog('change')"><span class="action-icon red"><v-icon icon="mdi-lock-outline" /></span><span><strong>Change Password</strong><small>Confirm your current password first</small></span><v-icon class="arrow" icon="mdi-arrow-right" /></button>
        <button type="button" @click="openDialog('reset')"><span class="action-icon orange"><v-icon icon="mdi-key-variant" /></span><span><strong>Reset Password</strong><small>Set a new password without the current one</small></span><v-icon class="arrow" icon="mdi-arrow-right" /></button>
      </div>
      <div class="security-tip"><v-icon icon="mdi-alert-outline" /><div><strong>Security Tip</strong><p>Use a strong passcode with at least 8 characters, including numbers and special characters. Change your password regularly to keep your account secure.</p></div></div>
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

    <v-dialog v-model="dialogOpen" max-width="440" :persistent="savingPassword">
      <v-card class="settings-dialog">
        <v-card-title>{{ dialogType === 'change' ? 'Change Password' : 'Reset Password' }}</v-card-title>
        <v-card-text>
          <v-text-field v-if="dialogType === 'change'" v-model="passwordForm.current" label="Current password" type="password" variant="outlined" autocomplete="current-password" :disabled="savingPassword" />
          <v-text-field v-model="passwordForm.next" label="New password" type="password" variant="outlined" autocomplete="new-password" hint="Use at least 8 characters." :disabled="savingPassword" />
          <v-text-field v-model="passwordForm.confirm" label="Confirm password" type="password" variant="outlined" autocomplete="new-password" :disabled="savingPassword" />
          <p v-if="passwordError" class="dialog-error" role="alert">{{ passwordError }}</p>
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn :disabled="savingPassword" @click="dialogOpen = false">Cancel</v-btn>
          <v-btn color="primary" variant="flat" :loading="savingPassword" @click="savePassword">Save</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </section>
</template>

<script setup lang="ts">
import { onMounted, reactive, ref } from 'vue'
import { supabase } from '@/lib/supabaseClient'

const emit = defineEmits<{ notice: [message: string] }>()

const DEFAULT_BUSINESS_NAME = 'TIKBOY LONGGANISA'

const loading = ref(false)
const userEmail = ref('')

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

async function loadSettings() {
  loading.value = true

  try {
    const { data, error } = await supabase.auth.getUser()
    if (error) throw error

    const user = data.user
    if (!user) throw new Error('You are not logged in.')

    userEmail.value = user.email ?? ''

    const meta = (user.user_metadata ?? {}) as Record<string, any>
    const savedBusiness = (meta.business ?? {}) as Record<string, string>
    const savedPreferences = (meta.notifications ?? {}) as Record<string, unknown>

    business.name = savedBusiness.name || DEFAULT_BUSINESS_NAME
    business.email = savedBusiness.email || userEmail.value
    business.phone = savedBusiness.phone || ''

    for (const preference of preferences) {
      const saved = savedPreferences[preference.key]
      if (typeof saved === 'boolean') preference.enabled = saved
    }

    systemInfo.value = [
      { label: 'Signed In As', value: userEmail.value || '—' },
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
    const { error } = await supabase.auth.updateUser({
      data: { business: { name, email, phone } },
    })
    if (error) throw error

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

onMounted(loadSettings)
</script>

<style scoped>

  .settings-page{padding:40px}.settings-card{margin-bottom:30px;padding:40px;border:1px solid #e0e5ec;border-radius:20px;background:#fff;box-shadow:0 2px 3px rgba(11,32,62,.05)}.section-title{display:flex;align-items:center;gap:16px}.title-icon,.action-icon{display:grid;place-items:center;border-radius:16px}.title-icon{width:60px;height:60px;font-size:28px}.security{background:#fee1e4;color:#e3283b}.blue{background:#dceaff;color:#1760eb}.purple{background:#f0e2ff;color:#9628f2}.section-title h2,.system-card h2{margin:0;color:#071d3c;font-size:29px}.section-title p{margin:5px 0 0;color:#4d637f;font-size:17px}.security-actions{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin:30px 0}.security-actions button{display:grid;grid-template-columns:64px 1fr auto;align-items:center;gap:16px;min-height:128px;padding:24px 30px;border:2px solid #e0e5ec;border-radius:18px;background:#fff;text-align:left}.security-actions button:hover{border-color:#e999a3;background:#fffafb}.action-icon{width:60px;height:60px}.action-icon.red{background:#fce9ed;color:#d72a3d}.action-icon.orange{background:#ffecd2;color:#fc580f}.security-actions strong,.security-actions small,.preference strong,.preference small{display:block}.security-actions strong,.preference strong{color:#071d3c;font-size:20px}.security-actions small,.preference small{margin-top:7px;color:#405a7c;font-size:16px}.arrow{color:#9aa8ba}.security-tip{display:flex;gap:18px;padding:24px;border:1px solid #b5d5ff;border-radius:16px;background:#eef6ff;color:#064ce5}.security-tip p{margin:8px 0 0;font-size:16px}.security-tip strong{font-size:17px}.business-card form{margin-top:32px}.business-card label{display:block;color:#183455;font-size:16px;font-weight:700}.business-card input{display:block;width:100%;height:48px;margin-top:10px;padding:0 16px;border:0;border-radius:10px;background:#f3f4f6;color:#0d2442;font:inherit}.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin-top:25px}.save-button{display:flex;align-items:center;gap:13px;margin-top:25px;height:46px;padding:0 18px;border:0;border-radius:10px;background:#df3043;color:white;font-weight:700}.preference{display:grid;grid-template-columns:40px 1fr auto;align-items:center;gap:18px;min-height:96px;margin-top:20px;padding:20px;border:1px solid #e0e5ec;border-radius:17px}.preference-icon{color:#506078}.preference input{position:absolute;opacity:0}.preference>i{position:relative;width:25px;height:25px;border:2px solid #6f7b8c;border-radius:3px}.preference input:checked+i{border-color:#9dccff;background:#9dccff}.preference input:checked+i::after{content:'✓';position:absolute;left:3px;top:-5px;color:#17334f;font-size:23px;font-style:normal;font-weight:800}.system-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:28px;margin-top:30px}.system-grid div{padding:28px;border-radius:16px;background:#fafbfc}.system-grid span,.system-grid strong{display:block}.system-grid span{color:#536a87;font-size:16px}.system-grid strong{margin-top:12px;color:#071d3c;font-size:26px}.settings-dialog{border-radius:16px}@media(max-width:900px){.settings-page{padding:28px}.security-actions,.form-grid,.system-grid{grid-template-columns:1fr}}@media(max-width:540px){.settings-page{padding:18px 15px}.settings-card{padding:25px 20px}.section-title h2,.system-card h2{font-size:24px}.security-actions button{padding:20px}.security-tip{padding:18px}.preference{grid-template-columns:30px 1fr auto;padding:18px 14px}}

  .dialog-error{margin:0;color:#c42a39;font-size:14px;font-weight:500}.save-button:disabled{cursor:not-allowed;opacity:.65}.system-grid strong{overflow-wrap:anywhere;font-size:20px}
</style>
<template>
  <section class="messages-page">
    <v-alert v-if="loadError" type="error" variant="tonal" class="load-error">
      {{ loadError }}
      <template #append>
        <v-btn size="small" variant="text" color="#d1283a" @click="loadMessages">Retry</v-btn>
      </template>
    </v-alert>

    <v-progress-linear v-if="loading" color="#d1283a" indeterminate class="page-loader" />

    <div class="stats-grid">
      <article v-for="stat in statistics" :key="stat.label" class="stat-card">
        <div :class="['stat-icon', stat.color]">
          <v-icon :icon="stat.icon" size="25" />
        </div>
        <div>
          <p>{{ stat.label }}</p>
          <strong>{{ stat.value }}</strong>
        </div>
      </article>
    </div>

    <div class="message-tabs">
      <button
        v-for="tab in tabs"
        :key="tab.key"
        :class="{ active: activeTab === tab.key }"
        type="button"
        @click="activeTab = tab.key"
      >
        {{ tab.label }} ({{ tab.count }})
      </button>
    </div>

    <div class="messages-layout">
      <div class="message-list">
        <article
          v-for="message in filteredMessages"
          :key="message.id"
          :class="['message-card', { selected: selectedId === message.id }]"
          role="button"
          tabindex="0"
          @click="selectMessage(message)"
          @keydown.enter="selectMessage(message)"
        >
          <div class="message-card-top">
            <div class="message-user">
              <div class="avatar"><img v-if="message.avatar" :src="message.avatar" :alt="message.name" /><template v-else>{{ message.name.charAt(0).toUpperCase() }}</template></div>
              <div>
                <h3>{{ message.name }}</h3>
                <p>{{ timeAgo(message.created_at) }}</p>
              </div>
            </div>

            <div class="message-labels">
              <span v-if="!message.is_read" class="unread-dot" />
              <span v-if="message.urgent" class="urgent-badge">
                <v-icon icon="mdi-alert-outline" size="14" />
                Urgent
              </span>
            </div>
          </div>

          <h4 v-if="message.subject">{{ message.subject }}</h4>
          <p :class="['message-preview', { 'no-subject': !message.subject }]">{{ imageOf(message) ? caption(message) || 'Photo' : message.body }}</p>
        </article>

        <p v-if="!loading && filteredMessages.length === 0" class="no-messages">
          {{ inbox.length ? 'No messages found.' : 'No messages yet. Customer messages will show up here.' }}
        </p>
      </div>

      <aside class="message-details">
        <template v-if="selectedMessage">
          <div class="details-header">
            <div class="message-user">
              <div class="avatar large"><img v-if="selectedMessage.avatar" :src="selectedMessage.avatar" :alt="selectedMessage.name" /><template v-else>{{ selectedMessage.name.charAt(0).toUpperCase() }}</template></div>
              <div>
                <h3>{{ selectedMessage.name }}</h3>
                <p v-if="selectedMessage.email">{{ selectedMessage.email }}</p>
              </div>
            </div>

            <button class="close-details" type="button" aria-label="Close message" @click="selectedId = null">
              <v-icon icon="mdi-close" />
            </button>
          </div>

          <div class="details-content">
            <span v-if="selectedMessage.urgent" class="urgent-badge">
              <v-icon icon="mdi-alert-outline" size="14" />
              Urgent
            </span>
            <h2 v-if="selectedMessage.subject">{{ selectedMessage.subject }}</h2>
            <div ref="chatBox" class="chat">
              <template v-for="item in chatItems" :key="item.key">
                <div v-if="item.type === 'day'" class="chat-day"><span>{{ item.label }}</span></div>

                <div v-else :class="['chat-row', item.row.fromStaff ? 'team' : 'customer']">
                  <span class="chat-avatar">
                    <img
                      v-if="item.row.fromStaff ? adminAvatar : item.row.avatar"
                      :src="item.row.fromStaff ? adminAvatar : item.row.avatar"
                      alt=""
                    />
                    <template v-else>{{ (item.row.fromStaff ? adminName : item.row.name).charAt(0).toUpperCase() }}</template>
                  </span>

                  <div class="chat-col">
                    <template v-if="imageOf(item.row)">
                      <a class="chat-image-link" :href="imageOf(item.row)" target="_blank" rel="noopener">
                        <img class="chat-image" :src="imageOf(item.row)" alt="Photo" />
                      </a>
                      <p v-if="caption(item.row)" class="chat-bubble chat-caption">{{ caption(item.row) }}</p>
                    </template>
                    <p v-else class="chat-bubble">{{ item.row.body }}</p>
                    <p class="chat-time">{{ item.row.fromStaff ? 'You' : item.row.name }} · {{ timeOnly(item.row.created_at) }}</p>
                  </div>

                  <v-menu v-if="item.row.fromStaff" location="bottom end" offset="4">
                    <template #activator="{ props: msgMenuProps }">
                      <button
                        v-bind="msgMenuProps"
                        class="msg-menu-btn"
                        type="button"
                        aria-label="Message options"
                        title="Message options"
                        :disabled="busy"
                      >
                        <v-icon icon="mdi-dots-vertical" size="18" />
                      </button>
                    </template>

                    <div class="chat-menu" role="menu">
                      <button class="chat-menu-item" type="button" role="menuitem" @click="unsendMessage(item.row)">
                        <v-icon icon="mdi-undo-variant" size="20" />
                        Unsend message
                      </button>
                    </div>
                  </v-menu>
                </div>
              </template>
            </div>

            <form class="composer" @submit.prevent="sendReply">
              <v-menu v-model="showChatMenu" location="top start" offset="8">
                <template #activator="{ props: menuProps }">
                  <button
                    v-bind="menuProps"
                    class="menu-btn"
                    type="button"
                    aria-label="Chat options"
                    aria-haspopup="menu"
                    title="More options"
                    :disabled="busy"
                  >
                    <v-icon icon="mdi-dots-vertical" size="22" />
                  </button>
                </template>

                <div class="chat-menu" role="menu">
                  <button class="chat-menu-item" type="button" role="menuitem" :disabled="busy" @click="choosePhoto">
                    <v-icon icon="mdi-image-outline" size="20" />
                    Send photo
                  </button>
                  <button class="chat-menu-item" type="button" role="menuitem" :disabled="busy" @click="urgentFromMenu">
                    <v-icon :icon="selectedMessage.urgent ? 'mdi-alert-remove-outline' : 'mdi-alert-outline'" size="20" />
                    {{ selectedMessage.urgent ? 'Remove urgent' : 'Mark as urgent' }}
                  </button>
                  <button class="chat-menu-item" type="button" role="menuitem" :disabled="busy" @click="archiveFromMenu">
                    <v-icon :icon="selectedMessage.archived ? 'mdi-archive-arrow-up-outline' : 'mdi-archive-outline'" size="20" />
                    {{ selectedMessage.archived ? 'Restore chat' : 'Archive chat' }}
                  </button>
                </div>
              </v-menu>

              <input ref="photoInput" class="photo-input" type="file" accept="image/png,image/jpeg,image/webp,image/gif" @change="sendPhoto" />

              <textarea
                v-model="replyText"
                rows="1"
                placeholder="Type a message..."
                aria-label="Reply"
                :disabled="busy"
                @keydown.enter.exact.prevent="sendReply"
              />

              <button class="send-btn" type="submit" aria-label="Send reply" title="Send" :disabled="busy || !replyText.trim()">
                <v-icon icon="mdi-send" size="20" />
              </button>
            </form>
          </div>
        </template>

        <div v-else class="empty-details">
          <div>
            <div class="empty-details-icon">
              <v-icon icon="mdi-message-outline" size="46" />
            </div>
            <p>Select a message to view details</p>
          </div>
        </div>
      </aside>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { supabase } from '@/lib/supabaseClient'

type MessageTab = 'all' | 'unread' | 'urgent' | 'archived'

type CustomerMessage = {
  id: string
  created_at: string
  name: string
  email: string
  subject: string
  body: string
  urgent: boolean
  is_read: boolean
  replied: boolean
  reply: string
  replied_at: string | null
  archived: boolean
  userId: string
  sender: string
  fromStaff: boolean
  avatar: string
  image: string
  attachmentPath: string
  rawTime: string
}

const props = defineProps<{ search?: string }>()
const emit = defineEmits<{ notice: [message: string] }>()

const showChatMenu = ref(false)
const photoInput = ref<HTMLInputElement | null>(null)
const IMAGE_BUCKET = 'product-images'
const MAX_PHOTO_MB = 5
const activeTab = ref<MessageTab>('all')
const selectedId = ref<string | null>(null)
const messages = ref<CustomerMessage[]>([])
const loading = ref(false)
const busy = ref(false)
const loadError = ref('')
const replyText = ref('')
const chatBox = ref<HTMLElement | null>(null)
const adminName = ref('You')
const adminAvatar = ref('')
let channel: ReturnType<typeof supabase.channel> | null = null

// The customer app already saves messages here
const TABLE = 'support_messages'

// A row whose sender is the shop team is our own reply, not a customer message
const STAFF_SENDER = /admin|staff|support|owner|manager|employee|agent|store|shop|business|tikboy|seller|rider/i

const profilesById = ref<Record<string, { name: string; email: string; avatar: string }>>({})

// Column names a profile picture may be saved under
const AVATAR_KEYS = ['avatar_url', 'avatar', 'profile_picture', 'profile_image', 'photo_url', 'photo', 'picture', 'image_url', 'image']

// The customer app's column names are not known, so the first matching name is used
function pick(row: Record<string, unknown>, keys: string[]) {
  for (const key of keys) {
    const value = row[key]
    if (value !== null && value !== undefined && String(value).trim() !== '') return String(value)
  }
  return ''
}

// Column names a sent photo may be saved under
const IMAGE_KEYS = ['image_url', 'image', 'photo_url', 'photo', 'attachment_url', 'attachment', 'attachments', 'media_url', 'media', 'file_url', 'file', 'img_url', 'images', 'photos', 'picture_url']
const IMAGE_URL = /^https?:\/\/\S+\.(png|jpe?g|gif|webp)(\?\S*)?$/i

// Turns a column value (text, list or object) into a link
function linkFrom(value: unknown): string {
  if (!value) return ''
  if (Array.isArray(value)) return linkFrom(value[0])
  if (typeof value === 'object') {
    const obj = value as Record<string, unknown>
    return linkFrom(obj.url ?? obj.publicUrl ?? obj.public_url ?? obj.src ?? obj.path)
  }

  let text = String(value).trim()
  if (text.startsWith('[') || text.startsWith('{')) {
    try {
      return linkFrom(JSON.parse(text))
    } catch {
      return ''
    }
  }
  if (/^(https?:|data:image)/i.test(text)) return text

  // a storage path without a link: try the shared picture bucket
  if (/\.(png|jpe?g|gif|webp)$/i.test(text)) {
    text = text.replace(/^\/+/, '').replace(new RegExp(`^${IMAGE_BUCKET}/`), '')
    return supabase.storage.from(IMAGE_BUCKET).getPublicUrl(text).data.publicUrl
  }
  return ''
}

// Finds the photo of a message, wherever the customer app stored it
function findImage(row: Record<string, unknown>, text: string) {
  for (const key of IMAGE_KEYS) {
    const link = linkFrom(row[key])
    if (link) return link
  }
  if (IMAGE_URL.test(text.trim())) return text.trim()

  // last resort: any other column holding a picture link
  for (const [key, value] of Object.entries(row)) {
    if (AVATAR_KEYS.includes(key) || key === 'message') continue
    if (typeof value === 'string' && (IMAGE_URL.test(value.trim()) || /\/storage\/v1\/object\/\S+/i.test(value))) return value.trim()
  }
  return ''
}

// Photos the customer app uploads to Supabase Storage (the message row only keeps the file's path).
// If you know the storage bucket's name, type it here; otherwise the usual names are tried.
const ATTACHMENT_BUCKET = ''
const BUCKET_GUESSES = ['support-attachments', 'support_attachments', 'message-attachments', 'message_attachments', 'support-messages', 'support_messages', 'chat-attachments', 'attachments', 'support', 'messages', 'chat', 'chat-images', 'support-images', 'uploads', 'images']
const attachmentUrls = ref<Record<string, string>>({})
const attachmentTried = new Set<string>()
let attachmentBucket = ATTACHMENT_BUCKET

function imageOf(row: CustomerMessage) {
  return row.image || (row.attachmentPath ? attachmentUrls.value[row.attachmentPath] || '' : '')
}

async function resolveAttachment(path: string) {
  const buckets = attachmentBucket ? [attachmentBucket] : BUCKET_GUESSES

  for (const bucket of buckets) {
    const { data, error } = await supabase.storage.from(bucket).createSignedUrl(path, 60 * 60 * 6)
    if (!error && data?.signedUrl) {
      attachmentBucket = bucket
      return data.signedUrl
    }
  }

  // a public bucket may still allow the plain link
  if (attachmentBucket) return supabase.storage.from(attachmentBucket).getPublicUrl(path).data.publicUrl
  console.warn('Could not find the storage bucket for attachment:', path)
  return ''
}

async function resolveAttachments() {
  const paths = [...new Set(messages.value.map((row) => row.attachmentPath).filter(Boolean))].filter(
    (path) => !attachmentUrls.value[path] && !attachmentTried.has(path),
  )

  for (const path of paths) {
    attachmentTried.add(path)
    const url = await resolveAttachment(path)
    if (url) attachmentUrls.value = { ...attachmentUrls.value, [path]: url }
  }
}

watch(() => messages.value.map((row) => row.attachmentPath).join('|'), resolveAttachments)

// Text that goes with a photo (hides placeholders such as "photo attachment")
function caption(row: CustomerMessage) {
  const text = row.body.trim()
  if (!text || text === imageOf(row) || /^\[?\s*(photo|image|picture)s?\s*(attachment|attached)?\s*\]?$/i.test(text)) return ''
  return text
}

function mapRow(row: Record<string, unknown>): CustomerMessage {
  const ownerId = pick(row, ['user_id', 'sender_id', 'customer_id', 'profile_id', 'author_id'])
  const profile = profilesById.value[ownerId]
  const sender = pick(row, ['sender', 'sent_by', 'from'])
  const text = pick(row, ['message', 'body', 'content', 'text', 'description', 'details'])
  const rawTime = pick(row, ['created_at', 'date_created', 'sent_at', 'inserted_at', 'timestamp'])
  const fromStaff = STAFF_SENDER.test(sender)

  return {
    id: String(row.id),
    // The customer app saves its own local clock time, so a customer's time is read as that clock time
    created_at: fromStaff ? rawTime : clockTime(rawTime),
    name: pick(row, ['user_name', 'name', 'full_name', 'sender_name', 'customer_name', 'username']) || profile?.name || 'Customer',
    email: pick(row, ['email', 'sender_email', 'customer_email', 'contact_email']) || profile?.email || '',
    subject: pick(row, ['subject', 'title', 'topic', 'category', 'concern']),
    body: text,
    urgent: Boolean(row.urgent),
    is_read: Boolean(row.is_read),
    replied: Boolean(row.replied),
    reply: String(row.reply ?? ''),
    replied_at: row.replied_at ? String(row.replied_at) : null,
    archived: Boolean(row.archived),
    userId: ownerId,
    sender,
    fromStaff,
    rawTime,
    avatar: pick(row, AVATAR_KEYS) || profile?.avatar || '',
    image: findImage(row, text),
    attachmentPath: String(row.attachment_path ?? '').trim() === 'null' ? '' : String(row.attachment_path ?? '').trim(),
  }
}

// Used to show the sender's name and email when the message row only stores who sent it
async function loadProfiles() {
  try {
    const { data, error } = await supabase.from('profiles').select('*')
    if (error) return

    const map: Record<string, { name: string; email: string; avatar: string }> = {}
    for (const row of (data || []) as Record<string, unknown>[]) {
      map[String(row.id)] = {
        name: pick(row, ['full_name', 'name']),
        email: pick(row, ['email']),
        avatar: pick(row, AVATAR_KEYS),
      }
    }
    profilesById.value = map
  } catch {
    // names fall back to "Customer"
  }
}

// Your own name and picture, for your replies in the conversation
async function loadMe() {
  try {
    const { data } = await supabase.auth.getUser()
    const user = data.user
    if (!user) return

    const meta = (user.user_metadata ?? {}) as Record<string, unknown>
    const mine = profilesById.value[user.id]

    adminName.value = pick(meta, ['full_name', 'name']) || mine?.name || 'You'
    adminAvatar.value = pick(meta, ['avatar_url', 'picture', 'avatar']) || mine?.avatar || ''
  } catch {
    // initials are shown instead
  }
}

const byNewest = (a: CustomerMessage, b: CustomerMessage) =>
  ts(b.created_at) - ts(a.created_at)

async function loadMessages() {
  loading.value = true
  loadError.value = ''

  try {
    await loadProfiles()
    await loadMe()

    const { data, error } = await supabase.from(TABLE).select('*')

    if (error) throw error
    messages.value = (data || []).map((row) => mapRow(row as Record<string, unknown>)).sort(byNewest)
  } catch (error: unknown) {
    console.error('Load messages failed:', error)
    const code = (error as { code?: string })?.code
    loadError.value =
      code === '42P01'
        ? `The table "${TABLE}" was not found.`
        : (error as { message?: string })?.message ?? 'Could not load messages.'
  } finally {
    loading.value = false
  }
}

// Saves a change to several messages at once
async function patchMany(ids: string[], fields: Partial<Record<string, unknown>>) {
  if (!ids.length) return

  const { data, error } = await supabase.from(TABLE).update(fields).in('id', ids).select('id')

  if (error) throw error
  if (!data || data.length !== ids.length) {
    throw new Error('The change was not saved. Run support-messages-setup.sql in Supabase, then try again.')
  }

  messages.value = messages.value.map((message) => (ids.includes(message.id) ? ({ ...message, ...fields } as CustomerMessage) : message))
}

type Conversation = CustomerMessage & { ids: string[]; count: number }

// One entry per customer (not one per message): shows their latest message
const inbox = computed<Conversation[]>(() => {
  const groups = new Map<string, CustomerMessage[]>()

  for (const message of messages.value) {
    if (message.fromStaff) continue
    const key = message.userId || message.id
    groups.set(key, [...(groups.get(key) || []), message])
  }

  return Array.from(groups.values()).map((rows) => {
    const sorted = [...rows].sort((x, y) => ts(x.created_at) - ts(y.created_at))
    const latest = sorted[sorted.length - 1]

    return {
      ...latest,
      ids: sorted.map((row) => row.id),
      count: sorted.length,
      is_read: sorted.every((row) => row.is_read),
      urgent: sorted.some((row) => row.urgent),
      archived: sorted.every((row) => row.archived),
      replied:
        latest.replied ||
        messages.value.some(
          (other) =>
            other.fromStaff && other.userId && other.userId === latest.userId && ts(other.created_at) > ts(latest.created_at),
        ),
    }
  })
})

const statistics = computed(() => {
  const active = inbox.value.filter((message) => !message.archived)

  return [
    { label: 'Total Messages', value: active.length, icon: 'mdi-message-outline', color: 'blue' },
    { label: 'Replied', value: active.filter((message) => message.replied).length, icon: 'mdi-check-circle-outline', color: 'green' },
    { label: 'Unread', value: active.filter((message) => !message.is_read).length, icon: 'mdi-clock-outline', color: 'orange' },
    { label: 'Urgent', value: active.filter((message) => message.urgent).length, icon: 'mdi-alert-outline', color: 'red' },
  ]
})

const tabs = computed(() => {
  const active = inbox.value.filter((message) => !message.archived)

  return [
    { key: 'all' as MessageTab, label: 'All Messages', count: active.length },
    { key: 'unread' as MessageTab, label: 'Unread', count: active.filter((message) => !message.is_read).length },
    { key: 'urgent' as MessageTab, label: 'Urgent', count: active.filter((message) => message.urgent).length },
    { key: 'archived' as MessageTab, label: 'Archived', count: inbox.value.filter((message) => message.archived).length },
  ]
})

const filteredMessages = computed(() => {
  const query = (props.search || '').trim().toLowerCase()

  // Oldest first, so the newest message is at the bottom (like Messenger)
  const ordered = [...inbox.value].sort(
    (x, y) => ts(x.created_at) - ts(y.created_at),
  )

  return ordered.filter((message) => {
    const matchesSearch =
      !query || [message.name, message.email, message.subject, message.body].some((value) => value.toLowerCase().includes(query))

    const matchesTab =
      activeTab.value === 'archived'
        ? message.archived
        : !message.archived &&
          (activeTab.value === 'all' ||
            (activeTab.value === 'unread' && !message.is_read) ||
            (activeTab.value === 'urgent' && message.urgent))

    return matchesSearch && matchesTab
  })
})

const selectedMessage = computed(() => inbox.value.find((message) => message.ids.includes(selectedId.value || '')) || null)

// The whole conversation with this customer, oldest first, so the latest message is at the bottom
const thread = computed(() => {
  const message = selectedMessage.value
  if (!message) return []

  const rows = message.userId ? messages.value.filter((row) => row.userId === message.userId) : [message]
  const entries = [...rows]

  // Replies saved earlier in a message's own "reply" column are shown as the team's message too
  for (const row of rows) {
    const text = row.reply.trim()
    if (!row.fromStaff && text && !rows.some((other) => other.fromStaff && other.body.trim() === text)) {
      entries.push({
        ...row,
        id: `reply-${row.id}`,
        name: 'You',
        body: text,
        fromStaff: true,
        created_at: row.replied_at || row.created_at,
      })
    }
  }

  return entries.sort((a, b) => ts(a.created_at) - ts(b.created_at))
})

// The conversation with a date divider whenever the day changes
type ChatItem = { type: 'day'; key: string; label: string } | { type: 'msg'; key: string; row: CustomerMessage }

const chatItems = computed<ChatItem[]>(() => {
  const items: ChatItem[] = []
  let lastDay = ''

  for (const row of thread.value) {
    const label = dayLabel(row.created_at)
    if (label && label !== lastDay) {
      items.push({ type: 'day', key: `day-${row.id}`, label })
      lastDay = label
    }
    items.push({ type: 'msg', key: row.id, row })
  }

  return items
})

// Like Messenger: always show the newest message at the bottom
watch(
  () => [selectedId.value, chatItems.value.length],
  async () => {
    await nextTick()
    if (chatBox.value) chatBox.value.scrollTop = chatBox.value.scrollHeight
  },
  { flush: 'post' },
)

// Use the same "sender" value the shop team's earlier replies used
const staffSender = computed(() => messages.value.find((row) => row.fromStaff)?.sender || 'admin')

const ZONE_AT_END = /(Z|[+-]\d{2}(:?\d{2})?)$/i

// Reads database timestamps safely. The customer app saves times without a timezone
// (already in local time), so those are read as local time. Times with a timezone are exact.
function parseDate(value: string | null) {
  if (!value) return null

  let text = value.trim()
  if (/^\d{4}-\d{2}-\d{2}[ T]\d{2}:\d{2}/.test(text) && !ZONE_AT_END.test(text)) {
    text = text.replace(' ', 'T')
  }

  const date = new Date(text)
  return Number.isNaN(date.getTime()) ? null : date
}

// Keeps the date and clock time exactly as saved and ignores any timezone label (read as local time)
function clockTime(raw: string) {
  const match = raw.trim().match(/^(\d{4}-\d{2}-\d{2})[ T](\d{2}:\d{2}(?::\d{2}(?:\.\d+)?)?)/)
  return match ? `${match[1]}T${match[2]}` : raw
}

// Milliseconds for sorting; unreadable dates sort first
function ts(value: string | null) {
  return parseDate(value)?.getTime() ?? 0
}

// Current local time written the same way the customer app writes it (no timezone)
function localStamp() {
  const d = new Date()
  const p = (n: number, size = 2) => String(n).padStart(size, '0')
  return `${d.getFullYear()}-${p(d.getMonth() + 1)}-${p(d.getDate())}T${p(d.getHours())}:${p(d.getMinutes())}:${p(d.getSeconds())}.${p(d.getMilliseconds(), 3)}`
}

// Shows when the message was sent, in the viewer's local time
function timeAgo(value: string) {
  const date = parseDate(value)
  if (!date) return ''

  const now = new Date()
  const time = date.toLocaleTimeString(undefined, { hour: 'numeric', minute: '2-digit' })
  const startOfDay = (d: Date) => new Date(d.getFullYear(), d.getMonth(), d.getDate()).getTime()
  const days = Math.round((startOfDay(now) - startOfDay(date)) / 86400000)

  if (days <= 0) return time
  if (days === 1) return `Yesterday, ${time}`
  if (days < 7) {
    return `${date.toLocaleDateString(undefined, { weekday: 'short' })}, ${time}`
  }

  const day = date.toLocaleDateString(undefined, {
    month: 'short',
    day: 'numeric',
    year: date.getFullYear() !== now.getFullYear() ? 'numeric' : undefined,
  })
  return `${day}, ${time}`
}

function timeOnly(value: string | null) {
  const date = parseDate(value)
  return date ? date.toLocaleTimeString(undefined, { hour: 'numeric', minute: '2-digit' }) : ''
}

function dayLabel(value: string | null) {
  const date = parseDate(value)
  if (!date) return ''

  const startOfDay = (d: Date) => new Date(d.getFullYear(), d.getMonth(), d.getDate()).getTime()
  const days = Math.round((startOfDay(new Date()) - startOfDay(date)) / 86400000)

  if (days === 0) return 'Today'
  if (days === 1) return 'Yesterday'
  return date.toLocaleDateString(undefined, { month: 'short', day: 'numeric', year: 'numeric' })
}

function fullDate(value: string | null) {
  const date = parseDate(value)
  return date
    ? date.toLocaleString(undefined, {
        month: 'short',
        day: 'numeric',
        year: 'numeric',
        hour: 'numeric',
        minute: '2-digit',
      })
    : ''
}

async function selectMessage(message: Conversation) {
  selectedId.value = message.id
  replyText.value = ''

  const unread = messages.value.filter((row) => message.ids.includes(row.id) && !row.is_read).map((row) => row.id)

  if (unread.length) {
    try {
      await patchMany(unread, { is_read: true })
    } catch (error: unknown) {
      console.error('Mark read failed:', error)
      emit('notice', (error as { message?: string })?.message ?? 'Could not mark the message as read.')
    }
  }
}

async function run(action: () => Promise<void>, failure: string) {
  busy.value = true
  try {
    await action()
  } catch (error: unknown) {
    console.error(failure, error)
    emit('notice', (error as { message?: string })?.message ?? failure)
  } finally {
    busy.value = false
  }
}

// True when existing messages were saved without a timezone (local time)
function usesLocalTimes() {
  const times = messages.value.map((row) => row.rawTime.trim()).filter(Boolean)
  return times.length > 0 && !times.some((time) => ZONE_AT_END.test(time))
}

// Saves a message from the shop team in the conversation (text, or a photo link)
async function postMessage(message: Conversation, text: string) {
  const { data, error } = await supabase
    .from(TABLE)
    .insert({
      user_id: message.userId || null,
      sender: staffSender.value,
      user_name: 'Admin',
      message: text,
      ...(usesLocalTimes() ? { created_at: localStamp() } : {}),
    })
    .select('*')

  if (error) throw error
  if (!data || !data.length) {
    throw new Error('The message was not sent. Run support-messages-setup.sql in Supabase, then try again.')
  }

  const saved = mapRow(data[0] as Record<string, unknown>)
  if (!messages.value.some((row) => row.id === saved.id)) {
    messages.value = [...messages.value, { ...saved, fromStaff: true }]
  }

  await patchMany(message.ids, { replied: true, replied_at: new Date().toISOString(), is_read: true })
}

async function sendReply() {
  const message = selectedMessage.value
  const text = replyText.value.trim()
  if (!message || !text) return

  await run(async () => {
    await postMessage(message, text)
    replyText.value = ''
    emit('notice', `Reply sent to ${message.name}.`)
  }, 'Could not save the reply.')
}

// A photo is uploaded, then its link is sent as the message
function isImageUrl(text: string) {
  return /^https?:\/\/\S+\.(png|jpe?g|gif|webp)(\?\S*)?$/i.test(text.trim())
}

function choosePhoto() {
  showChatMenu.value = false
  photoInput.value?.click()
}

async function sendPhoto(event: Event) {
  const input = event.target as HTMLInputElement
  const file = input.files?.[0]
  input.value = ''

  const message = selectedMessage.value
  if (!file || !message) return

  if (!file.type.startsWith('image/') || file.size > MAX_PHOTO_MB * 1024 * 1024) {
    emit('notice', `Choose a picture under ${MAX_PHOTO_MB} MB.`)
    return
  }

  await run(async () => {
    const extension = file.name.split('.').pop()?.toLowerCase() || 'jpg'
    const path = `chat/${message.userId || 'guest'}/${Date.now()}.${extension}`

    const { error } = await supabase.storage.from(IMAGE_BUCKET).upload(path, file, {
      cacheControl: '3600',
      contentType: file.type,
    })
    if (error) throw error

    await postMessage(message, supabase.storage.from(IMAGE_BUCKET).getPublicUrl(path).data.publicUrl)
    emit('notice', `Photo sent to ${message.name}.`)
  }, 'Could not send the photo.')
}

// Removes one of your own messages from the conversation
async function unsendMessage(row: CustomerMessage) {
  if (!confirm('Unsend this message? It will also disappear for the customer.')) return

  await run(async () => {
    if (row.id.startsWith('reply-')) {
      // an older reply that was saved inside the customer's own row
      await patchMany([row.id.slice('reply-'.length)], { reply: '', replied: false, replied_at: null })
    } else {
      const { data, error } = await supabase.from(TABLE).delete().eq('id', row.id).select('id')

      if (error) throw error
      if (!data || !data.length) {
        throw new Error('The message was not removed. Check the delete permission (policy) on support_messages.')
      }

      messages.value = messages.value.filter((message) => message.id !== row.id)
    }

    emit('notice', 'Message unsent.')
  }, 'Could not unsend the message.')
}

async function urgentFromMenu() {
  showChatMenu.value = false

  const message = selectedMessage.value
  if (!message) return

  await run(async () => {
    const urgent = !message.urgent
    await patchMany(message.ids, { urgent })
    emit('notice', urgent ? 'Marked as urgent.' : 'Urgent removed.')
  }, 'Could not update the urgent status.')
}

async function archiveFromMenu() {
  showChatMenu.value = false
  await toggleArchive()
}

async function toggleArchive() {
  const message = selectedMessage.value
  if (!message) return

  await run(async () => {
    await patchMany(message.ids, { archived: !message.archived })
    emit('notice', message.archived ? 'Message restored.' : 'Message archived.')
    selectedId.value = null
  }, 'Could not archive the message.')
}

// New customer messages appear without refreshing the page
function subscribeToMessages() {
  channel = supabase
    .channel('admin-messages')
    .on('postgres_changes', { event: '*', schema: 'public', table: TABLE }, (payload) => {
      if (payload.eventType === 'DELETE') {
        const id = String((payload.old as Record<string, unknown>).id ?? '')
        messages.value = messages.value.filter((message) => message.id !== id)
        return
      }

      const next = mapRow(payload.new as Record<string, unknown>)
      const exists = messages.value.some((message) => message.id === next.id)

      messages.value = exists
        ? messages.value.map((message) => (message.id === next.id ? next : message))
        : [next, ...messages.value].sort(byNewest)

      if (payload.eventType === 'INSERT' && !next.fromStaff) emit('notice', `New message from ${next.name}.`)
    })
    .subscribe()
}

onMounted(() => {
  loadMessages()
  subscribeToMessages()
})

onBeforeUnmount(() => {
  if (channel) supabase.removeChannel(channel)
})
</script>

<style scoped>
/* Three-dot chat menu (left of the composer) */
.menu-btn {
  display: grid;
  flex: 0 0 40px;
  width: 40px;
  height: 40px;
  place-items: center;
  border: 0;
  border-radius: 50%;
  background: transparent;
  color: #526074;
  cursor: pointer;
}

.menu-btn:hover:not(:disabled) {
  background: #f1f3f6;
  color: #d72e40;
}

.menu-btn:disabled {
  cursor: not-allowed;
  opacity: .4;
}

.chat-menu {
  min-width: 190px;
  padding: 8px;
  border: 1px solid #dfe5ec;
  border-radius: 14px;
  background: #fff;
  box-shadow: 0 8px 24px rgba(11, 32, 62, .12);
}

.chat-menu-item {
  display: flex;
  align-items: center;
  gap: 10px;
  width: 100%;
  height: 42px;
  padding: 0 12px;
  border: 0;
  border-radius: 8px;
  background: transparent;
  color: #0a1830;
  cursor: pointer;
  font: inherit;
  font-size: 15px;
  font-weight: 600;
  text-align: left;
}

.chat-menu-item:hover:not(:disabled) {
  background: #fff5f6;
  color: #d42e40;
}

.chat-menu-item:disabled {
  cursor: not-allowed;
  opacity: .5;
}

.menu-btn:focus-visible,
.chat-menu-item:focus-visible,
.send-btn:focus-visible {
  outline: 3px solid #276bcc;
  outline-offset: 2px;
}

.messages-page { padding: 40px; }
.load-error { margin-bottom: 20px; }
.page-loader { margin-bottom: 20px; }
.stats-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 28px; margin-bottom: 30px; }
.stat-card { display: flex; min-height: 148px; align-items: center; gap: 16px; padding: 24px 30px; border: 1px solid #e1e5ea; border-radius: 20px; background: white; }
.stat-icon { display: grid; width: 52px; height: 52px; place-items: center; border-radius: 16px; }
.stat-icon.blue { background: #dceaff; color: #2669df; }
.stat-icon.green { background: #d9f9e5; color: #00a94f; }
.stat-icon.orange { background: #fff0d7; color: #ee7900; }
.stat-icon.red { background: #fde0e3; color: #df1f2e; }
.stat-card p { margin: 0 0 10px; color: #556273; font-size: 16px; }
.stat-card strong { color: #111827; font-size: 38px; line-height: 1; }
.message-tabs { display: inline-flex; flex-wrap: wrap; margin-bottom: 30px; padding: 4px; border: 1px solid #e0e4e9; border-radius: 17px; background: white; }
.message-tabs button { min-height: 48px; padding: 0 22px; border: 0; border-radius: 13px; background: transparent; color: #455064; cursor: pointer; font: inherit; font-size: 16px; font-weight: 600; }
.message-tabs button.active { background: #d72e40; box-shadow: 0 5px 12px rgba(215, 46, 64, .22); color: white; }
.messages-layout { display: grid; grid-template-columns: minmax(500px, 1.1fr) minmax(360px, .9fr); gap: 30px; align-items: start; }
.message-list { display: flex; flex-direction: column; gap: 16px; }
.message-card { padding: 25px 27px; border: 1px solid #e0e4e9; border-radius: 19px; background: white; cursor: pointer; transition: border-color .15s ease, box-shadow .15s ease; }
.message-card:hover, .message-card.selected { border-color: #9bc3f2; box-shadow: 0 4px 15px rgba(39, 115, 208, .08); }
.message-card-top, .message-user, .message-labels { display: flex; align-items: center; }
.message-card-top { justify-content: space-between; gap: 12px; }
.message-user { gap: 14px; min-width: 0; }
.avatar { display: grid; flex: 0 0 50px; width: 50px; height: 50px; place-items: center; border-radius: 50%; background: #d72e40; color: white; font-size: 20px; font-weight: 700; }
.avatar.large { flex-basis: 58px; width: 58px; height: 58px; }
.message-user h3 { margin: 0; color: #121b2a; font-size: 18px; overflow-wrap: anywhere; }
.message-user p { margin: 4px 0 0; color: #8b96a6; font-size: 14px; overflow-wrap: anywhere; }
.message-labels { gap: 10px; }
.unread-dot { width: 11px; height: 11px; border-radius: 50%; background: #3985df; }
.urgent-badge { display: inline-flex; align-items: center; gap: 5px; padding: 5px 10px; border-radius: 9px; background: #fde3e5; color: #e01d2d; font-size: 13px; font-weight: 600; }
.replied-badge { display: inline-flex; padding: 5px 10px; border-radius: 9px; background: #d9f9e5; color: #00873f; font-size: 13px; font-weight: 600; }
.archived-badge { display: inline-flex; padding: 5px 10px; border-radius: 9px; background: #eef1f5; color: #526074; font-size: 13px; font-weight: 600; }
.badge-row { display: flex; flex-wrap: wrap; gap: 8px; }
.message-card h4 { margin: 22px 0 8px; color: #142033; font-size: 19px; }
.message-preview { display: -webkit-box; margin: 0; overflow: hidden; color: #586679; font-size: 16px; line-height: 1.5; -webkit-box-orient: vertical; -webkit-line-clamp: 2; }
.no-messages { padding: 40px 0; color: #7d899b; text-align: center; }
.message-details { position: sticky; top: 20px; min-height: 310px; border: 1px solid #e1e5ea; border-radius: 20px; background: white; }
.empty-details { display: grid; min-height: 310px; place-items: center; color: #7d899b; font-size: 18px; text-align: center; }
.empty-details-icon { display: grid; width: 80px; height: 80px; place-items: center; margin: 0 auto 22px; border-radius: 50%; background: #f1f3f6; color: #9ba5b4; }
.empty-details p { margin: 0; }
.details-header { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 24px; border-bottom: 1px solid #e6e9ed; }
.close-details { display: grid; flex: 0 0 36px; width: 36px; height: 36px; place-items: center; border: 0; border-radius: 50%; background: #f3f5f7; color: #6d7888; cursor: pointer; }
.details-content { padding: 28px 24px; }
.details-content h2 { margin: 18px 0 8px; color: #172033; font-size: 23px; overflow-wrap: anywhere; }
.details-time { margin: 0; color: #8993a2; font-size: 14px; }
.full-message { margin: 26px 0; color: #536174; font-size: 16px; line-height: 1.7; white-space: pre-wrap; overflow-wrap: anywhere; }
.avatar { overflow: hidden; }
.avatar img { width: 100%; height: 100%; object-fit: cover; }
.chat { display: flex; flex-direction: column; gap: 14px; margin: 22px 0; max-height: 360px; overflow-y: auto; scrollbar-width: none; -ms-overflow-style: none; }
.chat::-webkit-scrollbar { display: none; }
.composer textarea::-webkit-scrollbar { display: none; }
.chat-row { display: flex; align-items: flex-end; gap: 10px; }
.chat-row.team { flex-direction: row-reverse; }
.chat-avatar { display: grid; flex: 0 0 36px; width: 36px; height: 36px; place-items: center; overflow: hidden; border-radius: 50%; background: #d72e40; color: white; font-size: 15px; font-weight: 700; }
.chat-row.team .chat-avatar { background: #071d3c; }
.chat-avatar img { width: 100%; height: 100%; object-fit: cover; }
.chat-col { display: flex; flex-direction: column; align-items: flex-start; max-width: 78%; }
.chat-row.team .chat-col { align-items: flex-end; }
.chat-bubble { margin: 0; padding: 10px 14px; border-radius: 16px; background: #f1f3f6; color: #243a5c; font-size: 15px; line-height: 1.5; white-space: pre-wrap; overflow-wrap: anywhere; }
.chat-row.team .chat-bubble { background: #fde9ed; color: #7a1623; }
.photo-input { display: none; }
.msg-menu-btn { display: grid; flex: 0 0 28px; align-self: flex-start; width: 28px; height: 28px; margin-top: 6px; place-items: center; border: 0; border-radius: 50%; background: transparent; color: #8b96a6; cursor: pointer; }
.msg-menu-btn:hover:not(:disabled) { background: #f1f3f6; color: #d72e40; }
.chat-image-link { display: block; }
.chat-caption { margin-top: 6px; }
.chat-image { display: block; max-width: 220px; max-height: 260px; border-radius: 14px; object-fit: cover; }
.chat-day { align-self: center; margin: 4px 0; }
.chat-day span { display: inline-block; padding: 3px 12px; border-radius: 999px; background: #eef1f5; color: #62738d; font-size: 12px; font-weight: 700; }
.chat-time { margin: 4px 4px 0; color: #8b96a6; font-size: 12px; }
.sent-reply { margin: 0 0 20px; padding: 14px 16px; border: 1px solid #bfeccf; border-radius: 12px; background: #f1fcf5; color: #1d4a33; }
.sent-reply p { margin: 0; white-space: pre-wrap; overflow-wrap: anywhere; }
.sent-reply .sent-label { margin-bottom: 6px; color: #00873f; font-size: 13px; font-weight: 700; }
.composer { display: flex; align-items: center; gap: 10px; margin: 0 0 16px; padding: 6px; border: 1px solid #d0d9e4; border-radius: 999px; background: #fff; }
.composer:focus-within { border-color: #d72e40; }
.composer textarea { flex: 1; min-width: 0; max-height: 100px; padding: 9px 8px; border: 0; background: transparent; color: #0a1830; font: inherit; font-size: 15px; line-height: 1.4; outline: none; resize: none; }
.send-btn { display: grid; flex: 0 0 40px; width: 40px; height: 40px; place-items: center; border: 0; border-radius: 50%; background: #d72e40; color: white; cursor: pointer; }
.send-btn:hover:not(:disabled) { background: #bd2636; }
.send-btn:disabled { cursor: not-allowed; opacity: .4; }
.reply-box { display: flex; flex-direction: column; margin: 0 0 16px; }
.message-preview.no-subject { margin-top: 22px; }
.reply-box textarea { width: 100%; min-height: 0; padding: 8px 12px; border: 1px solid #d0d9e4; border-radius: 10px; background: #fff; color: #0a1830; font: inherit; font-size: 14px; line-height: 1.4; resize: none; }
.reply-box textarea:focus { border-color: #d42e40; outline: none; }
.details-actions { display: flex; flex-wrap: wrap; gap: 12px; }
.reply-button, .archive-button { display: flex; height: 44px; align-items: center; justify-content: center; gap: 8px; padding: 0 17px; border-radius: 10px; cursor: pointer; font: inherit; font-weight: 600; text-decoration: none; }
.reply-button { border: 0; background: #d72e40; color: white; }
.archive-button { border: 1px solid #d4dae1; background: white; color: #526074; }
.archive-button:hover { background: #f6f8fa; }
.reply-button:disabled, .archive-button:disabled { cursor: not-allowed; opacity: .55; }
@media (max-width: 1300px) { .stats-grid { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 1050px) { .messages-layout { grid-template-columns: 1fr; } .message-details { position: static; } }
@media (max-width: 860px) { .messages-page { padding: 20px; } }
@media (max-width: 560px) { .messages-page { padding: 16px; } .stats-grid { grid-template-columns: 1fr; } .message-tabs { display: flex; width: 100%; } .message-tabs button { flex: 1; padding: 0 8px; font-size: 13px; } .message-card { padding: 20px; } .message-labels { flex-direction: column; align-items: flex-end; } }
</style>
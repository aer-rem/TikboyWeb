<template>
  <section class="inventory-page">
    <div class="inventory-stats">
      <article v-for="stat in stats" :key="stat.label" class="stat-card">
        <p>{{ stat.label }}</p>
        <strong :class="stat.color">{{ stat.value }}</strong>
      </article>
    </div>

    <article class="inventory-panel">
      <header class="panel-header">
        <h2>Inventory Status</h2>
        <button class="add-stock-btn" :class="{ active: showAdd }" @click="toggleAdd">
          <v-icon :icon="showAdd ? 'mdi-close' : 'mdi-plus'" />
          {{ showAdd ? 'Close' : 'Add Stock' }}
        </button>
      </header>

      <v-expand-transition>
        <section v-if="showAdd" class="add-panel">
          <div class="add-panel-header">
            <div>
              <h3>{{ stockMode === 'reduce' ? 'Reduce Stock' : 'Add Stock' }}</h3>
              <p>
                {{
                  stockMode === 'reduce'
                    ? 'Select a product variant and enter the quantity to remove.'
                    : 'Select an existing product variant to restock, or create a new product.'
                }}
              </p>
            </div>
            <button class="close-button" aria-label="Close add stock form" @click="showAdd = false">
              <v-icon icon="mdi-close" />
            </button>
          </div>

          <div class="add-form">
            <v-select
              v-model="restockTarget"
              :items="productOptions"
              label="Product"
              variant="outlined"
              color="#d42e40"
              hide-details
              :disabled="saving"
              @update:model-value="onProductChange"
            />

            <v-text-field
              v-if="isAddingNewProduct"
              v-model="newProductName"
              label="New Product Name"
              placeholder="Example: Tikboy Tocino"
              variant="outlined"
              color="#d42e40"
              hide-details
              :disabled="saving"
            />

            <v-select
              v-if="restockTarget === LONGGANISA_PRODUCT"
              v-model="restockVariant"
              :items="longganisaVariants"
              label="Category and Size"
              variant="outlined"
              color="#d42e40"
              hide-details
              :disabled="saving"
            />

            <v-select
              v-if="restockTarget === EMBUTIDO_PRODUCT"
              v-model="restockVariant"
              :items="embutidoSizes"
              label="Size"
              variant="outlined"
              color="#d42e40"
              hide-details
              :disabled="saving"
            />

            <v-text-field
              v-model="restockQty"
              label="Quantity to Add"
              type="number"
              min="1"
              variant="outlined"
              color="#d42e40"
              hide-details
              :disabled="saving"
            />

            <v-btn
              class="save-stock-btn"
              variant="flat"
              :loading="saving"
              @click="saveStock"
            >
              <v-icon
                :icon="stockMode === 'reduce' ? 'mdi-minus' : 'mdi-content-save'"
                start
              />
              {{ stockMode === 'reduce' ? 'Reduce Stock' : 'Add Stock' }}
            </v-btn>
          </div>
        </section>
      </v-expand-transition>

      <v-progress-linear v-if="loading" color="#d42e40" indeterminate />

      <div class="table-wrap">
        <table>
          <colgroup>
            <col class="col-product" />
            <col class="col-stock" />
            <col class="col-sold" />
            <col class="col-status" />
            <col class="col-actions" />
          </colgroup>
          <thead>
            <tr>
              <th>Product</th>
              <th class="numeric">Stock</th>
              <th class="numeric">Sold</th>
              <th>Status</th>
              <th class="actions-head">Actions</th>
            </tr>
          </thead>

          <tbody v-for="group in groupedInventory" :key="group.key">
            <tr
              class="product-group-row"
              :class="{ clickable: group.hasVariants }"
              @click="group.hasVariants && toggleProductGroup(group.key)"
            >
              <td>
                <div class="product-summary">
                  <button
                    v-if="group.hasVariants"
                    class="expand-button"
                    :aria-label="`${isProductGroupOpen(group.key) ? 'Collapse' : 'Expand'} ${group.name}`"
                    @click.stop="toggleProductGroup(group.key)"
                  >
                    <v-icon :icon="isProductGroupOpen(group.key) ? 'mdi-chevron-down' : 'mdi-chevron-right'" />
                  </button>
                  <span v-else class="expand-button-placeholder" />

                  <span class="product-icon">
                    <img
                      v-if="group.image"
                      :src="group.image"
                      :alt="group.name"
                      class="product-image"
                    />
                    <v-icon v-else icon="mdi-cube-outline" />
                  </span>

                  <span>
                    <strong>{{ group.name }}</strong>
                    <small v-if="group.hasVariants">{{ group.items.length }} variants</small>
                  </span>
                </div>
              </td>
              <td class="stock-number">{{ group.hasVariants ? '' : group.totalStock }}</td>
              <td class="stock-number">{{ group.totalSold }}</td>
              <td>
                <em
                  v-if="!group.hasVariants"
                  :class="group.hasLowStock ? 'low' : 'in-stock'"
                >
                  {{ group.hasLowStock ? 'Low Stock' : 'In Stock' }}
                </em>
              </td>
              <td>
                <div v-if="!group.hasVariants" class="row-actions">
                  <button
                    class="edit-pill"
                    aria-label="Edit product"
                    @click.stop="openEdit(group.items[0])"
                  >
                    Edit
                  </button>
                </div>
              </td>
            </tr>

            <template v-if="group.hasVariants && isProductGroupOpen(group.key)">
              <tr v-for="item in group.items" :key="item.id" class="variant-row">
                <td>
                  <div class="variant-name">
                    <span class="variant-branch">↳</span>
                    <span v-if="item.category" class="variant-pill category-pill">{{ item.category }}</span>
                    <span v-if="item.size" class="variant-pill size-pill">{{ item.size }}</span>
                  </div>
                </td>
                <td class="stock-number">{{ item.stock }}</td>
                <td class="stock-number">{{ item.sold }}</td>
                <td>
                  <em :class="item.stock < LOW_STOCK_THRESHOLD ? 'low' : 'in-stock'">
                    {{ item.stock < LOW_STOCK_THRESHOLD ? 'Low Stock' : 'In Stock' }}
                  </em>
                </td>
                <td>
                  <div class="row-actions">
                    <button
                      class="edit-pill"
                      aria-label="Edit product variant"
                      @click="openEdit(item)"
                    >
                      Edit
                    </button>
                  </div>
                </td>
              </tr>
            </template>
          </tbody>
        </table>
      </div>
    </article>

    <!-- EDIT PRODUCT -->
    <v-dialog v-model="showEdit" max-width="450">
      <v-card class="edit-dialog" theme="light">
        <div class="dialog-header">Edit Product: {{ editLabel }}</div>

        <div class="dialog-body">
          <v-file-input
            v-model="editForm.imageFile"
            label="Add Image"
            accept="image/png,image/jpeg,image/webp"
            prepend-icon=""
            variant="outlined"
            density="comfortable"
            hide-details
            :disabled="saving"
            @update:model-value="previewSelectedImage"
          />

          <div v-if="imagePreviewUrl" class="image-preview">
            <img :src="imagePreviewUrl" alt="Selected product preview" />
          </div>

          <button
            v-if="editForm.image || imagePreviewUrl"
            class="remove-image-link"
            type="button"
            :disabled="saving"
            @click="removeProductImage(getCurrentEditProduct()!)"
          >
            Remove Image
          </button>

          <v-text-field
            v-model="editForm.category"
            label="Category"
            variant="outlined"
            density="comfortable"
            hide-details
            :disabled="saving"
          />

          <v-text-field
            v-model="editForm.size"
            label="Size"
            variant="outlined"
            density="comfortable"
            hide-details
            :disabled="saving"
          />

          <v-textarea
            v-model="editForm.description"
            label="Description"
            variant="outlined"
            rows="4"
            hide-details
            :disabled="saving"
          />

          <v-text-field
            v-model="editForm.price"
            label="Price"
            type="number"
            step="0.01"
            min="0"
            variant="outlined"
            density="comfortable"
            hide-details
            :disabled="saving"
          />

          <div class="stock-row">
            <div class="stock-box">
              <span>Current Stock:</span>
              <input
                v-model.number="editForm.stock"
                type="number"
                min="0"
                :disabled="saving"
              />
            </div>

            <button
              class="stock-btn"
              type="button"
              aria-label="Decrease stock"
              :disabled="saving"
              @click="changeEditStock(-1)"
            >
              -
            </button>
            <button
              class="stock-btn"
              type="button"
              aria-label="Increase stock"
              :disabled="saving"
              @click="changeEditStock(1)"
            >
              +
            </button>
          </div>

          <div class="dialog-actions">
            <button class="red-btn" type="button" :disabled="saving" @click="closeEdit">
              Cancel
            </button>
            <button class="red-btn" type="button" :disabled="saving" @click="saveEdit">
              {{ saving ? 'Saving...' : 'Save Changes' }}
            </button>
          </div>

          <button
            class="red-btn full-width"
            type="button"
            :disabled="saving"
            @click="openDelete"
          >
            Delete Product
          </button>
        </div>
      </v-card>
    </v-dialog>

    <!-- DELETE CONFIRMATION -->
    <v-dialog v-model="showDelete" max-width="420">
      <v-card class="edit-dialog">
        <div class="dialog-header">Delete Product: {{ editLabel }}?</div>

        <div class="dialog-body delete-body">
          <div class="dialog-actions">
            <button
              class="red-btn"
              type="button"
              :disabled="deleting"
              @click="confirmDelete"
            >
              {{ deleting ? 'Deleting...' : 'Yes' }}
            </button>
            <button
              class="red-btn"
              type="button"
              :disabled="deleting"
              @click="cancelDelete"
            >
              No
            </button>
          </div>
        </div>
      </v-card>
    </v-dialog>
  </section>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { supabase } from '@/lib/supabaseClient'

type ProductRow = {
  id: string
  name: string
  product_type: string
  category: string
  size: string
  description: string
  price: number
  stock: number
  sold: number
  image: string | null
  is_bestseller: boolean
}

type SupabaseProduct = {
  id: string
  name: string
  product_type: string | null
  category: string | null
  size: string | null
  description: string | null
  price: number | string | null
  stock: number | null
  sold: number | null
  image: string | null
  is_bestseller: boolean | null
}

const emit = defineEmits<{ notice: [message: string] }>()
const stockMode = ref<'add' | 'reduce'>('add')
const LOW_STOCK_THRESHOLD = 30
const IMAGE_BUCKET = 'product-images'
const LONGGANISA_PRODUCT = 'Tikboy Longganisa'
const EMBUTIDO_PRODUCT = 'Tikboy Embutido'
const CHILI_GARLIC_PRODUCT = 'Crispy Chili Garlic Oil'
const ADD_NEW_PRODUCT = '+ Add New Product'

const productOptions = [
  LONGGANISA_PRODUCT,
  EMBUTIDO_PRODUCT,
  CHILI_GARLIC_PRODUCT,
  ADD_NEW_PRODUCT,
]

const longganisaVariants = [
  'Regular – Big',
  'Regular – Small',
  'Spicy – Big',
  'Spicy – Small',
  'Sweet – Big',
  'Sweet – Small',
]

const embutidoSizes = ['Big', 'Small']

const inventory = ref<ProductRow[]>([])
const expandedProductGroups = ref<string[]>([])
const loading = ref(false)
const saving = ref(false)
const showAdd = ref(false)
const showEdit = ref(false)
const showDelete = ref(false)
const deleting = ref(false)
const restockTarget = ref<string | null>(null)
const restockVariant = ref<string | null>(null)
const restockProductId = ref<string | null>(null)
const newProductName = ref('')
const restockQty = ref('1')
const imagePreviewUrl = ref('')

const editForm = ref({
  id: '',
  name: '',
  category: '',
  size: '',
  description: '',
  price: '',
  stock: 0,
  image: null as string | null,
  imageFile: null as File | File[] | null,
})

const isAddingNewProduct = computed(() => restockTarget.value === ADD_NEW_PRODUCT)

const editLabel = computed(() => {
  const product = inventory.value.find((p) => p.id === editForm.value.id)
  return product
    ? formatProductLabel(product.name, product.category, product.size)
    : editForm.value.name
})

const groupedInventory = computed(() => {
  const groups = new Map<string, ProductRow[]>()

  for (const item of inventory.value) {
    const key = normalizeText(item.product_type)
    const items = groups.get(key) || []
    items.push(item)
    groups.set(key, items)
  }

  return Array.from(groups.entries()).map(([key, items]) => ({
    key,
    name: items[0].product_type,
    image: items.find((item) => item.image)?.image || null,
    items: [...items].sort((a, b) =>
      `${a.category} ${a.size}`.localeCompare(`${b.category} ${b.size}`),
    ),
    hasVariants: items.length > 1,
    totalStock: items.reduce((sum, item) => sum + item.stock, 0),
    totalSold: items.reduce((sum, item) => sum + item.sold, 0),
    hasLowStock: items.some((item) => item.stock < LOW_STOCK_THRESHOLD),
  }))
})

const stats = computed(() => {
  const totalProducts = inventory.value.length
  const lowStock = inventory.value.filter((item) => item.stock > 0 && item.stock < LOW_STOCK_THRESHOLD).length
  const outOfStock = inventory.value.filter((item) => item.stock <= 0).length
  const totalValue = inventory.value.reduce((sum, item) => sum + item.price * item.stock, 0)

  return [
    { label: 'Total Products', value: String(totalProducts), color: '' },
    { label: 'Low Stock Items', value: String(lowStock), color: 'orange' },
    { label: 'Out of Stock', value: String(outOfStock), color: 'red' },
    {
      label: 'Total Value',
      value: `₱${totalValue.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`,
      color: '',
    },
  ]
})

function getProductImagePath(productId: string) {
  return `${productId}/product`
}

function normalizeText(value: string | null | undefined) {
  return (value || '').trim().replace(/\s+/g, ' ').toLowerCase()
}

function isEmptyVariant(value: string) {
  return !normalizeText(value)
}

function isProductGroupOpen(key: string) {
  return expandedProductGroups.value.includes(key)
}

function toggleProductGroup(key: string) {
  expandedProductGroups.value = isProductGroupOpen(key)
    ? expandedProductGroups.value.filter((group) => group !== key)
    : [...expandedProductGroups.value, key]
}

function resetAddForm() {
  stockMode.value = 'add'
  restockProductId.value = null
  restockTarget.value = null
  restockVariant.value = null
  newProductName.value = ''
  restockQty.value = '1'
}

function toggleAdd() {
  if (showAdd.value) {
    showAdd.value = false
    return
  }

  resetAddForm()
  showAdd.value = true
}

function onProductChange() {
  restockProductId.value = null
  restockVariant.value = null
  newProductName.value = ''
}

function getSelectedProductName() {
  return restockTarget.value === ADD_NEW_PRODUCT
    ? newProductName.value.trim()
    : restockTarget.value?.trim() || ''
}

function getSelectedVariant() {
  if (restockTarget.value === LONGGANISA_PRODUCT) {
    const [category = '', size = ''] = (restockVariant.value || '').split(' – ')
    return { category: category.trim(), size: size.trim() }
  }

  if (restockTarget.value === EMBUTIDO_PRODUCT) {
    return { category: '', size: restockVariant.value?.trim() || '' }
  }

  return { category: '', size: '' }
}

function formatProductLabel(name: string, category: string, size: string) {
  const variant = [category, size].filter(Boolean).join(' – ')
  return variant ? `${name} (${variant})` : name
}

function mapProduct(row: SupabaseProduct): ProductRow {
  return {
    id: row.id,
    name: row.name,
    product_type: row.product_type || row.name, // fallback if empty
    category: row.category || '',
    size: row.size || '',
    description: row.description || '',
    price: Number(row.price) || 0,
    stock: Number(row.stock) || 0,
    sold: Number(row.sold) || 0,
    image: row.image || null,
    is_bestseller: Boolean(row.is_bestseller),
  }
}

// Same label the storefront saves in orders.items, e.g. "Tikboy Longganisa [Regular, Big]"
function orderLabel(item: ProductRow) {
  const variant = [item.category, item.size].map((part) => part.trim()).filter(Boolean).join(', ')
  return normalizeText(variant ? `${item.name} [${variant}]` : item.name)
}

type SoldLine = { key: string; base: string; productId: string; quantity: number }

// Reads every order that is not cancelled, so Sold goes up as soon as a customer orders
async function readSoldLines() {
  const lines: SoldLine[] = []

  for (let from = 0; ; from += 1000) {
    const { data, error } = await supabase
      .from('orders')
      .select('status, items')
      .range(from, from + 999)

    if (error) throw error

    const page = (data || []) as { status: string | null; items: unknown }[]

    for (const order of page) {
      if ((order.status || '').trim().toLowerCase() === 'cancelled') continue

      let list: unknown = order.items
      if (typeof list === 'string') {
        try { list = JSON.parse(list) } catch { list = [] }
      }
      if (!Array.isArray(list)) continue

      for (const entry of list) {
        const item = (entry ?? {}) as Record<string, unknown>
        const name = String(item.product_name ?? item.name ?? item.title ?? '')
        const key = normalizeText(name)
        if (!key) continue

        lines.push({
          key,
          base: normalizeText(name.replace(/\s*[\[(].*$/, '')),
          productId: String(item.product_id ?? item.productId ?? item.id ?? ''),
          quantity: Number(item.quantity ?? item.qty) || 1,
        })
      }
    }

    if (page.length < 1000) return lines
  }
}

// Finds the product an order line belongs to: exact label, then product id, then the name alone
function matchProduct(line: SoldLine, products: ProductRow[]) {
  const exact = products.find((product) => orderLabel(product) === line.key)
  if (exact) return exact

  const byId = line.productId && products.find((product) => product.id === line.productId)
  if (byId) return byId

  const sameName = products.filter(
    (product) => normalizeText(product.name) === line.base || normalizeText(product.product_type) === line.base,
  )
  if (sameName.length === 1) return sameName[0]

  // Product without a variant, but the order line carries one (e.g. "[Small]")
  const noVariant = sameName.find((product) => !product.category && !product.size)
  return noVariant || null
}

async function loadInventory() {
  loading.value = true

  try {
    const { data, error } = await supabase
      .from('products')
      .select('id, name, product_type, category, size, description, price, stock, sold, image, is_bestseller')
      .order('name')

    if (error) throw error
    const products = ((data || []) as SupabaseProduct[]).map(mapProduct)

    // If the orders can't be read, keep the Sold numbers saved in the products table
    try {
      const lines = await readSoldLines()
      for (const product of products) product.sold = 0
      for (const line of lines) {
        const match = matchProduct(line, products)
        if (match) match.sold += line.quantity
        else console.warn('No inventory product matches order item:', line.key)
      }
    } catch (soldError: unknown) {
      console.error('Reading sold from orders failed:', soldError)
    }

    inventory.value = products
  } catch (error: unknown) {
    emit('notice', error instanceof Error ? error.message : 'Could not load inventory.')
  } finally {
    loading.value = false
  }
}

function findLoadedProduct(name: string, category: string, size: string) {
  return inventory.value.find((item) =>
    normalizeText(item.name) === normalizeText(name) &&
    normalizeText(item.category) === normalizeText(category) &&
    normalizeText(item.size) === normalizeText(size),
  )
}

async function findProductInDatabase(name: string, category: string, size: string) {
  // First use the local list. This prevents different null/empty-string storage
  // formats from causing an unintended INSERT during a normal restock.
  const loaded = findLoadedProduct(name, category, size)
  if (loaded) return loaded

  let query = supabase
    .from('products')
    .select('id, name, category, size, description, price, stock, sold, image, is_bestseller')
    .ilike('name', name.trim())

  if (isEmptyVariant(category)) {
    query = query.or('category.is.null,category.eq.')
  } else {
    query = query.eq('category', category.trim())
  }

  if (isEmptyVariant(size)) {
    query = query.or('size.is.null,size.eq.')
  } else {
    query = query.eq('size', size.trim())
  }

  const { data, error } = await query.limit(1).maybeSingle()
  if (error) throw error

  return data ? mapProduct(data as SupabaseProduct) : null
}

async function saveStock() {
  if (!restockTarget.value) {
    emit('notice', 'Select a product to add.')
    return
  }

  const name = getSelectedProductName()
  const { category, size } = getSelectedVariant()
  const qty = Number(restockQty.value)

  if (!name) {
    emit('notice', 'Enter a name for the new product.')
    return
  }

  if (restockTarget.value === LONGGANISA_PRODUCT && (!category || !size)) {
    emit('notice', 'Select a category and size for Tikboy Longganisa.')
    return
  }

  if (restockTarget.value === EMBUTIDO_PRODUCT && !size) {
    emit('notice', 'Select a size for Tikboy Embutido.')
    return
  }

  if (!Number.isInteger(qty) || qty <= 0) {
    emit('notice', 'Enter a whole quantity greater than zero.')
    return
  }

  saving.value = true

  try {
    /*
      CASE 1:
      User clicked the + button on a specific existing inventory row.
      Update that exact row by its id.
    */
    if (restockProductId.value) {
      const existing = inventory.value.find(
        (item) => item.id === restockProductId.value,
      )

      if (!existing) {
        throw new Error('The selected product could not be found.')
      }

      if (stockMode.value === 'reduce' && qty > existing.stock) {
        emit(
          'notice',
          stockMode.value === 'reduce'
            ? `Reduced ${formatProductLabel(
                existing.name,
                existing.category,
                existing.size,
              )} (-${qty}).`
            : `Restocked ${formatProductLabel(
                existing.name,
                existing.category,
                existing.size,
              )} (+${qty}).`,
        )
        return
      }

      const newStock =
        stockMode.value === 'reduce'
          ? existing.stock - qty
          : existing.stock + qty

      const { error } = await supabase
        .from('products')
        .update({ stock: newStock })
        .eq('id', existing.id)

      if (error) throw error

      emit(
        'notice',
        `Restocked ${formatProductLabel(
          existing.name,
          existing.category,
          existing.size,
        )} (+${qty}).`,
      )
    } else {
      /*
        CASE 2:
        Product was selected from the Add Stock dropdown.
        Look for an existing matching product before inserting.
      */
      const existing = await findProductInDatabase(name, category, size)

      if (existing) {
        const newStock = existing.stock + qty

        const { error } = await supabase
          .from('products')
          .update({ stock: newStock })
          .eq('id', existing.id)

        if (error) throw error

        emit(
          'notice',
          `Restocked ${formatProductLabel(
            existing.name,
            existing.category,
            existing.size,
          )} (+${qty}).`,
        )
      } else {
        /*
          CASE 3:
          No matching row exists, so create a new product.
        */
        const { error } = await supabase.from('products').insert({
          name: name.trim(),
          category: category || null,
          size: size || null,
          description: '',
          price: 0,
          stock: qty,
          sold: 0,
          image: null,
          is_bestseller: false,
        })

        if (error) throw error

        emit(
          'notice',
          `Added ${formatProductLabel(name, category, size)} with stock ${qty}.`,
        )
      }
    }

    await loadInventory()
    showAdd.value = false
    resetAddForm()
  } catch (error: unknown) {
    console.error('Save stock failed:', error)

    const message =
      error instanceof Error
        ? error.message
        : 'Something went wrong while adding stock.'

    emit('notice', message)
  } finally {
    saving.value = false
  }
}

function clearImagePreview() {
  if (imagePreviewUrl.value.startsWith('blob:')) URL.revokeObjectURL(imagePreviewUrl.value)
  imagePreviewUrl.value = ''
}

function previewSelectedImage(fileValue: File | File[] | null) {
  const file = Array.isArray(fileValue) ? fileValue[0] : fileValue
  clearImagePreview()
  imagePreviewUrl.value = file ? URL.createObjectURL(file) : editForm.value.image || ''
}

function getSelectedImageFile() {
  return Array.isArray(editForm.value.imageFile)
    ? editForm.value.imageFile[0]
    : editForm.value.imageFile
}

async function uploadProductImage(file: File, productId: string) {
  const extension = file.name.split('.').pop()?.toLowerCase() || 'jpg'
  const path = `${productId}/product.${extension}`

  const { error } = await supabase.storage.from(IMAGE_BUCKET).upload(path, file, {
    cacheControl: '3600',
    upsert: true,
    contentType: file.type,
  })

  if (error) throw error
  return `${supabase.storage.from(IMAGE_BUCKET).getPublicUrl(path).data.publicUrl}?v=${Date.now()}`
}

function getCurrentEditProduct() {
  return inventory.value.find(
    (product) => product.id === editForm.value.id,
  )
}

async function removeProductImage(item: ProductRow) {
  if (!confirm('Remove this product image?')) return

  saving.value = true

  try {
    // Find files inside this product's storage folder.
    const { data: files, error: listError } = await supabase.storage
      .from(IMAGE_BUCKET)
      .list(item.id)

    if (listError) throw listError

    const paths = (files || [])
      .filter((file) => file.name)
      .map((file) => `${item.id}/${file.name}`)

    if (paths.length) {
      const { error: removeError } = await supabase.storage
        .from(IMAGE_BUCKET)
        .remove(paths)

      if (removeError) throw removeError
    }

    const { error: updateError } = await supabase
      .from('products')
      .update({ image: null })
      .eq('id', item.id)

    if (updateError) throw updateError

    await loadInventory()
    closeEdit()
    emit('notice', 'Product image removed.')
  } catch (error: unknown) {
    console.error('Remove image failed:', error)
    emit('notice', error instanceof Error ? error.message : 'Could not remove the product image.')
  } finally {
    saving.value = false
  }
}

function openEdit(item: ProductRow) {
  clearImagePreview()
  editForm.value = {
    id: item.id,
    name: item.name,
    category: item.category,
    size: item.size,
    description: item.description,
    price: String(item.price),
    stock: item.stock,
    image: item.image,
    imageFile: null,
  }
  imagePreviewUrl.value = item.image || ''
  showEdit.value = true
}

function closeEdit() {
  clearImagePreview()
  showEdit.value = false
}

function changeEditStock(delta: number) {
  const current = Math.floor(Number(editForm.value.stock)) || 0
  editForm.value.stock = Math.max(0, current + delta)
}

function openDelete() {
  showEdit.value = false
  showDelete.value = true
}

function cancelDelete() {
  showDelete.value = false
  showEdit.value = true
}

async function confirmDelete() {
  const item = getCurrentEditProduct()

  if (!item) {
    emit('notice', 'Product not found.')
    showDelete.value = false
    return
  }

  deleting.value = true

  try {
    // Remove any uploaded images for this product first
    const { data: files } = await supabase.storage.from(IMAGE_BUCKET).list(item.id)
    const paths = (files || []).map((file) => `${item.id}/${file.name}`)

    if (paths.length) {
      await supabase.storage.from(IMAGE_BUCKET).remove(paths)
    }

    const { error } = await supabase.from('products').delete().eq('id', item.id)
    if (error) throw error

    await loadInventory()
    showDelete.value = false
    closeEdit()
    emit('notice', `Deleted ${formatProductLabel(item.name, item.category, item.size)}.`)
  } catch (error: unknown) {
    console.error('Delete product failed:', error)
    emit(
      'notice',
      (error as { message?: string })?.message ?? 'Could not delete the product.',
    )
  } finally {
    deleting.value = false
  }
}

async function saveEdit() {
  const item = inventory.value.find((entry) => entry.id === editForm.value.id)
  if (!item) {
    emit('notice', 'Product not found.')
    return
  }

  saving.value = true

  try {
    let imageUrl = editForm.value.image
    const imageFile = getSelectedImageFile()
    if (imageFile) imageUrl = await uploadProductImage(imageFile, item.id)

    const { error } = await supabase
      .from('products')
      .update({
        category: editForm.value.category.trim() || null,
        size: editForm.value.size.trim() || null,
        description: editForm.value.description,
        price: Number(editForm.value.price) || 0,
        stock: Math.max(0, Math.floor(Number(editForm.value.stock)) || 0),
        image: imageUrl,
      })
      .eq('id', item.id)

    if (error) throw error

    await loadInventory()
    closeEdit()
    emit('notice', `Updated ${item.name}.`)
  } catch (error: unknown) {
    emit('notice', (error as { message?: string })?.message ?? 'Something went wrong while saving.')
  } finally {
    saving.value = false
  }
}

onMounted(loadInventory)
</script>

<style scoped>
/* Page */
.inventory-page {
  padding: 40px 36px;
}

.out-of-stock {
  background: #ffe3e3;
  color: #d92e40;
}

/* Summary cards */
.inventory-stats {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 24px;
  margin-bottom: 36px;
}

.stat-card {
  min-height: 132px;
  padding: 28px;
  border: 1px solid #e0e5ec;
  border-radius: 20px;
  background: #fff;
  box-shadow: 0 2px 3px rgba(11, 32, 62, 0.05);
}

.stat-card p {
  margin: 0 0 10px;
  color: #355173;
  font-size: 16px;
}

.stat-card strong {
  color: #071d3c;
  font-size: 36px;
}

.stat-card .orange { color: #f04b00; }
.stat-card .red { color: #e60000; }

/* Main panel */
.inventory-panel {
  overflow: hidden;
  border: 1px solid #e0e5ec;
  border-radius: 20px;
  background: #fff;
  box-shadow: 0 2px 3px rgba(11, 32, 62, 0.05);
}

.panel-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 28px 30px;
  border-bottom: 1px solid #e1e6ec;
}

.panel-header h2 {
  margin: 0;
  color: #071d3c;
  font-size: 24px;
}

.add-stock-btn {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  min-height: 44px;
  padding: 0 17px;
  border: 0;
  border-radius: 10px;
  background: #d92e40;
  color: #fff;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
}

.add-stock-btn:hover { background: #c22636; }
.add-stock-btn.active { background: #b32231; }

/* Add stock form */
.add-panel {
  padding: 24px 30px;
  border-bottom: 1px solid #e1e6ec;
  background: #fafbfc;
}

.add-panel-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 18px;
}

.add-panel-header h3 {
  margin: 0;
  color: #071d3c;
  font-size: 19px;
}

.add-panel-header p {
  margin: 4px 0 0;
  color: #61718a;
  font-size: 14px;
}

.close-button {
  display: grid;
  place-items: center;
  width: 36px;
  height: 36px;
  border: 0;
  border-radius: 50%;
  background: #f2f4f7;
  color: #536277;
  cursor: pointer;
}

.close-button:hover {
  background: #fdebed;
  color: #d12b3d;
}

.add-form {
  display: grid;
  grid-template-columns: repeat(2, minmax(180px, 1fr)) auto;
  gap: 16px;
  align-items: center;
}

/* Red field outlines, same as the edit dialog */
:deep(.add-form .v-field__outline) {
  --v-field-border-opacity: 1;
  color: #d42e40;
}

:deep(.add-form .v-field__input),
:deep(.add-form .v-label) {
  font-weight: 600;
}

:deep(.add-form .v-label) { color: #8a8a8a; }

.save-stock-btn {
  height: 56px !important;
  padding: 0 22px !important;
  border-radius: 10px !important;
  background: #d42e40 !important;
  color: #fff !important;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 0;
  text-transform: none;
}

.save-stock-btn:hover { background: #bd2636 !important; }

/* Table */
.table-wrap { overflow-x: auto; }

table {
  width: 100%;
  min-width: 760px;
  border-collapse: collapse;
  table-layout: fixed;
}

.col-product { width: 46%; }
.col-stock,
.col-sold { width: 12%; }
.col-status { width: 16%; }
.col-actions { width: 14%; }

th {
  height: 60px;
  padding: 0 12px;
  border-bottom: 1px solid #e1e6ec;
  background: #fafbfc;
  color: #071b39;
  font-size: 16px;
  font-weight: 700;
  text-align: left;
  white-space: nowrap;
}

th:first-child,
td:first-child { padding-left: 28px; }

th:last-child,
td:last-child { padding-right: 28px; }

th.numeric,
th.actions-head { text-align: center; }

td {
  padding: 14px 12px;
  border-top: 1px solid #e8ecf1;
  color: #2f496b;
  font-size: 15px;
  vertical-align: middle;
}

.product-group-row.clickable { cursor: pointer; }
.product-group-row:hover { background: #f8fafc; }
.variant-row td { background: #fcfdff; }
.variant-row:hover td { background: #f5f8fb; }

/* Product and variant labels */
.product-summary {
  display: flex;
  align-items: center;
  gap: 10px;
}

.product-summary strong {
  display: block;
  color: #071d3c;
  font-size: 16px;
}

.product-summary small {
  display: block;
  margin-top: 2px;
  color: #7c8ba1;
  font-size: 12px;
}

.product-icon {
  display: grid;
  place-items: center;
  width: 40px;
  height: 40px;
  overflow: hidden;
  border-radius: 10px;
  background: #fde9ed;
  color: #de3043;
  flex: 0 0 40px;
}

.product-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.expand-button,
.expand-button-placeholder {
  display: grid;
  place-items: center;
  width: 24px;
  height: 24px;
  flex: 0 0 24px;
}

.expand-button {
  padding: 0;
  border: 0;
  border-radius: 6px;
  background: transparent;
  color: #536277;
  cursor: pointer;
}

.expand-button:hover { background: #e9eef5; }

.variant-name {
  display: flex;
  align-items: center;
  gap: 8px;
  padding-left: 36px;
}

.variant-branch {
  color: #a2afbf;
  font-size: 18px;
}

.variant-pill {
  display: inline-flex;
  align-items: center;
  min-height: 26px;
  padding: 3px 10px;
  border-radius: 999px;
  font-size: 13px;
  font-weight: 600;
}

.category-pill {
  background: #fde9ed;
  color: #c3293b;
}

.size-pill {
  background: #e9f1ff;
  color: #315d99;
}

/* Numbers, status, buttons */
.stock-number {
  color: #081d3d;
  font-size: 16px;
  font-weight: 700;
  text-align: center;
}

em {
  display: inline-flex;
  padding: 5px 11px;
  border-radius: 10px;
  font-size: 14px;
  font-style: normal;
  font-weight: 600;
  white-space: nowrap;
}

.low {
  background: #fff7c9;
  border: 1px solid #f8df69;
  color: #c68b00;
}

.in-stock {
  background: #d9fae7;
  border: 1px solid #a8efca;
  color: #009a48;
}

.row-actions {
  display: flex;
  justify-content: center;
  gap: 8px;
}

.edit-pill {
  min-width: 70px;
  height: 36px;
  padding: 0 20px;
  border: 0;
  border-radius: 999px;
  background: #d42e40;
  color: #fff;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
}

.edit-pill:hover { background: #bd2636; }

/* Dialogs */
.edit-dialog {
  display: flex;
  flex-direction: column;
  max-height: calc(100vh - 48px);
  overflow: hidden;
  border-radius: 20px;
}

.dialog-header {
  flex-shrink: 0;
  padding: 18px 20px;
  background: #d9323f;
  color: #fff;
  font-size: 20px;
  font-weight: 700;
  text-align: center;
}

.dialog-body {
  display: flex;
  flex: 1 1 auto;
  flex-direction: column;
  gap: 14px;
  min-height: 0;
  padding: 20px;
  overflow-y: auto;
}

.delete-body { padding-top: 14px; }

/* Red outlines on Vuetify fields */
:deep(.edit-dialog .v-field__outline) {
  --v-field-border-opacity: 1;
  color: #d42e40;
}

:deep(.edit-dialog .v-field__input),
:deep(.edit-dialog .v-label) {
  font-weight: 600;
}

:deep(.edit-dialog .v-label) { color: #8a8a8a; }

/* Image preview */
.image-preview {
  width: 100%;
  height: 160px;
  overflow: hidden;
  border: 1px solid #e0e5ec;
  border-radius: 12px;
  background: #fafbfc;
}

.image-preview img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.remove-image-link {
  align-self: flex-start;
  padding: 0;
  border: 0;
  background: none;
  color: #d42e40;
  font-size: 14px;
  font-weight: 600;
  text-decoration: underline;
  cursor: pointer;
}

/* Current stock row */
.stock-row {
  display: flex;
  align-items: center;
  gap: 12px;
}

.stock-box {
  display: flex;
  flex: 1;
  align-items: center;
  gap: 10px;
  height: 48px;
  padding: 0 14px;
  border: 1px solid #d42e40;
  border-radius: 8px;
  color: #000;
  font-weight: 700;
}

.stock-box input {
  width: 100%;
  min-width: 0;
  border: 0;
  outline: none;
  background: transparent;
  color: #000;
  font: inherit;
}

.stock-btn {
  width: 55px;
  height: 36px;
  border: 0;
  border-radius: 8px;
  background: #d42e40;
  color: #fff;
  font-size: 20px;
  font-weight: 700;
  cursor: pointer;
}

/* Buttons */
.dialog-actions {
  display: flex;
  justify-content: space-between;
  gap: 16px;
}

.red-btn {
  flex: 1;
  height: 44px;
  border: 0;
  border-radius: 8px;
  background: #d42e40;
  color: #fff;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
}

.red-btn.full-width {
  flex: none;
  width: 100%;
  height: 34px;
}

.red-btn:hover,
.stock-btn:hover { background: #bd2636; }

.red-btn:disabled,
.stock-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

@media (max-width: 960px) {
  .inventory-page { padding: 28px; }
  .inventory-stats { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .add-form { grid-template-columns: 1fr; }
}

@media (max-width: 580px) {
  .inventory-page { padding: 18px 14px; }
  .inventory-stats { grid-template-columns: 1fr; gap: 16px; }
  .panel-header,
  .add-panel { padding-left: 18px; padding-right: 18px; }
  .panel-header h2 { font-size: 21px; }
}
</style>
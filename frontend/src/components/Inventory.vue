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
        <button class="add-stock-btn" @click="openAdd">
          <v-icon icon="mdi-plus" />
          Add Stock
        </button>
      </header>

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
              <th class="numeric">Stock per dozen</th>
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
                    <v-icon icon="mdi-cube-outline" />
                  </span>

                  <span>
                    <strong>{{ group.hasVariants ? group.name : group.items[0].name }}</strong>
                    <small v-if="group.hasVariants">{{ group.items.length }} variants</small>
                    <span v-if="group.missingPhoto" class="no-photo-pill">
                      {{ group.hasVariants ? `${group.missingPhoto} of ${group.items.length} missing a photo` : 'No photo' }}
                    </span>
                  </span>
                </div>
              </td>
              <td class="stock-number">{{ group.hasVariants ? '' : group.totalStock }}</td>
              <td class="stock-number">{{ group.totalSold }}</td>
              <td>
                <em
                  v-if="!group.hasVariants"
                  :class="stockClass(group.totalStock)"
                >
                  {{ stockLabel(group.totalStock) }}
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
                    <span class="variant-label">{{ item.name }}</span>
                    <span v-if="!item.image" class="no-photo-pill">
                      No photo
                    </span>
                  </div>
                </td>
                <td class="stock-number">{{ item.stock }}</td>
                <td class="stock-number">{{ item.sold }}</td>
                <td>
                  <em :class="stockClass(item.stock)">
                    {{ stockLabel(item.stock) }}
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

    <!-- ADD STOCK SLIDE-IN PANEL -->
    <Teleport to="body">
      <v-theme-provider theme="light">
      <Transition name="panel-fade">
        <div v-if="showAdd" class="panel-overlay" @click="closeAdd" />
      </Transition>

      <Transition name="panel-slide">
        <aside v-if="showAdd" class="add-drawer" role="dialog" aria-label="Add stock">
          <header class="drawer-header">
            <div>
              <h3>Add Stock</h3>
              <p>Restock a product, or create a new one.</p>
            </div>
            <button class="drawer-close" type="button" aria-label="Close add stock panel" @click="closeAdd">
              <v-icon icon="mdi-close" />
            </button>
          </header>

          <div class="drawer-body">
            <div class="mode-switch">
              <button type="button" :class="{ active: !newMode }" :disabled="saving" @click="setMode(false)">
                Existing product
              </button>
              <button type="button" :class="{ active: newMode }" :disabled="saving" @click="setMode(true)">
                New product
              </button>
            </div>

            <div v-if="newMode" class="pick-field">
              <p class="pick-caption">Product Name</p>
              <v-text-field
                v-model="newName"
                placeholder="Example: Tikboy Tocino"
                aria-label="Product name"
                variant="outlined"
                density="comfortable"
                color="#d42e40"
                hide-details
                :disabled="saving"
              />
            </div>

            <template v-for="field in dropdownFields" :key="field.key">
              <div class="pick-field">
                <p class="pick-caption">{{ field.label }}</p>

                <v-text-field
                  v-if="isTyping(field)"
                  :model-value="typingValue(field)"
                  :placeholder="field.key === 'category' ? 'Type the new category, e.g. Garlic' : 'Type the new size, e.g. Jumbo'"
                  :aria-label="`New ${field.key}`"
                  variant="outlined"
                  density="comfortable"
                  color="#d42e40"
                  hide-details
                  autofocus
                  append-inner-icon="mdi-close"
                  :disabled="saving"
                  @update:model-value="setTyping(field, $event)"
                  @click:append-inner="choose(field.key, '')"
                />

                <v-menu
                  v-else
                  location="bottom start"
                  offset="6"
                  :model-value="openMenu === field.key"
                  @update:model-value="setMenu(field.key, $event)"
                >
                  <template #activator="{ props: menuProps }">
                    <button
                      v-bind="menuProps"
                      type="button"
                      :disabled="saving || field.disabled"
                      :class="['pick-button', { selected: field.value }]"
                    >
                      <span class="pick-value">{{ field.value || field.placeholder }}</span>
                      <v-icon :icon="openMenu === field.key ? 'mdi-chevron-up' : 'mdi-chevron-down'" size="18" />
                    </button>
                  </template>

                  <div class="pick-menu">
                    <p class="filter-label">{{ field.title }}</p>

                    <button
                      v-if="field.optional"
                      type="button"
                      :class="['filter-option', { active: !field.value }]"
                      @click="choose(field.key, '')"
                    >
                      <span>None</span>
                      <v-icon v-if="!field.value" icon="mdi-check" size="18" />
                    </button>

                    <div v-for="option in field.options" :key="option" class="option-row">
                      <button
                        type="button"
                        :class="['filter-option', { active: field.value === option, 'add-option': option === NEW_CATEGORY || option === NEW_SIZE }]"
                        @click="choose(field.key, option)"
                      >
                        <span>{{ option }}</span>
                        <v-icon v-if="field.value === option" icon="mdi-check" size="18" />
                      </button>

                      <button
                        v-if="field.key === 'category' && newMode && option !== NEW_CATEGORY"
                        type="button"
                        class="option-remove"
                        title="Remove this category"
                        :aria-label="`Remove category ${option}`"
                        @click.stop="askRemoveCategory(option)"
                      >
                        <v-icon icon="mdi-trash-can-outline" size="18" />
                      </button>
                    </div>
                  </div>
                </v-menu>
              </div>
            </template>

            <div class="pick-field">
              <p class="pick-caption">{{ priceNeeded ? 'Description' : 'Description - only for new items' }}</p>
              <v-textarea
                v-model="newDescription"
                :placeholder="priceNeeded ? 'Describe the product' : 'Not needed'"
                aria-label="Description"
                variant="outlined"
                color="#d42e40"
                rows="3"
                hide-details
                :disabled="saving || !priceNeeded"
              />
            </div>

            <div class="pick-field">
              <p class="pick-caption">{{ priceNeeded ? 'Add Photo' : 'Photo - only for new items' }}</p>
              <v-file-input
                v-model="addImageFile"
                :placeholder="priceNeeded ? 'Choose an image' : 'Not needed'"
                aria-label="Product photo"
                accept="image/png,image/jpeg,image/webp"
                prepend-icon=""
                variant="outlined"
                density="comfortable"
                color="#d42e40"
                hide-details
                :disabled="saving || !priceNeeded"
                @update:model-value="previewAddImage"
              />
            </div>

            <div v-if="addImagePreview && priceNeeded" class="image-preview">
              <img :src="addImagePreview" alt="Selected product photo preview" />
            </div>

            <div class="pick-field">
              <p class="pick-caption">{{ priceNeeded ? 'Price (₱)' : 'Price (₱) - only for new items' }}</p>
              <v-text-field
                v-model="newPrice"
                :placeholder="priceNeeded ? '0.00' : 'Not needed'"
                aria-label="Price"
                type="number"
                min="0"
                step="0.01"
                variant="outlined"
                density="comfortable"
                color="#d42e40"
                hide-details
                :disabled="saving || !priceNeeded"
              />
            </div>

            <div class="pick-field">
              <p class="pick-caption">{{ willCreate ? 'Starting Quantity' : 'Quantity to Add' }}</p>
              <v-text-field
                v-model="restockQty"
                aria-label="Quantity"
                type="number"
                min="1"
                variant="outlined"
                density="comfortable"
                color="#d42e40"
                hide-details
                :disabled="saving"
              />
            </div>

            <p v-if="panelNote" class="drawer-note">{{ panelNote }}</p>
          </div>

          <footer class="drawer-footer">
            <button class="cancel-btn" type="button" :disabled="saving" @click="closeAdd">Cancel</button>
            <v-btn class="save-stock-btn" variant="flat" :loading="saving" @click="saveStock">
              <v-icon icon="mdi-content-save" start />
              {{ willCreate ? (targetGroup ? 'Add Variant' : 'Create Product') : 'Add Stock' }}
            </v-btn>
          </footer>
        </aside>
      </Transition>
      </v-theme-provider>
    </Teleport>

    <!-- REMOVE CATEGORY CONFIRMATION -->
    <v-dialog v-model="showRemoveCategory" max-width="440" :persistent="removing">
      <v-card class="edit-dialog" theme="light">
        <div class="dialog-header">Remove category: {{ categoryToRemove }}?</div>

        <div class="dialog-body delete-body">
          <p class="remove-text">
            {{ removeAffected.length }}
            {{ removeAffected.length === 1 ? 'product uses' : 'products use' }}
            this category. Their category will be cleared. No products are deleted.
          </p>
          <p class="remove-text">
            Past orders still list these products with the old category, so their Sold count may stop matching.
          </p>

          <div class="dialog-actions">
            <button class="red-btn" type="button" :disabled="removing" @click="confirmRemoveCategory">
              {{ removing ? 'Removing...' : 'Yes, remove' }}
            </button>
            <button class="red-btn" type="button" :disabled="removing" @click="showRemoveCategory = false">
              No
            </button>
          </div>
        </div>
      </v-card>
    </v-dialog>

    <!-- EDIT PRODUCT SLIDE-IN PANEL -->
    <Teleport to="body">
      <v-theme-provider theme="light">
        <Transition name="panel-fade">
          <div v-if="showEdit" class="panel-overlay" @click="cancelEdit" />
        </Transition>

        <Transition name="panel-slide">
          <aside v-if="showEdit" class="add-drawer" role="dialog" aria-label="Edit product">
            <header class="drawer-header">
              <div>
                <h3>Edit Product</h3>
                <p>{{ editLabel }}</p>
              </div>
              <button class="drawer-close" type="button" aria-label="Close edit panel" @click="cancelEdit">
                <v-icon icon="mdi-close" />
              </button>
            </header>

            <div class="drawer-body">
              <div v-if="!editForm.image" class="pick-field">
                <p class="pick-caption">Product Image</p>
                <p v-if="!imagePreviewUrl" class="photo-warning">
                  <v-icon icon="mdi-image-off-outline" size="18" />
                  This product has no photo yet. Add one below.
                </p>
                <v-file-input
                  v-model="editForm.imageFile"
                  placeholder="Choose an image"
                  aria-label="Product image"
                  accept="image/png,image/jpeg,image/webp"
                  prepend-icon=""
                  variant="outlined"
                  density="comfortable"
                  color="#d42e40"
                  hide-details
                  :disabled="saving"
                  @update:model-value="previewSelectedImage"
                />
              </div>

              <div v-if="imagePreviewUrl" class="image-preview">
                <img
                  v-if="!failedImages.includes(imagePreviewUrl)"
                  :src="imagePreviewUrl"
                  alt="Selected product preview"
                  @error="markImageFailed(imagePreviewUrl)"
                />
                <p v-else class="image-error">
                  This picture could not be loaded. If it was already saved, the storage bucket may not be public.
                </p>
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

              <div class="pick-field">
                <p class="pick-caption">Category</p>
                <v-text-field
                  v-model="editForm.category"
                  placeholder="Category"
                  aria-label="Category"
                  variant="outlined"
                  density="comfortable"
                  color="#d42e40"
                  hide-details
                  :disabled="saving"
                />
              </div>

              <div class="pick-field">
                <p class="pick-caption">Size</p>
                <v-text-field
                  v-model="editForm.size"
                  placeholder="Size"
                  aria-label="Size"
                  variant="outlined"
                  density="comfortable"
                  color="#d42e40"
                  hide-details
                  :disabled="saving"
                />
              </div>

              <div class="pick-field">
                <p class="pick-caption">Description</p>
                <v-textarea
                  v-model="editForm.description"
                  placeholder="Description"
                  aria-label="Description"
                  variant="outlined"
                  color="#d42e40"
                  rows="4"
                  hide-details
                  :disabled="saving"
                />
              </div>

              <div class="pick-field">
                <p class="pick-caption">Price (₱)</p>
                <v-text-field
                  v-model="editForm.price"
                  placeholder="0.00"
                  aria-label="Price"
                  type="number"
                  step="0.01"
                  min="0"
                  variant="outlined"
                  density="comfortable"
                  color="#d42e40"
                  hide-details
                  :disabled="saving"
                />
              </div>

              <div class="pick-field">
                <p class="pick-caption">Current Stock</p>
                <div class="stock-row">
                  <div class="stock-box">
                    <input
                      v-model.number="editForm.stock"
                      type="number"
                      min="0"
                      aria-label="Current stock"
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
              </div>

              <button class="danger-btn" type="button" :disabled="saving" @click="openDelete">
                <v-icon icon="mdi-trash-can-outline" size="18" />
                Delete Product
              </button>
            </div>

            <footer class="drawer-footer">
              <button class="cancel-btn" type="button" :disabled="saving" @click="cancelEdit">Cancel</button>
              <v-btn class="save-stock-btn" variant="flat" :loading="saving" @click="saveEdit">
                <v-icon icon="mdi-content-save" start />
                Save Changes
              </v-btn>
            </footer>
          </aside>
        </Transition>
      </v-theme-provider>
    </Teleport>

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
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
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

const emit = defineEmits<{ notice: [message: string]; changed: [] }>()
const lowStockLevel = ref(30)
const IMAGE_BUCKET = 'product-images'
const NEW_CATEGORY = '+ Add new category'
const NEW_SIZE = '+ Add new size'

const inventory = ref<ProductRow[]>([])
const expandedProductGroups = ref<string[]>([])
const loading = ref(false)
const saving = ref(false)
const showAdd = ref(false)
const showEdit = ref(false)
const showDelete = ref(false)
const deleting = ref(false)
const newMode = ref(false)
const productChoice = ref<string | null>(null)
const newName = ref('')
const categoryChoice = ref<string | null>(null)
const newCategoryText = ref('')
const sizeChoice = ref<string | null>(null)
const newSizeText = ref('')
const newPrice = ref('')
const newDescription = ref('')
const restockQty = ref('1')
const openMenu = ref<string | null>(null)
const showRemoveCategory = ref(false)
const removing = ref(false)
const categoryToRemove = ref('')
const imagePreviewUrl = ref('')
const failedImages = ref<string[]>([])
const addImageFile = ref<File | File[] | null>(null)
const addImagePreview = ref('')
const MAX_IMAGE_MB = 5

function markImageFailed(url: string) {
  if (url && !failedImages.value.includes(url)) failedImages.value = [...failedImages.value, url]
  console.warn('Product image failed to load:', url)
}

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
    missingPhoto: items.filter((item) => !item.image).length,
    totalStock: items.reduce((sum, item) => sum + item.stock, 0),
    totalSold: items.reduce((sum, item) => sum + item.sold, 0),
    hasLowStock: items.some((item) => item.stock < lowStockLevel.value),
  }))
})

const stats = computed(() => {
  const totalProducts = inventory.value.length
  const lowStock = inventory.value.filter((item) => item.stock > 0 && item.stock < lowStockLevel.value).length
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

type DropdownField = {
  key: 'product' | 'category' | 'size'
  label: string
  title: string
  placeholder: string
  value: string
  options: string[]
  optional: boolean
  disabled: boolean
}

const productNames = computed(() => groupedInventory.value.map((group) => group.name))
const productName = computed(() => (newMode.value ? newName.value.trim() : productChoice.value || ''))
const hasProduct = computed(() => Boolean(productName.value))

// The existing product group this form is working with (a typed name that matches one joins it)
const targetGroup = computed(() => {
  const key = normalizeText(productName.value)
  if (!key) return null

  return (
    groupedInventory.value.find(
      (group) => normalizeText(group.name) === key || group.items.some((item) => normalizeText(item.name) === key),
    ) || null
  )
})

function distinct(values: string[]) {
  return [...new Set(values.map((value) => value.trim()).filter(Boolean))].sort((a, b) => a.localeCompare(b))
}

const categoryList = computed(() =>
  distinct((targetGroup.value ? targetGroup.value.items : inventory.value).map((item) => item.category)),
)
const categoryOptions = computed(() => [...categoryList.value, NEW_CATEGORY])

const selectedCategory = computed(() =>
  categoryChoice.value === NEW_CATEGORY ? newCategoryText.value.trim() : categoryChoice.value || '',
)

const sizeList = computed(() => {
  const source = targetGroup.value ? targetGroup.value.items : inventory.value
  const category = normalizeText(selectedCategory.value)
  const scoped =
    targetGroup.value && category && categoryChoice.value !== NEW_CATEGORY
      ? source.filter((item) => normalizeText(item.category) === category)
      : source

  return distinct(scoped.map((item) => item.size))
})
const sizeOptions = computed(() => [...sizeList.value, NEW_SIZE])

const selectedSize = computed(() =>
  sizeChoice.value === NEW_SIZE ? newSizeText.value.trim() : sizeChoice.value || '',
)

// Existing products that already have categories / sizes must say which one to restock
const categoryRequired = computed(() => Boolean(targetGroup.value) && categoryList.value.length > 0)
const sizeRequired = computed(
  () => Boolean(targetGroup.value) && distinct(targetGroup.value!.items.map((item) => item.size)).length > 0,
)

// The exact row being restocked, if this product / category / size already exists
const targetRow = computed(() => {
  const group = targetGroup.value
  if (!group) return null

  return (
    group.items.find(
      (item) =>
        normalizeText(item.category) === normalizeText(selectedCategory.value) &&
        normalizeText(item.size) === normalizeText(selectedSize.value),
    ) || null
  )
})

const willCreate = computed(() => hasProduct.value && !targetRow.value)

// The price box is always shown, but only used when a new item is created
const priceNeeded = computed(() => newMode.value || willCreate.value)

const dropdownFields = computed<DropdownField[]>(() => {
  const fields: DropdownField[] = []

  if (!newMode.value) {
    fields.push({
      key: 'product',
      label: 'Product',
      title: 'Product',
      placeholder: 'Select a product',
      value: productChoice.value || '',
      options: productNames.value,
      optional: false,
      disabled: false,
    })
  }

  // Shown right away; in "Existing product" they unlock once a product is picked
  const locked = !hasProduct.value && !newMode.value

  fields.push(
    {
      key: 'category',
      label: categoryRequired.value ? 'Category' : 'Category (optional)',
      title: 'Category',
      placeholder: locked ? 'Select a product first' : 'Select a category',
      value: categoryChoice.value || '',
      options: categoryOptions.value,
      optional: !categoryRequired.value,
      disabled: locked,
    },
    {
      key: 'size',
      label: sizeRequired.value ? 'Size' : 'Size (optional)',
      title: 'Size',
      placeholder: locked ? 'Select a product first' : 'Select a size',
      value: sizeChoice.value || '',
      options: sizeOptions.value,
      optional: !sizeRequired.value,
      disabled: locked,
    },
  )

  return fields
})

// "Add new category / size": the dropdown turns into a box you type in
function isTyping(field: DropdownField) {
  return (
    (field.key === 'category' && categoryChoice.value === NEW_CATEGORY) ||
    (field.key === 'size' && sizeChoice.value === NEW_SIZE)
  )
}

function typingValue(field: DropdownField) {
  return field.key === 'category' ? newCategoryText.value : newSizeText.value
}

function setTyping(field: DropdownField, value: string | null) {
  if (field.key === 'category') newCategoryText.value = value || ''
  else newSizeText.value = value || ''
}

function setMenu(key: string, open: boolean) {
  if (open) openMenu.value = key
  else if (openMenu.value === key) openMenu.value = null
}

function choose(key: DropdownField['key'], value: string) {
  openMenu.value = null

  if (key === 'product') {
    productChoice.value = value || null
    onProductChange()
  } else if (key === 'category') {
    categoryChoice.value = value || null
    onCategoryChange()
  } else {
    sizeChoice.value = value || null
  }
}

const panelNote = computed(() => {
  if (!hasProduct.value) return ''

  if (targetRow.value) {
    const row = targetRow.value
    const label = formatProductLabel(row.name, row.category, row.size)
    const qty = Number(restockQty.value)

    return Number.isInteger(qty) && qty > 0
      ? `${label}: ${row.stock} → ${row.stock + qty}`
      : `${label}: current stock ${row.stock}`
  }

  return targetGroup.value
    ? `This variant does not exist yet. It will be added to ${targetGroup.value.name}.`
    : 'A new product will be created.'
})

// 0 or less = No Stock, below the low-stock level = Low Stock, otherwise In Stock
function stockClass(stock: number) {
  return stock <= 0 ? 'no-stock' : stock < lowStockLevel.value ? 'low' : 'in-stock'
}

function stockLabel(stock: number) {
  return stock <= 0 ? 'No Stock' : stock < lowStockLevel.value ? 'Low Stock' : 'In Stock'
}

function normalizeText(value: string | null | undefined) {
  return (value || '').trim().replace(/\s+/g, ' ').toLowerCase()
}

function isProductGroupOpen(key: string) {
  return expandedProductGroups.value.includes(key)
}

function toggleProductGroup(key: string) {
  expandedProductGroups.value = isProductGroupOpen(key)
    ? expandedProductGroups.value.filter((group) => group !== key)
    : [...expandedProductGroups.value, key]
}

function clearAddImage() {
  if (addImagePreview.value.startsWith('blob:')) URL.revokeObjectURL(addImagePreview.value)
  addImagePreview.value = ''
  addImageFile.value = null
}

function getAddImageFile() {
  return Array.isArray(addImageFile.value) ? addImageFile.value[0] : addImageFile.value
}

function previewAddImage(fileValue: File | File[] | null) {
  const file = Array.isArray(fileValue) ? fileValue[0] : fileValue
  if (addImagePreview.value.startsWith('blob:')) URL.revokeObjectURL(addImagePreview.value)
  addImagePreview.value = ''

  if (!file) return

  if (!file.type.startsWith('image/') || file.size > MAX_IMAGE_MB * 1024 * 1024) {
    emit('notice', `Choose a PNG, JPG or WEBP picture under ${MAX_IMAGE_MB} MB.`)
    addImageFile.value = null
    return
  }

  addImagePreview.value = URL.createObjectURL(file)
}

function resetAddForm() {
  clearAddImage()
  openMenu.value = null
  newMode.value = false
  productChoice.value = null
  newName.value = ''
  categoryChoice.value = null
  newCategoryText.value = ''
  sizeChoice.value = null
  newSizeText.value = ''
  newPrice.value = ''
  newDescription.value = ''
  restockQty.value = '1'
}

function openAdd() {
  resetAddForm()
  showAdd.value = true
}

function closeAdd() {
  if (saving.value) return
  clearAddImage()
  showAdd.value = false
}

function onKeydown(event: KeyboardEvent) {
  if (event.key !== 'Escape') return
  if (showAdd.value) closeAdd()
  else if (showEdit.value) cancelEdit()
}

function setMode(isNew: boolean) {
  newMode.value = isNew
  productChoice.value = null
  newName.value = ''
  onProductChange()
}

function onProductChange() {
  categoryChoice.value = null
  newCategoryText.value = ''
  sizeChoice.value = null
  newSizeText.value = ''
}

function onCategoryChange() {
  sizeChoice.value = null
  newSizeText.value = ''
}

// The full name saved in the database and shown in the app, e.g. "Tikboy Longganisa: Regular - Big"
function buildName(base: string, category: string, size: string) {
  const variant = [category, size].map((part) => part.trim()).filter(Boolean).join(' - ')
  return variant ? `${base}: ${variant}` : base
}

function formatProductLabel(name: string, category: string, size: string) {
  const variant = [category, size].map((part) => part.trim()).filter(Boolean).join(' - ')
  return !variant || name.endsWith(`: ${variant}`) ? name : buildName(name, category, size)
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
// (older orders use the product's base name; newer ones use the full name with category and size)
function orderLabel(item: ProductRow) {
  const variant = [item.category, item.size].map((part) => part.trim()).filter(Boolean).join(', ')
  return normalizeText(variant ? `${item.product_type} [${variant}]` : item.product_type)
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
  const exact = products.find(
    (product) => orderLabel(product) === line.key || normalizeText(product.name) === line.key,
  )
  if (exact) return exact

  const byId = line.productId && products.find((product) => product.id === line.productId)
  if (byId) return byId

  // "Tikboy Longganisa: Regular - Big [Regular, Big]" -> the full name without the bracket part
  const byFullName = products.find((product) => normalizeText(product.name) === line.base)
  if (byFullName) return byFullName

  const sameName = products.filter(
    (product) => normalizeText(product.name) === line.base || normalizeText(product.product_type) === line.base,
  )
  if (sameName.length === 1) return sameName[0]

  // Product without a variant, but the order line carries one (e.g. "[Small]")
  const noVariant = sameName.find((product) => !product.category && !product.size)
  return noVariant || null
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

// quiet = refresh in the background (no loading bar), used when stock or orders change live
async function loadInventory(quiet = false) {
  if (!quiet) loading.value = true
  await loadLowStockLevel()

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
    emit('changed')
  } catch (error: unknown) {
    emit('notice', error instanceof Error ? error.message : 'Could not load inventory.')
  } finally {
    if (!quiet) loading.value = false
  }
}

// Adds to the stock saved in the database (not the number on screen), and only
// saves if nobody changed it in the meantime, so orders or other admins aren't overwritten.
async function addStockSafely(id: string, qty: number) {
  for (let attempt = 0; attempt < 3; attempt++) {
    const { data: current, error: readError } = await supabase
      .from('products')
      .select('stock')
      .eq('id', id)
      .single()

    if (readError) throw readError

    const before = current.stock === null ? null : Number(current.stock) || 0
    const after = (before ?? 0) + qty

    let query = supabase.from('products').update({ stock: after }).eq('id', id)
    query = before === null ? query.is('stock', null) : query.eq('stock', before)

    const { data: updated, error } = await query.select('id')
    if (error) throw error
    if (updated && updated.length) return after
  }

  throw new Error('Could not update the stock. Check the update permission (policy) on the products table, or try again.')
}

async function restockRow(row: ProductRow, qty: number) {
  const newStock = await addStockSafely(row.id, qty)
  return `Restocked ${formatProductLabel(row.name, row.category, row.size)} (+${qty}). Stock is now ${newStock}.`
}

async function createVariant(qty: number) {
  const group = targetGroup.value
  const base = group ? group.name : productName.value
  const category = selectedCategory.value
  const size = selectedSize.value
  const name = buildName(base, category, size)
  const price = Number(newPrice.value)

  const { data, error } = await supabase
    .from('products')
    .insert({
      name,
      product_type: base,
      category: category || null,
      size: size || null,
      description: newDescription.value.trim() || group?.items[0].description || '',
      price,
      stock: qty,
      sold: 0,
      image: null,
      is_bestseller: false,
    })
    .select('id')

  if (error) throw error
  if (!data || !data.length) {
    throw new Error('The product was not created. Check the insert permission (policy) on the products table.')
  }

  let photoNote = ''
  const photo = getAddImageFile()

  if (photo) {
    try {
      const newId = String((data[0] as { id: string }).id)
      const imageUrl = await uploadProductImage(photo, newId)
      const { data: updated, error: imageError } = await supabase
        .from('products')
        .update({ image: imageUrl })
        .eq('id', newId)
        .select('id')

      if (imageError) throw imageError
      if (!updated || !updated.length) throw new Error('not allowed')
    } catch (photoError: unknown) {
      console.error('Photo upload failed:', photoError)
      photoNote = ' The photo could not be uploaded; add it from Edit.'
    }
  }

  return `Added ${name} at ₱${price.toFixed(2)} with stock ${qty}.${photoNote}`
}

async function saveStock() {
  if (!hasProduct.value) {
    emit('notice', newMode.value ? 'Enter a name for the new product.' : 'Select a product first.')
    return
  }

  if (categoryChoice.value === NEW_CATEGORY && !selectedCategory.value) {
    emit('notice', 'Enter the name of the new category.')
    return
  }

  if (categoryRequired.value && !selectedCategory.value) {
    emit('notice', 'Select a category.')
    return
  }

  if (sizeChoice.value === NEW_SIZE && !selectedSize.value) {
    emit('notice', 'Enter the new size.')
    return
  }

  if (sizeRequired.value && !selectedSize.value) {
    emit('notice', 'Select a size.')
    return
  }

  const qty = Number(restockQty.value)

  if (!Number.isInteger(qty) || qty <= 0) {
    emit('notice', 'Enter a whole quantity greater than zero.')
    return
  }

  if (willCreate.value) {
    const price = Number(newPrice.value)

    if (!Number.isFinite(price) || price <= 0) {
      emit('notice', 'Enter a price greater than zero for the new item.')
      return
    }
  }

  if (qty > 1000 && !confirm(`Add ${qty.toLocaleString()} units? That is a large amount.`)) return

  saving.value = true

  try {
    const message = targetRow.value ? await restockRow(targetRow.value, qty) : await createVariant(qty)

    await loadInventory()
    showAdd.value = false
    resetAddForm()
    emit('notice', message)
  } catch (error: unknown) {
    console.error('Save stock failed:', error)
    emit('notice', (error as { message?: string })?.message ?? 'Something went wrong while adding stock.')
  } finally {
    saving.value = false
  }
}

const removeAffected = computed(() =>
  inventory.value.filter((item) => normalizeText(item.category) === normalizeText(categoryToRemove.value)),
)

function askRemoveCategory(name: string) {
  openMenu.value = null
  categoryToRemove.value = name
  showRemoveCategory.value = true
}

// Clears the category from every product that uses it (the products themselves are kept)
async function confirmRemoveCategory() {
  const rows = removeAffected.value

  if (!rows.length) {
    showRemoveCategory.value = false
    return
  }

  // Without the category two rows could end up identical, so stop if that would happen
  const variantKey = (item: ProductRow, category: string) =>
    `${normalizeText(item.product_type)}|${normalizeText(category)}|${normalizeText(item.size)}`

  const taken = new Set(
    inventory.value.filter((item) => !rows.includes(item)).map((item) => variantKey(item, item.category)),
  )

  for (const item of rows) {
    const key = variantKey(item, '')

    if (taken.has(key)) {
      emit(
        'notice',
        `Can't remove "${categoryToRemove.value}": ${buildName(item.product_type, '', item.size)} already exists without a category. Edit those products first.`,
      )
      return
    }

    taken.add(key)
  }

  removing.value = true

  try {
    const ids = rows.map((item) => item.id)

    // Each product also gets its new full name (without the category)
    for (const item of rows) {
      const { data, error } = await supabase
        .from('products')
        .update({ category: null, name: buildName(item.product_type, '', item.size), product_type: item.product_type })
        .eq('id', item.id)
        .select('id')

      if (error) throw error

      if (!data || !data.length) {
        throw new Error('Could not remove the category from all products. Check the update permission (policy) on the products table.')
      }
    }

    const removedName = categoryToRemove.value

    if (normalizeText(categoryChoice.value) === normalizeText(removedName)) {
      categoryChoice.value = null
      onCategoryChange()
    }

    await loadInventory()
    showRemoveCategory.value = false
    emit('notice', `Removed the category "${removedName}" from ${ids.length} ${ids.length === 1 ? 'product' : 'products'}.`)
  } catch (error: unknown) {
    console.error('Remove category failed:', error)
    emit('notice', (error as { message?: string })?.message ?? 'Could not remove the category.')
  } finally {
    removing.value = false
  }
}

function clearImagePreview() {
  if (imagePreviewUrl.value.startsWith('blob:')) URL.revokeObjectURL(imagePreviewUrl.value)
  imagePreviewUrl.value = ''
}

function previewSelectedImage(fileValue: File | File[] | null) {
  const file = Array.isArray(fileValue) ? fileValue[0] : fileValue
  clearImagePreview()

  if (file && (!file.type.startsWith('image/') || file.size > MAX_IMAGE_MB * 1024 * 1024)) {
    emit('notice', `Choose a PNG, JPG or WEBP picture under ${MAX_IMAGE_MB} MB.`)
    editForm.value.imageFile = null
    imagePreviewUrl.value = editForm.value.image || ''
    return
  }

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

function cancelEdit() {
  if (!saving.value) closeEdit()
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

    const { data: saved, error } = await supabase
      .from('products')
      .update({
        name: buildName(item.product_type, editForm.value.category, editForm.value.size),
        product_type: item.product_type,
        category: editForm.value.category.trim() || null,
        size: editForm.value.size.trim() || null,
        description: editForm.value.description,
        price: Number(editForm.value.price) || 0,
        stock: Math.max(0, Math.floor(Number(editForm.value.stock)) || 0),
        image: imageUrl,
      })
      .eq('id', item.id)
      .select('id')

    if (error) throw error
    if (!saved || !saved.length) {
      throw new Error('The changes were not saved. Check the update permission (policy) on the products table.')
    }

    await loadInventory()
    closeEdit()
    emit('notice', `Updated ${buildName(item.product_type, editForm.value.category, editForm.value.size)}.`)
  } catch (error: unknown) {
    emit('notice', (error as { message?: string })?.message ?? 'Something went wrong while saving.')
  } finally {
    saving.value = false
  }
}

// Stock and Sold update by themselves when a customer orders or an order is cancelled
let liveChannel: ReturnType<typeof supabase.channel> | null = null
let reloadTimer: ReturnType<typeof setTimeout> | undefined

function scheduleReload() {
  clearTimeout(reloadTimer)
  reloadTimer = setTimeout(() => loadInventory(true), 500)
}

onMounted(() => {
  loadInventory()
  window.addEventListener('keydown', onKeydown)

  liveChannel = supabase
    .channel('inventory-live')
    .on('postgres_changes', { event: '*', schema: 'public', table: 'products' }, scheduleReload)
    .on('postgres_changes', { event: '*', schema: 'public', table: 'orders' }, scheduleReload)
    .subscribe()
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeydown)
  clearTimeout(reloadTimer)
  if (liveChannel) supabase.removeChannel(liveChannel)
})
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

/* Add stock slide-in panel */
.panel-overlay {
  position: fixed;
  inset: 0;
  z-index: 1400;
  background: rgba(7, 29, 60, 0.35);
}

.add-drawer {
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  z-index: 1500;
  display: flex;
  flex-direction: column;
  width: min(460px, 100vw);
  background: #fff;
  box-shadow: -12px 0 32px rgba(11, 32, 62, 0.18);
}

.drawer-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
  padding: 22px 24px;
  background: #d9323f;
  color: #fff;
}

.drawer-header h3 {
  margin: 0;
  font-size: 22px;
}

.drawer-header p {
  margin: 4px 0 0;
  color: rgba(255, 255, 255, 0.88);
  font-size: 14px;
}

.drawer-close {
  display: grid;
  flex: 0 0 36px;
  place-items: center;
  width: 36px;
  height: 36px;
  border: 0;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.18);
  color: #fff;
  cursor: pointer;
}

.drawer-close:hover { background: rgba(255, 255, 255, 0.3); }

.drawer-body {
  display: flex;
  flex: 1;
  flex-direction: column;
  gap: 16px;
  padding: 24px;
  overflow-y: auto;
}

.mode-switch {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4px;
  padding: 4px;
  border: 1px solid #dfe5ec;
  border-radius: 12px;
  background: #f6f8fa;
}

.mode-switch button {
  height: 40px;
  border: 0;
  border-radius: 9px;
  background: transparent;
  color: #355173;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
}

.mode-switch button.active {
  background: #d42e40;
  color: #fff;
}

.drawer-note {
  margin: 0;
  padding: 12px 14px;
  border: 1px solid #f4c3c9;
  border-radius: 12px;
  background: #fff5f6;
  color: #071d3c;
  font-size: 14px;
  font-weight: 600;
}

.drawer-footer {
  display: flex;
  gap: 12px;
  padding: 18px 24px;
  border-top: 1px solid #e1e6ec;
  background: #fafbfc;
}

.cancel-btn {
  flex: 1;
  height: 48px;
  border: 1px solid #d0d9e4;
  border-radius: 10px;
  background: #fff;
  color: #0a1830;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
}

.cancel-btn:hover { background: #f2f4f7; }

.panel-slide-enter-active,
.panel-slide-leave-active { transition: transform 0.28s ease; }

.panel-slide-enter-from,
.panel-slide-leave-to { transform: translateX(100%); }

.panel-fade-enter-active,
.panel-fade-leave-active { transition: opacity 0.28s ease; }

.panel-fade-enter-from,
.panel-fade-leave-to { opacity: 0; }

/* Fields */
.pick-field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.pick-caption {
  margin: 0;
  color: #62738d;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.pick-button {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  width: 100%;
  height: 48px;
  padding: 0 14px;
  border: 1px solid #d0d9e4;
  border-radius: 10px;
  background: #fff;
  color: #8a96a8;
  font: inherit;
  font-size: 15px;
  font-weight: 600;
  text-align: left;
  cursor: pointer;
}

.pick-button:hover { background: #f8fafc; }

.pick-button.selected {
  border-color: #d42e40;
  color: #0a1830;
}

.pick-button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.pick-value {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

/* Dropdown list, same look as the Orders filter */
.pick-menu {
  min-width: 260px;
  max-height: 300px;
  padding: 14px;
  overflow-y: auto;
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

.filter-option {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  width: 100%;
  min-height: 40px;
  padding: 0 12px;
  border: 0;
  border-radius: 8px;
  background: transparent;
  color: #0a1830;
  font: inherit;
  font-size: 15px;
  font-weight: 600;
  text-align: left;
  cursor: pointer;
}

.filter-option:hover { background: #f2f4f7; }

.filter-option.active {
  background: #fff5f6;
  color: #d42e40;
}

.filter-option.add-option { color: #d42e40; }

.option-row {
  display: flex;
  align-items: center;
  gap: 4px;
}

.option-row .filter-option { flex: 1; }

.option-remove {
  display: grid;
  flex: 0 0 36px;
  place-items: center;
  width: 36px;
  height: 36px;
  border: 0;
  border-radius: 8px;
  background: transparent;
  color: #d42e40;
  cursor: pointer;
}

.option-remove:hover { background: #fff5f6; }

.remove-text {
  margin: 0;
  color: #2f496b;
  font-size: 15px;
  line-height: 1.5;
}

/* Text boxes */
.add-drawer :deep(.v-field) {
  border-radius: 10px;
  background: #fff;
  color: #0a1830;
}

.add-drawer :deep(.v-field__outline) {
  --v-field-border-opacity: 1;
  color: #d0d9e4;
}

.add-drawer :deep(.v-field--focused .v-field__outline) { color: #d42e40; }

.add-drawer :deep(.v-field__input) {
  min-height: 46px;
  padding-top: 0;
  padding-bottom: 0;
  color: #0a1830;
  font-size: 15px;
  font-weight: 600;
}

.add-drawer :deep(.v-textarea .v-field__input) {
  align-items: flex-start;
  min-height: 120px;
  padding: 12px 14px;
}

.add-drawer :deep(.v-textarea textarea) {
  margin: 0;
  color: #0a1830;
  font-size: 15px;
  font-weight: 600;
  line-height: 1.5;
  opacity: 1;
}

.add-drawer :deep(.v-field__input textarea::placeholder),
.add-drawer :deep(.v-field__input input::placeholder) {
  color: #8a96a8;
  opacity: 1;
}

.save-stock-btn {
  flex: 1.4;
  height: 48px !important;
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

.no-stock {
  background: #ffe3e3;
  border: 1px solid #f5b5bd;
  color: #d92e40;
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

/* Missing photo notices */
.no-photo-pill {
  display: inline-flex;
  align-items: center;
  align-self: flex-start;
  gap: 5px;
  margin-top: 4px;
  padding: 2px 9px;
  border: 1px solid #f8df69;
  border-radius: 999px;
  background: #fff7c9;
  color: #a86f00;
  font-size: 12px;
  font-weight: 700;
  white-space: nowrap;
}

.variant-name .no-photo-pill { margin-top: 0; }

.photo-warning {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0 0 4px;
  padding: 10px 12px;
  border: 1px solid #f8df69;
  border-radius: 10px;
  background: #fff9d9;
  color: #8a5d00;
  font-size: 14px;
  font-weight: 600;
}

/* Image preview */
.image-preview {
  flex: 0 0 auto;
  width: 100%;
  height: 160px;
  min-height: 160px;
  overflow: hidden;
  border: 1px solid #e0e5ec;
  border-radius: 12px;
  background: #fafbfc;
}

.image-error {
  display: grid;
  height: 100%;
  margin: 0;
  padding: 16px;
  place-items: center;
  color: #d42e40;
  font-size: 14px;
  font-weight: 600;
  text-align: center;
}

.variant-thumb {
  flex: 0 0 28px;
  width: 28px;
  height: 28px;
  border-radius: 6px;
  object-fit: cover;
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
  border: 1px solid #d0d9e4;
  border-radius: 8px;
  color: #000;
  font-weight: 700;
}

.stock-box:focus-within { border-color: #d42e40; }

.danger-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: 100%;
  height: 46px;
  margin-top: 4px;
  border: 1px solid #d42e40;
  border-radius: 10px;
  background: #fff;
  color: #d42e40;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
}

.danger-btn:hover { background: #fff5f6; }

.danger-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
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
}

@media (max-width: 580px) {
  .inventory-page { padding: 18px 14px; }
  .inventory-stats { grid-template-columns: 1fr; gap: 16px; }
  .panel-header { padding-left: 18px; padding-right: 18px; }
  .panel-header h2 { font-size: 21px; }
}
.variant-label { color: #071d3c; font-size: 15px; font-weight: 600; }
</style>
<template>
  <div class="container">
    <div class="header">
      <h1>MEVN CRUD — Simple Frontend</h1>
      <div class="small">Vite + Vue 3</div>
    </div>

    <ItemForm @saved="fetchItems" />

    <div v-if="loading" class="small">Loading…</div>
    <div v-if="error" class="small" style="color:#b00020">{{ error }}</div>

    <ItemList
      :items="items"
      @deleted="fetchItems"
      @updated="fetchItems"
    />

    <div v-if="items.length === 0 && !loading" class="small">No items yet — add one above.</div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import ItemForm from './components/ItemForm.vue'
import ItemList from './components/ItemList.vue'

const items = ref([])
const loading = ref(false)
const error = ref('')
const API = import.meta.env.VITE_API || 'http://localhost:4000/api'

async function fetchItems() {
  loading.value = true
  error.value = ''
  try {
    const res = await fetch(`${API}/items`)
    if (!res.ok) throw new Error('Failed to fetch items')
    items.value = await res.json()
  } catch (e) {
    error.value = e.message
  } finally {
    loading.value = false
  }
}

onMounted(fetchItems)
</script>

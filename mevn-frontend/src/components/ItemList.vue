<template>
  <div>
    <div v-for="it in items" :key="it._id" class="item">
      <input type="checkbox" :checked="it.completed" @change="toggle(it)" />
      <div class="content">
        <div v-if="editingId !== it._id">
          <div class="title">{{ it.title }}</div>
          <div class="desc">{{ it.description }}</div>
        </div>

        <div v-else>
          <input class="input-edit" v-model="editForm.title" />
          <input class="input-edit" v-model="editForm.description" />
        </div>
      </div>

      <div class="actions">
        <button class="btn" v-if="editingId !== it._id" @click="startEdit(it)">Edit</button>
        <button class="btn" v-else @click="saveEdit(it)">Save</button>
        <button class="btn" @click="remove(it._id)">Delete</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const props = defineProps({ items: { type: Array, default: () => [] } })
const emit = defineEmits(['deleted', 'updated'])
const API = import.meta.env.VITE_API || 'http://localhost:4000/api'

const editingId = ref(null)
const editForm = ref({ title: '', description: '' })

async function remove(id) {
  if (!confirm('Delete this item?')) return
  try {
    const res = await fetch(`${API}/items/${id}`, { method: 'DELETE' })
    if (!res.ok) throw new Error('Delete failed')
    emit('deleted')
  } catch (e) {
    alert(e.message)
  }
}

async function toggle(item) {
  try {
    const res = await fetch(`${API}/items/${item._id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ completed: !item.completed })
    })
    if (!res.ok) throw new Error('Update failed')
    emit('updated')
  } catch (e) {
    alert(e.message)
  }
}

function startEdit(item) {
  editingId.value = item._id
  editForm.value = { title: item.title, description: item.description || '' }
}

async function saveEdit(item) {
  try {
    const res = await fetch(`${API}/items/${item._id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(editForm.value)
    })
    if (!res.ok) throw new Error('Save failed')
    editingId.value = null
    emit('updated')
  } catch (e) {
    alert(e.message)
  }
}
</script>

<template>
  <form class="form" @submit.prevent="onSubmit">
    <input v-model="title" placeholder="Title" required />
    <input v-model="description" placeholder="Description" />
    <button class="btn btn-primary" type="submit">Add</button>
  </form>
</template>

<script setup>
import { ref } from 'vue'
const emit = defineEmits(['saved'])
const title = ref('')
const description = ref('')
const API = import.meta.env.VITE_API || 'http://localhost:4000/api'

async function onSubmit() {
  if (!title.value.trim()) return
  try {
    const payload = { title: title.value, description: description.value }
    const res = await fetch(`${API}/items`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    })
    if (!res.ok) throw new Error('Could not create')
    title.value = ''
    description.value = ''
    emit('saved')
  } catch (e) {
    alert(e.message)
  }
}
</script>

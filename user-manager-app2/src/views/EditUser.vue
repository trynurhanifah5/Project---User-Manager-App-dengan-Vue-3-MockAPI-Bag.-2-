<template>
  <Layout>
    <h2 class="text-2xl font-bold mb-6">
      Edit User
    </h2>

    <form
      @submit.prevent="updateUser"
      class="max-w-md mx-auto bg-white shadow rounded-lg p-6 space-y-4"
    >
      <div>
        <label class="block mb-2 font-medium">
          Nama
        </label>

        <input
          v-model="form.nama"
          type="text"
          class="w-full border rounded p-2"
          required
        />
      </div>

      <div>
        <label class="block mb-2 font-medium">
          Email
        </label>

        <input
          v-model="form.email"
          type="email"
          class="w-full border rounded p-2"
          required
        />
      </div>

      <div>
        <label class="block mb-2 font-medium">
          Avatar URL
        </label>

        <input
          v-model="form.avatar"
          type="text"
          class="w-full border rounded p-2"
          required
        />
      </div>

      <button
        type="submit"
        class="w-full bg-yellow-500 text-white py-2 rounded hover:bg-yellow-600"
      >
        Update
      </button>
    </form>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import Layout from '../components/Layout.vue'

const router = useRouter()
const route = useRoute()

const api = 'https://6a4b6667f5eab0bb6b62b2ec.mockapi.io/users'

const form = ref({
  nama: '',
  email: '',
  avatar: ''
})

const id = route.params.id

const getUser = async () => {
  const response = await fetch(`${api}/${id}`)
  form.value = await response.json()
}

const updateUser = async () => {
  await fetch(`${api}/${id}`, {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(form.value)
  })

  alert('Data berhasil diubah')
  router.push('/')
}

onMounted(getUser)
</script>
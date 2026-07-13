<template>
  <Layout>
    <h2 class="text-2xl font-bold mb-6">
      Tambah User
    </h2>

    <form
      @submit.prevent="submitUser"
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
          placeholder="Masukkan nama"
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
          placeholder="Masukkan email"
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
          placeholder="https://i.pravatar.cc/150?img=1"
          required
        />
      </div>

      <button
        type="submit"
        class="w-full bg-green-600 text-white py-2 rounded hover:bg-green-700"
      >
        Simpan
      </button>
    </form>
  </Layout>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import Layout from '../components/Layout.vue'

const router = useRouter()

const api = 'https://6a4b6667f5eab0bb6b62b2ec.mockapi.io/users'

const form = ref({
  nama: '',
  email: '',
  avatar: ''
})

const submitUser = async () => {
  try {
    const response = await fetch(api, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(form.value)
    })

    if (!response.ok) {
      throw new Error('Gagal menyimpan data')
    }

    alert('Data berhasil ditambahkan')
    router.push('/')
  } catch (error) {
    console.error(error)
    alert('Terjadi kesalahan saat menyimpan data')
  }
}
</script>
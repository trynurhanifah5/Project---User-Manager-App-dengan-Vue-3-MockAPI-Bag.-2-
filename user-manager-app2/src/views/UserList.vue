<template>
  <Layout>
    <div class="flex justify-between items-center mb-6">
      <h2 class="text-2xl font-bold">Daftar User</h2>
    </div>

    <div v-if="loading" class="text-center text-gray-500">
      Loading...
    </div>

    <div v-else class="overflow-x-auto">
      <table class="table-auto w-full border border-collapse text-sm">
        <thead class="bg-gray-200">
          <tr>
            <th class="px-4 py-2 border">Avatar</th>
            <th class="px-4 py-2 border">Nama</th>
            <th class="px-4 py-2 border">Email</th>
            <th class="px-4 py-2 border">Aksi</th>
          </tr>
        </thead>

        <tbody>
          <tr
            v-for="user in users"
            :key="user.id"
            class="hover:bg-gray-50 transition"
          >
            <td class="px-4 py-2 border text-center">
              <img
                :src="user.avatar"
                alt="Avatar"
                class="w-12 h-12 rounded-full mx-auto"
              />
            </td>

            <td class="px-4 py-2 border">
              {{ user.nama }}
            </td>

            <td class="px-4 py-2 border">
              {{ user.email }}
            </td>

            <td class="px-4 py-2 border text-center space-x-2">
              <button
                @click="editUser(user.id)"
                class="bg-yellow-500 text-white px-3 py-1 rounded hover:bg-yellow-600"
              >
                Edit
              </button>

              <button
                @click="deleteUser(user.id)"
                class="bg-red-600 text-white px-3 py-1 rounded hover:bg-red-700"
              >
                Hapus
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import Layout from '../components/Layout.vue'

const router = useRouter()

const users = ref([])
const loading = ref(true)

const api =
  'https://6a4b6667f5eab0bb6b62b2ec.mockapi.io/users'

const loadUsers = async () => {
  try {
    const response = await fetch(api)
    users.value = await response.json()
  } catch (error) {
    console.log(error)
  } finally {
    loading.value = false
  }
}

const editUser = (id) => {
  router.push(`/edit/${id}`)
}

const deleteUser = async (id) => {
  const yakin = confirm('Yakin ingin menghapus user?')

  if (!yakin) return

  await fetch(`${api}/${id}`, {
    method: 'DELETE'
  })

  loadUsers()
}

onMounted(loadUsers)
</script>
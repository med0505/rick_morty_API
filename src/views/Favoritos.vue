<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { auth, db } from '../firebase'
import { signOut } from 'firebase/auth'
import { doc, getDoc } from 'firebase/firestore'

const router = useRouter()
const favoritos = ref([])

async function cargarFavoritos() {
  if (!auth.currentUser) {
    router.push('/login')
    return
  }

  try {
    const userRef = doc(db, 'users', auth.currentUser.uid)
    const docSnap = await getDoc(userRef)

    if (docSnap.exists()) {
      favoritos.value = docSnap.data().favoritos || []
    } else {
      favoritos.value = []
    }
  } catch (error) {
    console.error('Error al cargar favoritos:', error)
  }
}

onMounted(() => {
  cargarFavoritos()
})

async function logout() {
  try {
    await signOut(auth)
    router.push('/personajes')
  } catch (error) {
    console.error('Error al cerrar sesión:', error)
  }
}
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-900 via-purple-900 to-indigo-900 text-white p-6">
    <div class="max-w-2xl mx-auto">
      <h1 class="text-3xl font-extrabold mb-4 text-center text-cyan-300">
        👋 Hola, {{ auth.currentUser?.email }}
      </h1>

      <div class="text-center mb-6">
        <router-link
          to="/personajes"
          class="inline-block px-4 py-2 rounded-full bg-cyan-500 hover:bg-cyan-400 text-black font-semibold transition"
        >
          ⬅ Volver a personajes
        </router-link>
      </div>

      <div class="bg-white/10 backdrop-blur-md rounded-2xl p-6 shadow-xl">
        <h2 class="text-xl font-bold mb-4 text-purple-300">
          ⭐ Mis favoritos
        </h2>

        <ul>
          <li
            v-for="f in favoritos"
            :key="f.id"
            class="flex items-center gap-3 bg-white/10 hover:bg-white/20 transition p-3 mb-3 rounded-xl"
          >
            <span class="text-yellow-400 text-lg">⭐</span>
            <span class="font-semibold text-white">
              {{ f.name }}
            </span>
          </li>

          <li
            v-if="favoritos.length === 0"
            class="text-center text-gray-300 italic"
          >
            No tienes favoritos todavía
          </li>
        </ul>
      </div>

      <div class="text-center">
        <button
          @click="logout"
          class="mt-8 bg-gradient-to-r from-red-500 to-pink-500 hover:from-red-600 hover:to-pink-600 px-6 py-3 rounded-xl font-bold transition-all"
        >
          🚪 Cerrar sesión
        </button>
      </div>
    </div>
  </div>
</template>


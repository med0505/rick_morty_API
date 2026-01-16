<script setup>
import { ref, onMounted } from 'vue'
import { auth, db } from '../firebase'
import { useRouter } from 'vue-router'
import { doc, getDoc, setDoc, arrayUnion } from 'firebase/firestore'

const router = useRouter()
const personajes = ref([])

onMounted(async () => {
  try {
    const res = await fetch('https://rickandmortyapi.com/api/character')
    const data = await res.json()
    personajes.value = data.results
  } catch (error) {
    console.error('Error cargando personajes:', error)
  }
})

async function addFavorito(p) {
  if (!auth.currentUser) {
    alert('Debes iniciar sesión')
    router.push('/login')
    return
  }

  try {
    const userRef = doc(db, 'users', auth.currentUser.uid)
    const docSnap = await getDoc(userRef)
    const favoritosActuales = docSnap.exists() ? docSnap.data().favoritos || [] : []




    await setDoc(userRef, {
      favoritos: arrayUnion({
        id: p.id,
        name: p.name,
        image: p.image,
        status: p.status,
        gender: p.gender
      })
    }, { merge: true })

    alert(`${p.name} añadido a favoritos`)
    router.push('/favoritos')

  } catch (error) {
    console.error('Error añadiendo favorito:', error)
  }
}
</script>
<template>
  <div class="min-h-screen bg-gradient-to-br from-purple-900 via-indigo-900 to-cyan-900 text-white p-6">
    <h1 class="text-3xl font-extrabold mb-6 text-center tracking-wide">
      🧪 Rick & Morty Characters
    </h1>

    <div class="text-center mb-8">
      <router-link
        to="/login"
        class="px-4 py-2 rounded-full bg-cyan-500 hover:bg-cyan-400 text-black font-semibold transition"
      >
        Ir al login
      </router-link>
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
      <div
        v-for="p in personajes"
        :key="p.id"
        class="bg-gradient-to-b from-indigo-800 to-purple-800 rounded-2xl shadow-xl hover:scale-105 transition-transform duration-300"
      >
        <img
          :src="p.image"
          :alt="p.name"
          class="w-full h-56 object-cover rounded-t-2xl"
        />

        <div class="p-4">
          <h2 class="text-xl font-bold text-cyan-300 mb-2">
            {{ p.name }}
          </h2>

          <p class="text-sm">
            <span class="text-green-400 font-semibold">Estado:</span>
            {{ p.status }}
          </p>

          <p class="text-sm mb-4">
            <span class="text-pink-400 font-semibold">Género:</span>
            {{ p.gender }}
          </p>

          <button
            @click="addFavorito(p)"
            class="w-full bg-green-400 hover:bg-green-300 text-black font-bold py-2 rounded-xl transition-colors"
          >
            ⭐ Favorito
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

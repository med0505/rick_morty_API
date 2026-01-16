<script setup>
import { ref } from 'vue'
import { signInWithEmailAndPassword } from 'firebase/auth'
import { auth } from '../firebase'
import { useRouter } from 'vue-router'

const email = ref('')
const password = ref('')
const error = ref('')
const router = useRouter()

async function login() {
  try {
    await signInWithEmailAndPassword(auth, email.value, password.value)
    router.push('/favoritos')
  } catch (e) {
    error.value = 'Email o contraseña incorrectos'
  }
}
</script>

<template>
  <div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-indigo-700 via-sky-600 to-cyan-400">
    <div class="bg-white/90 backdrop-blur-md p-8 rounded-2xl w-full max-w-md shadow-2xl">
      <h1 class="text-3xl font-extrabold mb-6 text-center text-indigo-700">
        Iniciar sesión
      </h1>

      <input
        v-model="email"
        type="email"
        placeholder="📧 Email"
        class="w-full mb-4 p-3 border border-indigo-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-400"
      />

      <input
        v-model="password"
        type="password"
        placeholder="🔒 Contraseña"
        class="w-full mb-4 p-3 border border-sky-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-sky-400"
      />

      <p v-if="error" class="text-red-600 text-sm mb-3 text-center font-semibold">
        {{ error }}
      </p>

      <button
        @click="login"
        class="w-full bg-gradient-to-r from-indigo-500 to-cyan-500 hover:from-indigo-600 hover:to-cyan-600 text-white font-bold py-3 rounded-xl transition-all"
      >
        🔐 Entrar
      </button>

      <div class="text-center mt-6 text-sm space-y-2">
        <router-link
          to="/register"
          class="block text-indigo-600 hover:text-indigo-800 underline font-semibold"
        >
          Crear cuenta
        </router-link>

        <router-link
          to="/personajes"
          class="block text-gray-600 hover:text-gray-800 underline"
        >
          Volver a personajes
        </router-link>
      </div>
    </div>
  </div>
</template>

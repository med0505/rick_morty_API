<script setup>
import { ref } from 'vue'
import { createUserWithEmailAndPassword, sendEmailVerification } from 'firebase/auth'
import { auth } from '../firebase'
import { useRouter } from 'vue-router'

const email = ref('')
const password = ref('')
const message = ref('')
const error = ref('')
const router = useRouter()

async function register() {
  try {
    const cred = await createUserWithEmailAndPassword(
      auth,
      email.value,
      password.value
    )

    await sendEmailVerification(cred.user)

    message.value = 'Te hemos enviado un correo para verificar tu cuenta'
    error.value = ''

    setTimeout(() => {
      router.push('/login')
    }, 3000)

  } catch (e) {
    error.value = 'Error al registrarse'
  }
}
</script>

<template>
  <div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-purple-700 via-pink-600 to-orange-400">
    <div class="bg-white/90 backdrop-blur-md p-8 rounded-2xl w-full max-w-md shadow-2xl">
      <h1 class="text-3xl font-extrabold mb-6 text-center text-purple-700">
        Crear cuenta
      </h1>

      <input
        v-model="email"
        type="email"
        placeholder="📧 Email"
        class="w-full mb-4 p-3 border border-purple-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-400"
      />

      <input
        v-model="password"
        type="password"
        placeholder="🔒 Contraseña (mín. 6)"
        class="w-full mb-4 p-3 border border-pink-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-pink-400"
      />

      <p v-if="error" class="text-red-600 text-sm mb-2 text-center font-semibold">
        {{ error }}
      </p>

      <p v-if="message" class="text-green-600 text-sm mb-2 text-center font-semibold">
        {{ message }}
      </p>

      <button
        @click="register"
        class="w-full bg-gradient-to-r from-green-400 to-emerald-500 hover:from-green-500 hover:to-emerald-600 text-white font-bold py-3 rounded-xl transition-all"
      >
        🚀 Registrarse
      </button>

      <div class="text-center mt-6 text-sm space-y-2">
        <router-link
          to="/login"
          class="block text-blue-600 hover:text-blue-800 underline font-semibold"
        >
          Ya tengo cuenta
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

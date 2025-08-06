<template>
  <div class="min-h-screen flex items-center justify-center bg-gray-100 p-6">
    <div class="max-w-md w-full bg-white p-8 rounded-xl shadow-lg">
      <h2 class="text-3xl font-semibold mb-6 text-center text-gray-800">Register</h2>
      <form @submit.prevent="handleRegister" class="space-y-5">
        <input
          v-model="form.name"
          type="text"
          placeholder="Name"
          required
          class="input-style"
        />
        <input
          v-model="form.email"
          type="email"
          placeholder="Email"
          required
          class="input-style"
        />
        <input
          v-model="form.password"
          type="password"
          placeholder="Password"
          required
          class="input-style"
        />
        <input
          v-model="form.password_confirmation"
          type="password"
          placeholder="Confirm Password"
          required
          class="input-style"
        />

        <TownshipWardSelector v-model="form" />

        <button
          type="submit"
          :disabled="loading"
          class="btn-primary"
        >
          {{ loading ? "Registering..." : "Register" }}
        </button>

        <p
          v-if="message"
          :class="{
            'text-red-500': isError,
            'text-green-600': !isError
          }"
        >
          {{ message }}
        </p>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import TownshipWardSelector from '@/components/TownshipWardSelector.vue';
import axios from 'axios';

const form = ref({
  name: '',
  email: '',
  password: '',
  password_confirmation: '',
  township_id: '',
  ward_id: '',
});

const loading = ref(false);
const message = ref('');
const isError = ref(false);

const handleRegister = async () => {
  loading.value = true;
  message.value = '';
  isError.value = false;

  try {
    await axios.post('http://localhost:8000/api/register', form.value);
    message.value = 'Registered successfully!';
    form.value = {
      name: '',
      email: '',
      password: '',
      password_confirmation: '',
      township_id: '',
      ward_id: '',
    };
  } catch (err) {
    isError.value = true;
    if (err.response?.status === 422) {
      const errors = err.response.data.errors;
      message.value = Object.values(errors).flat().join('\n');
    } else {
      message.value = 'Registration failed.';
    }
  } finally {
    loading.value = false;
  }
};
</script>

<style scoped>
.input-style {
  @apply w-full px-4 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring focus:border-blue-400;
}

.btn-primary {
  @apply w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-3 rounded-md transition duration-300 disabled:opacity-50 disabled:cursor-not-allowed;
}
</style>

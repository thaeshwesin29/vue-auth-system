<!-- src/components/TownshipWardSelector.vue -->
<template>
  <div class="space-y-4">
    <div>
      <label class="block text-gray-700 mb-1">Township</label>
      <select
        v-model="modelValue.township_id"
        @change="filterWards"
        class="w-full px-4 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring focus:border-blue-400"
        required
      >
      
        <option value="">Select Township</option>
        <option v-for="township in townships" :key="township.id" :value="township.id">
          {{ township.name }}
        </option>
      </select>
    </div>

    <div>
      <label class="block text-gray-700 mb-1">Ward</label>
      <select
        v-model="modelValue.ward_id"
        :disabled="!modelValue.township_id"
        class="w-full px-4 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring focus:border-blue-400"
        required
      >
        <option value="">Select Ward</option>
        <option v-for="ward in filteredWards" :key="ward.id" :value="ward.id">
          {{ ward.name }}
        </option>
      </select>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const props = defineProps({
  modelValue: {
    type: Object,
    required: true,
  },
});

const emit = defineEmits(['update:modelValue']);

const townships = ref([]);
const wards = ref([]);
const filteredWards = ref([]);

const filterWards = () => {
  filteredWards.value = wards.value.filter(
    (w) => w.township_id === Number(props.modelValue.township_id)
  );

  // Clear ward if it's not valid anymore
  if (!filteredWards.value.find(w => w.id === props.modelValue.ward_id)) {
    emit('update:modelValue', {
      ...props.modelValue,
      ward_id: '',
    });
  }
};

const fetchData = async () => {
  try {
    const [townshipsRes, wardsRes] = await Promise.all([
      axios.get('http://localhost:8000/api/townships'),
      axios.get('http://localhost:8000/api/wards'),
    ]);
    townships.value = townshipsRes.data;
    wards.value = wardsRes.data;
    filterWards();
  } catch (err) {
    console.error('Failed to fetch location data:', err);
  }
};

onMounted(fetchData);
</script>

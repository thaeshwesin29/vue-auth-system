<template>
  <div class="edit-profile-container">
    <h2>Edit Profile</h2>
    <p v-if="loading">Loading profile data...</p>
    <form v-else @submit.prevent="updateProfile">
      <div class="form-group">
        <label for="name">Name:</label>
        <input type="text" id="name" v-model="user.name" required />
      </div>

      <div class="form-group">
        <label for="email">Email:</label>
        <input type="email" id="email" v-model="user.email" required />
      </div>

      <div class="form-group">
        <label for="township">Township:</label>
        <select id="township" v-model="user.township_id">
          <option v-for="township in townships" :key="township.id" :value="township.id">{{ township.name }}</option>
        </select>
      </div>

      <div class="form-group">
        <label for="ward">Ward:</label>
        <select id="ward" v-model="user.ward_id" :disabled="!user.township_id">
          <option v-for="ward in filteredWards" :key="ward.id" :value="ward.id">{{ ward.name }}</option>
        </select>
      </div>

      <button type="submit" :disabled="isSubmitting">
        {{ isSubmitting ? "Updating..." : "Update Profile" }}
      </button>

      <p v-if="successMessage" class="success">{{ successMessage }}</p>
      <p v-if="errorMessage" class="error">{{ errorMessage }}</p>
    </form>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";

const user = ref({
  name: '',
  email: '',
  township_id: null,
  ward_id: null,
});

const townships = ref([]);
const wards = ref([]);
const filteredWards = ref([]);

const loading = ref(true);
const isSubmitting = ref(false);
const successMessage = ref('');
const errorMessage = ref('');

const router = useRouter();

// Watch for changes in the township_id to filter wards
watch(() => user.value.township_id, (newTownshipId) => {
  if (newTownshipId) {
    filteredWards.value = wards.value.filter(ward => ward.township_id === newTownshipId);
    // If the current ward is not in the new list, clear it
    if (!filteredWards.value.some(ward => ward.id === user.value.ward_id)) {
      user.value.ward_id = null;
    }
  } else {
    filteredWards.value = [];
  }
});


const fetchUserData = async () => {
  try {
    const token = localStorage.getItem("token");
    axios.defaults.headers.common["Authorization"] = `Bearer ${token}`;
    const res = await axios.get("http://localhost:8000/api/user");
    // Assign fetched data to the user ref
    user.value = {
      name: res.data.name,
      email: res.data.email,
      township_id: res.data.township?.id || null, // Use optional chaining and fallback
      ward_id: res.data.ward?.id || null, // Use optional chaining and fallback
    };
  } catch (err) {
    console.error("Error fetching user data:", err);
    errorMessage.value = "Failed to load user data.";
  } finally {
    loading.value = false;
  }
};

const fetchTownshipsAndWards = async () => {
  try {
    const [townshipsRes, wardsRes] = await Promise.all([
      axios.get("http://localhost:8000/api/townships"),
      axios.get("http://localhost:8000/api/wards"),
    ]);
    townships.value = townshipsRes.data;
    wards.value = wardsRes.data;
  } catch (err) {
    console.error("Error fetching location data:", err);
    // You might want to set an error message here
  }
};


const updateProfile = async () => {
  isSubmitting.value = true;
  successMessage.value = '';
  errorMessage.value = '';

  try {
    const token = localStorage.getItem("token");
    axios.defaults.headers.common["Authorization"] = `Bearer ${token}`;

    const res = await axios.put("http://localhost:8000/api/user", user.value);
    
    successMessage.value = "Profile updated successfully!";
    // Optionally redirect after a delay
    setTimeout(() => {
      router.push("/");
    }, 2000);
  } catch (error) {
    console.error("Error updating profile:", error);
    errorMessage.value = error.response?.data?.message || "Failed to update profile. Please try again.";
  } finally {
    isSubmitting.value = false;
  }
};

onMounted(() => {
  fetchTownshipsAndWards();
  fetchUserData();
});
</script>

<style scoped>
/* Add your CSS styles for the edit profile form here */
.edit-profile-container {
  max-width: 600px;
  margin: 60px auto;
  padding: 20px;
  background: #f9f9f9;
  border-radius: 6px;
  border: 1px solid #ccc;
}
.form-group {
  margin-bottom: 16px;
}
label {
  display: block;
  margin-bottom: 6px;
  font-weight: bold;
}
input, select {
  width: 100%;
  padding: 8px 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
button {
  width: 100%;
  padding: 10px 0;
  background-color: #28a745;
  color: white;
  border: none;
  font-size: 16px;
  border-radius: 4px;
  cursor: pointer;
}
button:disabled {
  background-color: #888;
  cursor: not-allowed;
}
.error {
  color: red;
  margin-top: 10px;
  text-align: center;
}
.success {
  color: green;
  margin-top: 10px;
  text-align: center;
}
</style>
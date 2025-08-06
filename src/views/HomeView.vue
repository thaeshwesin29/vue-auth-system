<template>
  <div class="home-container">
    <h1>Home Page</h1>

    <div v-if="user">
      <h3>User Profile</h3>
      <ul>
        <li><strong>Name:</strong> {{ user.name }}</li>
        <li><strong>Email:</strong> {{ user.email }}</li>
        <li><strong>Township:</strong> {{ user.township?.name || "Not selected" }}</li>
        <li><strong>Ward:</strong> {{ user.ward?.name || "Not selected" }}</li>
      </ul>
      <button @click="goToEditProfile">Edit Profile</button>
    </div>

    <p v-else>Loading user data...</p>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";

const user = ref(null);
const router = useRouter();

const fetchUser = async () => {
  try {
    const token = localStorage.getItem("token");
    axios.defaults.headers.common["Authorization"] = `Bearer ${token}`;
    const res = await axios.get("http://localhost:8000/api/user");
    user.value = res.data;
  } catch (err) {
    console.error("Error fetching user:", err);
  }
};

const goToEditProfile = () => {
  router.push("/edit-profile");
};

onMounted(() => {
  fetchUser();
});
</script>

<style scoped>
.home-container {
  max-width: 600px;
  margin: 60px auto;
  padding: 20px;
  background: #f9f9f9;
  border-radius: 6px;
  border: 1px solid #ccc;
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  margin-bottom: 8px;
}
</style>

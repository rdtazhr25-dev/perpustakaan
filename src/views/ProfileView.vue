<template>
  <div>
    <Navbar />
    <div class="profile-page-background">
      <div class="profile-content-container">
        <div class="gray-column"></div>

        <div class="text-column">
          <img src="@/assets/perpustakaan.jpg" class="logo" />
          <p class="library-text">
            Perpustakaan ini adalah tempat asyik untuk membaca, belajar, dan menambah wawasan. Kami
            menyediakan berbagai koleksi buku dan referensi digital yang bisa diakses dengan mudah.
            Dengan suasana nyaman dan layanan yang ramah, perpustakaan kami siap jadi teman
            belajarmu setiap hari.
          </p>
        </div>
      </div>
    </div>
  </div>
  <Footer />
</template>

<script setup>
import Navbar from '@/components/TheNavbar.vue'
import Footer from '@/components/TheFooter.vue'
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.profile-page-background {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: white;
}

.profile-content-container {
  width: 80%;
  max-width: 800px;
  padding: 20px;
  height: 300px;
  background-color: #aaa;
  border-radius: 20px;
  box-shadow: 5px 8px 15px rgba(0, 0, 0, 0.4);
}

.logo {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  object-fit: cover;
}

.library-text {
  color: white;
  font-size: 1.1em;
  line-height: 1.5;
  text-align: center;
}
</style>

<template>
  <div>
    <Navbar />
    <div class="home-page-background">
      <div class="home-content-container">
        <div class="gray-column"></div>

        <div class="text-column">
          <img src="@/assets/perpustakaan.jpg" class="logo" />
          <h1 class="library-title">Selamat Datang di Perpustakaan</h1>
          <p class="library-text">
            Selamat datang di Perpustakaan, gerbang utama Anda menuju dunia pengetahuan yang tak
            terbatas dan imajinasi yang membentang luas. Kami bukan hanya tempat menyimpan buku,
            melainkan sebuah pusat komunitas dan pembelajaran yang dinamis, menawarkan koleksi
            digital dan fisik yang terus diperbarui, mulai dari fiksi klasik hingga jurnal ilmiah
            terkini. Di sini, Anda dapat menjelajahi sumber daya, menemukan sudut yang tenang untuk
            studi mendalam, atau berpartisipasi dalam program dan workshop kami yang dirancang untuk
            segala usia. Mari bersama-sama membuka setiap halaman, menginspirasi rasa ingin tahu,
            dan memperkaya perjalanan literasi Anda.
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
.home-page-background {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: white;
}

.home-content-container {
  width: 80%;
  max-width: 800px;
  padding: 20px;
  height: 450px;
  background-color: #aaa;
  border-radius: 20px;
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.4);
}

.logo {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  object-fit: cover;
}

.library-title {
  color: white;
  font-size: 2em;
  margin-bottom: 20px;
  text-align: center;
}

.library-text {
  color: white;
  font-size: 1.1em;
  line-height: 1.5;
  text-align: center;
}
</style>

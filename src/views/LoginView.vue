<template>
  <div>
    <Navbar />
    <p>{{ name }}</p>
  </div>
  <div class="login-container">
    <div class="login-card">
      <h2>Login</h2>

      <form>
        <input type="text" placeholder="Username" />
        <input type="password" placeholder="Password" />

        <button type="submit">Masuk</button>

        <div class="options">
          <label> <input type="checkbox" /> Ingat Saya </label>
          <a href="#">Lupa Password?</a>
        </div>
      </form>
    </div>

    <p class="signup">Belum Punya Akun? <a href="#">Daftar Di Sini!</a></p>
    <Footer />
  </div>
</template>

<script setup>
import Navbar from '@/components/TheNavbar.vue'
const name = ''
import Footer from '@/components/TheFooter.vue'
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.login-container {
  text-align: center;
  margin: 0;
  padding: 0;
  width: 100%;
  height: 110vh;
  background-color: white;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
}

.login-card {
  background-color: rgb(155, 151, 151);
  width: 350px;
  padding: 30px;
  border-radius: 15px;
  position: relative;
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.4);
}

.logo {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  object-fit: cover;
  margin-left: auto;
}

.login-card h2 {
  margin-top: 40px;
  margin-bottom: 25px;
  color: white;
  font-weight: normal;
}

.login-card input {
  width: 100%;
  padding: 12px;
  margin-bottom: 15px;
  border: none;
  outline: none;
  border-radius: 2px;
}

.login-card button {
  width: 100%;
  padding: 12px;
  border-radius: 10px;
  background-color: #6724bf;
  border: none;
  color: white;
  font-size: 16px;
  cursor: pointer;
}

.login-card button:hover {
  background-color: #341c57;
}

.options {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 13px;
  margin-top: 15px;
  color: white;
}

.options a {
  text-decoration: none;
  color: white;
}

.signup {
  margin-top: 15px;
  font-size: 14px;
  color: gray;
}

.signup a {
  color: gray;
  font-weight: bold;
  text-decoration: none;
}
</style>

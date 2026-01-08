<template>
  <div class="navbar">
    <nav class="nav">
      <ul>
        <li><router-link to="/">BERANDA</router-link></li>
        <li><router-link to="/transaksi">TRANSAKSI</router-link></li>
        <li><router-link to="/profile">PROFILE</router-link></li>
        <li><router-link to="/login">LOGIN</router-link></li>
      </ul>
    </nav>
  </div>
</template>

<style scoped>
.navbar {
  position: absolute;
  margin: 0;
  padding: 0;
  width: 100%;
  left: 0;
  right: 0;
  top: 10;
}
.logo {
  width: 150px;
  height: auto;
  display: block;
}

.nav {
  background-color: #6724bf;
  padding: 0px;
  border-radius: 5px;
  width: 100%;
}

.nav ul {
  list-style: none;
  display: flex;
  gap: 30px;
  padding: 12px 0;
  margin: 0;
  justify-content: center;
}
.nav a {
  color: white;
  text-decoration: none;
  font-weight: 500;
}

.nav a:hover {
  text-decoration: underline;
}

.router-link-active {
  border-bottom: 2px solid black;
  padding-bottom: 5px;
}
</style>

<script setup></script>

<template>
  <footer class="footer">
    <div class="footer-container">
      <p>© 2026 Perpustakaan Digital. All rights reserved.</p>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'TheFooter',
}
</script>

<style scoped>
.footer {
  background-color: #6724bf;
  width: 100%;
  padding: 20px 0;
}

.footer-container {
  max-width: 1200px;
  margin: auto;
  padding: 0 20px;
  flex-wrap: wrap;
  text-align: center;
}

.footer p {
  margin: 0;
  font-size: 14px;
  text-align: center;
}
</style>

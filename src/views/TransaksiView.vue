<template>
  <Navbar />
  <div class="transaction-form-container">
    <div class="transaction-box">
      <img src="@/assets/perpustakaan.jpg" class="logo" />
      <h2 class="box-title">
        <span @click="setSelectedMenu('Form')" class="menu">Transaksi Baru</span> |
        <span @click="setSelectedMenu('List')" class="menu">Daftar Transaksi</span>
      </h2>
      <template v-if="selectedMenu === 'Form'">
        <form @submit.prevent="simpanTransaksi">
          <div class="input-group">
            <input
              type="text"
              v-model="formData.name"
              placeholder="Nama"
              class="input-field lg"
              required
            />
            <label class="input-label" for="nama">Nama</label>
          </div>

          <div class="input-group">
            <input
              type="text"
              v-model="formData.nomorIdentitas"
              placeholder="Nomor Identitas"
              class="input-field lg"
              required
            />
            <label class="input-label" for="nama">Nomor Identitas</label>
          </div>

          <div class="input-group">
            <input
              type="text"
              v-model="formData.alamat"
              placeholder="Alamat"
              class="input-field lg"
              required
            />
            <label class="input-label" for="nama">Alamat</label>
          </div>

          <div class="input-group">
            <input
              type="number"
              v-model="formData.amount"
              placeholder="Jumlah"
              class="input-field lg"
              required
            />
            <label class="input-label" for="jumlah">Jumlah</label>
          </div>

          <div class="input-group">
            <select v-model="formData.category" class="input-field lg" required>
              <option value="" disabled>Pilih Kategori</option>
              <option v-for="cat in categories" :key="cat" :value="cat">{{ cat }}</option>
            </select>
            <label class="input-label" for="kategori">Pilih Kategori</label>
          </div>

          <button type="submit" class="btn-simpan-lg">Simpan Transaksi</button>
        </form>
      </template>
      <template v-else>
        <table>
          <thead>
            <tr>
              <th>No.</th>
              <th>Nama</th>
              <th>Nomor Identitas</th>
              <th>Alamat</th>
              <th>Kategori</th>
              <th>Jumlah</th>
              <th>Aksi</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(item, index) in dataTransactions" :key="index">
              <td>{{ index + 1 }}</td>
              <td>{{ item.name }}</td>
              <td>{{ item.nomorIdentitas }}</td>
              <td>{{ item.alamat }}</td>
              <td>{{ item.category }}</td>
              <td>{{ item.amount }}</td>
              <td><span @click="hapusTransaksi(index)" class="btn-delete">Hapus</span></td>
            </tr>
          </tbody>
        </table>
      </template>
    </div>
  </div>
  <Footer />
</template>

<script setup>
import Navbar from '@/components/TheNavbar.vue'
import Footer from '@/components/TheFooter.vue'
import { ref, watch } from 'vue'

const selectedMenu = ref('Form')

const ls = localStorage.getItem('data')

function setSelectedMenu(menuName = 'Form') {
  selectedMenu.value = menuName
}

const categories = ['Peminjaman Buku', 'Pengembalian Buku']
const formData = ref({
  name: '',
  nomorIdentitas: '',
  alamat: '',
  amount: '',
  category: '',
})

const dataTransactions = ref([])

if (ls) {
  dataTransactions.value = JSON.parse(ls)
}

watch(
  dataTransactions,
  (val) => {
    localStorage.setItem('data', JSON.stringify(val))
  },
  { deep: true },
)

function simpanTransaksi() {
  if (
    formData.value.name &&
    formData.value.amount &&
    formData.value.category &&
    formData.value.nomorIdentitas &&
    formData.value.alamat
  ) {
    alert(
      `Transaksi disimpan: ${formData.value.name}, Jumlah: ${formData.value.amount}, Kategori: ${formData.value.category}`,
    )
    const obj = formData.value
    dataTransactions.value.push(obj)
    formData.value = { name: '', amount: null, category: '', nomorIdentitas: '', alamat: '' }
  } else {
    alert('Mohon isi semua kolom yang wajib diisi.')
  }
}

function hapusTransaksi(index) {
  dataTransactions.value.splice(index, 1)
}
</script>

<style scoped>
.transaction-form-container {
  display: flex;
  justify-content: center;
  align-items: center;

  min-height: calc(100vh - 50px);
  width: 100%;
  background-color: #f0f0f0;
}

.transaction-box {
  width: 90%;
  min-width: 50%;
  padding: 25px;
  background-color: rgb(155, 151, 151);
  border-radius: 10px;
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.4);
}

.logo {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  object-fit: cover;
}

.box-title {
  font-size: 1.5em;
  font-weight: 600;
  color: white;
  margin-bottom: 25px;
  text-align: center;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
}

.box-title > .menu {
  cursor: pointer;
}

form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.input-group {
  position: relative;
  width: 100%;
}

.input-label {
  display: none;
}

/* Styling Input Fields */
.input-field {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  font-size: 1em;
  background-color: white;
}

/* Styling Tombol Simpan */
.btn-simpan-lg {
  width: 100%;
  padding: 12px;
  background-color: #6724bf; /* Warna tombol biru */
  color: white;
  border: none;
  border-radius: 5px;
  font-size: 1.1em;
  font-weight: bold;
  cursor: pointer;
  margin-top: 5px;
}

table {
  width: 100%;
}

table thead,
table tbody {
  border: 1px solid #ddd;
  border: none;
  margin: 0;
}
table thead tr th {
  background-color: rgb(53, 180, 219);
  color: rgb(57, 55, 55);
  padding: 0.5rem;
  border: none;
  margin: 0;
}
table tbody tr td {
  background-color: white;
  color: rgb(57, 55, 55);
  padding: 1rem 0.5rem;
  border: none;
  margin: 0;
  text-align: center;
}

.btn-delete {
  cursor: pointer;
  padding: 0.5rem;
  border: 1px solid red;
  background-color: red;
  color: white;
  border-radius: 8px;
}
</style>

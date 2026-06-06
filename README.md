# 📋 Admin Absensi Karyawan

Aplikasi web manajemen absensi karyawan berbasis **Vue.js 2** dan **Bootstrap 5** dengan antarmuka modern gaya *Backstrap*. Mendukung operasi **CRUD penuh** (Create, Read, Update, Delete), pencarian, pengurutan, dan paginasi — tanpa memerlukan backend atau database eksternal.

---

## ✨ Fitur

| Fitur | Keterangan |
|---|---|
| ➕ Tambah Absensi | Input data karyawan melalui modal form |
| ✏️ Edit Data | Update data absensi yang sudah ada |
| 🗑️ Hapus Data | Konfirmasi sebelum menghapus data |
| 🔍 Cari Nama | Filter data secara real-time berdasarkan nama |
| 🔃 Urutkan | Sortir data berdasarkan nama, tanggal, jam masuk, atau jenis kelamin |
| 📄 Paginasi | Tampilan data dibagi per halaman (5 data/halaman) |
| 💾 LocalStorage | Data disimpan di browser secara persisten |
| 🔔 Toast Notifikasi | Notifikasi animasi setelah aksi berhasil |
| 📱 Responsif | Tampilan menyesuaikan layar mobile & desktop |

---

## 🛠️ Teknologi

- **[Vue.js 2.7](https://v2.vuejs.org/)** — Framework JavaScript reaktif via CDN
- **[Bootstrap 5.3](https://getbootstrap.com/)** — Komponen UI dan layout grid
- **[Bootstrap Icons 1.11](https://icons.getbootstrap.com/)** — Ikon SVG
- **LocalStorage** — Penyimpanan data di sisi klien (browser)
- **Vanilla CSS** — Kustomisasi tampilan tambahan

> ⚡ Tidak memerlukan Node.js, npm, build tools, atau koneksi database. Cukup buka `index.html` di browser!

---

## 🚀 Cara Menjalankan

### Metode 1 — Buka Langsung di Browser
```bash
# Klik dua kali file index.html, atau
# Drag & drop ke browser (Chrome, Firefox, Edge)
```

### Metode 2 — Dengan Live Server (VS Code)
1. Install ekstensi **Live Server** di VS Code
2. Klik kanan `index.html` → **Open with Live Server**
3. Browser akan otomatis terbuka di `http://127.0.0.1:5500`

### Metode 3 — Dengan HTTP Server Lokal
```bash
# Menggunakan Python
python -m http.server 8080

# Atau menggunakan Node.js (npx)
npx serve .
```
Kemudian buka `http://localhost:8080` di browser.

---

## 📁 Struktur Proyek

```
assesmen-vue/
│
└── index.html        # Seluruh aplikasi (HTML + CSS + Vue.js inline)
```

> Proyek ini sengaja dibuat dalam satu file untuk kemudahan demonstrasi dan penilaian.

---

## 📊 Field Data Absensi

| Field | Tipe | Keterangan |
|---|---|---|
| `id` | Number | ID unik (auto-increment) |
| `nama` | String | Nama lengkap karyawan *(wajib)* |
| `alamat` | String | Alamat karyawan *(opsional)* |
| `jenis_kelamin` | String | `Laki-laki` / `Perempuan` |
| `tanggal_absen` | Date | Format: `YYYY-MM-DD` *(wajib)* |
| `jam_masuk` | Time | Format: `HH:MM` *(wajib)* |
| `jam_keluar` | Time | Format: `HH:MM` *(wajib)* |

---

## 🖥️ Tampilan Aplikasi

- **Navbar** — Header dengan nama aplikasi dan deskripsi fitur
- **Tabel Data** — Daftar absensi dengan tombol Edit & Hapus per baris
- **Modal Form** — Form tambah/edit yang muncul sebagai overlay
- **Pagination** — Navigasi halaman di bawah tabel
- **Toast** — Notifikasi muncul di pojok kanan bawah setelah setiap aksi

---

## 🔧 Konfigurasi

Edit konstanta di dalam `index.html` untuk menyesuaikan perilaku aplikasi:

```javascript
// Jumlah data per halaman
pageSize: 5,

// Key penyimpanan localStorage
'absensi_karyawan_backstrap'

// Data contoh bawaan (sampleData)
const sampleData = [
    { id: 1, nama: "Budi Santoso", ... },
    ...
];
```

---

## 📝 Catatan

- Data awal (*sample data*) akan dimuat otomatis saat pertama kali membuka aplikasi.
- Perubahan data **tersimpan otomatis** di `localStorage` browser.
- Untuk mereset data ke awal, hapus data `absensi_karyawan_backstrap` dari DevTools → Application → Local Storage.

---

## 👨‍💻 Dikembangkan Untuk

> Proyek ini dibuat sebagai **bahan asesmen / tugas** pemrograman web menggunakan Vue.js dan Bootstrap.

---

*Made with ❤️ using Vue.js 2 + Bootstrap 5*

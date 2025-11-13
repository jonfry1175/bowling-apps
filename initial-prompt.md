

---

## 💻 Prompt Project Builder: Pocari Calculator

**Buatkan saya kode untuk membangun aplikasi web fungsional menggunakan **React (TypeScript)**, di-*style* menggunakan **Tailwind CSS**, dan diperkaya dengan animasi transisi yang mulus menggunakan **Framer Motion**.

Tujuan proyek ini adalah membuat alat penghitungan minuman (Pocari) yang sangat intuitif dan minimalis untuk penggunaan internal (kelompok kecil/teman).

### 1. Desain dan Estetika

* **Gaya Desain:** Sangat **Minimalis dan Bersih** (Clean and Minimalist). Fokus pada fungsionalitas dan keterbacaan data. Gunakan *font* sans-serif yang modern dan *layout* yang lapang.
* **Palet Warna:** Dominasi warna netral (putih, abu-abu muda, hitam) sebagai *background* dan teks. Gunakan **Biru** sebagai satu-satunya warna aksen untuk tombol interaktif, *highlight* data, dan elemen penting lainnya.
* **Animasi:** Gunakan **Framer Motion** untuk animasi yang halus ketika:
    * Tabel *game* baru ditambahkan.
    * Baris pemain baru ditambahkan.

### 2. Struktur Data (State Management)

Data aplikasi harus dikelola secara efisien dalam *state* React, memungkinkan penambahan pemain dan *game* secara dinamis.

### 3. Fungsionalitas Inti

#### A. Input Daftar Pemain Awal

* Terdapat *input field* dan tombol untuk memasukkan daftar nama pemain di awal.

#### B. Implementasi Game (Tabel Dinamis)

* Setelah daftar pemain awal dimasukkan, muncul tombol **"Add Game"**.
* Ketika tombol tersebut diklik, buat komponen tabel baru (misalnya **"Game 1"**) dengan dua kolom utama: **Nama** dan **Pocari**.
* Data dalam kolom **Pocari** harus berupa *input field* numerik yang dapat dimodifikasi (**dapat menerima nilai positif atau negatif**).
* Tabel harus mencantumkan semua pemain yang sudah terdaftar.
* Terdapat tombol **"Add New Game"** di bagian bawah atau terpisah untuk membuat tabel baru (**"Game 2"**, **"Game 3"**, dst.), yang memiliki struktur tabel yang sama.

#### C. Fungsionalitas Khusus (Penambahan Pemain dan Perhitungan)

1.  **Penambahan Pemain Dinamis:** Pada setiap tabel *game* (misalnya Game 2), harus ada opsi (misalnya tombol **"Tambah Pemain Baru"**) yang memungkinkan pemain baru ditambahkan ke permainan.
    * Pemain baru yang ditambahkan di *Game X* harus secara otomatis muncul di semua *Game* setelahnya.
    * Pemain baru tersebut **harus memiliki nilai Pocari ${0}$** pada semua *Game* sebelumnya (Game 1, Game 2, dst.).
2.  **Perhitungan Total (Tabel Ringkasan Akhir):**
    * Buat **Tabel Ringkasan Akhir** terpisah (atau panel di bagian atas/samping) yang selalu *update* secara *real-time*.
    * Tabel ini harus menjumlahkan total kolom **Pocari** (mempertimbangkan nilai positif dan negatif) dari **semua Game** untuk setiap pemain yang pernah terdaftar.
    * Tampilkan hasilnya dalam format yang jelas, misalnya: `[Nama Pemain]: [Total Pocari]`.

### 4. Output yang Diharapkan

Sediakan struktur kode komponen React dan *logic* (TypeScript) yang paling efisien untuk mengelola *state* permainan dinamis ini. Prioritaskan penggunaan Tailwind CSS untuk *styling* yang rapi.

---


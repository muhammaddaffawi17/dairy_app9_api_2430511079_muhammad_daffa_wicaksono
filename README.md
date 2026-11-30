Diary App API
Proyek ini adalah REST API untuk aplikasi catatan harian Diary App yang dibuat pakai Node.js, Express.js, dan MySQL (mysql2/promise) pada Praktikum Pertemuan 9 mata kuliah Mobile Programming, Program Studi Teknik Informatika, Fakultas Sains dan Teknologi, Universitas Muhammadiyah Sukabumi.

Identitas
Penyusun: Muhammad Daffa Wicaksono

NIM: 2430511079

Dosen Pengampu: Prajoko, M.Kom.

Repositori: https://github.com/muhammaddaffawi17/dairy_app9_api_2430511079_muhammad_daffa_wicaksono.git

Gambaran Sistem & Teknologi
Sistem ini memakai arsitektur client-server tiga lapisan supaya data tetap tersimpan di database meskipun aplikasi dimuat ulang. Aplikasi mobile React Native (diary-app9) dengan Expo Router dan Redux Toolkit (createSlice, createAsyncThunk, serta fetch()) mengirim request ke REST API Node.js dan Express.js (diary-api), lalu REST API berkomunikasi dengan database MySQL (diary_app, tabel diaries) lewat mysql2/promise menggunakan placeholder tanda tanya (?) di db.execute(). Di sisi backend dipakai express, mysql2, cors, dotenv, dan nodemon.

Susunan Folder dan File
src/config/database.js: Koneksi pool MySQL memakai mysql2/promise dan konfigurasi dari .env

src/controllers/diary.controller.js: Fungsi getAllDiaries, getDiaryById, createDiary, updateDiary, dan deleteDiary, termasuk status 400, 404, dan 500

src/routes/diary.routes.js: Pemetaan route GET /, GET /:id, POST /, PUT /:id, dan DELETE /:id di bawah /api/diaries

src/server.js: Pengaturan dotenv, cors, express.json(), endpoint / dan /health, serta pemasangan route /api/diaries

schema.sql: Pembuatan database diary_app, tabel diaries (kolom id, title, diary_date, preview, body, mood, liked, created_at, updated_at), dan dua data awal

.env dan package.json: Konfigurasi environment, "type": "module", dependensi, serta skrip dev (nodemon src/server.js) dan start (node src/server.js)

Cara Menjalankan di Lokal
Buat folder kerja lalu masuk ke folder proyek dan jalankan npm init -y jika memulai dari awal, atau clone repositori ini.

Pasang library dengan npm install express mysql2 cors dotenv dan npm install -D nodemon.

Jalankan schema.sql di MySQL (melalui Laragon dan phpMyAdmin) agar database diary_app dan tabel diaries terbentuk.

Atur file .env sesuai konfigurasi MySQL dan port server.

Jalankan npm run dev di terminal VS Code sampai muncul pesan API berjalan pada port 3000.

Endpoint API
GET /api/diaries: Mengambil seluruh data diary (200 OK)

GET /api/diaries/:id: Mengambil detail satu diary berdasarkan id (200 OK atau 404 Not Found)

POST /api/diaries: Menambah diary baru; preview diisi otomatis dari potongan awal body dan liked bernilai 0 secara default (201 Created atau 400 Bad Request)

PUT /api/diaries/:id: Memperbarui data diary termasuk nilai liked untuk fitur Favorit (200 OK, 400, atau 404)

DELETE /api/diaries/:id: Menghapus data diary berdasarkan id (200 OK atau 404)

Pengujian
Seluruh endpoint diuji lebih dulu di Postman (http://localhost:3000/api/diaries) untuk GET, POST, PUT, dan DELETE sebelum dihubungkan ke aplikasi mobile diary-app9 (yang memakai EXPO_PUBLIC_API_URL ke alamat IPv4 laptop pada port 3000 dan dijalankan dengan npx expo start -c)

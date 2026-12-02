PANDUAN SETUP KAIZEN ADMIN

1. Buat project di https://console.firebase.google.com/
2. Tambahkan aplikasi Web (ikon </>) dan salin firebaseConfig ke firebase-config.js.
3. Authentication > Sign-in method > aktifkan Email/Password.
4. Authentication > Users > Add user. Buat email dan password admin. Simpan password dengan aman.
5. Firestore Database > Create database.
6. Pada tab Rules, tempel isi file firestore.rules. Ganti GANTI_DENGAN_EMAIL_ADMIN dengan email admin tadi, lalu Publish.
7. Authentication > Settings > Authorized domains: pastikan USERNAME.github.io terdaftar.
8. Upload SEMUA isi paket ke root repository GitHub, pertahankan folder admin.
9. Buka https://USERNAME.github.io/kaizen-store/admin/ lalu login memakai email/password Firebase.

Ganti USERNAME dengan username GitHub. Ganti nomor WA dan link TikTok/Instagram di firebase-config.js.
Dashboard memakai URL foto publik; upload foto langsung dari galeri belum tersedia.
Jangan masukkan password admin atau private service-account key ke file website.

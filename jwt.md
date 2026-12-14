# Jawaban Pertanyaan JWT - Lab Week 12

Praktik: Login dan Proteksi API dengan JWT
Mata kuliah: Pemrograman Java Web dan Enterprise

---

## Question 1: Mengapa JWT lebih baik daripada session-based authentication?

Di session-based authentication, server harus menyimpan data login setiap user (session) di memory atau di tempat seperti Redis. Browser hanya membawa session ID, lalu di setiap request server mencari session itu dulu untuk tahu siapa user-nya. Kalau aplikasinya dijalankan di banyak server, semua server harus bisa mengakses data session yang sama (atau memakai sticky session), jadi lebih ribet kalau mau di-scale.

Di JWT, server tidak menyimpan apa-apa (stateless). Identitas user (username sebagai subject dan waktu kedaluwarsa) ada di dalam token itu sendiri dan sudah ditandatangani dengan secret key. Jadi setiap request cukup membawa header `Authorization: Bearer <token>`, lalu server memeriksa signature dan masa berlakunya. Cara ini cocok untuk arsitektur decoupled seperti di praktik ini, di mana frontend (port 5500) dan backend (port 8081) terpisah, dan API yang sama juga bisa dipakai aplikasi mobile atau sistem lain tanpa bergantung pada cookie session. Di project ini juga terlihat dari `SessionCreationPolicy.STATELESS`, yang membuat Spring Security tidak membuat session sama sekali.

Catatan: JWT bukan tanpa kekurangan. Token yang sudah terbit sulit dicabut sebelum kedaluwarsa (lihat Question 5), dan kalau disimpan di localStorage token bisa dicuri lewat serangan XSS. Jadi "lebih baik" di sini maksudnya lebih cocok untuk REST API yang stateless dan mudah di-scale.

---

## Question 2: Mengapa secret key harus disimpan di environment variable, bukan di application.properties?

Secret key dipakai untuk menandatangani (sign) token. Siapa pun yang tahu secret itu bisa membuat token palsu dengan signature yang valid, misalnya token untuk user `admin`, dan backend akan menerimanya karena mengira token itu asli.

`application.properties` adalah bagian dari kode project, jadi ikut di-commit dan di-push ke GitHub. Kalau secret ditulis di situ, semua orang yang bisa melihat repository (apalagi kalau repo-nya public) bisa melihat secret-nya. Bahkan kalau nanti baris itu dihapus, nilainya masih tersimpan di riwayat commit Git.

Dengan environment variable, nilai secret ada di luar repository dan hanya ada di komputer atau server yang menjalankan aplikasi. Di project ini `application.properties` hanya berisi `app.jwt.secret=${JWT_SECRET}`, artinya "ambil nilainya dari environment variable `JWT_SECRET`". Keuntungan lainnya, secret bisa dibedakan antara lingkungan development dan production, dan bisa diganti tanpa mengubah kode.

Tambahan: Base64 yang dipakai untuk menyimpan secret hanyalah encoding supaya key biner bisa ditulis sebagai teks, bukan enkripsi. Jadi Base64 tidak membuat secret aman kalau ditulis di repository. Untuk algoritma HS256, key hasil decode minimal 32 byte.

---

## Question 3: Mengapa JwtAuthenticationFilter harus berjalan sebelum UsernamePasswordAuthenticationFilter?

Spring Security memproses setiap request lewat rangkaian filter (`SecurityFilterChain`) yang urutannya tetap. Ada filter yang bertugas mengenali siapa user-nya (autentikasi), dan ada filter di bagian akhir yang memeriksa aturan akses, misalnya `.requestMatchers("/api/products/**").authenticated()`. Pemeriksaan aturan akses itu hanya melihat isi `SecurityContext`: sudah ada identitas user atau belum.

Tugas `JwtAuthenticationFilter` adalah membaca token Bearer, memvalidasinya, lalu mengisi `SecurityContext` dengan identitas user. Karena itu filter ini harus berjalan lebih awal, sebelum aturan akses diperiksa. Kalau filter JWT berjalan terlambat, saat aturan akses diperiksa `SecurityContext` masih kosong, sehingga request dengan token yang valid pun dianggap anonim dan ditolak dengan 401.

`UsernamePasswordAuthenticationFilter` dipakai sebagai patokan posisi karena merupakan filter autentikasi standar Spring Security yang letaknya sebelum pemeriksaan akses. Dengan `addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)`, filter JWT ditaruh tepat sebelum filter itu, jadi identitas dari token sudah tersedia lebih dulu. Walaupun di project ini form login dimatikan (`formLogin` disabled), class tersebut tetap dipakai sebagai patokan urutan filter.

Kalau token tidak ada atau tidak valid, filter tidak mengisi `SecurityContext` dan request diteruskan tanpa identitas. Setelah itu aturan di `SecurityConfig` yang menolaknya dengan 401.

---

## Question 4: Mengapa endpoint /api/auth/** harus public, sedangkan /api/products/** harus authenticated?

`/api/auth/**` berisi endpoint login. Orang yang mau login belum punya token, karena token baru didapat setelah login berhasil. Kalau endpoint login juga diwajibkan membawa token, tidak akan ada yang bisa login (seperti masalah ayam dan telur). Makanya endpoint ini dibuat `permitAll()`. Endpoint ini tetap aman karena token hanya diberikan kalau username dan password benar. Kalau salah, balasannya 401.

`/api/products/**` adalah data yang harus dilindungi, yaitu operasi GET, POST, PUT, dan DELETE. Kalau dibuat public, siapa saja bisa melihat, menambah, mengubah, dan menghapus produk tanpa login. Dengan `.authenticated()`, setiap request harus membawa token yang valid, kalau tidak backend menolaknya dengan 401. Ini sudah dibuktikan di Postman: tanpa token hasilnya 401, dengan Bearer token yang valid hasilnya 200.

Satu hal penting: penjagaan ini dilakukan di backend, bukan cuma di frontend. Redirect ke `login.html` hanya mengatur tampilan, sedangkan siapa pun tetap bisa memanggil API langsung lewat Postman atau curl. Jadi yang menentukan request diterima atau ditolak adalah backend. Prinsipnya, hanya endpoint yang memang harus terbuka (login) yang dibuka, sisanya dikunci.

---

## Question 5: Mengapa token yang sudah dikirim dari browser masih valid setelah logout di frontend?

Logout di frontend isinya hanya `localStorage.removeItem('jwtToken')` lalu pindah ke `login.html`. Itu cuma menghapus salinan token di browser. Server tidak ikut tahu, karena JWT bersifat stateless: server tidak menyimpan daftar token yang aktif, dan tidak ada proses di backend yang mencabut token saat user logout. Server hanya memeriksa dua hal, yaitu signature cocok dengan secret key dan token belum melewati waktu kedaluwarsa (24 jam di project ini).

Akibatnya, token yang sudah terlanjur dikirim atau disalin (misalnya dari DevTools lalu dipakai di Postman) tetap dianggap valid sampai waktunya habis, walaupun user sudah logout di browser. Jadi logout di lab ini bukan mekanisme pencabutan token di server, hanya membersihkan token di sisi browser.

Cara mengatasinya di aplikasi sungguhan, misalnya:
- memakai access token yang masa berlakunya pendek dan dikombinasikan dengan refresh token,
- membuat blacklist token di server (misalnya di Redis), meskipun konsekuensinya server jadi menyimpan state lagi,
- atau mengganti secret key, tapi cara ini membuat semua token user lain ikut tidak valid.

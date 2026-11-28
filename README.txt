TAALHUIS — KAMUS & STUDIO BELAJAR BAHASA BELANDA
=================================================

Isi folder:
  index.html     -> tampilan utama aplikasi (responsif HP & desktop, mode terang/gelap)
  pelafalan.js   -> mesin audio bahasa Belanda (nl-NL) multi-sumber, IPA, & tips fonetik otomatis
  belajar.js     -> tab Belajar: jalur pelajaran bertahap tanpa batas nyawa & kuis interaktif
  manifest.json  -> konfigurasi PWA agar bisa dipasang seperti aplikasi di HP Android / iPhone
  sw.js          -> penyimpan cache aplikasi supaya ringan & cepat dibuka di HP
  icon.svg       -> ikon aplikasi Taalhuis
  data.js        -> kategori, 221 kata awal, pola kalimat, konjugasi, dialog
  kata-01.js ... kata-15.js
                 -> tambahan sekitar 2.570 kata per tema (total ~2.790 kata & frasa)
  README.txt     -> panduan ini


CARA MEMBUKA DI LAPTOP / PC
---------------------------
1. Klik dua kali index.html untuk langsung membuka di Chrome atau Edge.
2. Untuk mengaktifkan mikrofon (🎤) di browser:
   Jalankan server lokal di dalam folder ini:
     python -m http.server 8000
   lalu buka http://localhost:8000


CARA MEMBUKA & MEMASANG DI HP (ANDROID / IPHONE)
------------------------------------------------
Cara A — Lewat Hosting Gratis (Bisa Dibuka Kapan Saja di HP):
1. Buka https://app.netlify.com/drop atau GitHub Pages.
2. Tarik (drag & drop) seluruh folder `kamus-belanda` ini ke halaman tersebut.
3. Buka tautan HTTPS yang diberikan di Chrome (Android) atau Safari (iPhone).
4. Pasang sebagai aplikasi layar penuh di HP:
   - Android (Chrome): Ketuk menu ⋮ > "Tambahkan ke layar utama" / "Instal aplikasi"
     (atau buka tombol "Suara NL" di kanan atas > "Pasang Aplikasi di Layar Utama HP").
   - iPhone (Safari): Ketuk tombol Bagikan (Share) > "Tambah ke Layar Utama" (Add to Home Screen).

Cara B — Lewat Wi-Fi Rumah yang Sama (Tanpa Upload):
1. Di laptop/PC, jalankan di terminal dalam folder ini:
     python -m http.server 8000 --bind 0.0.0.0
2. Cek IP Wi-Fi laptop (ketik `ipconfig` di PowerShell, misal 192.168.1.10).
3. Di browser HP, buka `http://192.168.1.10:8000`.


FITUR UTAMA
-----------
- Tanpa Sistem Nyawa (Bebas Stres): Belajar dan ujian unit tidak lagi membatasi kesalahan
  dengan nyawa/hati. Soal yang belum tepat otomatis diulang 1 kali di akhir sesi.
- Desain Mobile-First untuk HP: Navigasi bawah ramah jempol, kartu detail sistem geser
  bawah (bottom sheet) lengkap dengan tombol kata sebelumnya/berikutnya (‹ / ›), tombol
  audio grid besar 2x2, serta ukuran input anti-zoom otomatis di iPhone/Android.
- Pelafalan Bahasa Belanda Asli (Algemeen Nederlands): Mendukung mode Normal, Pelan (🐢),
  dan Eja Per Kata (🔍), pemenggalan suku kata bertekanan, IPA, dan deteksi tips bunyi otomatis.

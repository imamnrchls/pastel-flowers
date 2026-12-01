# Pastel Flowers — Template Undangan Pernikahan Digital

Template undangan pernikahan bernuansa taman botani dan bunga pastel klasik yang dibangun dengan arsitektur **3 lapis (Data · Skeleton · Theme)** agar konten pasangan, logika interaktif, dan tampilan visual mudah disesuaikan tanpa saling mengganggu.

## Arsitektur 3 Lapis

1. **Layer 1 — Data (`data/invitation.js`)**
   Berisi seluruh data undangan pada `window.INVITATION_DATA`: profil mempelai, kutipan ayat, jadwal acara, *dress code*, kisah cinta, galeri foto, rekening amplop digital, alamat kado fisik, musik latar, penutup, dan urutan bagian (`section_order`).
2. **Layer 2 — Skeleton (`core/skeleton.css`, `core/skeleton.js`)**
   Mengatur struktur dasar halaman, sampul pembuka (`#lk-cover`), pemuatan tamu undangan, hitung mundur waktu acara, tombol kalender, *lightbox* galeri, pemutar musik (`#lk-music-btn`), formulir RSVP & ucapan, serta notifikasi *toast*.
3. **Layer 3 — Theme (`themes/registry.js`, `themes/pastel-flowers/theme.css`, `themes/pastel-flowers/theme.js`)**
   Menyediakan registri `window.LKThemes` serta tata letak *split shell* (`.pf-shell`, `.pf-aside`, `.lk-main`), tipografi (`Cormorant Garamond`, `Pinyon Script`, `Plus Jakarta Sans`), palet warna sage & pastel floral, dan ornamen tema.

## Kustomisasi `data/invitation.js`

Buka [`data/invitation.js`](data/invitation.js) dan sesuaikan properti di dalam `window.INVITATION_DATA`:

- **`mempelai.pria` & `mempelai.wanita`**: Nama panggilan, nama lengkap, peran anak ke-, nama orang tua, akun Instagram, dan path foto (opsional).
- **`inisial`, `tanggal_utama`, `tanggal_teks`, `kota`**: Ringkasan pasangan dan tanggal utama untuk hitung mundur (format ISO-8601 dengan zona waktu `+07:00`).
- **`kutipan`**: Teks ayat/kutipan dan sumbernya.
- **`acara`**: Daftar acara (misalnya *Akad Nikah* dan *Resepsi Pernikahan*) lengkap dengan tanggal ISO, waktu, tempat, alamat, tautan Google Maps, dan catatan tamu.
- **`dress_code`**: Set `aktif: false` untuk menyembunyikan bagian ini, atau ubah `judul`, `catatan`, `palet`, dan `ilustrasi`.
- **`cerita` & `galeri`**: Cerita perjalanan cinta dan daftar foto lokal di folder `assets/`. Tandai item galeri pertama dengan `featured: true` jika ingin ditampilkan lebih menonjol.
- **`amplop` & `alamat_kado`**: Daftar rekening bank dan alamat pengiriman kado fisik.
- **`musik.url`**: Isi dengan path file audio lokal (mis. `assets/musik.mp3`) untuk mengaktifkan tombol musik; biarkan `""` agar tombol musik tetap tersembunyi.
- **`section_order`**: Atur atau susun ulang urutan section:
  `["pembuka", "ayat", "mempelai", "acara", "dresscode", "cerita", "galeri", "hadiah", "rsvp", "penutup"]`.

## Parameter URL yang Didukung

Anda dapat menguji atau mempersonalisasi undangan langsung lewat *query string* URL:

- **`?to=Nama+Tamu`**: Menampilkan nama tamu tujuan pada sampul dan sapaan undangan.
- **`?a=NamaPria`**: Mengganti `mempelai.pria.nama_panggilan` secara dinamis (maksimal 24 karakter) sekaligus memperbarui `inisial`.
- **`?b=NamaWanita`**: Mengganti `mempelai.wanita.nama_panggilan` secara dinamis (maksimal 24 karakter) sekaligus memperbarui `inisial`.
- **`?tema=pastel-flowers`**: Memilih tema aktif dari `window.LKThemes` tanpa mengubah isi `data/invitation.js`.

Untuk pratinjau cepat lewat konsol browser, tersedia juga helper `window.lkSampleNames(namaPria, namaWanita)` yang memperbarui nama panggilan serta memicu event `lk:names-updated`.

## Mode RSVP: Lokal, Google Apps Script, atau Buku Tamu Lembar Kabar

- **Mode Lokal (Default)**: Saat `rsvp_endpoint` dan `guestbook` kosong, konfirmasi kehadiran dan ucapan tamu disimpan di `localStorage` browser sebagai simulasi/pratinjau offline.
- **Mode Google Apps Script**: Isi `rsvp_endpoint` dengan URL Web App Google Apps Script untuk menyimpan dan memuat daftar RSVP/ucapan secara daring.
- **Mode Buku Tamu Lembar Kabar**: Isi blok `guestbook` (di bawah). Bila `url` dan `anonKey` terisi, mode ini dipakai dan `rsvp_endpoint` diabaikan.

## Integrasi Buku Tamu Lembar Kabar

Dengan blok `guestbook`, ucapan dan RSVP tersimpan di buku tamu acara (Supabase), sehingga semua tamu melihat daftar yang sama, mempelai bisa memoderasi dan mengekspornya, dan tamu yang datang bisa check-in di kiosk dengan QR.

```js
guestbook: { url: "https://PROYEK.supabase.co", anonKey: "ANON_KEY", slug: "nadia-dimas", appUrl: "https://bukutamu.lembarkabar.web.id" }
```

Salin nilainya dari dasbor buku tamu, **Pengaturan > Integrasi undangan**. Acara perlu fitur `embed` (dan `rsvp` untuk konfirmasi kehadiran). `anonKey` adalah kunci publik Supabase yang memang boleh tampil di halaman. `slug` bawaannya `slug` di `data/invitation.js`. `appUrl` opsional.

Perilaku halaman:

- Memuat ringkasan dan 6 ucapan terbaru, tombol **Tampilkan Lebih Banyak** memuat yang lebih lama, dan daftar menyegarkan diri tiap 30 detik selama bagian RSVP terlihat.
- Mengirim nama, ucapan, kehadiran, dan jumlah tamu. Di mode ini ucapan wajib diisi, dan pilihan "Masih Ragu" disembunyikan karena buku tamu hanya mengenal hadir / tidak hadir. Bila moderasi aktif, tamu diberi tahu bahwa ucapan tampil setelah ditinjau mempelai.
- Formulir dan daftar diganti kalimat singkat bila acara belum mulai, sudah selesai, diarsipkan, atau fitur `embed` mati. Tanpa fitur `rsvp`, pilihan kehadiran dan hitungan disembunyikan. Galat jaringan menampilkan tombol **Coba Lagi**.
- Kiriman yang gagal aman diulang: klien menyimpan satu kunci per kiriman, jadi respons yang hilang tidak menggandakan ucapan.
- **Tautan personal**: bila `?to=` berbentuk kode tamu (6 atau 8 karakter dari alfabet kode buku tamu; tab *QR undangan* di dasbor), sampul menyapa tamu dengan namanya, nama terisi otomatis, jumlah tamu dibatasi jatahnya, ucapan ditautkan ke kodenya, dan muncul kartu **Kode check-in** berisi QR untuk meja penerima tamu. QR memuat kode mentah, yang diterima pemindai kiosk; isi `appUrl` agar QR memuat tautan `/<slug>/u/<kode>`. Kode tak dikenal dan nama biasa (mis. `?to=Bapak+Surya`) disapa seperti biasa.

Halaman harus dibuka lewat `http(s)` (bukan `file://`) karena klien dimuat sebagai modul. Tanpa itu, atau bila `guestbook` kosong, perilaku tetap seperti mode lokal.

Berkas di `vendor/` disajikan dari repo ini, tidak ada skrip dari host lain:

- `guestbook-client.js` (dan `.d.ts`): salinan **byte-identik** `public/embed/guestbook-client.js` dari repo `lembar-digital-guestbook` (commit `f42b24a`). Jangan diedit; untuk memperbarui, timpa dengan berkas terbaru. `.gitattributes` menjaga agar tidak diubah akhir barisnya.
- `qrcode.mjs`: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 2.0.4 (MIT, Kazuhiko Arase), `dist/qrcode.mjs` tanpa perubahan.

## Layar Ucapan Bertema (`/layar`)

Layar proyektor untuk hari acara, bertema Pastel Flowers (parchment, bingkai emas, segel lilin mawar, anggrek). Mesinnya dipakai bersama dari buku tamu Lembar Kabar (`vendor/guestbook-layar.js`); tampilannya ada di `layar/`.

- Alamat: `/layar/` (di server statis, `layar/index.html`). Membaca blok `guestbook` di `data/invitation.js` yang sama dengan undangan. Acara perlu fitur **Layar ucapan** (`layar`) menyala.
- Dua tampilan: `spotlight` (satu ucapan besar, bawaan) dan `wall` (dinding 3x3 ucapan terbaru). Pilih lewat `?mode=wall`, `?wall`, atau `layar: { mode: "wall" }` di `data/invitation.js`. Papan ketik: `F` layar penuh, `M` ganti tampilan, `Spasi` ucapan berikutnya.
- Pratinjau tanpa server: `/layar/?demo` memutar umpan contoh. Tanpa blok `guestbook`, layar juga masuk mode demo.
- Opsional di `data/invitation.js`: `layar: { mode, pollMs, dwellMs, wallSize }`. Alamat juga menerima `?poll=` dan `?dwell=` (milidetik).
- Pasang di dasbor buku tamu: **Pengaturan > Alamat layar ucapan bertema** isi `https://DOMAIN-UNDANGAN/layar/`. Tombol "Layar ucapan" di tab Ringkasan lalu membuka layar ini.
- `vendor/guestbook-layar.js` (dan `.d.ts`) adalah salinan byte-identik dari `public/embed/` repo `lembar-digital-guestbook` (commit `f42b24a`); jangan diedit, timpa bila mesin diperbarui.

## Pratinjau Lokal

Jalankan server statis dari folder proyek agar pemuatan aset dan modul berjalan normal tanpa pembatasan `file://`:

```bash
# Menggunakan Python
python -m http.server 8080

# Atau menggunakan Node.js
npx serve .
```

Lalu buka `http://localhost:8080/?to=Bapak+Surya+%26+Keluarga` di browser.

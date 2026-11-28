[README.md](https://github.com/user-attachments/files/35552994/README.md)
# ALKP Radar

Informasi lomba dan olimpiade untuk pelajar, dikumpulkan di satu tempat: jadwal, biaya, dan batas pendaftaran, tanpa perlu membuka banyak situs.

> Data bawaan hanyalah contoh. Selalu cek info resmi penyelenggara sebelum mendaftar.

## Fitur

- **Radar interaktif**: setiap lomba/olimpiade adalah satu titik di radar. Radar bisa digeser, titik bisa ditekan untuk melihat kartu info singkat.
- **Cari lomba**: pencarian teks, filter jenis (lomba/olimpiade), filter bidang, dan urutan (batas daftar terdekat / terbaru).
- **Halaman detail**: deskripsi, poster, biaya, hadiah, kontak, jadwal, dan tautan pendaftaran.
- **Data real-time** dari Firebase Realtime Database.
- **Mode admin** untuk menambah, mengubah, dan menghapus lomba langsung dari browser.
- **Mode gelap/terang**, efek kursor, dan animasi (otomatis nonaktif bila perangkat memilih "kurangi gerakan").
- **Satu file statis**: tanpa build step, tanpa framework.

## Teknologi

- HTML, CSS, dan JavaScript murni (satu file `index.html`)
- [Firebase](https://firebase.google.com) Realtime Database + Authentication (SDK compat via CDN)
- Font [Inter](https://fonts.google.com/specimen/Inter)

## Struktur repo

```
.
├── index.html            # seluruh aplikasi
├── database.rules.json   # contoh Security Rules Firebase
├── README.md
├── LICENSE
└── .gitignore
```

## Menjalankan secara lokal

Tidak perlu instalasi. Cukup buka `index.html` di browser, atau jalankan server statis:

```bash
# dengan Python
python3 -m http.server 8000

# atau dengan Node
npx serve .
```

Lalu buka http://localhost:8000.

## Konfigurasi Firebase

Konfigurasi ada di bagian atas tag `<script id="app-js">` pada `index.html`.

1. Buat project di [Firebase Console](https://console.firebase.google.com).
2. **Build → Realtime Database → Create Database**.
3. **Project settings → Your apps → Web (`</>`)**, lalu salin `firebaseConfig` ke `index.html`.
4. Pastikan `databaseURL` sesuai dengan yang tertera di tab Realtime Database.

> `apiKey` Firebase untuk web memang publik. Keamanan data diatur oleh **Security Rules**, bukan kerahasiaan `apiKey`.

### Security Rules

1. **Build → Authentication → Sign-in method**: aktifkan *Email/Password*.
2. Tab **Users → Add user**: buat user admin (email bebas, mis. `admin@contoh.id`).
3. Salin *User UID* user tersebut ke `database.rules.json`, ganti `ADMIN_UID`.
4. Tempel isi `database.rules.json` ke **Realtime Database → Rules**, lalu **Publish**.
5. Isi konstanta `ADMIN_EMAIL` di `index.html` dengan email user admin tadi.

Hasilnya: semua orang boleh **membaca** daftar lomba, hanya admin yang boleh **menulis**.

## Mode admin

Mode admin disembunyikan dari tampilan publik. Cara membukanya:

- Klik logo **ALKP Radar** 5 kali berturut-turut, atau
- Tekan `Ctrl/Cmd + Shift + A`.

Masukkan password admin, lalu tombol *Tambah lomba*, *Edit*, dan *Hapus* akan muncul. Password di halaman hanya diperiksa di sisi browser; yang benar-benar melindungi database adalah Firebase Authentication + Security Rules di atas.

Untuk mengganti password halaman, buat hash SHA-256 dari `alkp-radar-v1:` + password baru, lalu ganti nilai konstanta `PH` di `index.html`. Pakai password yang sama dengan user admin di Firebase Authentication.

## Format data

Setiap lomba disimpan di `lomba/{id}`:

| Field | Keterangan |
|-------|------------|
| `id` | ID numerik unik |
| `type` | `lomba` atau `olimpiade` |
| `f` | Bidang (mis. Futsal, Matematika) |
| `t` | Judul |
| `s` | Deskripsi singkat (maks. 160 karakter) |
| `lg` | Deskripsi lengkap (opsional) |
| `pl` | Tempat |
| `d` | Tanggal pelaksanaan (teks bebas) |
| `dl` | Batas pendaftaran, format `YYYY-MM-DD` |
| `fee` | Biaya |
| `lv` | Tingkat peserta |
| `org` | Penyelenggara |
| `pz` | Hadiah |
| `ct` | Kontak panitia |
| `link` | Tautan pendaftaran/info resmi |
| `hot` | `1` bila ditandai populer |
| `ph` | Poster (data URL, otomatis dikompres) |
| `tl` | Jadwal: `[["tanggal","kegiatan"], ...]` |

Data contoh akan diisi otomatis sekali saat database masih kosong.

## Deploy

Karena situs ini statis, bisa di-deploy gratis di mana saja:

- **Vercel**: import repo ini, *Framework Preset* = *Other*, tanpa build command.
- **GitHub Pages**: *Settings → Pages → Deploy from a branch → `main` / root*.
- **Netlify / Cloudflare Pages**: hubungkan repo, kosongkan build command, publish directory `.`.

Jangan lupa tambahkan domain hasil deploy ke **Authentication → Settings → Authorized domains** di Firebase agar login admin berfungsi.

## Menyesuaikan kontak

Ubah objek `CONTACT` di `index.html` (email, nomor WhatsApp, dan Instagram) agar halaman *Contact Support* menampilkan kontak yang benar.

## Kontribusi

Saran dan perbaikan sangat terbantu. Buka *issue* atau kirim *pull request*.

## Lisensi

[MIT](LICENSE)

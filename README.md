# Agenda Meeting Ekspor Kopi

Checklist agenda meeting untuk ekspor green beans kopi Temanggung. Satu halaman web, tanpa server, tanpa build.

- Tiap poin punya pilihan yang bisa diketuk, plus tombol **Lainnya...** untuk jawaban sendiri
- Kolom harga, margin, kapasitas, jadwal sampel, dan tabel action items
- Tersimpan otomatis di browser (localStorage)
- Tombol **Unduh PDF**
- Responsif, bisa diinstal di HP/laptop (PWA) dan jalan offline

## Cara memasang di GitHub Pages

1. Buat repository baru di GitHub (misalnya `agenda-kopi`), set **Public**.
2. Klik **Add file > Upload files**, lalu seret **semua isi folder ini** (termasuk folder `icons` dan file `.nojekyll`). Klik **Commit changes**.
3. Buka **Settings > Pages**. Pada *Build and deployment*, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1-2 menit. Alamatnya: `https://USERNAME.github.io/agenda-kopi/`

## Memakai di HP

Buka alamatnya di Chrome (Android) atau Safari (iPhone), lalu pilih **Tambahkan ke layar utama** / **Install app**.

## Catatan

- Isian tersimpan per perangkat dan per browser. Isi dan unduh PDF di perangkat yang sama.
- Repo publik berarti halamannya terbuka untuk siapa pun yang tahu alamatnya, tetapi isian kamu tidak ikut terunggah ke mana pun.
- Mengubah isi agenda: edit bagian `var S=[...]` di `index.html`.
- Setelah mengubah file, naikkan nama `CACHE` di `sw.js` (misalnya `agenda-kopi-v2`) agar HP mengambil versi terbaru.
- jsPDF 2.5.1 (MIT) disertakan di `jspdf.umd.min.js`.

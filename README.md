# DataLab – MCS101 Modul 9: Functional Audit Edition

Media pembelajaran interaktif Topics in Programming, Magister Ilmu Komputer, Universitas Esa Unggul.

## Simulasi

| Struktur data | Operasi |
|---|---|
| Array | Insert, Set / Update, Read, Search, Remove |
| Linked List | Tambah awal/akhir, cari, hapus, traverse |
| Stack | Push, Pop, Peek (LIFO) |
| Queue | Enqueue, Dequeue, Peek (FIFO) |
| Tree | BST Search, Preorder, Inorder, Postorder |
| Graph | DFS, BFS |

## Fitur

- Dark mode dengan aksen hijau neon.
- Input data, visualisasi langkah demi langkah, putar otomatis, pengaturan kecepatan, dan reset.
- Contoh penerapan dan tabel kompleksitas.
- HTML, CSS, dan JavaScript tanpa dependensi eksternal.

## Menjalankan secara lokal

Clone repository atau unduh `index.html`, lalu buka file tersebut di browser. Tidak membutuhkan server atau koneksi internet.

## GitHub Pages

Buka Settings > Pages, pilih Deploy from a branch, branch `main`, folder `/ (root)`, lalu Save.

URL setelah deployment berhasil: https://dedyaryanto.github.io/mcs101-modul9-data-structures/

## Referensi

MCS101 Topics in Programming, Modul 9 – Enam Tipe Struktur Data Utama, Universitas Esa Unggul (2026), khususnya halaman 6–10. Tabel kompleksitas merupakan pengayaan materi.

## Dual Theme Edition

- Original – Neon Green: tema gelap klasik dengan hero dua kolom.
- Futuristic Glassmorphism: aksen ungu dan cyan, pilihan Light dan Dark Mode (default: Futuristic).
- Theme switcher tanpa reload, preferensi disimpan melalui localStorage jika tersedia.
- Kedua tema menggunakan mesin simulasi yang sama dan mempertahankan state saat tema diganti.
- Algorithm Inspector: pseudocode dengan penyorotan langkah, Time & Space Complexity konseptual, penjelasan langkah, dan contoh kehidupan sehari-hari.

Seluruh operasi simulasi sebelumnya tetap tersedia. Font memiliki fallback lokal agar website dapat berjalan offline.

## Functional Audit Edition

- Auto Execution default, Manual Step opsional, Pause/Resume dan pengaturan kecepatan.
- Interruptible Animation: operasi baru membatalkan frame tertunda dan mempertahankan data yang telah diterapkan.
- Array kapasitas 8: Set / Update mengisi slot independen; Insert menggeser elemen. Slot kosong direpresentasikan dengan null.
- Feedback dekat tombol, validasi input, highlight operasi aktif, animasi pergeseran, dan sinkronisasi pseudocode per frame.
- Ketiga pilihan tema dan hero looping animation tetap tersedia.

Preview yang disetujui dipublikasikan tanpa perubahan tambahan pada index.html.

# Website Sementara — Dian Cahaya Travel (dari mockup Stitch)

Ini adalah versi HTML statis dari mockup Stitch, sudah saling terhubung
(navbar, tombol CTA, kartu paket) — cukup dibuka langsung di browser tanpa
server, atau di-upload ke hosting statis apa pun (Netlify, Vercel, GitHub
Pages, dst) untuk dikirim sebagai link ke klien.

## Cara pakai
Buka `index.html` (sama isinya dengan `beranda.html`) di browser — dari
situ semua halaman lain sudah bisa diakses lewat navigasi.

## Yang perlu kamu ganti sebelum dikirim ke klien
- **Nomor WhatsApp masih placeholder** (`6281234567890`) di semua tombol
  chat/WA. Cari-ganti string itu di kelima file `.html` dengan nomor asli.

## Keterbatasan yang perlu kamu tahu (ini situs statis, bukan sistem asli)
- Semua tombol **"Detail Paket"** (di Beranda, Katalog, dan paket terkait
  di halaman Detail) mengarah ke **satu halaman contoh yang sama** —
  karena baru satu detail paket yang dibuat mockup-nya. Sistem asli
  (yang lagi dibangun via Antigravity) nanti detail-nya dinamis per paket.
- Tombol **Filter** dan **Muat Lebih Banyak** di Katalog Paket belum
  fungsional (murni tampilan) — filtering sungguhan baru ada di sistem asli.
- **Form Pendaftaran** kalau di-submit hanya menampilkan pesan konfirmasi
  (tidak benar-benar menyimpan data) — data sungguhan baru tersimpan
  setelah sistem Laravel-nya selesai.
- Halaman **Syarat & Ketentuan, Kebijakan Privasi, Legalitas, Bantuan**
  belum dibuat, jadi tombolnya belum diarahkan ke mana pun.

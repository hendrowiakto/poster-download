# poster-download

Distribusi update **Bot Manage Listing** (Bot Poster v2).

Repo ini **hanya berisi file rilis (EXE)** — tidak ada source code.
Source code ada di repo terpisah yang private.

## Cara update sampai ke PC kantor

1. Aplikasi mengecek rilis terbaru di sini **saat dibuka** dan **tiap 30 menit**.
2. Kalau versinya beda, tombol **Update available** muncul di pojok kanan bawah.
3. Diklik → aplikasi menutup diri → EXE ditukar → aplikasi jalan lagi.

Butuh update segera? Tutup-buka aplikasinya — pengecekan jalan 3 detik setelah start.

## Aturan rilis

| | |
|---|---|
| Nama file rilis | `BotManageListing.exe` (wajib persis, tanpa spasi) |
| Dipakai oleh | tombol update di aplikasi + `update.bat` |
| Cara rilis | jalankan `release.bat` di repo source |

Nama file **tidak boleh berubah** — URL unduhan di aplikasi dan `update.bat`
menunjuk ke nama itu. Salah nama = PC kantor dapat 404.

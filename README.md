# Web Ulang Tahun Rebecca 🎂

Isi folder ini:
- `index.html` (halaman web)
- `assets/foto1.webp` sampai `foto4.webp` (foto tanpa latar belakang)

## 1. Pasang di GitHub
1. Buka github.com, buat repository baru (nama bebas, misalnya `ultah-r`). Pilih **Public** (GitHub Pages gratis butuh public).
2. Klik **Add file → Upload files**, lalu upload `index.html` dan folder `assets` (seret keduanya). Klik **Commit changes**.
3. Buka **Settings → Pages**. Di bagian *Build and deployment*, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1 sampai 2 menit. Linknya: `https://USERNAME.github.io/NAMA-REPO/`

## 2. Aktifkan pengiriman pesan suara (Telegram)
1. Di Telegram, cari **@BotFather**, kirim `/newbot`, ikuti langkahnya. Kamu akan dapat **token** (bentuknya `123456:ABC...`).
2. Buka bot barumu, tekan **Start**, kirim pesan "halo".
3. Di browser buka: `https://api.telegram.org/botTOKENKAMU/getUpdates`
   Cari tulisan `"chat":{"id":123456789` dan catat angka itu (**chat id**).
4. Buka `index.html` di GitHub (ikon pensil), cari bagian `CONFIG` di paling atas script, isi:
   - `telegramToken` dengan token bot
   - `telegramChatId` dengan chat id
   - `pengirim` dengan namamu (contoh: "Budi")
5. Commit changes, tunggu 1 menit, lalu tes sendiri dulu: buka link, rekam, dan cek apakah suaranya masuk ke Telegram.

## Catatan penting
- Rekaman hanya jalan lewat **https** (GitHub Pages sudah https) dan Rebecca harus menekan **Izinkan** untuk mikrofon. Browser tidak bisa merekam diam-diam, dan memang begitu seharusnya.
- Token bot ada di kode yang bisa dilihat siapa saja di repo public. Pakai bot khusus untuk ini saja, dan setelah ulang tahun selesai kirim `/revoke` ke @BotFather supaya token mati.
- Foto Rebecca ikut terlihat publik kalau repo public. Pakai nama repo yang sulit ditebak, jangan bagikan linknya ke orang lain, dan hapus repo kalau sudah tidak dipakai.
- Kalau pengiriman otomatis gagal (sinyal jelek dan sebagainya), muncul tombol **Kirim ulang**, **Bagikan** (ke WhatsApp dll.), dan **Simpan**, jadi rekamannya tidak hilang.

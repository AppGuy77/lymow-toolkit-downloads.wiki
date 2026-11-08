🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Install-Windows-ta)

# Pasang pada Windows

Windows 10 atau 11, 64-bit. Ini pemasangan yang paling mudah — satu fail, dan ia menyediakan dirinya sebagai
perkhidmatan latar belakang yang sentiasa hidup.

## 1. Muat turun

Daripada **[keluaran terkini](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**,
ambil:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

`.msi` ialah pemasang Windows — satu-satunya yang diterbitkan. Windows Defender tidak mengganggunya.
Pemasang `.exe` yang lebih lama tidak lagi dikeluarkan; pemasangan `.exe` sedia ada berpindah ke `.msi` dengan
sendirinya (lihat **Mengemas kini** di bawah).

## 2. Pasang

Dwiklik `.msi` dan ikut gesaan. Ia memerlukan hak pentadbir, kerana ia
memasang perkhidmatan Windows.

Inilah yang sebenarnya dilakukannya:

| Perkara | Lokasi |
|---|---|
| Fail program | `C:\Program Files\Lymow Toolkit` |
| Data anda (log masuk, peta, sandaran, tetapan) | `C:\ProgramData\Lymow` |
| Log perkhidmatan | `C:\ProgramData\Lymow\logs\service.log` |
| Perkhidmatan Windows | **`LymowToolkit`** — bermula secara automatik semasa but |
| Tembok api | Peraturan masuk untuk **TCP 8787-8789 dan 8792-8799** (papan pemuka: 8787, atau port bebas seterusnya) dan **UDP + TCP 18788-18799** (gambar kamera WiFi untuk pelayar pada PC lain dalam rangkaian anda), supaya telefon dan PC lain pada Wi-Fi anda boleh mencapainya *(v2.9)* |
| Pintasan | Desktop: **Lymow Toolkit** (membuka papan pemuka). Menu Mula: **Lymow Toolkit** dan **Lymow Toolkit — Read Me**. Folder Startup: **Lymow Tray**, jadi dulang bermula apabila anda log masuk ke Windows |

Ia disertakan dengan Python, `go2rtc` (kamera langsung) dan `cloudflared` sendiri — anda tidak perlu memasang apa-apa lagi.

## 3. Bukanya

Dwiklik pintasan **Lymow Toolkit**, atau layari:

```
http://localhost:8787
```

Kemudian ikuti **[Permulaan Pertama dan Log Masuk](First-Run-and-Sign-In-ms)**.

Dari **telefon atau PC lain** pada Wi-Fi yang sama, gunakan alamat LAN komputer itu —
jalankan `ipconfig` dalam PowerShell dan gunakan **IPv4 Address**, cth. `http://192.168.1.50:8787`.
Lihat **[Akses Jauh dan Telefon Anda](Remote-Access-and-Phone-ms)**.

## Ikon dulang sistem

**Lymow Tray** ialah pengurus dulang sistem yang kecil — ia bermula apabila anda log masuk ke Windows dan membolehkan anda memulakan,
menghentikan dan memulakan semula perkhidmatan, serta membuka papan pemuka, tanpa menyentuh konsol Services.
Ia hanya panel kawalan: **Toolkit terus berjalan sama ada dulang dibuka atau tidak**,
kerana kerja sebenar dilakukan oleh perkhidmatan `LymowToolkit`.

## Pastikan ia terus berjalan

Pemotongan berjadual, pelindung keselamatan dan rakaman sejarah semuanya berjalan dari komputer ini.
Perkhidmatan itu mengendalikannya secara automatik — ia bermula semasa but dan terus berjalan **tanpa tetingkap
terbuka dan tanpa tab pelayar terbuka**. Cuma jangan matikan komputer pada masa anda telah menjadualkan
pemotongan, dan jangan biarkan ia tidur. (Mesin yang tidur tidak akan menjalankan jadual.)

## Mengurus perkhidmatan secara manual

Jika anda perlu, dalam PowerShell **dengan hak pentadbir (elevated)**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Log terletak di `C:\ProgramData\Lymow\logs\service.log`.

## Mengemas kini

Muat turun `.msi` yang lebih baharu dan jalankannya — pasang terus di atas yang sedia ada, mana-mana versi di atas
mana-mana versi lain. Log masuk, peta dan tetapan anda dalam `C:\ProgramData\Lymow` dikekalkan. Lihat
**[Mengemas kini](Updating-ms)**.

> **Datang daripada binaan `.exe` lama?** Jalankan sahaja `.msi` (atau tekan **Kemas Kini Sekarang**, yang memuat turunnya). Ia
> mengambil alih perkhidmatan `LymowToolkit` dan folder pemasangan yang sama serta membuang entri `.exe` lama daripada
> Add/Remove Programs (Tambah/Alih Keluar Program); data anda dikekalkan. Tidak perlu menyahpasang dahulu.

## Menyahpasang

Tetapan → Apl → **Lymow Toolkit** → Nyahpasang. Lihat **[Menyahpasang](Uninstalling-ms)** —
termasuk cara memadam data anda yang disimpan, yang sengaja dibiarkan oleh penyahpasang.

## Ada masalah?

- **Halaman tidak dimuatkan / “tidak dapat mencapai tapak ini”** → perkhidmatan mungkin tidak berjalan. Semak
  `Get-Service LymowToolkit`, dan lihat **[Penyelesaian Masalah](Troubleshooting-ms)**.
- **Berfungsi pada PC ini tetapi tidak dari telefon anda** → tembok api atau alamat IP salah.
  **[Penyelesaian Masalah](Troubleshooting-ms)** menerangkan kedua-duanya langkah demi langkah.

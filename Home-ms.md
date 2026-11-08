🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt) · [🇨🇳 简体中文](Home-zh) · [🇵🇱 Polski](Home-pl) · [🇭🇷 Hrvatski](Home-hr) · [🇸🇮 Slovenščina](Home-sl) · [🇳🇴 Norsk bokmål](Home-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Home-ta)

# Wiki Lymow Toolkit

Papan pemuka pendamping percuma untuk pemotong rumput robot **Lymow One**. Anda menjalankannya pada komputer anda
sendiri, log masuk dengan **akaun Lymow anda sendiri**, dan ia mengawal pemotong rumput sebenar anda — malah ia
melakukan banyak perkara yang tidak dapat dilakukan oleh aplikasi rasmi: penjadual sebenar, kalendar sejarah pemotongan,
peta kesegaran bagi setiap zon, peta haba RTK dan pautan radio, serta pelindung keselamatan yang menjeda dan
memulihkan pemotong rumput dengan sendirinya.

> **Projek komuniti bebas — tidak bergabung dengan, tidak diiktiraf dan tidak disokong oleh Lymow.**
> “Lymow” dan “Lymow One” digunakan hanya untuk menerangkan produk yang digunakan bersamanya.

**[⬇️ Muat turun keluaran terkini](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**

---

## ⚠️ Sebelum anda bermula

Perisian ini mengawal **mesin sebenar dengan bilah yang berputar**, dan ia disediakan **tanpa sebarang
waranti**. Sila baca **[Keselamatan dan Penafian](Safety-and-Disclaimer-ms)** — ia ringkas.

---

## Jalankannya dalam 5 minit

1. **Pasangnya** — pilih platform anda di bawah.
2. **Buka papan pemuka** dalam pelayar, biasanya `http://localhost:8787` (atau
   `http://<that-computer's-IP>:8787` dari telefon anda).
3. **Tetapkan kata laluan papan pemuka**, kemudian **log masuk dengan akaun Lymow anda** — e-mel dan
   kata laluan yang sama (atau akaun Google) yang anda gunakan dalam aplikasi Lymow rasmi.
4. **Biarkan ia berjalan.** Penjadualan, pelindung keselamatan dan rakaman sejarah semuanya berjalan *dari
   komputer anda*. Tab pelayar **tidak** perlu kekal terbuka — tetapi program itu memang perlu
   berjalan. Setiap pemasang boleh menyediakannya sebagai perkhidmatan latar belakang yang sentiasa hidup.

Panduan penuh: **[Permulaan Pertama dan Log Masuk](First-Run-and-Sign-In-ms)**

---

## Panduan pemasangan

| Platform | Panduan | Apa yang anda muat turun |
|---|---|---|
| 🪟 **Windows 10/11** | **[Pasang pada Windows](Install-Windows-ms)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel atau Apple Silicon) | **[Pasang pada macOS](Install-macOS-ms)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Pasang pada Linux](Install-Linux-ms)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (mana-mana OS, NAS, Pi) | **[Pasang dengan Docker](Install-Docker-ms)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Pasang Aplikasi Home Assistant (Add-on)](Install-Home-Assistant-ms)** | Repositori gedung aplikasi |
| 🌐 **Dalam talian** (tiada komputer yang sentiasa hidup) | **[Jalankan Toolkit dalam talian (Northflank)](Install-Northflank-ms)** | Templat Northflank |

Juga: **[Mengemas kini](Updating-ms)** · **[Menyahpasang](Uninstalling-ms)**

---

## Mod Armada (v2)

Menjalankan dua atau lebih pemotong rumput sebagai satu: **[Mod Armada](Fleet-Mode-ms)** — lokasi, peta armada, kawalan
armada, tab bagi setiap pemotong rumput, Kalendar armada, grid kamera dan tetapan siaran.

## Menggunakannya — enam tab

Papan pemuka mempunyai enam tab. Setiap satu mempunyai halamannya sendiri di sini:

| Tab | Kandungannya |
|---|---|
| 📊 **[Ikhtisar](Overview-Tab-ms)** | Status langsung, peta, tindanan, dan kawalan Potong / Jeda / Dok |
| 📷 **[Kawalan jauh](Remote-Tab-ms)** | Kamera langsung, pandu sendiri, putaran bilah, lampu, pautan kamera WiFi / 4G, Sunting Peta |
| 🗓️ **[Kalendar dan Penjadualan](Calendar-and-Scheduling-ms)** | Kalendar sejarah pemotongan, kesegaran, dan penjadual |
| 📜 **[Data Lanjutan](Advanced-Data-Tab-ms)** | Log peristiwa, diagnostik, log RTK, eksport |
| ⚙️ **[Tetapan](Settings-Tab-ms)** | Pelindung keselamatan, sandaran peta, akaun, lampu malam, **zon waktu**, unit, akses jauh |
| ⬆️ **[Kemas kini](Updating-ms)** | Semak kemas kini, kemas kini automatik, undur versi |

## Lebih mendalam

- **[Tetapan Pemotongan Diterangkan](Cutting-Settings-Explained-ms)** — ketinggian, kelajuan, corak, urutan
  potongan, jarak, dan satu peraturan yang menentukan sama ada sesuatu tetapan adalah bagi setiap zon atau global.
- **[Peta, Zon dan Sandaran](Maps-Zones-and-Backups-ms)** — namakan semula zon, potong merentas dua peta,
  sandar dan pulihkan, salin peta ke pemotong rumput kedua.
- **[Peta Haba RTK dan Pautan](RTK-and-Link-Heat-Maps-ms)** — cari kawasan tanpa isyarat, tentukan lokasi pangkalan RTK
  anda, dan kesan keciciran rawak secara automatik.
- **[Pelindung Keselamatan dan Pemulihan Automatik](Safety-Guards-and-Auto-Recovery-ms)** — apa yang menjeda
  pemotong rumput, apa yang mengosongkan ralat untuk anda, dan apa yang sengaja tidak dilakukannya.
- **[Akses Jauh dan Telefon Anda](Remote-Access-and-Phone-ms)** — pautan kekal, kod QR, dan cara
  menambahkannya ke skrin utama anda seperti aplikasi.

## 📖 Glosari terbina dalam

Setiap istilah dalam aplikasi ditakrifkan **di dalam aplikasi** — ketik **📖** di sebelah versi. Ia dikumpulkan
mengikut tab, boleh dicari, menghuraikan setiap singkatan, menerangkan fungsi setiap pilihan tetapan, dan merangkumi
kesemua 152 kod ralat dan amaran pemotong rumput. Ia dibuka pada tab yang sedang anda lihat.

## Apabila ada yang tidak kena

- **[Pemberitahuan Tolak](Push-Notifications-ms)** — pemberitahuan pada skrin kunci tanpa aplikasi dan tanpa Home Assistant, melalui pelayar telefon itu sendiri
- **[Penyelesaian Masalah](Troubleshooting-ms)** — mulakan di sini.
- **[Soalan Lazim](FAQ-ms)** — soalan yang paling kerap ditanya.
- **[Melaporkan Pepijat dan Isu Keselamatan](Reporting-Bugs-and-Security-ms)** — cara melaporkan, dan apa yang
  tidak boleh sekali-kali ditampal di tempat awam.
- **[Sejarah Keluaran](Release-History)** — apa yang berubah, terbaharu dahulu.

---

## ☕ Derma

Jika Toolkit berguna kepada anda, anda boleh menyokong pembangunannya di
**<https://ko-fi.com/lymow_toolkit>**.

Ia percuma dan akan sentiasa percuma — derma amat dihargai, tetapi tidak pernah diharapkan.

## Komuniti

👉 **Kumpulan Facebook:** https://www.facebook.com/share/g/1Jc7YfPStf/

Soalan, idea ciri, dan “adakah ini berlaku kepada anda juga?” semuanya sesuai di sana. Laporan pepijat lebih
baik dihantar sebagai [isu](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).

## Terima kasih

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — integrasi Home Assistant
untuk Lymow One, yang membantu projek ini bermula. Terima kasih banyak kepada projek itu dan pengarangnya.

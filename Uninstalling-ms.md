🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt) · [🇨🇳 简体中文](Uninstalling-zh) · [🇵🇱 Polski](Uninstalling-pl) · [🇭🇷 Hrvatski](Uninstalling-hr) · [🇸🇮 Slovenščina](Uninstalling-sl) · [🇳🇴 Norsk bokmål](Uninstalling-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Uninstalling-ta)

# Menyahpasang

Setiap platform memisahkan **membuang program** daripada **memadam data anda** (log masuk, sandaran
peta, tetapan, sejarah). Membuang program sengaja membiarkan data anda, jadi pemasangan semula
menyambung dari tempat anda berhenti. Memadam data ialah langkah berasingan yang disengajakan — dan
ia **tidak boleh dibuat asal**.

> **Menyahpasang Toolkit tidak menyentuh pemotong rumput anda.** Peta, zon dan tetapan
> pemotong rumput itu sendiri disimpan pada pemotong rumput dan dalam akaun Lymow anda. Jadual yang anda cipta *dalam Toolkit*
> berhenti berjalan, kerana ia dijalankan dari komputer anda — tetapi mana-mana jadual yang anda buat dalam aplikasi
> Lymow rasmi tidak terjejas.

## Windows

1. Tetapan → **Apl** → **Lymow Toolkit** → **Nyahpasang**.

Ini menghentikan dan membuang perkhidmatan `LymowToolkit`, fail program, pintasan dan
peraturan tembok api.

2. Untuk turut memadam data anda — **tidak boleh dibuat asal**:

```
C:\ProgramData\Lymow
```

Padam folder itu. Penyahpasang sengaja mengekalkannya.

## macOS

Sejak **v1.44.0** macOS memasang perkhidmatan latar belakang dan aplikasi Desktop, jadi menyahpasang memerlukan
`sudo` — dan mesti dijalankan dari **folder pemasangan sebenar**, iaitu `/usr/local/lymow-toolkit` jika
pemasang memindahkan dirinya ke sana semasa pemasangan.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Kemudian padam folder pemasangan itu sendiri.

Melangkau `uninstall.sh` meninggalkan perkhidmatan latar belakang di tempatnya: ia ditetapkan untuk memulakan semula dirinya, jadi
ia akan terus bermula pada setiap but daripada folder yang telah anda padam.

Pada **versi lama** (sebelum v1.44.0) tiada perkhidmatan — `bash uninstall.sh` tanpa `sudo`
sudah memadai, dan anda hanya perlu memadam folder `lymow-mac`.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Kemudian buang folder `lymow-ubuntu` jika anda mahu ia hilang sepenuhnya.

## Docker

Hentikan dan buang bekas berserta imej yang dibinanya:

```bash
docker compose down --rmi all
```

Folder **`./data`** anda tidak disentuh oleh langkah itu. Untuk turut memadam log masuk, peta dan
tetapan yang disimpan — **tidak boleh dibuat asal**, dan `docker compose down` sengaja *tidak* melakukannya untuk anda:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Untuk permulaan yang benar-benar bersih, kosongkan juga lapisan binaan yang dicache:

```bash
docker builder prune
```

## Home Assistant

Pada halaman aplikasi Lymow Toolkit, klik **Uninstall** (Nyahpasang). Ini membuang aplikasi dan datanya sekali gus.

Untuk turut berhenti menjejak repositori: **Settings → Apps → Install app → ⋮ → Repositories** →
buang `https://github.com/AppGuy77/lymow-toolkit-downloads`.

*(Home Assistant 2026.2 menamakan semula **Add-ons** kepada **Apps**. Pada versi lama, menu itu ialah
**Settings → Add-ons → Add-on Store → ⋮ → Repositories**.)*

## Membuat sandaran dahulu

Jika ada kemungkinan anda akan kembali, perkara yang paling berbaloi disimpan ialah **sandaran peta** anda. Dalam
**[Tetapan](Settings-Tab-ms)** → Peta, gunakan **Sandarkan pemotong rumput yang bersambung** untuk menyimpan titik pemulihan awan
bagi setiap peta sebelum anda memadam apa-apa — ia kekal dalam akaun anda dan boleh dipulihkan kemudian,
malah ke pemasangan baharu. Lihat **[Peta, Zon dan Sandaran](Maps-Zones-and-Backups-ms)**.

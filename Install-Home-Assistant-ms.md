🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt) · [🇨🇳 简体中文](Install-Home-Assistant-zh) · [🇵🇱 Polski](Install-Home-Assistant-pl) · [🇭🇷 Hrvatski](Install-Home-Assistant-hr) · [🇸🇮 Slovenščina](Install-Home-Assistant-sl) · [🇳🇴 Norsk bokmål](Install-Home-Assistant-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Install-Home-Assistant-ta)

# Pasang Aplikasi Home Assistant (Add-on)

Seluruh papan pemuka Toolkit, berjalan sebagai aplikasi Home Assistant. Ini tempat yang sangat sesuai untuknya:
Home Assistant sentiasa hidup, jadi penjadualan, pelindung keselamatan dan rakaman sejarah terus
berfungsi sepanjang masa.

> **Anda memerlukan Home Assistant OS atau Supervised.** Aplikasi (add-on) tidak wujud pada **HA Container**
> atau **HA Core** — pada kedua-duanya, gunakan berkas **[Docker](Install-Docker-ms)** sebagai gantinya. Ia
> aplikasi yang sama.

> ### 📛 “Add-ons” kini dipanggil “Apps”
> Home Assistant **2026.2** (Februari 2026) menamakan semula **Add-ons** kepada **Apps** di seluruh
> antara muka. Cara ia berfungsi tidak berubah langsung — hanya labelnya. Halaman ini menggunakan
> nama baharu, dengan nama lama dalam kurungan. Jika Home Assistant anda lebih lama daripada 2026.2, cari
> **Add-ons** dan **Add-on Store** di mana sahaja anda melihat **Apps** dan **App Store** di bawah.


> **Datang daripada add-on v2 Beta?** Repositori beta sedang ditutup. Tambahkan repositori rasmi di bawah, pasang
> **Lymow Toolkit** daripadanya, kemudian hentikan dan nyahpasang add-on beta. Ia add-on berasingan dengan datanya sendiri, jadi
> log masuk sekali di dalam add-on rasmi — jalankan hanya satu daripada kedua-duanya pada satu masa (kedua-duanya menggunakan rangkaian hos).

## 1. Tambah repositori

1. Dalam Home Assistant, pergi ke **Settings → Apps**, kemudian pilih **Install app**.
   *(Sebelum 2026.2: **Settings → Add-ons → Add-on Store**.)*
2. Buka menu **⋮** (atas kanan) → **Repositories**.
3. Tampal URL ini dan klik **Add**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-downloads
   ```

**Jalan pintas:** [**buka kedai aplikasi pada Home Assistant anda sendiri**](https://my.home-assistant.io/redirect/supervisor_store/)
— pautan itu mengenal pasti alamat instans anda untuk anda, jadi tiada alamat yang perlu ditaip. Ia
juga terus berfungsi apabila Home Assistant mengalihkan sesuatu, iaitu apa yang berlaku dalam
2026.2. Kemudian teruskan dari langkah 2 di atas.

## 2. Pasang

Cari **Lymow Toolkit** dalam senarai kedai — muat semula halaman jika ia tidak muncul serta-merta —
dan klik **Install**.

Aplikasi ini **dimuat turun siap sedia untuk mesin anda** (sejak v2.1.7 ia tidak lagi dibina pada
mesin itu), jadi pemasangan pertama mengambil masa seminit dua pada sambungan yang baik. Home Assistant membuang
imej versi sebelumnya pada setiap kemas kini. Seni bina yang disokong: `amd64`, `aarch64`, `armv7`.

## 3. Mulakan dan bukanya

Klik **Start**, kemudian **Open Web UI**, dan log masuk dengan akaun Lymow anda.

**“Log masuk dengan Google”** dan **“Log masuk dengan Apple”** berfungsi di sini tanpa persediaan tambahan — ia membuka
pelayar pada mesin itu terus di dalam papan pemuka (aplikasi ini disertakan dengan Chromium untuk tujuan ini), anda log masuk ke Google
atau Apple di situ, dan ia selesai dengan sendirinya. Tiada salin/tampal. Untuk Apple, gunakan e-mel dan
kata laluan Akaun Apple anda serta kod 6 digit. Kemudian lihat **[Larian Pertama dan Log Masuk](First-Run-and-Sign-In-ms)**.

> **Pada sistem Home Assistant berkuasa rendah** (Raspberry Pi lama, VM kecil), log masuk Google atau Apple
> boleh menjadi **perlahan atau sukar** — ia menjalankan pelayar sebenar pada mesin itu, dan memori yang terhad atau cakera yang perlahan
> boleh menyebabkannya bergelut. Komputer, Mac atau mesin yang lebih pantas mengendalikannya dengan mudah. Jika log masuk Google
> tidak muncul pada mesin kecil, **log masuk dengan e-mel dan kata laluan anda** sebagai gantinya — ia tidak memerlukan
> pelayar itu langsung.

> **Persediaan kali pertama selepas mengemas kini ke v1.50.0** (keluaran yang menambah panel bar sisi): jika
> panel atau entiti pemotong rumput anda kelihatan salah sejurus selepas kemas kini, buka **Tetapan → Home
> Assistant → Home Assistant & automasi**, matikan **Dayakan Home Assistant & automasi** dengan **peranti pemotong rumput dan entitinya** serta **papan pemuka dan kawasan Lawn** ditandakan, kemudian hidupkannya semula — dan **ulangi ini
> beberapa kali jika perlu** sehingga ia muncul dengan bersih. Ini penyesuaian sekali sahaja selepas perubahan ingress,
> bukan kerosakan pada pemotong rumput anda.

## Perkara yang wajar diketahui

- **Dua cara masuk, kedua-duanya aktif.** Mulai **v1.50.0** Toolkit muncul dalam bar sisi Home Assistant
  (ingress): klik padanya dan ia dibuka di dalam HA, menggunakan log masuk Home Assistant anda — tiada port, tiada kata laluan
  kedua, dan ia berfungsi melalui akses jauh Nabu Casa. Alamat langsung di bawah terus berfungsi
  tepat seperti sebelumnya, dan anda masih memerlukannya untuk satu perkara: pautan QR telefon (telefon yang mengimbasnya
  tidak berada di dalam Home Assistant). Entiti kamera berasingan yang lama ditamatkan mulai v1.50.2 — kamera
  langsung terletak dalam panel Toolkit, dan kemas kini membuang entiti lama itu untuk anda.

- **Port 8787.** Aplikasi ini berjalan pada rangkaian hos Home Assistant itu sendiri, jadi apa sahaja pada
  LAN anda boleh mencapai `http://<home-assistant-ip>:8787` secara langsung — itulah yang membolehkan akses telefon
  berfungsi terus. Jika aplikasi lain sudah menggunakan 8787, Toolkit mengambil port kosong yang seterusnya dan mengekalkannya, dan
  pautannya menunjukkan port sebenar *(v2.9)*. Panel Home Assistant mendapat portnya sendiri daripada Supervisor. Gambar kamera
  WiFi untuk pelayar pada halaman `http://` biasa melalui rangkaian yang sama pada port **18788-18799** (UDP + TCP);
  tiada apa yang perlu dibuka pada Home Assistant OS.
- **Biarkan ia dimulakan.** *Start on boot* dihidupkan secara lalai. Potongan berjadual dan pemulihan
  automatik kerosakan dijalankan daripada aplikasi ini, jadi jika ia dihentikan, semua itu tidak berlaku.
- **Data anda kekal.** Log masuk, tetapan dan sandaran peta disimpan dalam folder data kekal
  aplikasi ini dan kekal selepas setiap kemas kini dan binaan semula.
- **Mahukan entiti juga?** Aplikasi ini ialah papan pemuka Toolkit. Toolkit *juga* boleh menerbitkan
  pemotong rumput anda ke dalam Home Assistant sebagai peranti dengan kira-kira 70 entiti dan butang, dan membina
  papan pemuka untuknya — lihat **[Pemotong Rumput Anda dalam Home Assistant](Home-Assistant-Entities-ms)**. Itu
  berfungsi sama ada Toolkit berjalan sebagai aplikasi ini atau pada mana-mana mesin lain.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** ialah satu lagi cara untuk mendapatkan
  entiti; kesemuanya boleh wujud bersama, dengan satu kaveat di bawah.

> ### ⚠️ Satu sambungan bagi setiap akaun Lymow
> Awan Lymow membenarkan **satu sambungan bagi setiap akaun**. Jika aplikasi telefon rasmi, pemasangan
> Toolkit kedua (contohnya NAS *dan* aplikasi ini), atau integrasi lain log masuk pada
> masa yang sama, ia bergilir-gilir menendang satu sama lain ke luar talian. Toolkit mengesan perkara ini dan menyatakannya
> dengan jelas dalam pengepala (“aplikasi lain sedang menggunakan akaun ini”) dan bukannya berebut
> sambungan — tetapi penyelesaiannya ialah menjalankan **satu** Toolkit sahaja dan menutup aplikasi rasmi apabila anda
> tidak menggunakannya. Lihat **[Penyelesaian Masalah](Troubleshooting-ms)**.

## Kemas kini automatik

Home Assistant menunjukkan butang **Update** pada halaman add-on apabila versi baharu dikeluarkan, dan
Toolkit menunjukkan ⚠️ dalam pengepalanya sendiri.

Untuk mengemas kini tanpa menekan apa-apa, hidupkan **Auto update** pada halaman add-on. **Watchdog**,
di sebelahnya, memulakan semula add-on jika ia berhenti — wajar dihidupkan untuk pemotong rumput yang sedang dipantau.
**v2.8.1 menghidupkan kedua-duanya sekali** untuk anda (Home Assistant mengesahkan perubahan itu), dan tab
Kemas kini Toolkit menunjukkan kedua-dua suis supaya anda boleh mematikannya semula.

Kemas kini add-on ialah tugas Supervisor, yang sudah tahu cara melakukannya dengan selamat, jadi Toolkit
tidak cuba mengemas kini dirinya sendiri di sini.

## Mengemas kini

Apabila versi Toolkit baharu dikeluarkan, Home Assistant menunjukkan butang **Update** pada
halaman aplikasi. Klik padanya — log masuk, tetapan dan sandaran anda dikekalkan.

## Menyahpasang

Halaman aplikasi → **Uninstall**. Ini membuang aplikasi dan datanya. Untuk turut berhenti menjejak
repositori: **⋮ → Repositories** → buang URL itu.

## Ada masalah?

- **Toolkit tidak muncul dalam kedai** → muat semula halaman, kemudian muat semula pelayar. Pastikan
  URL repositori ditambah tepat seperti di atas.
- **Pemasangan atau kemas kini gagal semasa memuat turun** → sambungan yang perlahan atau terputus biasanya
  puncanya. Cuba lagi, dan semak log aplikasi untuk ralat sebenar.
- **Semak kemas kini tidak menunjukkan apa-apa, dan halaman Storage atau Logs Home Assistant sendiri tidak dapat dibuka**
  → cakera Home Assistant mungkin penuh: Home Assistant menolak kemas kini add-on jika ruang kosong kurang daripada 2 GB.
  Buka Toolkit dan lihat **Data Lanjutan → Komputer Toolkit**, yang menunjukkan ruang kosong pada
  cakera itu. Versi sebelum v2.1.7 meninggalkan satu imej bagi setiap kemas kini; tuntut semula ruang itu sekali daripada
  konsol Home Assistant (`login`, kemudian `docker image prune -a -f`), kemudian mulakan semula Home Assistant.
- **Web UI tidak dapat dibuka** → pastikan aplikasi dalam keadaan **Started**, kemudian semak tab **Log** aplikasi itu.

Lebih lanjut dalam **[Penyelesaian Masalah](Troubleshooting-ms)**.

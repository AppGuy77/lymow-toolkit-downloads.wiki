🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt) · [🇨🇳 简体中文](Troubleshooting-zh) · [🇵🇱 Polski](Troubleshooting-pl) · [🇭🇷 Hrvatski](Troubleshooting-hr) · [🇸🇮 Slovenščina](Troubleshooting-sl) · [🇳🇴 Norsk bokmål](Troubleshooting-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Troubleshooting-ta)

# Penyelesaian Masalah

Mulakan di sini. Kebanyakan masalah termasuk dalam salah satu kategori ini.

---

## Peta kelihatan salah, atau pemotong rumput saya tiada padanya

**Sebelum v1.49.1**, jika peta pemotong rumput anda sendiri belum tiba, Toolkit boleh melukis **sandaran
yang anda simpan sebelum ini** — kadangkala berbulan-bulan lamanya — tanpa apa-apa tanda yang menunjukkannya. Ia tidak lagi berbuat demikian:
sandaran hanya digunakan untuk pemulihan. Jika peta tidak dapat ditunjukkan, Toolkit kini memberitahu anda sebabnya
(tidur, menyambung semula, aplikasi lain sedang memegang sambungan awan akaun anda, atau log masuk yang tamat tempoh),
dan apabila ia menunjukkan salinan daripada akaun Lymow anda, ia menyatakan berapa lama usia salinan itu.

**Ikon pemotong rumput yang hilang** pada peta yang selebihnya betul ialah kerosakan berasingan, juga dibaiki dalam v1.49.1:
pemotong rumput yang diletakkan pada titik asal petanya melaporkan kedudukannya dengan cara yang dibuang oleh peta. Jika ikon
masih tiada selepas mengemas kini, peta kini akan menyatakan bahawa tiada kedudukan dilaporkan — sesetengah
pemotong rumput hanya melaporkan kedudukan semasa memotong.

## "Refresh Token has expired" / Toolkit kelihatan bersambung tetapi tiada apa yang berfungsi

Log masuk Lymow anda telah tamat tempoh. Awan Lymow memberikan setiap log masuk jangka hayat kira-kira sebulan, dan
tiada apa-apa di sini yang boleh memanjangkannya.

**Sejak v1.49** Toolkit memberitahu demikian dan menunjukkan skrin log masuk dengan sendirinya, dengan e-mel dan
rantau anda sudah diisi — log masuk dan selesai. Tandakan **Kekal log masuk** semasa anda di situ dan ia
tidak akan bertanya lagi ([cara ia dilindungi](First-Run-and-Sign-In-ms)).

**Pada v1.48.2 dan lebih awal** ia tidak mempunyai cara untuk memberitahu anda: senarai pemotong rumput gagal, butang tidak berbuat apa-apa,
dan penyelesaiannya ialah **Log keluar** (atas kanan) dan log masuk semula — satu-satunya tindakan yang mengosongkan log masuk
yang disimpan.

**Pada v2.8.1** pemotong rumput yang telah tidur (berhenti, tiada apa-apa untuk dirakam) boleh menyembunyikannya semula:
pengepala menunjukkan **luar talian** atau **tidur**, atau **tidak dapat menyambung: CloudAuthExpired**, dan skrin log masuk
tidak pernah muncul. **Sejak v2.8.2** skrin log masuk muncul tidak kira bagaimana Toolkit mengetahuinya — juga melalui
pautan luar, di mana log masuk Google dan Apple dibuka di dalam halaman — dan dengan **Kekal log masuk**,
Toolkit melog masuk anda semula dengan sendirinya, walaupun semasa ia sedang berjalan.

Tiada apa-apa pada pemotong rumput yang terjejas, dan pautan luar rumah anda yang disimpan terus berfungsi, jadi anda boleh log
masuk dari mana-mana sahaja anda berada.

## 🌐 Saya langsung tidak dapat membuka papan pemuka

**1. Adakah ia benar-benar berjalan?**

| Platform | Semak |
|---|---|
| Windows | `Get-Service LymowToolkit` dalam PowerShell — atau gunakan ikon **Lymow Tray** |
| Linux | jalankan `sudo systemctl status lymow` |
| macOS | adakah tetingkap Terminal `./lymow` masih terbuka? |
| Docker | `docker compose ps` dan `docker compose logs --tail 50` |
| Home Assistant | halaman tambahan mesti menunjukkan **Started** (dimulakan) |

**2. Bolehkah hos itu sendiri mencapainya?**

```bash
curl -v http://localhost:8787
```

- **Berfungsi secara setempat, gagal dari peranti lain** → tembok api atau IP yang salah → bahagian di bawah.
- **Gagal secara setempat juga** → semak log:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / tab **Log** tambahan
  - Cari `Uvicorn running on http://0.0.0.0:8787` — jika baris itu tiada, ia tidak pernah
    bermula, dan ralat di atasnya menyatakan sebabnya.

**3. Menggunakan Docker dan ia berfungsi pada `localhost` tetapi ditolak dari telefon anda?**
Hampir pasti anda menggunakan fail compose yang salah. Linux/NAS/Pi menggunakan `docker-compose.yml`;
Docker Desktop macOS/Windows menggunakan `docker-compose.desktop.yml`. Lihat
**[Pasang dengan Docker](Install-Docker-ms)**.

---

## 📱 Berfungsi pada komputer, tetapi tidak dari telefon saya

1. **Alamat yang betul?** Gunakan **IP LAN** komputer, bukan `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · Tetapan Sistem → Wi-Fi → Butiran (macOS).
2. **Wi-Fi yang sama?** Telefon gemar beralih secara senyap ke data selular, atau ke rangkaian tetamu yang
   diasingkan daripada LAN yang lain.
3. **Tembok api** — punca biasa:
   - **Linux:** `sudo ufw status verbose`; jika 8787 tidak dibenarkan:
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
   - **Windows:** terima gesaan Docker/Windows, atau dalam PowerShell yang ditinggikan:
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`
     (Pemasang `.msi` menambah peraturan ini untuk anda — jika anda telah membuangnya, ini memasangnya semula.
     18788-18799 membawa gambar kamera WiFi ke pelayar pada PC lain dalam rangkaian anda.)
   - **macOS:** Tetapan Sistem → Rangkaian → Tembok Api → benarkan sambungan masuk.

---

## 🔑 Masalah log masuk

**Pemotong rumput saya tidak muncul dalam senarai.**
Sembilan daripada sepuluh kali puncanya ialah **rantau yang salah**. Gunakan **Log keluar** → **Log keluar dari peranti ini** dalam pengepala, kemudian log masuk
semula dengan memilih **AS Timur (Ohio) — Amerika**, **Eropah (Ireland)**, **Asia Pasifik (Sydney)**, **Asia Pasifik (Hong Kong)** atau **Asia Pasifik (Singapura)** — mana-mana rantau akaun Lymow anda
dicipta.

**Log masuk dengan Google atau Apple tidak selesai.**
- Melihat dari **telefon atau komputer lain**? Pelayar log masuk berjalan pada **komputer
  toolkit**, jadi pengurus kata laluan telefon anda tidak dapat mengisi secara automatik — taip kata laluan sekali.
- **Apple dari telefon atau komputer lain:** gunakan e-mel dan kata laluan Akaun Apple anda serta
  kod 6 digit. Pilihan **Log masuk dengan iPhone** Apple hanya ditawarkan apabila anda log masuk pada
  komputer toolkit itu sendiri.
- Tetingkap log masuk **tertutup dengan sendirinya** adalah perkara biasa. Kembali ke tab toolkit; anda
  biasanya sudah log masuk.
- Pada **pelayan Linux tanpa paparan**, log masuk menggunakan Chromium pada mesin itu. Jika ia tidak dapat dipasang,
  gunakan **e-mel/kata laluan** sebagai ganti — ia tidak memerlukan semua ini.
- Lihat **[Permulaan Pertama dan Log Masuk](First-Run-and-Sign-In-ms)**.

**Saya terlupa kata laluan papan pemuka saya.**
Gunakan **Lupa kata laluan?** pada skrin kunci. Ia mengosongkan kata laluan supaya anda boleh menetapkan yang baharu, dan demi
keselamatan ia juga melog keluar toolkit daripada akaun Lymow anda — supaya tiada sesiapa dapat mencapai pemotong rumput anda dengan hanya
kata laluan baharu. Anda log masuk ke Lymow semula selepas itu; peta, sandaran dan tetapan anda dikekalkan.

Sehingga anda log masuk semula ke Lymow, potongan berjadual dan pelindung keselamatan dihentikan.

---

## 🔌 "Aplikasi lain sedang menggunakan akaun ini" / ia asyik terputus

**Awan Lymow membenarkan satu sambungan bagi setiap akaun.** Jika aplikasi telefon rasmi, pemasangan
toolkit kedua (contohnya NAS *dan* tambahan Home Assistant), atau integrasi lain log masuk
pada masa yang sama, mereka bergilir-gilir menendang satu sama lain ke luar talian.

Toolkit mengesan perkara ini dan mengendalikannya dengan baik — ia menyatakannya dalam pengepala, mengendur
dan bukannya berebut sambungan, dan merekodkan setiap keterputusan dalam **Log peristiwa**. Arahan
seperti suis lampu bertahan melalui keterputusan singkat dan bukannya gagal.

**Penyelesaiannya:** jalankan **satu** tika toolkit, dan tutup aplikasi Lymow rasmi apabila anda tidak
sedang menggunakannya.

Pengepala juga membezakan **"menyambung semula ke pemotong rumput…"** daripada sambungan melahu yang sihat, jadi anda boleh
membezakan antara masalah sebenar dan keadaan yang hanya senyap.

---

## 🎯 Zon dipotong dengan corak atau tetapan yang salah

Sebelum v1.50.3, memulakan potongan boleh memadamkan sebahagian tetapan zon yang disimpan pada
pemotong rumput secara senyap (pemotong rumput menggantikan tetapan zon sepenuhnya, dan Toolkit hanya menulis sebahagiannya) —
zon bersudut tersuai akan dipotong dengan corak global sebaliknya. v1.50.3 membaiki penulisan itu, tetapi zon
yang sudah terpadam kekal terpadam sehingga ia ditulis semula: **buka tetapan zon itu dan
tekan Simpan sekali**. Log peristiwa kemudian menunjukkan "Tetapan zon dihantar" dan "Tetapan zon disahkan pada
pemotong rumput" dengan semua yang benar-benar akan digunakan oleh zon itu.

## 📷 Kamera tidak mahu bermula

1. **Adakah pemotong rumput sudah bangun?** Pemotong rumput yang berada di dok dan sedang tidur tidak dapat menghidupkan kamera. Bangunkannya, dan cuba
   dengan pemotong rumput **di luar dok**.
2. **Wi-Fi lawan 4G.** Laluan kamera Wi-Fi percuma hanya berfungsi apabila **toolkit berada pada rangkaian
   yang sama dengan pemotong rumput**. Jika dipasang di tempat lain, kamera sentiasa menggunakan **4G — data selular**.
   Baris status memberitahu anda yang mana satu sedang digunakan.

2b. **PENGHALA ANDA MESTI MEMBENARKAN MULTICAST.** Inilah punca paling biasa bagi "kamera Wi-Fi
   tidak pernah bersambung, ia sentiasa beralih ke 4G" — dan ia kelihatan sama seperti kamera yang rosak, pada
   Toolkit **dan** pada aplikasi Lymow rasmi. Kamera Wi-Fi ialah **pautan terus antara
   telefon/PC anda dan pemotong rumput**, dan kedua-duanya mencari satu sama lain menggunakan **multicast** (mDNS). Jika penghala anda
   menyekat atau memangkas multicast antara peranti wayarles, kedua-duanya tidak akan dapat bertemu, jadi gambar tidak pernah
   bermula. Semak perkara ini pada penghala anda (nama berbeza mengikut jenama):

   | Tetapan | Tetapkan kepada |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** (dayakan) |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** (dayakan) |
   | Default IGMP version (versi IGMP lalai) | IGMP v3 |
   | Enable Fast Leave | Enable (dayakan) |

   Contoh yang berfungsi (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **Mematikan IGMP Snooping merosakkan kamera
   Wi-Fi** — ia mesti HIDUP, bersama-sama dengan multicast routing.

   Pastikan juga pemotong rumput dan telefon/PC anda berada pada **rangkaian yang sama** — bukan rangkaian Tetamu atau IoT,
   yang sengaja diasingkan oleh kebanyakan penghala daripada segala-galanya yang lain.

   Tiada apa-apa yang salah dengan pemotong rumput anda atau Toolkit apabila ini berlaku: **4G terus berfungsi** kerana
   ia keluar melalui awan dan bukannya merentasi rangkaian anda sendiri.

2c. **Isyarat Wi-Fi yang LEMAH ialah masalah yang berbeza.** Jika Toolkit menyatakan *"WiFi lemah (… dBm)"*
   dengan bacaan pada atau di bawah **-75 dBm**, tiada tetapan penghala yang akan membantu — Wi-Fi pemotong rumput
   itu sendiri terlalu lemah untuk membawa strim video dari tempat ia berdiri. Dekatkan pemotong rumput, tambah
   titik akses / pemanjang berhampiran laman, atau gunakan 4G untuk kamera. (Telemetri dan arahan adalah
   sangat kecil dan bertahan pada pautan lemah lama selepas video berhenti.)
3. **Memaksanya.** Kawalan **Pautan kamera** (Auto / WiFi / 4G) membolehkan anda memilih. Jika
   pemotong rumput anda hanya berjalan pada selular, tetapkan **4G**. Pilihan itu adalah bagi setiap pemotong rumput dan dikongsi oleh
   tab Kawalan jauh, kamera Ikhtisar dan grid, pada setiap peranti yang anda log masuk.
3b. **Gambar yang ditolak menyatakan sebabnya.** Apabila Toolkit tidak mahu menunjukkan gambar WiFi, status
   menamakan sebabnya — contohnya pemotong rumput belum melaporkan alamatnya sendiri dan
   rekod awan untuknya ialah milik pemotong rumput lain — dan ia mencuba semula dengan sendirinya sebaik sahaja pemotong rumput menjawab.
   Nasihat umum "rangkaian yang sama / multicast" hanya muncul apabila tiada apa-apa yang menjawab langsung.
3c. **"WiFi melalui Toolkit" ialah geganti** (v2.1.8). Apabila jauh dari rumah, melalui Home Assistant atau Nabu Casa, atau apabila
   pautan terus tidak terbentuk, Toolkit mengambil kamera melalui rangkaian rumah anda dan menggeganti kepada anda.
   Jika ia ditolak, status menunjukkan sebab Toolkit sendiri —
   contohnya pemacu data penuh (Toolkit menamakan ruang kosongnya). iPhone yang menunjukkan **"Ketik untuk
   memulakan gambar langsung"** bermaksud telefon itu sendiri menyekat main automatik (Mod Kuasa Rendah): ketik padanya. PC
   Windows, iPhone atau iPad pada halaman `http://` biasa menyahkod geganti dengan penyahkod Toolkit sendiri di dalam halaman
   *(v2.9)*, melalui sambungan yang sama dengan halaman — tiada port tambahan untuk dibuka.
4. **Ia mencuba semula sekali dengan sendirinya** pada 4G, kemudian menyatakan dengan jelas bahawa ia tidak dapat bermula dan bukannya
   berpusing tanpa henti. Suapan yang terputus di tengah-tengah strim menyatakan **"Pautan hilang · menunggu…"**.
5. **Pada macOS atau Linux, sebelum v1.44.0, kamera Wi-Fi langsung tidak pernah berfungsi.** Komponen yang
   diperlukannya (ffmpeg) tidak dipasang, jadi ia secara senyap beralih ke **4G — data selular**, pada setiap
   sesi. Mengemas kini membaikinya — dan sejak v1.50.2 ffmpeg tidak digunakan langsung: kamera Wi-Fi berjalan pada
   pembantu yang jauh lebih kecil (go2rtc) yang dipasang oleh pemasang untuk anda, dan ia memberitahu anda jika tidak dapat.
6. **Pada macOS, pasang dengan `sudo`.** Tanpanya Toolkit berjalan sebagai aplikasi latar belakang biasa,
   dan macOS menyekat aplikasi sedemikian daripada mencapai peranti pada rangkaian anda sendiri — kamera gagal dengan
   **"No route to host"** walaupun pemotong rumput boleh dicapai. Lihat
   **[Pasang pada macOS](Install-macOS-ms)**.

Sejak v1.44.0 Toolkit menyatakan *mengapa* kamera gagal dan bukannya sentiasa menyalahkan Wi-Fi — komponen
yang hilang, pemotong rumput yang tidak dapat dicapai dan strim yang ditolak kini dipaparkan secara berbeza.

Lihat **[Tab Kawalan jauh](Remote-Tab-ms)**.

---

## 🌍 Kod QR hanya menunjukkan alamat IP tempatan saya

Skrin telefon menunjukkan `http://192.168.x.x:8787` dan pautan luar rumah tidak pernah muncul.

Pautan luar memerlukan program pembantu kecil. Ia disertakan pada Windows, Docker dan Home Assistant,
dan dimuat turun apabila anda memasang pada **Linux atau macOS** — jadi jika muat turun itu tidak selesai, akses
luar tidak akan dapat bermula. Sebelum **v1.46.3** tiada apa-apa yang menyatakannya, dan itulah yang menyebabkan ia kelihatan seperti
pautan itu hanya perlahan.

**Kemas kini ke v1.46.3 atau lebih baharu.** Toolkit memasang pembantu itu sendiri semasa dimulakan dan setiap kali anda
menghidupkan semula akses luar, menyemak bahawa ia berfungsi sebelum menggunakannya, dan skrin telefon kini memberitahu anda
sama ada ia sedang dimuat turun atau mengapa ia tidak dapat bermula. Tiada apa-apa yang perlu dipasang secara manual.

Dua perkara lain yang patut disemak: anda mesti **log masuk ke akaun Lymow anda** supaya pautan itu
dicipta, dan suis **Akses luar** (di sebelah butang QR) mesti hidup. Butiran penuh dalam
**[Akses Jauh dan Telefon Anda](Remote-Access-and-Phone-ms)**.

---

## 🔁 Tanda Akses luar berkelip antara Memulakan dan Perkhidmatan tidak berjalan

Tanda di sebelah suis **Akses luar** bertukar-tukar antara ⌛ Memulakan dan ❌ Perkhidmatan tidak berjalan setiap
beberapa saat, namun alamat mower-xxxx masih dibuka pada telefon anda.

Sebelum **v2.7.0** geganti hanya menyimpan satu kunci bagi setiap akaun Lymow. Dengan dua toolkit log masuk ke akaun
yang sama — tambahan Home Assistant dan PC, atau PC baharu semasa yang lama masih berjalan — setiap satu menendang
yang lain keluar dari geganti kira-kira setiap 30 saat, dan alamat anda terus berfungsi daripada mana-mana yang memegangnya pada
saat itu. Toolkit yang berkelip ialah yang sedang ditolak.

**Kemas kini ke v2.7.0 atau lebih baharu.** Kedua-dua toolkit kini kekal berdaftar, dan tanda itu menyatakan apa yang sebenarnya
berlaku: **Kunci ditolak oleh geganti — mendaftar semula** pulih dengan sendirinya dalam kira-kira 30 saat; **Alamat
digunakan oleh Toolkit lain pada akaun ini** bermaksud toolkit yang satu lagi memegang alamat anda (hanya satu boleh memegangnya pada satu
masa, dan yang ini menyemak semula setiap 30 saat); **Geganti tidak dapat dicapai** bermaksud komputer ini tidak dapat mencapai
pelayan geganti sekarang. Jika anda hanya berniat menjalankan satu toolkit, log keluar daripada — atau nyahpasang — yang tidak
lagi anda gunakan. Butiran penuh dalam **[Akses Jauh dan Telefon Anda](Remote-Access-and-Phone-ms)**.

---

## 🗓️ Potongan berjadual tidak berjalan

Mengikut kemungkinan:

1. **Toolkit tidak berjalan** — komputer dimatikan, tidur, perkhidmatan dihentikan, bekas tidak berjalan.
   Jadual dicetuskan dari *komputer anda*. Inilah punca nombor satu.
2. **Zon waktu** — **Tetapan → Zon waktu** (bahagiannya sendiri sejak v1.45.0); jadual dicetuskan pada
   waktu tempatan itu, bukan zon waktu pelayar atau mesin yang mengehos Toolkit.
3. **Pemotong rumput tidak dapat bermula** — berada di dok dengan kerosakan, bateri rendah, atau hujan dengan "Potong semasa hujan"
   dimatikan.
4. **Tugas berantai pada hari yang sama** masih menunggu potongan sebelumnya selesai.
5. **Perebutan sambungan** — lihat bahagian di atas.

**Log peristiwa** dalam **[Data Lanjutan](Advanced-Data-Tab-ms)** menyatakan punca yang mana satu.

---

## 🌱 Kesegaran / Kalendar kelihatan salah atau perlahan

**Ia mengambil sedikit masa pada pembukaan pertama.** Ia sedang membaca sejarah potongan **sebenar** anda daripada awan
Lymow, halaman demi halaman. Ia mula bersedia sebaik sahaja anda bersambung dan menyimpan cache selepas itu. Membiarkan
toolkit berjalan memastikan ia sentiasa sedia.

**Zon yang telah saya potong masih merah.** Kesegaran hanya mengira zon yang dilaporkan dipotong oleh potongan yang **selesai** —
ia tidak pernah meneka. Potongan yang terganggu, atau potongan yang tidak melaporkan senarai zon,
tidak mewarnakan apa-apa. Ini disengajakan: hijau yang terlalu optimistik lebih buruk daripada merah yang lapuk.

**Semuanya hijau / semuanya merah.** Semak ambang hari anda dalam
**[Tetapan](Settings-Tab-ms)**, dan cuba togol **Lanjutan** (yang menggabungkan setiap pemotong rumput pada
akaun). Jika ia masih jelas salah, itu patut
[dilaporkan](Reporting-Bugs-and-Security-ms).

---

## 🖌️ Cat kawasan dipotong kelihatan salah

- **Hampir tiada apa-apa dicat, walaupun kemajuan menunjukkan 50-60%?** Itu pepijat, dibaiki dalam
  **v1.45.1** — [kemas kini](Updating-ms). Sebelum itu Toolkit melukis laporan pemotong rumput sebagai jejak
  titik yang nipis dan bukannya kawasan yang diterangkannya, jadi hanya jalur sempit yang terisi dan
  laman terbuka kelihatan tidak disentuh.
- **Cat kelihatan jauh lebih nipis berbanding dahulu?** Itu disengajakan, sejak **v1.45.2**. Dahulu ia
  dilukis kira-kira empat kali terlalu lebar — jalur kira-kira 1.7 m lebar untuk pemotong rumput yang memotong 16 inci (kira-kira 40 cm) — yang
  menutup jurang. Ia kini dilukis pada lebar potongan sebenar pemotong rumput, jadi jalur yang terlepas dan pertindihan kelihatan
  dengan jujur. Kawasan dipotong yang terisi itu sendiri tidak berubah; ia datang terus daripada pemotong rumput.
- **Hijau di mana-mana kecuali beberapa tompok di dalam zon?** Tompok itu betul — pemotong rumput
  melaporkan bahagian yang terpaksa dilangkaunya (halangan, tanah yang tidak dapat dicapainya), dan Toolkit menunjukkannya
  dan bukannya berpura-pura zon itu penuh.
- **Zon yang selesai kini menunjukkan jurang di mana dahulunya hijau penuh?** Itu disengajakan, sejak
  **v1.48.2**. Dahulu, menyelesaikan zon mengisi seluruh bentuknya, yang mengecat tanah yang
  tidak pernah dicapai oleh pemotong rumput. Peta kini hanya menunjukkan apa yang dilaporkan dipotong oleh pemotong rumput, jadi
  zon yang selesai boleh kelihatan bertompok — dan di mana ia bertompok, laman juga bertompok.
- Ia menunjukkan **sesi potongan semasa** dan **dipadam secara automatik apabila potongan baharu bermula** —
  dari toolkit, aplikasi rasmi, atau jadual.
- **Butang 🗑️** memadamnya secara kekal sehingga anda memotong semula; pemadaman itu kekal selepas dimulakan semula.
- Mematikan togol **Dipotong** hanya **menyembunyikannya** — rakaman diteruskan.
- Pengecatan hanya berlaku di mana pemotong rumput benar-benar memotong, jadi saluran kelihatan biru dan kawasan larangan
  kekal kosong. Itu betul, bukan pepijat.

---

## ⏸️ Pemotong rumput asyik menjeda (atau tidak pernah menjeda)

**Ia sentiasa menjeda di satu tempat.** Tempat itu memberitahu anda sesuatu yang sebenar — semak
**[Haba pautan dan Haba ketepatan](RTK-and-Link-Heat-Maps-ms)** untuknya. Jika pemotong rumput benar-benar menjejak
dengan baik di situ menggunakan kameranya, tetapkan zon atau saluran itu kepada **Hanya apabila terputus sepenuhnya (abaikan lemah)** atau **Jangan jeda
di sini** (pelindung pautan), atau berikan had ketepatan yang lebih longgar. Tetapkannya untuk *tempat itu*, bukan secara global.

**Ia menjeda sebaik sahaja potongan bermula, walaupun "Langkau berhampiran dok" ditetapkan.** Dibaiki dalam v1.41. Dua
kerosakan berasingan: tetapan itu tidak pernah digunakan di dok, dan nilai pelindung ketepatan tidak pernah
disimpan, jadi ia diset semula kepada 0 pada setiap sambungan semula dan mula semula. Kemas kini, kemudian semak semula bahawa nilai itu masih ada
selepas dimulakan semula.

**Ia tidak mahu meninggalkan dok.** Jika dok terletak di garaj, bangsal, atau rapat dengan rumah,
kunci kedudukan dan pautan radio kedua-duanya lemah di situ. Sejak v2.14.11 pelindung ketepatan melangkau saluran dok dan
pemanduan keluar sehingga kunci baik yang pertama dengan sendirinya; untuk apa-apa yang lebih jauh, atau untuk pelindung pautan, naikkan **Langkau
berhampiran dok** — kedua-dua pelindung mempunyai tetapan ini, sehingga 15 m.

**Saya menyambungnya dan ia terus menjeda semula.** Sebelum v2.14.11 pelindung RTK menjeda pemotong rumput yang baru anda sambung
semasa kunci masih lemah — termasuk dari aplikasi rasmi. Sejak v2.14.11 Sambung membuatkan pelindung berundur sehingga isyarat
baik semula; kemas kini.

**Ia menjeda beberapa saat selepas meninggalkan dok dengan "GPS sahaja" pada skrin, dan aplikasi rasmi menunjukkan
Terkunci.** Sebelum v2.2.2 pelindung ketepatan menilai bendera kedudukan pemotong rumput sahaja, dan bendera itu
menunjukkan GPS sahaja selama 5 hingga 30 saat selepas setiap pelepasan dari dok sedangkan penerima RTK kekal Terkunci pada
ketepatan sentimeter. Sejak v2.2.2 keputusan datang daripada kedua-dua bacaan, jadi kemas kini. Jika ia masih
berlaku, buka log RTK: baris dengan **Kualiti kunci** 1 dan **RTK** 2 ialah gangguan sekejap itu, yang disahkan oleh
penerima; baris dengan **Kunci** 0 atau 1 dan **RTK** 0 ialah kehilangan kunci sebenar di tempat itu.

**Saya menetapkan had yang longgar dan ia masih menjeda.** Pada versi sebelum v1.39, bacaan yang sangat lemah menyebabkan
toolkit menimbang sebahagian besar kawasan sekali gus dan menggunakan had paling ketat yang ditemuinya di mana-mana, jadi
had longgar yang ditetapkan untuk tempat itu tidak akan pernah berkuat kuasa. Kemas kini. Semak juga bahawa tiada apa-apa yang *bertindih*
dengan tempat itu mempunyai tetapan yang lebih ketat — yang paling ketat sentiasa menang.

**Ia tidak pernah menjeda.** Sahkan suis utama pelindung itu hidup dalam tetingkap ⚙️, dan bahawa toolkit
benar-benar berjalan — pelindung hanya berfungsi semasa ia berjalan.

**Jeda rawak, kedua-dua pelindung RTK dimatikan, tiada apa-apa daripada aplikasi rasmi, Sambung sentiasa berfungsi.** Itulah
peraturan rintangan. Pemotong rumput melaporkan "tersangkut — melepaskan diri" setiap kali ia berundur dan berpusing untuk melepasi
sesuatu, dan setiap versi sebelum v2.2.3 menjedanya sebaik sahaja keadaan itu muncul — memotong
gerakan yang sepatutnya diselesaikan oleh pemotong rumput sendiri — dan dengan Auto-sambung dimatikan, ia kemudian kekal Dijeda tanpa
kod kerosakan (jadi tiada pemberitahuan aplikasi). Tempat RTK lemah memburukkannya: pemotong rumput lebih banyak menyimpang dan tergelincir
di situ. Sejak v2.2.3 peraturan itu memberi pemotong rumput **30 saat** untuk membebaskan dirinya dahulu, seperti yang dilakukan oleh
aplikasi rasmi. Kemas kini, kemudian buka log peristiwa: setiap baris **Pemotongan dijeda** (🟡) menyatakan **siapa yang menjedanya**
— Toolkit (dan peraturan, pelindung atau butang yang mana), atau "TIDAK diarahkan oleh Toolkit", yang bermaksud
pemotong rumput menjeda dirinya sendiri atau aplikasi lain yang melakukannya. Sejak v2.8.0 setiap permulaan (🟢) dan sambungan (🟣) menyatakan perkara yang sama. Baris itulah perkara pertama yang perlu dibaca untuk sebarang jeda yang anda tidak
jangkakan.

## 🎮 Kawalan jauh menamatkan potongan saya

Dibaiki dalam v1.41. Meninggalkan kawalan manual dahulunya membatalkan potongan dan membuang kemajuannya. Kini ia
**menjeda** potongan, jadi anda tekan **Sambung** dan ia meneruskan.

Sejak v2.2.3 jeda itu hanya berlaku apabila pemotong rumput benar-benar berada di bawah kawalan jauh. Tindakan berhenti, dok dan batal
Home Assistant juga mengeluarkan pemotong rumput daripada mod kawalan jauh untuk memastikannya, dan sebelum v2.2.3 langkah
itu menjeda pemotong rumput yang hanya sedang memotong. Log peristiwa menyatakan sama ada **Meninggalkan kawalan jauh — potongan dijeda (tidak dibatalkan), tekan Sambung**
atau **Meninggalkan kawalan jauh — potongan tidak dijeda**.

**Sejak v2.8.2** hanya meninggalkan **tab Kawalan jauh** yang mengeluarkan pemotong rumput daripada kawalan jauh — beralih antara
tab lain tidak lagi berbuat demikian, jadi pemotong rumput yang sedang dipandu seseorang dari aplikasi rasmi dibiarkan. Pemotong rumput yang
diletakkan oleh Toolkit dalam kawalan jauh dan kemudian ditinggalkan (halaman ditutup, telefon dikunci, rangkaian terputus)
dikeluarkan daripadanya selepas kira-kira seminit: **Meninggalkan kawalan jauh — tiada yang memandunya atau menonton kameranya (halaman yang mengawalnya sudah tiada)**,
dan potongan yang sedang berjalan dijeda, tidak pernah dibatalkan.

## 🔒 "Semakan kemas kini gagal — certificate verify failed"

Dibaiki dalam **v1.48.2**. Jika anda menggunakan versi yang lebih awal, anda perlu mengemas kini secara manual sekali (dapatkan
pemasang daripada [keluaran terkini](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest));
selepas itu, kemas kini dalam aplikasi berfungsi seperti biasa.

Toolkit boleh log masuk, menunjukkan pemotong rumput anda dan berjalan dengan sempurna, namun gagal menyemak atau memasang
kemas kini dengan ralat sijil — dan mesejnya sendiri secara tidak membantu mencadangkan bahawa antivirus atau proksi
yang bersalah. Biasanya kedua-duanya tidak. Bahagian Toolkit yang berbeza menyemak sijil internet
berdasarkan senarai yang berbeza, dan bahagian yang mengendalikan kemas kini menggunakan senarai yang kosong pada sesetengah pemasangan.
Setiap sambungan kini menggunakan senarai disahkan yang sama, **ditambah kepada apa sahaja yang sudah dipercayai oleh
komputer anda**, jadi tiada apa-apa yang berfungsi sebelum ini akan berhenti berfungsi.

Jika tempat kerja atau antivirus anda benar-benar memeriksa sambungan selamat, sijilnya tiada dalam
senarai standard sesiapa pun. Simpan sijil itu ke fail dan tetapkan **`LYMOW_CA_BUNDLE`** kepada laluannya:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` kemudian mulakan semula
  perkhidmatan Lymow.
- **Linux/macOS:** tambah `LYMOW_CA_BUNDLE=/path/to/root.pem` pada persekitaran perkhidmatan dan mulakannya semula.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem` dengan fail itu di dalam `./data` yang dilekapkan.

Jika fail itu tidak dapat dibaca, Toolkit menyatakannya dan bukannya mengabaikannya secara senyap.

---

## ⚙️ Tetapan tidak kekal

- **Tetapan peta memerlukan pemotong rumput yang melahu.** Sudut potongan, jarak laluan, urutan potongan, pusingan perimeter dan
  yang seumpamanya ditulis ke dalam peta, dan pemotong rumput tidak boleh sedang memotong.
- **Semak di mana anda menyimpan.** Tiada apa-apa dipilih = **semua zon**. Zon dipilih = Simpan bertanya
  **Zon terpilih** (hanya zon tersebut) atau **Semua zon** (setiap zon). Jika tetapan seolah-olah "berbalik",
  anda mungkin sedang melihat zon yang berbeza daripada yang anda simpan. Lihat **[Tetapan Pemotongan](Cutting-Settings-Explained-ms)**.
- **Tetapan setiap zon disimpan pada pemotong rumput**, jadi ia kekal sama ada toolkit
  berjalan atau tidak. **Imbas konfigurasi peta (jarak laluan dll.)** (Data Lanjutan → Imbasan medan perisian tegar) menyenaraikan, bagi setiap zon, apa yang disimpannya
  sendiri dan apa yang akan digunakannya untuk memotong.
- Setiap penulisan peta **dibaca semula dan disahkan**. Jika ia tidak berkuat kuasa, toolkit memberitahu anda
  dan bukannya mendakwa berjaya.

---

## 🪟 Windows Defender menandakan pemasang

Pemasang **`.exe`** lama yang tidak ditandatangani boleh mencetuskan positif palsu (selalunya `Trojan:Script/Wacatac.H!ml`), iaitu
keanehan pembelajaran mesin yang diketahui, yang menjejaskan pemasang tidak ditandatangani di seluruh industri. `.exe` tidak lagi diterbitkan: muat turun
**`.msi`**, yang tidak diganggu oleh Defender. Lihat **[Pasang pada Windows](Install-Windows-ms)**.

---

## Versi menunjukkan 0.0.0

Sesuatu tidak kena dengan pemasangan atau binaan bekas. Pasang semula daripada
[keluaran terkini](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest), dan jika
ia berterusan, [laporkannya](Reporting-Bugs-and-Security-ms).

---

## Masih tersangkut?

1. Dapatkan **versi** anda (pengepala) dan **Log peristiwa** — **⬇️ Muat turun (.txt)** — daripada
   **[Data Lanjutan](Advanced-Data-Tab-ms)**.
2. Tanya dalam [kumpulan Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/), atau buka
   [isu](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).
3. **Jangan tampal** log masuk akaun anda atau data peta/GPS mentah di mana-mana tempat awam.

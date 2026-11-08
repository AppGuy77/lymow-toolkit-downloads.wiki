🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt) · [🇨🇳 简体中文](Calendar-and-Scheduling-zh) · [🇵🇱 Polski](Calendar-and-Scheduling-pl) · [🇭🇷 Hrvatski](Calendar-and-Scheduling-hr) · [🇸🇮 Slovenščina](Calendar-and-Scheduling-sl) · [🇳🇴 Norsk bokmål](Calendar-and-Scheduling-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Calendar-and-Scheduling-ta)

# 🗓️ Kalendar dan Penjadualan

Tab yang tiada dalam aplikasi rasmi: kalendar sejarah potongan yang sebenar, peta kesegaran yang memberitahu
anda apa yang perlu dipotong, dan penjadual dengan peraturan yang tidak dapat dilakukan oleh pemotong rumput sendiri.

> ### 🖥️ Jadual dijalankan dari *komputer anda*
> Peraturan lanjutan ini — penjujukan pada hari yang sama, hari genap/ganjil, tetapan setiap tugas, multi-peta,
> putaran sudut — tidak wujud pada pemotong rumput, jadi Toolkit memulakan setiap potongan pada masa yang betul
> dari mesin tempat ia dipasang. **Halaman web tidak perlu dibuka**, tetapi
> program itu mesti berjalan. Jika Toolkit dimatikan (atau komputer sedang tidur) pada
> masa yang dijadualkan, potongan itu tidak akan bermula. Pada Windows dan Linux, pemasang menyediakannya sebagai
> perkhidmatan latar belakang yang sentiasa hidup; Docker dan Home Assistant mengendalikannya dengan menjalankan bekas.

## Kalendar sejarah potongan 🧰

Kalendar **Hari / Minggu / Bulan** bagi **potongan anda yang selesai**, diambil daripada sejarah potongan
sebenar akaun Lymow anda — data yang sama yang digunakan oleh aplikasi rasmi.

Setiap hari menunjukkan zon yang telah dipotong. Ketik satu untuk melihat:

- **% penyiapan**, **keluasan**, **masa berjalan** dan **bateri digunakan**
- **gambar kecil laluan tepat yang dilalui pemotong rumput**, dengan **sudut potongan** sebenar setiap zon dilukis
  padanya

**Semuanya dijejaki mengikut zon.** Setiap zon dalam satu potongan mendapat warna kesegarannya sendiri, hijau/oren/merah
— bilangan hari sejak zon *itu* terakhir dipotong, setakat hari ini — dan warna keseluruhan item mengikut
**zon yang paling lewat**. Jadi zon yang dipotong semula semalam boleh kelihatan hijau di dalam potongan minggu lalu.

Potongan dilabel **Selesai** atau **Terganggu**, dan **hanya potongan yang benar-benar selesai dikira**
untuk kesegaran dan sejarah.

## 🌱 Tindanan kesegaran

Pada peta, togol **Kesegaran** mewarnakan setiap zon mengikut **berapa lama sejak ia terakhir dipotong
sepenuhnya**:

- 🟢 **hijau** — dipotong baru-baru ini
- 🟠 **oren** — hampir tiba masanya
- 🔴 **merah** — sudah lewat, atau belum pernah dipotong

Anda menetapkan ambang harinya. Inilah cara terpantas untuk melihat apa yang perlu dipotong seterusnya. Halakan tetikus pada zon
untuk melihat tarikh 🗓 **"Terakhir dipotong"**.

Hidupkan **Lanjutan** untuk menggabungkan **setiap pemotong rumput pada akaun anda**, supaya zon yang dikongsi dikira
mengikut pemotong rumput yang terakhir memotongnya.

> **Ia tidak pernah meneka.** Kesegaran hanya mengiktiraf zon yang benar-benar dilaporkan dipotong
> oleh potongan yang **selesai**. Potongan yang tidak melaporkan senarai zon tidak mewarnakan *apa-apa* — Toolkit tidak akan
> menganggap "ia mungkin telah memotong semuanya." Itulah sebabnya zon boleh kekal merah sehingga potongan benar-benar
> meliputinya.

Pilihan hidup/mati anda diingati dan disemak semula setiap kali anda menyambung atau menukar pemotong rumput.

> ### ⏳ Mengapa muatan pertama mengambil sedikit masa
> Kalendar dan Kesegaran bukan rekaan — ia membaca **sejarah potongan sebenar anda daripada awan
> Lymow**, halaman demi halaman, serta butiran setiap potongan. Toolkit menjadikannya sepantas
> yang mungkin (satu sambungan yang digunakan semula, cache, muatan selari) dan **menyediakan kedua-duanya sebaik sahaja anda
> menyambung**, jadi biasanya ia sudah sedia sebelum anda membukanya. Potongan yang baru selesai muncul serta-
> merta. Tetapi pada pembukaan pertama, atau sambungan internet yang perlahan, jangkakan pemutar seketika. Membiarkan
> Toolkit berjalan memastikannya sentiasa sedia.

## 📅 Penjadual

Mulakan dari **Jadualkan potongan** pada tab Ikhtisar atau Kalendar.

**Bila ia bermula** *(v2.9.2)*: potongan berjadual menunggu sehingga bateri mencapai tahap sambung **Cas semula & Sambung**
(**80%** apabila Auto Cas Semula & Sambung dimatikan) dan, dengan **Jangan Ganggu** dihidupkan, hanya bermula dalam waktu **Masa Mula – Masa Tamat**
nya — sama ada Auto Cas Semula & Sambung dihidupkan atau dimatikan *(v2.12)*. Dengan Jangan Ganggu dimatikan, ia boleh bermula pada bila-bila masa.
Jika waktu itu habis untuk hari tersebut, potongan itu **dilangkau** dan anda diberitahu (log peristiwa dan pemberitahuan telefon).
Permulaan yang tidak diambil tindakan oleh pemotong rumput akan dicuba semula.

**Urutan zon** *(v2.9.2)*: **Pilih zon…** menyenaraikan zon anda mengikut **Urutan potongan** yang anda tandakan; seret satu untuk mengalihkannya.
Zon pada peta tersimpan yang lain dipotong peta demi peta, mengikut urutan setiap peta mula-mula muncul.

### Peraturan ulangan

- **Sekali (satu tarikh)**, **Mingguan (hari)** atau **Hari genap** / **Hari ganjil**.
- **Beberapa potongan pada hari yang sama**, yang berjalan **satu demi satu** — yang seterusnya bermula apabila
  yang sebelumnya selesai. (Tempoh sesuatu potongan tidak dapat diketahui terlebih dahulu, jadi merantaikannya ialah
  satu-satunya cara untuk melakukannya dengan betul.)

### Tetapan setiap tugas

Setiap tugas berjadual boleh membawa ketinggian potongan, kelajuan memotong, kelajuan bilah, corak, jarak laluan,
pusingan dan arah perimeter, tetapan halangan dan saluran, sudut potongan dan tetapan catur
sendiri — atau ia boleh menggunakan tetapan tersimpan anda sahaja. Lihat
**[Tetapan Pemotongan Diterangkan](Cutting-Settings-Explained-ms)**.

> ⚠️ **Semak kelajuan bilah pada jadual yang dibuat sebelum v1.45.2.** Senarai kelajuan bilah di sini menggunakan
> penomboran lama, jadi memilih **Kuasa** sebenarnya menjadualkan **Eco**, dan **Turbo** menjadualkan
> **Standard**. Itu sudah dibaiki — tetapi jadual yang disimpan dengan senarai lama tidak dapat dibezakan daripada
> jadual yang betul, jadi ia dibaca sebagai Eco atau Standard sehingga anda membuka tugas itu dan memilih kelajuan semula.

### Sentuhan menarik

- **Putar sudut potongan setiap kali berjalan** dengan jumlah yang anda pilih (1–179°, dahulu tetap 30°), supaya ia
  tidak meninggalkan jalur yang sama setiap kali — lebih baik untuk rumput dan haus yang kurang ketara.
- **Jadualkan merentasi beberapa peta** dalam satu tugas.
- **Langkau** satu kejadian, atau **Padam** keseluruhan siri.
- Potongan berjadual yang sedang berjalan boleh **dihentikan dengan selamat** — ia kembali ke dok dahulu apabila itu
  tindakan yang betul.

### Ia juga tahu tentang jadual aplikasi rasmi anda

Toolkit **membaca jadual yang anda buat dalam aplikasi Lymow rasmi**, menunjukkannya pada
kalendar, **memberi amaran apabila satu bertindih dengan potongan Toolkit**, dan boleh **memadam** jadual
aplikasi rasmi untuk anda. Ini mengelakkan masalah klasik dua penjadual berebut pemotong rumput
yang sama.

*(v2.9.2)* Jadual ini berjalan pada pemotong rumput itu sendiri, jadi peraturan Toolkit (cas, waktu) tidak terpakai padanya — kalendar
menyatakannya. Buka satu dan tekan **✎ Sunting dalam Toolkit**: apabila anda menyimpan, ia menjadi jadual Toolkit dan dibuang daripada
aplikasi Lymow. Toolkit menyemak dengan pemotong rumput bahawa ia telah dibuang, jadi ia tidak akan berjalan dua kali; jika pemotong rumput tidak mengesahkannya,
salinan Toolkit anda kekal dimatikan dan anda diberitahu. Setiap zon dipotong dengan tetapan potongan tersimpannya sendiri.

*(v2.8.1)* Membuka kalendar membacanya semula daripada pemotong rumput, dan satu baris di bawah kalendar menyatakan bila ia
terakhir dibaca (**📱 Jadual aplikasi rasmi: dibaca daripada pemotong rumput 2 min lalu**). **Batalkan potongan yang tidak dimulakan oleh
Toolkit** (Amaran & ralat) tidak sekali-kali membatalkan potongan yang dimulakan oleh salah satu jadual ini — lihat
**[Pelindung Keselamatan](Safety-Guards-and-Auto-Recovery-ms)**.

## 🔁 Potong lagi

Pada mana-mana potongan dalam kalendar, **Potong lagi** sama ada menjalankan semula zon yang sama itu **sekarang juga**, atau
membuka penjadual yang **telah diisi** dengan zon dan tetapan potongan tersebut.

## Penyelesaian masalah jadual

**Potongan berjadual tidak berjalan.** Mengikut kemungkinan:

1. **Toolkit tidak berjalan** pada masa itu — komputer dimatikan, tidur, perkhidmatan dihentikan, atau
   bekas tidak berjalan. Inilah punca yang paling biasa setakat ini.
2. **Zon waktu.** Jadual berjalan pada waktu **tempatan**, yang ditetapkan dalam **Tetapan → Zon waktu** — bahagiannya
   sendiri sejak v1.45.0, dan wajar disemak dahulu. Zon itu juga menentukan **hari mana** setiap
   potongan difailkan pada kalendar ini; sebelum v1.45.0 ia menggunakan zon pelayar, jadi potongan
   lewat petang boleh muncul pada hari yang salah.
3. **Pemotong rumput tidak dapat bermula** — berada di dok dengan kerosakan, bateri rendah, atau "Potong semasa hujan" dimatikan
   semasa hujan. Semak **Log peristiwa** dalam **[Data Lanjutan](Advanced-Data-Tab-ms)**.
4. **Tugas sebelumnya pada hari yang sama belum selesai** — tugas berantai menunggu tugas sebelumnya.
5. **Perebutan sambungan** — jika aplikasi rasmi atau pemasangan Toolkit kedua sedang memegang
   satu-satunya sambungan yang dibenarkan untuk akaun anda. Lihat **[Penyelesaian Masalah](Troubleshooting-ms)**.

**Log peristiwa** merekodkan apa yang berlaku, dalam bahasa yang mudah, dan ia tempat yang betul untuk dilihat
dahulu.

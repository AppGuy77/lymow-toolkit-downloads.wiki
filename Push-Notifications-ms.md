🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Pemberitahuan Tolak 🔔

Pemberitahuan pada skrin kunci telefon anda — **Pemotongan dimulakan**, **Zon selesai: Laman depan**, **Kembali ke dok untuk mengecas — baki tugas**,
**Ralat: …** — **tanpa aplikasi untuk dipasang dan tanpa Home Assistant**. Ia melalui pelayar telefon anda
sendiri, secara percuma. *(v2.7.0)*

Toolkit menghantar setiap mesej ke perkhidmatan tolak yang terbina dalam telefon anda (dikendalikan oleh Google untuk Android,
Apple untuk iPhone, Mozilla untuk Firefox), disulitkan supaya hanya telefon anda dapat membacanya. Tiada
akaun dengan sesiapa dan tiada perkhidmatan pihak ketiga kami di antaranya.

## Menghidupkannya — dari telefon

Buka **Tetapan → Akses Telefon & Pemberitahuan** *pada telefon* dan tatal ke **Pemberitahuan tolak**. Halaman itu menyemak empat perkara dan menunjukkan ✅ atau
❌ bersama apa yang perlu dilakukan untuk setiap satu:

1. **Alamat selamat (https).** Pelayar hanya membenarkan tolakan pada halaman https, jadi buka Toolkit daripada
   **pautan luar** (alamat `mower-xxxx.lymowtk.cc` — lihat **[Akses Jauh dan Telefon Anda](Remote-Access-and-Phone-ms)**),
   bukan alamat rumah `http://192.168…`. VPN tidak mengubah perkara ini: ia tetap membawa anda ke http.
2. **Dibuka daripada ikon skrin utama.** Telefon mesti menjalankan Toolkit daripada ikonnya.
   - **Android:** ketik **Pasang pada telefon ini** — satu ketikan, telefon meminta untuk memasang.
   - **iPhone:** Apple tiada butang pasang. Ketik **Tunjukkan cara menambah ikon** untuk dua ketikan itu
     (Kongsi ⬆️ → **Tambah ke Skrin Utama**), kemudian buka Toolkit daripada ikon baharu itu. Suis
     itu terbuka kuncinya dengan sendirinya.
3. **Pelayar ini menyokong tolakan.** iPhone memerlukan iOS 16.4 atau lebih baharu.
4. **Bukan di dalam Home Assistant.** Daripada aplikasi tambahan (add-on), buka pautan luar sebaliknya.

Halaman hanya menunjukkan apa yang sesuai dengan peranti yang anda gunakan: telefon melihat kad menghidupkannya sendiri dan
senarai telefon; komputer melihat **QR untuk menyediakan telefon**, alamat dan kad **Komputer ini**
miliknya sendiri.

Apabila keempat-empatnya ✅, ketik **Hidupkan untuk telefon ini**. Telefon bertanya sekali sama ada Toolkit boleh
menunjukkan pemberitahuan; jawab Benarkan. Telefon itu kini muncul di bawah **Telefon yang menerima pemberitahuan**, dan
saluran itu dihidupkan.

## Apa yang anda terima, dan di mana untuk memilihnya

**Mesej pendek yang sama** seperti saluran Home Assistant, daripada senarai yang sama: **Pemberitahuan
yang mana → Pilih…** membuka setiap mesej dengan suis hidup/matinya sendiri dan butang **Uji**. **Hantar
ujian** pada halaman itu menghantar satu ujian ke setiap telefon dalam senarai dan melaporkan jawapan setiap satu.

**Set mesej** *(v2.8.5)*: **Pemotongan dimulakan** (dengan zon yang sedang dipotongnya), **Zon selesai** (dengan nama zon itu),
**satu mesej setiap perjalanan ke dok** setelah hasilnya diketahui — *Kembali ke dok untuk mengecas — baki tugas* (rehat
untuk mengecas semula; "tidak akan sambung dengan sendirinya" apabila ia tidak akan keluar semula dengan sendirinya), *— tugas selesai*, *— tugas dibatalkan* atau
*— tugas tamat pada N%* — **Menyambung tugas**, ralat dan amaran, tindakan manual diperlukan, dan **Dicas penuh**.
**Tugas selesai** hanya apabila tugas itu benar-benar selesai (kemajuan pemotong rumput sendiri sampai ke penghujung); jika tidak, **Tugas
tamat pada N% — belum selesai**. Mesej Lymow sendiri untuk peristiwa yang sama tidak diulang. **Dijeda**, **Berhenti di
halaman**, **Ralat dihapuskan**, **Toolkit dikemas kini** dan **Berbilang pusingan** dimatikan sekali dalam v2.8.5 — hidupkan semula mana-mana
dalam **Pemberitahuan yang mana**.

## Mesej Lymow sendiri *(v2.8.1)*

Mesej yang diterima oleh aplikasi Lymow rasmi — **pemotongan dimulakan**, **hujan**, **kerosakan pengecasan** dan lain-lain — juga
sampai di sini, pada saluran mana yang hidup, bertajuk nama pemotong rumput dan dalam kata-kata Lymow sendiri. Setiap peristiwa ialah
**satu** pemberitahuan: apabila Lymow menghantar mesej tentang sesuatu, mesej Toolkit sendiri untuk peristiwa yang sama
tidak turut dihantar. Tiada suis berasingan — pemberitahuan sama ada hidup atau mati.

Untuk ini, Toolkit mengekalkan **Tahap pemberitahuan** pemotong rumput anda pada **Semua** (Tetapan → Akses Telefon &
Pemberitahuan → **Pemberitahuan Lymow sendiri**). Ia tetapan yang sama seperti dalam aplikasi rasmi, jadi kedua-duanya sentiasa menunjukkan
nilai yang sama, dan ia dikunci di situ kerana Toolkit juga menggunakan mesej ini untuk bangun dan bertindak (lihat
**[Data Lanjutan](Advanced-Data-Tab-ms)** → Trafik awan). Apa yang sampai ke telefon anda masih dipilih dalam **Pemberitahuan
yang mana**.

## Peraturan

- **Satu saluran pada satu masa.** Menghidupkan ini mematikan **pemberitahuan telefon Home Assistant**,
  dan menghidupkan itu mematikan ini. Halaman menyatakan yang mana satu aktif.
- **Setiap telefon dalam senarai menerima setiap mesej** sehingga anda menekan **Buang** padanya. Dua atau tiga
  telefon dalam satu isi rumah ialah tujuannya.
- **Telefon yang mengosongkan data pelayarnya atau memadam ikon** digugurkan daripada senarai dengan sendirinya pada
  kali pertama mesej tidak dapat sampai kepadanya, dan senarai menyatakan sebabnya. Hidupkannya semula dari telefon itu.
- **Komputer juga.** Chrome, Edge atau Firefox pada PC boleh menerimanya tanpa langkah pemasangan: tekan
  **Hidupkan untuk komputer ini** pada komputer itu. Sejak **v2.8.1** tiada suis berasingan untuk
  pelayar desktop. Pelayar yang menyekat tolakan (Brave, sebagai contoh) menyatakannya bersama apa yang perlu diubah dan bukannya
  gagal secara senyap.
- **Alamat untuk telefon.** Pautan luar, atau **Alamat https saya sendiri** jika anda menjalankan https anda sendiri di
  hadapan Toolkit (proksi songsang dengan sijil sebenar). Alamat http biasa ditolak —
  telefon juga akan menolaknya.

## Penyelesaian masalah

- **Butang kekal kelabu.** Baca baris ❌ di atasnya: ia menamakan satu perkara yang perlu dibaiki.
- **"Pemberitahuan disekat untuk tapak ini dalam tetapan pelayar — benarkannya, kemudian cuba lagi".** Anda pernah menjawab Jangan benarkan. Benarkannya dalam
  tetapan pelayar telefon untuk alamat Toolkit, kemudian kembali.
- **Telefon berhenti menerima mesej.** Lihat barisnya: mesej yang tidak dapat dihantar menunjukkan
  sebabnya di situ. Jika perkhidmatan tolak menolak langganan telefon itu (Apple menyatakan
  *VapidPkHashMismatch*), telefon memperbaharuinya dengan sendirinya pada kali seterusnya anda membuka Toolkit daripada
  ikonnya *(v2.8.1)*. Jika baris itu hilang, telefon telah menggugurkan langganannya — hidupkannya semula dari telefon
  itu.
- **iPhone tidak menunjukkan apa-apa.** Pastikan anda membuka Toolkit daripada ikon skrin utama, dan bahawa
  ikon itu ditambah daripada pautan luar https (ikon yang ditambah daripada alamat rumah http tidak dapat menerima
  tolakan).

🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt) · [🇨🇳 简体中文](Fleet-Mode-zh) · [🇵🇱 Polski](Fleet-Mode-pl) · [🇭🇷 Hrvatski](Fleet-Mode-hr) · [🇸🇮 Slovenščina](Fleet-Mode-sl) · [🇳🇴 Norsk bokmål](Fleet-Mode-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Mod Armada

Mod Armada menjalankan **dua atau lebih pemotong rumput sebagai satu**. Inilah sebab v2 wujud. Semua di sini memerlukan suis 🚜 dalam
pengepala, yang hanya muncul apabila akaun Lymow anda mempunyai lebih daripada satu pemotong rumput.

## Suis

🚜 dalam pengepala. **Hidup:** setiap pemotong rumput di lokasi yang dipilih ditunjukkan pada satu peta dan kawalan pemotongan bertindak ke atas
armada. **Mati:** Toolkit pemotong rumput tunggal sama seperti sebelumnya, dengan pemilih pemotong rumput dalam pengepala. Pilihan ini
diingati pada pelayan, jadi ia kekal selepas dimulakan semula, dalam pelayar lain dan selepas kemas kini.

## Lokasi

**Tetapan → Lokasi.** Cipta tapak bernama ("Rumah", "Sewaan") dan tetapkan setiap pemotong rumput kepada satu tapak. Pemilih pemotong rumput
dalam pengepala menjadi **pemilih lokasi** dalam Mod Armada: peta, kamera, pemilih armada dan setiap pemilih
pemotong rumput hanya menunjukkan pemotong rumput lokasi itu. "Semua lokasi" menunjukkan setiap pemotong rumput. Pemotong rumput yang belum anda tetapkan
hanya ditunjukkan di bawah "Semua lokasi".

**Tetapan → Zon waktu → Zon waktu lokasi:** setiap lokasi boleh mempunyai zonnya sendiri. Potongan berjadual, lampu
malam dan jadual aplikasi rasmi bagi pemotong rumput di tapak itu berjalan mengikutnya. Biarkan lokasi pada "Zon waktu Toolkit"
untuk menggunakan zon di atas; tanpa sebarang lokasi, satu zon itu meliputi setiap pemotong rumput.

## Peta armada

Zon setiap pemotong rumput pada satu peta, garis luar setiap pemotong rumput dalam **warnanya sendiri**, serta kedudukan langsungnya semasa memotong atau
doknya semasa melahu. Peta dizum supaya muat dengan lokasi apabila anda membukanya. Tindanan yang anda hidupkan — kawasan dipotong,
kesegaran, haba ketepatan, haba pautan — dilukis untuk setiap pemotong rumput. Kawasan dipotong dan kesegaran datang daripada sejarah awan
setiap pemotong rumput sendiri, jadi setiap pemasangan menunjukkan gambaran yang sama.

**Warna pemotong rumput:** titik di sebelah nama pemotong rumput dalam ringkasan ialah pemilih warna. Warna yang sudah digunakan oleh pemotong rumput lain
ditolak. Warna itu disimpan pada pelayan dan digunakan pada peta, petunjuk, kalendar dan grid
kamera.

**Pil status** di atas peta mengira armada: "1 Memotong · 1 Mengecas · 0 Dijeda", serta Menunggu, Menuju dok,
Kerosakan atau Kawalan jauh apabila pemotong rumput berada dalam keadaan itu.

## Kawalan pemotongan dalam Mod Armada

Bar terapung kekal. Yang berubah ialah ke mana arahan dihantar:

- **Mula potong:** butang Mula potong sentiasa ada pada bar, walaupun semasa pemotong rumput lain sedang memotong atau dijeda, jadi anda
  boleh menghantar pemotong rumput keluar satu demi satu. Pilih zon pada peta armada — daripada mana-mana pemotong rumput — dan setiap zon dihantar kepada
  pemotong rumput yang memilikinya. Tiada yang dipilih = anda memilih pemotong rumput mana yang memotong semua zonnya. Walau bagaimanapun, pemilih menawarkan
  hanya pemotong rumput yang boleh bermula sekarang — yang sudah memotong, sedang menuju ke doknya, atau menyimpan
  potongan belum selesai untuk disambung tidak disenaraikan.
- **Siapa memotong apa** *(v2.15.0)*: apabila zon yang dipilih terletak pada peta lebih daripada satu pemotong rumput, Mula potong membuka **Mula potong — siapa
  memotong apa**: satu baris bagi setiap bahagian laman dengan pemotong rumput yang memotongnya (pemotong rumputnya sendiri apabila bebas; pemotong rumput yang sibuk tidak boleh
  dipilih) dan **Kemudian**, **pusingan kedua** pilihan oleh pemotong rumput lain di atas kawasan yang sama — contohnya Lymow One
  dahulu, kemudian Lymow One Plus. Pusingan kedua bermula sebaik sahaja pemotong rumput pertama melaporkan zon itu selesai; ia menunggu
  semasa pemotong rumput itu sibuk atau dalam waktu Jangan Ganggunya, dan digugurkan, dengan satu baris dalam log peristiwa, jika potongan
  pertama tamat sebelum zon itu selesai atau selepas sehari.
- **Jeda, Sambung, Dok, Batalkan Tugas, Hapus Kerosakan:** pemilih dibuka dengan menyenaraikan **hanya pemotong rumput yang berkaitan dengan tindakan itu
  sekarang** — pemotong rumput yang sedang memotong untuk Jeda, yang dijeda untuk Sambung, yang rosak untuk Hapus Kerosakan. Ketik untuk memilih,
  sahkan. Pemotong rumput yang dijeda sentiasa mendapat butang **Sambung**, pada setiap halaman, walaupun semasa pemotong rumput lain sedang memotong.
- Pemotong rumput yang sedang mengecas dengan **potongan belum selesai** ditawarkan **Sambung**, tidak sekali-kali Mula potong (Mula akan membuang
  baki potongan). Dok disembunyikan semasa pemotong rumput sedang menuju dok, mengecas atau sudah dicas.
- **Berbilang pusingan** dalam Mod Armada: pilih zon, tetapkan pusingan, Mula — setiap pemotong rumput menjalankan berbilang pusingannya sendiri dengan
  zonnya.

Setiap arahan yang dihantar oleh armada dilog dalam log peristiwa pemotong rumput itu: "🧹 Hapus kerosakan dihantar — oleh Pemilih armada".

## Tab setiap pemotong rumput

Dalam Mod Armada, **Kawalan jauh**, **Data Lanjutan** dan **Tetapan** mendapat pemilih **Pemotong rumput** di bahagian atas, yang menyenaraikan
pemotong rumput di lokasi yang dipilih. Pilih pemotong rumput dan semua pada tab itu dimuat semula untuknya: Kawalan jauh menyambung semula
soket dan kameranya, Data Lanjutan memuat semula setiap log dan panel, Tetapan memuat semula bahagian setiap pemotong rumputnya (Amaran &
ralat, Cas semula & Sambung, Pilihan memotong, Peta). Menukar lokasi dalam pengepala menyenaraikan semula pemilih dan mengalihkan setiap tab
ke pemotong rumput di lokasi itu.

## Kalendar

Kalendar menyenaraikan zon setiap pemotong rumput. Pilih zon daripada mana-mana pemotong rumput — setiap pemotong rumput menjalankan zonnya sendiri — atau jadualkan "semua
zon" untuk setiap pemotong rumput di lokasi itu. Jadual disimpan bagi setiap pemotong rumput (satu salinan setiap satu, saling terikat), jadi
Dayakan / lumpuhkan, ▶ Sekarang, Langkau dan Padam bertindak ke atas salinan setiap pemotong rumput. Pilihan multi-peta juga dikumpulkan mengikut pemotong rumput.

## Kamera

- **Pemilih kamera:** kamera peta mempunyai senarai juntai bawah pemotong rumput — halakannya kepada mana-mana pemotong rumput.
- **Grid kamera:** 📷 pada peta dalam Mod Armada membuka kamera setiap pemotong rumput sekali gus. Ketik gambar untuk melihat hanya
  kamera itu dalam skrin penuh (suapan lain berhenti); ⊞ Grid membawa grid kembali dan memulakannya semula. Setiap jubin mempunyai
  pautan **Auto / WiFi / 4G** sendiri (satu tetapan setiap pemotong rumput, dikongsi dengan tab Kawalan jauh dan kamera Ikhtisar, disimpan pada pelayan), **✕** merah untuk menggugurkan suapan, suis **Kekal hidup** (kamera
  itu kekal langsung apabila halaman berada di latar belakang; yang lain berhenti dan bermula semula apabila anda kembali), butang
  lampu, pil telemetri dan butang tugas pemotong rumput itu sendiri.
- **Di luar rumah** (pautan luar, Nabu Casa) setiap jubin terus menggunakan geganti Toolkit dan bukannya mencuba pautan
  terus yang tidak dapat melalui terowong (v2.1.8) — gambar tiba dalam beberapa saat, bukan selepas setengah minit.
- **Telefon:** grid ialah satu lajur dalam keadaan tegak dan dua lajur dalam keadaan mendatar; leret untuk melihat selebihnya. Skrin penuh ialah
  **mendatar sahaja**: ketik ⛶ dalam keadaan tegak dan gambar dipaparkan secara mendatar sehingga anda memusingkan telefon; pusingkan kembali
  ke tegak dan skrin penuh tamat.
- Suapan 4G menggunakan pelan data pemotong rumput itu sendiri. Tiada had di pihak Toolkit — setiap jubin menentukan sendiri.

## Menyimpan dan menghantar tetapan pemotongan

Dalam Mod Armada, **Simpan** tanpa apa-apa dipilih pergi ke **semua zon setiap pemotong rumput pada peta**; dengan zon dipilih
ia bertanya **Zon terpilih** atau **Semua zon**, dan tetapan setiap zon pergi ke pemotong rumput yang memilikinya *(v2.10.3)*.
**Tetapan → Hantar ke pemotong rumput lain** menghantar tetapan pemotongan yang ditunjukkan dalam Ikhtisar ke semua zon pemotong rumput yang anda pilih
(setiap pemotong rumput dipilih pada mulanya) dengan satu butang, **Hantar ke semua zon**. Penulisan setiap pemotong rumput dibaca semula dan
disahkan dalam log peristiwanya. **Mula potong** tanpa apa-apa dipilih masih bertanya pemotong rumput mana dahulu, jadi anda boleh memotong semua zon
bagi satu pemotong rumput sahaja.

## Amaran & ralat (setiap pemotong rumput)

**Sambung automatik selepas berhenti** kini berfungsi dengan sendirinya. Kerosakan menghentikan pemotong rumput, Toolkit menunggu tempoh lengah anda, menghapuskan
kerosakan dan menghantar Sambung, sehingga **Cubaan** kali. Senarai kerosakan ialah tempat anda **mematikan kerosakan**
(pemotong rumput kemudian menunggu anda) atau memberikan kiraan cubaan tersendiri kepada satu kerosakan. **Dayakan auto-jeda keselamatan** hanya menentukan
sama ada Toolkit menghentikan pemotong rumput sendiri apabila kerosakan atau rintangan muncul di tengah potongan. Setiap kerosakan dilog mengikut
namanya tanpa mengira keadaan suis, bersama tindakan yang diambil oleh Toolkit terhadapnya.

🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt) · [🇨🇳 简体中文](Cutting-Settings-Explained-zh) · [🇵🇱 Polski](Cutting-Settings-Explained-pl) · [🇭🇷 Hrvatski](Cutting-Settings-Explained-hr) · [🇸🇮 Slovenščina](Cutting-Settings-Explained-sl) · [🇳🇴 Norsk bokmål](Cutting-Settings-Explained-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Cutting-Settings-Explained-ta)

# Tetapan Pemotongan Diterangkan

Buka **Tetapan memotong** dari peta pada **[tab Ikhtisar](Overview-Tab-ms)**. Semuanya ialah
gelangsar (mudah pada telefon), dengan **pratonton sudut potongan langsung** yang melukis jalur pemotongan pada
zon anda semasa anda menyeret.

Satu butang **Simpan** menyimpan apa yang anda ubah, dan pilihan anda **diingati** —
ia tidak melantun kembali ke nilai lama, dan ia kekal walaupun dalam pelayar baharu.

**Paparan jadual** *(v2.13)*: suis **Borang / Jadual** di bahagian atas menunjukkan setiap zon sebagai baris dan setiap tetapan sebagai
lajur, dengan baris **Semua zon** di atas. Ubah sel yang anda mahu dan tekan Simpan — setiap sel yang diubah pergi ke
zonnya, dan perubahan dalam baris Semua zon pergi ke setiap zon. Nilai zon sendiri ditanda hijau, sel yang belum disimpan oren. Ketik
nama lajur (pada telefon, nama tetapan) untuk mengisih zon mengikutnya, atau seret zon melalui pemegang **⇅** nya (susunan
paparan sahaja; ia tidak mengubah susunan zon dipotong oleh pemotong rumput). Halakan tetikus atau ketik nama zon untuk melihat garisan potongannya; garisan itu mengikut
sudut semasa anda menaipnya *(v2.14.5)*.

> **Tiada apa-apa di sini mengubah potongan yang sedang berjalan.** *(v1.47.1)* Pemotong rumput menyimpan
> tetapan ini dan menggunakannya mulai potongan **seterusnya** — begitulah cara mesin itu berfungsi, bukan had
> Toolkit. Untuk mencuba tetapan berbeza pada rumput yang sedang anda potong: hentikan potongan, simpan, dan
> mulakannya semula. Versi terdahulu mempunyai butang **Guna pada pemotong rumput** yang membayangkan sebaliknya; ia telah
> dibuang, bersama pembahagian kepada tetapan "langsung" dan "peta".

---

## 🔑 Satu peraturan yang menentukan ke mana sesuatu tetapan pergi

> **Tiada apa-apa dipilih → tetapan adalah GLOBAL, untuk semua zon.**
> **Zon dipilih pada peta → hanya nilai yang BERBEZA daripada global menjadi tetapan tersuai
> zon tersebut.** Semua yang lain terus mengikut global.

Itulah peraturan yang sama yang digunakan oleh aplikasi rasmi. Ia meliputi tetapan ketinggian, kelajuan, sudut, corak, potongan silang,
jarak, perimeter dan halangan.

**Beberapa zon dipilih — setiap satu mengekalkan tetapannya sendiri** *(v2.8.5)*: setiap tetapan menyatakan **Tersuai** (milik zon itu sendiri, disimpan pada
pemotong rumput), **Global** (zon itu mengikut global) atau **Campuran** (zon yang dipilih berbeza — setiap satu mengekalkan nilainya sendiri sehingga
anda mengubah tetapan itu). **↺ Guna global** mengembalikan satu tetapan zon yang dipilih kepada global; ia bertanya dahulu.

**Simpan bertanya satu perkara** *(v2.10.3)*: apabila zon dipilih — **Zon terpilih** (hanya zon tersebut mendapat tetapan) atau
**Semua zon** (setiap zon mendapat tetapan yang anda ubah, termasuk zon yang mempunyai nilainya sendiri bagi salah satunya; tetapan
sendiri yang lain bagi zon itu kekal). Apabila tiada apa-apa dipilih, Simpan pergi ke semua zon tanpa bertanya. Hanya tetapan yang anda ubah
ditulis, dan jawapan pemotong rumput dibaca semula.

**Apa yang anda ubah kekal seperti yang anda tetapkan** *(v2.12.1)*: panel dimuat semula dengan kerap — laporan baharu daripada pemotong rumput, pilihan
baharu — dan ia tidak sekali-kali menimpa kawalan yang sedang anda sunting; kawalan lain terus mengikut pemotong rumput. Hanya Simpan,
atau memuat semula halaman, yang melepaskan suntingan anda. Simpanan **Semua zon** disahkan dengan pemotong rumput zon demi zon, dan panel
menunjukkan nilai baharu dengan serta-merta.

**Memotong dengan perubahan yang belum anda simpan** *(v2.10.3)* bertanya **Potong dengan perubahan** (potongan ini sahaja — tetapan anda yang disimpan
kembali selepasnya), **Potong seperti disimpan** (perubahan anda kekal belum disimpan), **Simpan ke zon terpilih & potong** (hanya apabila zon
dipilih) atau **Simpan ke semua zon & potong**, dan baris terakhir menamakan zon yang akan dipotongnya. Simpanan tidak sekali-kali mengubah
zon mana yang dipotong: semua zon dipotong hanya apabila tiada zon dipilih. Apabila tiada apa-apa yang belum disimpan, Potong hanya bertanya
**Mula memotong?** dan setiap zon dipotong dengan tetapan yang disimpannya.

**Tetapan zon pemotong rumput ialah kebenarannya** *(v2.8.5)*. Toolkit dan aplikasi rasmi membaca dan menulis konfigurasi global
dan konfigurasi setiap zon yang sama pada pemotong rumput. Perubahan yang dibuat dalam aplikasi rasmi muncul dalam Toolkit dengan sendirinya
apabila pemotong rumput menghantar petanya lagi — tiada lagi amaran "tidak sepadan". Perubahan yang menunggu pemotong rumput yang sibuk disimpan
sehingga pemotong rumput menerimanya. **Kelajuan bilah** disimpan pada pemotong rumput bagi setiap zon dan tidak diubah semasa potongan.

Zon dengan tetapan berbeza **dipotong bersama dalam satu larian** — setiap zon membawa tetapannya sendiri
pada pemotong rumput, jadi larian tidak perlu dipecahkan.

Tetapan setiap zon ✅ **disimpan pada pemotong rumput**: jarak laluan, corak, sudut potongan silang, urutan
potongan, pusingan dan arah perimeter, pusingan zon larangan, pengesanan halangan, ikut tepi, nyahcas
luaran, ketinggian potongan, kelajuan memotong dan kelajuan bilah semuanya disimpan ke zon yang anda pilih. Zon yang
belum anda suaikan mengikut tetapan global anda dan berubah bersamanya. **Imbas konfigurasi peta (jarak laluan dll.)**
(Data Lanjutan → Imbasan medan perisian tegar) menyenaraikan, bagi setiap zon, apa yang disimpannya sendiri dan apa yang akan digunakannya untuk memotong.

---

## Tetapan potongan ✅

Ini ialah tetapan pemotong rumput yang sebenar, jadi aplikasi rasmi Lymow turut melihatnya. Kesemuanya digunakan mulai
potongan anda yang seterusnya.

| Tetapan | Nota |
|---|---|
| **Ketinggian potongan** | Ketinggian dek. |
| **Kelajuan memotong** | Sepantas mana ia bergerak semasa memotong. |
| **Jarak laluan** | **25 / 30 / 35 cm** — nilai yang diterima oleh pemotong rumput. |
| **Kelajuan bilah** | **Eco · Standard · Kuasa · Turbo**, ditunjukkan sebagai empat butang dengan tetapan anda diserlahkan *(v1.47.1)* — lihat di bawah. |

**Perjalanan saluran** terletak di bahagian bawah panel di bawah tajuknya sendiri: **Ketinggian dek saluran**,
**Pengesanan halangan saluran** (lalai **Pintar**) dan **Naikkan roda omni pada saluran**. Tetapan ini mengkonfigurasi
saluran itu sendiri, jadi ia meliputi seluruh mesin — ia terpakai sama ada anda memilih zon
atau tidak. Ia disimpan oleh toolkit dan **digunakan semula pada setiap permulaan potongan**, jadi ia tidak boleh
kembali secara senyap kepada lalai pemotong rumput.

### Kelajuan bilah ialah tahap, bukan RPM

Pemotong rumput menerima **empat tahap bilah** — **Eco**, **Standard**, **Kuasa** dan **Turbo**. Sejak
v1.47.1 ia ialah empat butang merentasi panel dengan yang anda tetapkan diserlahkan, jadi anda boleh
melihat kelajuan bilah anda tanpa membuka apa-apa.

Toolkit sengaja menunjukkan nama sahaja. Versi terdahulu menawarkan nombor RPM (3000–6000),
yang dihadkan oleh pemotong rumput kepada maksimumnya — bermakna bilah berputar pada **Turbo sepanjang masa**
tanpa mengira apa yang anda tetapkan. Itu telah dibaiki; jika anda menetapkan RPM dalam versi lama, ia dipindahkan ke
tahap yang sepadan.

(RPM **yang diukur**, iaitu kelajuan sebenar bilah berputar, ialah bacaan sebenar yang berasingan — ia ada dalam diagnostik
**[Data Lanjutan](Advanced-Data-Tab-ms)**.)

### Kelajuan bilah setiap zon ✅

Anda boleh menetapkan tahap bilah **bagi setiap zon**, dan ia disimpan pada pemotong rumput bersama tetapan lain zon itu,
sedia untuk potongan seterusnya bagi zon tersebut.

---

## Tetapan peta ✅ *(disimpan ke dalam peta apabila tiada zon dipilih)*

Tetapan ini ditulis ke dalam peta itu sendiri, dengan cara berhati-hati yang sama seperti aplikasi rasmi:

> **Pemotong rumput mesti melahu**, dan **hanya apa yang anda ubah yang ditulis** (baca-gabung-tulis) — jadi
> menyimpan satu tetapan tidak boleh secara tidak sengaja menetapkan semula yang lain.

| Tetapan | Pilihan |
|---|---|
| **Sudut potongan** | **Dioptimumkan**, atau sudut tetap 0–180° — juga apabila potongan silang dihidupkan (v2.12.0) |
| **Sudut potongan silang** | Sudut silang yang digunakan oleh Papan Catur, relatif kepada pusingan pertama |
| **Warna cat potongan silang** | Warna yang digunakan peta untuk mengecat sapuan bersilang (v1.47) |
| **Kelegapan cat** | Setelus mana warna itu (20–100%), supaya anda boleh membandingkan kedua-dua sapuan (v1.47) |
| **Jarak laluan** | **25 / 30 / 35 cm** (nilai yang diterima oleh pemotong rumput) |
| **Urutan potongan** | **Dalam dahulu**, **Perimeter dahulu**, atau **Dalam sahaja** |
| **Pusingan perimeter** | Berapa banyak pusingan tepi |
| **Arah perimeter** | **Ikut jam**, **Lawan jam**, atau **Rawak** |
| **Pusingan sempadan zon larangan** | Pusingan di sekeliling kawasan larangan |
| **Pengelakan halangan** | **Tiada**, **Sentuh sahaja**, **Pintar** atau **Pintar (elak rumpai semasa bergerak)** |
| **Pengesanan halangan perimeter** | **Tiada**, **Sentuh sahaja** atau **Pintar** |
| **Ikut tepi tepat** | Hidup/mati |
| **Lumpuhkan nyahcas luaran** | Hidup/mati |

**Setiap satu daripada tetapan ini disahkan pada pemotong rumput selepas ia ditulis** — termasuk tetapan yang ditetapkan kepada
nilai "mati" atau sifar. Itu penting: tetapan sebegitu dahulunya tercicir secara senyap dalam perjalanan ke
pemotong rumput, jadi memilih "Perimeter dahulu" (atau mematikan sesuatu) kelihatan seperti disimpan tetapi tidak pernah
benar-benar digunakan. Jika penulisan tidak disahkan, toolkit memberitahu anda dan bukannya mendakwa berjaya.

---

## 🎨 Corak potongan ✅

| Corak | Apa yang dilakukannya |
|---|---|
| **Zigzag** | Gerakan ke depan dan ke belakang yang standard. |
| **Papan Catur (potongan silang)** | Potongan silang / corak catur — dua pusingan bersilang, pada sudut silang pilihan anda. |
| **Zigzag Adaptif** | Zigzag yang menyesuaikan diri dengan bentuk zon. |

Corak catur dihantar dengan gabungan tetapan tepat yang diperlukan oleh pemotong rumput untuk melakukan
kedua-dua pusingan bersilang dengan betul — disahkan pada mesin sebenar. Jika Papan Catur tidak pernah kelihatan
berfungsi untuk anda sebelum ini, inilah sebabnya.

### Melihat apa yang diliputi oleh sapuan bersilang *(v1.47)*

Potongan silang memotong zon yang sama **dua kali, dalam dua arah**. Kedua-duanya dahulu dicat dengan hijau
yang sama, jadi tiada cara untuk mengetahui sama ada sapuan kedua telah tertinggal sesuatu jalur.

Sapuan bersilang kini dicat dalam **warnanya sendiri** — oren secara lalai — di atas sapuan pertama.
Mana-mana tempat yang belum dicapainya masih kelihatan sebagai dipotong di bawahnya, jadi bahagian yang tertinggal menonjol semasa
masih berbaloi untuk berbuat sesuatu mengenainya.

Warna itu dan **Kelegapan cat** (setelus mana ia) terletak betul-betul di sebelah kotak semak **Potongan silang**, di sini dan
dalam panel berbilang pusingan. Ia ialah satu tetapan: ubahnya di mana-mana tempat dan yang satu lagi turut berubah. Turunkan
**Kelegapan cat** untuk melihat sapuan pertama menerusi sapuan kedua dan membandingkannya.

Kedua-dua warna kekal pada peta selepas potongan — melalui potongan yang selesai, yang dibatalkan, dan kepulangan
ke dok. Memulakan potongan baharu mengosongkan cat **hanya bagi zon yang benar-benar akan dipotong oleh potongan itu**;
semua yang lain kekal seperti yang anda tinggalkan. Butang 🗑️ masih mengosongkan semuanya bagi pemotong rumput itu.

> **Dibaiki dalam v1.47.1:** pada v1.47.0 warna ini boleh muncul pada potongan yang **bukan** potongan silang —
> peta dicat hijau semasa pemotong rumput memotong, kemudian sebahagiannya diwarnakan semula oren di belakang mesin. Ia
> menganggap sempadan pusingan biasa (dari bahagian dalam ke pusingan perimeter, atau beralih ke zon
> seterusnya) sebagai permulaan sapuan bersilang. Warna silang kini hanya digunakan apabila zon itu
> benar-benar ditetapkan kepada potongan silang. Jika anda mempunyai warna oren akibat ini, ia hilang dengan sendirinya apabila anda mengemas kini —
> liputan anda tidak terjejas.

---

## ⧉ Potongan berbilang pusingan (kejar semula) 🧰

Untuk rumput yang tinggi atau terlalu panjang — potong zon yang sama beberapa kali dalam satu larian, menurunkan rumput
secara beransur-ansur dan bukannya memotongnya hingga botak. Butiran penuh pada halaman **[tab Ikhtisar](Overview-Tab-ms)**.

**Setiap pusingan membawa tiga tetapannya sendiri:**

| Setiap pusingan | |
|---|---|
| **Ketinggian potongan** | serendah mana pusingan itu memotong |
| **Kelajuan memotong** | lebih perlahan memotong lebih baik dalam rumput tebal dan lebih lembut pada motor bilah |
| **Kelajuan bilah** | Eco / Standard / Kuasa / Turbo untuk pusingan itu |
| **Jarak laluan** | sejauh mana jarak antara garisan pusingan itu (25/30/35 cm) — lebih lebar pada awalnya untuk membuang sebahagian besar rumput, lebih rapat untuk kemasan |

Jadi larian dua pusingan boleh merangkak melalui pusingan pertama pada Turbo dan 4" (kira-kira 10 cm), kemudian selesai dengan lebih pantas dan senyap
pada 2" (kira-kira 5 cm). Tetapan biasa anda dikembalikan secara automatik apabila larian tamat.

**Zon yang lebih besar daripada satu cas boleh dikendalikan.** Jika bateri habis di tengah-tengah pusingan, pemotong rumput kembali ke dok,
mengecas semula, dan menyelesaikan pusingan itu dengan sendirinya (tingkah laku Cas semula & Sambungnya) — larian ditahan
dan pusingan seterusnya hanya dihantar apabila pusingan semasa benar-benar tamat. Ikhtisar menunjukkan
"Berbilang pusingan · Pusingan 1/2 ditahan" semasa ia menunggu. Jika Cas semula & Sambung dimatikan pada pemotong rumput,
larian menunggu di dok sehingga anda sendiri menyambung pusingan yang belum selesai.

**Waktu Jangan Ganggu juga dikendalikan** *(v2.13)*. Jika ia bermula di tengah-tengah larian, pemotong rumput berhenti untuknya dengan potongannya
belum selesai; Toolkit membiarkan tugas itu, menahan pusingan seterusnya sehingga waktu itu tamat, dan jika pemotong rumput tidak
meneruskan dengan sendirinya beberapa minit selepas ia tamat, menghantarnya keluar semula untuk menyelesaikannya. Log peristiwa menyatakan bila waktu itu
bermula.

### Potongan silang bagi sesuatu pusingan

Tetapkannya **dalam panel berbilang pusingan itu sendiri**, di bawah Perimeter (tepi) — tandakan **Tambah pusingan potongan
silang (catur)** dan pilih:

- **Pusingan terakhir sahaja** — pilihan biasa. Pusingan biasa menurunkan rumput; pusingan kemasan
  dipotong silang pada ketinggian akhir anda.
- **Pusingan pertama sahaja**
- **Setiap pusingan**

Sudut silang juga ditetapkan di situ. Sejak v2.12.0, pusingan potongan silang mengekalkan sudut jalur yang anda
pilih (Dioptimumkan atau sudut anda sendiri) — sudut silang adalah relatif kepada pusingan pertama itu, seperti yang dilakukan oleh aplikasi rasmi
3.0.10. Corak biasa anda dipulihkan apabila larian selesai.

**Sudut potongan** membolehkan pusingan bukan silang menggunakan sudut tetap walaupun semasa anda
memotong silang, dan **Potong setiap pusingan pada sudut berbeza** menyebarkan pusingan *dari* sudut anda (bukan
dari 0°). Kotak itu tidak tersedia hanya apabila tiada apa-apa untuk diputar — sudut Dioptimumkan tanpa
pusingan potongan silang.

## 🔄 Laraskan ofset sudut potongan — jangan sekali-kali membuat jalur yang sama dua kali 🧰

Di sebelah **Berbilang pusingan** pada tab Peta terdapat **Laraskan ofset sudut potongan**. Hidupkannya dan pemotong rumput
**menganjak sudut potongannya sedikit selepas setiap potongan yang selesai**, jadi ia tidak sekali-kali memotong ke arah yang sama
dua kali berturut-turut — kemasan menjadi lebih sekata dan alur kurang berkemungkinan terbentuk.

Ia berfungsi **bagi setiap zon, sama seperti setiap tetapan potongan yang lain**: **pilih zon** pada peta untuk menetapkannya
bagi zon tersebut sahaja, atau **jangan pilih apa-apa** untuk menetapkan **lalai bagi setiap zon yang lain**. Zon yang
telah anda suaikan sentiasa mengatasi lalai.

- **Putar setiap potongan sebanyak** — berapa darjah untuk menganjak setiap potongan (**1–179°**). Sudut berbalik semula pada 180°.
- Zon yang ditetapkan kepada **Dioptimumkan** berputar dari arah yang akan dipilih oleh pemotong rumput, jadi zon sudut automatik
  juga berubah-ubah.
- Zon **Papan Catur** dan **Zigzag Adaptif** dibiarkan — corak tersebut memilih arah
  sendiri.
- **Set semula putaran** mengembalikan setiap zon yang terjejas kepada sudut asalnya; putaran kemudian diteruskan dari situ.

Ia berjalan **sebagai ganti** potongan kejar semula Berbilang pusingan, bukan bersamanya. **[Penjadual](Calendar-and-Scheduling-ms)**
mempunyai idea yang sama untuk potongan berulang: **Putar sudut potongan setiap larian** kini membolehkan anda memilih putaran
bagi setiap larian (1–179°) dan bukannya 30° yang tetap.

## Resipi praktikal

**"Rumput saya sudah terlalu panjang."**
Berbilang pusingan, 3 pusingan, ketinggian menurun berperingkat (cth. tinggi → sederhana → ketinggian biasa anda), tandakan
*Potong setiap pusingan pada sudut berbeza*, Perimeter = *Pusingan terakhir sahaja*.

**"Saya mahu jalur yang tidak meninggalkan corak kesan pada rumput."**
Hidupkan **Laraskan ofset sudut potongan** pada tab Peta dan pilih berapa darjah untuk menganjak setiap potongan; atau untuk
potongan berjadual, gunakan **Putar sudut potongan setiap larian** dalam **[penjadual](Calendar-and-Scheduling-ms)**
dengan putaran yang anda mahu.

**"Satu zon kasar dan satu lagi untuk pameran."**
Pilih zon yang kasar → tetapkan ketinggian potongan yang lebih tinggi, bilah Kuasa, jarak yang lebih lebar → Simpan → **Zon terpilih**.
Pilih zon yang satu lagi → tetapkan tetapan biasa anda → Simpan → **Zon terpilih**. Kedua-dua zon dipotong dalam satu larian, setiap satu dengan
tetapannya sendiri.

**"Ia memotong hingga botak berhampiran tepi."**
Cuba matikan **Ikut tepi tepat**, kurangkan pusingan perimeter, serta semak ketinggian potongan khusus dalam zon
itu.

**"Rupa corak catur tidak kelihatan."**
**Corak potongan** = **Papan Catur (potongan silang)**, dan tetapkan **sudut potongan silang** yang jelas berbeza daripada sudut potongan
utama (perbezaan 45–90° paling jelas kelihatan).


## Corak yang tidak pernah anda pilih muncul dalam pratonton?

Pemotong rumput menyimpan tetapannya sehingga sesuatu menulisnya semula — jadi potongan silang yang anda sediakan
lama dahulu (dalam Toolkit atau aplikasi rasmi) masih boleh DISIMPAN pada pemotong rumput walaupun tiada apa-apa
dalam Toolkit yang memilihnya. Sejak v1.51.1, pratonton dan kotak corak menunjukkan keadaan yang disimpan itu
dengan jujur. Untuk mengosongkannya: nyahpilih semua zon, buka Parameter potongan, pilih **Zigzag**,
**Simpan** — pemotong rumput ditulis semula dan setiap pratonton menjadi bersih, secara kekal.

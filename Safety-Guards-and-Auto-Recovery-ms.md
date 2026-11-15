🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Pelindung Keselamatan dan Pemulihan Automatik

🧰 **Toolkit sahaja.** Ciri ini berjalan di latar belakang, memerhati **status** pemotong rumput dan
**kod ralat serta amarannya**, dan bertindak secara automatik — menjeda potongan apabila keadaan
memburuk, serta menghapuskan kerosakan dan menyambung semula apabila ia hanyalah amaran palsu biasa.

Konfigurasikan semuanya dalam **[Tetapan](Settings-Tab-ms)**. Setiap pilihan mempunyai hover **?** yang menerangkannya
dalam bahasa mudah, dan setiap bahagian boleh dihidupkan atau dimatikan secara berasingan. Dengan lebih daripada satu pemotong rumput,
**Tetapan sama untuk semua pemotong rumput** di bahagian atas Amaran & ralat *(v2.8.1)* memberikan setiap pemotong rumput satu set
tetapan ini; apabila dimatikan, anda memilih pemotong rumput yang anda ubah daripada senarai, dan setiap simpanan menamakannya.

> ### ⚠️ Baca ini sebelum anda bergantung pada mana-mana bahagiannya
> - **Ia hanya berfungsi semasa Toolkit berjalan.** Itulah sebabnya perkhidmatan latar belakang
>   yang sentiasa hidup itu penting. Toolkit dimatikan = tiada pelindung.
> - **Ia bukan pengganti pengawasan.** Tiada apa-apa di sini yang menjadikan pemotong rumput selamat ditinggalkan
>   berhampiran orang, haiwan peliharaan atau tangan. Lihat **[Keselamatan dan Penafian](Safety-and-Disclaimer-ms)**.
> - **Perisian tegar pemotong rumput sendiri tetap membuat keputusan muktamad.** Ia akan enggan bergerak selagi
>   bahaya sebenar — seperti diangkat atau dicondongkan — berterusan, tidak kira apa yang diminta oleh Toolkit. Memang
>   begitulah sepatutnya.

---

## Setiap kerosakan mempunyai tetapan mula semulanya sendiri

*(v1.46)* Di bawah **Tetapan → Amaran & ralat**, ralat dan amaran yang boleh dilaporkan oleh pemotong rumput
dikumpulkan mengikut bahagian mesin asalnya — **Bilah & pemotongan, Pacuan & roda, Tersangkut, tergelincir &
halangan, Ke dok, pengecasan & bateri, Navigasi & laluan, RTK & penentuan kedudukan, Penderia & kamera, Henti dalaman &
tidak diketahui**, **Kerosakan lain** (setiap kod lain yang boleh dilaporkan oleh pemotong rumput), serta kumpulan terkunci **Kritikal keselamatan
(tidak pernah dimulakan semula)**.
Buka satu kategori untuk melihat maksud setiap kerosakan dan pilih dua perkara: sama ada Toolkit memulakan semula
potongan untuknya, dan **berapa kali**.

Ini bermakna hentakan bamper boleh dicuba semula sedozen kali manakala kamera yang mati tidak dicuba semula langsung. Sebelum
v1.46, satu suis dan satu kotak "cubaan mula semula maksimum" meliputi setiap kerosakan sekali gus.

**Kerosakan yang dimatikan tidak diabaikan.** Pemotong rumput tetap berhenti, anda tetap dimaklumkan, dan ia
tetap dicatat dalam Log peristiwa. Toolkit cuma tidak memulakannya semula untuk anda — iaitu betul-betul cara
pemotong rumput berkelakuan tanpa Toolkit dipasang.

### Hidup secara lalai

Kebanyakan kerosakan dimulakan semula secara lalai — **matikan** yang anda lebih suka periksa sendiri. Yang berikut bermula
dalam keadaan **mati**: **Berhenti, tiada kod kerosakan dilaporkan**, **Kod yang tidak dikenali Toolkit** *(v2.8.0)*, **Arus
lampau bilah (E#78)**, **Pemulaan gagal berulang kali (E#85)**, **Bilah tersangkut dalam rumput tebal (E#89)**,
**Suhu lampau bilah (E#90)**, dan kod yang mula dinamakan oleh Toolkit dalam v2.8.6 — kerosakan bateri, kemas kini, WiFi,
Bluetooth, peta, saluran dan penderia di bawah **Kerosakan lain** — yang terus berkelakuan seperti kod yang tidak dikenali
(jadi ia hanya dimulakan semula jika anda telah menghidupkan **Kod yang tidak dikenali Toolkit**). Setiap baris
menunjukkan sama ada ia hidup.

**Kod yang tidak dikenali Toolkit** meliputi mana-mana kod kerosakan yang tiada nama baginya. Tiada siapa boleh pasti sama ada
memulakan semula pada kod sedemikian selamat — dua daripadanya ternyata bermaksud "di luar peta" dan memandu pemotong rumput ke
pintu garaj berulang kali — jadi ia dibiarkan melainkan anda menghidupkan baris itu.

### Kerosakan yang sentiasa memerlukan anda

**Terangkat, angkatan tersekat, jatuhan tidak selamat, kecondongan berlebihan, di luar sempadan, di luar peta (#86, #87) dan perancang
laluan kehilangan kedudukan pemotong rumput (#88)** *(tiga yang terakhir sejak v2.8.0)*. Selagi salah satu daripadanya aktif,
Toolkit **tidak menghantar apa-apa langsung** kepada pemotong rumput — ia tidak akan menghapuskan ralat dan tidak akan memulakannya semula.
Perisian tegar berhenti atas sebab tertentu, dan pemotong rumput yang terangkat bermula semula bermakna bilah berputar di tempat
tangan berada. Ia tidak disenaraikan dalam kategori, kerana tiada apa-apa untuk dikonfigurasikan.

### Cara mula semula berfungsi

Toolkit **menghapuskan ralat**, menunggu kiraan detik **Tunggu sebelum mula semula** anda, menghantar **Sambung**, dan
mengulanginya sehingga had kiraan kerosakan itu sendiri sebelum berputus asa dan memaklumkan anda. Makluman menamakan kerosakan sebenar —
cth. *"Isyarat kamera hilang (#32)"*.

Mula semula tidak boleh memaksa kerosakan sebenar hilang. Jika puncanya masih ada, pemotong rumput hanya berhenti semula,
dan untuk itulah kiraan cubaan semula wujud.

**Satu insiden, satu kiraan** *(v2.8.0)*. Kerosakan yang sama yang kembali dalam masa 10 minit selepas mula semula terakhirnya
meneruskan kiraan mula semula itu dan bukannya memulakan kiraan baharu, dan kiraan hanya bermula semula selepas 30
saat pemotongan sebenar. Sebelum ini, sebarang sambungan yang memandu selama 3 saat menetapkannya semula, jadi pemotong rumput boleh dihantar semula
ke halangan yang sama berulang kali.

**Sambungan disahkan, bukan diandaikan** (v1.45.0). Menghantar arahan dan melaporkan kejayaan
tidak sama dengan pemotong rumput bergerak — sebelum v1.45.0 Toolkit melakukan yang pertama, dan selepas
dek pemotong dinaikkan, hanya kira-kira satu daripada empat pemotong rumput benar-benar bergerak semula. Kini ia memerhati
status pemotong rumput sendiri dan **terus menghantar semula sehingga pemotong rumput benar-benar bekerja**, kemudian merekodkan
hasilnya dalam log peristiwa: **`resume_confirmed`** dengan bilangan cubaan yang diperlukan, atau
**`resume_not_confirmed`** dengan keadaan pemotong rumput tersekat. Jika pemotong rumput anda tidak bermula semula,
entri kedua itulah yang perlu dicari — dan berbaloi disertakan jika anda melaporkannya.

### Apa yang dipindahkan dalam v1.46

Perkara ini dahulu mempunyai kotak sendiri dan kini menjadi tetapan pada baris kerosakan masing-masing. Pilihan sedia ada anda
dibawa bersama.

| Dahulu | Kini |
|---|---|
| Sertakan amaran bilah dalam pemantauan | Baris W#11 / W#12 / W#13 / W#32 di bawah **Bilah & pemotongan** |
| Hapus automatik bamper tersekat (E44) + Cubaan hapus E44 maksimum | Baris **Bamper tersekat (E#44)** di bawah Halangan & bamper |
| Cubaan mula semula maksimum (satu had untuk semua) | Kiraan sendiri setiap kerosakan |
| Apabila bateri lemah (#31), kembali ke dok | Baris **Bateri lemah (E#31)** — ia kembali untuk mengecas, jadi tiada kiraan cubaan semula |

**Motor terlampau panas (E#2)** dan **Suhu lampau bilah (W#11)** menunggu anda sejak v1.46; sejak v1.55.0 ia
dimulakan semula secara lalai seperti kerosakan bernama yang lain — matikan barisnya jika anda lebih suka memeriksanya sendiri.

### Pemulihan kerosakan RTK

**Ralat** RTK dan penentuan kedudukan perisian tegar sendiri kini ialah baris biasa dalam senarai kerosakan, di bawah **RTK &
penentuan kedudukan**, dipulihkan melainkan anda mengecualikannya — tiada lagi suis berasingan pada tab Peta
*(v1.55.0)*.
Apa yang istimewa tentangnya tidak berubah: kunci yang buruk ialah **keadaan, bukan peristiwa**, jadi menghapuskannya semasa
kunci masih buruk hanya menimbulkannya semula. Oleh itu Toolkit menunggu kunci kembali dan **kekal
kembali** sebelum setiap cubaan, dan cubaan yang ditahan tidak dikira. Ini berbeza daripada pelindung ketepatan
dan pautan di bawah — kedua-duanya memerhati kualiti yang diukur dan menunggu ia **pulih**, tanpa kiraan.

## 🛟 Naikkan dek untuk melepaskan diri

Pemotong rumput yang terperangkap dalam rumput tebal biasanya melaporkan **bilah tersekat**; yang tersangkut pada permukaan tanah
melaporkan **tersangkut** atau **gelinciran roda**. Dalam kedua-dua kes, menaikkan dek pemotong biasanya sudah cukup
untuk membolehkannya memandu keluar.

Dengan ciri ini dihidupkan, pemulihan menjadi: **hapuskan ralat → naikkan dek ke tetapan tertinggi → sambung**.
Ia kemudian kembali ke ketinggian biasa anda sebaik sahaja pemotong rumput telah memotong **tanpa masalah** selama tempoh yang anda
tetapkan — sebarang kerosakan baharu memulakan semula jam itu, jadi dek tidak pernah diturunkan terus ke kawasan
yang menyekatnya.

| Tetapan | |
|---|---|
| **Naikkan dek untuk melepaskan diri** | Hidup/mati — **mati secara lalai**, kerana ia mengubah ketinggian potongan pada rumput anda |
| **Cubaan menaikkan dek** | 1–5, lalai **2** |
| **Kembali ke ketinggian biasa selepas** | Saat pemotongan tanpa masalah, lalai **90** |

- Digunakan **hanya** untuk kerosakan tersekat / tersangkut / gelincir. Kerosakan bamper, bateri, GPS atau kamera tidak pernah menaikkan
  dek — dek yang lebih tinggi tidak membetulkan mana-mana daripadanya.
- **Dihadkan dengan sengaja.** Sebaik sahaja cubaan anda habis, Toolkit berhenti, membiarkan pemotong rumput dijeda dan
  memaklumkan anda. Bilah yang benar-benar tersekat, atau pemotong rumput yang benar-benar tersangkut walaupun pada ketinggian maksimum, tidak
  boleh dicuba semula selama-lamanya.
- Ketinggian **sentiasa dikembalikan** — termasuk jika potongan tamat, anda membatalkan, atau Toolkit dimulakan semula
  di tengah-tengah penyelamatan. Ia tidak pernah dibiarkan dinaikkan.
- Setiap penaikan dan pengembalian dicatat dalam **Log peristiwa** bersama ketinggian dan nombor cubaan.

## Rintangan bilah — tersekat, tersangkut, arus lampau, suhu lampau

Mengesan bilah yang bergelut atau berhenti **walaupun pemotong rumput masih melaporkan "Memotong"**.
Ia menjeda pemotong rumput dan memulihkannya dengan tetapan yang sama seperti di atas.

Inilah yang menyelamatkan motor bilah daripada terbakar dalam rumput basah dan tebal.

## Bamper tersekat (E#44)

**Amaran palsu** yang paling biasa pada mesin ini. Barisnya ialah **Bamper tersekat (E#44)** di bawah **Tersangkut,
tergelincir & halangan → Halangan & bamper**, hidup secara lalai: Toolkit **menghapuskannya dan menyambung semula**, sehingga
bilangan cubaan baris itu (1–100; kosong menggunakan **Cubaan** global).

Sejak v1.45.0 ia menunggu **Tunggu sebelum mula semula (saat)** dahulu, seperti setiap kerosakan lain. Dahulu
ia menghapuskannya serta-merta tanpa mengira apa yang anda tetapkan di situ, yang menyebabkan tetapan itu kelihatan rosak.

## Tersangkut / rintangan ("Melepaskan diri")

"Tersangkut — melepaskan diri" ialah **gerakan pemotong rumput sendiri**: ia terlanggar sesuatu, lalu ia berundur, membelok
dan mencuba lagi — biasanya terlepas dalam beberapa saat. **Hentikan pemotong rumput apabila ia menemui rintangan** memberinya
**30 saat** untuk membebaskan diri dahulu, seperti yang dilakukan aplikasi rasmi, dan hanya menjeda jika ia
masih tersangkut selepas itu. Setiap versi sebelum v2.2.3 menjedanya serta-merta sebaik keadaan itu muncul. Kod
bilah terhenti (pemotong tersekat) masih ditangani serta-merta. Sama ada ia dimulakan semula selepas itu ditentukan oleh
baris "Pemotong rumput tersangkut — cuba membebaskan diri" di bawah Tersangkut, tergelincir & halangan.

Log peristiwa merekodkan saat ia bermula: **Pemotong rumput menghadapi rintangan — membiarkannya membebaskan diri**. Jika anda
melihatnya beberapa kali sehari di satu tempat, tempat itu mempunyai halangan atau bibir yang terus menyangkut pemotong rumput.

## 🛰 Pelindung ketepatan RTK — Jeda apabila RTK hilang

Menjeda potongan apabila **RTK hilang** — tiada kunci, atau hanya GPS biasa — dan menyambung semula apabila ia pulih, supaya ia tidak memotong
semasa tidak pasti di mana ia berada.

*(v2.14.9)* Suisnya, **Jeda apabila RTK hilang** (Peta → Ketepatan RTK), ialah **suis yang sama dengan Jeda apabila RTK hilang dalam
aplikasi Lymow rasmi**, disimpan oleh pemotong rumput: hidupkan atau matikan di mana-mana satu dan yang satu lagi menunjukkannya. Apabila ia hidup, pemotong rumput juga
berhenti sendiri jika RTK kekal hilang (ia terlebih dahulu memandu menggunakan kameranya sehingga 30 minit), dan Toolkit menjeda potongan
sebaik sahaja RTK hilang dan menyambungnya semula apabila RTK baik semula. Baris di bawah suis menyatakan apa yang dilaporkan oleh pemotong rumput.

Pelindung ini berfungsi sendiri: tiada apa-apa dalam Tetapan perlu dihidupkan untuknya. Anda boleh menambah pencetus *(v2.14.11)*:

- **Jeda juga apabila ketepatan lemah** — mati secara lalai — dengan had **Jeda jika ketepatan lebih teruk daripada**: jeda semasa
  pemotong rumput masih mempunyai RTK tetapi anggaran ketepatannya lebih teruk daripada had itu (pemotong rumput dengan RTK Terkunci boleh melaporkan
  ±0.40 m di bawah pokok). Ia kekal hidup untuk anda jika anda telah menukar had itu sebelum v2.14.11. Had yang disimpan pada zon atau
  saluran tetap terpakai di situ.
- **Jeda juga pada Kunci apung** (bacaan Apung pemotong rumput, kira-kira 40 cm)
- **Jeda juga pada Tiada kunci** (tiada kunci satelit langsung, atau hanya GPS biasa yang tepat dalam lingkungan meter). Dinilai daripada
  dua bacaan: bendera penentuan kedudukan pemotong rumput dan status penerima RTK sendiri, yang diminta oleh pelindung
  setiap beberapa saat — bacaan Terkunci atau Apung yang baharu daripada penerima dikira sebagai kunci, kerana
  bendera itu sahaja membaca GPS selama 5 hingga 30 saat selepas setiap kali meninggalkan dok sedangkan penerima
  kekal Terkunci pada ketepatan sentimeter (v2.2.2)

Dua peraturan tambahan itu dikelabukan sehingga pelindung itu sendiri dihidupkan — sesuatu pilihan tidak pernah boleh ditukar tanpa
suis yang diperlukannya, dan ketikan pada pilihan yang dikelabukan menamakan suis itu. Tetingkap menunjukkan secara langsung apa yang
dilihat oleh pelindung dan apa yang akan dilakukannya, setiap jeda disahkan oleh keadaan Dijeda pemotong rumput sendiri, dan jeda yang
ditahan oleh pelindung (dalam zon langkau dok, semasa ke dok) atau tidak dapat disahkan ditulis ke log peristiwa.

Ambang boleh ditetapkan **setiap zon atau saluran** — ketat di sebelah jalan raya, longgar di padang terbuka. Lihat
**[Peta Haba RTK dan Pautan](RTK-and-Link-Heat-Maps-ms)**.

**Dok dalam bangsal atau garaj** *(v2.14.11)*: kunci biasanya lemah betul-betul di dok, jadi pelindung tidak pernah menjeda pada
**saluran dok** peta, mahupun semasa pemanduan keluar dari dok sehingga kunci baik yang pertama dalam potongan itu — tiada tetapan
diperlukan. **Langkau berhampiran dok** menambah jarak anda sendiri (sehingga 15 m). Had yang anda simpan pada saluran dok
masih terpakai di situ.

Setiap jeda dan sambungan **direkodkan bersama lokasi dan ketepatan** pada masa itu.

**Anda sentiasa menang** *(v2.8.1)*: apabila anda menekan **Batal**, **Jeda** atau **Dok** semasa pelindung RTK atau pautan
sedang menahan jedanya sendiri, pelindung itu melepaskannya — ia tidak akan menyambung semula pemotong rumput kemudian apabila isyarat kembali.
Log peristiwa menyatakannya ("Sambung automatik pelindung digugurkan").

**Sambung anda juga menang** *(v2.14.11)*: sambung pemotong rumput — dari aplikasi rasmi, Toolkit lain atau Toolkit ini — semasa
pelindung RTK atau pautan sedang menahan atau akan menjeda, dan pelindung itu **berundur** dan bukannya menjedanya semula. Ia mengawasi
semula setelah isyaratnya baik selama beberapa saat, atau pemotong rumput kembali di doknya. Log peristiwa menyatakan "Pelindung
berundur" dan "Pelindung mengawasi semula".

**Apa yang anda lihat pada skrin** *(v2.14.11)*: jeda yang dihantar oleh pelindung dan diterima oleh pemotong rumput tidak pernah ditunjukkan sebagai "Arahan tidak dapat
dihantar", walaupun awan lambat mengesahkannya (contohnya apabila aplikasi rasmi dibuka pada akaun yang sama)
— keadaan Dijeda pemotong rumput sendiri ialah jawapannya. Amaran yang berulang ditunjukkan sekali, bersama kiraan (×3). Setiap perubahan pada
tetapan pelindung direkodkan dalam log peristiwa bersama nilai lama dan baharunya.

## 📡 Pelindung pautan RTK

Pelindung **berasingan dan bebas** yang menjeda potongan sebaik sahaja **pautan radio antara
stesen pangkalan RTK dan pemotong rumput terputus**.

Inilah mod kegagalan apabila pemotong rumput berhenti menerima pembetulan dan **hanyut keluar sempadan**,
dan ia masalah yang berbeza daripada kunci satelit yang lemah — itulah sebabnya ia pelindung yang berbeza.

- Ia **menjeda di tempat**, menunggu, dan **menyambung semula secara automatik** sebaik sahaja pautan kembali stabil.
- Ia sengaja **tidak akan ke dok secara automatik**, kerana ke dok juga memerlukan pautan.
- Pilihan: *jeda juga apabila pautan hanya lemah*, bukan sahaja apabila terputus sepenuhnya.
- **Setiap zon dan setiap saluran:** kawasan mati LoRa mengikut bentuk muka bumi, dan di kebanyakannya pemotong rumput
  masih menjejak dengan baik menggunakan kameranya — jadi setiap zon atau saluran boleh mengekalkan tetapan global anda (tiada pengatasan, lalai) atau
  ditetapkan kepada **Hanya apabila terputus sepenuhnya (abaikan lemah)** atau **Jangan jeda di sini**. Yang paling ketat menang apabila ia
  bertindih, dan tetapan setiap zon hanya boleh lebih longgar daripada tetapan global anda.
- **Langkau berhampiran dok:** dok dalam garaj atau bangsal ialah kawasan mati kekal; anda boleh memberitahu
  pelindung supaya membiarkan pemotong rumput dalam jarak tertentu daripadanya (sehingga 15 m), supaya ia tidak lagi terkandas di
  satu-satunya tempat yang mesti dapat dipandu keluar.

Kedua-duanya ditetapkan dalam 📡 **Haba pautan ⚙️** pada peta — lihat
**[Peta Haba RTK dan Pautan](RTK-and-Link-Heat-Maps-ms)**.

Jalankannya bersama pelindung ketepatan, salah satu sahaja, atau tiada langsung — kedua-duanya bekerjasama, jadi ia tidak pernah
bercanggah tentang bila hendak menyambung semula. Setiap jeda dan sambungan direkodkan bersama lokasi dan
nilai pautan.

## Bateri lemah (#31) → kembali ke dok

Ralat bateri lemah menghantar pemotong rumput untuk **mengecas dan kemudian menyambung semula secara automatik**, dan bukannya membiarkannya terkandas
di mana-mana di halaman.

---

## 🏠 "Kembali ke dok apabila ralat" milik pemotong rumput sendiri

Pemotong rumput anda mempunyai tetapan **sendiri** yang menghantarnya pulang sebaik sahaja ia menghadapi sebarang ralat. Ia ialah tetapan
yang sama seperti dalam aplikasi Lymow rasmi, dan Toolkit kini menunjukkan dan menetapkannya (**Tetapan → Amaran & ralat**)
supaya kedua-duanya tidak pernah bercanggah.

**Ia mengatasi sambung automatik, dan ia sentiasa menang.** Pemotong rumput bertindak dalam beberapa saat selepas ralat, manakala
sambung automatik sengaja menunggu (15 saat secara lalai) sebelum menghapuskan ralat dan menyambung semula. Jadi apabila tetapan ini
hidup, hasil yang biasa ialah pemotong rumput ditemui **mengecas di dok dengan potongan yang belum selesai** dan bukannya
pemotong rumput yang bergerak semula sendiri.

- Biarkannya **hidup** jika anda lebih suka pemotong rumput yang bermasalah meletakkan dirinya dengan selamat di rumah.
- **Matikan** jika anda mahu sambung automatik menggerakkannya semula di tempat ia berhenti.

Oleh kerana kedua-duanya tidak boleh berfungsi serentak, **menghidupkan Dayakan auto-jeda keselamatan mematikan tetapan ini pada
pemotong rumput** — benar-benar menghantarnya, dan menunjukkan togol terkunci mati bersama sebabnya. Sebelum v1.45.0
Toolkit mengatakan ia telah berbuat demikian tetapi tidak pernah menghantar apa-apa, jadi pemotong rumput terus memandu pulang sendiri sedangkan
skrin mengatakan sebaliknya.

Walau apa pun, Toolkit merekodkan penyerahan itu dalam log peristiwa.

**Sama ada ia kemudian menghantar pemotong rumput keluar semula ialah keputusan anda, bukan keputusan Toolkit.** Sejak v1.46.2,
potongan yang belum selesai hanya disambung semula selepas mengecas apabila **Cas semula & Sambung** dihidupkan
(**Tetapan → Cas semula & Sambung**, disimpan pada pemotong rumput) — ia keluar pada tahap "Sambung selepas mengecas
hingga" **anda**, dan dengan **Jangan Ganggu** dihidupkan hanya dalam tempoh Masa Mula hingga Masa Tamat pemotong rumput, sama seperti pemotong rumput itu sendiri.
Dengan tetapan itu dimatikan, potongan kekal diletakkan sehingga anda menyambungnya sendiri.

**Ke dok ialah satu arahan.** Jika anda menghantar pemotong rumput pulang dengan butang Dok, ia kekal di rumah walaupun
Cas semula & Sambung dihidupkan — sejak v2.7.4 juga selepas Toolkit dimulakan semula atau dikemas kini, dan kod
kerosakan di dok tidak pernah "dihapuskan dan disambung semula" keluar darinya. Hanya **Sambung**, atau memulakan potongan baharu, menghantarnya
keluar semula. Apabila Toolkit atau aplikasi lain terus menggunakan akaun Lymow yang sama, Toolkit tidak memulakan semula apa-apa
sendiri sehingga ia tamat (sepanduk menyatakannya). Sebelum v1.46.2 Toolkit boleh membawanya keluar semula sendiri sebaik sahaja ia selesai mengecas — termasuk
apabila anda sengaja menghantarnya ke dok, untuk melindunginya daripada hujan.

## 📡 Isyarat RTK lemah (E#15)

Isyarat RTK lemah ialah **keadaan, bukan peristiwa sekali sahaja**. Menghapuskan kerosakan semasa isyarat masih
lemah hanya menimbulkannya semula, jadi sejak v1.46.2 pemulihan **menunggu kunci kembali dan kekal
kembali** sebelum menghapuskannya. Cubaan yang ditahan semasa menunggu **tidak dikira dalam had cubaan semula anda**, jadi
pemotong rumput yang kehilangan kuncinya di bawah pokok selama beberapa minit tidak diketepikan selepas tiga cubaan.

Sejak v1.55.0 suis dan kiraan cubaan semulanya ialah baris biasa, **Isyarat RTK lemah (E#15)**, di bawah **RTK &
penentuan kedudukan** dalam **Tetapan → Amaran & ralat**.

## 🚫 Batalkan potongan yang tidak dimulakan oleh Toolkit *(v2.8.1)*

Mati secara lalai, dalam Amaran & ralat. Apabila ia hidup, potongan **baharu** yang dimulakan secara manual daripada aplikasi rasmi, dengan
butang pemotong rumput sendiri, atau oleh Toolkit lain pada akaun yang sama ditamatkan dalam beberapa saat, dan **Selepas membatalkan**
menentukan apa yang dilakukan pemotong rumput: **Hantar ke dok** (tugas itu ditinggalkan, jadi Cas semula & Sambung tidak dapat membawanya
keluar semula) atau **Biarkan di tempat ia berhenti**. Toolkit mengetahui permulaan itu daripada mesej "Pemotongan dimulakan" Lymow sendiri,
walaupun semasa ia terputus sambungan untuk menjimatkan trafik awan.

Ia **tidak pernah** dibatalkan apabila:
- Toolkit ini yang memulakannya (butang, jadualnya sendiri, Mod Armada, berbilang peta, Home Assistant melalui Toolkit ini);
- pemotong rumput meneruskan kerja selepas mengecas (Cas semula & Sambung) atau daripada jeda;
- **jadual yang dibuat dalam aplikasi rasmi** yang memulakannya — Toolkit membaca jadual tersebut daripada pemotong rumput dan juga
  mendengar mesej "Potongan berjadual dimulakan" daripada Lymow, membaca senarai jadual sekali lagi sebelum membatalkan apa-apa,
  dan tidak membatalkan langsung jika ia tidak dapat membacanya.

Log peristiwa menyatakan apa yang berlaku ("🚫 Potongan dibatalkan — Toolkit tidak memulakannya", kemudian sama ada pemotong rumput
mengesahkannya), dan senarai pemberitahuan mempunyai baris **Potongan dibatalkan** sendiri. Biarkannya mati jika anda memulakan potongan secara manual
daripada aplikasi rasmi atau berkongsi akaun dengan Toolkit kedua atau add-on Home Assistant.

**Pulih automatik tidak pernah memulakan semula pemotong rumput di dok** *(v2.8.1)*: kerosakan yang dilaporkan pemotong rumput semasa di dok dibiarkan
untuk anda, walaupun bateri penuh. *(v2.8.6)* **Pengecasan tidak dikesan (#51)** dikira sebagai di dok — log peristiwa menyuruh
anda memeriksa sesentuh pengecasan — dan kerosakan dalam perjalanan pulang disambung semula dalam perjalanan pulang, tidak pernah keluar semula untuk memotong; kerosakan
di tengah-tengah potongan tetap menyambung semula potongan.

## Apa yang direkodkan

Setiap jeda keselamatan, sambung automatik dan cubaan semula dicatat dalam **Log peristiwa** dalam
**[Data Lanjutan](Advanced-Data-Tab-ms)**, bersama tarikh dan masanya, lokasi, dan bacaan yang
mencetuskannya — dan setiap permulaan, jeda dan sambungan menyatakan siapa yang menyebabkannya. **Rekod peristiwa** yang dimatikan hanya menyembunyikan
kod ralat dan amaran pemotong rumput; segala yang lain **sentiasa** direkodkan.

**Log disimpan pada cakera.** Ia kekal selepas dimulakan semula, dikemas kini, dan pelayar ditutup — jadi "apa yang dilakukan
Toolkit pada pukul 3 pagi?" ialah soalan yang benar-benar boleh anda jawab keesokan paginya.

**⬇️ Muat turun (.txt)** pada log itu ialah apa yang perlu dilampirkan pada laporan pepijat.

## Konfigurasi permulaan yang dicadangkan

| Pelindung | Dicadangkan |
|---|---|
| Baris **Bamper tersekat (E#44)** | **Hidup** (lalai) — ia hampir selalu amaran palsu |
| Mula semula kerosakan | Segala-galanya dimulakan semula secara lalai sekarang — **matikan** kerosakan yang anda lebih suka periksa sendiri, dan kekalkan **Cubaan** global pada tahap sederhana (segelintir, bukan berdozen) |
| Rintangan bilah (**Hentikan pemotong rumput apabila kerosakan muncul di tengah potongan** / **…apabila ia menemui rintangan**) | **Hidup** |
| Pelindung ketepatan RTK | **Hidup**, longgar secara global, ketat pada zon berhampiran jalan raya atau cerun curam |
| Pelindung pautan RTK | **Hidup** jika pemotong rumput anda pernah menjadi luar talian di tengah-tengah potongan — kemudian kecualikan kawasan mati tertentu yang telah anda sahkan pada peta Haba pautan |
| Baris **Bateri lemah (E#31)** — kembali ke dok | **Hidup** |
| Naikkan dek untuk melepaskan diri | **Hidup** jika anda memotong rumput tinggi atau tanah tidak rata — 2 cubaan, kembali selepas 90 s |

Mulakan secara berhati-hati, kemudian lihat **Log peristiwa** selepas seminggu. Jika sesuatu pelindung kerap menjeda,
pelindung itu bukan masalahnya — ia memberitahu anda sesuatu yang benar tentang tempat itu.

---

## ⚠️ Bantu menjadikannya lebih baik

Pemulihan kerosakan memerlukan **maklum balas dunia sebenar** — terdapat lebih banyak kod ralat di luar sana daripada yang
akan dihasilkan oleh mana-mana satu laman. Jika pemotong rumput anda mengeluarkan kod dan Toolkit menanganinya dengan baik, atau
menanganinya dengan buruk, sila beritahu:

- **Kod apa** ia (Log peristiwa menamakannya)
- **Apa yang berlaku** — adakah ia pulih, berulang dalam gelung, atau berputus asa?
- **Apa yang anda jangkakan**

Siarkannya dalam [kumpulan Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/) atau buka
[isu](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Beginilah sebenarnya
logik pemulihan menjadi lebih baik.

🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt) · [🇨🇳 简体中文](Maps-Zones-and-Backups-zh) · [🇵🇱 Polski](Maps-Zones-and-Backups-pl) · [🇭🇷 Hrvatski](Maps-Zones-and-Backups-hr) · [🇸🇮 Slovenščina](Maps-Zones-and-Backups-sl) · [🇳🇴 Norsk bokmål](Maps-Zones-and-Backups-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Maps-Zones-and-Backups-ta)

# Peta, Zon dan Sandaran

Peta anda — zon, saluran, kawasan larangan, dok dan pangkalan RTK — disimpan pada pemotong rumput dan dalam akaun
Lymow anda. Toolkit membacanya secara langsung, melukisnya dengan tepat, dan memberi anda alat sandaran dan
pemulihan yang tiada dalam aplikasi rasmi.

> **Penyuntingan peta juga berfungsi melalui awan** *(v2.11.0)*. Dari **[tab Kawalan jauh](Remote-Tab-ms)** anda boleh menamakan semula,
> memadam, menggabungkan dan membahagi zon, dan **✏️ Sunting Peta** mencipta zon baharu, kawasan larangan atau saluran, atau melukis semula sempadan
> dengan memandu pemotong rumput menggunakan gambar langsung — tanpa Bluetooth. Di sekeliling peta, Toolkit menambah penamaan, penyandaran,
> memulihkan, menyalin antara pemotong rumput, dan memotong merentasi beberapa peta.

## Memilih dan memotong zon ✅

Ketik zon pada peta untuk memilihnya, kemudian gunakan butang terapung **Potong zon terpilih**.

**Tiada had buatan.** Toolkit membenarkan anda memilih dan memotong **mana-mana** zon — termasuk
zon merentasi lebih daripada satu peta, dan zon yang baru anda gabungkan dalam aplikasi rasmi yang belum mempunyai
nama. Zon tidak pernah dikelabukan sebagai “tidak dapat dicapai”. Sesuatu zon boleh dipotong selagi **pemotong rumput**
mendayakannya, peraturan yang sama yang digunakan oleh aplikasi rasmi. Jika pemotong rumput benar-benar tidak dapat sampai
ke sesuatu tempat, *ia sendiri* melaporkan “Zon tidak dapat dicapai” — penentuan itu milik perisian tegar
Lymow, bukan Toolkit.

**Pilihan anda kekal walaupun aplikasi ditutup.** Mulai v1.46.2, jika anda memilih zon, memulakan potongan dan kemudian
menutup Toolkit, membukanya semula akan mengembalikan zon yang dipilih **bersama nombor urutan potongannya**, selagi
potongan itu berjalan. Hanya zon yang wujud pada peta yang sedang dimuatkan dipulihkan, dan
potongan yang anda mulakan daripada aplikasi rasmi dipulihkan daripada senarai zon pemotong rumput itu sendiri. Sebaik sahaja potongan selesai,
tiada apa yang dipulihkan — tugas yang telah selesai tidak pernah melukis semula pilihannya.

## Namakan semula zon ✅ — tanpa Bluetooth

Pilih **satu** zon dan tekan **Namakan semula zon**. Nama itu dihantar ke pemotong rumput melalui awan — saluran
yang sama yang digunakan oleh aplikasi rasmi — dan Toolkit kemudian **membaca semula peta** dan mengesahkan
nama baharu benar-benar diguna pakai sebelum memberitahu anda ia berjaya.

Ini amat berguna untuk zon yang baru digabungkan dan belum bernama, supaya anda boleh memilihnya
dengan mudah kemudian. Nama baharu itu turut muncul dalam aplikasi rasmi.

## 🧩 Guna Berbilang Peta — memotong merentasi lebih daripada satu peta 🧰

Pemotong rumput menyimpan **satu peta aktif pada satu masa**, sebab itulah aplikasi rasmi langsung tidak boleh memotong merentasi
beberapa peta. Toolkit mengatasinya:

1. Hidupkan **Guna Berbilang Peta** dan tindihkan zon peta tersimpan yang lain di atas peta semasa.
2. Ketik zon merentasi **kedua-dua** peta, mengikut urutan yang anda mahu ia dipotong.
3. Mulakan potongan — ia berjalan sebagai **satu tugas**.

Di sebalik tabir, Toolkit mengumpulkan zon mengikut peta dan menyusunnya: ke dok (titik selamat
yang dikongsi oleh semua peta), tukar peta aktif, potong kumpulan itu, dan teruskan ke kumpulan seterusnya.

> **Syarat:** kedua-dua peta mesti menggunakan **dok yang sama**. Ia boleh menggunakan **pangkalan RTK yang berbeza**
> *(v2.7)*: setiap peta tersimpan merekodkan pangkalan yang digunakan semasa ia dibuat, dan apabila larian bertukar ke peta
> yang dibuat dengan pangkalan lain, Toolkit mengikat pemotong rumput pada pangkalan itu, menunggu pemotong rumput mengesahkannya,
> kemudian menunggu pautan RTK sebelum memotong. Jika pemotong rumput menolak ikatan itu, larian berhenti dan
> menyatakan sebabnya. Hartanah yang besar dengan beberapa pangkalan boleh dipotong dalam satu larian.

Oleh kerana ini diatur oleh Toolkit, Toolkit mesti terus berjalan sepanjang larian. Terdapat
kawalan **Gugurkan multi-peta** jika anda perlu menghentikannya di pertengahan jalan.

## 💾 Sandaran peta ✅

Dalam **[Tetapan](Settings-Tab-ms)** → Peta:

| Tindakan | Apa fungsinya |
|---|---|
| **Sandarkan pemotong rumput yang bersambung** | Menyimpan salinan peta semasa pemotong rumput |
| **Namakan semula** | Beri nama yang bermakna — “Musim bunga, sebelum gabung” |
| **Pulihkan → *pemotong rumput*** | Menolak peta tersimpan ke pemotong rumput yang dipilih dalam Tetapan — dan mengikat pangkalan RTK yang digunakan semasa ia dibuat, jika berbeza daripada pangkalan yang diikat sekarang |
| **Padam** | Membuang titik pemulihan |
| **Tunjuk sandaran daripada** | Menyenaraikan titik pemulihan pemotong rumput lain. Memulihkan salah satunya ke pemotong rumput ini ialah cara anda **menyalin peta antara pemotong rumput** yang berkongsi pangkalan RTK yang sama |

### Bila perlu menyandarkan

- **Sebelum anda memetakan semula, menggabungkan atau membahagi zon** dalam aplikasi rasmi. Kesilapan pemetaan sukar
  dibuat asal, dan sandaran hanya mengambil beberapa saat. (Suntingan peta dari tab Kawalan jauh menyandarkan peta dahulu dengan sendirinya.)
- **Sebelum kemas kini perisian tegar.**
- **Sebelum menyahpasang Toolkit**, jika anda mahu menyimpan salinan (lihat
  **[Menyahpasang](Uninstalling-ms)**).
- Sekali-sekala, saja-saja. Peta anda mewakili berjam-jam sebenar berjalan di sepanjang sempadan.

### Memulihkan

Memulihkan menggantikan peta semasa pemotong rumput. Pemotong rumput sepatutnya **melahu dan di dok** semasa anda
melakukannya. Selepas pemulihan, biarkan Toolkit membaca semula peta — anda akan melihat zon dilukis semula — sebelum
memulakan potongan.

Setiap sandaran dalam senarai menunjukkan **pangkalan RTK** yang digunakan semasa ia dibuat dan sama ada itu pangkalan yang
diikat pada pemotong rumput sekarang *(v2.7)*. Memulihkan peta yang dibuat dengan pangkalan berbeza akan mengikat pangkalan itu
secara automatik, arahan yang sama yang dihantar oleh aplikasi Lymow apabila anda memasangkan pangkalan; Toolkit menunggu
pemotong rumput mengesahkannya dan memberitahu anda hasilnya. Jika pemotong rumput menolak, ia kekal pada pangkalan
semasanya.

> ⚠️ **Menyalin peta ke pemotong rumput lain hanya berfungsi jika kedua-dua pemotong rumput menggunakan pangkalan RTK yang sama**, kerana
> koordinat peta adalah relatif kepada kedudukan sebenar pangkalan itu. Salin peta ke pemotong rumput
> pada pangkalan yang berbeza dan zon akan berada di tempat yang salah di atas tanah.

## Di mana data peta anda disimpan, dan mengapa ia sensitif

Peta anda ialah **sempadan GPS hartanah anda**. Toolkit menyimpannya pada komputer anda sendiri:

| Platform | Lokasi |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | di dalam folder pemasangan |
| Docker | folder `./data` di sebelah `docker-compose.yml` |
| Home Assistant | folder data kekal add-on |

> 🔒 **Jangan sekali-kali tampal data peta atau GPS mentah ke dalam isu awam, siaran forum atau komen Facebook.**
> Itu lokasi rumah anda. Lihat
> **[Melaporkan Pepijat dan Isu Keselamatan](Reporting-Bugs-and-Security-ms)**.

## Menjajarkan foto satelit 🧰

Imejan satelit biasanya tersasar beberapa kaki (lebih kurang satu meter), menyebabkan zon anda kelihatan salah walaupun
zon itu sempurna. Pada peta, klik **🔓 Buka kunci imejan**, seret **foto** sehingga
ia sepadan dengan zon sebenar anda, kemudian kuncinya semula.

**Zon anda tidak pernah berganjak — hanya imej latar yang bergerak.** Penjajaran diingati bagi setiap
lokasi dan penyedia imejan, dikongsi oleh setiap pemotong rumput di situ; dengan dua atau lebih pangkalan RTK, setiap pangkalan mendapat penjajarannya sendiri
(**Tetapan → Berbilang RTK → Jajarkan imejan**).


### 🗺️ Nama jalan pada peta satelit *(v1.46)*

Dengan **Satelit** dan **Peta jalan** kedua-duanya dihidupkan, anda mendapat paparan hibrid: jalan dan nama tempat
dilukis di atas foto udara, jadi anda dapat melihat laman dan masih boleh mengenal pasti jalan yang mana satu. Dengan
satelit dimatikan, Peta jalan menjadi latar seperti sebelumnya. Dengan kedua-duanya dimatikan, anda mendapat latar kosong yang
berfungsi sepenuhnya di luar talian.

Label tidak pernah dialihkan oleh **🔓 penjajaran imejan** — itu mengalihkan *foto* untuk dipadankan dengan
zon anda, dan label sudah berada di tempat yang betul.


## Keselamatan berbilang pemotong rumput 🔒

Peta setiap pemotong rumput diasingkan dengan ketat. **Tiada perubahan peta, dan tiada potongan, boleh dihantar sehingga
peta langsung pemotong rumput itu sendiri telah tiba** — jadi sesuatu arahan tidak akan bertindak pada peta pemotong rumput lain, yang boleh
menyebabkan robot kehilangan kedudukannya.

Mulai v1.46.2, kawasan peta tidak lagi kosong semasa perkara itu berlaku. **Peta terakhir yang anda simpan untuk pemotong rumput
ini** dilukis serta-merta, berlabel *“Menunjukkan peta daripada akaun Lymow anda (dibaca … lalu) — perubahan dikunci sehingga pemotong rumput menghantar petanya sendiri.”*,
dan digantikan sebaik sahaja peta langsung tiba. Setiap tindakan peta kekal dikunci sehingga itu, tepat seperti sebelumnya — anda boleh melihat, tetapi anda tidak boleh mengubah apa-apa atau
memulakan potongan pada peta yang belum disahkan oleh pemotong rumput.

Jika aliran itu terganggu, Toolkit kini **meminta semula dengan sendirinya** dan bukannya terus kekal pada
“Memuatkan peta semasa pemotong rumput ini…” tanpa had. Keadaan itu dahulu paling kerap berlaku sejurus selepas
kemas kini, dan memerlukan aplikasi rasmi dibuka untuk memecahkannya.

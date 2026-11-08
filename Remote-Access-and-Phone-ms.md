🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt) · [🇨🇳 简体中文](Remote-Access-and-Phone-zh) · [🇵🇱 Polski](Remote-Access-and-Phone-pl) · [🇭🇷 Hrvatski](Remote-Access-and-Phone-hr) · [🇸🇮 Slovenščina](Remote-Access-and-Phone-sl) · [🇳🇴 Norsk bokmål](Remote-Access-and-Phone-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Remote-Access-and-Phone-ta)

# Akses Jauh dan Telefon Anda

Dua perkara berbeza yang sering dikelirukan:

1. **Pada Wi-Fi anda sendiri** — capai Toolkit di `http://<computer-IP>:8787`. Berfungsi terus
   tanpa persediaan, tiada apa-apa yang keluar dari rangkaian anda.
2. **Di luar rumah** — pautan selamat percuma yang berfungsi dari mana-mana, **tanpa akaun untuk
   dicipta, tanpa persediaan penghala dan tanpa pemajuan port**.

## Pada Wi-Fi rumah anda

Cari alamat komputer yang menjalankan Toolkit:

| OS | Cara |
|---|---|
| Windows | `ipconfig` dalam PowerShell → **IPv4 Address** |
| macOS | menu Apple → Seting Sistem → Wi-Fi → Butiran |
| Linux | `hostname -I` atau `ip addr` |
| Home Assistant | IP mesin Home Assistant anda |

Kemudian pada telefon anda (Wi-Fi yang sama): `http://<that-IP>:8787`.

Jika ia tidak dapat bersambung, hampir selalu puncanya ialah **tembok api** pada hos — lihat
**[Penyelesaian Masalah](Troubleshooting-ms)**.

## Di luar rumah — pautan kekal

Dalam **[Tetapan](Settings-Tab-ms)** → Akses Telefon & Pemberitahuan, Toolkit memberi anda pautan yang
berfungsi dari mana-mana melalui internet.

- **Kekal.** Alamat itu **kekal sama** selepas pemotong rumput atau Toolkit dimulakan semula. (Dalam
  versi lama, alamat berubah pada setiap but semula, dan itulah sebabnya kod QR yang disimpan berhenti
  berfungsi. Itu sudah dibaiki.)
- **Disahkan sebelum ditunjukkan.** Toolkit menyemak bahawa pautan itu benar-benar bersambung sebelum
  memaparkan kod QR — jadi anda tidak akan sekali-kali mengimbas pautan yang mati.
- **Tiada akaun, tiada perubahan penghala.** Komputer anda menghubungi *keluar*; tiada port yang dimajukan.
- **Masih dilindungi oleh kata laluan papan pemuka anda.** Pautan itu tidak membuang pengesahan.

## Mematikan akses luar rumah

Sesetengah orang lebih suka Toolkit boleh dicapai **hanya** dari rangkaian mereka sendiri — contohnya jika
anda sudah menggunakan VPN untuk menyambung ke rumah. Ada suis untuk itu, betul-betul di sebelah butang **QR** dalam
bar di bahagian atas papan pemuka, berlabel **Akses luar**. Ia **hidup** secara lalai.

**Apa yang sebenarnya dilakukan oleh “mati”.** Ia bukan sekadar menyembunyikan pautan — ia **menutup terowong luar
rumah**. Alamat `mower-xxxx.lymowtk.cc` berhenti berfungsi untuk semua orang, termasuk anda, dan tiada apa-apa milik
anda yang boleh dicapai dari internet. QR telefon kemudian memberikan alamat rumah anda
(`http://your-ip:8787`) dan tiada yang lain.

**VPN masih berfungsi.** Dengan suis dimatikan, anda masih boleh mencapai Toolkit melalui VPN, kerana VPN
meletakkan telefon anda pada rangkaian rumah anda — alamat rumah terus berfungsi, tanpa persediaan tambahan.

**Anda tidak boleh mematikannya semasa anda di luar.** Jika anda melihat papan pemuka *melalui* pautan
luar, suis itu dikelabukan, supaya anda tidak terputus sambungan anda sendiri secara tidak sengaja. Lakukannya dari
rumah, atau melalui VPN anda.

**Menghidupkannya semula berfungsi dari mana-mana** — pautan luar kembali dengan sendirinya dalam beberapa saat.

**Maksud tanda di sebelah suis.** ✅ pautan luar sedang aktif. ⌛ **Memulakan** — ia sedang bersambung. ❌
merah disertakan dengan sebab ringkas: **Kunci ditolak oleh geganti — mendaftar semula** pulih dengan sendirinya dalam kira-kira 30
saat. **Alamat digunakan oleh Toolkit lain pada akaun ini** bermaksud Toolkit kedua yang log masuk ke akaun
Lymow yang sama — contohnya tambahan Home Assistant dan sebuah PC — menjawab di alamat anda; hanya satu boleh memegangnya
pada satu masa, dan yang ini menyemak semula setiap 30 saat dan mengambil alih apabila yang lain pergi. **Mengambil
semula alamat daripada salinan lama Toolkit ini** bermaksud terowong yang ditinggalkan oleh versi sebelumnya pada
komputer ini masih memegang alamat itu dan versi baharu sedang menuntutnya semula, yang mengambil masa beberapa saat. **Geganti
menolak alamat ini — mendaftar semula** bermaksud tiada sesiapa di sebalik alamat itu dan geganti belum
mengetahui kunci Toolkit ini untuknya; ia mendaftar semula dengan sendirinya. **Geganti tidak dapat dicapai** bermaksud komputer ini tidak dapat
mencapai pelayan geganti buat masa ini. **Perkhidmatan tidak berjalan** bermaksud
akses luar dimatikan, atau pembantunya tidak berjalan pada komputer ini.

**Ia diingati.** Tetapan itu kekal selepas mula semula, but semula dan kemas kini. Jika anda mematikannya, ia kekal
mati sehingga anda menghidupkannya semula.

## Tambahkannya ke skrin utama telefon anda

1. Buka Toolkit pada telefon anda — imbas **kod QR** dalam Tetapan, atau taip alamatnya.
2. Gunakan **Tambah ke Skrin Utama** pelayar anda:
   - **iPhone/iPad (Safari):** butang Kongsi → *Tambah ke Skrin Utama*
   - **Android (Chrome):** menu ⋮ → *Tambahkan ke skrin Utama* / *Pasang apl*
3. Kini ia berkelakuan seperti ikon aplikasi — skrin penuh, tanpa bar pelayar.

Imbas QR sekali dan simpannya. Ia akan terus berfungsi.

## 🔒 Keselamatan — sila baca bahagian ini

Pautan luar rumah menjadikan papan pemuka anda boleh dicapai **dari internet**. Ia masih
dilindungi oleh kata laluan papan pemuka anda, tetapi kata laluan itu kini satu-satunya penghalang antara
internet dan mesin yang mempunyai bilah.

- **Gunakan kata laluan papan pemuka yang kuat dan unik.** Bukan kata laluan yang anda gunakan di tempat lain.
- **LAN sahaja atau VPN lebih selamat.** Jika anda tidak pernah benar-benar memerlukan akses dari luar rumah, jangan hidupkan
  pautan jauh. Jika anda selesa dengan VPN ke rangkaian rumah anda, itulah
  pilihan paling selamat.
- **Matikannya apabila anda tidak memerlukannya.** Gunakan suis **Akses luar** di sebelah butang
  QR (lihat [di atas](#mematikan-akses-luar-rumah)) — mati menutup terowong sepenuhnya,
  dan VPN masih membolehkan anda masuk.
- **Kata laluan salah dihadkan kadarnya.** Lima log masuk gagal menyekat peranti itu selama 15
  minit. Ia bagi setiap peranti, jadi seseorang yang meneka pada pautan luar anda tidak boleh menyekat *anda*.
- **Sesiapa yang mempunyai pautan dan kata laluan anda boleh memandu pemotong rumput anda.** Layan ia dengan sewajarnya.

Tiada akaun dikongsi dan tiada perkhidmatan pihak ketiga yang memegang butiran log masuk Lymow anda — pautan itu
hanya membuat terowong ke Toolkit *anda* — tetapi pendedahannya nyata, jadi pastikan kata laluan itu benar-benar kuat.

### Apa yang akan dilihat oleh tembok api anda

Akses luar ialah **satu sambungan SSH keluar** dari komputer yang menjalankan Toolkit ke
**`relay.lymowtk.cc`, port 2222** — terowong songsang yang kekal terbuka selagi suis hidup. Tiada apa-apa
yang mendengar sambungan masuk di pihak anda, dan tiada port dibuka pada penghala anda. Produk keselamatan
seperti Firewalla mungkin menyenaraikannya sebagai sambungan klien SSH yang berterusan; itu ialah Toolkit.
Nama yang dicetak oleh tembok api di sebelahnya ialah alamat pelayan geganti itu sendiri.

Toolkit **mengesahkan identiti geganti** pada setiap sambungan. Ia menyemat kunci hos SSH geganti —
yang diterbitkan oleh broker Toolkit dan juga disertakan di dalam Toolkit — dan enggan bersambung jika
kunci itu berbeza, jadi tiada apa-apa yang boleh mencelah antara Toolkit anda dan geganti. Cap jari geganti,
jika anda mahu menyemaknya sendiri:

```
SHA256:PSTo1ssm3beH/0Q4asoFhqU9pafA2Na16D3YlzUsDTg  (ED25519)
ssh-keyscan -p 2222 -t ed25519 relay.lymowtk.cc | ssh-keygen -lf -
```

Ketidakpadanan ditunjukkan sebagai ❌ **Identiti geganti tidak sepadan — enggan bersambung** di sebelah suis Akses luar.
Toolkit menyemak semula kunci yang diterbitkan setiap minit dan bersambung semula dengan sendirinya sebaik sahaja ia sepadan semula.

### Mematikannya

Matikan pautan jauh dalam **[Tetapan](Settings-Tab-ms)**. Pada Linux dan macOS anda juga boleh terus tidak
memasang pembantu itu langsung semasa pemasangan:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

Akses LAN tidak terjejas walau apa pun pilihan anda.

## Adakah saya memerlukan ini untuk penjadualan?

**Tidak.** Jadual dijalankan dari komputer yang menjalankan Toolkit sama ada anda boleh melihat
papan pemuka atau tidak. Akses jauh hanyalah untuk *anda* melihatnya dan menekan butang dari tempat lain.

## Penyelesaian masalah

**Kod QR atau pautan tidak muncul.**
Ia muncul sebaik sahaja anda log masuk ke akaun Lymow anda, dan hanya selepas Toolkit
mengesahkan pautan itu bersambung. Beri sedikit masa selepas permulaan.

Jika skrin telefon terus menunjukkan hanya **alamat WiFi rumah** anda (`http://192.168.x.x:8787`),
baca apa yang tertulis di bawahnya — mulai **v1.46.3** ia memberitahu anda sama ada pembantu akses luar masih
dimuat turun atau mengapa akses luar tidak dapat dimulakan.

Pembantu itu disertakan pada Windows, Docker dan Home Assistant, dan dimuat turun pada **Linux dan
macOS**. Jika muat turun itu tidak selesai semasa anda memasang, akses luar tidak akan dapat dimulakan —
pada versi sebelum v1.46.3 tanpa sebarang mesej langsung. **Kemas kini ke v1.46.3 atau lebih baharu**: Toolkit
memasang pembantu itu sendiri semasa permulaan dan setiap kali anda menghidupkan semula akses luar. Tiada apa-apa untuk
dipasang secara manual.

Untuk menyemak secara terus, pada mesin Toolkit:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` bermaksud pembantu itu baik dan masalahnya di tempat lain; `missing`, `broken` atau `failed` bermaksud
masalahnya pada pembantu itu sendiri. Pemasang juga menulis apa yang dilakukannya ke `vendor/cloudflared/install.log`
di dalam folder Toolkit anda.

**Ia pernah berfungsi, kini tidak.**
Semak bahawa Toolkit masih berjalan dan mesin itu mempunyai internet. Jika sambungan internet anda
terputus, pautan itu terbina semula dengan sendirinya sebaik sahaja ia kembali.

**Saya lebih suka tidak menggunakannya langsung.**
Lihat “Mematikannya” di atas — akses LAN masih berfungsi dengan baik.

Lebih lanjut dalam **[Penyelesaian Masalah](Troubleshooting-ms)**.

🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt) · [🇨🇳 简体中文](Reporting-Bugs-and-Security-zh) · [🇵🇱 Polski](Reporting-Bugs-and-Security-pl) · [🇭🇷 Hrvatski](Reporting-Bugs-and-Security-hr) · [🇸🇮 Slovenščina](Reporting-Bugs-and-Security-sl) · [🇳🇴 Norsk bokmål](Reporting-Bugs-and-Security-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Reporting-Bugs-and-Security-ta)

# Melaporkan Pepijat dan Isu Keselamatan

## 🐞 Jumpa pepijat, atau mahukan ciri baharu?

**[Buka isu](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose)** —
ada borang yang membimbing anda langkah demi langkah.

### Apa yang menjadikan laporan benar-benar boleh dibaiki

1. **Versi anda** — ditunjukkan dalam pengepala papan pemuka.
2. **Platform anda** — Windows `.msi`, macOS, Linux, Docker, atau add-on Home Assistant.
3. **Apa yang anda jangkakan** berbanding **apa yang berlaku**, dan lebih kurang bila.
4. **Log peristiwa.** Pergi ke **[Data Lanjutan](Advanced-Data-Tab-ms)** → Log peristiwa → **⬇️ Muat turun (.txt)**,
   meliputi masa ia menjadi tidak kena. Inilah perkara paling berguna yang boleh anda lampirkan.
5. Untuk masalah RTK, pautan, atau “ia jadi luar talian”: **eksport log RTK** (CSV atau TXT) dan
   **log cicir** daripada ⚙️ Haba pautan — lihat
   **[Peta Haba RTK dan Pautan](RTK-and-Link-Heat-Maps-ms)**.

### ⚠️ Sebelum anda menampal apa-apa secara awam

> **Jangan sekali-kali sertakan:**
> - **e-mel atau kata laluan akaun Lymow** anda
> - **data peta atau GPS mentah** — peta anda ialah **sempadan harta anda**, dan koordinat
>   mendedahkan dengan tepat di mana anda tinggal
> - tangkapan skrin yang menunjukkan alamat anda, jalan anda, atau persekitaran yang boleh dikenal pasti
>
> Borang isu mempunyai kotak semak privasi sebagai peringatan. Kaburkan atau pangkas tangkapan skrin peta, dan
> huraikan lokasi secara relatif (“sudut paling jauh selepas bangsal”) dan bukannya dengan koordinat.

Jika penyelenggara memerlukan data pada tahap koordinat untuk mendiagnosis sesuatu, mereka akan memintanya
secara peribadi.

---

## 🔒 Jumpa kelemahan keselamatan?

**Laporkannya secara peribadi. Jangan sekali-kali dalam isu awam.**

👉 **[Laporkan kelemahan](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)**

Itu membuka **nasihat keselamatan peribadi** (private security advisory) yang hanya dapat dilihat oleh penyelenggara.
Syarat penuh terdapat dalam
**[Dasar Keselamatan](https://github.com/AppGuy77/lymow-toolkit-downloads/blob/main/SECURITY.md)** repositori,
yang merangkumi:

- **Versi yang disokong** — keluaran terkini
- Sasaran **pengakuan penerimaan dalam 7 hari**
- **Pendedahan terselaras** — masa untuk membaiki sebelum butiran didedahkan kepada umum
- **Perlindungan undang-undang (safe harbor)** untuk penyelidikan yang dibuat dengan niat baik
- **Skop** — apa yang dikira dan apa yang tidak
- **Panduan pengendali** — cara menjalankan Toolkit dengan selamat

**Tolong jangan siarkan eksploit yang berfungsi secara awam.** Perisian ini memandu mesin berbilah di halaman
rumah orang; eksploit awam meletakkan pengguna sebenar dalam bahaya sebelum pembaikan sempat sampai kepada mereka.

---

## 💬 Hanya ada soalan?

**[Kumpulan Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/)** ialah tempat yang sesuai —
kira-kira 5,400 pemilik Lymow, dan biasanya sudah ada orang yang pernah mengalami masalah anda. Semak
**[Penyelesaian Masalah](Troubleshooting-ms)** dan **[Soalan Lazim](FAQ-ms)** dahulu; kedua-duanya merangkumi kebanyakannya.

---

## 🙏 Maklum balas yang amat dikehendaki

**Pemulihan ralat memerlukan data dunia sebenar.** Terdapat jauh lebih banyak kod ralat di luar sana berbanding
yang dihasilkan oleh mana-mana satu laman rumput. Jika pemotong rumput anda mengeluarkan kod dan Toolkit mengendalikannya —
dengan baik atau buruk — sila nyatakan:

- **kod yang mana** (Log peristiwa menamakannya dalam bahasa yang mudah difahami)
- **apa yang dilakukan oleh Toolkit** — pulih, berulang dalam gelung, berputus asa?
- **apa yang anda jangkakan**

Maklum balas itulah yang menjadikan **[pelindung keselamatan](Safety-Guards-and-Auto-Recovery-ms)** lebih baik untuk
semua orang.

---

## Perkara yang tidak dapat dibantu oleh projek ini

- **Kerosakan perkakasan, waranti dan pembaikan** → hubungi Lymow. Ini ialah projek komuniti bebas
  dan tiada hubungan dengan mereka.
- **Masalah pemetaan dalam aplikasi Lymow rasmi** → hubungi Lymow. Suntingan peta yang dibuat dari **[tab Kawalan jauh](Remote-Tab-ms)**
  Toolkit (menamakan semula, memadam, menggabungkan dan membahagi zon, serta ✏️ Sunting Peta, v2.11.0) ialah milik
  Toolkit sendiri — laporkan masalah berkaitannya di sini.
- **Pepijat perisian tegar** → Toolkit melaporkan apa yang dikatakan oleh pemotong rumput; ia tidak boleh mengubah
  tingkah laku perisian tegar.

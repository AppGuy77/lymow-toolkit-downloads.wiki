🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt) · [🇨🇳 简体中文](Uninstalling-zh) · [🇵🇱 Polski](Uninstalling-pl) · [🇭🇷 Hrvatski](Uninstalling-hr) · [🇸🇮 Slovenščina](Uninstalling-sl) · [🇳🇴 Norsk bokmål](Uninstalling-nb) · [🇲🇾 Bahasa Melayu](Uninstalling-ms) · **🇮🇳 தமிழ்**

# நிறுவல் நீக்குதல்

ஒவ்வொரு தளமும் **நிரலை அகற்றுவதையும்** **உங்கள் தரவை நீக்குவதையும்** (உள்நுழைவு, வரைபடக்
காப்புப் பிரதிகள், அமைப்புகள், வரலாறு) தனித்தனியாக வைத்திருக்கிறது. நிரலை அகற்றும்போது உங்கள் தரவு வேண்டுமென்றே அப்படியே விடப்படுகிறது, எனவே
மீண்டும் நிறுவினால் நீங்கள் விட்ட இடத்திலிருந்து தொடரலாம். தரவை நீக்குவது வேண்டுமென்றே செய்யும் தனிப் படி — அதை
**மீட்டெடுக்க முடியாது**.

> **Toolkit-ஐ நிறுவல் நீக்குவது உங்கள் மோவரைத் தொடாது.** உங்கள் வரைபடங்கள், மண்டலங்கள், மோவரின் சொந்த
> அமைப்புகள் ஆகியவை மோவரிலும் உங்கள் Lymow கணக்கிலும் உள்ளன. *Toolkit-இல்* நீங்கள் உருவாக்கிய அட்டவணைகள்
> இனி இயங்காது, ஏனெனில் அவை உங்கள் கணினியிலிருந்து இயங்குகின்றன — ஆனால் அதிகாரப்பூர்வ
> Lymow ஆப்பில் நீங்கள் உருவாக்கிய எந்த அட்டவணையும் பாதிக்கப்படாது.

## Windows

1. அமைப்புகள் (Settings) → **பயன்பாடுகள் (Apps)** → **Lymow Toolkit** → **நிறுவல் நீக்கு (Uninstall)**.

இது `LymowToolkit` சேவையை நிறுத்தி அகற்றும்; நிரல் கோப்புகள், குறுக்குவழிகள், ஃபயர்வால் விதி
ஆகியவற்றையும் அகற்றும்.

2. உங்கள் தரவையும் நீக்க — **மீட்டெடுக்க முடியாது**:

```
C:\ProgramData\Lymow
```

அந்தக் கோப்புறையை நீக்குங்கள். நிறுவல் நீக்கி அதை வேண்டுமென்றே பாதுகாத்து வைக்கிறது.

## macOS

**v1.44.0** முதல் macOS-இல் ஒரு பின்னணிச் சேவையும் ஒரு Desktop ஆப்பும் நிறுவப்படுகின்றன, எனவே நிறுவல் நீக்க
`sudo` தேவை — மேலும் அதை **உண்மையான நிறுவல் கோப்புறையிலிருந்து** இயக்க வேண்டும்; நிறுவலின்போது நிறுவி தன்னை அங்கே
நகர்த்தியிருந்தால் அது `/usr/local/lymow-toolkit` ஆகும்.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

பிறகு நிறுவல் கோப்புறையையே நீக்குங்கள்.

`uninstall.sh`-ஐத் தவிர்த்தால் பின்னணிச் சேவை அப்படியே இருக்கும்: அது தானாக மீண்டும் தொடங்கும்படி அமைக்கப்பட்டுள்ளது, எனவே
நீங்கள் நீக்கிய கோப்புறையிலிருந்து ஒவ்வொரு கணினித் தொடக்கத்திலும் அது தொடங்க முயன்றுகொண்டே இருக்கும்.

**பழைய பதிப்புகளில்** (v1.44.0-க்கு முன்) சேவை எதுவும் இல்லை — `sudo` இல்லாமல் `bash uninstall.sh`
போதுமானது, பிறகு `lymow-mac` கோப்புறையை நீக்கினால் போதும்.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

முழுவதுமாக அகற்ற விரும்பினால், பிறகு `lymow-ubuntu` கோப்புறையை நீக்குங்கள்.

## Docker

கண்டெய்னரையும் அது உருவாக்கிய இமேஜ்களையும் நிறுத்தி அகற்றுங்கள்:

```bash
docker compose down --rmi all
```

உங்கள் **`./data`** கோப்புறையை அது தொடாது. சேமித்த உள்நுழைவு, வரைபடங்கள்,
அமைப்புகள் ஆகியவற்றையும் நீக்க — **மீட்டெடுக்க முடியாது**, மேலும் `docker compose down` வேண்டுமென்றே இதை உங்களுக்காகச் *செய்யாது*:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

முற்றிலும் சுத்தமான நிலைக்கு, சேமிக்கப்பட்ட build அடுக்குகளையும் அழியுங்கள்:

```bash
docker builder prune
```

## Home Assistant

Lymow Toolkit ஆப் பக்கத்தில் **நிறுவல் நீக்கு (Uninstall)** என்பதைக் கிளிக் செய்யுங்கள். இது ஆப்பையும் அதன் தரவையும் சேர்த்து அகற்றும்.

களஞ்சியத்தைப் பின்தொடர்வதையும் நிறுத்த: **Settings → Apps → Install app → ⋮ → Repositories** (அமைப்புகள் → ஆப்கள் →
ஆப்பை நிறுவு → ⋮ → களஞ்சியங்கள்) → `https://github.com/AppGuy77/lymow-toolkit-downloads`-ஐ அகற்றுங்கள்.

*(Home Assistant 2026.2 **Add-ons** என்பதை **Apps** எனப் பெயர் மாற்றியது. பழைய பதிப்பில் அந்த மெனு
**Settings → Add-ons → Add-on Store → ⋮ → Repositories** ஆகும்.)*

## முதலில் காப்பெடுங்கள்

நீங்கள் மீண்டும் வரக்கூடும் என்றால், சேமிக்க வேண்டியவை உங்கள் **வரைபடக் காப்புப் பிரதிகள்**.
**[அமைப்புகள்](Settings-Tab-ta)** → வரைபடங்கள் என்பதில், எதையும் நீக்கும் முன் ஒவ்வொரு வரைபடத்திற்கும் கிளவுட் மீட்புப் புள்ளியைச் சேமிக்க
**இணைந்த மோவரைக் காப்பெடு** என்பதைப் பயன்படுத்துங்கள் — அவை உங்கள் கணக்கில் இருக்கும், பின்னர் புதிய நிறுவலிலும்
மீட்டெடுக்கலாம். பார்க்க: **[வரைபடங்கள், மண்டலங்கள் மற்றும் காப்புப் பிரதிகள்](Maps-Zones-and-Backups-ta)**.

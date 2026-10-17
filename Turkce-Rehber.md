# Türkçe Rehber

![Beatra müzik botu](images/banner.png)

**Beatra**, Discord sunucuların için hızlı ve açık kaynaklı bir müzik botudur. **YouTube, Spotify, SoundCloud, doğrudan ses linkleri** ve yt-dlp'nin desteklediği diğer sitelerden müzik çalar; her şeyi tek bir butonlu oynatıcı panelinden yönetirsin.

Bu depo (`umutxyp/MusicBot`, sürüm 17), Beatra'nın kendi bilgisayarında ya da sunucunda çalıştırabileceğin herkese açık sürümüdür. **discord.js v14** ve **DisTube v5** üzerine kuruludur ve **MIT lisansı** ile yayınlanır.

> **Not:** Sadece müzik dinlemek mi istiyorsun? Herkese açık Beatra botu ve web paneli **[beatra.app](https://beatra.app)** adresinde. Bu rehber, botu **kendin barındırmak** isteyenler içindir. Ayrıntılar için İngilizce sayfalara bağlantı verildi.

---

## Neden Beatra?

- **Sadece Node.js ve bir bot token'ı yeter.** yt-dlp ve ffmpeg bilgisayarına göre otomatik indirilir; Python gerekmez.
- **Her açılışta başlangıç kontrolü:** düzeltebildiğini kendisi düzeltir (npm paketleri, `.env`, yt-dlp, ffmpeg), gerisi için adım adım ne yapman gerektiğini yazar.
- **Hızlı başlar:** şarkılar diske kaydedilmez, akış olarak çalınır. Bot şarkıyı ararken aynı anda ses kanalına girer, sıradaki şarkıyı da önceden hazırlar.
- **Güvenilir ses:** yt-dlp sesi indirir ve yerel bir aktarıcı (relay) üzerinden ffmpeg'e verir; böylece YouTube'un "403 Forbidden" hatası oluşmaz. YouTube yine de bir şarkıyı reddederse aynı şarkı SoundCloud'dan çalınır ve kullanıcıya bildirilir.
- **Tek oynatıcı paneli:** kapak, canlı ilerleme çubuğu, sıradaki şarkı, butonlar ve ses filtresi menüsü.
- **22 slash komutu**, **23 dil**, her zaman açık **sharding**, yeniden başlatmadan sonra **kaldığı yerden devam**.
- **Ayrıcalıklı intent yok, veritabanı yok:** ayarlar `data/` klasöründe küçük JSON dosyalarıdır.

---

## Kurulum

![Dört adımda kurulum](images/setup-steps.png)

### Gereksinimler

| Ne | Ayrıntı |
| --- | --- |
| **Node.js** | **22.12.0 veya daha yeni** (zorunlu) |
| **Discord botu** | Discord Developer Portal'da ücretsiz oluşturulur |
| **İnternet** | Discord'a bağlanmak ve ilk açılışta yt-dlp ile ffmpeg'i indirmek için |

Python, ffmpeg, yt-dlp ya da veritabanı kurman **gerekmez**.

### 1. Node.js'i kur

[nodejs.org](https://nodejs.org) adresinden **LTS** sürümünü indirip kur (macOS'ta `brew install node` da olur). Kurduktan sonra terminali **kapatıp yeniden aç** ve sürümü kontrol et:

```bash
node -v
```

Çıktı `v22.12.0` veya daha yeni bir sürüm olmalı.

### 2. Botu indir

```bash
git clone https://github.com/umutxyp/musicbot.git
cd musicbot
```

Git yoksa GitHub'da **Code > Download ZIP** ile indirip klasörü çıkar.

### 3. Discord botunu oluştur

1. [Discord Developer Portal](https://discord.com/developers/applications) adresinde **New Application**'a bas.
2. **Bot** sayfasında **Reset Token**'a bas ve token'ı kopyala. Token bir şifredir, **kimseyle paylaşma**.
3. **OAuth2** sayfasında, **OAuth2 URL Generator** altında `bot` ve `applications.commands` kutularını, ardından şu yetkileri işaretle: *View Channels, Send Messages, Embed Links, Read Message History, Connect, Speak*.
4. Oluşan linki açıp botu sunucuna ekle.

"Privileged Gateway Intents" açmana gerek yok.

### 4. Token'ı `.env` dosyasına yaz

Bot klasöründe `.env.example` dosyasını `.env` adıyla kopyala (Windows: `copy .env.example .env`, macOS / Linux: `cp .env.example .env`) ve token'ı yapıştır:

```env
DISCORD_TOKEN=token_buraya
```

Zorunlu olan tek ayar budur. Kopyalamayı unutsan da sorun değil: bot ilk açılışta `.env` dosyasını kendisi oluşturur, sonra durup token'ı girmeni ister.

> **Barındırma paneli mi kullanıyorsun?** Pterodactyl, Railway gibi panellerde `DISCORD_TOKEN`'ı (ve diğer ayarları) `.env` yerine ortam değişkeni (environment variable) olarak girebilirsin. `DISCORD_TOKEN` ortamda tanımlıysa bot `.env` dosyası oluşturmaz.

> **Windows kısayolu:** `setup.bat` dosyasına çift tıklarsan Node.js'in kurulu olduğunu kontrol eder, `npm install` çalıştırır ve `.env` yoksa `.env.example` dosyasından oluşturur. Sonra token'ı `.env` dosyasına yazıp `start.bat` ile başlatırsın.

### 5. Botu başlat

| Nerede | Nasıl |
| --- | --- |
| Windows | **`start.bat`** (veya **`start-shard.bat`**) dosyasına çift tıkla |
| Her sistem | `npm start` |
| Her sistem | `node .` veya `node index.js` |
| Her sistem | `npm run shard` (eski başlatma betikleri için korunur, `npm start` ile aynıdır) |

İlk açılış biraz uzun sürer: npm paketleri kurulur, yt-dlp ve ffmpeg indirilir. Konsolda `1 shard(s) running` yazısını görünce bot hazırdır; sunucunda `/play` yaz.

Durdurmak için **Ctrl + C**'ye bas. Sıra kaydedilir ve bot yeniden açılınca kaldığı yerden devam eder. Bot her zaman sharding ile çalışır; bunun için ayrı bir komut gerekmez.

Tüm ayrıntılar: [Installation](Installation)

---

## Başlangıç kontrolü

![Başlangıç kontrolü](images/startup-check.png)

Her açılış bir kontrol listesiyle başlar. `[ OK ]` hazır demektir, `[INFO]` bilgi amaçlıdır, `[WARN]` çalışır ama göz atmakta fayda var, `[FAIL]` ise bot başlamadan önce düzeltilmesi gereken bir sorundur. Her `[FAIL]` satırının altında ne yapman gerektiği yazar. Mesajların tam listesi: [Troubleshooting](Troubleshooting#startup-check-messages)

---

## Önemli ayarlar

Hepsi `.env` dosyasında. Tam liste ve varsayılanlar: [Configuration](Configuration)

| Ayar | Varsayılan | Ne işe yarar |
| --- | --- | --- |
| `DISCORD_TOKEN` | | Bot token'ı (**zorunlu**) |
| `GUILD_ID` | | Komutları sadece bu sunucuya kaydeder (test için) |
| `STATUS` | `/play` | Botun durumunda "Listening to ..." (Türkçe Discord'da "... dinliyor") olarak görünen yazı |
| `EMBED_COLOR` | `#5865F2` | Panellerin renk vurgusu |
| `DEFAULT_LANGUAGE` | `en` | Dil başka bir yoldan belirlenemediğinde kullanılan dil (Türkçe için `tr`) |
| `DEFAULT_VOLUME` | `100` | Başlangıç ses seviyesi (1-100) |
| `MAX_QUEUE_SIZE` | `500` | Bir sunucunun sırasına girebilecek en fazla şarkı sayısı |
| `MAX_PLAYLIST_SIZE` | `200` | Bir YouTube (veya başka bir yt-dlp sitesi) çalma listesinden alınan en fazla şarkı |
| `LEAVE_ON_EMPTY` | `60` | Ses kanalında dinleyen kalmayınca kaç saniye sonra çıkacağı; bu sürede müzik duraklar (`0` = kapalı, bot boş kanalda çalmaya devam eder) |
| `LEAVE_ON_FINISH` | `120` | Sıra bitince kanalda kaç saniye daha kalacağı (`0` = hiç çıkmaz) |
| `PANEL_REFRESH` | `20` | İlerleme çubuğunun kaç saniyede bir güncelleneceği (`0` = sadece bir şey değişince) |
| `SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET` | | Sadece 100'den fazla şarkılı Spotify listeleri için gerekir |
| `COOKIES_FILE` | | YouTube çerez dosyası (aşağıya bak) |
| `PROXY_URL` | | YouTube ve tüm ses indirmeleri için proxy; virgülle ayırarak birden fazla girilebilir |
| `YOUTUBE_FALLBACK` | `soundcloud` | YouTube başarısız olursa SoundCloud'dan çal; `off` hatayı gösterir |
| `DEBUG` | `false` | Sorun ararken ayrıntılı log |

---

## YouTube: "Sign in to confirm you're not a bot"

YouTube birçok VPS ve veri merkezi IP adresini engeller. Bunu bir YouTube hesabının çerezleriyle düzeltebilirsin (ana hesabın yerine ikinci bir hesap önerilir):

1. Chrome veya Edge'e **"Get cookies.txt LOCALLY"** eklentisini kur (Firefox: **"cookies.txt"**).
2. **youtube.com**'u aç, giriş yap ve herhangi bir video oynat.
3. Eklentiyle çerezleri dışa aktar ve bot klasörüne **`cookies.txt`** adıyla kaydet.
4. `.env` dosyasına şunu ekle ve botu yeniden başlat:
   ```env
   COOKIES_FILE=./cookies.txt
   ```

Bot, YouTube'u kullandığın bilgisayarda çalışıyorsa `COOKIES_FROM_BROWSER=chrome` (veya `firefox`, `edge`, `safari`...) ile hiçbir şeyi dışa aktarmadan da çözebilirsin. Diğer seçenekler: `YOUTUBE_PO_TOKEN` ya da `PROXY_URL` ile bir ev tipi (residential) proxy.

> **Uyarı:** `cookies.txt` YouTube hesabına giriş anahtarıdır; şifre gibi sakla ve kimseyle paylaşma. Dosya `.gitignore` içinde olduğu için git onu commit etmez.

Ayrıntılar: [YouTube Access](YouTube-Access)

---

## Komutlar

![Komutlara genel bakış](images/commands.png)

| Komut | Ne yapar |
| --- | --- |
| `/play <query> [next]` | Şarkı, çalma listesi veya link çalar. Yazarken öneriler çıkar. `next` seçilirse şarkı, çalan şarkıdan hemen sonraya eklenir |
| `/search <query>` | YouTube'da arar, 10 sonuçtan birini seçersin |
| `/nowplaying` | Oynatıcı panelini sohbetin en altına taşır |
| `/pause` `/resume` `/skip` `/previous` `/stop` | Oynatma kontrolü |
| `/seek <time>` | Şarkının belirli bir anına atlar, örneğin `1:30` veya `90` |
| `/volume <0-100>` | Ses seviyesini değiştirir |
| `/loop <off/song/queue>` | Tekrar modu: kapalı, şarkı veya tüm sıra |
| `/autoplay` | Otomatik çalmayı açar veya kapatır: sıra bitince benzer şarkılarla devam eder |
| `/filter <name>` | Ses filtresi: Bass Boost, Nightcore, Vaporwave, 8D, Karaoke, Echo, Surround, Tremolo |
| `/queue [page]` | Sırayı gösterir (sayfa başına 10 şarkı) |
| `/remove` `/move` `/jump` `/clear` `/shuffle` | Sırayı düzenler |
| `/lyrics [song]` | Çalan şarkının ya da yazdığın şarkının sözleri ([LRCLIB](https://lrclib.net) üzerinden) |
| `/language` | Sunucunun bot dilini değiştirir (**Sunucuyu Yönet** yetkisi gerekir) |
| `/help` | Tüm komutlar ve bot istatistikleri |

Müziği sadece botla **aynı ses kanalındaki** kişiler kontrol edebilir. Kanaldaki herkes çıkarsa müzik duraklar; biri `LEAVE_ON_EMPTY` süresi içinde geri gelirse kaldığı yerden devam eder.

Seçeneklerle birlikte tam liste ve panel butonları: [Commands](Commands)

---

## Dil

Bot **23 dil** destekler, Türkçe dahil. `/language` ile sunucu dilini seçebilirsin. Sunucu dili seçilmemişse cevaplar her kullanıcının kendi Discord diline göre verilir (desteklenmiyorsa İngilizce). Herkesin gördüğü oynatıcı paneli ise sunucunun dilini kullanır: `/language` ile seçilen dil, o yoksa sunucunun Discord'daki dili, o da yoksa `DEFAULT_LANGUAGE`. Ayrıntılar: [Features](Features#languages)

---

## Sık karşılaşılan sorunlar

| Sorun | Çözüm |
| --- | --- |
| `'node' is not recognized` / `command not found: node` | Node.js kurulu değil ya da terminal kurulumdan önce açılmış. Kurup yeni bir terminal aç. |
| Bot `[FAIL]` satırlarıyla duruyor | Satırların altında yazanları yap; her sorun açıklanıyor. |
| Komutlar Discord'da görünmüyor | Bir dakika bekle ve Discord'da **Ctrl + R** yap. Botun `applications.commands` ile davet edildiğini kontrol et. `GUILD_ID` ayarlıysa komutlar sadece o sunucuda görünür. |
| Bot kanala giriyor ama ses yok | Botun o kanalda **Konuş** (Speak) yetkisi olsun ve sunucuda susturulmuş olmasın; sesi `/volume` ile kontrol et. |
| Müzik çalıyor ama panel çıkmıyor | Botun o yazı kanalında **Kanalı Görüntüle** (View Channel) ve **Mesaj Gönder** (Send Messages) yetkisi olmalı; alt başlıklarda (thread) **Alt Başlıklarda Mesaj Gönder** yetkisi de gerekir. |
| Şarkılar YouTube yerine SoundCloud'dan çalıyor | YouTube şarkıları reddediyor, genellikle sunucunun IP adresi engellendiği için; sebebi konsolda yazar. Yukarıdaki çerez çözümünü uygula. |
| "Voice libraries do not load" | `node_modules` başka bir bilgisayardan kopyalanmış. Klasörü silip botu yeniden başlat. |
| Başka bir şey | `.env` içinde `DEBUG=true` ayarla, botu yeniden başlat ve konsoldaki logu oku. |

Tüm hata mesajları ve SSS: [Troubleshooting](Troubleshooting)

---

## Güncelleme

Git ile indirdiysen:

```bash
git pull
npm start
```

ZIP ile indirdiysen yeni ZIP'i indir, çıkar ve eski klasördeki **`.env`** dosyasını (sunucu ayarlarını korumak için **`data`** klasörünü de) yenisine kopyala. Yeni paketleri başlangıç kontrolü kendisi kurar, `npm install` çalıştırman gerekmez.

v16'dan geçiyorsan: [Installation > Updating from v16](Installation#updating-from-v16)

---

## Daha fazlası

- [Deployment](Deployment): botu 7/24 çalıştırmak, sharding, loglar, yedekleme
- [Contributing](Contributing): katkı, testler, yeni dil ekleme, hata ve güvenlik bildirimi

Beatra, **Umut Bayraktar** ([@umutxyp](https://github.com/umutxyp)) tarafından geliştirilir ve **[Codeshare](https://codeshare.me)** tarafından yayınlanır. MIT lisansı ile açık kaynaktır.

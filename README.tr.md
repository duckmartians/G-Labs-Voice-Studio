<h1 align="center">G-Labs Voice Studio: Yerel yapay zekâ ile ses klonlama ve metin okuma</h1>

<p align="center"><b>Kendi bilgisayarınızda çalışan masaüstü yapay zekâ ses uygulaması - birkaç saniyelik sesten ses klonlayın, çok dilli metin okutun, çok sesli diyalog oluşturun, ses/videoyu altyazıya dönüştürün ve altyazıları yapay zekâyla çevirin.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <b>Türkçe</b> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.hi.md">हिन्दी</a> ·
  <a href="README.bn.md">বাংলা</a> ·
  <a href="README.ur.md">اردو</a> ·
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="https://glab.duckmartians.info/download/voice/win"><img alt="Windows için indir" src="https://img.shields.io/badge/%C4%B0ndir-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>&nbsp;
  <a href="https://apps.microsoft.com/detail/XPFMB54DHFL7QS"><img alt="Microsoft Store" src="https://img.shields.io/badge/%C4%B0ndir-Microsoft%20Store-0067B8?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://glab.duckmartians.info/download/voice/mac-arm64"><img alt="macOS (Apple Silicon) için indir" src="https://img.shields.io/badge/%C4%B0ndir-macOS%20Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/en/voice-studio/"><img alt="Web sitesi" src="https://img.shields.io/badge/Web%20sitesi-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/voice-studio/"><img alt="G-Labs Voice Studio - Local AI voice cloning and text to speech" src="docs/screenshots/en/cover.webp" width="860"></a></p>

Bilgisayarınızda çalışan yapay zekâ ses uygulaması: 5-10 saniyelik örnekten ses klonlama, çok dilli seslendirme, çok sesli diyalog, yazıya dökme ve altyazı çevirisi, yapay zekâ ajanları için MCP &amp; REST API.

**Tam kılavuz, ekran görüntüleri ve videolar: [duckspace.net/en/voice-studio](https://duckspace.net/en/voice-studio/)**

---

## Başlarken

### İndir

En son sürümü [duckspace.net](https://duckspace.net/en/voice-studio/) adresinden veya aşağıdaki bağlantılardan indirin:

| Bilgisayarınız | İndir | Not |
|---|---|---|
| 🪟 **Windows 10/11 (64-bit)** | [Windows](https://glab.duckmartians.info/download/voice/win) · [Microsoft Store](https://apps.microsoft.com/detail/XPFMB54DHFL7QS) | İmzalı yükleyici, yönetici izni gerekmez |
| 🍎 **Apple çipli Mac (M1/M2/M3/M4…)** | [macOS Apple Silicon](https://glab.duckmartians.info/download/voice/mac-arm64) | Bir `.dmg`, macOS 12 veya üzeri gerekir |

> **Intel Mac desteklenmez** - yalnızca Apple Silicon sürümü vardır. Mac'inizin çipinden emin değil misiniz?  menüsü → **Bu Mac Hakkında**: **Çip** satırında "Apple M…" yazıyorsa çalışır; **İşlemci** satırında "Intel…" yazıyorsa çalışmaz.

### Kurulum

<details open>
<summary><b>🪟 Windows'ta</b></summary>

1. İndirdiğiniz **`G-Labs-Voice-Studio-setup.exe`** dosyasını açın ve kurulumu sonuna kadar tamamlayın. Yalnızca kendi Windows hesabınıza kurulur, bu yüzden yönetici izni gerekmez. Sürücüde en az 10 GB boş alan olmalı (sonradan indirilen yapay zekâ modelleri birkaç GB yer kaplar).
2. Yükleyici **DUCKMARTIANS** tarafından dijital olarak imzalandı. Yeni çıkmış bir sürümde yine de **"Windows bilgisayarınızı korudu"** (SmartScreen) çıkarsa yayıncının DUCKMARTIANS olduğunu kontrol edin, sonra **Ek bilgi** → **Yine de çalıştır**'a tıklayın.
3. Uygulamayı **Başlat menüsünden** açın. Masaüstü kısayolu da isterseniz yükleyicide o seçeneği işaretleyin.

> ⏳ **İlk açılış 30-60 saniye sürebilir** (açılış ekranı bir süre durur), çünkü Windows uygulamayı ve grafik kitaplıklarını güvenlik taramasından geçirir. Bekleyin, kapatmayın - sonraki açılışlar daha hızlıdır.

> 📦 **Eski bir zip sürümü mü kullanıyorsunuz?** Yükleyiciyi çalıştırmanız yeterli: ayarlarınız, sesleriniz ve indirdiğiniz modeller korunur. İhtiyacınız olan sesleri eski klasörün içindeki `output` klasöründen taşıyın, sonra o klasörü silebilirsiniz.

</details>

<details open>
<summary><b>🍎 macOS'ta</b></summary>

1. İndirilen **`.dmg`** dosyasını açın ve **G-Labs Voice Studio simgesini Uygulamalar klasörüne sürükleyin**.
2. **Uygulamalar**'da **G-Labs Voice Studio**'ya **sağ tıklayın** (veya Control ile tıklayın) → **Aç** → onay penceresinde yeniden **Aç**. *(Uygulama Apple tarafından onaylanmadığı için **ilk seferde** bu şekilde açılır; sonrasında normal açılır.)*
3. macOS uygulamanın **"hasarlı / açılamıyor"** olduğunu söylerse veya Aç düğmesi yoksa **Terminal**'i açın, şunu yapıştırıp Enter'a basın:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/G-Labs Voice Studio.app"
   ```
   Ardından uygulamayı yeniden açın. Alternatif: **Sistem Ayarları → Gizlilik ve Güvenlik**, en alta kaydırın ve G-Labs Voice Studio'nun engellendiğini bildiren satırın yanındaki **Yine de Aç**'a tıklayın.

> ⏳ **İlk açılış 30-60 saniye sürebilir**, çünkü macOS uygulamanın tamamını güvenlik denetiminden geçirir. Sonraki açılışlar daha hızlıdır.

</details>

> 🔄 **Güncellemeler:** 2.0.7 sürümünden itibaren uygulama yeni sürümleri arka planda indirir ve hazır olduğunda haber verir. **Kapat ve yeni sürümü aç**'a tıklayın: Windows'ta uygulama kapanır, güncellenir ve kendiliğinden yeniden açılır; macOS'ta yeni `.dmg` açılır ve eskisinin yerine geçmesi için uygulamayı Applications klasörüne sürüklersiniz. Microsoft Store sürümünü Store günceller.

### İlk adımlar

1. **Uygulamayı açın ve karşılama ekranında arayüz dilini seçin** (daha sonra Ayarlar'dan değiştirebilirsiniz).
2. **Google ile giriş yapın** - **Ayarlar** → **Hesap ve plan** → **Google ile giriş yap**.
3. **Ses modelini indirin** - **Model Yönetimi** sekmesini açın (veya uygulamanın uyarısını izleyin) ve yapay zekâ ses modelini indirin (birkaç GB, yalnızca bir kez). Konuşma tanıma modelleri ilk kullandığınızda ayrıca indirilir.
4. **Metin Okuma sekmesini açın**, **Okuma dili**ni seçin ve kitaplıktan bir ses seçin (30 hazır ses).
5. Metninizi yapıştırın → **Tabloya ekle** → **Üret**. Her satırı dinleyin, ardından dosyayı kaydetmek için **Dışa aktar**'a tıklayın (varsayılan olarak `.srt` altyazısıyla).

[Eğitim videosunu izle](https://www.youtube.com/watch?v=QRePw0wIGKI)

---

## Özellikler

- **Bilgisayarınızda çalışır** - modeller indirildikten sonra ses üretimi ve yazıya dökme yerel olarak çalışır (NVIDIA GPU, Apple Metal veya CPU); sesiniz ve metniniz sunucuya gönderilmez. Yalnızca çeviri sekmesi altyazı metnini seçtiğiniz yapay zekâ sağlayıcısına gönderir.
- **Ses klonlama** - 5-10 saniyelik bir örnekten, herhangi bir metni tam o sesle okutun.
- **Rastgele ses** - cinsiyet, yaş ve perdeye göre (İngilizce için ayrıca aksan) yeni bir ses tarif edin; örnek dosya gerekmez, beğendiklerinizi kitaplığa kaydedin.
- **Çok dilli çıkış** - Vietnamca, İngilizce, Çince, Japonca, Korece, Fransızca, Almanca, İspanyolca ve daha fazlası.
- **Çok sesli diyalog** - `<Ad>: replik` biçiminde senaryolar, her karakterin kendi sesi ve hızı.
- **Ses değiştirme ve dublaj** - bir video yükleyin, konuşmayı tanıyın veya çevrilmiş altyazıları getirin ve her satırı özgün zaman aralığı içinde yeniden seslendirin; sesi ya da sesi değiştirilmiş bir videoyu, özgün müziği koruyarak dışa aktarın.
- **Altyazı çıkarma** - MP3, WAV, M4A, FLAC, MP4, MOV… dosyalarını yazıya döker; kelime düzeyinde zamanlamayla SRT, VTT veya TXT dışa aktarır.
- **Yapay zekâ ile altyazı çevirisi** *(ücretli plan)* - `.srt`, `.vtt`, `.ass`, `.sbv`, `.txt` dosyalarını çevirin veya düzeltin; zamanlamalar ve satır sayısı aynen korunur.
- **Ses kitaplığı** - kendi sayfası var: 30 hazır ses, kendi seslerinizi kaydedin, yazdığınız bir cümleyle her sesi önceden dinleyin, ⭐ favorileri sabitleyin, `.vcp` dosyalarıyla yedekleyin/geri yükleyin.
- **Ses ince ayarı** - 6 işleme modu, ses seviyesi dengeleme, 13 ifade etiketi ve `100%`, `25°C`, `m²` gibi şeylerin nasıl okunacağını hatırlayan bir telaffuz sözlüğü.
- **Esnek dışa aktarma** - WAV veya MP3, tek birleşik dosya veya cümle başına bir dosya, `.srt` ile; tek bir satırı ⬇ düğmesiyle indirin.
- **Oluşturma kuyruğu** *(ücretli plan)* - birden çok senaryoyu sıraya koyun; uygulama bunları tek tek çalıştırır ve dosyaları kaydeder.
- **MCP & REST API** *(ücretli plan)* - tek bir cümle yapıştırarak yapay zekâ ajanlarını (Claude Code, Codex, Cursor, Claude Desktop...) bağlayın ya da yerel REST API'yi cURL, Python, n8n veya Make ile çağırın.
- **Donanımınızla başa çıkar** - uyumsuz bir ekran kartı net bir bildirimle CPU'ya geçer; GPU belleği boştayken otomatik serbest bırakılır.
- **9 arayüz dili** - Tiếng Việt, English, Português, Türkçe, 简体中文, हिन्दी, বাংলা, اردو, Русский. Uygulama, sisteminizin açık veya koyu temasını izler.

Sayfalar sol kenar çubuğundadır: Metin Okuma, Grup Diyaloğu, Ses değiştir, Altyazı Çıkar, Çeviri, Ses Klonu, Ses kitaplığı, Model Yönetimi, MCP & REST API ve Kuyruk; Ayarlar en alttadır. Ses sayfaları aynı akışı izler: araç çubuğundan **Okuma dili**ni seçin → metni **Kaynak metin** alanına yapıştırın veya bir `.txt` / `.srt` dosyasını **İçe aktar** ile alın → **Tabloya ekle** (uygulama cümleleri seçtiğiniz biçimde böler, varsayılan **Akıllı birleştirme**) → **Üret** → dinleyin ve tek tek satırları düzeltin → **Dışa aktar**.

### 🔊 Ses Klonu

<img alt="G-Labs Voice Studio: Ses Klonu" src="docs/screenshots/en/clone.webp" width="760">

Örnek ses dosyasını yüklemek için **Seç...**'e tıklayın, ardından dalga formu üzerindeki vurgulu kutuyu sürükleyerek 3-30 saniyelik bir bölüm seçin (bıraktığınızda kenarlar sessizliğe oturur) veya **En iyi bölümü seç**'e basın.

- **Kaliteyi örnek belirler:** klon yalnızca sesi değil, örnekteki gürültüyü, yankıyı ve müziği de kopyalar. En temiz 5-15 saniyeyi kullanın; sesin arkasında müzik varsa önce **Müziği kaldır**'a basın.
- **Metin, örnekle kelimesi kelimesine eşleşmelidir** (noktalama ve yazım dahil). **Yapay zekâ önerisi** sizin için yazıya döker, ama dinleyip metni okuyarak izleyin ve hataları düzeltin: yanlış metin yanlış ses üretir.

Bir deneme cümlesi yazın, **Başlat**'a basın, dinleyin; ardından sağ panelde sese bir ad verip **Kitaplığa kaydet**'e tıklayın.

### 🎛️ Metin Okuma

<img alt="G-Labs Voice Studio: Metin Okuma" src="docs/screenshots/en/tts.webp" width="760">

Sağdaki **Ses** sekmesinde kitaplıktan bir **Kayıtlı ses** seçin ya da *cinsiyet, yaş ve perde*ye göre yeni bir ses tasarlamak için **Rastgele ses**'i seçin (İngilizce aksanı **Ayarlar → Genel ayarlar** içindedir). Tek bir satırı yeniden üretmek aynı sesi korur; beğendiklerinizi **Kaydet** ile kitaplığa ekleyin.

Metnini düzenlemek, öncesine bir duraklama eklemek (**Önce ara**) veya yalnızca o satırı yeniden üretmek (**Yeniden üret**) için bir satıra tıklayın; aşağıdaki zaman çizelgesi parçanın tamamını çalar, oynatma imlecini sürükleyerek istediğiniz yere atlayın. **Telaffuz**, uygulamaya `25°C` veya `100%` gibi ifadelerin nasıl okunacağını öğretir (sonraki tüm senaryolar için saklanır); **İfade etiketleri** metne `[laughter]`, `[sigh]`… ekler. Okuma hızı ve 6 ses stili **Ayarlar** sekmesindedir.

<img alt="G-Labs Voice Studio: Metin Okuma" src="docs/screenshots/en/tune.webp" width="760">

### 💬 Grup Diyaloğu

<img alt="G-Labs Voice Studio: Grup Diyaloğu" src="docs/screenshots/en/dialogue.webp" width="760">

Çok karakterli bir senaryo yazın - podcast, sesli drama ve röportajlar için ideal:

```
<Sunucu>: Herkese hoş geldiniz.
<Mai>: Merhaba, programda olmaktan çok mutluyum.
<Minh>: Ben de - bugün ne konuşacağız?
```

Karakter adını satır başında `< >` içine yazın (`:` isteğe bağlıdır, adlar büyük/küçük harf duyarsızdır). Örnek için **Örnek diyalog**'a, ardından **Diyaloğu ayrıştır**'a tıklayın - sağdaki **Ses** sekmesi her karakter için bir kart gösterir; kitaplıktan bir ses ve karaktere özel **Hız** (0.5× → 2×) seçin. Zaman çizelgesi her ses için bir satır gösterir; bir repliği başka satıra sürükleyerek onu kimin okuyacağını değiştirin.

### 🔁 Ses değiştir

<img alt="G-Labs Voice Studio: Ses değiştir" src="docs/screenshots/en/voicechange.webp" width="760">

Bir video veya ses dosyası yükleyip **Konuşmayı tanı**'ya basın - ya da Altyazı Çıkar / Çeviri sayfalarından **Ses değiştir'e gönder** düğmesiyle altyazıları alın (kaynak video da birlikte gelir). Her altyazı, özgün zamanlamasına sabitlenmiş bir satır olur; yeni sesi ve okuma dilini seçip **Üret**'e basın - **Altyazıya uydur** her satırı kendi zaman aralığında tutar.

Monitör, **Orijinal / Yeni ses / Yeni ses + fon** seçeneklerini karşılaştırmanızı sağlar (müzik, eski sesten Demucs ile ayrılır; ilk seferde yaklaşık 80 MB indirilir). 6 yolla dışa aktarın: yalnızca yeni ses, yeni ses + özgün müzik, yeni ses + kısık özgün ses - ses olarak ya da doğrudan videoya yazılmış halde.

> **Bir videoyu başka bir dile dublajlayın:** Altyazı Çıkar → **Çeviriye gönder** → çevirin → **Ses değiştir'e gönder** → bir ses + okuma dili seçin → Üret → videoyu dışa aktarın.

### 📝 Altyazı Çıkar

<img alt="G-Labs Voice Studio: Altyazı Çıkar" src="docs/screenshots/en/asr.webp" width="760">

Bir ses/video dosyası (MP3, WAV, M4A, FLAC, MP4, MOV…), konuşulan dili ve bir tanıma modeli seçin (varsayılan model çok hafif, işlemcide çalışır, 18 dil için hazır gelir; ya da Whisper Tiny → Large v3; her biri gereken VRAM'i gösterir) ve **Yazıya dök**'e tıklayın. Altyazı satırları kelime zaman damgalarından oluşturulur ve gerçek duraklamalarda / cümle sonlarında / karakter sınırında bölünür; **Satır başına en fazla**, **En uzun satır** ve **Duraklamada böl** kutularını değiştirdiğinizde tablo anında güncellenir, yeniden yazıya dökmek gerekmez. Doğrudan tabloda düzenleyin ve `.srt`, `.vtt` veya `.txt` olarak dışa aktarın.

### 🌐 Çeviri *(ücretli plan)*

<img alt="G-Labs Voice Studio: Çeviri" src="docs/screenshots/en/srt.webp" width="760">

Altyazıları başka bir dile çevirin veya yazım ve satır sonlarını düzeltin - **yalnızca metin değişir; zamanlamalar ve satır sayısı aynı kalır**.

1. **Model Yönetimi → Altyazı LLM** bölümünde tek seferlik kurulum, üç yoldan birini seçin: bir **komut satırı aracı** (Claude CLI, Antigravity CLI veya Codex CLI: **Otomatik kur**'a, sonra **Giriş yap**'a tıklayın), **9Router** (bilgisayarınızda çalışan bir ağ geçidi, Node.js 20 veya üzeri gerekir: **Otomatik kur**, **Başlat**, ardından **Paneli aç** ile bir model kaynağı bağlayın) ya da kendi anahtarınızla **Doğrudan API** (DeepSeek, Gemini, OpenRouter, Groq, Qwen, Kimi, Mistral: **Kılavuz** düğmesi anahtarın nasıl alınacağını gösterir). Yeni bir model görünmüyorsa **Listeyi yenile**'ye tıklayın.
2. `.srt`, `.vtt`, `.ass`, `.sbv`, `.txt` dosyasını **Dosya aç** ile açın - veya **Altyazıdan Al**. `.txt` dosyasında zamanlama yoktur; uygulama geçici zamanlar atar ve bunu bildirir.
3. Önerilir: **Çeviriden önce satırları düzenle**, cümle ortasında bölünmüş parçaları birleştirir (video düzenleyicilerden dışa aktarılan altyazılarda yaygındır); uygulamadan önce *"120 satır → 68 satır"* gibi bir önizleme gösterir.
4. **Çeviri**, **Düzenleme** veya **Çeviri + Düzenleme** seçin, hedef dili ve modeli seçin, ardından çalıştırma düğmesine tıklayın (ör. **Çevir · 120 satır**).
5. **Tutarlılık** tablosu, tüm dosya için adları, terimleri ve hitap biçimlerini sabitler ve her parçayla birlikte gönderilir; düzenleyebilir ve isterseniz çeviriden önce gözden geçirmek için durdurabilirsiniz.
6. Sonuç sütununu kontrol edin (yapay zekânın atladığı satırlar ⚠ ile işaretlenir ve orijinal metni korur), **SRT / VTT / TXT** seçin ve **Dışa aktar**.

### 🗂️ Ses kitaplığı

<img alt="G-Labs Voice Studio: Ses kitaplığı" src="docs/screenshots/en/library.webp" width="760">

Tüm sesleriniz tek yerde: ad / açıklama / etiketlere göre arayın, **Tümü / Benim / Hazır / Favoriler** ile filtreleyin, sabitlemek için ⭐'a tıklayın. Ayrıntıları görmek için bir ses seçin, özgün örneği çalın (hazır sesler) ya da bir cümle yazıp **Üret ve dinle**'ye basın; **Metin okumada kullan** o sesi seçili hâlde Metin Okuma'ya götürür. Sesleri yedeklemek veya başka bir bilgisayara taşımak için `.vcp` dosyalarını dışa/içe aktarın.

### 📚 Model Yönetimi

<img alt="G-Labs Voice Studio: Model Yönetimi" src="docs/screenshots/en/model.webp" width="760">

Üç bölüm: **Yapay zeka modelleri**, **Altyazı LLM** ve **Donanım** (GPU / CPU seçimi, boştayken VRAM'i serbest bırakma). Yapay zeka modelleri altında her model için boyut ve durumuyla bir satır: yapay zekâ ses modeli ve tanıma boyutları (Tiny, Base, Small, Turbo, Large v3). Yalnızca ihtiyacınız olanı indirin ve **model klasörünü** değiştirin (ör. C sürücüsünü rahatlatmak için D'ye - eski model klasörünü kopyalayın veya uygulamanın yeniden indirmesine izin verin). Çeviri için **LLM** sağlayıcısı ve **GPU belleğini boşalt** zamanlayıcısı da burada ayarlanır.

### 🗒 Oluşturma kuyruğu *(ücretli plan)*

Bir senaryoyu üretip elle dışa aktarmak yerine, mevcut senaryo + ses + ayarları **kendi adı ve çıkış klasörü** olan bir iş olarak kaydetmek için **Kuyruğa ekle**'a tıklayın. **Kuyruğu çalıştır** ile uygulama işleri tek tek yapar ve dosyaları kaydeder. Her iş `X/N cümle` gösterir; böylece hangisinde hata nedeniyle satır eksik kaldığını görürsünüz; **Yeniden yükle** işi düzeltmek için sekmesine geri getirir (başarısız satırlar ❌ ile işaretlenir). Kuyruk, uygulamayı kapatıp yeniden açtığınızda da korunur.

<img alt="G-Labs Voice Studio: Oluşturma kuyruğu" src="docs/screenshots/en/queue.webp" width="760">

### 🔗 MCP &amp; REST API *(ücretli plan)*

<img alt="G-Labs Voice Studio: MCP &amp; REST API" src="docs/screenshots/en/webhook.webp" width="760">

Yapay zekâ ajanlarını (Claude Code, Codex, Cursor, Claude Desktop...) tek bir cümle yapıştırarak **MCP** ile bağlayın ya da REST API'yi çağırın.

- **MCP:** ajanınızı seçin, **Kopyala**'ya tıklayın ve cümleyi ajana yapıştırın. Ajan bağlantıyı kendisi kurar, ardından seslerinizi listeleyebilir ve sizin için ses üretebilir. Cümle API anahtarınızı içerir, bu yüzden yalnızca kendi ajanınıza yapıştırın.
- **REST API:** **cURL**, **Python** ve **n8n / Make** için hazır örnekler, ayrıca kodu sizin yerinize yazacak bir yapay zekâ ajanı için hazır bir cümle.
- **Sunucu:** varsayılan olarak `127.0.0.1:8766` adresinde çalışır (yalnızca bu bilgisayar); API anahtarı, otomatik başlatma seçeneği ve istek günlüğü vardır. Kapalıysa MCP veya REST API bloğundaki **Kopyala** düğmesi onu açar. Diğer cihazların çağırabilmesi için IP'yi `0.0.0.0` / yerel ağ IP'si yapın - bu durumda API anahtarı şifrelenmemiş HTTP üzerinden gider.

Tam başvuru: [`docs/WEBHOOK_INTEGRATION.en.md`](docs/WEBHOOK_INTEGRATION.en.md).

### İpuçları

<details>
<summary><b>Ses ustalama - 6 işleme modu</b></summary>

Üç ses sekmesindeki **Ses ayarı** bölümünde (birinde değiştirin, diğerleri de uyar):

- 📻 **Yayın** *(varsayılan)* - radyo/podcast standardı, sıcak, sıkıştırılmış.
- 🎬 **Sinema** - geniş yankı, hafif sıkıştırma.
- 🎙️ **Podcast** - yakın mikrofon, güçlü sıkıştırma, yankısız.
- ☀️ **Sıcak** - güçlendirilmiş alt-orta frekanslar, sıcak his.
- ✨ **Parlak** - net tizler, ferah.
- 🔇 **Ham** - modelin çıktısı olduğu gibi.

**Cümleler arası ses seviyesini eşitle**, algılanan ses yüksekliğine (RMS) göre dengeler; yüksek ve alçak satırlar kalmaz. Modelin dokunulmamış çıktısı için **Ham** seçin ve bu kutunun işaretini kaldırın.

</details>

<details>
<summary><b>İfade etiketleri</b></summary>

Metne bir etiket yazın (köşeli parantezleri koruyun; tek başına veya cümle ortasında, ör. `Çok komik [laughter] gülmeden duramıyorum.`) - ses, kelimeyi okumak yerine o sesi çıkarır. Ezberlemeniz gerekmez: **İfade etiketleri** düğmesiyle bakıp ekleyebilirsiniz.

| Etiket | Ses |
|---|---|
| `[laughter]` | Gülme |
| `[sigh]` | İç çekme |
| `[confirmation-en]` | Onaylama - "mm-hmm" |
| `[question-en]` · `[question-ah]` · `[question-oh]` · `[question-ei]` · `[question-yi]` | Soru tonlaması |
| `[surprise-ah]` · `[surprise-oh]` · `[surprise-wa]` · `[surprise-yo]` | Şaşkınlık |
| `[dissatisfaction-hnn]` | Hoşnutsuzluk - "hnn" |

Etkinin gücü dile ve sese göre değişir - önce kısa bir cümlede deneyin.

</details>

<details>
<summary><b>Telaffuz sözlüğü</b></summary>

Metinde `%`, `$`, `°C`, `m²`, marka adları… mı var? Sözlüğü görmek ve **+ Kelime ekle** ile kelime eklemek için araç çubuğundaki **Telaffuz**'u istediğiniz zaman açın. Uygulama ayrıca yeni bir sembol veya kelimeyle karşılaştığında üretmeden önce sorar: okunuşu bir kez yazarsınız (ör. `%` → `yüzde`) ve her çıkış dili için hatırlar.

</details>

<details>
<summary><b>Dışa aktarırken hız ve altyazı</b></summary>

- **Okuma hızı** sağdaki **Ayarlar** sekmesinde, *Gelişmiş ayarlar* altındadır; Grup Diyaloğu'nda her sesin kendi hızı vardır. Dışa aktarılan dosya bu hızı perde bozulmadan korur.
- **Altyazıyı da dışa aktar**, sesin yanına eşleşen bir `.srt` yazar; zamanlamalar, hız ayarından sonra her cümlenin gerçek uzunluğundan alınır.
- **Konuşmayı altyazı zamanlamasına uydur**: senaryo bir `.srt` dosyasından geldiyse her satır kendi aralığına sığması için hızlandırılır (en fazla 1.8×) - asla yavaşlatılmaz.

</details>

<details>
<summary><b>Otomatik bellek boşaltma</b></summary>

Uygulamayı bir süre boşta bırakın (varsayılan 5 dakika); yapay zekâ modeli bilgisayarınızı rahatlatmak için VRAM/RAM'den kaldırılır ve bir sonraki işleminizde yeniden yüklenir. Süreyi değiştirin veya kapatın: **Model Yönetimi → Donanım → GPU belleğini boşalt**.

</details>

---

## Planlar

Uygulamanın lisansınızı doğrulayabilmesi için **Google ile giriş yapmanız gerekir** (**Ayarlar** → **Hesap ve plan** → **Google ile giriş yap**). Bir hesap **aynı anda tek bilgisayarda** çalışır - başka bir cihazda giriş yapmak eski cihazdaki oturumu sonlandırır.

| Plan | İçerik |
|---|---|
| **Deneme** (ücretsiz) | Üretim başına sınırlı satır (varsayılan 1) - satın almadan önce bilgisayarınızın iyi çalıştığını görmeye yeter |
| **Ücretli plan** | Sınırsız satır, **Oluşturma kuyruğu**, **Çeviri** sayfası, **MCP & REST API** |

- Fiyatlar uygulama içinde görünür ve ödeme orada yapılır: **Ayarlar** → **Hesap ve plan** → **Plan satın al**. Planlar süre bazlıdır, otomatik yenilenmez ve giriş yaptığınız Google hesabında etkinleşir.
- Ücretli plan yalnızca Voice Studio'ya aittir ve G-Labs Studio Plus/Max'tan **ayrıdır**.
- Ödemeden sonraki ilk **24 saat** içinde iade mümkündür - bkz. [İade politikası](https://duckspace.net/refunds.html#en). Bilgisayarınızın kaldırabildiğinden emin olmak için önce ücretsiz denemeyi çalıştırın.

---

## Gereksinimler ve ayrıntılar

| | |
|---|---|
| **İşletim sistemi** | Windows 10/11 64-bit · Apple Silicon üzerinde macOS 12+ (Intel Mac desteklenmez) |
| **RAM ve disk** | Windows'ta en az 8 GB, Mac'te en az 16 GB RAM · 16 GB veya daha fazla RAM ve 20 GB boş SSD alanı önerilir |
| **Ekran kartı** | Windows: CUDA destekli NVIDIA kart, RTX 2060 veya daha yeni (CUDA 12.8 destekli sürücü); kararlı çalışma için 12 GB VRAM'li RTX 3060 veya üzeri önerilir. Mac: 16 GB RAM'li Apple Silicon M1 veya daha yenisi, Metal ile. GTX 10 serisi gibi eski kartlar CPU'ya düşer - yaklaşık 5-10 kat yavaş, yalnızca uygulamayı denemek için uygundur. |
| **Yapay zekâ modelleri** | İlk açılışta birkaç GB indirilir; sonrasında ses üretimi ve yazıya dökme bilgisayarınızda çalışır |
| **Ağ ve hesap** | Lisans denetimi için internet ve Google ile giriş gerekir. Çeviri sekmesi ayrıca bir LLM sağlayıcısı ister (9Router, Claude CLI, Antigravity veya Codex). |
| **Arayüz dilleri** | 9: Tiếng Việt, English, Português, Türkçe, 简体中文, हिन्दी, বাংলা, اردو, Русский |
| **Dağıtım** | Windows: dijital olarak imzalı bir .exe yükleyici · macOS: bir .dmg. Yeni sürümler arka planda indirilir ve uygulamayı kapattığınızda kurulur. |
| **Kurulum** | Windows'ta uygulama DUCKMARTIANS tarafından dijital olarak imzalıdır (yeni bir sürümde yine de SmartScreen çıkarsa *Ek bilgi → Yine de çalıştır* seçeneğine tıklayın); macOS'ta ilk seferde sağ tıklayın → *Aç*. |

---

## Sistem gereksinimleri

|   | En düşük | Önerilen |
|---|---|---|
| **İşletim sistemi** | Windows 10 (64-bit), Apple Silicon üzerinde macOS 12 | Windows 11, macOS 13 veya üzeri |
| **Windows** | CUDA destekli NVIDIA ekran kartı, **RTX 2060** veya üzeri; 8 GB RAM | **12 GB VRAM'li RTX 3060** veya üzeri; 16 GB RAM |
| **Mac** | Apple Silicon **M1** veya daha yeni, **16 GB RAM** | M2 / M3 / M4, daha fazla RAM |
| **Disk** | 10 GB boş (modeller + önbellek) | 20 GB veya daha fazla, SSD |
| **Ağ** | Giriş/lisans denetimi ve model indirme için internet | |

- **Windows:** CUDA destekli bir NVIDIA kart gerekir: **RTX 2060** veya daha yeni (compute capability ≥ 7.0) ve CUDA 12.8 destekli sürücü; akıcı ve kararlı çalışma için **12 GB VRAM'li RTX 3060** veya üzerini kullanın. GTX 10 serisi gibi eski kartlar algılanır ve CPU'ya düşer - yaklaşık 5-10 kat yavaş, yalnızca uygulamayı denemek için uygundur.
- **macOS:** **16 GB veya daha fazla RAM'li Apple Silicon M1 ya da daha yenisi**, Metal ile hızlandırılır.

---

## Verileriniz nerede

| Ne | Windows | macOS |
|---|---|---|
| Dışa aktarılan ses (varsayılan) | `Documents\G-Labs Voice Studio\output` | `~/Documents/G-Labs Voice Studio/output` |
| Ayarlar, giriş oturumu | `%APPDATA%\G-Labs Voice Studio` | `~/Library/Application Support/G-Labs Voice Studio` |
| Ses kitaplığınız | `%APPDATA%\G-Labs Voice Studio\voice_studio\voices` | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/voices` |
| Yapay zekâ modelleri | `%APPDATA%\G-Labs Voice Studio\voice_studio\model` (veya seçtiğiniz klasör) | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/model` (veya seçtiğiniz klasör) |
| Oluşturma kuyruğu | `%APPDATA%\G-Labs Voice Studio\voice_studio\queue` | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/queue` |

Ses kitaplığınızı başka bir bilgisayara taşımak için ses kitaplığı panelindeki **`.vcp` yedekle/geri yükle** özelliğini kullanın.

---

## Sorun giderme

**İlk açılış çok yavaş, açılış ekranı kıpırdamıyor** - Windows/macOS ilk güvenlik taramasını yapıyor; 30-60 saniye bekleyin, kapatmayın. Sonraki açılışlar daha hızlıdır.

**Windows "Windows bilgisayarınızı korudu" uyarısı gösteriyor** - uygulama DUCKMARTIANS tarafından dijital olarak imzalı, ancak SmartScreen yeni çıkmış bir sürüm için yine de uyarabilir. Yayıncının DUCKMARTIANS olduğunu kontrol edin, sonra **Ek bilgi → Yine de çalıştır**'a tıklayın.

**macOS uygulamanın hasarlı olduğunu / açılamadığını söylüyor** - uygulama Apple tarafından onaylanmamıştır. İlk seferde sağ tık → **Aç**, ya da `xattr -dr com.apple.quarantine "/Applications/G-Labs Voice Studio.app"` komutunu çalıştırın.

**CPU'ya geçildiği bildirimi** - ekran kartınız uyumlu değil (ör. GTX 10 serisi). Her şey çalışmaya devam eder, yalnızca daha yavaş; hız için NVIDIA RTX 20 serisi veya daha yenisi ya da Apple Silicon Mac gerekir.

**Her seferinde yalnızca 1 satır üretiliyor** - deneme sürümündesiniz. Sınırsız satır için ücretli planı satın alın.

**Hesabın başka cihazda giriş yaptığı mesajıyla oturum kapandı** - bir hesap aynı anda tek bilgisayarda çalışır; kullanmak istediğiniz bilgisayarda yeniden giriş yapın.

**Klonlanan ses yanlış kelimeler söylüyor / kayıyor** - *Örnek metin* örnekteki sözcüklerle birebir eşleşmelidir; net ve az gürültülü bir örnek seçin.

**Özel karakterler yanlış okunuyor (`100%`, `25°C`…)** - okunuşlarını **Telaffuz** bölümüne ekleyin.

**C sürücüsü modellerle doluyor** - **Model Yönetimi** içinde model klasörünü değiştirin, ardından eski klasörü kopyalayın veya uygulamanın yeniden indirmesine izin verin.

**Çeviri sekmesinde seçilecek model yok** - **Model Yönetimi → Altyazı LLM** bölümünde bir komut satırı aracı (Claude CLI, Antigravity CLI, Codex CLI) kurup giriş yapın, 9Router'ı ayarlayın veya bir API anahtarı girin, sonra **Listeyi yenile**'ye tıklayın.

**Ayrıntılı hata bilgisi gerekiyor** - **Ayarlar → Destek → Günlük → Aç** yolunu izleyin.

---

📖 [Ürün sayfası](https://duckspace.net/en/voice-studio/) · [Değişiklik günlüğü](CHANGELOG.md) · [Discord](https://discord.gg/munMZEBMw5)

© 2026 Duck Martians AI Labs. Tüm hakları saklıdır.

---

## Sık sorulan sorular

**Ücretsiz kullanabilir miyim?**<br>
Evet - deneme sürümü Google ile giriş ister ve üretim başına satır sayısını sınırlar (varsayılan 1); satın almadan önce bilgisayarınızda iyi çalıştığını görmeye yeter. Ücretli plan sınırı kaldırır, Çeviri ile MCP &amp; REST API'yi açar.

**NVIDIA kart olmadan çalışır mı?**<br>
Evet - uygulama uyumsuz ekran kartını algılar ve onun yerine çok çekirdekli CPU'da çalışır; GPU'ya göre yaklaşık 5-10 kat yavaştır. Mac'te yalnızca Apple Silicon (M1/M2/M3/M4…) desteklenir.

**Sesim bir sunucuya gönderiliyor mu?**<br>
Hayır. Modeller indirildikten sonra ses üretimi ve yazıya dökme bilgisayarınızda çalışır. Yalnızca Çeviri sekmesi altyazı metnini seçtiğiniz LLM sağlayıcısına gönderir. Lisans sunucusu yalnızca hesap bilgilerini ve bir cihaz kimliğini alır - bkz. [Gizlilik Politikası](https://duckspace.net/privacy.html#en).

**Bir hesap kaç bilgisayarda çalışır?**<br>
Aynı anda bir tanesinde - başka bir cihazda giriş yapmak eski cihazdaki oturumu sonlandırır.

**G-Labs Studio Plus/Max gerekiyor mu?**<br>
Hayır. Voice Studio'nun kendi planı vardır; aynı Google hesabında ayrıca satın alınır ve yenilenir.

**Sonuçlar nereye kaydediliyor?**<br>
Belgeler klasörünüze: hem Windows'ta hem macOS'ta `Documents/G-Labs Voice Studio`; Ayarlar'dan değiştirebilirsiniz. Ayarlar ve ses kitaplığı, işletim sisteminin uygulama verileri klasöründe durur.

**İlk açılış neden yavaş?**<br>
İlk açılışta Windows/macOS 30-60 saniye sürebilen bir güvenlik taraması yapar; sonraki açılışlar daha hızlıdır.

**macOS uygulamanın "hasarlı" olduğunu mu söylüyor?**<br>
Uygulama Apple tarafından imzalanmamıştır. Sağ tıklayın → *Aç* ya da `xattr -cr "/Applications/G-Labs Voice Studio.app"` komutunu çalıştırın.

**n8n/Zapier bağlayabilir miyim?**<br>
Evet, ücretli plandaki REST API ile (varsayılan bağlantı noktası 8766). Varsayılan olarak yalnızca bu bilgisayar çağırabilir; yerel ağınıza açarsanız API anahtarı şifrelenmemiş HTTP üzerinden gider.

**Fiyatları nerede görüp ödeme yapabilirim?**<br>
Fiyatları uygulama içinde görür ve oradan satın alırsınız (Ayarlar → Hesap ve plan). Plan, giriş yaptığınız Google hesabında etkinleşir.

**Para iadesi alabilir miyim?**<br>
Evet, ödemeden sonraki ilk 24 saat içinde - önce deneme sürümüyle bilgisayarınızı test edin. Ayrıntılar [İade Politikası](https://duckspace.net/refunds.html#en) sayfasında.

---

## Belgeler

- [Ayrıntılı kılavuz (İngilizce)](docs/GUIDE.md)
- [Değişiklik günlüğü (Vietnamca)](CHANGELOG.md)
- [MCP ve REST API başvurusu (İngilizce)](WEBHOOK_INTEGRATION.en.md)

---

## Diğer araçlar

- [G-Labs Voiceover](https://duckspace.net/en/voiceover/)
- [G-Labs Story Machine](https://duckspace.net/en/story-machine/)
- [G-Labs Studio](https://duckspace.net/en/g-labs-studio/)
- [G-Labs Music Forge](https://duckspace.net/en/music-forge/)
- [Tüm uygulamaları gör](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>G-Labs Voice Studio bağımsız bir yazılımdır; NVIDIA, Apple, Google, Anthropic, OpenAI, n8n, Zapier veya Make ile bağlantılı değildir ve onlar tarafından onaylanmaz. Ürün adları ilgili sahiplerinin ticari markalarıdır. Klonladığınız her ses için gerekli haklara sahip olmak sizin sorumluluğunuzdadır.</sub>

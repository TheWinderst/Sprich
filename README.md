# Sprich!

**Minecraft oynarken Türkçe destekle Almanca öğren.** Buğdayı topladığında *der Weizen* kartı açılır. Kelimeyi dinle, artikeliyle söyle ya da yaz. Ağaç keserken öğretmen *Ich fälle den Baum* der ve Türkçesini gösterir. Sonra öğrendiğin kelime ve cümleleri sorar.

[**Sprich! modunu indir**](https://github.com/TheWinderst/Sprich/releases/latest) · [Kurulum](#kurulum) · [İlham kaynakları](#sprich-hangi-modlardan-ilham-aldı)

![Buğday toplayınca açılan sesli Almanca kartı ve öğretmen altyazısı](gorseller/kart.png)

## Kurulum

1. **Minecraft Java Edition 26.4** için [Fabric Loader](https://fabricmc.net/use/installer/) 0.20.1 ve Java 25 kullan.
2. [Fabric API](https://modrinth.com/mod/fabric-api/versions?g=26.4) 0.169.3+26.4 ile [Sprich! JAR dosyasını](https://github.com/TheWinderst/Sprich/releases/latest) oyun profilinin `mods` klasörüne koy. GitHub’daki kaynak kod arşivlerini indirmen gerekmez.
3. Fabric profilini aç ve hayatta kalma modunda bir eşya topla. Birlikte oynarken sunucuda ve oyuncularda aynı Sprich! sürümünü kullan.

**Normal zorlukta** ilk öğrenme kartının süresi dolarsa envanterdeki o eşyanın tamamı silinir. Eşyalarını korumak için başlarken **K → Zorluk → Kolay** ayarını seç. Tekrar kartlarında eşya silinmez.

## İlk oyun

| Tuş | İşlev |
| --- | --- |
| **K** | Kartları, öğretmeni, süreleri ve cezaları ayarla |
| **N** | Kelimeyi yeniden dinle |
| **T** veya **Enter** | Kart açıkken yanıtını yaz |
| **1–4** | Öğretmenin çoktan seçmeli sorusunu yanıtla |
| **H** | Defteri aç |

Oyun dilini **Deutsch (Türkçe)** seçtiğinde eşya ve blok adlarını *Weizen (Buğday)* gibi iki dilde görürsün. `/sprich liste` öğrendiklerini ve tekrar zamanlarını, `/sprich durum` ilerlemeni gösterir. `/sprich aus` ile ara verip `/sprich an` ile sürdürebilirsin.

![Öğretmenin Türkçe destekli kelime sorusu](gorseller/ogretmen.png)

<details>
<summary>Defter, yazılı yanıt ve köylüyle pazarlık</summary>

![Defterde Almanca artikel, çoğul, Türkçe anlam ve sonraki tekrar](gorseller/defter.png)

![Whisper kurulmadan açılan yazılı yanıt kutusu](gorseller/yazili.png)

![Kibar bir Almanca cümleyle köylüden alınan İndirim II](gorseller/pazarlik.png)

</details>

## Mikrofonla oynamak

Kartlara yazıyla cevap vermek ve öğretmeni dinlemek için ek kurulum gerekmez. Sesli yanıtlar ve köylüyle Almanca pazarlık için [whisper.cpp](https://github.com/ggml-org/whisper.cpp/releases) ile [çok dilli bir Whisper modeli](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-large-v3-turbo-q5_0.bin) gerekir.

Oyunu bir kez açıp kapat. Oyun klasöründeki `config/sprich.properties` dosyasında `whisper` değerini çalıştırılabilir dosyanın, `modell` değerini model dosyasının yoluna ayarla. Örneğin Windows’ta programı yanındaki DLL dosyalarıyla birlikte aşağıdaki klasöre koyabilirsin.

```properties
whisper=sprich/whisper/whisper-cli.exe
modell=sprich/ggml-large-v3-turbo-q5_0.bin
```

macOS ve Linux’ta `whisper` için `whisper-cli` dosyasının tam yolunu yaz. Oyunu yeniden açıp **K → Mikrofon testi** ile dene. Bir köylüye bakarken *Guten Tag, könnten Sie mir bitte einen Rabatt geben?* demeyi dene.

**API anahtarı gerekmez.** Telaffuz kayıtları modun içindedir. Mikrofon sesi bilgisayarında işlenir. Ortak oyun komutları açıkken mikrofon kartlar arasında da dinleyebilir. Ses kaydı bilgisayarında kalır. Puanlar, komutlar ve oyun olayları Minecraft sunucusuyla paylaşılır. Serbest yapay zekâ sohbeti yoktur.

## Sprich! hangi modlardan ilham aldı?

- **Fawcette** tarafından [Minecraft, But I Must Speak German](https://www.youtube.com/watch?v=AJmBKnxSh2U) videosunda gösterilen mod, yeni bir eşyayı elde tutmak için adını süresi içinde Almanca söyleme fikrine ilham verdi.
- **Laren (LarenBed)** tarafından geliştirilen [Learn or Die: Language Teacher](https://www.curseforge.com/minecraft/mc-mods/learn-or-die) ve [Learn German](https://www.curseforge.com/minecraft/mc-mods/learn-or-die-german) paketi, oyuncunun yaptıklarını seslendiren ve ardından soru soran öğretmene ilham verdi.

Her iki geliştiriciye de teşekkürler. Sprich! bağımsız bir projedir. Bu iki modu kurmak gerekmez.

## Sözlük ve sesler

Artikeller ve çoğullar için [Almanca Vikisözlük](https://de.wiktionary.org/) katılımcılarının verilerinden derlenen [gambolputty/german-nouns](https://github.com/gambolputty/german-nouns) kullanıldı. Sözcükler oyun kimliklerine eşlendi, bileşik adlar ve çekimler uyarlandı, çoğullar dil bilgisel cinsiyete göre seçildi. Bu uyarlanmış sözlük verileri (woerter.json, plural.json ve bunların mod karşılıkları) [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) lisansıyla paylaşılır.

Almanca sesler önceden Mistral Voxtral ile üretildi. Geliştirmede ve görsellerde yapay zekâ desteği kullanıldı. İsteğe bağlı yerel ses tanıma için [whisper.cpp](https://github.com/ggml-org/whisper.cpp) kullanılabilir. Program ve model bu pakete dahil değildir.

Sprich! resmî bir Minecraft ürünü değildir. Mojang veya Microsoft tarafından onaylanmamıştır ve bu şirketlerle bağlantısı yoktur.

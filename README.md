<p align="center">
  <img src="gorseller/sprich.png" width="116" alt="Sprich! • Türkçe ve Almanca konuşma balonları">
</p>
<h1 align="center">Minecraft oynarken Almanca öğren</h1>
<p align="center">
  Buğdayı topladın. <strong><em>Der, die, das…</em></strong> Hangisi?<br>
  <em>Der Weizen</em> diye yanıtla, kart yeşile dönsün.
</p>
<p align="center">
  <a href="https://github.com/TheWinderst/Sprich/releases/download/v0.2.1-mc26.4/sprich-0.2.1%2Bmc26.4.jar"><strong>Sprich! indir (.jar)</strong></a> · <a href="#kurulum">Kurulum</a> · <a href="https://x.com/aiyorumluyorum/status/2132098530101830003">İzle (27 sn)</a>
</p>
<p align="center">
  <img width="49%" src="gorseller/tarla.png" alt="Buğday tarlasında der Weizen kartı açıldı, 8 saniye kaldı">
  <img width="49%" src="gorseller/basari.png" alt="Doğru yanıttan sonra der Weizen kartı yeşile döndü">
</p>
<p align="center"><strong>Java 26.4 · Fabric · Türkçe destekli</strong></p>

## Neden <em>der Weizen</em>, sonra <em>den Weizen</em>?

Kartta *der Weizen* yazar. Öğretmen “Buğdayı alıyorum” derken *Ich nehme **den** Weizen* duyarsın. Buğday, cümlede aldığın şey olduğu için *der* burada *den* olur.

![Öğretmen “Ich nehme den Weizen” diyor. Altyazıda “Buğdayı alıyorum.” yazıyor.](gorseller/kart.png)

### Köylüden Almanca indirim iste

*Guten Tag, könnten Sie mir bitte einen Rabatt geben?*<br>
Merhaba, bana indirim yapabilir misiniz?

[Mikrofonu kurduktan sonra](#mikrofonla-oynamak) bir köylüye bakıp bunu söyle. Kibar bir istek sana **İndirim II** kazandırabilir.

![Almanca pazarlıktan sonra köylünün üzerinde yeşil parçacıklar ve “Çok kibar! İndirim II” mesajı](gorseller/pazarlik.png)

### Meşe tahtasını 12 saniyede bulabilir misin?

Öğretmen oyunda karşılaştığın kelimeleri ve yaptığın işleri sorar. **1–4** tuşlarıyla cevap ver. **H** ile defterini açıp kelimenin artikelini, çoğulunu ve sonraki tekrar zamanını gör. Aralıklı tekrar zamanı gelince kart yeniden karşına çıkar.

<p>
  <img width="49%" src="gorseller/ogretmen.png" alt="Meşe tahtasının Almancasını soran dört seçenekli öğretmen sorusu">
  <img width="49%" src="gorseller/defter.png" alt="Defterde die Kalzitsäule, çoğulu, örnek cümlesi ve 10 dakika sonraki tekrar">
</p>

## Kurulum

1. **Java 25** ile **Minecraft Java Edition 26.4** için [Fabric Loader 0.20.1](https://fabricmc.net/use/installer/) kur.
2. [Sprich! 0.2.1 (.jar)](https://github.com/TheWinderst/Sprich/releases/download/v0.2.1-mc26.4/sprich-0.2.1%2Bmc26.4.jar) ve [Fabric API 0.169.3+26.4](https://modrinth.com/mod/fabric-api/versions?g=26.4) dosyalarını oyun profilindeki `mods` klasörüne koy. Çok oyunculu oyunda ikisini de sunucuya ve her oyuncunun bilgisayarına kur.
3. Fabric profilini aç. **K → Zorluk → Kolay** seçip hayatta kalma modunda ilk eşyanı topla. Mikrofonun yoksa **T** veya **Enter** ile cevabını yaz.

> **Eşyalarını korumak için Kolay ile başla.** Normal zorlukta yeni bir kelimenin ilk kartında süre biterse envanterindeki o eşyanın tamamı silinir. Tekrar kartlarında eşya kaybetmezsin.

[Tüm sürümler ve dosya doğrulama kodları](https://github.com/TheWinderst/Sprich/releases) · [Sorun bildir](https://github.com/TheWinderst/Sprich/issues)

## İlk oyun

| Tuş | İşlev |
| --- | --- |
| **K** | Kartları, öğretmeni, süreleri ve cezaları ayarla |
| **N** | Kelimeyi yeniden dinle |
| **T** veya **Enter** | Kart açıkken yanıtını yaz |
| **1–4** | Öğretmenin çoktan seçmeli sorusunu yanıtla |
| **H** | Defteri aç |

Oyun dilini **Deutsch (Türkçe)** seçtiğinde eşya ve blok adlarını *Weizen (Buğday)* gibi iki dilde görürsün. `/sprich liste` öğrendiklerini ve tekrar zamanlarını, `/sprich durum` ilerlemeni gösterir. `/sprich aus` ile ara verip `/sprich an` ile sürdürebilirsin.

<details>
<summary>Mikrofonsuz oyun nasıl görünüyor?</summary>

![T veya Enter ile açılan yazılı yanıt kutusu](gorseller/yazili.png)

</details>

## Mikrofonla oynamak

Kartlara yazıyla cevap vermek ve öğretmeni dinlemek için ek kurulum gerekmez. Sesli yanıtlar ve köylüyle Almanca pazarlık için [whisper.cpp](https://github.com/ggml-org/whisper.cpp/releases) ile [çok dilli bir Whisper modeli](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-large-v3-turbo-q5_0.bin) gerekir.

Oyunu bir kez açıp kapat. Oyun klasöründeki `config/sprich.properties` dosyasında `whisper` değerini çalıştırılabilir dosyanın, `modell` değerini model dosyasının yoluna ayarla. Örneğin Windows’ta programı yanındaki DLL dosyalarıyla birlikte aşağıdaki klasöre koyabilirsin.

```properties
whisper=sprich/whisper/whisper-cli.exe
modell=sprich/ggml-large-v3-turbo-q5_0.bin
```

macOS ve Linux’ta `whisper` için `whisper-cli` dosyasının tam yolunu yaz. Oyunu yeniden açıp **K → Mikrofon testi** ile dene.

**API anahtarı gerekmez.** Telaffuz kayıtları modun içindedir. Mikrofon sesi bilgisayarında işlenir. Ortak oyun komutları açıkken mikrofon kartlar arasında da dinleyebilir. Ses kaydı bilgisayarında kalır. Puanlar, komutlar ve oyun olayları Minecraft sunucusuyla paylaşılır. Serbest yapay zekâ sohbeti yoktur.

## Sprich! hangi modlardan ilham aldı?

- **Fawcette** tarafından [Minecraft, But I Must Speak German](https://www.youtube.com/watch?v=AJmBKnxSh2U) videosunda gösterilen mod, yeni bir eşyayı elde tutmak için adını süresi içinde Almanca söyleme fikrine ilham verdi.
- **Laren (LarenBed)** tarafından geliştirilen [Learn or Die: Language Teacher](https://www.curseforge.com/minecraft/mc-mods/learn-or-die) ve [Learn German](https://www.curseforge.com/minecraft/mc-mods/learn-or-die-german) paketi, oyuncunun yaptıklarını seslendiren ve ardından soru soran öğretmene ilham verdi.

Her iki geliştiriciye de teşekkürler. Sprich! bağımsız bir projedir. Bu iki modu kurmak gerekmez.

## Sözlük ve sesler

Artikeller ve çoğullar için [Almanca Vikisözlük](https://de.wiktionary.org/) katılımcılarının verilerinden derlenen [gambolputty/german-nouns](https://github.com/gambolputty/german-nouns) kullanıldı. Sözcükler oyun kimliklerine eşlendi, bileşik adlar ve çekimler uyarlandı, çoğullar dil bilgisel cinsiyete göre seçildi. Bu uyarlanmış sözlük verileri (woerter.json, plural.json ve bunların mod karşılıkları) [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) lisansıyla paylaşılır.

Almanca sesler önceden Mistral Voxtral ile üretildi. Geliştirmede ve görsellerde yapay zekâ desteği kullanıldı. İsteğe bağlı yerel ses tanıma için [whisper.cpp](https://github.com/ggml-org/whisper.cpp) kullanılabilir. Program ve model bu pakete dahil değildir.

Sprich! resmî bir Minecraft ürünü değildir. Mojang veya Microsoft tarafından onaylanmamıştır ve bu şirketlerle bağlantısı yoktur.

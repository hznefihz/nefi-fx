# Nef'i FX

Premiere Pro için Türkçe kurgu eklentisi. Altyazı yazar, sessizlikleri keser, müziğe marker koyar, yatay videoyu dikeye çevirir. Hepsi Premiere'in içinde, tek panelde.

| Bilgisayarın | İndir | Sonra |
|---|---|---|
| **Windows** | [**⬇ Windows için indir**](https://github.com/hznefihz/nefi-fx/releases/latest/download/1-WINDOWS_NefiFX.zip) | Klasöre çıkar, `Kur.bat` dosyasını çalıştır |
| **Mac** | [**⬇ Mac için indir**](https://github.com/hznefihz/nefi-fx/releases/latest/download/2-MAC_NefiFX.zxp) | [ZXP Installer](https://aescripts.com/learn/zxp-installer/) penceresine sürükle |

Adım adım anlatım [aşağıda](#kurulum).

![Nef'i FX paneli: Altyazı ve Ek sekmeleri](panel.png)

## Neler yapar

### Altyazı ve konuşma

| Sekme | Ne yapar |
|---|---|
| **Altyazı** | Konuşmayı dinler, altyazıyı yazar. Türkçe, İngilizce ve İspanyolca. Karaoke, vurgu, daktilo, neon gibi 22 görünüm var. Font, renk, kontur ve satırdaki kelime sayısı değişir; yaptığın değişiklik anında timeline'a yansır. Kendi stilini kaydedip paylaşabilirsin. |
| **Kes** | Seçtiğin kliplerdeki sessiz yerleri keser. |
| **Dolgu** | "Iıı, şey, yani" gibi dolguları, kekelemeleri ve tekrar edilen cümleleri listeler, seçtiklerini keser. |
| **Kısalar** | Uzun konuşmadan kısa video olabilecek bölümleri önerir. Seçtiklerini dikey ve altyazılı ayrı sekanslar yapar. |

### Müzik ve ses

| Sekme | Ne yapar |
|---|---|
| **Ritim** | Şarkının vuruşlarını bulur, timeline'a marker koyar. |
| **Diz** | Seçtiğin videoları marker'ların arasına sırayla dizer. |
| **Müzik kıs** | Konuşma olan yerlerde müziği yumuşakça kısar. |
| **Ses düzelt** | Dip gürültüsünü azaltır, kısık ve bağıran yerleri eşitler. |
| **Müzik** | Timeline oynarken bilgisayarda çalan müziği durdurur, sen durunca devam ettirir. |

### Görüntü

| Sekme | Ne yapar |
|---|---|
| **Reels** | Sekansın dikey kopyasını açar (9:16, 4:5, 1:1) ve konuşan kişiyi takip eder. |
| **Zoom** | Sesin yükseldiği vurgulu cümlelerde görüntüye yakınlaşır. |
| **Sarsıntı** | Sarsıntılı yerleri bulur, kontrol etmen için marker koyar. |
| **İndir** | YouTube'da arar, indirmeden izletir, seçtiğini indirip timeline'a koyar. YouTube, Instagram, TikTok ve X linkleriyle de çalışır. Yalnızca kullanma hakkın olan içerikleri indir. |

### Ek araçlar

<details>
<summary><b>16 aracın tamamını gör</b></summary>

- **B-roll:** Konuşmada geçen kelimeye göre klasöründen görüntü koyar. Dosya adına bakar.
- **Çok kamera:** Kim konuşuyorsa o kameraya geçer. Herkesin mikrofonu ayrı izde olmalı.
- **Klip animasyonu:** Kliplere giriş ve çıkış animasyonu verir.
- **Kareyi doldur:** Klipleri sekansın boyutuna getirir.
- **İlerleme çubuğu:** Video boyunca dolan ince bir çubuk ekler.
- **Ses efekti:** Kesmelere, zoom'lara ve önemli kelimelere efekt koyar.
- **Kayıt eşle:** Kamerayla ayrı kaydedilen sesi hizalar.
- **Müziği uydur:** Şarkıyı vuruşundan kısaltıp uzatarak videoyla aynı anda bitirir.
- **Sansür:** Küfürleri ve yazdığın kelimeleri bipler ya da susturur.
- **Altyazı çevir:** İkinci satır olarak çeviri ekler.
- **Marka kiti:** Logo, font ve renkle altyazı, isim yazısı ve kapanış ekranı hazırlar.
- **YouTube bölümleri:** Açıklamaya yapıştırılacak bölüm listesini hazırlar.
- **Teslim kontrolü:** Boşluk, siyah kare, patlayan ses, taşan yazı ve kayıp dosya arar.
- **Toplu export:** Seçtiğin sekansları Media Encoder sırasına alır.
- **Konuşmada ara:** Bir kelimenin hangi videoda, nerede söylendiğini bulur, tıklayınca oraya gider.
- **Projeyi topla:** Dağınık dosyaları klasörlere ayırır.

</details>

Kes, Dolgu ve Reels sekansın **kopyasında** çalışır, orijinaline dokunmaz. Paneldeki ↶ düğmesi eklentinin son işlemini geri alır.

## Kurulum

### Windows
1. [Windows dosyasını](https://github.com/hznefihz/nefi-fx/releases/latest/download/1-WINDOWS_NefiFX.zip) indir, sağ tıkla ve **Tümünü ayıkla**'yı seç.
2. `Kur.bat` dosyasına çift tıkla. Windows uyarı verirse **Ek bilgi > Yine de çalıştır**.
3. Premiere Pro'yu kapatıp aç: **Window > Extensions > Nef'i FX**

### Mac
1. Ücretsiz [ZXP Installer](https://aescripts.com/learn/zxp-installer/) uygulamasını indirip kur. Bir kez gerekir.
2. [Mac dosyasını](https://github.com/hznefihz/nefi-fx/releases/latest/download/2-MAC_NefiFX.zxp) indir ve ZXP Installer penceresine sürükle.
3. Premiere Pro'yu kapatıp aç: **Window > Extensions > Nef'i FX**

İlk açılışta panel gereken programları kendisi indirir, üstte ilerlemesi görünür. İnternet açık olsun ve bitene kadar paneli kapatma.

<details>
<summary>Panel açılmıyorsa ya da boş geliyorsa</summary>

**Terminal**'i aç, şu satırı yapıştırıp Enter'a bas. Eklentiyi baştan kurar. Bitince Premiere'i kapatıp aç.

```
cd /tmp && curl -fLo nefi.zip https://github.com/hznefihz/nefi-fx/raw/main/yedek/NefiFX_Mac.zip && unzip -oq nefi.zip && bash NefiFX/Kur.command
```

</details>

**Gerekenler:** Premiere Pro 2019 veya yenisi, Windows 10/11 ya da macOS 11 ve üstü.

**Güncelleme:** Yeni sürüm çıkınca panelin üstünde **Güncelle** düğmesi belirir, yeniden kurmana gerek kalmaz.

## Bilmen gerekenler

- Altyazı ilk kullanımda bir kez 574 MB'lık konuşma modelini indirir. Sonrası internetsiz çalışır ve **sesin bilgisayarından çıkmaz**.
- **Altyazı çevir** yazıları çeviri için MyMemory'ye (translated.net) gönderir.
- **İndir** ilk kullanımda yaklaşık 70 MB'lık indirme programını (yt-dlp ve Deno) kurar.
- Mac sürümü yeni. Sorun yaşarsan [buradan yaz](https://github.com/hznefihz/nefi-fx/issues).

<sub>Kullanılan açık kaynak projeler: FFmpeg, whisper.cpp, yt-dlp, Deno, OpenCV yüz modeli. Nef'i FX, Adobe'nin resmî bir ürünü değildir.</sub>

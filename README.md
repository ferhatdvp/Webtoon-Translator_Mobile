# Webtoon Çevirmen · Android 0.2.0

Webtoon ve manga görsellerindeki yazıları Türkçeye çeviren Android tarayıcısı.
İngilizce, Korece veya Japonca kaynak dilini seç; bölümleri **AFK modunda önceden çevirt**, ardından kaydedilen çevirilerle okumaya devam et.

**0.2.0 kullanım durumu:** Reklam engelleme, denenen sayfalarda görünür reklamların büyük bölümünü engelliyor.
Çeviri hızı hâlâ geliştirmeye açık; uygulamanın önerilen kullanımı AFK ile önden çeviri yapmak ve sonrasında önbellekten okumak.

## APK'yı indir

**[0.2.0 APK'yı indir](https://github.com/ferhatdvp/Webtoon-Translator_Mobile/releases/download/v0.2.0/webtoon-cevirmen-0.2.0.apk)** · [Sürüm notları](https://github.com/ferhatdvp/Webtoon-Translator_Mobile/releases/tag/v0.2.0)

Android **8.0 ve üzeri** gerekir. APK'yı telefonda açıp **Yükle**'ye dokun.
Telefon isterse indirmeyi yaptığın uygulama için **Bilinmeyen uygulamaları yükle** iznini ver.

## İlk kullanım

1. **⋮ → Ayarlar** bölümünde Gemini API anahtarını gir. Anahtarını [Google AI Studio](https://aistudio.google.com/apikey) üzerinden alabilirsin.
2. Ücretsiz katman onayını işaretle, **Çeviri dili** alanından **İngilizce → Türkçe**, **Korece → Türkçe** veya **Japonca → Türkçe** seç. Bağlantıyı test edip kaydet.
3. Adres çubuğundan okuyacağın siteyi aç. **⋮ → Bu siteyi çeviri listesine ekle** seçeneğine dokun ve bir bölüme gir.
4. “Çevriliyor…” durumu ilerledikçe Türkçe metinler görsellerin üzerine yerleşir. **TR** düğmesiyle çeviriyi gizleyip gösterebilir, çevrilen yazıya dokunarak orijinalini birkaç saniyeliğine görebilirsin.

## AFK ile önce çevir, sonra oku

1. Başlamak istediğin bölümü açıp **⋮ → AFK modunu başlat** seçeneğine dokun.
2. Uygulama, ekrandaki görsellerin çevirisi tamamlandıkça aşağı kaydırır. Sonraki bölüm bağlantısını bulduğunda çeviriye oradan devam eder.
3. Başka bir uygulamada işini yaparken ekrandaki **küçük pencere simgeli yuvarlak düğmeyle** uygulamayı küçültebilirsin. AFK'yi başlatmak uygulamayı hemen küçültmez; küçültme düğmesi AFK kapalıyken de kullanılabilir.
4. Okumaya döndüğünde **AFK modunu durdur**. **AFK başlangıç bölümüne dön** seçeneğinden veya ana sayfadaki **Çevrilen sayfalar** listesinden okumaya başlayabilirsin.

Çeviriler cihazın önbelleğine kaydedilir; aynı görsel tekrar açıldığında kayıt bulunduğu sürece yeniden çeviri isteği gönderilmez.
**Bu, tam çevrimdışı indirme değildir:** sitenin ve görsellerin yüklenmesi için internet gerekebilir. Uygulama verilerini veya önbelleği temizlemek kayıtlı çevirileri siler.

Küçük pencere açıkken AFK çevirisi devam edebilir. Uygulama tamamen arka plana alındığında çeviri duraklatılır.
AFK, sonraki bölüm bağlantısı bulunamazsa veya otomatik ilerleme sınırına ulaşırsa durur; durum mesajını takip edebilirsin.

## Okuma araçları

- **Reklam engelleme:** Reklam isteklerini ve açılır pencereleri engeller. Son kullanım denemelerinde görünür reklam neredeyse kalmadı; sonuç siteye göre değişebilir.
- **Ana sayfa:** Solda son ziyaret ettiğin sayfa, sağda seçili dilde önbelleğe alınmış çeviriler bulunur. **Nasıl kullanılır?** düğmesi uygulama içi anlatımı açar.
- **Sürüklenebilir düğmeler:** TR ve küçültme düğmelerini istediğin yere taşıyabilirsin. Yavaş bırakınca durur, hızlı itince bırakış hızına göre kayarlar; son konumları hatırlanır.
- **Servis yoğunluğunda devam:** Ana model geçici sunucu hatası verirse ayarlı yedek model denenir. İkisi de yoğunsa çeviri beklemeye alınır ve otomatik yeniden denenir.

## Hız, kota ve telefon ayarları

Çeviri istekleri ücretsiz kullanım sınırlarını gözetmek için sırayla ve aralıklı gönderilir.
Bu yüzden uzun bölümler zaman alabilir. Önceden çevrilmiş görsellerde sonuç önbellekten gelir; AFK kullanımı bu beklemeyi okuma öncesine taşır.

| Ayar | Davranış |
|---|---|
| Modeller | Varsayılan `gemini-3.5-flash-lite`, yedek `gemini-3.1-flash-lite`. |
| Yerel kota koruması | Ücretsiz kullanımda model başına günlük en fazla **400 istek**. Bu, uygulamanın koyduğu sınırdır; sağlayıcının gerçek kotası ve erişilebilirliği farklı olabilir. |
| Yalnızca Wi-Fi | Varsayılan açık. Mobil veri veya ölçülü bağlantıda çeviri istekleri bekletilir. |
| Düşük pil | Varsayılan olarak pil %15'in altındaysa ve telefon şarjda değilse çeviri bekletilir. Eşik ayarlardan değiştirilebilir. |
| Pil/veri tasarrufu | Tüm sayfayı önden çevirmek yerine ekrana yakın görsellere öncelik verilir. |

## Kendin derlemek istersen

JDK 21 ve Android SDK 36 ile proje kökünde:

```sh
./gradlew testDebugUnitTest assembleDebug
```

Windows'ta `gradlew.bat testDebugUnitTest assembleDebug` kullanabilirsin.
APK çıktısı: `app/build/outputs/apk/debug/app-debug.apk`.
GitHub Actions, derleme dalındaki güncellemelerde testleri çalıştırıp APK üretir.

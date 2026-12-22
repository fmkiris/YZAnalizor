# YZ Analizör (Android)

Yapay zekâ işareti analizörünün Android uygulaması. Uygulama, sayfayı telefonun içinden açar. İnternet izni yoktur. Metinler ve yüklenen dosyalar (.txt, .docx, .pdf) yalnızca cihazda işlenir.

## APK nasıl elde edilir

### Yol 1: GitHub ile (bilgisayara bir şey kurmadan)
1. GitHub'da yeni bir depo (repository) oluşturun.
2. Bu klasörün içindekilerin tamamını depoya yükleyin. `.github` klasörü de yüklenmeli.
3. Deponun **Actions** sekmesini açın. "APK derle" iş akışı kendiliğinden başlar (yaklaşık 3–5 dakika sürer).
4. İş bitince sayfanın altındaki **Artifacts** bölümünden `YZ-Analizor-apk` dosyasını indirin ve zip'i açın.
5. `app-debug.apk` dosyasını telefona atıp açın. Android "bilinmeyen kaynaklardan yükleme" izni isteyecek; bu izni yalnızca bu kurulum için verin.

### Yol 2: Android Studio ile
1. Android Studio'da **File › Open** ile bu klasörü açın ve Gradle senkronizasyonunun bitmesini bekleyin.
2. **Build › Build App Bundle(s) / APK(s) › Build APK(s)** seçeneğini çalıştırın.
3. APK şu konuma çıkar: `app/build/outputs/apk/debug/app-debug.apk`

### Yol 3: Komut satırı (Android SDK kuruluysa)
```
./gradlew assembleDebug
```

## Notlar
- Ortaya çıkan APK, hata ayıklama (debug) anahtarıyla imzalanır. Kişisel kullanım ve kurulum için yeterlidir. Google Play'e yüklemek için kendi imza anahtarınızla bir release sürümü derlemeniz gerekir.
- En düşük Android sürümü: 7.0 (API 24).
- Sayfa `app/src/main/assets/index.html` dosyasındadır. Analiz kurallarını değiştirmek için bu dosyayı düzenleyip yeniden derlemeniz yeterli.
- Gömülü kütüphaneler ve lisansları: mammoth.js (BSD-2), pdf.js (Apache-2.0), Schibsted Grotesk yazı tipi (OFL). Lisans dosyaları `assets/lib` ve `assets/fonts` klasörlerindedir.
- Bu araç istatistiksel bir ipucu verir, kanıt sunmaz. Kimse hakkında yalnızca bu sonuca dayanarak karar vermeyin.

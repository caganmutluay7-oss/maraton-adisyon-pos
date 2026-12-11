# Play Store Android (.apk / .aab) Paketleme Rehberi

Bu paket hem **bilgisayarsız (GitHub Actions)** hem de **bilgisayarla (Android Studio)** derleme için hazırdır.

## Seçenek A: Bilgisayarsız (Tabletten GitHub Actions ile)
1. **github.com** üzerinde ücretsiz bir hesap açın ve yeni bir depo (**New repository**) oluşturun.
2. Bu ZIP içindeki tüm dosya ve klasörleri (`.github` klasörü dahil) deponuza yükleyin.
3. GitHub'da **Actions** sekmesine girin ve **Android APK & AAB Derle** iş akışını çalıştırın (veya `push` ile otomatik başlar).
4. İşlem bitince sayfanın altındaki **Artifacts** bölümünden:
   - `maraton-adisyon-apk` dosyasını indirip tabletinize doğrudan kurabilirsiniz.
   - `maraton-adisyon-aab` dosyasını alabilirsiniz *(Not: Play Store'a yüklemeden önce imzalı `.aab` için keystore ile imzalama veya bilgisayarda Android Studio'dan Build > Generate Signed Bundle önerilir).*

## Seçenek B: Bilgisayarda Android Studio ile (İmzalı Play Store Çıktısı)
1. **Node.js (LTS)** ve **Android Studio** kurun.
2. Klasörde terminal açıp sırayla çalıştırın:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. Android Studio'da:
   - **İkon:** `app > res` sağ tık > **New > Image Asset** ile `512x512` logonuzu ekleyin.
   - **İmzalı `.aab`:** Üst menüden **Build > Generate Signed Bundle / APK > Android App Bundle** ile Play Store paketini oluşturun.

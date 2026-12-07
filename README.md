# Xiaomi Pro Tool (Android)

Android Studio (Koala+) ile klasörü açın, Gradle sync sonrası çalıştırın. minSdk 26.

## Çalışma şekli
- **Kendi cihazı (ADB):** PC'den bir kez `adb tcpip 5555` çalıştırın, uygulamada "Kendi cihazıma bağlan"a basın,
  çıkan "USB hata ayıklamaya izin ver" isteğini onaylayın.
- **İkinci Xiaomi (OTG ADB):** OTG kablosuyla bağlayın, karşı cihazda USB hata ayıklamayı açın, "OTG ile ADB Bağlan"a basın, karşı cihazdaki onayı verin.
- **İkinci Xiaomi (Fastboot):** OTG kablosuyla bağlayın, telefonu fastboot moduna alın, uygulama USB izni ister.

## Bu sürümde olmayanlar
- Sparse imaj ve `super` flaşlama (imaj, cihazın max-download-size limitini aşamaz)
- EFS geri yükleme (şimdilik yalnızca yedekleme; root gerekir)

Kod derlenerek test edilmedi.

## Sideload
Karşı cihazı Recovery'de "ADB ile yükle" moduna alın, OTG ADB ile bağlanın, Flaş sekmesinden zip seçip başlatın.

## Telefondan derleme (GitHub Actions)
1. GitHub'da boş bir depo açın, bu klasörün içeriğini yükleyin (`.github` klasörü dahil).
2. Depoda Actions sekmesi → "Build APK" → Run workflow.
3. İş bitince sayfanın altındaki "Artifacts" bölümünden `XiaomiProTool-debug-apk` dosyasını indirin, zip'ten çıkan APK'yı kurun (bilinmeyen kaynaklara izin verin).

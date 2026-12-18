# Tlph10cu Destek Asistanı — APK Hazır Kurulum Paketi

Bu paket, **Tlph10cu Destek Asistanı** uygulamasını Android telefon ve tabletlerde çalışacak `.apk` dosyasına dönüştürmeniz için Capacitor tabanlı hazır proje dosyalarını içerir.

## Yöntem 1: Bilgisayarınıza Android Studio Kurmadan (GitHub Actions)
1. GitHub'da yeni bir (private veya public) repo oluşturun.
2. Bu ZIP içindeki tüm dosyaları (gizli `.github/workflows/build-apk.yml` klasörü dahil) repoya yükleyin.
3. GitHub'da **Actions** sekmesine girin → **Build Tlph10cu Android APK** işleminin tamamlanmasını bekleyin (~3-5 dk).
4. İşlem bitince sayfanın altındaki **Artifacts** bölümünden `tlph10cu-destek-asistani-apk` dosyasını indirin ve içindeki `app-debug.apk` dosyasını Android tablet/telefonlarınıza kurun.

## Yöntem 2: Bilgisayarınızda Yerel Derleme (Node.js + Android Studio)
1. Klasörde terminal açın ve sırasıyla çalıştırın:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
2. Android Studio açıldığında:
   - Mikrofon izni için `android/app/src/main/AndroidManifest.xml` dosyasına `<uses-permission android:name="android.permission.RECORD_AUDIO" />` ekleyin.
   - Üst menüden **Build → Build Bundle(s) / APK(s) → Build APK(s)** seçerek APK dosyanızı alın.

## Önemli Notlar (Canlı Kullanım İçin)
- İlk yönetici giriş şifresi/PIN kodu: **1234**. Giriş yaptıktan sonra **Yönetici Paneli → Şifre Ayarları** sekmesinden dilediğiniz şifreye değiştirebilirsiniz.
- Tamamen arka planda otomatik WhatsApp Business mesaj gönderimi için **Meta WhatsApp Business Cloud API** entegrasyonu, Google ile gerçek oturum/kişi senkronizasyonu için **Firebase / Google OAuth** kurulumu gerekir.

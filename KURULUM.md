ÇEK – SİPARİŞ TOPLAMA | TELEFONDAN APK OLUŞTURMA

Bu proje son HTML uygulama sürümünü Android WebView içine yerleştirir. Uygulama içeriği yerel dosyadan açılır; internet izni gerekmez.

APK'yı bilgisayarsız oluşturmak için GitHub Actions kullanılır:
1. Telefonda github.com adresinden ücretsiz bir GitHub hesabı açın / oturum açın.
2. + menüsünden New repository seçin. Adı CekSiparis olsun ve Public veya Private seçin.
3. Bu ZIP'i telefona çıkarın. İçindeki CekAndroid klasörünün İÇERİĞİNİ GitHub deposuna yükleyin. .github klasörünün de yüklendiğinden emin olun.
4. Depoda Actions sekmesine girin. İlk kez sorarsa I understand my workflows, go ahead and enable them seçin.
5. Build Çek APK iş akışını seçip Run workflow düğmesine basın.
6. İşlem tamamlandığında çalışan işlemin sayfasına girin. Artifacts bölümünden Cek-Siparis-Toplama-APK dosyasını indirin.
7. ZIP'i telefonda açın, app-debug.apk dosyasına dokunup yükleyin. Android bilinmeyen uygulama izni isterse yalnızca kullandığınız dosya yöneticisi/tarayıcı için izin verin.

Notlar:
- Bu ZIP APK değil, APK'yı GitHub'ın bulutunda derlemek için kaynak projedir.
- GitHub Actions ücretsiz kullanım limitleri ve hesap doğrulaması GitHub tarafından belirlenir.
- Uygulama verileri cihazda yerel saklanır. HTML sürümündeki mevcut kayıtları APK'ya otomatik aktarmak garanti değildir; geçişten önce uygulama içinden yedek alın ve APK'da geri yükleme özelliğini kullanın.

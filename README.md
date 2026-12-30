# Personal Control Center 2.5.0

Windows x64 · [PCC 2.5.0 sürüm notları](https://github.com/TheNewZ09/PCC-Updates/releases/tag/v2.5.0) · [2.5.0.zip dosyasını indir](https://github.com/TheNewZ09/PCC-Updates/releases/download/v2.5.0/2.5.0.zip)

**Akış** ile mat renkler, ana menüde hareketli vurgu ve yönlü sekme geçişleri eklendi. Kayıtlı arka planın varsa **Kontrol → Görünüm → Arka plan → Akış** seçip görünümü kaydet. Aynı bölümde animasyonları yavaşlatabilir veya kapatabilirsin.

Önceki sürümler · [PCC 2.4.0](https://github.com/TheNewZ09/PCC-Updates/releases/tag/v2.4.0) · [PCC 2.0.1](https://github.com/TheNewZ09/PCC-Updates/releases/tag/v2.0.1) · [PCC 2.0.0](https://github.com/TheNewZ09/PCC-Updates/releases/tag/v2.0.0)

## Mevcut sunucuyu güncelle

Verilerini yedekle. PCC’de **Ayarlar → Güncelleme Merkezi** bölümünü aç. Güncellemeleri denetle ve 2.5.0 sürümünü seç. Sunucu sahibi kurulum için onay verir. Çevrimdışı bilgisayarlar bir sonraki bağlantıda güncellemeyi denetleyebilir.

Varsayılan kanal adresi [channel.json](https://raw.githubusercontent.com/TheNewZ09/PCC-Updates/main/channel.json) dosyasıdır. Özel bir kanal seçtiysen varsayılan kanala dön. Eski istemcide **Yayın kanalı seç · HTTPS…** komutunu kullanıyorsan onaydan önce yayıncı anahtarının parmak izini ayrı bir kaynaktan doğrula.

## Yeni kurulum

1. Windows x64 bilgisayarında Microsoft Edge WebView2 Runtime bulunduğunu kontrol et.
2. İndirdiğin arşivin SHA-256 değerini karşılaştır. PowerShell’de indirme klasöründe `Get-FileHash .\2.5.0.zip -Algorithm SHA256` komutunu kullanabilirsin.
3. PCC açıksa sistem tepsisinden tamamen kapat. Arşivin tamamını boş ve yazılabilir bir klasöre çıkar.
4. **PersonalControlCenter.exe** dosyasını çalıştır. İlk kurulumda kurtarma bilgilerini güvenli bir yerde sakla.

**2.5.0.zip SHA-256**

```text
217a3605a2828f98886167e314de59bd89c9d04e0c835ec1dcfa199e6c488c78
```

PCC’nin güncelleme aracı paket imzasını ve özetini denetler. Windows çalıştırılabilir dosyaları Authenticode imzası taşımaz. Bu depo yalnızca dağıtım dosyalarını ve kanal bilgilerini içerir.

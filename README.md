# Personal Control Center 2.6.0

Windows x64 · [PCC 2.6.0 sürüm notları](https://github.com/TheNewZ09/PCC-Updates/releases/tag/v2.6.0) · [2.6.0.zip dosyasını indir](https://github.com/TheNewZ09/PCC-Updates/releases/download/v2.6.0/2.6.0.zip)

**Atlas** ana ekranı araçları altı kategoride toplar. Dört favorini seçebilir, araçlara klavyeyle arayarak ulaşabilir ve profil fotoğrafını kare kırparak ekleyebilirsin. Beyaz, Mat Koyu, Orman, Lavanta ve Kum temaları arasından seçim yapabilirsin.

Önceki sürümler · [PCC 2.5.0](https://github.com/TheNewZ09/PCC-Updates/releases/tag/v2.5.0) · [PCC 2.4.0](https://github.com/TheNewZ09/PCC-Updates/releases/tag/v2.4.0) · [PCC 2.0.1](https://github.com/TheNewZ09/PCC-Updates/releases/tag/v2.0.1) · [PCC 2.0.0](https://github.com/TheNewZ09/PCC-Updates/releases/tag/v2.0.0)

## Mevcut sunucuyu güncelle

Verilerini yedekle. Sunucu bilgisayarında **Ayarlar → Güncelleme Merkezi** bölümünü aç. Güncellemeleri denetle ve **Güncelle · 2.6.0** düğmesine bas. 2.5.0’dan geçerken sunucu sahibi PIN’i son kez istenir. 2.6.0 kurulduktan sonra eşleştirilmiş yerel sunucu sahibi oturumunda sonraki güncellemeleri ek PIN girmeden başlatabilirsin.

Varsayılan kanal adresi [channel.json](https://raw.githubusercontent.com/TheNewZ09/PCC-Updates/main/channel.json) dosyasıdır. Özel bir kanal seçtiysen varsayılan kanala dön. Eski istemcide **Yayın kanalı seç · HTTPS…** komutunu kullanıyorsan onaydan önce yayıncı anahtarının parmak izini ayrı bir kaynaktan doğrula.

## Yeni kurulum

1. Windows x64 bilgisayarında Microsoft Edge WebView2 Runtime bulunduğunu kontrol et.
2. İndirdiğin arşivin SHA-256 değerini karşılaştır. PowerShell’de indirme klasöründe `Get-FileHash .\2.6.0.zip -Algorithm SHA256` komutunu kullanabilirsin.
3. PCC açıksa sistem tepsisinden tamamen kapat. Arşivin tamamını boş ve yazılabilir bir klasöre çıkar.
4. **PersonalControlCenter.exe** dosyasını çalıştır. İlk kurulumda kurtarma bilgilerini güvenli bir yerde sakla.

**2.6.0.zip SHA-256**

```text
89706f70dc7c6345ee90d2be406ad304984326f07869708f883bcb522f340939
```

PCC’nin güncelleme aracı paket imzasını ve özetini denetler. Windows çalıştırılabilir dosyaları Authenticode imzası taşımaz. Bu depo yalnızca dağıtım dosyalarını ve kanal bilgilerini içerir.

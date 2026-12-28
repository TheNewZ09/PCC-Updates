# Personal Control Center 2.0.1

Windows x64 · [PCC 2.0.1 sürüm notları](https://github.com/TheNewZ09/PCC-Updates/releases/tag/v2.0.1) · [2.0.1.zip dosyasını indir](https://github.com/TheNewZ09/PCC-Updates/releases/download/v2.0.1/2.0.1.zip)

2.0.1, sol üstteki ikinci PCC yazısını kaldırır. [PCC 2.0.0](https://github.com/TheNewZ09/PCC-Updates/releases/tag/v2.0.0) sürümü de indirilebilir.

## Mevcut sunucuyu güncelle

Verilerini yedekle. PCC’de **Ayarlar → Güncelleme Merkezi** bölümünü aç. Güncellemeleri denetle ve 2.0.1 sürümünü seç. Sunucu sahibi kurulum için onay verir. Çevrimdışı bilgisayarlar bir sonraki bağlantıda güncellemeyi denetleyebilir.

Varsayılan kanal adresi [channel.json](https://raw.githubusercontent.com/TheNewZ09/PCC-Updates/main/channel.json) dosyasıdır. Özel bir kanal seçtiysen varsayılan kanala dön. Eski istemcide **Yayın kanalı seç · HTTPS…** komutunu kullanıyorsan onaydan önce yayıncı anahtarının parmak izini ayrı bir kaynaktan doğrula.

## Yeni kurulum

1. Windows x64 bilgisayarında Microsoft Edge WebView2 Runtime bulunduğunu kontrol et.
2. İndirdiğin arşivin SHA-256 değerini karşılaştır. PowerShell’de indirme klasöründe `Get-FileHash .\2.0.1.zip -Algorithm SHA256` komutunu kullanabilirsin.
3. PCC açıksa sistem tepsisinden tamamen kapat. Arşivin tamamını boş ve yazılabilir bir klasöre çıkar.
4. **PersonalControlCenter.exe** dosyasını çalıştır. İlk kurulumda kurtarma bilgilerini güvenli bir yerde sakla.

**2.0.1.zip SHA-256**

```text
762abdab39c0eccc9f19b2a9537132217042192bcfdf1d77653a08a8ddb7f5c1
```

PCC’nin güncelleme aracı paket imzasını ve özetini denetler. Windows çalıştırılabilir dosyaları Authenticode imzası taşımaz. Bu depo yalnızca dağıtım dosyalarını ve kanal bilgilerini içerir.

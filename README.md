# Personal Control Center

Windows x64 güncelleme kanalı · [Tüm sürümler](https://github.com/TheNewZ09/PCC-Updates/releases)

## Güncellemeleri aç

PCC 0.71.0 ve sonraki sürümlerde **Ayarlar → Güncelleme Merkezi** bölümünden denetle. Bu kanal varsayılan olarak tanımlıdır.

PCC 0.70.0 kullanıyorsan önce kişisel verilerini yedekle. Windows sistem tepsisinde PCC’ye sağ tıkla ve **Yayın kanalı seç · HTTPS…** seçeneğini aç. Şu adresi yapıştır.

```text
https://raw.githubusercontent.com/TheNewZ09/PCC-Updates/main/channel.json
```

Açık anahtarın SHA-256 parmak izini yayıncıdan ayrı olarak aldığın değerle karşılaştır. Eşleşiyorsa kanalı onayla ve güncelleme bildirimindeki **Güncelle** düğmesini kullan. Bir sonraki sürümü yükleyebilmek için önce [0.71.0](https://github.com/TheNewZ09/PCC-Updates/releases/tag/v0.71.0) sürümüne geç.

## Yeni kurulum

[Sürümler](https://github.com/TheNewZ09/PCC-Updates/releases) sayfasındaki sürüm numaralı ZIP dosyasını indir. Tüm dosyaları boş, yazılabilir bir klasöre çıkar. Güncel WebView2 ile `PersonalControlCenter.exe` dosyasını başlat. Eski uygulamayı önce tepsiden tamamen kapat.

Uygulama her güncellemede yayın imzasını ve paket özetini denetler. Windows çalıştırılabilir dosyaları Authenticode imzası taşımıyor. Kaynağı doğrulayamıyorsan kurulumu durdur.

Bu depo, güncelleme kanalı bilgilerini ve dağıtım dosyalarını içerir. İlk geçiş için 0.71.0 paketi burada da saklanır.

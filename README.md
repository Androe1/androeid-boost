<div align="center">

<img src="gorsel/afis.svg" alt="Androeid Boost" width="100%">

[![Sürüm](https://img.shields.io/github/v/release/Androe1/androeid-boost?label=s%C3%BCr%C3%BCm&style=for-the-badge&color=c6f432&labelColor=0a0a0a)](https://github.com/Androe1/androeid-boost/releases/latest)
[![İndirme](https://img.shields.io/github/downloads/Androe1/androeid-boost/total?label=indirme&style=for-the-badge&color=ff4fa3&labelColor=0a0a0a)](https://github.com/Androe1/androeid-boost/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-4f7cff?style=for-the-badge&labelColor=0a0a0a)
![Rust](https://img.shields.io/badge/yaz%C4%B1ld%C4%B1%C4%9F%C4%B1%20dil-Rust-9b6bff?style=for-the-badge&labelColor=0a0a0a)

**Oyunun neden kastığını bulur, ayarları dener, farkı sana sayıyla gösterir.**<br>
Yaptığı her değişiklik geri alınır.

### [Windows için indir](https://github.com/Androe1/androeid-boost/releases/latest/download/androeid-boost.exe)

<img src="gorsel/tanitim.webp" alt="Açılış, ana sayfa, oyun karnesi ve FPS ölçer" width="92%">

</div>

<img src="gorsel/cizgi.svg" alt="" width="100%">

## Kasma dedektifi

FPS Ölçer oyunu 60 saniye izler, sonra nedeni söyler: kare sınırına mı takıldın, oyun zayıf ekran kartında mı açıldı, bellek mi bitti, arkada bir program mı çalışıyor. Akıcılığı ve yaklaşık tuş gecikmesini de yazar.

<div align="center"><img src="gorsel/olcer.webp" alt="FPS Ölçer ve kasma dedektifi" width="80%"></div>

## Her oyunun karnesi

FPS, ping, ısı ve takılma anları tek çizgide durur. Bir oyunda FPS düşerse, son oyundan beri bilgisayarında neyin değiştiğini de gösterir.

<div align="center"><img src="gorsel/karne.webp" alt="Oyun Karnesi" width="80%"></div>

## Oyun Modu

Oyun açılınca kendiliğinden başlar, bilgisayarın gücünü oyuna ayırır. Oyun kapanınca hepsini geri alır. Her oyuna ayrı profil verebilirsin.

<div align="center"><img src="gorsel/oyunmodu.webp" alt="Oyun Modu" width="80%"></div>

<img src="gorsel/cizgi.svg" alt="" width="100%">

## Sende işe yarayanı bulur

Aynı ayar bir bilgisayarı hızlandırır, diğerini yavaşlatır.

| | |
|---|---|
| **Akıllı Ayar** | Sen oynarken etkenleri açıp kapatır, kareleri ölçer, yalnız fark yaratanı tutar. 4 dakika sürer. |
| **Otomatik Pilot** | Aynı denemeyi günlere yayar, sonucu her oyun için ayrı biriktirir. Sen açmadıkça kapalıdır. |
| **Oyun İçi Ayar** | Oyunun menüsünde neyi kısman gerektiğini, etkisi büyük olandan başlayarak sıralar. |

<div align="center"><img src="gorsel/oyunici.webp" alt="Oyun İçi Ayar" width="80%"></div>

## Dahası

- **Bilgisayar Röntgeni:** sürücü, disk, Wi-Fi ve Windows kayıtlarındaki sorunları okur
- **Ağ ve Ping:** en yakın oyun sunucusunu ölçer, ping sıçramasının evden mi sağlayıcıdan mı geldiğini arar
- **Roblox sayfası:** kare sınırı ve ekran kartı seçimi, yalnız Roblox'un izin verdiği ayarlarla
- **Engel Aşma:** site adına bakan engelleri aşar. VPN değildir, IP adresin değişmez. Şimdiye dek tek bir internet hattında denendi
- **Temizlik, başlangıç programları, bellek, fare ve klavye ayarları**
- **Geri Al:** her değişikliği tek tek ya da hepsini birden eski hâline döndürür

## Bilerek yapmadıkları

RAM'i sürekli temizlemez, Defender'ı kapatmaz, kayıt defteri "temizlemez", hız aşırtmaz. Nedenleri uygulamanın içinde yazar. Oyun dosyalarına, oyunun belleğine ve hile korumasına da dokunmaz.

<div align="center"><img src="gorsel/yanlislar.webp" alt="Bilinen Yanlışlar" width="80%"></div>

<img src="gorsel/cizgi.svg" alt="" width="100%">

## Kaç FPS kazandırır?

Bilgisayarına bağlı; hiç fark çıkmayabilir. Kendin gör:

1. Ayarlara dokunmadan oyunda 3 ölçüm al.
2. Ana sayfadan **Önerilenleri aç** de, istenirse bilgisayarı yeniden başlat.
3. Aynı yerde 3 ölçüm daha al. Uygulama ikisini karşılaştırır.

## Kurulum

1. [androeid-boost.exe dosyasını indir](https://github.com/Androe1/androeid-boost/releases/latest/download/androeid-boost.exe), kalıcı bir klasöre koy ve aç.
2. Windows "bilgisayarınızı korudu" derse **Ek bilgi → Yine de çalıştır** de. Dosyanın ücretli yayıncı sertifikası olmadığı için sorar.
3. Yönetici izni ister; FPS ölçümü ve güç ayarları bu izinle çalışır.

Antivirüsün dosyayı engellerse antivirüsünü kapatma. Yazdığı tehdit adını [buradan bildir](https://github.com/Androe1/androeid-boost/issues).

Silmeden önce **Geri Al → Hepsini geri al** de.

## Gizlilik

Ölçümlerin ve oyun kayıtların yalnız senin bilgisayarında durur, hiçbir yere gönderilmez. İnternete şunlar için çıkar:

| Ne zaman | Nereye, neden |
|---|---|
| Yeni sürüme bakarken | GitHub'daki sürüm dosyasına |
| Ping izlerken | 1.1.1.1 adresine ve bağlı olduğun oyun sunucusuna |
| Hat ölçümünü başlatırsan | Cloudflare hız testine; yüklenen veri yalnız sıfırlardan oluşur |
| Oyun sunucusu ararken | Steam'in sunucu listesine; Roblox sunucusunun şehri için ipinfo.io'ya |
| Engel Aşma açıkken | Site adreslerini Google ve Cloudflare'e sorar, sonra siteye bağlanır |

<div align="center"><sub>Ekranlardaki oyun, FPS ve bilgisayar bilgileri örnektir, kazanç sözü değildir. Müzik çalarım: <a href="https://github.com/Androe1/androeid-music">Androeid Music</a>.</sub></div>

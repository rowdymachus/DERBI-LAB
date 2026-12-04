# DERBİ LAB · Football Manager Lite

Arkadaşlarınla aynı transfer bütçesiyle kadro kur, taktiğini gizlice seç, maçı canlı izle.
İlk 5 galibiyeti alan seriyi kazanır.

## Nasıl oynanır

1. Bütçeyi seç, ilk 11'ini kur (2.000'den fazla gerçek oyuncu, 2026/27 sezonu).
2. 14 taktik arasından 3 tanesini seç. Her taktiğin güçlü ve zayıf olduğu bir karşılığı var.
3. Düdüğü çal: maç sahada animasyonla, dakika dakika oynanır.
4. İlk 5 galibiyete ulaşan takım seriyi kazanır. Beraberlikler sayılmaz.

## Online oyna

- **Online oyna → Oda kur** ile 5 harfli bir oda kodu alırsın. Sen Takım A olursun.
- Arkadaşın **Odaya katıl** ile kodu girer ve Takım B olur. Sonra gelenler izler.
- Herkes sadece kendi kadrosunu değiştirebilir. Taktikler düdük çalana kadar rakipten gizlidir.
- Mesajlar herkese açık bir MQTT aktarma sunucusundan geçer (önce broker.emqx.io, olmazsa HiveMQ ve Mosquitto). Doğrudan bağlantı gerekmediği için mobil veride ve CGNAT arkasında da çalışır.
- Sunucu herkese açık: oyun verisi dışında özel bir şey göndermeyin.
- Oda, kuran kişi sayfayı açık tuttukça yaşar. Telefonda ev sahibi uygulamadan çıkarsa bağlantı kopabilir; geri dönünce kendiliğinden toparlanır.
- Hiçbir şey çalışmazsa **Kodla paylaş** ile kadro kodlarını WhatsApp'tan gönderip oynayabilirsiniz.
- Kendi sunucunla denemek için: `?mqtt=wss://sunucu:port/mqtt`

## Ses ve efektler

- Bütün sesler tarayıcıda kodla üretilir (tribün uğultusu, hakem düdüğü, top vuruşu, gol patlaması, korna, fanfar). Dosya indirilmez.
- Sağ üstteki 🔊 düğmesi sesi kapatır, seçim hatırlanır. Tarayıcılar ilk dokunuştan önce ses çalmaz.
- Maç açılışı, gol sarsıntısı ve konfeti, maç sonu kartı, şampiyonluk havai fişekleri. Telefonda gollerde titreşim.
- Sistemde "hareketi azalt" açıksa animasyonlar kapanır.

## Uygulama olarak yükle

Telefonda tarayıcının menüsünden **Ana ekrana ekle**, bilgisayarda Chrome'daki **Uygulamayı yükle** düğmesi.

## Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Oyunun tamamı (veri, motor, arayüz tek dosyada) |
| `manifest.webmanifest`, `icons/` | Uygulama simgesi ve yükleme bilgisi |
| `sw.js` | Sayfayı internetsiz de açabilmek için önbellek |

## Veri notu

Kulüpler 2026 yaz transfer dönemine göre güncellendi. En değerli oyuncuların piyasa değerleri
Transfermarkt'ın 2026 sonbahar güncellemelerinden (haber kaynakları üzerinden) alındı; diğer değerler
yaklaşık tahmindir. OVR puanları oyun dengesi için hazırlanmış tahmini puanlardır, resmi reyting değildir.
Formalar kulüp renklerinden çizilir; logo veya oyuncu fotoğrafı kullanılmaz.

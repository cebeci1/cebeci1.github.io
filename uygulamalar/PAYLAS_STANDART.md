# ZaiC "Paylaş" standardı (zorunlu, tüm uygulamalar)

Kullanıcı kararları: 6.12.2026 (paylaşımda yazı/bağlantı + o anki ekranın resmi), 19.12.2026 (her uygulamada paylaş düğmesi; tüm projelere kalıcı).

## Nerede
- Ana ekranda (köşede Juicy ikon düğme, yeşil) ve ana içerik ekranında (oyunlarda oyun tahtası/oyun ekranı).
- Çevrim içi oyunu olanlarda bekleme odasında "Kodu Paylaş" (oda kodu + mağaza bağlantısı).

## Ne paylaşılır
- Yazı: uygulama adı — kısa tanım (uygulamanın tüm dillerinde) + "📱 Google Play'den indirin:" satırı + Play bağlantısı
  `https://play.google.com/store/apps/details?id=<paket>`.
- Ekran resmi: o anki ekran (PNG). Resim alınamazsa yalnız yazı.
- Paylaşım menüsü sistemin kendi menüsüdür (WhatsApp, e-posta, Telegram vb. kendiliğinden çıkar).

## Flutter kurulumu
- Paketler: `share_plus` (13.x API: `SharePlus.instance.share(ShareParams(text:, subject:, files: [XFile(...)]))`;
  eski 10.x'te `Share.share` / `Share.shareXFiles`), `path_provider`.
- Kök: `MaterialApp.builder` içinde `RepaintBoundary(key: screenShotKey, child: w!)`.
- Yardımcı: `shareWithScreen(text, subject:)` — iki kare bekle, `RenderRepaintBoundary.toImage(pixelRatio)`,
  geçici klasöre PNG yaz, yazı + dosya ile paylaş; hata olursa yalnız yazı.
- Örnekler: Shahid `lib/shared/services/screen_share.dart` (+ isteğe bağlı `share_nudge.dart`: nazik hatırlatma şeridi),
  Âriflerin Yolu `lib/share.dart` (shareApp, shareRoom).
- "Google Play'den indirin" çevirileri: Shahid `strings_hajj.dart` → `shareStoreLine` (24 dil) + Âriflerin Yolu i18n `shareStore` (30 dil).

## Web uygulamaları
- `navigator.share({title, text, url})` varsa onu kullan; yoksa WhatsApp (`https://wa.me/?text=`) ve e-posta (`mailto:`) bağlantıları.

# ZaiC "Diğer Uygulamalarım" standardı (zorunlu, tüm uygulamalar)

Kullanıcı kararı 19.12.2026: her ZaiC uygulamasında (Play oyunları/uygulamaları ve web uygulamaları)
"Diğer Uygulamalarım" bölümü bulunur. Tek ortak liste vardır; uygulamalar onu internetten okur.

## Ortak liste
- Adres: https://cebeci1.github.io/uygulamalar.json (depo: `E:\github_by_z\cebeci1.github.io`, herkese açık; buraya KOD konmaz).
- İkonlar: `uygulamalar/<ad>.png` (128×128). Bu dosya: `uygulamalar/STANDART.md`.
- Alanlar: `id` (paket adı ya da `web.<ad>`), `name` (metin ya da {tr,en,…}), `url` (https), `icon` (isteğe bağlı),
  `emoji` (ikon yoksa), `color` (coral|gold|aqua|grape|mint), `show` (false = gizli: kapalı test vb.), `desc` ({tr,en,…}).
- Yeni uygulama çıkınca / kapalı testten üretime geçince YALNIZ bu dosya güncellenir (show:true), push edilir;
  uygulamalara yeni sürüm gerekmez. Açıklamalar uydurulmaz: projenin README/mağaza metninden alınır.
- Bionluk ilanı listeye girmez (kullanıcı kararı).

## Her uygulamada kurulacaklar
1. Listeyi `fetch` ile oku (6 sn zaman aşımı, `cache: no-cache`); hata/çevrimdışı → uygulama içi küçük yedek liste.
2. Filtre: `show !== false`, kendi `id`'si hariç, yalnız `https://` bağlantılar.
3. Ekran: Juicy/Candy stilinde düğmeler (gradyan + 3D kenar + cam parlaması), solda ikon (yoksa emoji),
   üstte ad, altta kısa açıklama; dil: cihaz dili → en → tr.
4. Ana menüde "Uygulamalarım" düğmesi (+ 3 metin anahtarı: düğme, başlık, "Yükleniyor…"; uygulamanın tüm dillerinde).
5. Açma: Play bağlantısı (`play.google.com/store/apps/details?id=X`) Android'de `market://details?id=X`
   paketi `com.android.vending` olan Intent ile açılır (yoksa https). Web bağlantıları dış tarayıcıda.
   (Samsung'da "Şununla aç: Galaxy Store / Play Store" çıkması da kabul edilir.)
6. Geri tuşu bu ekrandan ana menüye döner.
7. Cihazda doğrula (liste geldi mi, ikonlar, Play ve web bağlantısı açılıyor mu); yeni sürüm numarasıyla yayınla.

## Teknolojiye göre
- Capacitor/web (örnek: `E:\github_by_z\ISIK_DAMLASI`): `src/core/otherApps.ts`, `src/scenes/AppsScene.ts`,
  `android/.../PlayStorePlugin.java` (MainActivity'de `registerPlugin`), `@capacitor/app-launcher` web için.
- Flutter: `http` ile liste, `url_launcher` (`market://details?id=` → olmazsa https, `LaunchMode.externalApplication`),
  Juicy widget dosyasındaki düğmeler.
- Web uygulamaları: sayfa altında/menüde aynı liste, `target="_blank" rel="noopener"`.

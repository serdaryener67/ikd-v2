# IKD v2 · İnsta Kaydedilen Düzenleyicisi

V2 yeniliği: küre yerine **nöron ağı**. Her kategori bir iplik demeti, ayrılan kayıtlar altın ışık, bekleyenler ortadaki düğümde döner.
Sağ taraftaki düğmeler: `+` / `−` yakınlaştır, **biçim** (Düğüm, Dataism, Fiber), **büyüt** (tam ekran).
Sürükle: her yöne 360° çevir. Çift tık: başlangıç açısı. Işığa dokun: o kaydı aç.

## 1. GitHub'a yükle (güncelleme)

1. Önce eski sürümde **Yedek** düğmesine bas, yedeği indir (sadece güvenlik için).
2. github.com'da `insta-kaydedilenler-duzenleyicisi` deposunu aç.
3. **Add file → Upload files** de.
4. Bu klasördeki şu dosyaları sürükle: `index.html`, `sw.js`, `manifest.json` (eskilerin üstüne yazılır).
5. Altta **Commit changes** de.
6. 1-2 dakika bekle, siteyi aç, **Ctrl + Shift + R** ile yenile.

Kayıtların ve ayırmaların silinmez: aynı adres, aynı tarayıcı verisi.
**Tarayıcı verisini (site verisini) silme**, ayırmaların gider.

## 2. Bilgisayara kur (Windows)

Chrome ya da Edge ile:

1. Siteyi aç.
2. Üstte turuncu **Uygulama olarak kur** düğmesi çıkar. Bas, **Yükle** de.
   (Düğme çıkmazsa: adres çubuğunun sağındaki **bilgisayar + ok** simgesine bas. Edge'de: **⋯ → Uygulamalar → Bu siteyi uygulama olarak yükle**.)
3. IKD artık Başlat menüsünde ve masaüstünde. Kendi penceresinde açılır, görev çubuğuna sabitlenebilir.
4. Kaldırmak için: Ayarlar → Uygulamalar → IKD → Kaldır.

Neden .exe değil: kurulan uygulama siteyle aynı veriyi kullanır, ayırmaların içinde hazır gelir ve her güncellemede kendini yeniler.
Ayrı bir .exe kendi boş verisiyle açılırdı, her sürümde yeniden kurulum gerekirdi.

## 3. Android (sonraki adım)

Aynı pipeline: GitHub Pages adresi → PWABuilder → imzalı APK.

## Güncelleme kuralı

Her dosya değişikliğinde `sw.js` içindeki `CACHE_NAME` bir artar. Şu an: `ikd-v2-1`.

Yeni repo (ör. `ikd-v2`) olarak da yüklenebilir: aynı GitHub hesabındaki tüm Pages siteleri aynı tarayıcı verisini paylaşır, ayırmaların orada da görünür.

# Otomatik Ders Stüdyosu — Mobil Kurulum (PWA) Rehberi

Bu klasör yayına hazır bir **PWA (Progressive Web App)** paketidir. Tek bir ücretsiz HTTPS bağlantısına yüklediğinde Android ve iPhone'a uygulama gibi kurulur ve ilk açılıştan sonra çevrimdışı da açılır.

## Paket İçeriği
- `index.html` — Mobil uyumlu ana uygulama
- `manifest.json` — Uygulama adı, renkleri ve ikon ayarları
- `service-worker.js` — Çevrimdışı önbellek yöneticisi
- `icons/icon-192.png` ve `icons/icon-512.png` — Uygulama ikonları

## 1. Ücretsiz Yayına Alma (3 Seçenek)

### Seçenek A — Netlify Drop (En Hızlı, ~1 dk)
1. [app.netlify.com/drop](https://app.netlify.com/drop) adresine gir.
2. Zip'ten çıkardığın klasörü sürükleyip bırak.
3. Netlify sana `https://....netlify.app` linki verecek.

### Seçenek B — GitHub Pages
1. GitHub'da yeni bir repo oluştur ve bu klasördeki dosyaları yükle.
2. **Settings → Pages → Source: Deploy from a branch (`main` / `/root`)** seç.
3. Oluşan `https://kullanici.github.io/repo/` linkini aç.

### Seçenek C — Vercel
1. [vercel.com](https://vercel.com) üzerinde projeyi içe aktar (Framework: *Other*).
2. **Deploy** butonuna bas ve oluşan `https://....vercel.app` linkini kullan.

## 2. Telefona Yükleme
- **Android (Chrome):** Linki aç → üst menüdeki **📲 Telefona Yükle** butonuna bas (veya Chrome menüsü `⋮` → *Uygulamayı yükle* / *Ana ekrana ekle*).
- **iPhone (Safari):** Linki Safari'de aç → alttaki **Paylaş** ikonuna dokun → *Ana Ekrana Ekle* → *Ekle*.

## 3. İsteğe Bağlı: Doğrudan Android APK
Siteyi yayına aldıktan sonra [pwabuilder.com](https://www.pwabuilder.com/) adresine HTTPS linkini yapıştırarak imzalı `.apk` / `.aab` paketi oluşturabilirsin.

# GÖREVİM 🦫

Çalışkan kunduz maskotlu, açık temalı **görev yönetimi uygulaması** — tek dosyalık PWA.
Telefona ana ekrana kurulur, **internet olmadan tam çalışır**, veriler yalnızca kullanıcının
kendi **özel GitHub deponda** (`gorevim-data`) durur.

## Özellikler
- ⏱️ Kısa vadeli (tarihli) ve 🌱 uzun vadeli (bitişsiz) görev tipleri
- 📊 Görev + alt görev bazında **ilerleme notları** (tarih damgalı günlük)
- 📈 Yatay tamamlanma çubukları (manuel) + ana ekranda **donut durum grafiği**
- 🔔 Görev başına birden çok, düzenlenebilir hatırlatma; tekrarlayan görevler (gün/hafta/ay)
- 📋 Otomatik **haftalık & aylık durum raporu** (paylaş / metin indir)
- 📅 Takvim görünümü, #etiket/filtre, 🗄️ arşiv, 💾 JSON yedek al / geri yükle
- 📎 Görev başına görsel ve dosya (PDF/Office) ekleme
- ☁️ GitHub senkron: değişiklikler ~6 sn sonra (internet varsa) otomatik olarak `data.json`
  olarak özel depona yüklenir; diğer cihaz **⬇️ GitHub'dan al** ile çeker (görev bazında
  `updatedAt` üstünlüğüyle birleştirilir)

## Kurulum
1. `index.html`, `manifest.webmanifest`, `sw.js` ve ikonları GitHub Pages'e serve edilir (bu repo).
2. Telefon/PC tarayıcısından site açılır → **Ana ekrana ekle / Uygulamayı yükle**.
3. Uygulama içi **Ayarlar → GitHub senkronizasyonu**: `kullanici/gorevim-data` + fine-grained/classic token girilir.

## Geliştirme
- Kaynak tek dosya: `index.html` (gömülü CSS+JS, framework yok).
- Veri şeması: `localStorage["gorevim.v1"]` → `{settings, tasks[]}`.
- Sunum: `python -m http.server` ile yerel önizleme; üretim = bu reponun Pages'i.

— 2026, Claude Code ile üretildi.

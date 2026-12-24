# Nöbet 66

Türkçe, anime tarzı antrenman oyunu. Kullanıcı set kaydeder, XP kazanır, özgün karakter Poyraz'ı E'den S rütbesine çıkarır. Arayüz dili Türkçe, hitap "sen".

## Çalıştırma
Derleme adımı ve bağımlılık yok. `python3 -m http.server 8000` ile aç, ya da index.html'e çift tıkla.

## Dosyalar
- `index.html`: iskelet, alt menü, pencereler (dialog)
- `style.css`: renk değişkenleri `:root` içinde, `.win` = "sistem penceresi". Zemin siyah, kutular kenarlıksız, ana düğme beyaz; kehribar (`--lamp`) yalnızca veride: yanan gece, XP, seri
- `img/`: yapay zekâyla üretilmiş görseller. `rank-0..5` (Poyraz, 864×1152), `boss-0..2`, `tower-off/on` (aynı kadraj, üst üste biner), `prog-ev/evd/salon`. `rank-4.jpg` şimdilik `rank-3` kopyası, gerçek görseli bekliyor
- `art.js`: `hero(rütbe)`, `beast(i)`, `tower(n, başlık)` görsel basar; hareketler ve kas haritası SVG çizimdir: `fig(figür, ekipman, hareketli, sınıf, ana kas)`, `body(renkFn)`, rütbe eşikleri `R`
- `data.js`: `EX` 114 hareket, `PR` hazır programlar, `MU` kaslar, `EQ` ekipman
- `app.js`: kurallar (`calc`, `muscles`), kayıt, ekranlar (`V` nesnesi), olaylar
- Script sırası önemli: art, data, app. Üçü aynı global alanı paylaşır.

## Kurallar
- Set 6 XP. Dakikayla ölçülen kardiyo dakika başı 2 XP, set başına en çok 60. 6 ve üzeri set ya da en az 40 XP'lik kardiyo +30 bonus verir. Hesap `finish()` içinde.
- Günlük antrenman XP sınırı 200. Rekor +15, en çok 3 tane.
- Antrenman yapılan ya da alışkanlıkların en az yarısı biten gün kulede bir pencere yanar, toplam 66. Kaçan gün yananı söndürmez.
- Haftalık canavar: canı 400 + 50 × rütbe, yenince +150 XP.
- Zor mod: boş geçen plan günü -30 XP. Mola modu seriyi korur. Dinlenme günü seriyi bozmaz.
- Kas rütbesi kiloya değil set sayısına bağlı: ana kas 10, yardımcı kas 4 puan. Bilerek böyle.

## Kayıt
- Tek nesne `S`, localStorage anahtarı `fener66` (eski ad, kayıtlar bozulmasın diye aynı). Alanlar: name, start, quests, log, hist (antrenmanlar), plan, rt (rutinler), cx (özel hareketler), cur (süren antrenman), pause, hard, rest, u (son değişiklik).
- XP, seri ve rütbe kaydedilmez, her seferinde `log` ve `hist`'ten hesaplanır.
- Hareket id'lerini (`bp`, `sq`...) değiştirme, eski kayıtlar onlara bağlı. Alan eklersen `up2()` içinde varsayılan ver.
- `connect()` yalnızca claude.ai içinde çalışır (`window.claude`). Dışarıda uygulama localStorage'a düşer.

## Dikkat
- Poyraz özgün bir karakter. Var olan anime karakterlerine benzetme, başka uygulamaların görsellerini kopyalama.
- Kullanıcıdan gelen her metin HTML'e girmeden `esc()` ile kaçırılır.
- 360px genişlikte yana taşma olmamalı, dokunma hedefleri en az 44px.

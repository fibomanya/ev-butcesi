# Ev Bütçesi Defteri — Android Kurulumu

Bu, tek dosyalık bağımsız bir web uygulaması. Claude Artifacts'e özel `window.storage`
yerine telefonun kendi tarayıcı hafızasını (`localStorage`) kullanır, yani **veriler
sadece kendi telefonunda, o tarayıcıda saklanır** — Claude hesabına bağlı değildir.

## En kolay yol: telefona indir ve aç
1. `ev-butcesi.html`, `manifest.json` ve `icon.svg` dosyalarını aynı klasöre
   (örn. **İndirilenler**) indir.
2. Telefonda bir dosya yöneticisiyle `ev-butcesi.html` dosyasına dokun, **Chrome ile aç**.
3. Chrome menüsünden (sağ üst ⋮) **"Ana ekrana ekle"** seçeneğine dokun.
   Artık ev ekranında normal bir uygulama gibi ikon görünür ve tam ekran açılır.

> Not: `manifest.json` ve `icon.svg` dosyaları, "Ana ekrana ekle" adımında düzgün
> ikon ve başlık görünmesi için gerekli — aynı klasörde olmaları yeterli, ayrıca bir
> şey yapmana gerek yok.

## Daha sağlam yol: ücretsiz hosting (isteğe bağlı)
Dosyayı `file://` yerine gerçek bir adresten (https://) açarsan Chrome'un "Yükle" / "Ana
ekrana ekle" davranışı daha stabil çalışır ve internetin olmadığında da (ilk açılıştan
sonra) daha güvenilir olur. Ücretsiz seçenekler:
- **GitHub Pages**: Üç dosyayı bir GitHub deposuna yükleyip Pages'i açman yeterli.
- **Netlify Drop** (netlify.com/drop): Klasörü sürükle-bırak, saniyeler içinde bir link verir.

Link elde ettikten sonra telefonda o linki Chrome'da aç → "Ana ekrana ekle".

## Önemli notlar
- İnternet bağlantısı gerekir çünkü uygulama React, Recharts ve Tailwind gibi
  kütüphaneleri ve Google Fonts'u internetten (CDN) yüklüyor. Tamamen çevrimdışı
  çalışmasını istersen haber ver, kütüphaneleri dosyanın içine gömüp tamamen
  offline çalışan bir sürüm de hazırlayabilirim.
- Veriler tarayıcı önbelleğini/verilerini temizlersen silinir. Düzenli olarak
  uygulamadaki **"CSV İndir"** butonuyla yedek almanı öneririm.
- Chrome dışında bir tarayıcı (Samsung Internet, Firefox vb.) da çalışır, ama
  "Ana ekrana ekle" adımları tarayıcıya göre küçük farklar gösterebilir.

# eneshopan-ai.github.io

Enes Hopan'ın iPhone uygulamaları için vitrin, destek ve gizlilik sayfaları. Derleme adımı olmayan saf statik site (HTML + CSS).

## Yapı
- `index.html`: ana vitrin (TR/EN)
- `<uygulama>/index.html`, `support.html`, `privacy.html`: her uygulamanın sayfaları (App Store'da bu adresler kullanıldığı için yolları değiştirmeyin)
- `404.html`: bulunamayan sayfa
- `_headers`: Cloudflare Pages güvenlik ve önbellek başlıkları

## Yayın
- **GitHub Pages:** `main` dalı, kök klasör → https://eneshopan-ai.github.io
- **Cloudflare Pages:** Workers & Pages → Create → Pages → Connect to Git → bu depo; Framework preset: `None`, Build command: boş, Build output directory: `/`. Her `main` push'unda otomatik yayınlanır, PR'lar için önizleme adresi oluşur.

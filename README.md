# Udemig Education — SCSS

Udemig Education eğitim sitesinin SCSS ile yeniden yazılmış hali.

![Site ekranı](docs/ekran.png)

## Neler var

- SCSS nesting (iç içe yazım)
- Modüler dosya yapısı (`_header.scss`, `_footer.scss` …)
- Değişkenler (`_variables.scss`) ve mixin yapısı (`_mixin.scss`)
- Responsive tasarım ve küçük JavaScript etkileşimleri

## Çalıştırma

`index.html` dosyasını tarayıcıda açman yeterli.

SCSS'i değiştirdikten sonra CSS'i yeniden üretmek için:

```bash
npx sass styles/style.scss styles/style.css --watch
```

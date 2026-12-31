# Kotki Dwa

Strona internetowa behawiorystki kotów &ndash; Natalia (PAZiA).

Strona jest dostępna pod adresem:
**https://wilawerek.github.io/kotkidwa/**

## Podgląd lokalny

```sh
python3 -m http.server 8000
```
Otwórz w przeglądarce: http://localhost:8000

## Publikacja

Strona to czysty HTML i CSS publikowany automatycznie przez GitHub Pages z gałęzi `main`. Aby opublikować zmiany:

```sh
git push origin main
```

## Logo

Źródłem logo jest `design/logo.svg`. Pliku `assets/logo.png` nie edytujemy ręcznie, tylko generujemy go z SVG:

```sh
rsvg-convert -w 2048 design/logo.svg -o /tmp/logo-big.png
magick /tmp/logo-big.png -alpha off -gravity center -crop 1840x1840+0+0 +repage \
  -resize 512x512 -strip +dither -colors 128 PNG8:assets/logo.png
```

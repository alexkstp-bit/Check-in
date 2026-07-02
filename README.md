# Check-in — Emocje w Tradingu

Statyczne narzędzie (jeden plik `index.html`, bez backendu, bez kluczy API, bez kosztów) pomagające traderom zatrzymać się i nazwać emocję przed decyzją tradingową. Oparte na modelu afektu (walencja × pobudzenie) użytym w badaniu Lo, Repina i Steenbargera (2005) o emocjach u day-traderów.

## Jak to działa

1. **Check-in** — trader wybiera jedną z 6 emocji ułożonych w koło (nawiązanie do modelu z badania), potem zaznacza, co się wydarzyło (duży zysk, seria strat, nuda itd.), i dostaje krótką, konkretną radę.
2. **Mój dziennik** — każdy zapisany wpis trafia do lokalnej historii w przeglądarce. Po kilku tygodniach trader widzi: najczęstszą emocję, jej najczęstszy wyzwalacz, wykres częstości i mapę ostatnich 14 dni.

Wszystko działa w 100% po stronie klienta — dane nigdy nie opuszczają przeglądarki użytkownika (localStorage), więc nie ma żadnych kosztów serwerowych ani potrzeby konfiguracji.

## Wdrożenie na GitHub Pages

1. Nowe repozytorium na GitHubie.
2. Wrzuć **wszystkie pliki z tego folderu** do repo (root): `index.html`, `manifest.json`, `sw.js`, oraz wszystkie pliki `icon-*.png`, `apple-touch-icon.png`, `favicon-32.png`. Struktura plików musi zostać płaska (nie w podfolderze), bo ścieżki w kodzie są względne.
3. Settings → Pages → branch `main`, folder `/ (root)` → Save.
4. Strona pojawi się pod `https://twoja-nazwa.github.io/nazwa-repo/`.

**Ważne:** GitHub Pages musi być pod HTTPS (jest domyślnie) — Service Worker i instalacja PWA nie działają po zwykłym HTTP.

## To jest teraz PWA (Progressive Web App)

Aplikację można zainstalować jak natywną apkę, bez żadnego sklepu:

- **Android (Chrome)** — po wejściu na stronę pojawi się przycisk „⬇ Zainstaluj aplikację" w nagłówku (albo opcja „Dodaj do ekranu głównego" w menu przeglądarki). Ikona trafia na ekran główny, aplikacja otwiera się w pełnym oknie, bez paska adresu.
- **iPhone (Safari)** — Safari nie pokazuje automatycznego przycisku instalacji (ograniczenie Apple), więc trzeba: przycisk „Udostępnij" → „Dodaj do ekranu początkowego".
- **Desktop (Chrome/Edge)** — ikona instalacji pojawia się w pasku adresu po prawej stronie.
- Działa też **offline** po pierwszym wejściu — dziennik i tak jest zapisywany lokalnie, a `sw.js` cache'uje samą aplikację.

## Uwaga

To narzędzie wspiera samoświadomość, nie jest terapią ani poradą finansową — strona zawiera odpowiednią notkę w stopce.

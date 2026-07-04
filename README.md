# Historia TRIAGE — PWA

## Co zawiera paczka
- `index.html` — aplikacja
- `manifest.webmanifest` — konfiguracja instalacji PWA
- `service-worker.js` — tryb offline
- `icons/` — ikony aplikacji
- `.nojekyll` — poprawne publikowanie plików statycznych w GitHub Pages

## Publikacja jednorazowa
1. Utwórz prywatne repozytorium GitHub.
2. Wgraj zawartość tej paczki, bez importów JSON i bez danych pacjentów.
3. W `Settings → Pages` ustaw `Deploy from a branch`, `main`, `/(root)`.
4. Otwórz stronę na telefonie, zainstaluj aplikację i przetestuj offline.
5. Wyłącz Pages albo usuń repozytorium.
6. Dopiero potem importuj dane historii TRIAGE.

## Dane
Aplikacja zapisuje historię w `localStorage` konkretnej przeglądarki/urządzenia. Eksport JSON zawiera dane pacjentów — nie dodawaj go do repozytorium GitHub.

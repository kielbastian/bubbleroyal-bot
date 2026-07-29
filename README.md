# BubleRoyal — Auto Turniej 1vs1

Skrypt użytkownika (userscript) do gry na `bubleroyal.com`.
Wersja 1.5.

W pętli klika: **Turniej → Play → 1 vs 1 → Start**, sam odświeża stronę
i po sześciu nieudanych próbach zatrzymuje się sam.

Działa też na Firefoksie na Androidzie (poprawka podwójnego dotyku).
Ma ikonkę z odliczaniem do następnego odświeżenia i blokadę wygaszania
ekranu (Wake Lock).

## Instalacja

1. Zainstaluj rozszerzenie **Tampermonkey** (Chrome / Firefox / Firefox Android)
   albo **Violentmonkey**.
2. Otwórz plik [`bubleroyal-turniej-1vs1.user.js`](bubleroyal-turniej-1vs1.user.js),
   kliknij **Raw** — rozszerzenie samo zaproponuje instalację.
3. Wejdź na `bubleroyal.com`.

## Obsługa

- Klawisz **T** albo kliknięcie ikony — start/stop pętli.
- Pętla przeżywa przeładowanie strony (stan trzymany w `localStorage`).

## Ustawienia

Na górze pliku, w sekcji `USTAWIENIA`:

| Nazwa | Domyślnie | Znaczenie |
|---|---|---|
| `REFRESH_TIME` | `8000` | co ile milisekund odświeżać stronę |
| `MAX_FAILS` | `6` | po ilu nieudanych próbach pętla się zatrzyma |

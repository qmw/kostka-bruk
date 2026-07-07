# KOSTKA — brukarstwo i nawierzchnie

Przykładowa strona-wizytówka (portfolio [100strona.pl](https://100strona.pl))
dla fikcyjnej firmy brukarskiej z Gliwic. One-page po polsku.

## Styl

Monolityczny swiss-brutal inspirowany samym brukiem: sekcje jak ciężkie płyty,
mozaika bloków o różnych rozmiarach z „fugami" (3px czarne linie), ogromna ciasna
typografia, oznaczenia jak z rysunku budowlanego (tabliczka rysunkowa, numeracja
RYS. 01–07, linie wymiarowe, przekrój warstw nawierzchni).

- **Paleta:** beton `#D8D6D2`, grafit `#3A3A38`, złamana biel `#F2F0EC`,
  pomarańcz bezpieczeństwa `#FF6B1A`, czerń linii `#141412`.
- **Fonty (Google Fonts):** Big Shoulders Display (display 800/900),
  Schibsted Grotesk (body), Fira Mono (dane techniczne).

## Sekcje

Hero z tabliczką rysunkową → Usługi (mozaika 6 bloków) → Realizacje (mozaika
zdjęć z m²) → Liczby (animowane liczniki) → Proces (5 kroków + przekrój A–A)
→ Cennik (tabela za m²/mb) → Opinie (3) → Kontakt (formularz + mapa Gliwice)
→ Stopka z creditem.

## Stack

Astro 5 + Tailwind CSS 4 (`@tailwindcss/vite`).

```bash
npm install
npm run dev      # podgląd lokalny
npm run build    # build produkcyjny do dist/
```

Hosting: Vercel (Astro wykrywany automatycznie — build `astro build`, output `dist`).

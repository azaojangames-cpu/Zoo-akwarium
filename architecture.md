# Architektura — Zoo Akwarium (akwarystyka)

## Stack
- React 19 + Vite 7 + Tailwind CSS 4 (starter `web-db-user`, tryb statyczny: `pnpm dev:static` / `pnpm build:static`, wyjście `dist/public`).
- Routing po stronie klienta: `wouter`; podstrony ładowane leniwie (`React.lazy` + `Suspense`).
- Brak serwera i bazy danych. Treści edukacyjne pochodzą ze statycznych plików `client/src/data/*.ts`.
- Stan lokalny użytkownika (odhaczone zadania pielęgnacji, lista newslettera) zapisany w `localStorage` (hook `useLocalStorage`).
- Grafiki: ryby mają zdjęcia (pole `photo`, Managed Storage, 20 gatunków) z fallbackiem do ilustracji SVG (`FishArt`); rośliny, akwaria i dekoracje to nadal autorskie SVG.
- Testy: Vitest dla logiki kalkulatora (`client/src/lib/aquarium.ts`).

## Struktura katalogów
- `client/src/components/site/` — układ strony (nagłówek, stopka, hero podstron, fale, bąbelki, Reveal) oraz ilustracje SVG (`FishArt`, `PlantArt`, `AquariumScene`).
- `client/src/components/catalog/` — karty katalogowe ryb i roślin, modal szczegółów.
- `client/src/data/` — `fish.ts`, `plants.ts`, `tanks.ts`, `equipment.ts`, `care.ts`, `guides.ts`, `site.ts` (nawigacja, marka).
- `client/src/pages/` — `Home`, `BeginnerGuide`, `AdvancedGuide`, `FishCatalog`, `PlantCatalog`, `Tanks`, `Equipment`, `CareSchedule`, `Calculator`, `Contact`, `NotFound`.
- `client/src/lib/` — `aquarium.ts` (obliczenia), `useLocalStorage.ts`, `usePageMeta.ts`.

## Trasy
`/`, `/poradnik/poczatkujacy`, `/poradnik/zawansowani`, `/ryby`, `/rosliny`, `/zbiorniki`, `/sprzet`, `/pielegnacja`, `/kalkulator`, `/kontakt`. Manifest w `client/public/manus-routes.json`.

---

## Design — „Głębia laguny” (potwierdzony blueprint)

**Design Movement:** współczesna stylistyka „editorial ocean” — połączenie minimalistycznego magazynu przyrodniczego (duże nagłówki, asymetryczne kolumny, numery rozdziałów) z morską materią: fale, światło przenikające przez wodę, bąbelki.

**Core Principles**
1. Woda jako materiał: gradienty, fale i kaustyka zamiast płaskich bloków.
2. Asymetria i rytm: treść przesunięta, kolumny o różnej wysokości, sekcje rozdzielone falistym cięciem — brak wycentrowanej siatki kart.
3. Spokój i przejrzystość: dużo oddechu, wyraźna hierarchia, czytelne dane (parametry wody jako tabelki-pigułki).
4. Edukacyjność: każdy element interaktywny (filtry, odhaczanie, kalkulator) ma jasną informację zwrotną.

**Color Philosophy:** Głęboki granat „abyss” (#062A3A) daje wrażenie zanurzenia i tła dla świetlnych akcentów; turkus laguny (#0E7C86) jest kolorem marki — życia, wody, zaufania; piaskowy akcent (#F2B33D) przypomina piasek dna i słońce przenikające taflę — podkreśla CTA i kluczowe liczby. Jasne tło „foam” (#F0F8F6) utrzymuje lekkość długich lektur. Tekst: ciemny granat (#0B2B36).

**Layout Paradigm:** Asymetryczna siatka 12-kolumnowa z przesunięciami: hero 7/5, poradniki z lepkim spisem treści po lewej i szeroką treścią, karty katalogowe w mozaice (co druga opada o 2rem), pasy statystyk wcięte w falę. Nagłówek sekcji wyrównany do lewej z numerem rozdziału w piaskowym konturze.

**Signature Elements**
1. Faliste cięcia sekcji (SVG `WaveDivider`) między ciemnymi i jasnymi pasami.
2. Wznoszące się bąbelki (CSS `rise`) i ruch światła (`caustics`) w ciemnych obszarach.
3. Piaskowa, lekko chwiejna linia podkreślenia pod nagłówkami (`WaveUnderline`).

**Interaction Philosophy:** Interakcje „jak w wodzie” — miękkie, płynne przejścia (0.2–0.4 s), elementy unoszą się lekko pod kursorem, aktywne filtry dostają turkusowe wypełnienie z piaskowym pierścieniem. Odhaczanie zadań pielęgnacji daje natychmiastowy feedback (przekreślenie + pasek postępu).

**Animation:** Ożywienie subtelne i ciągłe: ryby w ilustracjach kołyszą się (`float` 7–10 s), ogony machają (`tail` 1.4 s), bąbelki wznoszą się 10–18 s; treści wjeżdżają `fade-up` (12 px, 0.55 s, raz, framer-motion `whileInView`). Wszystko wyłączane przy `prefers-reduced-motion`.

**Typography System:** Montserrat w całym serwisie. Display 800, tracking −0.03em, interlinia 1.0; H2 800 −0.02em; H3 700; treść 16–18 px / 1.7 w kolorze ink; lead 18–20 px; etykiety (eyebrow) 11–12 px, wersaliki, tracking 0.22em, 700. Liczby w statystykach tabularne, 800.

**Brand Essence:** Zoo Akwarium — polski magazyn i narzędziownik dla każdego akwarysty, który chce, by jego zbiornik żył długo. Osobowość: spokojna, fachowa, ciepła.
**Brand Voice:** Konkretnie, bez patosu, z morskim obrazem. Przykłady: „Zanim wpuścisz pierwszą rybę, daj bakterii sześć tygodni.”; „Policz litry, zanim kupisz litry.”

**Wordmark & Logo:** Mały znak: trzy faliste linie w okręgu (turkus + piaskowy akcent, przypominają przekrój fali) obok małej, mocnej nazwy „zoo akwarium” (Montserrat 800, małe litery, turkus) z podpisem „AKWARYSTYKA” w wersalikach 0.3em tracking. Na ciemnym tle wersja jasna (foam + sand).

**Signature Brand Color:** Turkus laguny #0E7C86.

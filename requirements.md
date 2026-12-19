# Wymagania — Zoo Akwarium (akwarystyka)

Strona statyczna, wielostronicowa, w języku polskim, poświęcona akwarystyce. Styl „Głębia laguny” (Montserrat, turkus #0E7C86, piaskowy #F2B33D, granat #062A3A). Responsywna, dostępna (ARIA, kontrast, obsługa klawiatury, reduced-motion).

## Strony i funkcje
1. **Strona główna `/`** — podwodna atmosfera, wprowadzenie do akwarystyki, skróty do najważniejszych sekcji, pasek statystyk, wyróżnione ryby, rodzaje zbiorników, zachęta do newslettera.
2. **Poradnik dla początkujących `/poradnik/poczatkujacy`** — zakładanie pierwszego akwarium krok po kroku: wybór zbiornika, sprzęt, podłoże i dekoracje, dojrzewanie zbiornika, cykl azotowy, pierwsze ryby, codzienna rutyna, typowe błędy. Spis treści z kotwicami.
3. **Poradniki dla zaawansowanych `/poradnik/zawansowani`** — rośliny wymagające, nawożenie CO2 (z wykresem/dawkami), aquascaping (style i zasady kompozycji), biotopy (Amazonia, Azja, Malawi/Tanganika, czarna woda), glony — tabela przyczyn i rozwiązań. Spis treści.
4. **Katalog ryb `/ryby`** — wyszukiwarka (nazwa polska/łacińska) i filtry: typ wody (słodka/morska/słonawa), poziom trudności (łatwa/średnia/trudna), maksymalny minimalny litraż; karty z ilustracją; modal z parametrami (temperatura, pH, rozmiar, litraż, charakter, pokarm, dobre towarzysze).
5. **Katalog roślin `/rosliny`** — filtry: światło, CO2, trudność; karty z ilustracją, opisem, wymaganiami, pozycją w zbiorniku i tempem wzrostu.
6. **Rodzaje zbiorników `/zbiorniki`** — słodkowodne, morskie rafowe, nano, biotopowe, holenderskie: opis, przykładowy litraż, obsada, koszt startu, trudność, kluczowy sprzęt, wyzwania.
7. **Sprzęt `/sprzet`** — filtry, oświetlenie, grzałki, napowietrzanie, CO2, nawozy, testy wody, narzędzia: opis, porady doboru, na co uważać.
8. **Harmonogram pielęgnacji `/pielegnacja`** — zadania dzienne, tygodniowe i miesięczne z możliwością odhaczania (zapis w przeglądarce), pasek postępu, reset cyklu.
9. **Kalkulator zbiornika `/kalkulator`** — przeliczenie wymiarów (cm) na litraż brutto/netto i wagę wody; szacowanie dopuszczalnej obsady (intensywność) oraz liczby ryb dla podanej długości dorosłej ryby. Jawna informacja, że wynik jest szacunkowy.
10. **Kontakt `/kontakt`** — formularz (imię, e-mail, temat, wiadomość, zgoda RODO) z walidacją; sekcja newslettera. Wersja statyczna: formularz demonstracyjny (komunikat o braku wysyłki), newsletter zapisywany lokalnie.
11. **404** — istniejąca strona NotFound (ścieżka `/404`).

## Zasady
- Dane ryb/roślin/porad pochodzą z plików `client/src/data`; statystyki na stronie głównej liczone z tych danych.
- Każda podstrona ustawia tytuł i opis dokumentu.
- Nawigacja: nagłówek (sticky, z menu mobilnym) i stopka; aktywna pozycja podświetlona.
- Brak backendu; wszystko działa offline po zbudowaniu strony.
- Disclaimer: treści edukacyjne, nie zastępują porady lekarza weterynarii ryb.

## Aktualizacja: nazwa i zdjęcia

- Marka zmieniona z „Laguna” na „Zoo Akwarium” (logo, tytuły stron, stopka, adres e-mail: kontakt@zoo-akwarium.pl — przykładowy).
- Ryby mają pole `photo` (zdjęcie w Managed Storage `/manus-storage/public/...`). Zdjęcia mają 20 gatunków; pozostałe 4 korzysta z ilustracji SVG. Dodać zdjęcia kolejnych gatunków, gdy limit generowania obrazów się odnowi (wystarczy wpisać URL w polu `photo` w `client/src/data/fish.ts`).
- Klucze localStorage przemianowane na `zoo-akwarium-*`.

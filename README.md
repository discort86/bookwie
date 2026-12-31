# BookWie

Aplikacja webowa na telefon i komputer do prowadzenia listy książek przeczytanych i do przeczytania.

Adres: https://discort86.github.io/bookwie/

## Co potrafi

- dodawanie książek przez skanowanie kodu ISBN, wpisanie numeru albo ręcznie,
- data przeczytania, ocena 1–10, liczba stron, notatka i okładka (także własne zdjęcie),
- statystyki bieżącego roku: książki, strony i średnia dzienna,
- dwie sekcje: „Przeczytane” i „Do przeczytania”; po lekturze książkę przenosi się przyciskiem „Przeczytałem”,
- cele czytelnicze (liczba książek w wybranym terminie) z postępem w procentach,
- podsumowanie roku, miesiąca lub własnego okresu jako obrazek do udostępnienia,
- wyszukiwanie po tytule lub autorze,
- filtrowanie przeczytanych po roku i miesiącu, a książek do przeczytania po priorytecie,
- kopia zapasowa (JSON) oraz eksport i import CSV.

## Gdzie są dane

Lista jest zapisywana tylko w przeglądarce, w której działa aplikacja. Nie ma jej w tym repozytorium i nie przenosi się sama między urządzeniami. Do przenoszenia służą przyciski „Zapisz kopię” i „Wczytaj kopię lub CSV”.

Przy wyszukiwaniu numer ISBN jest wysyłany do Google Books i Open Library.

## Biblioteki

Skaner korzysta z [html5-qrcode](https://github.com/mebjas/html5-qrcode) (licencja Apache 2.0), wbudowanego w `index.html`.

Litery w nagłówku pochodzą z kroju [Alfa Slab One](https://fonts.google.com/specimen/Alfa+Slab+One) (licencja SIL OFL 1.1), zapisane jako krzywe.

Obrazek z podsumowaniem używa kroju [Young Serif](https://fonts.google.com/specimen/Young+Serif) (licencja SIL OFL 1.1), wbudowanego w `index.html`.

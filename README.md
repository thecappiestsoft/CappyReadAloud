# CappyReadAloud – kapibara Echo czyta na głos

🌐 **Opis, zrzuty ekranu i wskazówki dla nauczycieli:** [CappyReadAloud na CappySoft.pl](https://cappysoft.pl/2026/12/25/cappyreadaloud/)

**Strona z próbą: https://app.cappysoft.pl/CappyReadAloud/**

Przycisk z uchem kapibary przy poleceniach w szkolnych aplikacjach. Po kliknięciu komputer czyta tekst na głos i podświetla słowa. Bez zależności, bez kont, działa offline, po polsku i po angielsku.

## Jak dodać do swojej strony

    <script src="kapireadaloud.js" defer></script>
    <p data-kapi-read>Połącz atomy w cząsteczkę H₂O.</p>

Dla gier na Canvas:

    CappyReadAloud.say('Złap 5 pomarańczy!', { lang: 'pl' });
    CappyReadAloud.stop();

Opcje znacznika `script`: `data-auto` (uszy same przy akapitach), `data-kid` (kliknij, a przeczytam), `data-step` (zdanie po zdaniu), `data-panel="nie"`, `data-rate`, `data-lang`.

Atrybuty elementów: `data-kapi-read` (także „przed” albo selektor miejsca na przycisk), `data-kapi-skip`, `data-kapi-say`, `lang`.

Metody: `say(tekst, opcje)`, `read(element)`, `stop()`, `again()`, `next()`, `scan()`, `set({ rate, step, kid })`, `settings()`, `voices(język)`, `normalize(tekst, język)`, `lexicon.add/remove/list/use`. Zdarzenia na `document`: `kapireadaloud:start`, `:word`, `:sentence`, `:stop`.

## Co potrafi

- Czyta szkolne zapisy: H₂O („ha dwa o”), x² („iks do kwadratu”), 3/4 („trzy czwarte”), 60 km/h, 25°C, `<sub>` i `<sup>`.
- Podświetla zdanie i słowo bez zmieniania treści strony.
- Panel: stop, jeszcze raz, wolniej, szybciej. Prędkość i głos są wspólne z innymi aplikacjami Kapi pod tym samym adresem.
- Słownik wymowy nauczyciela oraz gotowe słowniki `slowniki/biologia.js` i `slowniki/chemia.js`.
- Gra „Popraw Echo”: kapibara źle czyta zapis, a dziecko podpowiada, jak się to mówi.

## Ograniczenia

- Czyta tylko głos zapisany w komputerze, więc brzmienie zależy od systemu. Gdy brakuje polskiego głosu, pojawia się wyjaśnienie.
- Liczebniki po jednostkach czyta w mianowniku („w 2 godziny” zamiast „w dwóch godzinach”).
- Podświetlanie słów działa, gdy głos podaje ich granice. W innym razie podświetla się całe zdanie.
- Pomija kod programów (`code`, `pre`). Nie zastępuje czytnika ekranu.

Tekst nie jest nigdzie wysyłany. W przeglądarce zostają ustawienia i słownik nauczyciela.

## Testy

    node tools/test.js
    node tools/przegladarka.js

Drugi wymaga Chrome. Najprostszy przykład: `przyklady/prosty.html`.

Licencja MIT. © 2026 [CappySoft.pl](https://cappysoft.pl/)

## Program na Windows, macOS i Linux

Gotowe wersje, które działają bez internetu i przeglądarki, są w [wydaniach](https://github.com/thecappiestsoft/CappyReadAloud/releases/latest). Nie mają płatnego podpisu, więc przy pierwszym uruchomieniu system pokaże ostrzeżenie.

Buduje je GitHub Actions z folderu [`desktop/`](desktop): podnieś wersję w `desktop/package.json`, scal zmianę i dodaj tag z tym samym numerem, np. `v1.0.1`. Paczki trafią do szkicu wydania.

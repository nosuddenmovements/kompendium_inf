W Ubuntu Server (podobnie jak w Debianie) większość skrótów klawiszowych pochodzi z biblioteki GNU Readline, która jest używana przez domyślną powłokę Bash.

---

>[!tip] 
`bind -P | less` (`Q` żeby z tego wyjść) to katalog przypisanych skrótów klawiszowych.
>
>`\C-` oznacza `Control`
>`\M-` oznacza `Alt` (rzadki zapis)
>`\e` oznacza `Escape` lub `Alt`
>

>[!info]- Struktura `bind -P | less`
>`bind` - narzędzie Basha do obsługi mapowania klawiszy
>`-P` - wypisz aktualne przypisania klawiszy w czytelnej formie
>`| less` - przekaż wynik do programu less, żeby można było go wygodnie przewijać

---
### Podstawowe skróty
`Ctrl + Alt + T` - otwieranie terminala
`Tab` - autouzupełnianie poleceń, nazw plików lub katalogów
`Ctrl + L` - wyczyść ekran (to samo co polecenie `clear`)
`Ctrl + C` - wysyła sygnał `SigInt`, przerywa aktualnie wykonywane polecenie
`Ctrl + D` - koniec wejścia, w pustej linii powoduje wylogowanie
`Ctrl + Z` - Zawieszenie procesu (w tle), które później można wznowić poceniem `fg` lub `bg`
`Ctrl + R` - Wsteczne wyszukiwanie w historii poleceń (przydatne)
`Ctrl + G` - anuluj wyszukiwanie w historii (wyjście z trybu `Ctrl + R`)

---
### Nawigacja po linii polecenia

`Ctrl + A` - przechodzi na początek linii
`Ctrl + E` - przechodzi na koniec linii
`Ctrl + F` - przesuwa kursor o znak w prawo
`Ctrl + B` - przesuwa kursor o znak w lewo
`Alt + F` lub `Esc + F` - przesuwa kursor o słowo w prawo
`Alt + B` lub `Esc + B` - przesuwa kursor o słowo w lewo
`Ctrl + XX` - przełącza między początkiem linii a aktualną pozycją kursora

---
### Edycja tekstu

`Ctrl + U` - wycina od kursora do początku linii
`Ctrl + K` - wycina od kursora do końca linii
`Ctrl + W` - wycina słowo przed kursorem (schowek Readline)
`Alt + D` - wycina słowo przy kursorze
`Ctrl + Y` - wkleja ostatnio wycięty tekst (`yank`)
`Ctrl + H` - usuwa znak za kursorem (`Backspace`)
`Ctrl + D` - usuwa znak przed kursorem (`Delete`)
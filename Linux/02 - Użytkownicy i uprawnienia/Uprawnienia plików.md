---
title: Uprawnienia plików
aliases:
tags:
  - linux
  - level/beginner
draft: false
---
Każdy plik i katalog w Linuksie ma właściciela, grupę oraz zestaw uprawnień określających, kto może go czytać, zmieniać i uruchamiać. Od uprawnień zależy działanie prawie każdej usługi - serwer WWW musi móc czytać pliki strony, a użytkownicy Samby zapisywać w udziale. Konta i grupy opisano w [[Użytkownicy i grupy]].
 
## Kto i co
---
Uprawnienia są ustawiane osobno dla trzech kategorii:
 
| Kategoria       | Symbol | Kogo dotyczy                                        |
| --------------- | ------ | --------------------------------------------------- |
| właściciel      | `u`    | użytkownik, do którego należy plik (*user*)         |
| grupa           | `g`    | członkowie grupy pliku (*group*)                    |
| pozostali       | `o`    | wszyscy inni (*others*)                             |
| wszyscy         | `a`    | `u`, `g` i `o` razem (*all*)                        |
 
Każda kategoria może mieć trzy uprawnienia, które znaczą co innego dla pliku i dla katalogu:
 
| Uprawnienie | Plik                              | Katalog                                                        |
| ----------- | --------------------------------- | -------------------------------------------------------------- |
| `r` - odczyt  | odczyt zawartości               | wyświetlenie listy plików (`ls`)                               |
| `w` - zapis   | zmiana zawartości               | tworzenie, usuwanie i zmiana nazw plików w katalogu            |
| `x` - wykonanie | uruchomienie jako programu lub skryptu | wejście do katalogu (`cd`) i dostęp do plików w nim     |
 
>[!attention] Uprawnienia katalogu decydują o plikach w nim
>- Bez `x` na katalogu nie da się otworzyć żadnego pliku w środku, nawet jeśli plik ma uprawnienie `r`.
>- Usunięcie pliku zależy od prawa `w` do **katalogu**, a nie do pliku - użytkownik z prawem zapisu do katalogu może usunąć plik innej osoby.
 
## Odczyt uprawnień
---
```bash
ls -l
```
 
```
-rwxr-x--- 1 teacher students 2048 Dec  5 21:30 skrypt.sh
drwxr-xr-x 2 root    root     4096 Dec  5 21:31 www
```
 
Dla pierwszej linii:
 
| Fragment   | Znaczenie                                                    |
| ---------- | ------------------------------------------------------------ |
| `-`        | typ: `-` plik, `d` katalog, `l` dowiązanie symboliczne       |
| `rwx`      | właściciel: odczyt, zapis, wykonanie                         |
| `r-x`      | grupa: odczyt i wykonanie (`-` - brak uprawnienia)           |
| `---`      | pozostali: brak uprawnień                                    |
| `teacher`  | właściciel pliku                                             |
| `students` | grupa pliku                                                  |
 
Uprawnienia katalogu (a nie jego zawartości) wyświetla `ls -ld katalog`.
 
>[!info] Jak system sprawdza uprawnienia
>System sprawdza tylko **jedną** kategorię, w kolejności: jeśli jesteś właścicielem - obowiązują uprawnienia właściciela; jeśli nie, ale należysz do grupy pliku - uprawnienia grupy; w pozostałych przypadkach - uprawnienia pozostałych. Kategorie się nie sumują. Root ma dostęp do wszystkiego niezależnie od uprawnień.
 
## Zapis ósemkowy
---
Uprawnienia zapisuje się też liczbowo. Każde uprawnienie ma wartość, a liczbę dla kategorii tworzy ich suma:
 
| `r` | `w` | `x` |
| --- | --- | --- |
| 4   | 2   | 1   |
 
Trzy cyfry oznaczają kolejno właściciela, grupę i pozostałych - np. `rwxr-x---` = (4+2+1)(4+0+1)(0+0+0) = `750`.
 
| Wartość | Zapis       | Typowe zastosowanie                                          |
| ------- | ----------- | ------------------------------------------------------------ |
| `755`   | `rwxr-xr-x` | katalogi i programy - wszyscy czytają, zmienia tylko właściciel |
| `644`   | `rw-r--r--` | zwykłe pliki, np. pliki stron WWW i konfiguracji             |
| `700`   | `rwx------` | katalog prywatny                                             |
| `600`   | `rw-------` | plik prywatny, np. klucz SSH, `authorized_keys`              |
| `770`   | `rwxrwx---` | katalog wspólny dla grupy                                    |
| `660`   | `rw-rw----` | plik wspólny dla grupy                                       |
| `777`   | `rwxrwxrwx` | pełny dostęp dla wszystkich - unikać poza testami            |
 
## Zmiana uprawnień - `chmod`
---
Zapis ósemkowy ustawia wszystkie uprawnienia naraz:
 
```bash
chmod 750 skrypt.sh
chmod 644 index.html
```
 
Zapis symboliczny dodaje (`+`), odbiera (`-`) lub ustawia (`=`) wybrane uprawnienia, nie ruszając pozostałych:
 
```bash
chmod u+x skrypt.sh          # właściciel może uruchamiać
chmod g+w plik.txt           # grupa może zapisywać
chmod o-rwx plik.txt         # pozostali tracą wszystkie uprawnienia
chmod a+r plik.txt           # wszyscy mogą czytać
chmod u=rw,g=r,o= plik.txt   # to samo co chmod 640
```
 
| Opcja | Działanie                                         |
| ----- | ------------------------------------------------- |
| `-R`  | zmienia uprawnienia rekursywnie, z całą zawartością katalogu |
| `-v`  | wyświetla każdą zmianę                            |
 
>[!warning] `chmod -R` z zapisem ósemkowym
>`chmod -R 644 katalog` odbiera `x` także podkatalogom - nie da się do nich wejść. Przy zmianie rekursywnej lepiej użyć wielkiej litery `X`, która nadaje `x` tylko katalogom (i plikom, które już są wykonywalne):
>```bash
>chmod -R u=rwX,g=rX,o=rX /www     # katalogi 755, pliki 644
>```
 
## Zmiana właściciela - `chown`
---
Zmiana właściciela wymaga `sudo`.
 
```bash
sudo chown teacher plik.txt              # nowy właściciel
sudo chown teacher:students plik.txt     # właściciel i grupa
sudo chown :students plik.txt            # tylko grupa (to samo co chgrp students plik.txt)
sudo chown -R www-data:www-data /www     # rekursywnie, z całą zawartością
```
 
## Domyślne uprawnienia - `umask`
---
Nowe pliki i katalogi dostają uprawnienia wynikające z maski `umask`, która określa, jakie uprawnienia **odebrać** od wartości bazowych (`666` dla plików, `777` dla katalogów).
 
| `umask` | Nowe pliki | Nowe katalogi |
| ------- | ---------- | ------------- |
| `022`   | `644`      | `755`         |
| `002`   | `664`      | `775`         |
| `077`   | `600`      | `700`         |
 
Bieżącą maskę wyświetla polecenie `umask`. W Ubuntu i Debianie zwykle jest to `022` lub `002`.
 
## Uprawnienia specjalne
---
Oprócz `rwx` istnieją trzy uprawnienia specjalne, opisane w [[Uprawnienia specjalne]]. Najczęściej przydaje się **SGID na katalogu** (`chmod g+s katalog`): pliki tworzone w katalogu dostają jego grupę zamiast grupy podstawowej autora. Ułatwia to wspólną pracę grupy w jednym katalogu.
 
## Przykład krok po kroku
---
Katalog projektu, w którym członkowie grupy `students` mogą wspólnie tworzyć i edytować pliki, a inni użytkownicy nie mają dostępu:
 
```bash
sudo mkdir -p /srv/projekt                  # 1. katalog
sudo chown root:students /srv/projekt       # 2. grupa katalogu: students
sudo chmod 770 /srv/projekt                 # 3. pełny dostęp dla grupy, brak dla innych
sudo chmod g+s /srv/projekt                 # 4. nowe pliki dostaną grupę students
ls -ld /srv/projekt                         # 5. wynik: drwxrws--- root students
```
 
Litera `s` w miejscu `x` grupy oznacza ustawiony SGID.
 
## Typowe błędy
---
 
| Komunikat / sytuacja                                  | Przyczyna i rozwiązanie                                                    |
| ----------------------------------------------------- | -------------------------------------------------------------------------- |
| `Permission denied` przy `cd` do katalogu             | Brak uprawnienia `x` do katalogu dla Twojej kategorii.                     |
| `Permission denied` przy uruchamianiu skryptu         | Plik nie ma uprawnienia `x`. Nadaj je: `chmod u+x skrypt.sh`.              |
| `chown: changing ownership of ...: Operation not permitted` | Zmiana właściciela wymaga `sudo`.                                    |
| po `chmod -R 644` nie da się wejść do podkatalogów    | Katalogi straciły `x`. Popraw: `chmod -R u=rwX,go=rX katalog`.             |
| użytkownik z grupy nie ma dostępu, choć grupa ma uprawnienia | Nie zalogował się ponownie po dodaniu do grupy albo jest właścicielem pliku z mniejszymi uprawnieniami niż grupa. |
| serwer WWW zwraca `403 Forbidden`                     | Użytkownik `www-data` nie może czytać plików lub wejść do katalogów strony. Sprawdź `ls -ld` dla każdego katalogu na ścieżce. |
 
>[!tip] `chmod 777` to nie rozwiązanie
>Nadanie wszystkich uprawnień wszystkim „naprawia” prawie każdy problem z dostępem, ale pozwala każdemu użytkownikowi i każdej usłudze zmieniać i usuwać pliki.
 
---
← [[Użytkownicy i grupy]] | [[sudo i root]] →

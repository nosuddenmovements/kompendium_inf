---
title: Praca z tekstem
tags:
  - linux
  - level/beginner
draft: false
---
Konfiguracja systemu i usług to pliki tekstowe, dlatego większość pracy administracyjnej sprowadza się do ich przeglądania i edycji. Ta notatka opisuje polecenia do odczytu plików oraz edytor `nano`.

## Przeglądanie plików
---

| Polecenie      | Co robi                                                                                      |
| -------------- | -------------------------------------------------------------------------------------------- |
| `cat plik`     | wyświetla całą zawartość pliku w terminalu                                                   |
| `less plik`    | wyświetla plik strona po stronie (dla długich plików)                                        |
| `head plik`    | wyświetla pierwsze 10 linii (`-n 20` - pierwsze 20)                                          |
| `tail plik`    | wyświetla ostatnie 10 linii (`-n 20` - ostatnie 20)                                          |
| `tail -f plik` | wyświetla koniec pliku i na bieżąco dopisuje nowe linie (podgląd logów, wyjście: `Ctrl + C`) |

Przydatne opcje `cat`:

| Opcja | Działanie                                                                 |
| ----- | ------------------------------------------------------------------------- |
| `-n`  | numeruje linie - ułatwia odnalezienie linii wskazanej w komunikacie błędu |
| `-A`  | pokazuje znaki niewidoczne: tabulator jako `^I`, koniec linii jako `$`    |

Poruszanie się w `less` jest takie samo jak w `man`: strzałki i `Spacja` przewijają, `/słowo` szuka, `q` zamyka.

>[!tip] Do sprawdzenia pliku - `cat`, nie `nano`
>Aby sprawdzić, czy zmiany zostały zapisane w pliku konfiguracyjnym, wystarczy go wyświetlić:
>```bash
>cat /etc/dhcp/dhcpd.conf
>```
>Otwieranie pliku w edytorze tylko po to, by go przeczytać, grozi przypadkową zmianą i zapisaniem pliku. `cat` niczego nie zmienia, a wynik zostaje w terminalu - można go porównać z wcześniejszymi poleceniami lub przefiltrować.
 
>[!example] Sprawdzanie konfiguracji
>```bash
>cat -A /etc/netplan/01-siec.yaml    # wykrywa tabulatory (^I), których YAML nie dopuszcza
>grep -v '^#' /etc/ssh/sshd_config | grep -v '^$'    # tylko aktywne linie, bez komentarzy i pustych
>```
>Drugie polecenie korzysta z `grep` i potoku `|` - opisane w [[Wyszukiwanie i potoki]].

## Edytor nano
---
`nano` to prosty edytor tekstu, dostępny domyślnie w Ubuntu i Debianie.

```bash
nano plik.txt                       # otwiera plik (jeśli nie istnieje - tworzy nowy po zapisaniu)
sudo nano /etc/ssh/sshd_config      # pliki systemowe wymagają sudo
nano -l plik.txt                    # wyświetla numery linii
```

Na dolnym pasku `nano` wyświetla najważniejsze skróty. Znak `^` oznacza `Ctrl`, a `M-` oznacza `Alt` - np. `^X` to `Ctrl + X`, `M-U` to `Alt + U`.

### Skróty klawiszowe
---
#### Plik

| Skrót      | Działanie                                                     |
| ---------- | ------------------------------------------------------------- |
| `Ctrl + O` | zapis pliku (zatwierdzenie nazwy klawiszem `Enter`)           |
| `Ctrl + X` | wyjście; przy niezapisanych zmianach pyta o zapis (`Y` / `N`) |
| `Ctrl + R` | wstawia zawartość innego pliku w miejscu kursora              |
| `Ctrl + G` | pomoc - pełna lista skrótów                                   |
#### Poruszanie się

| Skrót                   | Działanie                                  |
| ----------------------- | ------------------------------------------ |
| `Ctrl + A` / `Ctrl + E` | początek / koniec linii                    |
| `Ctrl + Y` / `Ctrl + V` | strona w górę / w dół                      |
| `Alt + \` / `Alt + /`   | początek / koniec pliku                    |
| `Ctrl + _`              | przejście do linii o podanym numerze       |
| `Ctrl + C`              | pokazuje numer linii, w której jest kursor |
 
#### Edycja

| Skrót      | Działanie                                                       |
| ---------- | --------------------------------------------------------------- |
| `Ctrl + K` | wycina całą linię (lub zaznaczenie)                             |
| `Ctrl + U` | wkleja wycięty tekst                                            |
| `Alt + 6`  | kopiuje linię (lub zaznaczenie)                                 |
| `Alt + A`  | zaczyna zaznaczanie - dalej zaznacza się strzałkami             |
| `Alt + U`  | cofa ostatnią zmianę                                            |
| `Alt + E`  | przywraca cofniętą zmianę                                       |
 
#### Wyszukiwanie
 
| Skrót      | Działanie                          |
| ---------- | ---------------------------------- |
| `Ctrl + W` | szukanie tekstu                    |
| `Alt + W`  | następne wystąpienie               |
| `Ctrl + \` | znajdź i zamień                    |
>[!tip] Usuwanie kilku linii naraz
>Kilkukrotne naciśnięcie `Ctrl + K` wycina kolejne linie. Wycięte linie można wkleić w innym miejscu przez `Ctrl + U` - w ten sposób przenosi się fragmenty pliku.

>[!attention] Tabulatory i pliki YAML
>Klawisz `Tab` w `nano` wstawia znak tabulacji. Pliki YAML (np. netplan) dopuszczają wyłącznie spacje. Przy ich edycji warto uruchomić `nano -E`, które zamienia tabulatory na spacje, albo wcinać tekst samymi spacjami.

## Edytor vim
---
Niektóre polecenia (np. `visudo`, `crontab -e`) mogą otworzyć zamiast `nano` edytor `vim`, który działa zupełnie inaczej. Aby z niego wyjść bez zapisywania zmian: `Esc`, a następnie `:q!` i `Enter`.
 
Domyślny edytor można zmienić poleceniem `sudo update-alternatives --config editor`.

## Typowe błędy
---
 
| Komunikat / sytuacja                                  | Przyczyna i rozwiązanie                                                    |
| ----------------------------------------------------- | -------------------------------------------------------------------------- |
| `[ Error writing ...: Permission denied ]` przy zapisie | Plik otwarty bez `sudo`. Wyjdź bez zapisu i otwórz plik ponownie z `sudo` - wprowadzone zmiany trzeba powtórzyć. |
| plik otwiera się pusty, na dole `[ New File ]`        | Literówka w ścieżce lub nazwie - `nano` otworzył nowy plik. Wyjdź bez zapisu i sprawdź ścieżkę. |
| po zapisie usługa nie startuje                        | Błąd składni w pliku. Wyświetl go przez `cat -n` i porównaj z numerem linii z komunikatu błędu (`systemctl status usługa`). |
 
 ---
← [[Operacje na plikach]] | [[Wyszukiwanie i potoki]] →
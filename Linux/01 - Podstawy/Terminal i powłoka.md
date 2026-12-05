---
title: Terminal i powłoka
tags:
  - linux
  - level/beginner
draft: false
---
Serwer Linux zarządzany jest w trybie tekstowym, przez wpisywanie poleceń. Ta notatka opisuje, jak zbudowane jest polecenie, gdzie szukać pomocy i jak sprawnie pracować w terminalu.

## Pojęcia
---
**Terminal** - program (lub konsola fizyczna), w którym wpisuje się polecenia i odczytuje ich wynik. Przy pracy zdalnej terminalem jest okno klienta [[openssh-server|SSH]], np. PuTTY.

**Powłoka** (_shell_) - program, który interpretuje wpisane polecenia i je uruchamia. Domyślną powłoką w Ubuntu i Debianie jest **bash**.

**Znak zachęty** (_prompt_) - tekst wyświetlany przed kursorem, informujący, kim jesteś i gdzie jesteś:

```
user@serwer:~/projekty$
```

| Element     | Znaczenie                                              |
| ----------- | ------------------------------------------------------ |
| `user`      | zalogowany użytkownik                                  |
| `serwer`    | nazwa hosta (komputera)                                |
| `~/projekty` | katalog roboczy (`~` to katalog domowy)               |
| `$`         | zwykły użytkownik                                      |
| `#`         | administrator (root) - polecenia działają bez ograniczeń |

## Budowa polecenia
---
```bash
polecenie [OPCJE] [ARGUMENTY]
```

- **polecenie** - nazwa programu, np. `ls`, `cp`, `systemctl`.
- **opcje** - zmieniają działanie polecenia. Krótkie zaczynają się od `-` i można je łączyć (`ls -l -a` = `ls -la`). Długie zaczynają się od `--` (`ls --all`).
- **argumenty** - to, na czym polecenie działa, najczęściej pliki lub katalogi.

Elementy polecenia rozdziela się spacjami. Nazwę zawierającą spację trzeba ująć w cudzysłów, np. `cd "Moje pliki"`.

>[!info] Polecenia w notatkach
>W składni poleceń nawiasy `[ ]` oznaczają element opcjonalny, a `...` oznacza, że element może się powtarzać. Nawiasów i kropek nie wpisuje się w terminalu.

## Pomoc
---

| Polecenie          | Co robi                                                         |
| ------------------ | --------------------------------------------------------------- |
| `polecenie --help` | krótki opis składni i opcji                                     |
| `man polecenie`    | pełna dokumentacja (podręcznik systemowy)                       |
| `man 5 plik`       | dokumentacja pliku konfiguracyjnego, np. `man 5 sshd_config`    |
| `man -k słowo`     | wyszukuje strony podręcznika zawierające słowo w opisie         |

Poruszanie się w `man`:

| Klawisz          | Działanie                                  |
| ---------------- | ------------------------------------------ |
| `↑` `↓`, `Spacja` | przewijanie                               |
| `/słowo`         | szukanie w tekście                         |
| `n` / `N`        | następne / poprzednie wystąpienie          |
| `q`              | wyjście                                    |

>[!tip] Sekcje podręcznika
>Strony `man` są podzielone na sekcje. Najczęściej przydają się: **1** - polecenia użytkownika, **5** - pliki konfiguracyjne, **8** - polecenia administracyjne. Numer sekcji podaje się, gdy ta sama nazwa występuje w kilku sekcjach.

## Uprawnienia administratora
---
Zmiany w systemie (instalacja pakietów, edycja plików w `/etc`, zarządzanie usługami) wymagają uprawnień administratora.

Polecenie poprzedza się wtedy `sudo`:

```bash
sudo apt update
```

Szczegóły w notatce [[sudo i root]].

## Historia poleceń
---

| Polecenie / klawisz | Działanie                                                        |
| ------------------- | ---------------------------------------------------------------- |
| `↑` `↓`             | przewijanie wcześniej wpisanych poleceń                          |
| `Ctrl + R`          | wyszukiwanie w historii (kolejne `Ctrl + R` - starsze wyniki)    |
| `history`           | lista ostatnich poleceń z numerami                               |
| `!!`                | powtarza ostatnie polecenie                                      |
| `sudo !!`           | powtarza ostatnie polecenie z `sudo` (gdy zapomniałeś je dopisać) |

## Skróty klawiszowe
---
Skróty pochodzą z biblioteki GNU Readline używanej przez bash.

**Podstawowe**

| Skrót      | Działanie                                                         |
| ---------- | ----------------------------------------------------------------- |
| `Tab`      | uzupełnia nazwę polecenia, pliku lub katalogu; `Tab Tab` pokazuje wszystkie możliwości |
| `Ctrl + C` | przerywa działające polecenie                                     |
| `Ctrl + L` | czyści ekran (jak `clear`)                                        |
| `Ctrl + D` | w pustej linii kończy sesję (jak `exit`)                          |
| `Ctrl + Z` | wstrzymuje działające polecenie (wznowienie: `fg`)                |

**Edycja linii**

| Skrót      | Działanie                                  |
| ---------- | ------------------------------------------ |
| `Ctrl + A` | przejście na początek linii                |
| `Ctrl + E` | przejście na koniec linii                  |
| `Alt + B` / `Alt + F` | o jedno słowo w lewo / w prawo  |
| `Ctrl + U` | wycina tekst od kursora do początku linii  |
| `Ctrl + K` | wycina tekst od kursora do końca linii     |
| `Ctrl + W` | wycina słowo przed kursorem                |
| `Ctrl + Y` | wkleja ostatnio wycięty tekst              |

>[!attention] Kopiowanie i wklejanie
>`Ctrl + C` w terminalu nie kopiuje, tylko przerywa polecenie. W terminalu graficznym kopiuje się `Ctrl + Shift + C`, a wkleja `Ctrl + Shift + V`. W PuTTY zaznaczenie myszą od razu kopiuje tekst, a prawy przycisk myszy go wkleja.

## Typowe błędy
---

| Komunikat / sytuacja                     | Przyczyna i rozwiązanie                                                    |
| ---------------------------------------- | -------------------------------------------------------------------------- |
| `command not found`                      | Literówka w nazwie albo program nie jest zainstalowany. Sprawdź pisownię lub zainstaluj pakiet przez `apt`. |
| `Permission denied`                      | Polecenie wymaga uprawnień administratora. Uruchom je z `sudo`.             |
| polecenie „wisi” i nie wraca do znaku zachęty | Program wciąż działa lub czeka na dane. Przerwij go `Ctrl + C`.        |
| znak zachęty zmienił się na `>`          | Niezamknięty cudzysłów lub nawias. Dokończ polecenie albo przerwij `Ctrl + C`. |

---
[[Operacje na plikach]] →

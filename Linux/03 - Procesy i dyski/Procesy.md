---
title: Procesy
tags:
  - linux
  - level/beginner
draft: false
---
Proces to uruchomiony program. Każde polecenie wpisane w terminalu, każda usługa (np. serwer SSH czy Apache) i sam terminal to procesy. Notatka opisuje, jak je przeglądać, zatrzymywać i uruchamiać w tle.

## Pojęcia
---
**PID** (*Process ID*) - unikalny numer procesu, nadawany przy uruchomieniu. Służy do wskazania procesu w poleceniach takich jak `kill`.

**PPID** - numer procesu nadrzędnego, który uruchomił dany proces. Procesy tworzą drzewo, na którego szczycie jest `systemd` (PID 1).

**Właściciel** - użytkownik, z którego uprawnieniami działa proces. Proces może robić tylko to, na co pozwalają uprawnienia jego właściciela.

**Demon** (*daemon*) - proces działający w tle bez terminala, zwykle usługa systemowa. Nazwy demonów często kończą się na `d`: `sshd`, `smbd`, `named`.

## Przeglądanie procesów
---

| Polecenie          | Co pokazuje                                                           |
| ------------------ | --------------------------------------------------------------------- |
| `ps`               | procesy uruchomione w bieżącym terminalu                              |
| `ps aux`           | wszystkie procesy w systemie                                          |
| `ps aux \| grep ssh` | procesy, w których opisie występuje `ssh`                           |
| `pgrep -a ssh`     | PID i polecenie procesów o nazwie zawierającej `ssh`                  |
| `pstree`           | drzewo procesów                                                       |
| `top`              | procesy na bieżąco, posortowane według użycia procesora               |

Najważniejsze kolumny `ps aux`:

| Kolumna   | Znaczenie                                            |
| --------- | ---------------------------------------------------- |
| `USER`    | właściciel procesu                                   |
| `PID`     | numer procesu                                        |
| `%CPU`    | użycie procesora                                     |
| `%MEM`    | użycie pamięci RAM                                   |
| `STAT`    | stan procesu (tabela niżej)                          |
| `COMMAND` | polecenie, którym uruchomiono proces                 |

| Stan | Znaczenie                                                                       |
| ---- | ------------------------------------------------------------------------------- |
| `R`  | działa (*running*)                                                              |
| `S`  | czeka na zdarzenie, np. dane z sieci (*sleeping*) - stan większości procesów    |
| `D`  | czeka na operację dyskową, nie da się go przerwać                               |
| `T`  | zatrzymany, np. przez `Ctrl + Z`                                                |
| `Z`  | *zombie* - zakończony, ale proces nadrzędny jeszcze tego nie odnotował          |

### top

`top` odświeża listę co kilka sekund. W nagłówku pokazuje m.in. czas pracy systemu, obciążenie (*load average*) i zużycie pamięci.

| Klawisz | Działanie                                     |
| ------- | --------------------------------------------- |
| `P`     | sortowanie według użycia procesora            |
| `M`     | sortowanie według użycia pamięci              |
| `k`     | zakończenie procesu o podanym PID             |
| `1`     | osobne wartości dla każdego rdzenia procesora |
| `q`     | wyjście                                       |

Wygodniejszą wersją jest `htop` (`sudo apt install htop`) - kolorowy, obsługiwany strzałkami i myszą.

>[!info] Load average
>Trzy liczby w nagłówku `top` (oraz w wyniku `uptime`) to średnia liczba procesów czekających na procesor w ciągu ostatnich 1, 5 i 15 minut. Wartość zbliżona do liczby rdzeni oznacza pełne obciążenie; wyraźnie wyższa - że procesy czekają w kolejce. Liczbę rdzeni pokazuje `nproc`.

Zużycie pamięci RAM w czytelnej formie pokazuje `free -h`.

## Kończenie procesów
---
Procesy kończy się, wysyłając im **sygnał**:

| Sygnał    | Numer | Działanie                                                        | Wysyłany przez        |
| --------- | ----- | ---------------------------------------------------------------- | --------------------- |
| `SIGTERM` | 15    | prośba o zakończenie - proces może zapisać dane i posprzątać (domyślny) | `kill PID`     |
| `SIGKILL` | 9     | natychmiastowe zakończenie przez system, bez możliwości reakcji  | `kill -9 PID`         |
| `SIGINT`  | 2     | przerwanie                                                       | `Ctrl + C`            |
| `SIGTSTP` | 20    | wstrzymanie                                                      | `Ctrl + Z`            |
| `SIGHUP`  | 1     | wiele usług wczytuje wtedy ponownie konfigurację                 | `kill -HUP PID`       |

| Polecenie          | Działanie                                         |
| ------------------ | ------------------------------------------------- |
| `kill 1234`        | wysyła `SIGTERM` do procesu o PID 1234            |
| `kill -9 1234`     | wymusza zakończenie procesu                       |
| `pkill nazwa`      | kończy procesy o podanej nazwie                   |
| `killall nazwa`    | to samo, nazwa musi pasować dokładnie             |

Kończenie procesów innych użytkowników wymaga `sudo`.

>[!tip] Najpierw `kill`, dopiero potem `kill -9`
>`SIGKILL` zabija proces natychmiast - niezapisane dane przepadają, a pliki tymczasowe zostają. Używa się go dopiero wtedy, gdy proces nie reaguje na zwykłe `kill`.

>[!warning] Usługi zatrzymuje się przez `systemctl`
>Procesy usług (`sshd`, `apache2`, `named`) są nadzorowane przez systemd, który po zabiciu procesu może go od razu uruchomić ponownie. Usługę zatrzymuje się poleceniem `sudo systemctl stop usługa` (zobacz [[Usługi i systemd]]).

## Praca w tle
---
Długie polecenie można uruchomić w tle i dalej korzystać z terminala:

| Polecenie / skrót | Działanie                                                     |
| ----------------- | ------------------------------------------------------------- |
| `polecenie &`     | uruchamia polecenie w tle                                     |
| `Ctrl + Z`        | wstrzymuje polecenie działające na pierwszym planie           |
| `jobs`            | lista zadań uruchomionych w tym terminalu                     |
| `bg %1`           | wznawia zadanie nr 1 w tle                                    |
| `fg %1`           | przenosi zadanie nr 1 na pierwszy plan                        |

```bash
sleep 300 &        # [1] 4521 - numer zadania i PID
jobs               # [1]+  Running   sleep 300 &
fg %1              # zadanie wraca na pierwszy plan, można je przerwać Ctrl + C
```

>[!attention] Zamknięcie terminala kończy jego procesy
>Po zamknięciu terminala lub zerwaniu połączenia SSH procesy uruchomione w tej sesji - także w tle - zostają zakończone. Aby polecenie działało dalej, uruchamia się je przez `nohup polecenie &` (wynik trafia do pliku `nohup.out`) albo w programie `tmux`, który utrzymuje sesję terminala na serwerze.

## Priorytet procesów
---
Priorytet określa, jak dużo czasu procesora dostaje proces w porównaniu z innymi. Wyraża go wartość **nice** od -20 (najwyższy priorytet) do 19 (najniższy); domyślnie 0.

```bash
nice -n 10 tar -czf backup.tar.gz /home      # uruchomienie z niższym priorytetem
sudo renice -n 5 -p 1234                     # zmiana priorytetu działającego procesu
```

Obniżyć priorytet własnego procesu może każdy, podwyższyć (wartość ujemna) - tylko root.

## Przykład krok po kroku
---
Zakończenie programu, który przestał odpowiadać:

```bash
pgrep -a nano                # 1. znalezienie PID, np.: 2387 nano /etc/hosts
kill 2387                    # 2. prośba o zakończenie
pgrep -a nano                # 3. sprawdzenie - brak wyniku oznacza, że proces się zakończył
kill -9 2387                 # 4. tylko jeśli proces nadal działa
```

## Typowe błędy
---

| Komunikat / sytuacja                                    | Przyczyna i rozwiązanie                                                     |
| ------------------------------------------------------- | --------------------------------------------------------------------------- |
| `kill: (1234) - Operation not permitted`                | Proces należy do innego użytkownika. Użyj `sudo kill 1234`.                 |
| proces usługi pojawia się ponownie po `kill`            | systemd uruchomił usługę ponownie. Zatrzymaj ją przez `systemctl stop`.     |
| `ps aux \| grep nazwa` pokazuje wynik, choć program nie działa | To sam proces `grep`. Użyj `pgrep -a nazwa`.                         |
| program przestaje działać po rozłączeniu SSH            | Procesy sesji kończą się razem z nią. Użyj `nohup` lub `tmux`.              |
| `Address already in use` przy uruchamianiu usługi       | Port zajmuje inny proces. Znajdź go: `sudo ss -tlnp \| grep :80`.           |
| proces w stanie `Z` nie znika po `kill -9`              | Zombie już się zakończył - usunie go dopiero proces nadrzędny (lub jego zakończenie). |

---
← [[Uprawnienia specjalne]] | [[Usługi i systemd]] →
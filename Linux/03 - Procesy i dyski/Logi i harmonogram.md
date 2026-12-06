---
title: Logi i harmonogram
tags:
  - linux
  - level/intermediate
draft: false
---
Logi to zapis tego, co dzieje się w systemie i usługach - pierwsze miejsce, do którego się zagląda, gdy coś nie działa. Harmonogram zadań pozwala uruchamiać polecenia automatycznie o określonej porze, np. codzienną kopię zapasową. Ta notatka opisuje oba tematy.

## Logi
---
Logi są zbierane w dwóch miejscach:

- **dziennik systemd** - przeglądany poleceniem `journalctl`, dostępny w Ubuntu i Debianie (zobacz [[Usługi i systemd#journalctl - logi]]),
- **pliki tekstowe w `/var/log`** - w Ubuntu zapisywane przez `rsyslog`; Debian od wersji 12 domyślnie ich nie tworzy (zobacz [[System plików#Logi]]).

Część usług, np. Apache i Samba, zawsze zapisuje logi do własnych plików w `/var/log`.

### Pliki w `/var/log`

| Plik / katalog                 | Zawartość                                                        |
| ------------------------------ | ---------------------------------------------------------------- |
| `syslog`                       | ogólne komunikaty systemu i usług (Ubuntu)                       |
| `auth.log`                     | logowania, użycie `sudo`, połączenia SSH (Ubuntu)                |
| `kern.log`                     | komunikaty jądra, np. o sprzęcie i dyskach (Ubuntu)              |
| `dpkg.log`, `apt/history.log`  | instalowane, aktualizowane i usuwane pakiety                     |
| `apache2/access.log`, `apache2/error.log` | żądania i błędy serwera WWW                           |
| `samba/`                       | logi Samby                                                       |

Większość logów może czytać tylko root i członkowie grupy `adm` - zwykły użytkownik używa `sudo`.

### Przeglądanie

| Polecenie                                  | Działanie                                                    |
| ------------------------------------------ | ------------------------------------------------------------ |
| `sudo tail -n 50 /var/log/syslog`          | ostatnie 50 linii                                            |
| `sudo tail -f /var/log/auth.log`           | nowe wpisy na bieżąco (wyjście: `Ctrl + C`)                  |
| `sudo less /var/log/syslog`                | przewijanie; `G` - koniec pliku, `/słowo` - szukanie         |
| `sudo grep -i error /var/log/syslog`       | tylko linie zawierające „error”                              |
| `journalctl -u ssh -f`                     | logi usługi na bieżąco                                       |
| `sudo dmesg -T`                            | komunikaty jądra z czytelnymi datami                          |
| `last`                                     | historia logowań użytkowników                                |

>[!tip] Podgląd logów podczas testu
>Przy diagnozowaniu usługi wygodnie otworzyć dwa terminale: w jednym `journalctl -u usługa -f` lub `tail -f` na pliku logu, w drugim wykonywać test (np. połączenie klienta). Komunikaty pojawiają się w chwili, gdy wystąpi problem.

### Rotacja logów

Pliki logów nie rosną bez końca - program `logrotate` regularnie (zwykle co tydzień) zmienia ich nazwy i kompresuje starsze: `syslog` → `syslog.1` → `syslog.2.gz` itd., a najstarsze usuwa. Skompresowane pliki czyta się bez rozpakowywania:

```bash
sudo zcat /var/log/syslog.2.gz | less
sudo zgrep "Failed password" /var/log/auth.log.2.gz
```

Dziennik systemd ma własny limit rozmiaru:

```bash
journalctl --disk-usage                     # ile miejsca zajmuje dziennik
sudo journalctl --vacuum-time=2weeks        # usunięcie wpisów starszych niż 2 tygodnie
```

## Harmonogram - cron
---
**cron** to usługa, która co minutę sprawdza listę zadań i uruchamia te, których czas nadszedł. Każdy użytkownik ma własną listę zadań - **crontab**.

| Polecenie          | Działanie                                                        |
| ------------------ | ---------------------------------------------------------------- |
| `crontab -e`       | edycja zadań bieżącego użytkownika                               |
| `crontab -l`       | lista zadań                                                      |
| `sudo crontab -e`  | edycja zadań roota                                               |
| `crontab -r`       | **usunięcie wszystkich** zadań bez pytania                       |

>[!warning] `-r` zamiast `-e`
>Klawisze `e` i `r` leżą obok siebie, a `crontab -r` od razu usuwa całą listę zadań. Przed większymi zmianami warto zapisać kopię: `crontab -l > crontab.bak`.

Przy pierwszym `crontab -e` system pyta o edytor - wybór `nano` to zwykle `1`.

### Składnia

Każda linia to jedno zadanie: pięć pól czasu i polecenie.

```
┌──────── minuta (0-59)
│ ┌────── godzina (0-23)
│ │ ┌──── dzień miesiąca (1-31)
│ │ │ ┌── miesiąc (1-12)
│ │ │ │ ┌ dzień tygodnia (0-7; 0 i 7 to niedziela)
│ │ │ │ │
* * * * *  polecenie
```

| Znak  | Znaczenie                    | Przykład w polu godziny            |
| ----- | ---------------------------- | ---------------------------------- |
| `*`   | każda wartość                | co godzinę                         |
| `,`   | lista wartości               | `8,12,16` - o 8, 12 i 16           |
| `-`   | zakres                       | `8-16` - od 8 do 16                |
| `/`   | co ile                       | `*/2` - co 2 godziny               |

| Wpis                    | Kiedy                                         |
| ----------------------- | --------------------------------------------- |
| `*/5 * * * *`           | co 5 minut                                    |
| `0 * * * *`             | o pełnej godzinie                             |
| `30 2 * * *`            | codziennie o 2:30                             |
| `0 8 * * 1-5`           | w dni robocze o 8:00                          |
| `0 0 1 * *`             | pierwszego dnia miesiąca o północy            |
| `@reboot`               | raz, przy starcie systemu                     |
| `@daily`                | raz dziennie (o północy)                      |

>[!attention] Środowisko zadań cron
>Zadanie uruchamiane przez cron nie ma środowiska terminala:
>- ścieżka wyszukiwania poleceń jest ograniczona - w zadaniach podaje się **pełne ścieżki** do programów i skryptów (`which polecenie` pokaże ścieżkę),
>- wynik polecenia nie trafia na ekran - przekierowuje się go do pliku: `>> /var/log/zadanie.log 2>&1`,
>- znak `%` ma w crontabie specjalne znaczenie (nowa linia) - w poleceniu trzeba go zapisać jako `\%` lub przenieść polecenie do skryptu.

### Zadania systemowe

Oprócz crontabów użytkowników zadania można umieścić w plikach systemowych:

| Plik / katalog                         | Zastosowanie                                                    |
| -------------------------------------- | --------------------------------------------------------------- |
| `/etc/crontab`, `/etc/cron.d/`         | zadania w formacie crontab z dodatkowym polem **użytkownika** przed poleceniem: `30 2 * * * root /usr/local/bin/backup.sh` |
| `/etc/cron.daily/`, `cron.weekly/`, `cron.monthly/` | skrypty uruchamiane raz dziennie / w tygodniu / w miesiącu - wystarczy umieścić w katalogu plik wykonywalny |

Wykonanie zadań widać w logach: `grep CRON /var/log/syslog` (Ubuntu) lub `journalctl -u cron` (Ubuntu i Debian).

>[!info]- Alternatywy: `at` i timery systemd
>**`at`** uruchamia polecenie jednorazowo o podanej godzinie (pakiet `at`):
>```bash
>echo "/usr/local/bin/backup.sh" | at 22:00
>atq            # lista zaplanowanych zadań
>```
>**Timery systemd** to nowocześniejsza alternatywa dla crona - zadanie jest usługą (zobacz [[Usługi i systemd#Pliki jednostek]]), a harmonogram opisuje plik `.timer`, np. `/etc/systemd/system/backup.timer`:
>```ini
>[Timer]
>OnCalendar=*-*-* 02:30
>Persistent=true
>
>[Install]
>WantedBy=timers.target
>```
>Włączenie: `sudo systemctl enable --now backup.timer`, lista timerów: `systemctl list-timers`. `Persistent=true` sprawia, że zadanie pominięte przy wyłączonym komputerze wykona się po jego uruchomieniu.

## Przykład krok po kroku
---
Codzienna kopia zapasowa katalogu `/srv/dane` o 2:30:

```bash
sudo mkdir -p /backup                          # 1. katalog na kopie
sudo nano /usr/local/bin/backup.sh             # 2. skrypt
```

```bash
#!/bin/bash
tar -czf /backup/dane-$(date +%F).tar.gz /srv/dane
```

`$(date +%F)` wstawia bieżącą datę, np. `dane-2026-12-06.tar.gz`.

```bash
sudo chmod +x /usr/local/bin/backup.sh         # 3. prawo wykonania
sudo /usr/local/bin/backup.sh                  # 4. test ręczny
ls -lh /backup                                 # 5. czy kopia powstała
sudo crontab -e                                # 6. dopisanie zadania roota:
```

```
30 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

Następnego dnia: `ls -lh /backup` oraz `sudo cat /var/log/backup.log` (pusty plik oznacza brak błędów).

## Typowe błędy
---

| Komunikat / sytuacja                                  | Przyczyna i rozwiązanie                                                    |
| ----------------------------------------------------- | -------------------------------------------------------------------------- |
| zadanie działa ręcznie, ale nie z crona               | Brak pełnej ścieżki do programu, skrypt bez prawa wykonania (`chmod +x`) lub niezabezpieczony `%`. Przekieruj wynik do pliku i sprawdź komunikat. |
| zadanie uruchamia się o złej godzinie                 | Inna strefa czasowa systemu. Sprawdź `timedatectl`, ustaw: `sudo timedatectl set-timezone Europe/Warsaw`. |
| plik w `/etc/cron.d/` jest ignorowany                 | Nazwa pliku zawiera kropkę lub brak pola użytkownika w linii zadania.       |
| zniknęły wszystkie zadania                            | Użyto `crontab -r`. Przywróć z kopii: `crontab crontab.bak`.               |
| brak pliku `/var/log/syslog` lub `auth.log`           | Debian 12 i nowsze - logi są tylko w `journalctl`.                         |
| `Permission denied` przy odczycie logów               | Logi czyta tylko root i grupa `adm`. Użyj `sudo`.                          |

---
← [[Montowanie]] | [[Konfiguracja sieci]] →
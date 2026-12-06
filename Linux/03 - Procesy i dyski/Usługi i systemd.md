---
title: Usługi i systemd
tags:
  - linux
  - level/intermediate
draft: false
---
**systemd** to pierwszy proces uruchamiany przez jądro (PID 1). Uruchamia system i zarządza usługami: startuje je przy rozruchu, restartuje po awarii i zbiera ich logi. Usługami steruje się poleceniem `systemctl`, a logi przegląda poleceniem `journalctl`.

## Pojęcia
---
**Jednostka** (*unit*) - obiekt zarządzany przez systemd, opisany plikiem konfiguracyjnym. Rodzaj jednostki określa końcówka nazwy:

| Końcówka   | Rodzaj                                                         |
| ---------- | -------------------------------------------------------------- |
| `.service` | usługa, np. `ssh.service`, `apache2.service`                   |
| `.socket`  | gniazdo sieciowe uruchamiające usługę przy pierwszym połączeniu |
| `.timer`   | uruchamianie usługi o określonym czasie (alternatywa dla cron) |
| `.target`  | grupa jednostek, np. `multi-user.target` - system w trybie tekstowym |

Końcówkę `.service` można w poleceniach pomijać: `systemctl status ssh`.

>[!attention] `active` a `enabled` to dwie różne rzeczy
>- **active / inactive** - czy usługa działa **teraz**. Zmieniają to `start` i `stop`.
>- **enabled / disabled** - czy usługa uruchomi się **przy starcie systemu**. Zmieniają to `enable` i `disable`.
>
>Usługa może działać, ale nie uruchomić się po restarcie (`active`, `disabled`), albo być włączona, ale chwilowo zatrzymana (`inactive`, `enabled`).

## systemctl
---
Polecenia zmieniające stan usług wymagają `sudo`.

| Polecenie                        | Działanie                                                            |
| -------------------------------- | -------------------------------------------------------------------- |
| `systemctl status usługa`        | stan usługi i ostatnie linie jej logów                               |
| `systemctl start usługa`         | uruchomienie                                                         |
| `systemctl stop usługa`          | zatrzymanie                                                          |
| `systemctl restart usługa`       | zatrzymanie i ponowne uruchomienie                                   |
| `systemctl reload usługa`        | ponowne wczytanie konfiguracji bez zatrzymywania usługi              |
| `systemctl enable usługa`        | uruchamianie przy starcie systemu                                    |
| `systemctl disable usługa`       | wyłączenie uruchamiania przy starcie                                 |
| `systemctl enable --now usługa`  | `enable` i `start` jednocześnie                                      |
| `systemctl is-active usługa`     | krótka odpowiedź: `active` / `inactive` / `failed`                   |
| `systemctl is-enabled usługa`    | krótka odpowiedź: `enabled` / `disabled`                             |
| `systemctl list-units --type=service` | działające usługi                                               |
| `systemctl --failed`             | usługi, które zakończyły się błędem                                  |
| `systemctl mask usługa`          | całkowita blokada - usługi nie da się uruchomić nawet ręcznie (`unmask` - odblokowanie) |

>[!tip] `restart` czy `reload`
>`reload` wczytuje nową konfigurację bez przerywania bieżących połączeń - obsługują go m.in. `apache2`, `named` i `ssh`. `restart` zawsze działa, ale na chwilę zatrzymuje usługę. Jeśli usługa nie obsługuje `reload`, `systemctl` zgłosi błąd - wtedy używa się `restart`.

### Odczyt `systemctl status`

```
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: active (running) since Sun 2026-12-06 10:15:02 CET; 5min ago
   Main PID: 1123 (apache2)
     CGroup: /system.slice/apache2.service
             ├─1123 /usr/sbin/apache2 -k start
             └─1125 /usr/sbin/apache2 -k start

gru 06 10:15:02 alpha-dns systemd[1]: Started apache2.service - The Apache HTTP Server.
```

| Linia      | Znaczenie                                                                         |
| ---------- | --------------------------------------------------------------------------------- |
| `Loaded`   | plik jednostki i to, czy usługa jest włączona przy starcie (`enabled`)            |
| `Active`   | stan: `active (running)` - działa, `active (exited)` - wykonała zadanie i zakończyła się poprawnie (np. NFS), `inactive (dead)` - zatrzymana, `failed` - błąd |
| `Main PID` | numer głównego procesu usługi                                                     |
| ostatnie linie | najnowsze wpisy z logów usługi - zwykle tu widać przyczynę błędu             |

Wynik `status` jest wyświetlany w przeglądarce stron - wyjście klawiszem `q`.

## Nazwy usług
---
Nazwa usługi nie zawsze jest taka sama jak nazwa pakietu:

| Pakiet / notatka                         | Usługa                                      |
| ---------------------------------------- | ------------------------------------------- |
| `openssh-server` - [[Serwer SSH]]        | `ssh`                                       |
| `isc-dhcp-server` - [[Serwer DHCP]]      | `isc-dhcp-server`                           |
| `bind9` - [[Serwer DNS]]                 | `named` (alias: `bind9`)                    |
| `samba` - [[Serwer Samba]]               | `smbd` (oraz `nmbd` - wyszukiwanie w sieci) |
| `nfs-kernel-server` - [[Serwer NFS]]     | `nfs-kernel-server` (alias: `nfs-server`)   |
| `apache2` - [[Serwer WWW]]               | `apache2`                                   |
| `vsftpd` - [[Serwer FTP]]                | `vsftpd`                                    |
| `ufw` - [[Firewall UFW]]                 | `ufw`                                       |
| sieć w Debianie - [[Konfiguracja sieci]] | `networking`                                |

Nazwę usługi należącej do pakietu można znaleźć poleceniem `dpkg -L pakiet | grep '\.service'`.

## journalctl - logi
---
systemd zapisuje komunikaty wszystkich usług w dzienniku, który przegląda się poleceniem `journalctl`. W Debianie od wersji 12 to jedyne miejsce z logami systemowymi (zobacz [[System plików#Logi]]).

| Polecenie                           | Co pokazuje                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
| `journalctl -u usługa`              | logi jednej usługi                                           |
| `journalctl -u usługa -e`           | logi usługi od końca (najnowsze)                             |
| `journalctl -u usługa -f`           | nowe wpisy na bieżąco (wyjście: `Ctrl + C`)                  |
| `journalctl -u usługa -n 50`        | ostatnie 50 linii                                            |
| `journalctl -u usługa --since "10 min ago"` | wpisy z ostatnich 10 minut                           |
| `journalctl -b`                     | logi od ostatniego uruchomienia systemu                      |
| `journalctl -p err`                 | tylko błędy                                                  |
| `journalctl -k`                     | komunikaty jądra (np. o sprzęcie i zaporze)                  |

Opcje można łączyć: `journalctl -u apache2 -b -p err`. Zwykły użytkownik widzi tylko część logów - pełne wymagają `sudo` lub członkostwa w grupie `adm`.

## Pliki jednostek
---

| Katalog                    | Zawartość                                                          |
| -------------------------- | ------------------------------------------------------------------ |
| `/usr/lib/systemd/system/` | jednostki instalowane z pakietami - nie edytuje się ich            |
| `/etc/systemd/system/`     | jednostki administratora i zmiany nadpisujące jednostki z pakietów |

```bash
systemctl cat apache2           # wyświetla plik jednostki
sudo systemctl edit apache2     # tworzy plik z własnymi zmianami (nadpisaniami)
sudo systemctl daemon-reload    # wczytuje zmienione pliki jednostek
```

>[!example]- Własna usługa
>Plik `/etc/systemd/system/backup.service` uruchamiający skrypt jako usługę:
>```ini
>[Unit]
>Description=Kopia zapasowa katalogu /srv
>After=network.target
>
>[Service]
>Type=oneshot
>ExecStart=/usr/local/bin/backup.sh
>
>[Install]
>WantedBy=multi-user.target
>```
>`After` określa, po czym usługa ma się uruchomić, `ExecStart` - polecenie do wykonania, `Type=oneshot` - usługa wykonuje zadanie i się kończy, a `WantedBy` - przy jakim stanie systemu ma się uruchamiać po `enable`. Po utworzeniu pliku: `sudo systemctl daemon-reload` i `sudo systemctl start backup`.

## Wyłączanie i ponowne uruchamianie systemu
---
```bash
sudo systemctl reboot       # ponowne uruchomienie (to samo co: sudo reboot)
sudo systemctl poweroff     # wyłączenie (to samo co: sudo poweroff)
```

## Przykład krok po kroku
---
Usługa nie startuje po zmianie konfiguracji:

```bash
sudo systemctl restart apache2              # 1. Job for apache2.service failed...
systemctl status apache2                    # 2. stan i ostatnie linie logów
journalctl -u apache2 -e                    # 3. pełny komunikat błędu
sudo apache2ctl configtest                  # 4. test konfiguracji wskazuje plik i linię
sudo nano /etc/apache2/sites-available/b.conf   # 5. poprawka
sudo systemctl restart apache2              # 6. ponowne uruchomienie
systemctl is-active apache2                 # 7. active
```

Większość usług ma własne polecenie do sprawdzania konfiguracji przed restartem:

| Usługa          | Test konfiguracji                          |
| --------------- | ------------------------------------------ |
| SSH             | `sudo sshd -t`                             |
| DHCP            | `sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf`   |
| DNS (BIND9)     | `sudo named-checkconf`, `named-checkzone`  |
| Samba           | `testparm`                                 |
| Apache          | `sudo apache2ctl configtest`               |
| NFS             | `sudo exportfs -ra` (zgłasza błędy w `/etc/exports`) |
| netplan         | `sudo netplan try`                         |

## Typowe błędy
---

| Komunikat / sytuacja                                      | Przyczyna i rozwiązanie                                                    |
| --------------------------------------------------------- | -------------------------------------------------------------------------- |
| `Job for ... failed because the control process exited with error code` | Usługa nie wystartowała - zwykle błąd w konfiguracji. Sprawdź `systemctl status` i `journalctl -u`. |
| `Unit ... .service not found`                             | Zła nazwa usługi (np. `samba` zamiast `smbd`) lub niezainstalowany pakiet. |
| `Warning: The unit file ... changed on disk. Run 'systemctl daemon-reload'` | Zmieniono plik jednostki. Wykonaj `sudo systemctl daemon-reload`. |
| usługa nie działa po restarcie systemu                    | Usługa nie jest włączona (`enable`) albo nie wystartowała przy rozruchu - sprawdź `journalctl -b -u usługa`. |
| `Start request repeated too quickly`                      | Usługa kilka razy z rzędu nie wystartowała i systemd przestał próbować. Popraw błąd, wykonaj `sudo systemctl reset-failed usługa` i uruchom ją ponownie. |
| `Failed to start ...: Unit ... is masked`                 | Usługa jest zablokowana. Odblokuj: `sudo systemctl unmask usługa`.         |

---
← [[Procesy]] | [[Dyski i partycje]] →
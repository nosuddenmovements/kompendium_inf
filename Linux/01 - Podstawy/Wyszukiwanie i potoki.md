---
title: Wyszukiwanie i potoki
tags:
  - linux
  - level/intermediate
draft: false
---
Polecenia w Linuksie można łączyć - wynik jednego staje się danymi wejściowymi drugiego. Ta notatka opisuje szukanie plików (`find`) i tekstu (`grep`), potoki oraz przekierowania, dzięki którym z długiego wyniku polecenia można wyciągnąć tylko potrzebne informacje.

## Szukanie tekstu - `grep`
---
`grep` wyświetla linie zawierające podany wzorzec - z pliku albo z wyniku innego polecenia.

```bash
grep [OPCJE] WZORZEC [PLIK]...
```

| Opcja | Działanie                                                   |
| ----- | ----------------------------------------------------------- |
| `-i`  | ignoruje wielkość liter                                     |
| `-n`  | pokazuje numery linii                                       |
| `-v`  | odwraca wynik - pokazuje linie **bez** wzorca               |
| `-r`  | szuka rekursywnie we wszystkich plikach katalogu            |
| `-l`  | pokazuje tylko nazwy plików, w których wzorzec występuje    |
| `-w`  | dopasowuje tylko całe słowa (`port` nie pasuje do `report`) |
| `-c`  | zlicza pasujące linie                                       |

```bash
grep -n PermitRootLogin /etc/ssh/sshd_config    # w której linii jest opcja
grep -ri "192.168.100" /etc/                    # gdzie w konfiguracji występuje adres
grep -v '^#' /etc/samba/smb.conf                # plik bez linii komentarzy
```

>[!info]- Wzorce 
>Wzorzec to wyrażenie regularne. Najprzydatniejsze znaki: `^` - początek linii, `$` - koniec linii, `.` - dowolny znak. Np. `'^#'` to linie zaczynające się od `#`, a `'^$'` to linie puste. Wzorzec ze znakami specjalnymi lub spacjami należy ująć w apostrofy.

## Szukanie plików - `find`
---
`find` przeszukuje drzewo katalogów i wyświetla pliki spełniające podane warunki.

```bash
find [KATALOG] [WARUNKI]
```

| Warunek          | Znaczenie                                                    |
| ---------------- | ------------------------------------------------------------ |
| `-name "wzorzec"` | nazwa pasuje do wzorca (z uwzględnieniem wielkości liter)   |
| `-iname "wzorzec"` | jak `-name`, bez uwzględniania wielkości liter             |
| `-type f` / `-type d` | tylko pliki / tylko katalogi                            |
| `-size +100M`    | większe niż 100 MB (`-` - mniejsze)                          |
| `-mtime -1`      | zmodyfikowane w ciągu ostatniej doby                         |
| `-user nazwa`    | należące do użytkownika                                      |
```bash
find /etc -name "*.conf"                 # pliki .conf w /etc
find / -iname "smb.conf" 2>/dev/null     # gdzie jest smb.conf (bez komunikatów o braku dostępu)
find /var/log -type f -size +50M         # duże pliki logów
find /home -mtime -1                     # pliki zmienione w ciągu doby
```

>[!tip] 
>Wzorzec w `-name` trzeba ująć w cudzysłów. Bez niego powłoka rozwinie `*.conf` na pliki z bieżącego katalogu, zanim `find` zacznie szukać.

## Potoki `|`
---
Potok (_pipe_) przekazuje wynik polecenia po lewej stronie jako dane wejściowe polecenia po prawej. Można łączyć dowolnie wiele poleceń.

```bash
ip a | grep inet                        # tylko linie z adresami IP
ps aux | grep ssh                       # czy działa proces ssh
dpkg -l | grep samba                    # czy pakiet samba jest zainstalowany
history | grep apt                      # wcześniej wpisane polecenia z apt
journalctl -u ssh | grep -i failed      # nieudane logowania SSH
```

Polecenia często używane w potokach:

| Polecenie       | Co robi                                                                     |
| --------------- | --------------------------------------------------------------------------- |
| `grep`          | zostawia tylko pasujące linie                                               |
| `sort`          | sortuje linie (`-n` - liczbowo, `-r` - odwrotnie)                           |
| `uniq`          | usuwa powtarzające się sąsiednie linie (`-c` - zlicza je); zwykle po `sort` |
| `wc -l`         | zlicza linie                                                                |
| `head` / `tail` | zostawia pierwsze / ostatnie linie                                          |
| `less`          | pozwala przewijać długi wynik                                               |

```bash
grep -v '^#' /etc/ssh/sshd_config | grep -v '^$'    # tylko aktywne ustawienia
cat /etc/passwd | wc -l                              # liczba kont w systemie
du -sh /var/log/* | sort -h | tail -5                # 5 największych elementów w /var/log
```

### Przekierowania
---
Każde polecenie ma wyjście standardowe (wynik) i wyjście błędów (komunikaty o błędach). Oba trafiają domyślnie na ekran, ale można je przekierować do pliku.

| Zapis          | Działanie                                                               |
| -------------- | ----------------------------------------------------------------------- |
| `> plik`       | zapisuje wynik do pliku, **nadpisując** jego zawartość                  |
| `>> plik`      | dopisuje wynik na końcu pliku                                           |
| `2> plik`      | zapisuje komunikaty o błędach do pliku                                  |
| `2>/dev/null`  | ukrywa komunikaty o błędach (`/dev/null` odrzuca wszystko, co do niego trafi) |
| `&> plik`      | zapisuje do pliku wynik i błędy razem                                   |
| `< plik`       | podaje zawartość pliku jako dane wejściowe polecenia                    |
>[!warning] `>` nadpisuje bez pytania 
>Pomyłka `>` zamiast `>>` usuwa dotychczasową zawartość pliku. Przed przekierowaniem do ważnego pliku zrób jego kopię.

## Zapis do plików systemowych - `tee`
---
Przekierowanie z `sudo` nie działa tak, jak można by się spodziewać:

```bash
sudo echo "192.168.100.10 beta" >> /etc/hosts    # Permission denied
```

`sudo` dotyczy tylko polecenia `echo`, a przekierowanie `>>` wykonuje powłoka zwykłego użytkownika, który nie ma prawa zapisu do `/etc/hosts`. Rozwiązaniem jest `tee`, które zapisuje dane do pliku i może zostać uruchomione z `sudo`:

```bash
echo "192.168.100.10 beta" | sudo tee -a /etc/hosts    # -a dopisuje, bez -a nadpisuje
```

## Typowe błędy
---

| Komunikat / sytuacja                                  | Przyczyna i rozwiązanie                                                     |
| ----------------------------------------------------- | --------------------------------------------------------------------------- |
| `ps aux \| grep nazwa` zawsze pokazuje jedną linię    | To sam proces `grep`. Jeśli jest to jedyny wynik, szukany proces nie działa. |
| `Permission denied` przy `sudo ... > plik`            | Przekierowanie wykonuje się bez `sudo`. Użyj `\| sudo tee plik`.            |
| `find` wyświetla dużo komunikatów `Permission denied` | Brak dostępu do części katalogów. Dodaj `2>/dev/null` lub uruchom z `sudo`. |
| plik po przekierowaniu jest pusty lub stracił zawartość | Użyto `>` zamiast `>>`, albo polecenie zakończyło się błędem, który nie trafił do pliku. |

---
← [[Praca z tekstem]] | [[Zarządzanie pakietami]] →
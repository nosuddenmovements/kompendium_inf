---
title: Uprawnienia specjalne
tags:
  - linux
  - level/advanced
draft: false
---
Podstawowe uprawnienia `rwx` (zobacz [[Uprawnienia plików]]) nie wystarczają w kilku sytuacjach: gdy zwykły użytkownik musi wykonać czynność wymagającą uprawnień roota, gdy grupa ma wspólnie pracować w jednym katalogu albo gdy dostęp trzeba nadać więcej niż jednemu użytkownikowi lub grupie. Służą do tego bity specjalne **SUID**, **SGID**, **sticky bit** oraz listy kontroli dostępu **ACL**.

## Bity specjalne
---

| Bit         | Na pliku                                                       | Na katalogu                                                         |
| ----------- | -------------------------------------------------------------- | ------------------------------------------------------------------- |
| **SUID**    | program działa z uprawnieniami **właściciela** pliku, a nie użytkownika, który go uruchomił | brak działania                       |
| **SGID**    | program działa z uprawnieniami **grupy** pliku                 | nowe pliki i podkatalogi dostają **grupę katalogu** zamiast grupy podstawowej autora |
| **sticky**  | brak działania                                                 | plik może usunąć lub przemianować tylko jego właściciel (oraz właściciel katalogu i root), nawet jeśli inni mają prawo zapisu do katalogu |

Przykłady z systemu:

| Plik / katalog     | Bit    | Po co                                                                     |
| ------------------ | ------ | ------------------------------------------------------------------------- |
| `/usr/bin/passwd`  | SUID   | zwykły użytkownik zmienia swoje hasło, a program zapisuje je w `/etc/shadow`, do którego tylko root ma dostęp |
| `/tmp`             | sticky | wszyscy mogą tworzyć pliki, ale nikt nie usunie cudzych                   |
| katalog grupowy    | SGID   | wszystkie pliki w katalogu należą do grupy projektu                       |

### Odczyt

Bity specjalne zajmują w wyniku `ls -l` miejsce uprawnienia `x`:

```
-rwsr-xr-x  root root      /usr/bin/passwd     ← s u właściciela: SUID
drwxrws---  root students  /srv/projekt        ← s u grupy: SGID
drwxrwxrwt  root root      /tmp                ← t u pozostałych: sticky
```

Mała litera (`s`, `t`) oznacza, że pod spodem jest również `x`. **Wielka** litera (`S`, `T`) oznacza bit specjalny bez `x` - zwykle to błąd w ustawieniach, bo bit nie ma wtedy sensu.

### Ustawianie

Zapis symboliczny:

```bash
sudo chmod u+s program          # SUID
sudo chmod g+s /srv/projekt     # SGID
sudo chmod +t /srv/wspolny      # sticky
sudo chmod g-s /srv/projekt     # usunięcie bitu
```

W zapisie ósemkowym bity specjalne są **czwartą cyfrą z przodu**: SUID = 4, SGID = 2, sticky = 1.

| Wartość | Znaczenie                                      |
| ------- | ---------------------------------------------- |
| `4755`  | SUID + `rwxr-xr-x`                             |
| `2770`  | SGID + `rwxrwx---` - katalog grupowy           |
| `1777`  | sticky + `rwxrwxrwx` - jak `/tmp`              |
| `3770`  | SGID i sticky (2+1) + `rwxrwx---`              |

>[!warning] SUID a bezpieczeństwo
>Program z SUID należący do roota działa jako root - błąd w takim programie może dać zwykłemu użytkownikowi pełną kontrolę nad systemem. Nie nadaje się SUID własnym programom ani kopiom poleceń systemowych. Listę plików z SUID wyświetla:
>```bash
>find / -perm -4000 -type f 2>/dev/null
>```
>Linux ignoruje SUID na skryptach (np. `.sh`) - działa tylko na programach skompilowanych.

## ACL - listy kontroli dostępu
---
Zwykłe uprawnienia pozwalają określić tylko jednego właściciela i jedną grupę. **ACL** (*Access Control List*) dodaje uprawnienia dla kolejnych, wybranych użytkowników i grup - np. katalog grupy `students`, do którego dodatkowo `teacher` ma prawo odczytu.

Polecenia pochodzą z pakietu `acl` (jeśli ich brak: `sudo apt install acl`).

| Polecenie                                  | Działanie                                                        |
| ------------------------------------------ | ---------------------------------------------------------------- |
| `getfacl plik`                             | wyświetla wszystkie uprawnienia, także ACL                        |
| `setfacl -m u:teacher:rx katalog`          | nadaje użytkownikowi `teacher` uprawnienia `r-x`                  |
| `setfacl -m g:admins:rwx katalog`          | nadaje grupie `admins` uprawnienia `rwx`                          |
| `setfacl -x u:teacher katalog`             | usuwa wpis ACL dla użytkownika                                   |
| `setfacl -b katalog`                       | usuwa wszystkie wpisy ACL                                        |
| `setfacl -d -m u:teacher:rx katalog`       | **domyślny ACL** - dziedziczony przez nowe pliki i podkatalogi   |
| `setfacl -R -m u:teacher:rX katalog`       | rekursywnie, dla istniejącej zawartości (`X` - `x` tylko katalogom) |

Plik lub katalog z ACL ma w wyniku `ls -l` znak `+` za uprawnieniami: `drwxrws---+`.

```
$ getfacl /srv/projekt
# file: srv/projekt
# owner: root
# group: students
user::rwx
user:teacher:r-x
group::rwx
mask::rwx
other::---
```

>[!info] Maska ACL
>Wpis `mask` ogranicza maksymalne uprawnienia wszystkich dodatkowych wpisów ACL i grupy. Polecenie `chmod` zmieniające uprawnienia grupy zmienia w rzeczywistości maskę - np. `chmod g-w` odbierze zapis także użytkownikom dodanym przez ACL. Faktyczne uprawnienia `getfacl` pokazuje w komentarzu `#effective:`.

`setfacl -m` nadaje uprawnienia tylko istniejącym plikom. Aby obejmowały także pliki tworzone później, potrzebny jest dodatkowo domyślny ACL (`-d`).

## Przykład krok po kroku
---
Katalog projektu dla grupy `students`: członkowie grupy tworzą i edytują pliki, ale nie mogą usuwać cudzych, a `teacher` ma prawo odczytu wszystkiego.

```bash
sudo mkdir -p /srv/projekt
sudo chown root:students /srv/projekt
sudo chmod 3770 /srv/projekt                         # SGID + sticky + rwxrwx---
sudo setfacl -m u:teacher:rx /srv/projekt            # teacher - odczyt katalogu
sudo setfacl -d -m u:teacher:rx /srv/projekt         # teacher - odczyt nowych plików
sudo setfacl -d -m g::rwx /srv/projekt               # grupa może edytować nowe pliki
ls -ld /srv/projekt                                  # drwxrws--T+ root students
```

Wielkie `T` jest tu poprawne - pozostali nie mają żadnych uprawnień (brak `x`), a sticky bit dotyczy członków grupy. Sprawdzenie:

```bash
sudo -u student1 touch /srv/projekt/plik1     # student1 tworzy plik
sudo -u student2 rm /srv/projekt/plik1        # student2 nie może go usunąć: Operation not permitted
sudo -u teacher ls /srv/projekt               # teacher widzi zawartość
```

## Typowe błędy
---

| Komunikat / sytuacja                                       | Przyczyna i rozwiązanie                                                    |
| ---------------------------------------------------------- | -------------------------------------------------------------------------- |
| `S` lub `T` zamiast `s` lub `t` w `ls -l`                  | Bit specjalny bez uprawnienia `x` w danej kategorii. Dodaj `x`, jeśli bit ma działać (wyjątek: przykład wyżej). |
| SUID na skrypcie nie działa                                | Linux ignoruje SUID na skryptach. Do nadawania uprawnień do konkretnych poleceń służy [[sudo i root\|sudo]]. |
| nowe pliki w katalogu grupowym mają grupę autora           | Brak SGID na katalogu (`chmod g+s`).                                       |
| `setfacl: command not found`                               | Brak pakietu `acl`.                                                        |
| użytkownik z ACL nie ma dostępu do nowych plików           | Brak domyślnego ACL (`setfacl -d -m ...`).                                 |
| ACL ustawiony, a uprawnienia mniejsze niż nadane           | Ogranicza je maska - sprawdź `#effective:` w `getfacl`, popraw `setfacl -m m::rwx`. |
| kopia pliku nie ma ACL                                     | `cp` bez opcji nie kopiuje ACL. Użyj `cp -a`.                              |

---
← [[sudo i root]] | [[Procesy]] →
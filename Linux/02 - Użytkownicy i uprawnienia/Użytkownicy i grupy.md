---
title: Użytkownicy i grupy
aliases:
tags:
  - linux
  - level/beginner
draft: false
---
Linux jest systemem wieloużytkownikowym - każdy plik i proces należy do jakiegoś użytkownika, a od tego, kim jest użytkownik i do jakich grup należy, zależy, co może zrobić w systemie. Ta notatka opisuje zakładanie i zarządzanie kontami oraz grupami. Same uprawnienia do plików opisano w [[Uprawnienia plików]].
 
## Pojęcia
---
**Użytkownik** - konto identyfikowane przez system numerem **UID** (nazwa służy tylko ludziom). 
 
**Grupa** - zbiór użytkowników identyfikowany numerem **GID**. Pozwala nadać uprawnienia wielu osobom naraz, np. całej grupie `students`.
 
**Grupa podstawowa** - każdy użytkownik ma jedną; nowe pliki użytkownika należą do tej grupy. W Ubuntu i Debianie przy tworzeniu konta powstaje grupa podstawowa o tej samej nazwie (użytkownik `student1` → grupa `student1`).
 
**Grupy dodatkowe** - pozostałe grupy, do których należy użytkownik, np. `sudo` czy `students`.
 
| Rodzaj konta              | UID         | Przykłady                                    |
| ------------------------- | ----------- | -------------------------------------------- |
| administrator             | 0           | `root`                                       |
| konta systemowe (usług)   | 1-999       | `www-data` (Apache), `ftp`, `bind`, `nobody` |
| użytkownicy               | od 1000     | konta tworzone dla ludzi                     |
 
Konta systemowe służą do uruchamiania usług z ograniczonymi uprawnieniami i nie da się na nie zalogować.
 
## Pliki
---
 
| Plik           | Zawartość                                                            |
| -------------- | -------------------------------------------------------------------- |
| `/etc/passwd`  | lista kont - czytelna dla wszystkich                                 |
| `/etc/shadow`  | zaszyfrowane (zahaszowane) hasła - czytelna tylko dla roota          |
| `/etc/group`   | lista grup i ich członków                                            |
 
Plików tych nie edytuje się ręcznie - służą do tego polecenia opisane niżej.
 
>[!info]- Budowa linii w `/etc/passwd`
>```
>student1:x:1001:1001:Jan Kowalski,,,:/home/student1:/bin/bash
>```
>Pola oddzielone dwukropkami: nazwa, `x` (hasło jest w `/etc/shadow`), UID, GID grupy podstawowej, opis, katalog domowy, powłoka. Konta systemowe mają zamiast powłoki `/usr/sbin/nologin`, co uniemożliwia logowanie.
>
>Linia w `/etc/group`: `students:x:1004:student1,student2` - nazwa grupy, hasło (nieużywane), GID, członkowie (tylko ci, dla których grupa jest dodatkowa).
 
## Informacje o kontach
---
 
| Polecenie                | Co pokazuje                                      |
| ------------------------ | ------------------------------------------------ |
| `whoami`                 | nazwę bieżącego użytkownika                      |
| `id`                     | UID, GID i wszystkie grupy bieżącego użytkownika |
| `id student1`            | to samo dla podanego użytkownika                 |
| `groups student1`        | grupy użytkownika                                |
| `getent passwd student1` | linię konta z `/etc/passwd`                      |
| `getent group students`  | grupę i jej członków                             |
| `who`                    | zalogowanych użytkowników                        |
 
## Zakładanie i usuwanie kont
---
W Ubuntu i Debianie są dwa zestawy poleceń:
 
| Zadanie                 | Polecenie zalecane              | Polecenie niskopoziomowe            |
| ----------------------- | ------------------------------- | ----------------------------------- |
| utworzenie użytkownika  | `adduser student1`              | `useradd -m -s /bin/bash student1`  |
| usunięcie użytkownika   | `deluser student1`              | `userdel student1`                  |
| usunięcie z katalogiem domowym | `deluser --remove-home student1` | `userdel -r student1`        |
| utworzenie grupy        | `addgroup students`             | `groupadd students`                 |
| usunięcie grupy         | `delgroup students`             | `groupdel students`                 |
 
`adduser` działa interaktywnie: tworzy katalog domowy, ustawia powłokę i pyta o hasło oraz dane opisowe (można je pominąć klawiszem `Enter`). `useradd` bez opcji `-m` nie tworzy katalogu domowego, a konto nie ma hasła, dopóki nie ustawi się go poleceniem `passwd`.
 
Wszystkie polecenia z tej sekcji wymagają `sudo`.
 
>[!warning] `adduser: command not found` na Debianie
>Polecenia administracyjne leżą w `/usr/sbin`. Po przełączeniu na roota przez `su` (bez myślnika) ten katalog nie jest w ścieżce wyszukiwania. Należy używać `su -` (zobacz [[System plików#Ubuntu Server a Debian]]).
 
## Hasła
---
 
| Polecenie                  | Działanie                                                    |
| -------------------------- | ------------------------------------------------------------ |
| `passwd`                   | zmiana własnego hasła                                        |
| `sudo passwd student1`     | ustawienie hasła innemu użytkownikowi                        |
| `sudo passwd -l student1`  | zablokowanie konta (logowanie hasłem niemożliwe)              |
| `sudo passwd -u student1`  | odblokowanie konta                                           |
| `sudo chage -l student1`   | informacje o ważności hasła                                  |
 
Przy wpisywaniu hasła w terminalu nie pojawiają się żadne znaki, także gwiazdki - to normalne.
 
## Członkostwo w grupach
---
 
| Polecenie                          | Działanie                                               |
| ---------------------------------- | ------------------------------------------------------- |
| `sudo usermod -aG students student1` | dodanie użytkownika do grupy dodatkowej               |
| `sudo adduser student1 students`   | to samo - wersja Debiana i Ubuntu                       |
| `sudo deluser student1 students`   | usunięcie użytkownika z grupy                           |
| `sudo gpasswd -d student1 students` | to samo - działa w każdej dystrybucji                  |
| `sudo usermod -aG sudo student1`   | nadanie uprawnień administratora (grupa `sudo`, zobacz [[sudo i root]]) |
 
>[!warning] Zawsze `-aG`, nigdy samo `-G`
>`usermod -G grupa użytkownik` **zastępuje** wszystkie grupy dodatkowe użytkownika podaną grupą - użytkownik traci pozostałe, np. `sudo`. Opcja `-a` (*append*) dopisuje grupę do istniejących.
 
>[!attention] Zmiana grup działa po ponownym zalogowaniu
>Użytkownik dodany do grupy uzyska jej uprawnienia dopiero przy następnym logowaniu. W bieżącej sesji `id` nadal pokazuje stare grupy. Trzeba się wylogować i zalogować ponownie (przy SSH - połączyć od nowa).
 
## Przełączanie użytkownika
---
```bash
su - student1        # przełączenie na konto student1 (pyta o hasło student1)
exit                 # powrót do poprzedniego użytkownika
sudo -u student1 whoami    # jedno polecenie jako inny użytkownik
```
 
Myślnik w `su -` wczytuje pełne środowisko docelowego użytkownika, w tym jego katalog domowy i ścieżkę wyszukiwania poleceń.
 
## Przykład krok po kroku
---
Konta i grupa do ćwiczenia z [[Serwer Samba|Sambą]]: dwóch studentów w grupie `students` i nauczyciel.
 
```bash
sudo adduser student1                      # 1. konta - adduser zapyta o hasło
sudo adduser student2
sudo adduser teacher
sudo addgroup students                     # 2. grupa
sudo usermod -aG students student1         # 3. członkowie grupy
sudo usermod -aG students student2
getent group students                      # 4. sprawdzenie: students:x:1004:student1,student2
id student1                                # 5. grupy studenta: student1 oraz students
```
 
## Typowe błędy
---
 
| Komunikat / sytuacja                                     | Przyczyna i rozwiązanie                                                  |
| -------------------------------------------------------- | ------------------------------------------------------------------------ |
| użytkownik nie ma uprawnień grupy, do której go dodano   | Nie zalogował się ponownie po zmianie grup.                              |
| użytkownik stracił dostęp do `sudo` lub innych grup      | Użyto `usermod -G` zamiast `usermod -aG`. Dodaj brakujące grupy ponownie. |
| `adduser: command not found`                             | Brak `sudo` lub przełączenie przez `su` zamiast `su -`.                   |
| nowy użytkownik nie ma katalogu domowego                 | Konto utworzone przez `useradd` bez opcji `-m`.                          |
| `userdel: user student1 is currently used by process ...` | Użytkownik jest zalogowany lub ma uruchomione procesy. Wyloguj go przed usunięciem. |
| `adduser: The user ... already exists`                   | Konto o tej nazwie istnieje - sprawdź `getent passwd nazwa`.             |
 
---
← [[Zarządzanie pakietami]] | [[Uprawnienia plików]] →

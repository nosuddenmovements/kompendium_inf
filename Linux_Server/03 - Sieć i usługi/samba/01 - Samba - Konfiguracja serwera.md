Głównym plikiem konfiguracyjnym jest `/etc/samba/smb.conf`. Otwórz go przy pomocy dowolnego edytora tekstu (np. nano lub vim).

```bash
sudo nano /etc/samba/smb.conf
```

W pliku konfiguracyjnym aby udostępnić udział (folder) należy utworzyć sekcję o poniższej strukturze.

```ini
[nazwa_udzialu]
	comment = opis udostępnionego udziału
	path = /a/b/c
		ścieżka do udostępnianych udziałów
	browsable = yes
		widoczność udostępnianego udziału w sieci
	guest ok = yes
		dostęp anonimowy, bez logowania
	writable = yes
		możliwość zapisywania danych w udziale
	valid users = user1, user2, @grupa_samba
		użytkownicy lub grupy (grupy poprzedzamy @)
	invalid users = root, zlyuser
		wykluczeni użytkownicy
	write list = user1, @grupa_zapisu
		tylko ci mają prawo zapisu
	read list = user3
		tylko odczyt (nawet jeśli writable = yes)
	force user = uzytkownik_samba
	force group = grupa_samba
		Wymuszanie użytkownika i grupy dla wszystkich operacji
	create mask = 0664
		Uprawnienia dla nowo uworzonych plików
	directory mask = 0775
		Uprawnienia dla nowo uworzonych katalogów
```

Najważniejsza jest `nazwa_udzialu` oraz ścieżka do udziału `path`. Reszta jest opcjonalna w zależności od potrzeb. 
# 2 - Utworzenie katalogu i użytkowników
---
Aby sprawdzić jak działa samba przygotuj do tego środowisko. Utwórz katalogi oraz użytkowników którym te zasoby będą udostępniane. Poniżej przykładowe środowisko do pracy z serwerem samba.

Należy utworzyć użytkowników, dla których będę udostępniane konkretne zasoby.
```bash
adduser student1
adduser student2
adduser teacher
```

Utwórz grupę `students` do której będą należeć wyłącznie `student1` i `student2`. Dodaj do nich tych użytkowników.
```bash
addgroup students

usermod -aG students student1
usermod -aG students student2
```

Utwórz kilka katalogów które będą udostępniane:
```bash
mkdir -p /srv/samba/{public,private,students,teacher}
```

Katalog `public` będzie udostępniany dla wszystkich, `private` będzie prywatny, `students` dla grupy, a `teacher` dla użytkownika.

Zmień uprawnienia tak by pasowały do wcześniejszego polecenia.
```bash
chmod -R 775 /srv/samba/public/
chmod -R 775 /srv/samba/private/
chmod -R 770 /srv/samba/students/
chmod -R 770 /srv/samba/teacher/
```

Zmień właścicieli plików.
```bash
chown nobody:nobody /srv/samba/public
chown user:user /srv/samba/private
chown nobody:students /srv/samba/students
chmod teacher:teacher /srv/samba/teacher/
```

# 3 - Dodanie użytkowników do samby
---
Po utworzeniu użytkowników należy dodać do samby tych którym chcemy udostępnić konkretne zasoby.
```bash
smbpasswd -a student1
smbpasswd -a student2
smbpasswd -a teacher
```
## 4 - Udostępnienie zasobów
---
Aby udostępnić zasoby należy dodać wpis w pliku `/etc/samba/smb.conf`, w którym można dodawać inne opcje udostępnienia.

Przykładowe wpisy według wcześniej podanych założeń.
```ini
[public]
	path = /srv/samba/public/
	comment = udzial_publiczny
	browseable = yes
	writeable = yes
	guest ok = yes
	read only = no
	
[private]
	path = /srv/samba/private/
	comment = udzial_prywatny
	browseable = yes
	writeable = yes
	read only = no
	
[teacher]
	path = /srv/samba/teacher/
	comment = udzial_nauczyciela
	browseable = yes
	writeable = yes
	read only = no
	valid user = teacher
	
[students]
	path = /srv/samba/students/
	comment = udzial_studentow
	browseable = yes
	writeable = yes
	read only = no
	valid user = @studenci
```
## 5 - Połączenie klienta.
---
Dostęp do zasobów nie wymaga od klienta instalowania pakietów. 

#### Ubuntu, Debian

Wejdź w menadżer plików, kliknij "Other Locations" na dolnym pasku. W "Connect to Server" wpisz:

`smb://adres-ip-serwera/katalog`

#### Windows 

Wejdź w eksplorator plików i wpisz w górnym pasku adres serwera:

`\\adres-ip-serwera\katalog`

Windows zapamiętuje logowania do katalogów więc po zalogowaniu się już do jednego, przy próbie zalogowania się do innego pojawi się błąd. W cmd uruchomionym w trybie administratora należy:

`net stop workstation`

następnie:

`net start workstation`

Proces trzeba powtarzać przy zasobach udostępnionych z uwierzytelnieniem.

---
%%
[[00 - Samba - Wprowadzenie]]
[[01 - Samba - Konfiguracja serwera]]
%%
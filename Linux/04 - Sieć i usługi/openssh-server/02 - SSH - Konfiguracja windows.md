## 1 - Logowanie bez klucza

Zainstaluj program PuTTY oraz PuTTYgen na Windowsa.

Uruchom program PuTTY na Windows 10.

W głównym oknie (zakładka Session):
- W polu *Host Name (or IP address)* wpisz adres IP swojego serwera.
- Upewnij się, że **Port** to `22`, a *Connection type* to `SSH`.

Kliknij przycisk **Open** na samym dole.

Ostrzeżenie o bezpieczeństwie: Podobnie jak w Linuxie, wyskoczy okienko PuTTY Security Alert informujące o nowym kluczu hosta. Kliknij Accept (lub Yes), aby zapisać go do rejestru Windowsa.

Otworzy się czarny ekran terminala z napisem:

```cmd
login as:
```

Wpisz nazwę użytkownika z serwera (np. `user`) i naciśnij Enter.

Następnie pojawi się prośba o hasło:

```cmd
user@192.168.1.50's password:
```

---
## 2 - Generowanie klucza

Na maszynie z Win10 uruchom program PuTTY Key Generator

Na dole okna w sekcji *Parameters* wybierz typ algorytmu szyfrowania oraz długość klucza podawaną bitach (Potęga liczby 2 !!!)

Kliknij *Generate* i ruszaj myszką, aby utworzyć klucz. Ten sposób generowania klucza umożliwia największą losowość.

Kliknij *Save private key*, i wybierz nazwę oraz lokalizację plku `.ppk`.
	Nie zamykaj okna!!!

Na górze okna w sekcji *Key* znajduje się klucz publiczny, który należy skopiować do pliku `.ssh/authorized_keys` na serwerze.

Zaznacz oraz skopiuj zawartość tego okna, np. `ssh-rsa AAAA ... itd`. 

Zaloguj się na serwer przy pomocy PuTTY i wejdź do pliku `.ssh/authorized_keys`

Wklej klucz `PPM`. W tym pliku mogą znajdować się też inne klucze więc najlepiej by był on bezpośrednio wklejony pod nimi jako długa linia tekstu.

Zapisz i wyjdź `Ctrl+O` i `Ctrl+X`

---
## 3 - Logowanie kluczem

W menu "drzewiastym" po prawej stronie rozwiń zakładkę *Connection - SSH - Auth* i wejdź w *Credentials*.

W polu *Private key file for authentication* wskaż lokalizacje zapisanego na kliencie Win10 klucza prywatnego `.ppk`.
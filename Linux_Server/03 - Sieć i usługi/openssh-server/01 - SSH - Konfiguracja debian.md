Domyślna konfiguracja SSH jest funkcjonalna, ale warto dostosować ją do własnych potrzeb i zwiększyć poziom bezpieczeństwa.

Główny plik konfiguracyjny serwera SSH znajduje się w `/etc/ssh/sshd_config`.

---
## 1 - Tworzenie klucza

SSH umożliwia logowanie się do serwera bez haseł za pomocą kluczy.

Na maszynie klienta wygeneruj klucze (prywatny i publiczny) w katalogu `.ssh/`.

```bash
ssh-keygen -t rsa -b 4096 -f .ssh/debky -C "user_debian"
```

`-t rsa` - wskazuje algorytm szyfrowania `RSA`
`-b 4096` - wymusza długość klucza 4096
`-f .ssh/debky` - zapisuje klucz pod własną nazwą w określonym katalogu `.ssh/`
`-C "user_debian"` - dodaje komentarz na końcu klucza, może pomóc w identyfikacji

Skopiuj klucz publiczny `.pub` na serwer linux:
```bash
ssh-copy-id -i ~/.ssh/debky.pub user@ip_serv
```

Musisz użyć flagi `-i` (*identity file*), aby wskazać Twój niestandardowy plik klucza publicznego.

---
## 2 - Połączenie kluczem

Przy każdym połączeniu musisz powiedzieć SSH, gdzie jest Twój klucz prywatny (używając flagi `-i`):

```bash
ssh -i ~/.ssh/debky user@ip_serv
```

Takie połączenie nie wymaga wpisania hasła do użytkownika.

Istnieje też możliwość automatycznego logowania bez potrzeby wskazywania za każdym razem `-i ~/.ssh/debky`
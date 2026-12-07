---
title: Firewall UFW
aliases:
  - ufw
tags:
  - linux
  - level/advanced
draft: false
---
Zapora sieciowa (*firewall*) przepuszcza lub blokuje ruch na podstawie reguł - np. „wpuszczaj połączenia na port 22 tylko z sieci 192.168.100.0/24”. W Linuksie filtrowanie wykonuje jądro systemu (mechanizm *netfilter*), a reguły ustawia się narzędziami `nftables` (`nft`) lub starszym `iptables`. Ta notatka opisuje **ufw** (*Uncomplicated Firewall*) - nakładkę, która upraszcza tworzenie reguł.
 
| System        | ufw                                                     |
| ------------- | ------------------------------------------------------- |
| Ubuntu Server | zainstalowany, domyślnie wyłączony                      |
| Debian        | do zainstalowania: `sudo apt install ufw`               |
 
## Pojęcia
---
**Ruch przychodzący** (*incoming*) - połączenia nawiązywane z sieci do serwera, np. klient łączy się z serwerem SSH. 

**Ruch wychodzący** (*outgoing*) - połączenia nawiązywane przez serwer, np. `apt update`. Odpowiedzi na połączenia już nawiązane są przepuszczane automatycznie.
 
**Domyślna polityka** - co dzieje się z ruchem, do którego nie pasuje żadna reguła. Typowe ustawienie serwera: blokować cały ruch przychodzący i zezwalać tylko na potrzebne usługi, a ruch wychodzący przepuszczać.
 
| Akcja    | Działanie                                                                           |
| -------- | ----------------------------------------------------------------------------------- |
| `allow`  | przepuszcza ruch                                                                    |
| `deny`   | odrzuca ruch bez odpowiedzi - klient czeka, aż minie limit czasu (*timeout*)         |
| `reject` | odrzuca ruch i informuje o tym nadawcę - klient od razu dostaje odmowę              |
| `limit`  | przepuszcza, ale blokuje adres, który w ciągu 30 s próbuje połączyć się 6 lub więcej razy |
 
Reguły są sprawdzane po kolei, a o losie pakietu decyduje **pierwsza** pasująca reguła.
 
## Włączenie zapory
---
>[!warning] Najpierw SSH, potem `enable`
>Przy włączeniu zapory z domyślną polityką blokowania ruchu przychodzącego zostaną zablokowane również nowe połączenia SSH. Jeśli serwer jest zarządzany zdalnie, regułę dla SSH trzeba dodać **przed** `ufw enable`.
 
```bash
sudo ufw default deny incoming       # blokuj ruch przychodzący
sudo ufw default allow outgoing      # przepuszczaj ruch wychodzący
sudo ufw allow 22/tcp                # SSH
sudo ufw enable                      # włączenie zapory (także przy kolejnych startach systemu)
sudo ufw status verbose              # stan, domyślna polityka i reguły
```
 
## Reguły
---
 
| Polecenie                                                    | Działanie                                           |
| ------------------------------------------------------------ | --------------------------------------------------- |
| `ufw allow 80/tcp`                                           | port 80, protokół TCP                               |
| `ufw allow 53`                                               | port 53, TCP i UDP                                  |
| `ufw allow 40000:40100/tcp`                                  | zakres portów (protokół jest wtedy wymagany)        |
| `ufw allow from 192.168.100.0/24`                            | cały ruch z sieci                                   |
| `ufw allow from 192.168.100.0/24 to any port 22 proto tcp`   | port 22 tylko z podanej sieci                       |
| `ufw deny from 192.168.100.50`                               | blokada adresu                                      |
| `ufw limit 22/tcp`                                           | SSH z ochroną przed zgadywaniem haseł               |
| `ufw allow OpenSSH`                                          | reguła z profilu aplikacji                          |
 
Polecenia wymagają `sudo`.
 
**Profile aplikacji** to gotowe zestawy portów instalowane razem z usługami. Listę wyświetla `sudo ufw app list`, a porty profilu - `sudo ufw app info "Apache Full"`.
 
### Usuwanie i kolejność reguł
 
```bash
sudo ufw status numbered             # reguły z numerami
sudo ufw delete 3                    # usunięcie reguły nr 3
sudo ufw delete allow 80/tcp         # usunięcie reguły przez podanie jej treści
sudo ufw insert 1 deny from 192.168.100.50    # reguła wstawiona na początek listy
sudo ufw reset                       # usunięcie wszystkich reguł i wyłączenie zapory
```
 
Nowe reguły trafiają na koniec listy. Blokadę jednego adresu w sieci, z której ruch jest przepuszczany, trzeba wstawić **przed** regułą `allow` (`insert 1`) - inaczej nigdy nie zadziała.
 
## Porty usług
---
 
| Usługa                              | Reguła                                                   |
| ----------------------------------- | -------------------------------------------------------- |
| [[Serwer SSH]]                      | `ufw allow 22/tcp` lub `ufw allow OpenSSH`               |
| [[Serwer DHCP]]                     | `ufw allow 67/udp`                                       |
| [[Serwer DNS]]                      | `ufw allow 53` (UDP i TCP) lub `ufw allow Bind9`         |
| [[Serwer WWW]]                      | `ufw allow 80/tcp`, `ufw allow 443/tcp` lub `ufw allow "Apache Full"`; strona C: `ufw allow 8080/tcp` |
| [[Serwer Samba]]                    | `ufw allow Samba`                                        |
| [[Serwer NFS]]                      | `ufw allow 2049/tcp`                                     |
| [[Serwer FTP]]                      | `ufw allow 21/tcp` (lub port z `listen_port`) oraz zakres portów pasywnych |
 
>[!info] FTP i porty pasywne
>W trybie pasywnym (domyślnym w FileZilli) dane są przesyłane przez dodatkowe połączenie na losowy port serwera. Przy włączonej zaporze zakres tych portów ustawia się w `/etc/vsftpd.conf` i otwiera w ufw:
>```
>pasv_min_port=40000
>pasv_max_port=40100
>```
>```bash
>sudo ufw allow 40000:40100/tcp
>```
>Bez tego logowanie działa, ale lista plików się nie wyświetla.
 
## Sprawdzanie
---
```bash
sudo ufw status verbose                   # aktywne reguły
nc -zv 192.168.100.1 22                   # na kliencie: czy port serwera jest osiągalny
sudo ss -tlnp                             # na serwerze: na jakich portach i adresach nasłuchują usługi
```
 
Zablokowane pakiety zapisywane są w logach - w Ubuntu w `/var/log/ufw.log`, w Debianie w dzienniku systemowym (`sudo journalctl -k | grep UFW`).
 
>[!tip] Zapora w Windows
>Zapora Windows domyślnie blokuje odpowiedzi na `ping`, więc Windows „nie odpowiada”, choć sieć działa. Ping włącza się w *Zapora Windows Defender → Ustawienia zaawansowane → Reguły przychodzące*, włączając regułę *Udostępnianie plików i drukarek* z dopiskiem *Żądanie echa* dla ICMPv4 (w angielskiej wersji: *Echo Request - ICMPv4-In*). Ubuntu i Debian z ufw odpowiadają na `ping` domyślnie.
 
## Typowe błędy
---
 
| Komunikat / sytuacja                                       | Przyczyna i rozwiązanie                                                     |
| ---------------------------------------------------------- | --------------------------------------------------------------------------- |
| po `ufw enable` zerwane połączenie SSH                     | Brak reguły dla portu 22. Dodaj ją z konsoli serwera (`ufw allow 22/tcp`).   |
| reguły dodane, ale niczego nie blokują                     | Zapora jest wyłączona - `ufw status` pokazuje `Status: inactive`. Wykonaj `ufw enable`. |
| usługa działa lokalnie, ale nie z sieci                    | Brak reguły w zaporze albo usługa nasłuchuje tylko na `127.0.0.1` - sprawdź `ss -tlnp`. |
| reguła `deny` dla adresu nie działa                        | Wcześniejsza reguła `allow` przepuszcza ruch. Wstaw blokadę na początek: `ufw insert 1 deny ...`. |
| `ERROR: Could not find a profile matching '...'`           | Błędna nazwa profilu (wielkość liter ma znaczenie) lub usługa nie jest zainstalowana. Sprawdź `ufw app list`. |
| klient czeka długo i dostaje `timeout` zamiast odmowy      | Działanie akcji `deny`. Akcja `reject` daje natychmiastową odmowę.          |
 
## Zobacz też
---
- [[Konfiguracja sieci]] - diagnostyka połączenia (`ping`, `ss`)
- [[Routing]] - przekazywanie pakietów między sieciami
 
## Źródła
---
https://linuxconfig.org/how-to-install-and-use-ufw-firewall-on-linux
https://netbe.pl/konfiguracja-firewalla-linux-ufw-iptables-kompleksowy-przewodnik/

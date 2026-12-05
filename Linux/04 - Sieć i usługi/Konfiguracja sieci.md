---
title: Konfiguracja sieci
aliases:
  - Konfiguracja karty sieciowej
tags:
  - linux
  - ipv4
  - level/beginner
draft:
---
Notatka opisuje sprawdzanie i ustawianie adresacji IP w Ubuntu Server i Debianie oraz podstawowe polecenia do diagnozowania problemów z siecią.
 
## Nazwy interfejsów
---
Karty sieciowe mają nazwy zależne od typu i miejsca podłączenia, np. `enp0s3`: `en` - Ethernet, `p0` - magistrala PCI nr 0, `s3` - gniazdo nr 3. Karty Wi-Fi zaczynają się od `wl`, a `lo` to interfejs pętli zwrotnej (*loopback*, `127.0.0.1`), obecny w każdym systemie.
 
W VirtualBox kolejne karty maszyny to zwykle `enp0s3`, `enp0s8`, `enp0s9`.
 
## Sprawdzanie konfiguracji
---
 
| Polecenie             | Co pokazuje                                                     |
| --------------------- | --------------------------------------------------------------- |
| `ip a`                | interfejsy, ich stan (`UP` / `DOWN`), adresy IP i MAC           |
| `ip -br a`            | to samo w skróconej formie - jedna linia na interfejs           |
| `ip r`                | tablica routingu, w tym brama domyślna (`default via ...`)      |
| `resolvectl status`   | serwery DNS (Ubuntu)                                            |
| `cat /etc/resolv.conf` | serwery DNS (Debian)                                           |
| `hostname -I`         | same adresy IP hosta                                            |
 
>[!info] `ifconfig` i inne starsze polecenia
>`ifconfig`, `route`, `netstat` i `arp` pochodzą z pakietu `net-tools`, który nie jest już domyślnie instalowany. Ich odpowiedniki to: `ifconfig` → `ip a`, `route` → `ip r`, `netstat` → `ss`, `arp` → `ip neigh`.
 
## Konfiguracja tymczasowa - `ip`
---
Zmiany wprowadzone poleceniem `ip` działają od razu, ale **znikają po restarcie** systemu. Przydają się do szybkiego testu.
 
```bash
sudo ip addr add 192.168.100.128/24 dev enp0s8      # dodanie adresu
sudo ip link set enp0s8 up                          # włączenie interfejsu
sudo ip route add default via 192.168.100.1         # brama domyślna
sudo ip addr flush dev enp0s8                       # usunięcie wszystkich adresów z interfejsu
```
 
## Konfiguracja stała - Ubuntu (netplan)
---
Ubuntu Server konfiguruje sieć przez **netplan** - pliki YAML w `/etc/netplan/`.
 
>[!warning] cloud-init
>Instalator tworzy plik `/etc/netplan/50-cloud-init.yaml`, którym zarządza `cloud-init` - ręczne zmiany w tym pliku mogą zostać nadpisane po restarcie. Lepiej wyłączyć zarządzanie siecią przez `cloud-init` i utworzyć własny plik:
>```bash
>echo "network: {config: disabled}" | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
>sudo mv /etc/netplan/50-cloud-init.yaml /etc/netplan/01-siec.yaml
>```
 
Przykład dla maszyny z dwiema kartami: `enp0s3` (NAT VirtualBoxa - Internet, adres z DHCP) oraz `enp0s8` (sieć wewnętrzna - adres statyczny):
 
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      addresses:
        - 192.168.100.1/24
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```
 
Gdy interfejs ze statycznym adresem ma prowadzić do Internetu (jedyna karta w maszynie), dodaje się bramę domyślną:
 
```yaml
    enp0s8:
      addresses:
        - 192.168.100.128/24
      routes:
        - to: default
          via: 192.168.100.1
      nameservers:
        addresses: [192.168.100.1]
```
 
| Klucz                    | Znaczenie                                                   |
| ------------------------ | ----------------------------------------------------------- |
| `dhcp4: true`            | adres IPv4 z serwera DHCP                                   |
| `addresses`              | adresy statyczne z maską w zapisie CIDR (`/24`)             |
| `routes` - `to: default` | brama domyślna (starszy zapis `gateway4` jest przestarzały) |
| `nameservers`            | serwery DNS (`addresses`) i domena wyszukiwania (`search`)  |
 
```bash
sudo chmod 600 /etc/netplan/01-siec.yaml    # netplan ostrzega, gdy plik jest czytelny dla innych
sudo netplan try                            # zastosowanie z automatycznym wycofaniem po 120 s, jeśli nie potwierdzisz Enterem
sudo netplan apply                          # zastosowanie zmian
```
 
>[!attention] Składnia YAML
>Wcięcia wyłącznie **spacjami** (zwykle po 2) - tabulator powoduje błąd. Poziom wcięcia określa, do czego należy dany klucz, a po dwukropku musi być spacja. Tabulatory wykryje `cat -A plik` (widoczne jako `^I`), a w `nano` można ich uniknąć, uruchamiając go z opcją `-E` (zobacz [[Praca z tekstem]]).
 
>[!tip] `netplan try` przy pracy zdalnej
>Jeśli łączysz się z serwerem przez [[Serwer SSH|SSH]], błędna konfiguracja może odciąć połączenie. `netplan try` przywróci poprzednie ustawienia, jeśli nie zdążysz potwierdzić zmian.
 
## Konfiguracja stała - Debian (ifupdown)
---
Debian konfiguruje sieć w pliku `/etc/network/interfaces`:
 
```
auto lo
iface lo inet loopback
 
auto enp0s3
iface enp0s3 inet dhcp
 
auto enp0s8
iface enp0s8 inet static
    address 192.168.100.10/24
```
 
Gdy karta ze statycznym adresem ma prowadzić do Internetu, dopisuje się pod `address` linię `gateway 192.168.100.1`.
 
| Wpis                         | Znaczenie                                                           |
| ---------------------------- | ------------------------------------------------------------------- |
| `auto enp0s8`                | włącza interfejs przy starcie systemu (`allow-hotplug` - gdy karta zostanie wykryta) |
| `iface enp0s8 inet dhcp`     | adres z serwera DHCP                                                |
| `iface enp0s8 inet static`   | adres statyczny, podany w linii `address` (opcjonalnie `gateway`)   |
 
Wcięcia w tym pliku służą tylko czytelności. Serwery DNS wpisuje się do `/etc/resolv.conf`:
 
```
nameserver 192.168.100.1
nameserver 8.8.8.8
```
 
Zastosowanie zmian:
 
```bash
sudo systemctl restart networking
# lub dla jednego interfejsu:
sudo ifdown enp0s8 && sudo ifup enp0s8
```
 
>[!warning] Jedna brama domyślna
>Przy dwóch kartach bramę domyślną (`gateway`, `routes: to: default`) ustawia się tylko na **jednej** - tej, która prowadzi do Internetu. Dwie bramy domyślne powodują, że ruch wychodzi niewłaściwą kartą, a Internet działa raz tak, raz nie. Gdy karta NAT dostaje bramę z DHCP, karta sieci wewnętrznej nie potrzebuje bramy.
 
## Diagnostyka sieci
---
 
| Polecenie                   | Co robi                                                                  |
| --------------------------- | ------------------------------------------------------------------------ |
| `ping 192.168.100.1`        | sprawdza, czy host odpowiada; w Linuksie działa do przerwania `Ctrl + C` (`-c 4` - 4 pakiety) |
| `tracepath 8.8.8.8`         | pokazuje kolejne routery na drodze do celu                               |
| `traceroute 8.8.8.8`        | jak wyżej, wymaga pakietu `traceroute`                                    |
| `dig www.example.com`       | zapytanie DNS (pakiet `bind9-dnsutils`, zobacz [[Serwer DNS]])           |
| `nslookup www.example.com`  | prostsze zapytanie DNS                                                   |
| `ss -tulpn`                 | porty, na których nasłuchują usługi, i procesy, do których należą       |
| `ip neigh`                  | tablica ARP - adresy MAC hostów z sieci lokalnej                         |
 
>[!example] Kolejność sprawdzania połączenia
>Gdy „nie działa Internet”, sprawdzaj od najbliższego punktu:
>1. `ip a` - czy interfejs jest `UP` i ma poprawny adres,
>2. `ping` bramy domyślnej (adres z `ip r`) - czy działa sieć lokalna,
>3. `ping 8.8.8.8` - czy działa routing do Internetu,
>4. `ping google.com` - czy działa DNS.
>
>Jeśli działa punkt 3, a nie działa 4, problem dotyczy wyłącznie DNS.
 
### Odpowiedniki w Windows
 
| Linux                  | Windows                      |
| ---------------------- | ---------------------------- |
| `ip a`                 | `ipconfig /all`              |
| `ip r`                 | `route print`                |
| `ping -c 4`            | `ping` (domyślnie 4 pakiety) |
| `traceroute`           | `tracert`                    |
| `ss -tulpn`            | `netstat -ano`               |
| `ip neigh`             | `arp -a`                     |
| `resolvectl flush-caches` | `ipconfig /flushdns`      |
 
Więcej w [[Polecenia Windows]].
 
## Typowe błędy
---
 
| Komunikat / sytuacja                          | Przyczyna i rozwiązanie                                                                                          |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| netplan: `Invalid YAML: tabs are not allowed` | Tabulatory zamiast spacji. Zamień wcięcia na spacje.                                                             |
| netplan: `` `gateway4` has been deprecated `` | Przestarzały zapis bramy. Użyj `routes: - to: default via: ...`.                                                 |
| netplan: `Permissions for ... are too open`   | `sudo chmod 600` na pliku konfiguracyjnym.                                                                       |
| interfejs w stanie `DOWN`, bez adresu         | Brak interfejsu w konfiguracji (Debian: brak `auto`) lub odłączona karta w ustawieniach maszyny wirtualnej.      |
| ustawienia znikają po restarcie               | Konfiguracja wykonana poleceniem `ip` albo nadpisana przez `cloud-init`.                                         |
| `ping` po adresie IP działa, po nazwie - nie  | Problem z DNS. Sprawdź serwery DNS (`resolvectl status`, `/etc/resolv.conf`).                                    |
| `Destination Host Unreachable`                | Brak trasy lub host w sieci lokalnej nie odpowiada na ARP - zła podsieć, wyłączony host, inna sieć w VirtualBox. |
 
## Zobacz też
---
- [[System plików]] - różnice między Ubuntu a Debianem
- [[IPv4]] - adresacja i maski
- [[Serwer DHCP]] - automatyczne przydzielanie adresów

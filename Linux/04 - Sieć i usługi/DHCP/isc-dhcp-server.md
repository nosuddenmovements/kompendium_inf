---
title: isc-dhcp-server
tags:
  - linux
  - dhcp
draft:
---

Warto wspomnieć iż konfiguracja serwera dhcp jest ułatwiona przez istniejące przykładowe konfiguracje w pliku `dhcpd.conf` przez co wystarczy "odhashować" (usunąć znak *#*) każdej linii konfiguracji która jest nam potrzebna i ją zmienić wedle wymagań.

Znak # przed każdą linią oznacza komentarz, czyli ta linia kodu nie będzie wykonywana.
# Instalacja
---
```bash 
apt install install isc-dhcp-server
```
Po instalacji uruchom i włącz usługę serwera [[DHCP]], aby działała podczas uruchamiania systemu:
```bash
sudo systemctl start isc-dhcp-server
sudo systemctl enable isc-dhcp-server
```
Sprawdź czy usługa działa poprawnie:
```bash
sudo systemctl status isc-dhcp-server
```
Po instalacji usługi DHCP należy wybrać interfejs sieciowy (kartę sieciową #todo) dla serwera DHCP. Aby to zrobić trzeba dodać wpis w:
```bash
nano /etc/default/isc-dhcp-server
```
```txt
INTERFACESv4="enp0s8"
INTERFACESv6=
```
W cudzysłów wpisujemy nazwę interfejsu, który będzie wykorzystywany przez 
isc-dhcp-server.

Pomoc do konfiguracji serwera DHCP można wyświetlić przy pomocy:
```bash
man 5 dhcpd.conf
```
# Konfiguracja
---
Pliki konfiguracyjne przechowywane są w:
```bash
/etc/dhcp
```
Głównym plikiem dla konfiguracji usługi DHCP jest 
```bash
/etc/dhcp/dhcpd.conf
```

W pliku znajduje się wiele przykładowych konfiguracji, z których można skorzystać przez "odhashowanie" linii, lecz rekomenduje przepisać je przy własnoręcznej konfiguracji.

Przykładowa konfiguracja serwera DHCP:
- sieć: 192.168.100.0
- maska: 255.255.255.0 (inaczej /24)
- zakres adresów: 192.168.1.100 - 192.168.100.200
- adres bramy: 192.168.100.1
- serwery dns: 8.8.8.8, 8.8.4.4

Wejdź do pliku konfiguracyjnego `dhcpd.conf` i dodaj poniższe wpisy.
```conf
subnet 192.168.100.0 netmask 255.255.255.0 {
	range 192.168.100.100 192.168.100.200;
	option routers 192.168.100.1;
	option domain-name-servers 8.8.8.8 8.8.4.4;
}
```
Aby zarezerwować adres IPv4 dla konkretnego urządzenia (a raczej interfejsu sieciowego i jego [[adres_MAC|adresu MAC]]) należy dodać poniższy wpis:
```
host debian {
	hardware ethernet 08:00:00:af:57:f7;
	fixed-address 192.168.100.10;
}
```
>[!attention]-
>Zwracaj uwagę zarówno na składnię, jak i semantykę konfiguracji. Składnia obejmuje m.in. tabulatory, spacje i znaki interpunkcyjne, natomiast semantyka dotyczy znaczenia i logicznej poprawności konfiguracji. Niektóre pliki konfiguracyjne mogą nie działać prawidłowo z powodu podwójnej spacji lub braku wymaganego wcięcia za pomocą tabulatora.

Po wprowadzeniu zmian w `dhcpd.conf` należy zrestartować usługę DHCP i sprawdzić poprawność działania serwera. Aby wprowadzone zmiany były pobrane przez karty sieciowe hostów danej sieci należy [[Konfiguracja karty sieciowej|ustawić karty sieciowe hostów]] na pobieranie konfiguracji automatyczne (przez dhcp) oraz zrestartować karty sieciowe hostów (tak dla bezpieczeństwa).
```bash
systemctl restart isc-dhcp-server
systemctl status isc-dhcp-server 
```
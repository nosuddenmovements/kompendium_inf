---
title: Polecenia Windows
tags:
  - todo
draft: false
---
Podstawowe polecenia w terminalu Windows związane z komunikacją sieciową.

---
## ipconfig

Wyświetla konfigurację interfejsów sieciowych. Zwalnia i aktualizuje dzierżawy DHCP oraz wyświetla, rejestruje i usuwa nazwy DNS. Narzędzie pomocne przy wykrywaniu błędnego adresu IP, maski podsieci lub bramy domyślnej. Odpowiednik w systemach UNIX to ifconfig.

`ipconfig` - pokazuje skróconą informację o interfejsach (adres IPv4, maska podsieci, brama domyślna) dla wszystkich kart sieciowych
`ipconfig /all` - wyświetla szczegółowe informacje, w tym adres fizyczny (MAC), serwery DNS, serwer DHCP oraz informacje o dzierżawie adresu
`ipconfig /release` - zwalnia wszystkie dzierżawy adresu z DHCP
`ipconfig /renew` - wymusza odnowienie adresu IP z serwera DHCP
`ipconfig /flushdns` - czyści bufor programu rozpoznającego nazwy DNS
`ipconfig /displaydns` - wyświetla zawartość lokalnej pamięci podręcznej DNS

---
## ping

`ping` - sprawdza, czy zdalne urządzenie jest dostępne (wysyła zazwyczaj 4 pakiety)
`ping -n 4` - wysyła określoną liczbę pakietów echo (domyślnie 4)
`ping -t` - uruchamia nieprzerwane pingowanie hosta, dopóki nie zostanie przerwane (klawisze `Ctrl + C`)
`ping -l 1472` - ustawia rozmiar pakietu (w bajtach) wysyłanego do hosta (np. `-l 1472`)
`ping -a` - ustawia rozmiar pakietu (w bajtach) wysyłanego do hosta (np. `-l 1472`)

---
## tracert

`tracert` - ustala trasę (listę routerów) do lokalizacji docelowej
`tracert -d ` - nie wyświetla nazw routerów

---
## pathping

`pathping` - śledzi trasę pakietu do punktu docelowego i wyświetla informacje o utraconych pakietach dla każdego routera (serwera)

---
## netstat

Wyświetla aktywne połączenia protokołu TCP, porty, na których komputer nasłuchuje, statystykę sieci Ethernet, tabelę routingu protokołu IP, statystykę protokołu IPv4 (dla protokołów IP, ICMP, TCP i UDP) oraz statystykę protokołu IPv6 (dla protokołów IPv6, ICMPv6, TCP przez IPv6 i UDP przez IPv6). Polecenie netstat użyte bez parametrów powoduje wyświetlenie aktywnych połączeń protokołu TCP.

`netstat` - wyświetla aktywne połączenia protokołu TCP
`netstat -a` - pokazuje wszystkie aktywne połączenia protokołu TCP oraz porty protokołu TCP i UDP, na których komputer nasłuchuje
`netstat -e` - pokazuje statystykę sieci Ethernet, taką jak liczba wysłanych i odebranych bajtów i pakietów
`netstat -n`
`netstat -o` - wyświetla aktywne połączenia protokołu TCP i dołącza identyfikatory procesów (PID) poszczególnych połączeń
`netstat -p tcp`
`netstat -s`
`netstat -r` - zawartość tabeli routingu protokołu IP
`netstat -e -s` - statystyki sieci Ethernet oraz statystyki wszystkich protokołów
`netstat -n -o`  - aktywne połączenia protokołu TCP i identyfikatory procesów przy użyciu formatu numerycznego


---
## nslookup

`nslookup`

---
## netsh



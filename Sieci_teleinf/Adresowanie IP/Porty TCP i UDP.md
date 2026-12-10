---
title: Porty TCP i UDP
tags:
  - todo
  - networking
  - level/beginner
draft: false
---
Adres IP wskazuje komputer w sieci, ale na jednym komputerze działa wiele programów korzystających z sieci jednocześnie - przeglądarka, klient poczty, serwer SSH. Port to 16-bitowy numer, po którym system rozpoznaje, do którego programu (procesu) należą dane. Porty należą do [[Modele odniesienia|warstwy transportowej]] i są używane przez dwa główne protokoły tej warstwy: TCP i UDP.

## Pojęcia
---
**Numer portu** - liczba od 0 do 65535 (2¹⁶ wartości). TCP i UDP mają osobne zestawy portów - port 53/TCP i port 53/UDP to dwa różne porty.

**Gniazdo (socket)** - adres IP i port razem, zapisywane jako `192.168.100.1:22`. Jednoznacznie wskazuje program na konkretnym hoście.

**Port źródłowy i docelowy** - każdy segment TCP i datagram UDP zawiera oba. Klient wysyła dane na znany port docelowy usługi (np. 443), a jako port źródłowy system wybiera losowy, wolny numer z zakresu dynamicznego. Odpowiedź serwera wraca na ten port źródłowy.

>[!info] Wiele połączeń z jednym serwerem
>Gdy otwierasz w przeglądarce dwie karty tej samej strony, oba połączenia mają ten sam adres i port docelowy (np. `93.184.215.14:443`), ale różne porty źródłowe (np. 51234 i 51235). Po porcie źródłowym system rozróżnia, która odpowiedź należy do której karty. Połączenie jest jednoznacznie określone przez pięć wartości: protokół, adres i port źródłowy, adres i port docelowy.

## Zakresy portów
---
Numery portów przydziela organizacja IANA:

| Zakres        | Nazwa                         | Zastosowanie                                                                                         |
| ------------- | ----------------------------- | ---------------------------------------------------------------------------------------------------- |
| 0 - 1023      | dobrze znane (*well-known*)   | standardowe usługi: HTTP, SSH, DNS; w Linuksie tylko root może uruchomić na nich nasłuchującą usługę |
| 1024 - 49151  | zarejestrowane (*registered*) | usługi i aplikacje zarejestrowane przez producentów: MySQL, RDP                                      |
| 49152 - 65535 | dynamiczne (*dynamic*)        | porty źródłowe przydzielane klientom na czas połączenia                                              |
Systemy operacyjne mogą używać innego zakresu dynamicznego - Linux domyślnie 32768-60999. Lista nazw usług i ich portów znajduje się w Linuksie w pliku `/etc/services`.

## TCP i UDP
---

## Tabela portów 
--- 

| Port     | Protokół  | Usługa                                                                  |
| -------- | --------- | ----------------------------------------------------------------------- |
| 20, 21   | TCP       | [[FTP i SFTP\|FTP]] - 21: polecenia, 20: dane (w trybie aktywnym)       |
| 22       | TCP       | [[SSH]], a także SFTP i SCP                                             |
| 23       | TCP       | Telnet (nieszyfrowany, przestarzały)                                    |
| 25       | TCP       | [[SMTP]] - przesyłanie poczty między serwerami                          |
| 53       | UDP, TCP  | [[DNS]] - zapytania (UDP), duże odpowiedzi i transfer stref (TCP)       |
| 67, 68   | UDP       | [[DHCP]] - 67: serwer, 68: klient                                       |
| 69       | UDP       | TFTP - proste przesyłanie plików (np. konfiguracji urządzeń sieciowych) |
| 80       | TCP       | [[HTTP]]                                                                |
| 110      | TCP       | POP3 - pobieranie poczty                                                |
| 123      | UDP       | NTP - synchronizacja czasu                                              |
| 143      | TCP       | IMAP - dostęp do poczty na serwerze                                     |
| 161, 162 | UDP       | [[SNMP]] - 161: zapytania, 162: powiadomienia (*trap*)                  |
| 389      | TCP       | [[LDAP]] - usługi katalogowe                                            |
| 443      | TCP (UDP) | HTTPS - HTTP szyfrowany TLS; HTTP/3 używa UDP 443                       |
| 445      | TCP       | SMB - udostępnianie plików Windows                                      |
| 514      | UDP       | Syslog - zdalne zbieranie logów                                         |
| 587      | TCP       | [[SMTP]] - wysyłanie poczty przez klienta                               |
| 636      | TCP       | LDAPS - LDAP szyfrowany TLS                                             |
| 873      | TCP       | rsync - synchronizacja plików                                           |
| 3306     |           | MySQL                                                                   |
| 3389     |           | RDP                                                                     |
| 5432     |           | PostgreSQL                                                              |



## Źródła
---
https://pl.wikipedia.org/wiki/Port_protokołu
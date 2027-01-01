---
title: TCP i UDP
aliases:
  - TCP
  - UDP
  - Protokoły warstwy transportowej
tags:
  - networking
  - ipv4
  - level/beginner
draft: false
---
Protokoły [[Modele odniesienia#Warstwa 4 - transportowa|warstwy transportowej]] umożliwiają komunikację między aplikacjami i usługami działającymi na różnych hostach. Warstwa sieciowa (IP) dostarcza pakiety do właściwego komputera, ale nie gwarantuje, że wszystkie dotrą ani że dotrą w kolejności. Warstwa transportowa przekazuje dane właściwemu programowi (po numerze [[Porty TCP i UDP|portu]]) i - w zależności od protokołu - dba o ich kompletność.

Dwa główne protokoły tej warstwy to UDP - prosty i szybki, oraz TCP - niezawodny, ale bardziej złożony.

## Porównanie
---

| Cecha                             | UDP (*User Datagram Protocol*)                                           | TCP (*Transmission Control Protocol*)                           |
| --------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------- |
| połączenie                        | **bezpołączeniowy** - wysyła dane od razu                                | **połączeniowy** - przed wysłaniem danych nawiązuje połączenie  |
| potwierdzenia                     | brak - nadawca nie wie, czy dane dotarły                                 | odbiorca potwierdza odebrane dane                               |
| utracone dane                     | przepadają                                                               | są wysyłane ponownie                                            |
| kolejność                         | dane mogą dotrzeć w innej kolejności                                     | odbiorca składa dane we właściwej kolejności                    |
| kontrola przepływu i przeciążenia | brak                                                                     | dostosowuje tempo wysyłania do odbiorcy i do stanu sieci        |
| nagłówek                          | 8 bajtów                                                                 | 20-60 bajtów                                                    |
| jednostka danych                  | datagram                                                                 | segment                                                         |
| opóźnienia                        | małe                                                                     | większe - nawiązywanie połączenia, oczekiwanie na potwierdzenia |
| rozgłoszenia i multicast          | obsługuje                                                                | nie obsługuje - połączenie zawsze łączy dwa hosty               |
| przykłady                         | [[DNS]], [[DHCP]], [[VoIP]], transmisje na żywo, gry, [[TFTP]], [[SNMP]] | HTTP/HTTPS, SSH, FTP, poczta (SMTP, IMAP), bazy danych          |
 
## UDP
---
UDP przekazuje dane aplikacji bez nawiązywania połączenia i bez potwierdzeń - nadawca wysyła datagram i nie czeka na odpowiedź. Nie numeruje danych, nie wysyła ich ponownie i nie kontroluje tempa wysyłania. Dzięki temu jest szybki i ma bardzo mały narzut, a jego obsługa jest prosta.

Jeśli aplikacja korzystająca z UDP potrzebuje niezawodności, musi zadbać o nią sama - np. klient [[DNS]], który nie dostał odpowiedzi, po chwili wysyła zapytanie ponownie.

### Datagram UDP

![[datagram_udp.svg]]

| Pole             | Rozmiar | Znaczenie                                                       |
| ---------------- | ------- | --------------------------------------------------------------- |
| port źródłowy    | 16 bitów | port nadawcy - na niego wraca odpowiedź                        |
| port docelowy    | 16 bitów | port usługi u odbiorcy                                         |
| długość          | 16 bitów | długość całego datagramu (nagłówek i dane) w bajtach           |
| suma kontrolna   | 16 bitów | wykrywanie uszkodzeń datagramu; uszkodzony datagram jest odrzucany |

Cały nagłówek to tylko 4 pola i 8 bajtów.

>[!example] Kiedy UDP
>- **Krótkie zapytania i odpowiedzi** - zapytanie DNS mieści się w jednym datagramie. Nawiązywanie połączenia TCP trwałoby dłużej niż samo zapytanie.
>- **Transmisje w czasie rzeczywistym** - w rozmowie VoIP fragment dźwięku, który dotarłby z opóźnieniem, jest już bezużyteczny. Lepiej go pominąć i odtwarzać dalej, niż czekać na ponowne wysłanie.
>- **Rozgłoszenia** - [[DHCP]] wysyła zapytania do wszystkich hostów w sieci, czego TCP nie potrafi.

## TCP
---
TCP zapewnia **niezawodny strumień danych** między dwiema aplikacjami: wszystkie dane docierają, bez powtórzeń i we właściwej kolejności. Przed przesłaniem danych hosty nawiązują połączenie, każdy bajt danych ma numer, a odbiorca potwierdza, co otrzymał.

### Segment TCP

![[segment_tcp.svg|450]]

| Pole                          | Rozmiar   | Znaczenie                                                                 |
| ----------------------------- | --------- | ------------------------------------------------------------------------- |
| port źródłowy i docelowy      | 2 × 16 bitów | jak w UDP                                                              |
| numer sekwencyjny (*SEQ*)     | 32 bity   | numer pierwszego bajtu danych w segmencie                                 |
| numer potwierdzenia (*ACK*)   | 32 bity   | numer następnego bajtu, którego oczekuje odbiorca - potwierdza wszystko przed nim |
| długość nagłówka              | 4 bity    | rozmiar nagłówka (20-60 bajtów, zależnie od opcji)                        |
| flagi                         | 6 bitów (+ 2 dodatkowe) | rodzaj segmentu - tabela niżej                              |
| okno (*window*)               | 16 bitów  | ile bajtów odbiorca może jeszcze przyjąć - kontrola przepływu             |
| suma kontrolna                | 16 bitów  | wykrywanie uszkodzeń segmentu                                             |
| wskaźnik pilności             | 16 bitów  | położenie pilnych danych (z flagą `URG`) - praktycznie nieużywany         |
| opcje                         | 0-40 bajtów | m.in. maksymalny rozmiar segmentu (MSS), skalowanie okna, selektywne potwierdzenia (SACK) |
### Flagi

| Flaga | Znaczenie                                                                         |
| ----- | --------------------------------------------------------------------------------- |
| `SYN` | nawiązanie połączenia - synchronizacja numerów sekwencyjnych                      |
| `ACK` | pole numeru potwierdzenia jest ważne - ustawiona we wszystkich segmentach po pierwszym |
| `FIN` | nadawca zakończył wysyłanie danych                                                |
| `RST` | natychmiastowe przerwanie połączenia, np. gdy na porcie nie działa żadna usługa   |
| `PSH` | przekazanie danych aplikacji od razu, bez czekania na zapełnienie bufora          |
| `URG` | segment zawiera pilne dane                                                        |
### Nawiązywanie połączenia - *three-way handshake*

Przed przesłaniem danych TCP nawiązuje połączenie w trzech krokach. Każda strona losuje swój początkowy numer sekwencyjny i przekazuje go drugiej - od tej pory obie wiedzą, od jakiego numeru liczyć bajty.

```mermaid
sequenceDiagram
    participant K as Klient
    participant S as Serwer
    K->>S: SYN (SEQ=100)
    S->>K: SYN-ACK (SEQ=300, ACK=101)
    K->>S: ACK (SEQ=101, ACK=301)
    Note over K,S: połączenie nawiązane - przesyłanie danych
```

1. **SYN** - klient prosi o połączenie i podaje swój początkowy numer sekwencyjny (100).
2. **SYN-ACK** - serwer zgadza się, podaje swój numer (300) i potwierdza numer klienta: `ACK=101` oznacza „oczekuję teraz bajtu nr 101”.
3. **ACK** - klient potwierdza numer serwera (`ACK=301`). Połączenie jest nawiązane.
 
Jeśli na porcie nie działa żadna usługa, serwer odpowiada na `SYN` segmentem `RST` - klient zgłasza wtedy błąd `Connection refused`.

### Przesyłanie danych i potwierdzenia

Numer sekwencyjny rośnie o liczbę wysłanych bajtów, a odbiorca w polu `ACK` podaje numer następnego oczekiwanego bajtu:

```mermaid
sequenceDiagram
    participant K as Klient
    participant S as Serwer
    K->>S: SEQ=101, 500 bajtów danych (bajty 101-600)
    S->>K: ACK=601
    K->>S: SEQ=601, 500 bajtów danych (bajty 601-1100)
    S->>K: ACK=1101
```

**Retransmisja** - nadawca przechowuje wysłane dane, dopóki nie dostanie potwierdzenia. Jeśli potwierdzenie nie nadejdzie w określonym czasie, wysyła segment ponownie. Szybciej reaguje, gdy odbiorca kilka razy z rzędu potwierdza ten sam numer - oznacza to, że jeden segment zaginął, a kolejne doszły (*fast retransmit*).

### Okno - kontrola przepływu

Nadawca nie czeka na potwierdzenie każdego segmentu osobno - może wysłać tyle danych, ile mieści się w **oknie**, i dopiero wtedy czekać. Odbiorca w każdym segmencie podaje w polu *window*, ile bajtów jeszcze zmieści w swoim buforze. Gdy nie nadąża z przetwarzaniem, zmniejsza okno, a nadawca zwalnia. Okno przesuwa się w miarę napływania potwierdzeń, dlatego mechanizm nazywa się **oknem przesuwnym** (*sliding window*).

**Kontrola przeciążenia** działa podobnie, ale chroni sieć, a nie odbiorcę. Na początku połączenia nadawca wysyła mało danych i stopniowo zwiększa ich ilość (*slow start*). Gdy dane zaczynają ginąć, co oznacza przeciążenie gdzieś po drodze, zmniejsza ilość przesyłanych danych.

### Zakończenie połączenia

Każda strona kończy wysyłanie niezależnie, flagą `FIN`, a druga strona to potwierdza:

```mermaid
sequenceDiagram
    participant K as Klient
    participant S as Serwer
    K->>S: FIN
    S->>K: ACK
    S->>K: FIN
    K->>S: ACK
    Note over K,S: połączenie zamknięte
```

Serwer często wysyła `ACK` i `FIN` w jednym segmencie - wtedy zakończenie ma trzy kroki. Połączenie można też zerwać natychmiast segmentem `RST`.

### Stany połączenia

Stan połączeń TCP pokazują polecenia `ss -tan` (Linux) i `netstat -an` (Windows). Najczęściej widoczne stany:

| Stan                       | Znaczenie                                                                       |
| -------------------------- | ------------------------------------------------------------------------------- |
| `LISTEN`                   | usługa czeka na połączenia na porcie                                            |
| `SYN-SENT`                 | klient wysłał `SYN` i czeka na odpowiedź - długie trwanie tego stanu oznacza zwykle blokadę przez zaporę |
| `ESTABLISHED`              | połączenie nawiązane, trwa wymiana danych                                       |
| `TIME-WAIT`                | połączenie zamknięte; strona, która zamknęła je pierwsza, czeka chwilę na ewentualne spóźnione segmenty |
| `CLOSE-WAIT`               | druga strona zamknęła połączenie, a lokalna aplikacja jeszcze nie - wiele takich połączeń może oznaczać błąd w aplikacji |

>[!info] Niezawodność nad UDP - QUIC
>Protokół QUIC, używany przez HTTP/3, działa na UDP, ale sam realizuje potwierdzenia, retransmisje i szyfrowanie. Nawiązuje połączenie szybciej niż TCP z TLS, dlatego coraz więcej ruchu WWW (np. z YouTube i Google) przechodzi przez UDP 443.


%%TCP Flooding ???%%
## Częste pomyłki
---
- **„UDP jest zawodny, więc gorszy”** - UDP nie gwarantuje dostarczenia, ale w wielu zastosowaniach (DNS, VoIP) jest lepszym wyborem niż TCP. To dwa narzędzia do różnych zadań.
- **„TCP gwarantuje dostarczenie”** - TCP gwarantuje, że aplikacja dostanie kompletne dane albo informację o błędzie. Jeśli sieć jest niedostępna, dane nie dotrą także przez TCP.
- **Numer potwierdzenia jako numer odebranego segmentu** - `ACK` to numer **następnego oczekiwanego bajtu**, a nie ostatniego odebranego.
- **Handshake przy każdym przesłaniu danych** - połączenie nawiązuje się raz, a potem w jego ramach przesyła dowolną ilość danych.
- **SYN-ACK jako dwa segmenty** - to jeden segment z dwiema ustawionymi flagami.

## Zobacz też
---
- [[Porty TCP i UDP]] - porty usług i ich sprawdzanie
- [[Modele odniesienia]] - warstwa transportowa w modelu OSI i TCP/IP
- [[NAT i PAT]] - PAT rozróżnia połączenia po portach TCP i UDP

## Źródła
---
- https://www.geeksforgeeks.org/computer-networks/differences-between-tcp-and-udp/
- https://netbe.pl/zrozumiec-protokoly-sieciowe-tcp-ip-udp-http-co-musisz-wiedziec/
- https://pasja-informatyki.pl/sieci-komputerowe/zadania-warstwy-transportowej/
- RFC 9293 - Transmission Control Protocol: https://www.rfc-editor.org/rfc/rfc9293
- RFC 768 - User Datagram Protocol: https://www.rfc-editor.org/rfc/rfc768

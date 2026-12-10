---
title: TCP i UDP
aliases:
  - TCP
  - UDP
  - Protokoły warstwy transportowej
tags:
  - todo
  - networking
  - ipv4
  - level/beginner
draft: true
---
Protokoły [[Modele odniesienia#Warstwa 4 - transportowa|warstwy transportowej]] umożliwiają komunikację między aplikacjami i usługami działającymi na różnych hostach. Warstwa sieciowa (IP) dostarcza pakiety do właściwego komputera, ale nie gwarantuje, że wszystkie dotrą ani że dotrą w kolejności. Warstwa transportowa przekazuje dane właściwemu programowi (po numerze [[Porty TCP i UDP|portu]]) i - w zależności od protokołu - dba o ich kompletność.

Dwa główne protokoły tej warstwy to UDP - prosty i szybki, oraz TCP - niezawodny, ale bardziej złożony.

## UDP
---
bezpołączeniowość

## TCP
---
połączeniowość

### Nawiązywanie połączenia TCP

Przed przesłaniem danych TCP nawiązuje połączenie w trzech krokach (*three-way handshake*):


```mermaid
sequenceDiagram
    participant K as Klient
    participant S as Serwer
    K->>S: SYN
    S->>K: SYN-ACK
    K->>S: ACK
    Note over K,S: połączenie nawiązane - przesyłanie danych
    K->>S: FIN
    S->>K: ACK, FIN
    K->>S: ACK
```

### Segment TCP

![[segment_tcp.svg|450]]

## Zobacz też
---
- [[Porty TCP i UDP]] - porty TCP i UDP aplikacji 
- [[Modele odniesienia]] - model TCP/IP
## Źródła
---
- https://www.geeksforgeeks.org/computer-networks/differences-between-tcp-and-udp/
- https://netbe.pl/zrozumiec-protokoly-sieciowe-tcp-ip-udp-http-co-musisz-wiedziec/
- https://pasja-informatyki.pl/sieci-komputerowe/zadania-warstwy-transportowej/
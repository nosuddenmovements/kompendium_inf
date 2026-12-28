---
tags:
  - todo
draft: true
---
**ADSL** (*Asymmetric Digital Subscriber Line*) przesyła dane zwykłą parą telefoniczną, równocześnie z rozmowami telefonicznymi. Jest **asymetryczny** - prędkość pobierania jest wielokrotnie wyższa niż wysyłania (ADSL2+ - do ok. 24 Mb/s pobierania).
 
Mowa i dane nie przeszkadzają sobie, bo zajmują **różne pasma częstotliwości** ([[Multipleksacja z podziałem częstotliwości]]):
 
| Pasmo             | Zastosowanie                      |
| ----------------- | --------------------------------- |
| do ok. 4 kHz      | telefon (rozmowy)                 |
| ok. 25-138 kHz    | wysyłanie danych (*upstream*)     |
| ok. 138-1104 kHz  | pobieranie danych (*downstream*)  |
 
- **Splitter** (rozdzielacz) u abonenta oddziela pasmo telefonu od pasma danych; do każdego telefonu można też dołączyć **mikrofiltr**.
- Po stronie operatora linie abonentów zakańcza **DSLAM** w centrali.
- Prędkość silnie zależy od **odległości od centrali** - tłumienie pary miedzianej rośnie z długością i częstotliwością. Nowszy **VDSL2** używa szerszego pasma i osiąga ok. 100 Mb/s, ale tylko na krótkich odcinkach (kilkaset metrów).
 
>[!info]- Modulacja DMT
>ADSL dzieli pasmo na **256 podnośnych** co 4,3125 kHz (modulacja DMT - *Discrete Multi-Tone*). Modem mierzy jakość każdej podnośnej i przydziela jej tyle bitów, ile pozwala poziom zakłóceń - słabe podnośne przenoszą mniej danych albo są wyłączane ([[Modulacja]]).

![ADSL podział pasma](ADSL_frequency_plan.svg)
*Zakresy sygnału ADSL https://pl.wikipedia.org/wiki/Asymmetric_Digital_Subscriber_Line#/media/Plik:ADSL_frequency_plan.svg* 

%% Rysunek do dodania: schemat podziału pasma ADSL (telefon / upstream / downstream) oraz schemat połączenia: telefon i modem - splitter - para miedziana - DSLAM w centrali. %%
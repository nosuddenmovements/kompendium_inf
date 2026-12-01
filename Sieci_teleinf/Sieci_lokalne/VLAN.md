# VLAN
---
VLAN (*Virtual Local Area Network*) to odizolowany logicznie segment sieci w ramach większej fizycznej sieci. Do utworzenia VLANa wystarczy zarządzalny/konfigurowalny przełącznik [[Modele odniesienia|warstwy drugiej]]. Domyślnie w switchu jest utworzony VLAN 1, do którego należą wszystkie porty.

VLANy pozwalają na logiczne wydzielenie fizycznych portów [[switch|switcha]], poprzez tagowanie numerem (VLANID, VID) ramek. Zatem port switcha, którego port ma przypisany VID 2 nie przepuści ramek z tagiem 88.
# Tagowanie - IEEE 802.1Q
---
Standard IEEE 802.1Q definiuje system tagowania ramek oraz procedury podczas przesyłania otagowanych ramek przez [[bridge]] i [[switch|switche]]. 802.1Q dodaje 32-bitowy tag VLAN między źródłowym [[adres_MAC|adresem MAC]],a typem ramki. 
## Format tagu 802.1Q
#todo obraz
### Tag Protocol Identifier (TPID)
16-bajtowa wartość, która informuje użądzenie odbierające, że ramka jest oflagowana tagiem 802.1Q, przyjmuje wartość szesnastkową 0x8100.
### Tag Control Information (TCI)
16-bitowe pole z poniższymi parametrami:
#### Priority Code Point (PCP)
3-bitowa wartość określająca priorytet ramki (od 0 do 7) na potrzeby mechanizmów QoS 
#### Canonical Format Indicator (CFI)
1 bit, dawniej używany do określania formatu adresów MAC, nieużywany, obecnie ustawiony na 0
#### VLAN Identifier (VID)
12-bitowe pole przyjmujące wartość od 0 do 4095 (0x000 do 0xFFF w zapisie szesnastkowym). Skrajne wartości (0 i 4095) są zarezerwowane i nie mogą zostać wykorzystane, pozostałe mogą zostać użyte do stworzenia 4054 VLANów. Często też zarezerwowany zostaje VID 1 (default VID) do zarządzania siecią. 

%%Standard tagowania ramek VLANów jest opisany w IEEE 801.1Q. Pozwala maksymalnie na 4094 (4096 wartości z 12-bitowego pola VID pomniejszonych o wartości zarezerwowane na obu końcach zakresu, 0 i 4095)
%%
# VLAN Trunking Protocol - VTP
---
#todo 
# Sources VLAN
---
VLAN wiki:
	https://en.wikipedia.org/wiki/vlan
	https://pl.wikipedia.org/wiki/Wirtualna_sie%C4%87_lokalna
Network Basics - VLANs - Kevin Wallace Training, LLC
	  https://www.youtube.com/watch?v=i2EDnuoNC1I
Free CCNA | VLANs (Part 1) | Day 16 | CCNA 200-301 Complete Course - Jeremy's IT Lab
	https://www.youtube.com/watch?v=cjFzOnm6u1g&t=278s

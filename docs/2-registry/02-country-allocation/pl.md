# Przestrzeń adresowa i systemy autonomiczne, kraj po kraju

## Co tak naprawdę oznacza przestrzeń adresowa danego kraju

To określenie łatwo się wymyka, więc warto je doprecyzować. Przestrzeń adresowa jest przydzielana łańcuchowo: z RIR do rejestru krajowego, dalej do ISP i wreszcie do klienta. Pliki delegacji rejestrują ogniwo prowadzące od rejestru do następnego posiadacza, które w eksporcie APNIC jest oznaczone kodem kraju: to kraj klienta rejestru, a nie miejsce, w którym adresy są używane.

Liczba podana dla kraju to zatem przestrzeń adresowa, którą rejestr regionalny delegował organizacjom zarejestrowanym w tym kraju. Mówi ona o tym, gdzie leżą papiery dotyczące przydziału, a o tym, gdzie stoją maszyny, tylko w przybliżeniu.

To samo dotyczy numerów ASN, i to w jeszcze większym stopniu, bo ASN należy do organizacji, która może go rozgłaszać z dowolnego miejsca na świecie.

## Przestrzeń adresowa IPv4 według krajów (region APNIC)

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses" width="780" alt="address-space-and-autonomous"></a>

## Liczba ASN w poszczególnych krajach (region APNIC)

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs" width="780" alt="address-space-and-autonomous"></a>

## Dwa kształty

Oba wykresy pokazują te same kraje w tej samej kolejności, posortowane według przestrzeni adresowej IPv4. To celowe i właśnie dlatego są zestawione razem: kraj, który na jednym wykresie jest blisko szczytu, a na drugim daleko w dole, coś ci mówi. Czytaj je parami.

Chiny mają ponad połowę przestrzeni IPv4 w regionie, 214,7 mln adresów z około 350 mln w tym zestawieniu, ale tylko 6397 ASN. Bardzo duża pula adresów w rękach stosunkowo niewielu operatorów routingu. Duże, skoncentrowane przydziały: tak wygląda rynek, na którym garstka wielkich operatorów i dostawców chmury trzyma przestrzeń adresową, a cała reszta ją od nich wynajmuje.

Indie to lustrzane odbicie. 6253 ASN, prawie tyle co w Chinach, przy 26,3 mln adresów. Są czwarte pod względem przestrzeni adresowej i drugie pod względem systemów autonomicznych. Wiele systemów autonomicznych, a na każdy z nich mniej adresów: rozdrobniony rynek ISP z tysiącami regionalnych operatorów, z których każdy ma skromny blok i własny routing.

Indonezja pokazuje to jeszcze wyraźniej: 4027 ASN przy 13,0 mln adresów, ósme miejsce pod względem przestrzeni adresowej i trzecie pod względem systemów autonomicznych.

Bangladesz to przypadek skrajny. 2022 ASN przy 1,5 mln adresów: szesnaste miejsce pod względem przestrzeni adresowej, a mimo to liczbą ASN wyprzedza Japonię, Koreę Południową i Tajwan razem wzięte. Młody, konkurencyjny rynek ISP, na którym do podziału jest bardzo mało przestrzeni adresowej.

Na drugim końcu tej samej osi są Japonia z 1267 ASN, Tajwan z 419 i Korea Południowa z 1149. Dziesiątki milionów adresów w każdym z tych krajów, w rękach zaledwie kilkuset lub tysiąca systemów autonomicznych. To najmniej rozdrobnione rynki routingu w regionie, na których garstka dużych operatorów trzyma przestrzeń adresową i sama ją routuje.

## Najciekawsza jest proporcja

Zestaw oba wykresy, a wyjdzie z nich trzecia liczba: ASN na milion adresów, czyli przybliżona miara tego, jak rozdrobniony jest rynek routingu w danym kraju, a więc jaka część warstwy sterowania (control plane) internetu się tam znajduje.

- Chiny: około 30 ASN na milion adresów
- Indie: około 238
- Japonia: około 23
- Bangladesz: około 1367, największe rozdrobnienie w regionie

W przeliczeniu na adres rynek routingu w Indiach jest mniej więcej osiem razy bardziej rozdrobniony niż w Chinach. Skutki są jak najbardziej realne. Więcej niezależnych operatorów to bardziej zróżnicowane ścieżki, co sprzyja odporności, ale też więcej miejsc, w których błąd routingu może wysłać ruch w czarną dziurę, i znacznie więcej niezależnie zarządzanej infrastruktury, którą trzeba na bieżąco łatać.

## Dlaczego w przypadku ASN pytanie „gdzie” jest źle postawione

ASN należy do organizacji, a organizacja działa globalnie, więc powyższe liczby dla poszczególnych krajów mówią o tym, gdzie operator jest zarejestrowany, a nie gdzie jest jego sieć. Dostawca chmury zarejestrowany w jednym kraju może być źródłem prefiksów dla wszystkich kontynentów.

Uczciwie wykorzystany wykres ASN mówi więc o strukturze: do ilu niezależnych sieci należy przestrzeń adresowa kraju, a zatem ile organizacji może podejmować decyzje dotyczące jej routingu. To kwestia zarządzania internetem i warto o nią pytać.

## Zastrzeżenia

To zestawienie obejmuje rejestr Azji i Pacyfiku, ponieważ to APNIC publikuje wiersze z podziałem na kraje w tym samym eksporcie delegacji. ARIN i RIPE NCC publikują je osobno i obejmują kraje w inny sposób.

Brakuje IPv6, ponieważ wiersze IPv6 w tym samym eksporcie zawierają tylko podsumowania. Delegowane nie znaczy routowane: znaczna część przydzielonej przestrzeni IPv4 nigdy nie jest rozgłaszana w BGP. Wszystkie dane to migawka z dnia 2026-10-29.

> Jak to odtworzyć: `curl -s https://ftp.apnic.net/stats/apnic/delegated-apnic-latest`, a następnie zsumuj kolumnę `value` ze wszystkich wierszy `<cc>|ipv4|<start>|<count>|...` i tak samo dla wierszy `<cc>|asn|...`.

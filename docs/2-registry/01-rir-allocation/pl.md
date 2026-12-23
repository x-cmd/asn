# Kto co rozdaje i co z tego układu wynika

**Alokacje IPv4 według RIR**, czyli liczba bloków IPv4 delegowanych przez każdy z rejestrów.

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks" width="780" alt="who-hands-out-what-and-what-"></a>

**ASN-y przydzielone przez RIR**, czyli ile systemów autonomicznych rozdał każdy z rejestrów.

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs" width="780" alt="who-hands-out-what-and-what-"></a>

Zestaw jedno z drugim, a zobaczysz, że to nie ten sam kształt.

RIPE NCC przydziela najwięcej jednego i drugiego: 40 114 ASN-ów i 100 774 bloki IPv4. To najgęstsze środowisko routingowe na świecie, w którym duży ISP czy sieć korporacyjna zwykle dostaje własny ASN. W Europie, na Bliskim Wschodzie i w Azji Środkowej pełno jest średniej wielkości sieci, to tutaj też wyrósł wczesny komercyjny internet i narodowi operatorzy.

ARIN przydziela mniej ASN-ów niż RIPE, 33 123 wobec 40 114, ale prawie tyle samo bloków IPv4. Model północnoamerykański wygląda inaczej: garstka bardzo dużych sieci, dostawców tranzytu tier-one i chmur hyperscale, z których każda trzyma ogromną przestrzeń adresową, a długi ogon wynajmuje ją od nich.

LACNIC ma więcej ASN-ów niż APNIC, 16 128 wobec 13 981, a przy tym trzykrotnie mniej bloków IPv4 niż APNIC. W Ameryce Łacińskiej stosunkowo małą pulę adresów routuje się z dużą szczegółowością, i tak właśnie wygląda konkurencyjny rynek ISP przy ograniczonej podaży adresów.

AFRINIC jest najmniejszy: 5558 bloków i 2821 systemów autonomicznych. Jak na kontynent liczący grubo ponad miliard ludzi to niewiele i jest to najmocniejszy argument za tym, po co w ogóle istnieją rejestry regionalne. Zanim w 2005 roku powstał AFRINIC, afrykańskie sieci dostawały przestrzeń adresową od oddalonego o tysiące kilometrów ARIN, w procedurze zaprojektowanej dla instytucji północnoamerykańskich.

## Więcej mówi liczba ASN-ów

Liczba alokacji to tylko wskaźnik pośredni. Ciekawsze jest to, ile istnieje systemów autonomicznych, bo ASN to decyzja routingowa, a nie zapis księgowy.

ASN wydaje się wtedy, gdy sieć zamierza rozgłaszać własne trasy. Więcej ASN-ów w regionie to więcej niezależnie routowanych sieci, a więc większa różnorodność routingu i więcej miejsc, w których ruch może pójść nieoczekiwaną ścieżką. Region z małą liczbą ASN-ów i dużymi blokami ma bardziej płaską topologię: wydajną, ale kruchą, bo jeden problem u dostawcy upstream dotyka dużej części przestrzeni adresowej.

Stosunek tych dwóch liczb to całkiem niezła miara fragmentacji. W RIPE NCC to około 0,4 ASN na blok, w LACNIC około 0,8, w AFRINIC około 0,5. Same surowe liczby nie oddają tego, jak różnie zbudowane są te regiony.

## Rynku wtórnego tu nie widać

Jednego z najważniejszych faktów dotyczących alokacji IPv4 w powyższych liczbach nie widać. Przestrzeń adresowa wędruje. Mniej więcej w latach 2015–2022 rynek transferowanych bloków IPv4 był według niektórych szacunków wart miliardy dolarów rocznie, a duże bloki przechodziły między RIR-ami, zwykle z regionu z nadwyżką do regionu z popytem.

Pliki delegated rejestrują skutek tych transferów, bo pokazują aktualny stan posiadania, ale nie sam przepływ. Czytając dowolny wykres alokacji, warto pamiętać, że te liczby to migawka z rynku, a nie historyczne dziedzictwo. Dominacja ARIN w IPv4 nie bierze się stąd, że Ameryka Północna w 1990 roku dostała więcej; częściowo wynika z tego, że bloki się przemieściły.

## Zastrzeżenia

To są liczby alokacji, a nie adresów, i rejestr, który wydał 100 774 bloki, mógł wydać większe niż rejestr, który wydał ich 58 336. Aby bezpośrednio porównać przestrzeń adresową, potrzebujesz sumy kolumny `value`, a nawet ona mierzy przestrzeń delegowaną, a nie routowaną, bo duża część delegowanych adresów IPv4 nigdy nie jest rozgłaszana w BGP.

ASN-y to nie to samo co sieci. Jedna organizacja może mieć ich wiele, dostawca chmury działający w wielu regionach będzie ich miał dziesiątki, a jeden ASN może obejmować wiele organizacji, na przykład LIR przydzielający zasoby swoim klientom.

Te liczby się zmieniają. Delegacje odbywają się codziennie.

> Jak to odtworzyć: `curl -s https://ftp.ripe.net/pub/stats/ripencc/delegated-ripencc-latest`, a potem weź wiersze `*|ipv4|*|<n>|summary` i `*|asn|*|<n>|summary`.

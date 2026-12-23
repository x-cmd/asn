# Adresy, systemy autonomiczne i pięć rejestrów, które je rozdają

## Dwa rodzaje numerów, które odpowiadają na różne pytania

Większość ludzi wyobraża sobie internet jako stertę adresów: 1.1.1.1, 192.168.1.1, `2606:4700:4700::1111`. Adres mówi, dokąd należy dostarczyć pakiet. To hierarchiczny identyfikator przydzielany w blokach i to właśnie on faktycznie pojawia się w sieci.

Routing jednak w ogóle nie operuje na adresach. W tablicy routera nie ma wpisu „do 1.1.1.1”, jest „do AS13335, przez tego sąsiada”. Pod spodem kryje się drugi system numeracji: **Autonomous System Number**, czyli numer systemu autonomicznego. ASN identyfikuje sieć, zwykle należącą do jakiejś organizacji, która rozgłasza własne trasy w globalnym systemie BGP. Każdy prefiks IP w internecie należy do dokładnie jednego ASN.

To rozróżnienie wyjaśnia wiele rzeczy, które inaczej wyglądają dziwnie. Przestrzeń adresową można kupować, przenosić i odsprzedawać; z ASN tak się nie da, bo to identyfikator, a nie zasób, i zostaje przy tym, kto go zarejestrował. Jeden ASN może mieć ogromną liczbę adresów, a pojedynczy adres może należeć do ASN, który sam jest ISP odsprzedającym usługi tysiącom klientów. Dwie sieci w tym samym mieście mogą być w różnych ASN, a dwa ASN mogą mieć adresy w każdym kraju.

## Łańcuch alokacji

Żaden z tych numerów nie trafia prosto do osoby, która go ostatecznie używa:

```
IANA  ──►  Regional Internet Registry (RIR)  ──►  National IR (or LIR)  ──►  ISP  ──►  end customer
```

IANA trzyma szczyt przestrzeni adresowej i deleguje ją pięciu RIR, czyli instytucjom, które faktycznie dysponują tym zasobem. Większość RIR przydziela go następnie rejestrom krajowym lub regionalnym, te dużym ISP, a ci swoim klientom. Każde ogniwo tego łańcucha to delegacja i każda delegacja jest odnotowywana. Dlatego istnieją pliki statystyk delegacji i dlatego można było na ich podstawie zbudować tę stronę.

## Pięć rejestrów

| Rejestr | Region | Alokacje IPv4 | ASN |
|---|---|---|---|
| RIPE NCC | Europa, Bliski Wschód, Azja Środkowa | 100 774 | 40 114 |
| ARIN | Ameryka Północna | 81 326 | 33 123 |
| LACNIC | Ameryka Łacińska i Karaiby | 20 450 | 16 128 |
| APNIC | Azja i Pacyfik | 58 336 | 13 981 |
| AFRINIC | Afryka | 5558 | 2821 |

*(liczby alokacji z plików statystyk delegacji RIR, stan na 2026-10-29)*

RIPE NCC rozdał najwięcej jednego i drugiego, a mówi to nie tyle coś o Europie, ile o tym, jak internet budowano, a potem reorganizowano. W historii alokacji IPv4 dominują transfery i ponowne delegacje, w wyniku których to RIPE NCC ma dziś największą część każdego z tych zasobów.

ARIN jest drugi pod względem liczby alokacji, ale pierwszy pod względem przestrzeni adresowej na jeden ASN: duże bloki, mniej operatorów.

AFRINIC jest najmniejszy w obu kolumnach i właśnie z tego powodu w ogóle istnieją rejestry regionalne. Kontynent, na którym mieszka grubo ponad miliard ludzi, z 2821 systemami autonomicznymi i niewielkim udziałem w przestrzeni adresowej, to cienki plasterek warstwy sterowania internetu. Rejestry regionalne istnieją po to, żeby alokacja nie musiała odbywać się przez ocean.

## Dlaczego IPv6 zmienia rachunki

IPv4 ma około 4,3 miliarda adresów. IPv6 ma ich około 3,4 × 10³⁸, a to liczba tak wielka, że zwykłe myślenie o niedoborze w ogóle przestaje mieć zastosowanie. W przypadku IPv6 ciekawe pytanie nie brzmi już „czy wystarczy adresów”, tylko „dlaczego tak mało z nich jest w użyciu”, a to problem wdrożeń i routingu, nie alokacji.

Ta strona trzyma się IPv4, bo właśnie tam widać presję na alokacje.

## Narzędzia, które już to robią

Zapytać „do kogo należy to IP” albo „kto to jest ten ASN” jest łatwo. Odpowiadają na to cztery rodziny usług, przy czym każda odpowiada na nieco inne pytanie. Wiedza, po którą sięgnąć, oszczędza mnóstwo czasu, więc oto one.

### Same rejestry

Pięć RIR to źródło autorytatywne, bo to one dokonywały alokacji. Każdy udostępnia serwer whois, endpoint RDAP i nadający się do przetwarzania maszynowego zrzut wszystkiego, co oddelegował.

- [RIPE whois](https://www.ripe.net/manage-ips-and-asns/db/) i [rdap.db.ripe.net](https://rdap.db.ripe.net/) — alokacje dla Europy, Bliskiego Wschodu i Azji Środkowej
- [ARIN RDAP](https://rdap.arin.net/registry/ip/8.8.8.8) i `whois.arin.net/rest/net/…` — Ameryka Północna
- [APNIC whois](https://wq.apnic.net/) — Azja i Pacyfik. Uwaga: parametr to `?searchtext=`, a nie `?ip=`
- LACNIC i AFRINIC, na tej samej zasadzie

Whois jest z nich najstarszy i nadal najbardziej przydatny: port telnetowy, składnia zapytań i wynik przeznaczony do czytania przez człowieka. RDAP to jego następca, czyli te same informacje przez HTTP w formacie JSON, i to właśnie ten standard jest wymagany przez IANA.

Trzeciej opcji nie używa prawie nikt, a z punktu widzenia tej strony jest najciekawsza: plik `delegated-*-latest` publikowany przez każdy RIR. Czytelny maszynowo, kompletny, aktualizowany codziennie, bez klucza i bez limitu zapytań. Plik RIPE ma 18 MB, ARIN 13 MB, a APNIC 9 MB.

### Agregatory danych o routingu

Odpowiadają na inne pytanie: co jest faktycznie rozgłaszane w tej chwili i przez kogo.

| Usługa | Co oferuje | Klucz | Uwagi |
|---|---|---|---|
| [RIPEstat](https://stat.ripe.net/) | Ponad 60 zbiorów danych: rozmiar tablicy routingu, rozgłaszane prefiksy, przegląd ASN, sąsiedzi i ich historia, walidacja RPKI, relacje CAIDA, transfery adresów | brak | Darmowy, a RIPE sam pisze, że „nie ma limitu liczby zapytań”. Osiem równoczesnych połączeń na IP |
| [CAIDA AS Rank](https://asrank.caida.org/) | Ranking AS według ruchu, rozmiar stożka z podziałem na dostawców, peerów i klientów oraz graf relacji między AS | brak | GraphQL v2, 122 962 AS |
| [RouteViews](https://www.routeviews.org/) | Migawki globalnej tablicy routingu i surowe zrzuty MRT od 2001 roku | brak | API JSON. Dostęp gościnny to 1 zapytanie/s; z kluczem 10 zapytań/s |
| [PeeringDB](https://www.peeringdb.com/api/net) | Jakie sieci istnieją i gdzie się łączą. 35 779 sieci, 1332 IXP | brak do odczytu | Anonimowo 20/min |
| [RADb](https://www.radb.net/) | Baza obiektów IRR z lustrzaną kopią RPKI ROA | brak dla whois | whois na porcie 43 jest darmowy i anonimowy; API wyszukiwania REST to subskrypcja za 595 USD rocznie |
| [bgp.tools](https://bgp.tools/) | Najlepsze strony o ASN w sieci: prefiksy, dostawcy upstream, peerzy, RPKI, IRR | dla stron interaktywnych | Patrz niżej |
| [bgp.he.net](https://bgp.he.net/) | Zestaw narzędzi Hurricane Electric z 11 raportami statystycznymi o internecie | brak | Patrz niżej |

Dwie z nich zasługują na komentarz.

**bgp.tools ma ścianę logowania na stronach interaktywnych** — `/as/`, `/prefix/` i `/api/query.js` przekierowują na `/login?must-login`. Trzy endpointy z danymi nadal odpowiadają bez uwierzytelnienia: `bgp.tools/table.jsonl` (23,5 MB, 451 159 wierszy), `bgp.tools/asns.csv` (4,5 MB) oraz `map.bgp.tools/`, interaktywna mapa całej przestrzeni IPv4. Ich robots.txt wprost blokuje ClaudeBot, GPTBot, OAI-SearchBot i inne, więc ta witryna nie dotyka ani warstwy interaktywnej, ani API.

**bgp.he.net rysuje dobre wykresy** — sześć rodzajów plus renderowany po stronie serwera graf ścieżek AS — ale nie ma oficjalnego API, eksportu zbiorczego ani jasnej licencji na dane. Firmy trzecie i tak już scrapują go komercyjnie. Gdy potrzebujesz danych BGP, sięgaj zamiast tego po RIPEstat, RADb i RouteViews.

Z tej rodziny warto znać jeszcze jedną usługę: [iptoasn.com](https://iptoasn.com/) udostępnia do pobrania pełne mapowanie IP na ASN, odświeżane co godzinę. Publiczne API wycofano w 2020 roku, ale pliki nadal tam są i nadal za darmo.

### Komercyjne API z danymi o IP

Na pytanie „gdzie jest to IP i czyje ono jest” to najszybsza droga.

| Usługa | Klucz | Darmowy plan | Co dostajesz |
|---|---|---|---|
| [ip.guide](https://ip.guide/) | brak | brak opublikowanego limitu | Kraj, miasto, ASN, organizacja, współrzędne — komplet |
| [ipwho.is](https://ipwho.is/8.8.8.8) | brak | 1000/dzień na IP klienta | Kraj, miasto, ASN, ISP, współrzędne, strefa czasowa, waluta |
| [ip-api.com](http://ip-api.com/json/8.8.8.8) | brak | 45 zapytań/min na IP | Kraj, region, miasto, ISP, AS, nazwa AS, opóźnienie. Tylko HTTP, tylko do użytku niekomercyjnego |
| [ipinfo.io](https://ipinfo.io/8.8.8.8/json) | darmowy token do Lite | Lite jest bez limitu; stary endpoint bez klucza daje 50 tys./miesiąc i zwraca mniej | ASN, organizacja, lokalizacja, kod pocztowy, strefa czasowa, firma |
| [ipdata.co](https://ipdata.co/) | `ipdata.free` działa bez klucza | 1000 zapytań o miasto dziennie; kraj i ASN bez limitu | ASN, organizacja, miasto |
| [ipapi.co](https://ipapi.co/) | rejestracja e-mailem | 30 000/miesiąc, ale ≤1000/dzień | ASN i organizacja |

Zwracają niemal identyczne pola, bo pod spodem wszystkie czytają te same bazy GeoIP.

### Wiersz poleceń

Implementacją referencyjną jest [github.com/nitefood/asn](https://github.com/nitefood/asn) — skrypt w Bashu z 1944 gwiazdkami, na licencji MIT, nadal aktualizowany w październiku 2026 roku i spakowany dla Alpine, Debiana, Homebrew, Nix, AUR i FreeBSD. Potrafi więcej niż cokolwiek innego w tym zestawieniu: numery AS, prefiksy, ISP, kraje, łańcuchy upstream i walidację RPKI na każdym przeskoku, z 16 opcjami wiersza poleceń i 18 źródłami danych w tle.

Kosztuje cię to osiem pakietów systemowych: `curl whois bind9-host mtr-tiny jq ipcalc grepcidr nmap ncat aha`.

Inne warte uwagi:

| Narzędzie | Język | Gwiazdki | Co robi |
|---|---|---|---|
| [nexttrace](https://github.com/nxtrace/NTrace-core) | Go | 8254 | Najpopularniejsze pod względem gwiazdek narzędzie w tej kategorii. Traceroute z ASN i lokalizacją każdego przeskoku; `--from<country>` wybiera sondy przez Globalping |
| [ttl](https://github.com/lance0/ttl) | Rust | 1489 | „Lepszy mtr”, z wykrywaniem ECMP i parsowaniem etykiet MPLS |
| [asnmap](https://github.com/projectdiscovery/asnmap) | Go | 1145 | Kierunek odwrotny: z ASN lub organizacji na CIDR. Teraz wymaga klucza API ProjectDiscovery |
| [asname](https://github.com/flyingllama87/asname) | Go | nowe | LC-trie offline, z IP lub nazwy hosta na ASN i nazwę AS, `--rest` uruchamia je jako usługę |
| [aslookup](https://github.com/nieldk/aslookup) | C | nowe | Żadnych zależności od zewnętrznych poleceń — tylko libcurl i libcjson |

A to, które już masz na swoim komputerze, jest najbardziej niedoceniane. `whois` odpytujący Team Cymru zwraca pełny rekord, za darmo i na zawsze, bez żadnej rejestracji:

```sh
whois -h whois.cymru.com " -v 8.8.8.8"
# 15169 | 8.8.8.0/24 | US | arin | 2023-12-28 | GOOGLE - Google LLC, US
```

Team Cymru obsługuje też DNS (rekordy TXT) i tryb zbiorczy. Nie daje natomiast geolokalizacji na poziomie miasta, a kod kraju bierze z rekordu w rejestrze, nie z miejsca, w którym adres jest faktycznie używany — a bywa, że jedno od drugiego dzieli spora odległość.

### Czego brakuje im wszystkim

Zestaw ze sobą te cztery rodziny, a w każdej wyjdzie ta sama luka.

Są zbudowane tak, żeby odpowiadać na jedno pytanie naraz. Każda przyjmuje dane wejściowe i zwraca rekord. „Jak wygląda francuska przestrzeń IPv4” albo „w którym kraju rynek routingu jest najbardziej rozdrobniony” to zapytania, których żadna z nich nie przyjmie — trzeba by wziąć kilka tysięcy linii wyniku whois i przepuścić je przez arkusz kalkulacyjny.

Na wyjściu dają tabelę albo JSON, nigdy obrazek. Wynika to z modelu danych, a nie z lenistwa: zapytanie zwraca rekord, a rekord nie ma kształtu, który warto byłoby narysować.

A dane autorytatywne leżą w zupełnie innym miejscu. Jedynym zbiorczym, czytelnym maszynowo i autorytatywnym źródłem są pliki delegacji RIR, a żeby z nich skorzystać, musisz napisać własny parser.

Trzeba tu uczciwie przyznać jeszcze jedno: kilka witryn już rysuje grafy topologii na poziomie AS — Internet Health Report, BGPTrace, as-graph, bgpmap.net, APNIC REx, ISOC Pulse, CleanIP, SecViz oraz własne projekty CAIDA: AS Core i AS Reach. Sam RIPEstat oferuje 86 widżetów do osadzania. Luka nie polega więc na tym, że nikt tego nie rysuje.

Luka polega na tym, że to wszystko aplikacje interaktywne. Zmieniasz parametr i dostajesz nową stronę, ale nigdy nie dostajesz adresu URL obrazka, na który patrzysz. A jedyny produkt, który porządnie pokazuje kształt rozkładu, czyli „Summarize IPs” od ipinfo, działa tylko na liście adresów, którą samodzielnie wkleisz — nie ma wersji odpowiadającej na pytanie „jak wygląda struktura adresów tego RIR”.

A właśnie tym jest adres URL wykresu. Zmień `type=hbar` na `type=pie`, a dostaniesz inny obraz tych samych danych; zmień zapytanie, a dostaniesz inne pytanie. Parametr *jest* pytaniem i zostaje na pasku adresu.

### Jedno ograniczenie, o którym warto wiedzieć

Draw oferuje trzynaście typów wykresów: `pie bar hbar line area radar gauge scatter combo sankey qr archmap mindmap`. Nie ma wśród nich grafu węzłów i krawędzi w układzie siłowym, co wyklucza samodzielne hostowanie diagramów topologii ścieżek AS. To zadanie zostaje przy bgpmap.net, którego wyniki z Graphviza można osadzać bez przeróbek.

Ciekawy jest `sankey`, bo dane o relacjach między AS mają już dokładnie taki kształt. CAIDA publikuje je co miesiąc jako `provider|customer|-1` i `peer|peer|0` — graf skierowany z naturalnym podziałem na trzy części, czyli to, co rysuje diagram Sankeya.

### Trzy źródła warte dodania do zakładek

| Źródło | Klucz | Co dostajesz |
|---|---|---|
| [bgpmap.net](https://bgpmap.net/) | brak, bez rejestracji | `POST /api/v1/snapshots {"resource":"1.1.1.0/24"}` zwraca źródłowe AS, dostawców upstream, stan RPKI oraz gotowe pliki SVG i PNG z Graphviza. Do 100 w jednej partii |
| [api.routeviews.org](https://api.routeviews.org/) | opcjonalny | `/asn/{n}`, `/prefix/{cidr}` z raportującymi peerami i ścieżkami AS, `/rib/collectors`, `/collector/` ze współrzędnymi |
| [CAIDA AS Relationships](https://publicdata.caida.org/datasets/as-relationships/serial-1/) | brak, publiczny plik do pobrania | Comiesięczny plik z relacjami między AS, od 1998-01 do dziś — surowiec na diagram Sankeya |

## Jeśli potrzebujesz tylko jednego rekordu, użyj tych

| Chcesz poznać | Użyj | Potrzebny klucz? |
|---|---|---|
| Rekord rejestracyjny adresu IP | whois / RDAP każdego RIR | nie |
| Gdzie jest IP, do kogo należy, jaki ma ASN | [ip.guide](https://ip.guide/) · [ipwho.is](https://ipwho.is/) · [ipinfo.io](https://ipinfo.io/) | nie |
| Jak duży jest ASN i które zajmuje miejsce w rankingu | [CAIDA AS Rank](https://asrank.caida.org/) | nie |
| Kto rozgłasza prefiks i jaki ma stan RPKI | [RIPEstat](https://stat.ripe.net/) · [RouteViews](https://www.routeviews.org/) | nie |
| Jak wygląda ścieżka AS do adresu IP | [bgpmap.net](https://bgpmap.net/) · [BGPTrace](https://bgptrace.com/) | nie |
| Jak łączą się ze sobą sieci i IXP | [PeeringDB](https://www.peeringdb.com/) · [RADb](https://www.radb.net/) | nie |

Ta strona ma inne zadanie. Tamte narzędzia dają ci jeden rekord, a ona daje rozkład.

## Jak dodać stronę

Cały mechanizm tej witryny sprowadza się do jednego: zamienić dane w adres URL z jawnie wypisanymi parametrami.

```sh
# 1. get the data
curl -s https://ftp.apnic.net/stats/apnic/delegated-apnic-latest

# 2. turn it into a chart URL — the parameters are plain text, so an AI can build one too
```

```text
https://x-cmd.com/draw?type=hbar&labels=CN,JP,IN&values=214719744,54388992,26313216&title=IPv4%20by%20country
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN,JP,IN&values=214719744,54388992,26313216&title=IPv4%20by%20country"><img src="https://x-cmd.com/draw?type=hbar&labels=CN,JP,IN&values=214719744,54388992,26313216&title=IPv4%20by%20country" width="780" alt="addresses-autonomous-systems"></a>

```sh
# 3. or let an AI agent do it
#    with the draw skill: https://raw.githubusercontent.com/x-cmd/draw/main/SKILL.md
```

Cały sens tkwi w parametrach, które można podmieniać. Zmień `product:nginx` na `org:yourcompany`, a ten sam szablon stanie się obrazem twoich własnych zasobów. Strona w tym miejscu nie daje ci więc gotowego wykresu, tylko szablon, który możesz rozebrać na części i przerobić.

Układ repozytorium, zasady nazewnictwa, sposób generowania tras i to, co sprawdza CI, opisuje [CONTRIBUTING.md](https://github.com/x-cmd/asn/blob/main/CONTRIBUTING.md). Uwagi dla agentów AI znajdziesz w [SKILL.md](https://github.com/x-cmd/asn/blob/main/SKILL.md).

## Skąd się biorą te liczby

Wszystko tutaj jest obliczane z eksportów `delegated-*-latest` samych RIR, czyli z autorytatywnych plików rejestrów, a nie z kopii lustrzanej strony trzeciej. Zestawienia według krajów obejmują region APNIC, bo to APNIC publikuje wiersze dla poszczególnych krajów w tym samym eksporcie; ARIN i RIPE NCC publikują je osobno.

Do każdej tabeli w tej witrynie odnosi się jedno zastrzeżenie. To są liczby alokacji, a nie adresów. Rejestr, który rozdał 100 774 bloki, mógł rozdać większe bloki niż taki, który rozdał ich mniej. Następna strona zestawia obok siebie dwa zasoby RIR, dzięki czemu tę różnicę widać.

> CLI: `x ip cidr` · `x ip map` — patrz [x-cmd.com/mod/ip](https://x-cmd.com/mod/ip) Dane: [ftp.ripe.net](https://ftp.ripe.net/pub/stats/ripencc/) · [ftp.apnic.net](https://ftp.apnic.net/stats/apnic/) · [ftp.arin.net](https://ftp.arin.net/pub/stats/arin/) · [ftp.lacnic.net](https://ftp.lacnic.net/pub/stats/lacnic/) · [ftp.afrinic.net](https://ftp.afrinic.net/pub/stats/afrinic/)

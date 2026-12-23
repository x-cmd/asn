# Adressen, autonome Systeme und die fünf Registries, die sie vergeben

## Zwei Arten von Nummern, die unterschiedliche Fragen beantworten

Die meisten stellen sich das Internet als Haufen von Adressen vor: 1.1.1.1, 192.168.1.1, `2606:4700:4700::1111`. Eine Adresse sagt, wohin ein Paket zugestellt werden soll. Sie ist ein hierarchischer Bezeichner, der blockweise weitergegeben wird, und sie ist das, was tatsächlich auf der Leitung erscheint.

Routing funktioniert allerdings überhaupt nicht mit Adressen. In der Tabelle eines Routers steht nicht „nach 1.1.1.1“, sondern „zu AS13335, über diesen Nachbarn“. Darunter liegt ein zweites Nummernsystem, die **Autonomous System Number**. Eine ASN identifiziert ein Netz, in der Regel eine Organisation, das seine eigenen Routen im globalen BGP-System announct. Jedes IP-Präfix im Internet gehört zu genau einer ASN.

Diese Unterscheidung erklärt vieles, was sonst merkwürdig wirkt. Adressraum lässt sich kaufen, übertragen und weiterverkaufen; eine ASN nicht, denn sie ist ein Bezeichner und keine Ressource und bleibt bei dem, der sie registriert hat. Eine ASN kann eine riesige Zahl von Adressen halten, und eine Adresse kann zu einer ASN gehören, die selbst ein ISP ist und an Tausende Kunden weiterverkauft. Zwei Netze in derselben Stadt können in verschiedenen ASNs liegen, und zwei ASNs können Adressen in jedem Land haben.

## Die Vergabekette

Keine der beiden Nummernarten geht direkt an den, der sie am Ende nutzt:

```
IANA  ──►  Regional Internet Registry (RIR)  ──►  National IR (or LIR)  ──►  ISP  ──►  end customer
```

Die IANA hält die Spitze des Adressraums und delegiert an die fünf RIRs, also an die Institutionen, die die Ressource tatsächlich halten. Die meisten RIRs vergeben dann an nationale oder regionale Registries, diese an große ISPs und diese wiederum an ihre Kunden. Jedes Glied dieser Kette ist eine Delegation, und jede Delegation wird erfasst. Deshalb gibt es die Delegated-Statistics-Dateien, und deshalb lässt sich diese Seite daraus bauen.

## Die fünf Registries

| Registry | Region | IPv4-Zuweisungen | ASNs |
|---|---|---|---|
| RIPE NCC | Europa, Naher Osten, Zentralasien | 100.774 | 40.114 |
| ARIN | Nordamerika | 81.326 | 33.123 |
| LACNIC | Lateinamerika und Karibik | 20.450 | 16.128 |
| APNIC | Asien-Pazifik | 58.336 | 13.981 |
| AFRINIC | Afrika | 5.558 | 2.821 |

*(Anzahl der Zuweisungen aus den Delegated-Statistics-Dateien der RIRs, Stand 2026-10-29)*

RIPE NCC vergibt von beidem am meisten, und das sagt weniger über Europa aus als darüber, wie das Internet aufgebaut und dann neu organisiert wurde. Die Geschichte der IPv4-Vergabe ist von Transfers und Neudelegationen geprägt, und am Ende hielt RIPE NCC von jeder Ressource den größten Anteil.

ARIN liegt bei den Zuweisungen auf Platz zwei, beim Adressraum pro ASN aber auf Platz eins: große Blöcke, weniger Betreiber.

AFRINIC ist in beiden Spalten am kleinsten, und genau deshalb gibt es regionale Registries überhaupt. Ein Kontinent mit weit über einer Milliarde Menschen, 2.821 autonomen Systemen und einem kleinen Anteil am Adressraum ist nur eine dünne Scheibe der Control Plane des Internets. Regionale Registries gibt es, damit die Vergabe nicht über einen Ozean hinweg stattfinden muss.

## Warum IPv6 die Rechnung ändert

IPv4 hat rund 4,3 Milliarden Adressen. IPv6 hat rund 3,4 × 10³⁸, eine so große Zahl, dass das übliche Denken in Knappheit gar nicht mehr greift. Die interessante Frage zu IPv6 lautet nicht mehr „Reicht es?“, sondern „Warum wird so wenig davon genutzt?“, und das ist ein Deployment- und Routing-Problem, kein Vergabeproblem.

Diese Seite bleibt bei IPv4, denn dort ist der Vergabedruck sichtbar.

## Die Tools, die das bereits können

Zu fragen „Wem gehört diese IP?“ oder „Wer ist diese ASN?“ ist einfach. Vier Familien von Diensten beantworten das, und sie beantworten ziemlich unterschiedliche Fragen. Zu wissen, wann man zu welchem greift, spart viel Zeit, daher hier der Überblick.

### Die Registries selbst

Die fünf RIRs sind die maßgebliche Quelle, denn sie haben die Vergabe vorgenommen. Jede betreibt einen whois-Server und einen RDAP-Endpoint und veröffentlicht einen maschinenlesbaren Dump von allem, was sie delegiert hat.

- [RIPE whois](https://www.ripe.net/manage-ips-and-asns/db/) und [rdap.db.ripe.net](https://rdap.db.ripe.net/) — die Zuweisungen für Europa, den Nahen Osten und Zentralasien
- [ARIN RDAP](https://rdap.arin.net/registry/ip/8.8.8.8) und `whois.arin.net/rest/net/…` — Nordamerika
- [APNIC whois](https://wq.apnic.net/) — Asien-Pazifik. Achtung, der Parameter heißt `?searchtext=`, nicht `?ip=`
- LACNIC und AFRINIC, gleiches Schema

Whois ist das älteste dieser Verfahren und noch immer das nützlichste: ein Telnet-Port und eine Abfragesyntax, die Ausgabe für menschliche Leser gedacht. RDAP ist der Nachfolger, dieselben Informationen als JSON über HTTP, und der Standard, den die IANA vorschreibt.

Die dritte Möglichkeit nutzt fast niemand, und für diese Seite ist sie die interessanteste: die Datei `delegated-*-latest`, die jede RIR veröffentlicht. Maschinenlesbar, vollständig, täglich aktualisiert, ohne Key und ohne Rate-Limit. Die von RIPE ist 18 MB groß, die von ARIN 13 MB, die von APNIC 9 MB.

### Routing-Aggregatoren

Sie beantworten eine andere Frage: Was wird gerade tatsächlich announct, und von wem?

| Dienst | Was er bietet | Key | Anmerkungen |
|---|---|---|---|
| [RIPEstat](https://stat.ripe.net/) | Über 60 Datensätze: Größe der Routingtabelle, announcte Präfixe, ASN-Übersicht, Nachbarn und deren Historie, RPKI-Validierung, CAIDA-Relationships, Adresstransfers | keiner | Kostenlos, laut RIPE selbst „no limit on the amount of requests“. Acht gleichzeitige Verbindungen pro IP |
| [CAIDA AS Rank](https://asrank.caida.org/) | ASes nach Traffic gerankt, Cone-Größe aufgeschlüsselt nach Provider/Peer/Kunde, und ein Graph der AS-Beziehungen | keiner | GraphQL v2, 122.962 ASes |
| [RouteViews](https://www.routeviews.org/) | Snapshots der globalen Routingtabelle und rohe MRT-Dumps zurück bis 2001 | keiner | JSON-API. Gastzugang mit 1 req/s; 10 req/s mit Key |
| [PeeringDB](https://www.peeringdb.com/api/net) | Welche Netze es gibt und wo sie sich zusammenschalten. 35.779 Netze, 1.332 IXPs | keiner zum Lesen | Anonym 20/min |
| [RADb](https://www.radb.net/) | Die IRR-Objektdatenbank, mit gespiegelten RPKI-ROAs | keiner für whois | whois auf Port 43 ist kostenlos und anonym; die REST-Such-API ist ein Abonnement für 595 $/Jahr |
| [bgp.tools](https://bgp.tools/) | Die besten ASN-Seiten im Web: Präfixe, Upstreams, Peers, RPKI, IRR | für die interaktiven Seiten | Siehe unten |
| [bgp.he.net](https://bgp.he.net/) | Das Toolkit von Hurricane Electric mit 11 Internet-Statistikreports | keiner | Siehe unten |

Zu zweien davon ist eine Anmerkung fällig.

**bgp.tools hat auf den interaktiven Seiten eine Login-Schranke** — `/as/`, `/prefix/` und `/api/query.js` leiten alle auf `/login?must-login` um. Drei Daten-Endpoints antworten weiterhin ohne Authentifizierung: `bgp.tools/table.jsonl` (23,5 MB, 451.159 Zeilen), `bgp.tools/asns.csv` (4,5 MB) und `map.bgp.tools/`, eine interaktive Karte des gesamten IPv4-Raums. Ihre robots.txt sperrt ClaudeBot, GPTBot, OAI-SearchBot und andere komplett aus, daher rührt diese Website weder ihre interaktive Schicht noch ihre API an.

**bgp.he.net zeichnet gute Diagramme** — sechs davon, dazu einen serverseitig gerenderten AS-Pfad-Graphen —, hat aber keine offizielle API, keinen Bulk-Export und keine klare Datenlizenz. Dritte scrapen die Seite bereits kommerziell. Wenn Sie BGP-Daten brauchen, nehmen Sie stattdessen RIPEstat, RADb und RouteViews.

Noch ein Vertreter dieser Familie ist wissenswert: [iptoasn.com](https://iptoasn.com/) stellt das vollständige IP-zu-ASN-Mapping als Download bereit, stündlich aktualisiert. Die öffentliche API wurde 2020 eingestellt, die Dateien sind aber noch da und weiterhin kostenlos.

### Kommerzielle APIs für IP-Daten

Für „Wo ist diese IP, und wer ist das?“ sind sie der schnellste Weg.

| Dienst | Key | Free-Tier | Was zurückkommt |
|---|---|---|---|
| [ip.guide](https://ip.guide/) | keiner | kein veröffentlichtes Limit | Land, Stadt, ASN, Organisation, Koordinaten — das volle Programm |
| [ipwho.is](https://ipwho.is/8.8.8.8) | keiner | 1.000/Tag pro Client-IP | Land, Stadt, ASN, ISP, Koordinaten, Zeitzone, Währung |
| [ip-api.com](http://ip-api.com/json/8.8.8.8) | keiner | 45 req/min pro IP | Land, Region, Stadt, ISP, AS, AS-Name, Latenz. Nur HTTP, nur nichtkommerzielle Nutzung |
| [ipinfo.io](https://ipinfo.io/8.8.8.8/json) | kostenloser Token für Lite | Lite ist unbegrenzt; der alte Endpoint ohne Key bietet 50k/Monat und liefert weniger | ASN, Organisation, Standort, Postleitzahl, Zeitzone, Unternehmen |
| [ipdata.co](https://ipdata.co/) | `ipdata.free` funktioniert ohne Key | 1.000 Stadtabfragen/Tag; Land und ASN sind unbegrenzt | ASN, Organisation, Stadt |
| [ipapi.co](https://ipapi.co/) | Registrierung per E-Mail | 30.000/Monat, aber ≤1.000/Tag | ASN und Organisation |

Sie liefern fast identische Felder, weil sie darunter alle dieselben GeoIP-Datenbanken lesen.

### Kommandozeile

Die Referenzimplementierung ist [github.com/nitefood/asn](https://github.com/nitefood/asn) — ein Bash-Skript mit 1.944 Sternen, MIT-lizenziert, im Oktober 2026 noch gepflegt und für Alpine, Debian, Homebrew, Nix, AUR und FreeBSD paketiert. Es kann mehr als alles andere hier: AS-Nummern, Präfixe, ISPs, Länder, Upstream-Ketten und RPKI-Validierung an jedem Hop, mit 16 Kommandozeilenoptionen und 18 Datenquellen dahinter.

Der Preis dafür sind acht Systempakete: `curl whois bind9-host mtr-tiny jq ipcalc grepcidr nmap ncat aha`.

Weitere, die einen Blick wert sind:

| Tool | Sprache | Sterne | Was es tut |
|---|---|---|---|
| [nexttrace](https://github.com/nxtrace/NTrace-core) | Go | 8.254 | Das Tool mit den meisten Sternen in diesem Bereich. Traceroute mit ASN und Standort jedes Hops; `--from<country>` wählt Probes über Globalping |
| [ttl](https://github.com/lance0/ttl) | Rust | 1.489 | „Ein besseres mtr“, mit ECMP-Erkennung und Parsing von MPLS-Labels |
| [asnmap](https://github.com/projectdiscovery/asnmap) | Go | 1.145 | Die umgekehrte Richtung: von ASN oder Organisation zu CIDR. Braucht inzwischen einen ProjectDiscovery-API-Key |
| [asname](https://github.com/flyingllama87/asname) | Go | neu | Offline-LC-Trie, von IP oder Hostname zu ASN und AS-Name, mit `--rest` als Dienst nutzbar |
| [aslookup](https://github.com/nieldk/aslookup) | C | neu | Keinerlei Abhängigkeiten von externen Kommandos — nur libcurl und libcjson |

Und das Tool, das bereits auf Ihrem Rechner liegt, ist das am meisten unterschätzte. `whois` gegen Team Cymru liefert einen vollständigen Datensatz, kostenlos, dauerhaft und ohne Registrierung:

```sh
whois -h whois.cymru.com " -v 8.8.8.8"
# 15169 | 8.8.8.0/24 | US | arin | 2023-12-28 | GOOGLE - Google LLC, US
```

Team Cymru spricht außerdem DNS (TXT-Records) und kennt einen Bulk-Modus. Was Sie nicht bekommen, ist Geografie auf Stadtebene, und der Ländercode stammt aus dem Registry-Eintrag statt vom tatsächlichen Einsatzort der Adresse — manchmal liegt beides weit auseinander.

### Was ihnen allen fehlt

Legt man die vier Familien nebeneinander, zeigt sich in jeder dieselbe Lücke.

Sie sind dafür gebaut, jeweils eine Frage zu beantworten. Jeder Dienst nimmt eine Eingabe entgegen und gibt einen Datensatz zurück. „Wie sieht der IPv4-Raum Frankreichs aus?“ oder „In welchem Land ist der Routing-Markt am stärksten fragmentiert?“ ist eine Abfrage, die keiner von ihnen annimmt — Sie müssten ein paar Tausend Zeilen whois-Ausgabe nehmen und durch eine Tabellenkalkulation schicken.

Ihre Ausgabe ist eine Tabelle oder JSON, nie ein Bild. Das folgt aus dem Datenmodell, nicht aus Bequemlichkeit: Eine Abfrage liefert einen Datensatz, und ein Datensatz hat keine Form, die zu zeichnen sich lohnte.

Und die maßgeblichen Daten liegen ganz woanders. Die einzige maßgebliche, maschinenlesbare Bulk-Quelle sind die Delegated-Dateien der RIRs, und wer sie nutzen will, muss seinen eigenen Parser schreiben.

Eines gehört ehrlicherweise noch dazu: Mehrere Websites zeichnen bereits Topologiegraphen auf AS-Ebene — Internet Health Report, BGPTrace, as-graph, bgpmap.net, APNIC REx, ISOC Pulse, CleanIP, SecViz sowie CAIDAs eigene Projekte AS Core und AS Reach. Allein RIPEstat bringt 86 einbettbare Widgets mit. Die Lücke besteht also nicht darin, dass niemand so etwas zeichnet.

Die Lücke besteht darin, dass das alles interaktive Anwendungen sind. Ändern Sie einen Parameter, bekommen Sie eine neue Seite; nie bekommen Sie eine URL für das Bild, das Sie gerade betrachten. Und das einzige Produkt, das die Form einer Verteilung richtig darstellt, „Summarize IPs“ von ipinfo, funktioniert nur mit der Adressliste, die Sie selbst einfügen — eine Variante für „Wie sieht die Adressstruktur dieser RIR aus?“ gibt es nicht.

Genau das ist aber eine Diagramm-URL. Ändern Sie `type=hbar` in `type=pie`, haben Sie ein anderes Bild derselben Daten; ändern Sie die Abfrage, haben Sie eine andere Frage. Der Parameter *ist* die Frage, und er bleibt in der Adresszeile stehen.

### Eine Grenze, die man kennen sollte

Draw liefert dreizehn Diagrammtypen mit: `pie bar hbar line area radar gauge scatter combo sankey qr archmap mindmap`. Ein kräftebasierter Node-Link-Graph ist nicht darunter, womit ein Selbsthosting der AS-Pfad-Topologiediagramme ausscheidet. Diese Arbeit bleibt bei bgpmap.net, dessen Graphviz-Ausgabe sich unverändert einbetten lässt.

`sankey` ist der interessante Typ, denn die Daten zu den AS-Beziehungen haben bereits genau diese Form. CAIDA veröffentlicht sie monatlich als `provider|customer|-1` und `peer|peer|0` — ein gerichteter Graph mit natürlicher Dreiteilung, und genau das zeichnet ein Sankey-Diagramm.

### Drei Quellen, die ein Lesezeichen verdienen

| Quelle | Key | Was Sie bekommen |
|---|---|---|
| [bgpmap.net](https://bgpmap.net/) | keiner, keine Registrierung | `POST /api/v1/snapshots {"resource":"1.1.1.0/24"}` liefert Origin-ASes, Upstreams, RPKI-Status sowie fertige Graphviz-Grafiken als SVG und PNG. Batch bis 100 |
| [api.routeviews.org](https://api.routeviews.org/) | optional | `/asn/{n}`, `/prefix/{cidr}` mit meldenden Peers und AS-Pfaden, `/rib/collectors`, `/collector/` mit Koordinaten |
| [CAIDA AS Relationships](https://publicdata.caida.org/datasets/as-relationships/serial-1/) | keiner, öffentlicher Download | Eine monatliche Datei der AS-Beziehungen, von 1998-01 bis heute — das Rohmaterial für ein Sankey-Diagramm |

## Wenn Sie nur einen Datensatz brauchen, nehmen Sie diese

| Sie wollen | Nutzen Sie | Key nötig? |
|---|---|---|
| Den Registrierungseintrag zu einer IP | whois / RDAP der jeweiligen RIR | nein |
| Wo eine IP ist, wem sie gehört, ihre ASN | [ip.guide](https://ip.guide/) · [ipwho.is](https://ipwho.is/) · [ipinfo.io](https://ipinfo.io/) | nein |
| Wie groß eine ASN ist und welchen Rang sie hat | [CAIDA AS Rank](https://asrank.caida.org/) | nein |
| Wer ein Präfix announct und dessen RPKI-Status | [RIPEstat](https://stat.ripe.net/) · [RouteViews](https://www.routeviews.org/) | nein |
| Wie der AS-Pfad zu einer IP aussieht | [bgpmap.net](https://bgpmap.net/) · [BGPTrace](https://bgptrace.com/) | nein |
| Wie Netze und IXPs zusammengeschaltet sind | [PeeringDB](https://www.peeringdb.com/) · [RADb](https://www.radb.net/) | nein |

Diese Seite hat eine andere Aufgabe. Jene Tools geben Ihnen einen Datensatz; diese hier gibt Ihnen eine Verteilung.

## So fügen Sie eine Seite hinzu

Der gesamte Mechanismus dieser Website besteht aus einer Sache: Daten in eine URL verwandeln, in der die Parameter ausgeschrieben sind.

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

Die austauschbaren Parameter sind der Sinn des Ganzen. Ändern Sie `product:nginx` in `org:yourcompany`, und dieselbe Vorlage wird zu einem Bild Ihres eigenen Bestands. Eine Seite hier liefert Ihnen also kein fertiges Diagramm, sondern eine Vorlage, die Sie auseinandernehmen und ändern können.

Aufbau des Repositorys, Namensregeln, Erzeugung der Routen und die CI-Prüfungen sind in [CONTRIBUTING.md](https://github.com/x-cmd/asn/blob/main/CONTRIBUTING.md) beschrieben. Die Hinweise für KI-Agenten stehen in [SKILL.md](https://github.com/x-cmd/asn/blob/main/SKILL.md).

## Woher die Zahlen stammen

Alles hier wird aus den `delegated-*-latest`-Exporten der RIRs selbst berechnet, also aus den maßgeblichen Registry-Dateien und nicht aus einem Mirror von Dritten. Die Aufschlüsselungen nach Ländern verwenden die APNIC-Region, weil APNIC die Registry ist, die Zeilen pro Land im selben Export veröffentlicht; ARIN und RIPE NCC veröffentlichen sie separat.

Ein Vorbehalt gilt für jede Tabelle auf dieser Website. Gezählt werden Zuweisungen, nicht Adressen. Eine Registry, die 100.774 Blöcke vergeben hat, kann größere Blöcke vergeben haben als eine, die weniger vergeben hat. Die nächste Seite stellt die beiden RIR-Ressourcen nebeneinander und macht den Unterschied sichtbar.

> CLI: `x ip cidr` · `x ip map` — siehe [x-cmd.com/mod/ip](https://x-cmd.com/mod/ip) Daten: [ftp.ripe.net](https://ftp.ripe.net/pub/stats/ripencc/) · [ftp.apnic.net](https://ftp.apnic.net/stats/apnic/) · [ftp.arin.net](https://ftp.arin.net/pub/stats/arin/) · [ftp.lacnic.net](https://ftp.lacnic.net/pub/stats/lacnic/) · [ftp.afrinic.net](https://ftp.afrinic.net/pub/stats/afrinic/)

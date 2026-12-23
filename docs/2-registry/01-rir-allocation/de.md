# Wer was vergibt und was diese Form bedeutet

**IPv4-Zuteilungen nach RIR**, die Anzahl der IPv4-Blöcke, die jede Registry delegiert hat.

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks" width="780" alt="who-hands-out-what-and-what-"></a>

**Zugeteilte ASNs nach RIR**, wie viele autonome Systeme jede Registry vergeben hat.

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs" width="780" alt="who-hands-out-what-and-what-"></a>

Stellt man beide nebeneinander, haben sie nicht dieselbe Form.

RIPE NCC teilt von beidem am meisten zu: 40.114 ASNs und 100.774 IPv4-Blöcke. Dies ist die dichteste Routing-Umgebung der Welt, in der ein großer ISP oder ein Unternehmensnetz typischerweise eine eigene ASN erhält. Europa, der Nahe Osten und Zentralasien sind voll von mittelgroßen Netzen, und hier sind auch das frühe kommerzielle Internet und die nationalen Carrier groß geworden.

ARIN teilt weniger ASNs zu als RIPE, 33.123 gegenüber 40.114, aber fast ebenso viele IPv4-Blöcke. Das nordamerikanische Modell sieht anders aus: eine Handvoll sehr großer Netze, Tier-1-Transitprovider und Hyperscale-Clouds, die jeweils enormen Adressraum halten, während der Long Tail bei ihnen mietet.

LACNIC hat mehr ASNs als APNIC, 16.128 gegenüber 13.981, hält dabei aber nur ein Drittel der IPv4-Blöcke von APNIC. Lateinamerika wird über einen vergleichsweise kleinen Adresspool feingliedrig geroutet, und genau so sieht ein umkämpfter ISP-Markt mit knappem Adressangebot aus.

AFRINIC ist mit 5.558 Blöcken und 2.821 autonomen Systemen am kleinsten. Für einen Kontinent mit weit über einer Milliarde Menschen ist das dünn, und es ist das deutlichste Argument dafür, warum es überhaupt regionale Registries gibt. Bevor AFRINIC 2005 gegründet wurde, bezogen afrikanische Netze ihren Adressraum von ARIN, Tausende Kilometer entfernt, über ein Verfahren, das für nordamerikanische Institutionen konzipiert war.

## Die ASN-Zahl ist die aufschlussreichere

Zuteilungszahlen sind nur ein Näherungswert. Die interessantere Geschichte steckt darin, wie viele autonome Systeme existieren, denn eine ASN ist eine Routing-Entscheidung und kein Buchhaltungseintrag.

Eine ASN wird vergeben, wenn ein Netz beabsichtigt, eigene Routen zu announcen. Mehr ASNs in einer Region bedeuten mehr unabhängig geroutete Netze, also mehr Routing-Diversität und mehr Stellen, an denen der Traffic einen unerwarteten Weg nehmen kann. Eine Region mit wenigen ASNs und großen Blöcken hat eine flachere Topologie: effizient, aber fragil, da ein einziges Upstream-Problem einen großen Teil des Adressraums betrifft.

Das Verhältnis zwischen beiden ist ein brauchbares Maß für die Fragmentierung. RIPE NCC liegt bei etwa 0,4 ASNs pro Block, LACNIC bei etwa 0,8, AFRINIC bei etwa 0,5. Die absoluten Zahlen unterschätzen, wie unterschiedlich diese Regionen aufgebaut sind.

## Der Sekundärmarkt ist hier unsichtbar

Eine der wichtigsten Tatsachen zur IPv4-Zuteilung taucht in den obigen Zahlen nicht auf: Adressraum wandert. Zwischen etwa 2015 und 2022 war der Markt für transferierte IPv4-Blöcke nach manchen Schätzungen Milliarden Dollar pro Jahr wert, und große Blöcke wechselten zwischen den RIRs den Besitzer, meist von einer Region mit Überschuss in eine Region mit Bedarf.

Die delegated-Dateien erfassen das Ergebnis dieser Transfers, da sie den aktuellen Bestand zeigen, nicht aber den Fluss. Beim Lesen jedes Zuteilungsdiagramms sollte man bedenken, dass die Zahlen eine Momentaufnahme eines Marktes sind und kein historisches Erbe. Die Dominanz von ARIN bei IPv4 rührt nicht daher, dass Nordamerika 1990 mehr zugeteilt bekam; sie liegt zum Teil daran, dass Blöcke gewandert sind.

## Einschränkungen

Dies sind Zuteilungszahlen, keine Adresszahlen, und eine Registry, die 100.774 Blöcke vergeben hat, kann größere vergeben haben als eine Registry, die 58.336 vergeben hat. Um den Adressraum direkt zu vergleichen, braucht man die Summe der Spalte `value`, und selbst diese misst delegierten statt gerouteten Raum, da ein großer Teil des delegierten IPv4-Raums nie in BGP announct wird.

ASNs sind nicht dasselbe wie Netze. Eine Organisation kann viele davon halten, ein Cloud-Provider, der in vielen Regionen tätig ist, hat Dutzende, und eine ASN kann viele Organisationen abdecken, etwa ein LIR, der an seine Kunden zuteilt.

Die Zahlen ändern sich. Delegierungen erfolgen täglich.

> Zum Nachvollziehen: `curl -s https://ftp.ripe.net/pub/stats/ripencc/delegated-ripencc-latest` ausführen, dann die Zeilen `*|ipv4|*|<n>|summary` und `*|asn|*|<n>|summary` auswerten.

# Adressraum und autonome Systeme, Land für Land

## Was der Adressraum eines Landes tatsächlich bedeutet

Der Ausdruck ist tückisch, deshalb lohnt sich Genauigkeit. Adressraum wird entlang einer Kette zugewiesen, von einer RIR an eine nationale Registry, an einen ISP, an einen Kunden. Die Delegated-Dateien erfassen die Verbindung von der Registry zum nächsten Inhaber darunter, und diese ist im APNIC-Export mit einem Ländercode versehen: dem Land des Kunden der Registry, nicht dem Ort, an dem die Adressen genutzt werden.

Die Zahl für ein Land ist daher der Adressraum, den die Registry der Region an in diesem Land registrierte Organisationen delegiert hat. Sie sagt etwas darüber aus, wo die Unterlagen zur Zuweisung liegen, und nur bedingt etwas darüber, wo die Maschinen stehen.

Für ASNs gilt das erst recht, denn eine ASN gehört einer Organisation, die von überall auf der Welt aus announcen kann.

## IPv4-Adressraum nach Land (APNIC-Region)

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses" width="780" alt="address-space-and-autonomous"></a>

## ASNs pro Land (APNIC-Region)

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs" width="780" alt="address-space-and-autonomous"></a>

## Zwei Formen

Beide Diagramme führen dieselben Länder in derselben Reihenfolge auf, sortiert nach IPv4-Adressraum. Das ist Absicht und genau der Grund, sie nebeneinander zu zeigen: Ein Land, das in einem Diagramm weit oben und im anderen weit unten steht, sagt Ihnen etwas. Lesen Sie die beiden als Paar.

China hält mehr als die Hälfte des IPv4-Raums der Region, 214,7 Mio. Adressen von rund 350 Mio. in diesem Ausschnitt, aber nur 6.397 ASNs. Ein sehr großer Adresspool in der Hand einer vergleichsweise kleinen Zahl von Routing-Betreibern. Große Zuweisungen, konzentriert: die Form eines Marktes, in dem eine Handvoll großer Carrier und Clouds den Raum hält und alle anderen bei ihnen mieten.

Indien ist das Spiegelbild. 6.253 ASNs, fast so viele wie China, bei 26,3 Mio. Adressen. Beim Adressraum liegt es auf Platz vier, bei den autonomen Systemen auf Platz zwei. Viele autonome Systeme, jedes mit weniger Adressen: ein fragmentierter ISP-Markt aus Tausenden regionaler Betreiber, jeder mit einem bescheidenen Block und eigenem Routing.

Indonesien zeigt dasselbe noch deutlicher: 4.027 ASNs bei 13,0 Mio. Adressen, Platz acht beim Adressraum und Platz drei bei den autonomen Systemen.

Bangladesch ist der Extremfall. 2.022 ASNs bei 1,5 Mio. Adressen: Platz sechzehn beim Adressraum, doch nach Anzahl der ASNs liegt es vor Japan, Südkorea und Taiwan zusammen. Ein junger, wettbewerbsintensiver ISP-Markt, in dem sehr wenig Adressraum zu verteilen ist.

Am anderen Ende derselben Achse stehen Japan mit 1.267 ASNs, Taiwan mit 419 und Südkorea mit 1.149. Jeweils zig Millionen Adressen, gehalten von nur einigen Hundert oder rund tausend autonomen Systemen. Dies sind die am wenigsten fragmentierten Routing-Märkte der Region, in denen eine Handvoll großer Carrier den Raum hält und selbst routet.

## Interessant ist das Verhältnis

Legt man die beiden Diagramme übereinander, ergibt sich eine dritte Zahl: ASNs pro Million Adressen, ein grobes Maß dafür, wie fragmentiert der Routing-Markt eines Landes ist und damit, wie viel von der Control Plane des Internets dort sitzt.

- China: etwa 30 ASNs pro Million Adressen
- Indien: etwa 238
- Japan: etwa 23
- Bangladesch: etwa 1.367, der am stärksten fragmentierte Markt der Region

Indiens Routing-Markt ist pro Adresse rund achtmal stärker fragmentiert als der chinesische. Die Folgen sind real. Mehr unabhängige Betreiber bedeuten vielfältigere Pfade, was der Resilienz zugutekommt, aber auch mehr Stellen, an denen ein Routing-Fehler Traffic ins Leere laufen lassen kann (Blackholing), und eine weitaus größere Fläche unabhängig betriebener Infrastruktur, die gepatcht werden muss.

## Warum „Wo?“ bei ASNs die falsche Frage ist

Eine ASN gehört einer Organisation, und eine Organisation agiert global. Die obigen Zahlen pro Land beschreiben also, wo der Betreiber registriert ist, nicht, wo sich sein Netz befindet. Ein in einem Land registrierter Cloud-Anbieter kann Präfixe für jeden Kontinent originieren.

Redlich lässt sich das ASN-Diagramm daher nur strukturell nutzen: Zu wie vielen unabhängigen Netzen gehört der Adressraum eines Landes, und wie viele Organisationen sind folglich in der Lage, Routing-Entscheidungen darüber zu treffen? Das ist eine Governance-Frage, und es lohnt sich, sie zu stellen.

## Einschränkungen

Dieser Ausschnitt deckt die Registry für den asiatisch-pazifischen Raum ab, weil APNIC diejenige ist, die Zeilen pro Land im selben Delegated-Export veröffentlicht. ARIN und RIPE NCC veröffentlichen sie separat, und ihre Länderabdeckung unterscheidet sich.

IPv6 fehlt, da die IPv6-Zeilen desselben Exports nur Zusammenfassungen sind. Delegiert ist nicht dasselbe wie geroutet, und ein erheblicher Teil des zugewiesenen IPv4-Raums wird nie in BGP announct. Alle Angaben hier sind eine Momentaufnahme vom 2026-10-29.

> Zum Reproduzieren: `curl -s https://ftp.apnic.net/stats/apnic/delegated-apnic-latest`, dann die Spalte `value` aller Zeilen `<cc>|ipv4|<start>|<count>|...` aufsummieren, ebenso für die Zeilen `<cc>|asn|...`.

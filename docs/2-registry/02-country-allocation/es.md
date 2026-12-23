# Espacio de direcciones y sistemas autónomos, país por país

## Qué significa realmente el espacio de direcciones de un país

La expresión es resbaladiza, así que conviene ser precisos. El espacio de direcciones se asigna en cadena: de un RIR a un registro nacional, de ahí a un ISP y de este a un cliente. Lo que recogen los archivos delegated es el enlace entre el registro y el siguiente titular de la cadena, que en la exportación de APNIC lleva un código de país: el del cliente del registro, no el del lugar donde se usan las direcciones.

Por tanto, la cifra de un país es el espacio de direcciones que el registro regional ha delegado a organizaciones registradas en ese país. Es un dato sobre dónde está el papeleo de la asignación, y solo en sentido laxo sobre dónde están las máquinas.

Lo mismo vale para los ASN, con más razón aún, ya que un ASN pertenece a una organización que puede anunciarlo desde cualquier parte del mundo.

## Espacio de direcciones IPv4 por país (región APNIC)

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses" width="780" alt="address-space-and-autonomous"></a>

## ASN por país (región APNIC)

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs" width="780" alt="address-space-and-autonomous"></a>

## Dos formas

Los dos gráficos muestran los mismos países en el mismo orden, según su espacio de direcciones IPv4. Es intencionado, y es precisamente la razón de mostrarlos juntos: un país que aparece en lo alto de un gráfico y muy abajo en el otro te está diciendo algo. Léelos como una pareja.

China posee más de la mitad del espacio IPv4 de la región, 214,7 M de direcciones de un total de unos 350 M en este corte, pero solo 6397 ASN. Un fondo de direcciones enorme en manos de un número comparativamente pequeño de operadores de enrutamiento. Asignaciones grandes y concentradas: la forma de un mercado en el que un puñado de grandes operadoras y nubes tiene el espacio y todos los demás se lo alquilan.

India es la imagen especular. 6253 ASN, casi tantos como China, con 26,3 M de direcciones. Es la cuarta por espacio de direcciones y la segunda por sistemas autónomos. Muchos sistemas autónomos, con menos direcciones cada uno: un mercado de ISP fragmentado en miles de operadores regionales, cada uno con un bloque modesto y su propio enrutamiento.

Indonesia lo demuestra de forma aún más clara, con 4027 ASN para 13,0 M de direcciones: octava por espacio de direcciones y tercera por sistemas autónomos.

Bangladés es el caso extremo. 2022 ASN con 1,5 M de direcciones: decimosexto por espacio de direcciones y, sin embargo, por número de ASN supera a Japón, Corea del Sur y Taiwán juntos. Un mercado de ISP joven y competitivo, con muy poco espacio de direcciones para repartir.

En el otro extremo del mismo eje están Japón, con 1267 ASN, Taiwán, con 419, y Corea del Sur, con 1149. Decenas de millones de direcciones cada uno, en manos de apenas unos cientos o un millar de sistemas autónomos. Son los mercados de enrutamiento menos fragmentados de la región, donde un puñado de grandes operadoras tiene el espacio y lo enruta por sí mismo.

## Lo interesante es la proporción

Si juntas los dos gráficos, sale un tercer número: ASN por millón de direcciones, una medida aproximada de lo fragmentado que está el mercado de enrutamiento de un país y, por tanto, de qué parte del plano de control de internet reside allí.

- China: unos 30 ASN por millón de direcciones
- India: unos 238
- Japón: unos 23
- Bangladés: unos 1367, el más fragmentado de la región

El mercado de enrutamiento de India está aproximadamente ocho veces más fragmentado que el de China, por dirección. Las consecuencias son reales. Más operadores independientes implican rutas más diversas, lo que favorece la resiliencia, pero también más puntos en los que un error de enrutamiento puede mandar el tráfico a un agujero negro, y una superficie mucho mayor de infraestructura operada de forma independiente que hay que mantener parcheada.

## Por qué «dónde» es la pregunta equivocada para los ASN

Un ASN pertenece a una organización, y una organización opera a escala global, así que los recuentos por país anteriores describen dónde está registrado el operador, no dónde está su red. Un proveedor de nube registrado en un país puede originar prefijos para todos los continentes.

El uso honesto del gráfico de ASN es, por tanto, estructural: entre cuántas redes independientes se reparte el espacio de direcciones de un país y, por consiguiente, cuántas organizaciones están en condiciones de tomar decisiones de enrutamiento sobre él. Es una cuestión de gobernanza, y merece la pena planteársela.

## Advertencias

Este corte abarca el registro de Asia-Pacífico, porque APNIC es el que publica filas por país dentro de la misma exportación delegated. ARIN y RIPE NCC las publican por separado, y su cobertura por países es distinta.

Falta IPv6, ya que las filas IPv6 de esa misma exportación son solo de resumen. Delegado no es lo mismo que enrutado, y una parte considerable del IPv4 asignado nunca se anuncia en BGP. Todo lo que aparece aquí es una instantánea del 2026-10-29.

> Para reproducirlo: `curl -s https://ftp.apnic.net/stats/apnic/delegated-apnic-latest` y, a continuación, suma la columna `value` de todas las filas `<cc>|ipv4|<start>|<count>|...`, y haz lo mismo con las filas `<cc>|asn|...`.

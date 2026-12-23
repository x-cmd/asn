# Direcciones, sistemas autónomos y los cinco registros que los reparten

## Dos tipos de número que responden a preguntas distintas

La mayoría imagina internet como un montón de direcciones: 1.1.1.1, 192.168.1.1, `2606:4700:4700::1111`. Una dirección dice dónde hay que entregar un paquete. Es un identificador jerárquico que se reparte en bloques, y es lo que de verdad aparece en el cable.

El enrutamiento, sin embargo, no funciona con direcciones. La tabla de un router no dice «hacia 1.1.1.1»; dice «hacia AS13335, a través de este vecino». Por debajo hay un segundo sistema de numeración, el **número de sistema autónomo** (ASN). Un ASN identifica una red, normalmente de una organización, que anuncia sus propias rutas en el sistema BGP global. Cada prefijo IP de internet pertenece exactamente a un ASN.

Esta distinción explica muchas cosas que de otro modo parecen raras. El espacio de direcciones se puede comprar, transferir y revender; un ASN no, porque es un identificador y no un recurso, y se queda con quien lo registró. Un solo ASN puede tener una cantidad enorme de direcciones, y una dirección puede pertenecer a un ASN que a su vez es un ISP que revende a miles de clientes. Dos redes de una misma ciudad pueden estar en ASN distintos, y dos ASN pueden tener direcciones en todos los países.

## La cadena de asignación

Ninguno de los dos tipos de número va directamente a quien acaba usándolo:

```
IANA  ──►  Regional Internet Registry (RIR)  ──►  National IR (or LIR)  ──►  ISP  ──►  end customer
```

IANA controla la cima del espacio de direcciones y delega en los cinco RIR, que son las instituciones que realmente tienen el recurso. Después, la mayoría de los RIR asignan a registros nacionales o regionales, que asignan a grandes ISP, que asignan a sus clientes. Cada eslabón de esa cadena es una delegación, y cada delegación queda registrada. Por eso existen los archivos de estadísticas de delegación, y por eso se puede construir esta página a partir de ellos.

## Los cinco registros

| Registro | Región | Asignaciones IPv4 | ASN |
|---|---|---|---|
| RIPE NCC | Europa, Oriente Próximo, Asia Central | 100.774 | 40.114 |
| ARIN | Norteamérica | 81.326 | 33.123 |
| LACNIC | Latinoamérica y Caribe | 20.450 | 16.128 |
| APNIC | Asia-Pacífico | 58.336 | 13.981 |
| AFRINIC | África | 5558 | 2821 |

*(recuento de asignaciones según los archivos de estadísticas de delegación de los RIR, instantánea del 2026-10-29)*

RIPE NCC es el que más reparte de ambas cosas, y eso no dice tanto de Europa como de la forma en que internet se construyó y luego se reorganizó. La historia de la asignación de IPv4 ha estado dominada por las transferencias y las redelegaciones, y RIPE NCC acabó con la mayor porción de cada recurso.

ARIN es segundo en asignaciones, pero primero en espacio de direcciones por ASN: bloques grandes, menos operadores.

AFRINIC es el más pequeño en las dos columnas, y esa es precisamente la razón de que existan los registros regionales. Un continente de bastante más de mil millones de personas con 2821 sistemas autónomos y una pequeña parte del espacio de direcciones es una porción muy fina del plano de control de internet. Los registros regionales existen para que la asignación no tenga que hacerse desde el otro lado de un océano.

## Por qué IPv6 cambia las cuentas

IPv4 tiene unos 4300 millones de direcciones. IPv6 tiene unas 3,4 × 10³⁸, una cifra tan grande que la forma habitual de pensar en la escasez deja de tener sentido. La pregunta interesante sobre IPv6 ya no es «¿hay suficiente?», sino «¿por qué se usa tan poco?», que es un problema de despliegue y enrutamiento, no de asignación.

Esta página se queda en IPv4, porque es donde se ve la presión sobre la asignación.

## Las herramientas que ya hacen esto

Preguntar «de quién es esta IP» o «quién es este ASN» es fácil. Hay cuatro familias de servicios que lo responden, y cada una contesta a una pregunta bastante distinta. Saber a cuál acudir ahorra mucho tiempo, así que aquí las tienes.

### Los propios registros

Los cinco RIR son la fuente autoritativa, porque son quienes hicieron las asignaciones. Cada uno publica un servidor whois, un endpoint RDAP y un volcado legible por máquina de todo lo que ha delegado.

- [RIPE whois](https://www.ripe.net/manage-ips-and-asns/db/) y [rdap.db.ripe.net](https://rdap.db.ripe.net/): las asignaciones de Europa, Oriente Próximo y Asia Central
- [ARIN RDAP](https://rdap.arin.net/registry/ip/8.8.8.8) y `whois.arin.net/rest/net/…`: Norteamérica
- [APNIC whois](https://wq.apnic.net/): Asia-Pacífico. Ojo, el parámetro es `?searchtext=`, no `?ip=`
- LACNIC y AFRINIC, con el mismo esquema

Whois es el más antiguo y sigue siendo el más útil: un puerto al estilo telnet y una sintaxis de consulta, con una salida pensada para que la lea una persona. RDAP es su sucesor, la misma información sobre HTTP en formato JSON, y es el estándar que exige IANA.

La tercera opción es la que casi nadie usa, y la más interesante para esta página: el archivo `delegated-*-latest` que publica cada RIR. Legible por máquina, completo, actualizado a diario, sin clave ni límite de peticiones. El de RIPE ocupa 18 MB; el de ARIN, 13 MB; el de APNIC, 9 MB.

### Agregadores de enrutamiento

Estos responden a otra pregunta: qué se está anunciando de verdad ahora mismo, y quién lo anuncia.

| Servicio | Qué ofrece | Clave | Notas |
|---|---|---|---|
| [RIPEstat](https://stat.ripe.net/) | Más de 60 conjuntos de datos: tamaño de la tabla de rutas, prefijos anunciados, resumen de ASN, vecinos y su historial, validación RPKI, relaciones de CAIDA, transferencias de direcciones | ninguna | Gratis, y en palabras de la propia RIPE, «sin límite en la cantidad de peticiones». Ocho conexiones simultáneas por IP |
| [CAIDA AS Rank](https://asrank.caida.org/) | AS clasificados por tráfico, tamaño del cono desglosado en proveedor/peer/cliente y un grafo de relaciones entre AS | ninguna | GraphQL v2, 122.962 AS |
| [RouteViews](https://www.routeviews.org/) | Instantáneas de la tabla de rutas global y volcados MRT en bruto desde 2001 | ninguna | API JSON. El acceso como invitado es de 1 petición/s; 10 peticiones/s con clave |
| [PeeringDB](https://www.peeringdb.com/api/net) | Qué redes existen y dónde se interconectan. 35.779 redes, 1332 IXP | ninguna para leer | 20/min en modo anónimo |
| [RADb](https://www.radb.net/) | La base de datos de objetos IRR, con los ROA de RPKI replicados | ninguna para whois | El whois en el puerto 43 es gratuito y anónimo; la API REST de búsqueda es una suscripción de 595 $/año |
| [bgp.tools](https://bgp.tools/) | Las mejores páginas de ASN de la web: prefijos, upstreams, peers, RPKI, IRR | para las páginas interactivas | Ver más abajo |
| [bgp.he.net](https://bgp.he.net/) | El kit de herramientas de Hurricane Electric, con 11 informes estadísticos sobre internet | ninguna | Ver más abajo |

Dos de ellos merecen un comentario.

**bgp.tools exige iniciar sesión en sus páginas interactivas**: `/as/`, `/prefix/` y `/api/query.js` redirigen a `/login?must-login`. Tres endpoints de datos siguen respondiendo sin autenticación: `bgp.tools/table.jsonl` (23,5 MB, 451.159 filas), `bgp.tools/asns.csv` (4,5 MB) y `map.bgp.tools/`, un mapa interactivo de todo el espacio IPv4. Su robots.txt veta por completo a ClaudeBot, GPTBot, OAI-SearchBot y otros, así que este sitio no toca ni su capa interactiva ni su API.

**bgp.he.net dibuja buenos gráficos** (seis, además de un grafo de rutas AS renderizado en el servidor), pero no tiene API oficial, ni exportación masiva, ni una licencia de datos clara. Ya hay terceros haciéndole scraping con fines comerciales. Cuando quieras datos BGP, usa mejor RIPEstat, RADb y RouteViews.

Hay otro de esta familia que conviene conocer: [iptoasn.com](https://iptoasn.com/) publica para descarga la correspondencia completa de IP a ASN, actualizada cada hora. Su API pública se retiró en 2020, pero los archivos siguen ahí y siguen siendo gratuitos.

### API comerciales de datos sobre IP

Para saber «dónde está esta IP y de quién es», son la vía más rápida.

| Servicio | Clave | Nivel gratuito | Qué devuelve |
|---|---|---|---|
| [ip.guide](https://ip.guide/) | ninguna | sin límite publicado | País, ciudad, ASN, organización, coordenadas: el juego completo |
| [ipwho.is](https://ipwho.is/8.8.8.8) | ninguna | 1000/día por IP de cliente | País, ciudad, ASN, ISP, coordenadas, zona horaria, moneda |
| [ip-api.com](http://ip-api.com/json/8.8.8.8) | ninguna | 45 peticiones/min por IP | País, región, ciudad, ISP, AS, nombre del AS, latencia. Solo HTTP y solo para uso no comercial |
| [ipinfo.io](https://ipinfo.io/8.8.8.8/json) | token gratuito para Lite | Lite es ilimitado; el antiguo endpoint sin clave permite 50.000/mes y devuelve menos | ASN, organización, ubicación, código postal, zona horaria, empresa |
| [ipdata.co](https://ipdata.co/) | `ipdata.free` funciona sin clave | 1000 consultas de ciudad/día; las de país y ASN son ilimitadas | ASN, organización, ciudad |
| [ipapi.co](https://ipapi.co/) | registro con correo electrónico | 30.000/mes, pero ≤1000/día | ASN y organización |

Devuelven campos casi idénticos, porque por debajo todos leen las mismas bases de datos GeoIP.

### Línea de comandos

La implementación de referencia es [github.com/nitefood/asn](https://github.com/nitefood/asn): un script de Bash con 1944 estrellas, licencia MIT, todavía actualizado en octubre de 2026 y empaquetado para Alpine, Debian, Homebrew, Nix, AUR y FreeBSD. Hace más que cualquier otra cosa de esta lista: números de AS, prefijos, ISP, países, cadenas de upstreams y validación RPKI en cada salto, con 16 opciones de línea de comandos y 18 fuentes de datos detrás.

El precio son ocho paquetes del sistema: `curl whois bind9-host mtr-tiny jq ipcalc grepcidr nmap ncat aha`.

Otras que merece la pena mirar:

| Herramienta | Lenguaje | Estrellas | Qué hace |
|---|---|---|---|
| [nexttrace](https://github.com/nxtrace/NTrace-core) | Go | 8254 | La herramienta con más estrellas en este terreno. Traceroute con el ASN y la ubicación de cada salto; `--from<country>` elige sondas a través de Globalping |
| [ttl](https://github.com/lance0/ttl) | Rust | 1489 | «Un mtr mejor», con detección de ECMP y análisis de etiquetas MPLS |
| [asnmap](https://github.com/projectdiscovery/asnmap) | Go | 1145 | El camino inverso: de ASN u organización a CIDR. Ahora necesita una clave de API de ProjectDiscovery |
| [asname](https://github.com/flyingllama87/asname) | Go | nueva | LC-trie sin conexión, de IP o nombre de host a ASN y nombre del AS; `--rest` para ofrecerlo como servicio |
| [aslookup](https://github.com/nieldk/aslookup) | C | nueva | Ninguna dependencia de comandos externos: solo libcurl y libcjson |

Y la que ya tienes en tu máquina es la más infravalorada. `whois` contra Team Cymru devuelve un registro completo, gratis y para siempre, sin registrarte:

```sh
whois -h whois.cymru.com " -v 8.8.8.8"
# 15169 | 8.8.8.0/24 | US | arin | 2023-12-28 | GOOGLE - Google LLC, US
```

Team Cymru también habla DNS (registros TXT) y tiene modo masivo. Lo que no te da es geografía a nivel de ciudad, y su código de país sale de la ficha del registro, no de dónde se usa realmente la dirección; a veces hay un buen trecho entre una cosa y otra.

### Lo que les falta a todas

Si juntas las cuatro familias, en todas aparece el mismo hueco.

Están hechas para responder a una pregunta cada vez. Todas reciben una entrada y devuelven un registro. «¿Qué aspecto tiene el espacio IPv4 de Francia?» o «¿qué país tiene el mercado de enrutamiento más fragmentado?» no son consultas que acepte ninguna: tendrías que coger unos cuantos miles de líneas de salida de whois y pasarlas por una hoja de cálculo.

Su salida es una tabla o un JSON, nunca una imagen. Eso se debe al modelo de datos y no a la pereza: una consulta devuelve un registro, y un registro no tiene ninguna forma que merezca la pena dibujar.

Y los datos autoritativos están en un sitio completamente distinto. La única fuente masiva, legible por máquina y autoritativa son los archivos de delegación de los RIR, y usarlos implica escribir tu propio parser.

Hay que ser sinceros en una cosa más: varios sitios ya dibujan grafos de topología a nivel de AS: Internet Health Report, BGPTrace, as-graph, bgpmap.net, APNIC REx, ISOC Pulse, CleanIP, SecViz y los proyectos AS Core y AS Reach de la propia CAIDA. Solo RIPEstat ofrece ya 86 widgets incrustables. Así que el hueco no es que nadie dibuje esto.

El hueco es que todo eso son aplicaciones interactivas. Cambias un parámetro y obtienes una página nueva; nunca tienes una URL de la imagen que estás viendo. Y el único producto que representa bien la forma de la distribución, «Summarize IPs» de ipinfo, solo funciona con la lista de direcciones que pegues tú; no hay una versión para «qué aspecto tiene la estructura de direcciones de este RIR».

Que es exactamente lo que es una URL de gráfico. Cambia `type=hbar` por `type=pie` y tienes otra imagen de los mismos datos; cambia la consulta y tienes otra pregunta. El parámetro *es* la pregunta, y se queda en la barra de direcciones.

### Un límite que conviene conocer

Draw incluye trece tipos de gráfico: `pie bar hbar line area radar gauge scatter combo sankey qr archmap mindmap`. Entre ellos no hay ningún grafo de nodos y enlaces dirigido por fuerzas, lo que descarta alojar por nuestra cuenta los diagramas de topología de rutas AS. Ese trabajo se queda en bgpmap.net, cuya salida de Graphviz se puede incrustar tal cual.

`sankey` es el interesante, porque los datos de relaciones entre AS ya tienen exactamente esa forma. CAIDA los publica cada mes como `provider|customer|-1` y `peer|peer|0`: un grafo dirigido con una división natural en tres, que es justo lo que dibuja un sankey.

### Tres fuentes que merece la pena guardar en marcadores

| Fuente | Clave | Qué obtienes |
|---|---|---|
| [bgpmap.net](https://bgpmap.net/) | ninguna, sin registro | `POST /api/v1/snapshots {"resource":"1.1.1.0/24"}` devuelve los AS de origen, los upstreams, el estado RPKI y un SVG y un PNG de Graphviz ya hechos. Lotes de hasta 100 |
| [api.routeviews.org](https://api.routeviews.org/) | opcional | `/asn/{n}`, `/prefix/{cidr}` con los peers que lo reportan y las rutas AS, `/rib/collectors`, `/collector/` con coordenadas |
| [CAIDA AS Relationships](https://publicdata.caida.org/datasets/as-relationships/serial-1/) | ninguna, descarga pública | Un archivo mensual de relaciones entre AS, desde 1998-01 hasta hoy: la materia prima para un sankey |

## Si solo quieres un registro, usa estas

| Quieres saber | Usa | ¿Hace falta clave? |
|---|---|---|
| La ficha de registro de una IP | el whois / RDAP de cada RIR | no |
| Dónde está una IP, de quién es y su ASN | [ip.guide](https://ip.guide/) · [ipwho.is](https://ipwho.is/) · [ipinfo.io](https://ipinfo.io/) | no |
| Cómo de grande es un ASN y qué puesto ocupa | [CAIDA AS Rank](https://asrank.caida.org/) | no |
| Quién anuncia un prefijo y su estado RPKI | [RIPEstat](https://stat.ripe.net/) · [RouteViews](https://www.routeviews.org/) | no |
| Qué aspecto tiene la ruta AS hasta una IP | [bgpmap.net](https://bgpmap.net/) · [BGPTrace](https://bgptrace.com/) | no |
| Cómo se interconectan las redes y los IXP | [PeeringDB](https://www.peeringdb.com/) · [RADb](https://www.radb.net/) | no |

Esta página hace otro trabajo. Esas herramientas te dan un registro; esto te da una distribución.

## Cómo añadir una página

Todo el mecanismo de este sitio se reduce a una cosa: convertir datos en una URL con los parámetros escritos a la vista.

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

La gracia de todo esto está en los parámetros reemplazables. Cambia `product:nginx` por `org:yourcompany` y la misma plantilla se convierte en una imagen de tu propio parque. Así que lo que te da una página de aquí no es un gráfico terminado, sino una plantilla que puedes desmontar y modificar.

La estructura del repositorio, las reglas de nomenclatura, cómo se generan las rutas y qué comprueba la CI están en [CONTRIBUTING.md](https://github.com/x-cmd/asn/blob/main/CONTRIBUTING.md). Las notas para agentes de IA están en [SKILL.md](https://github.com/x-cmd/asn/blob/main/SKILL.md).

## De dónde salen las cifras

Todo lo que hay aquí se calcula a partir de las exportaciones `delegated-*-latest` de los propios RIR, es decir, de los archivos autoritativos de los registros y no de un espejo de terceros. Los desgloses por país usan la región de APNIC, porque APNIC es el registro que publica filas por país dentro de la misma exportación; ARIN y RIPE NCC las publican por separado.

Hay una advertencia que vale para todas las tablas de este sitio. Son recuentos de asignaciones, no de direcciones. Un registro que ha repartido 100.774 bloques puede haber repartido bloques más grandes que otro que haya repartido menos. La página siguiente pone lado a lado los dos recursos de los RIR, lo que hace visible la diferencia.

> CLI: `x ip cidr` · `x ip map`; consulta [x-cmd.com/mod/ip](https://x-cmd.com/mod/ip) Datos: [ftp.ripe.net](https://ftp.ripe.net/pub/stats/ripencc/) · [ftp.apnic.net](https://ftp.apnic.net/stats/apnic/) · [ftp.arin.net](https://ftp.arin.net/pub/stats/arin/) · [ftp.lacnic.net](https://ftp.lacnic.net/pub/stats/lacnic/) · [ftp.afrinic.net](https://ftp.afrinic.net/pub/stats/afrinic/)

# Quién reparte qué y qué implica esa forma

**Asignaciones IPv4 por RIR**: el número de bloques IPv4 que ha delegado cada registro.

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks" width="780" alt="who-hands-out-what-and-what-"></a>

**ASN asignados por RIR**: cuántos sistemas autónomos ha repartido cada registro.

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs" width="780" alt="who-hands-out-what-and-what-"></a>

Si se ponen uno al lado del otro, se ve que no tienen la misma forma.

RIPE NCC es el que más asigna de ambos: 40.114 ASN y 100.774 bloques IPv4. Es el entorno de enrutamiento más denso del mundo, donde un ISP grande o una red corporativa suelen tener su propio ASN. Europa, Oriente Próximo y Asia Central están llenos de redes medianas, y aquí es también donde crecieron los primeros tiempos de la internet comercial y los operadores nacionales.

ARIN asigna menos ASN que RIPE, 33.123 frente a 40.114, pero casi la misma cantidad de bloques IPv4. El modelo norteamericano es distinto: un puñado de redes muy grandes, proveedores de tránsito tier-one y nubes hyperscale, cada uno con un espacio de direcciones enorme, y una larga cola que les alquila direcciones.

LACNIC tiene más ASN que APNIC, 16.128 frente a 13.981, pese a contar con un tercio de los bloques IPv4 de APNIC. Latinoamérica tiene un enrutamiento muy fragmentado sobre un conjunto de direcciones comparativamente pequeño, que es el aspecto que tiene un mercado de ISP competitivo con una oferta limitada de direcciones.

AFRINIC es el más pequeño, con 5558 bloques y 2821 sistemas autónomos. Para un continente de bastante más de mil millones de habitantes es muy poco, y es el argumento más claro a favor de que existan los registros regionales. Antes de que se creara AFRINIC en 2005, las redes africanas obtenían su espacio de direcciones de ARIN, a miles de kilómetros de distancia, mediante un proceso diseñado para instituciones norteamericanas.

## El número de ASN es el dato más revelador

El recuento de asignaciones es un indicador indirecto. Lo más interesante está en cuántos sistemas autónomos existen, porque un ASN es una decisión de enrutamiento y no un apunte contable.

Un ASN se concede cuando una red tiene intención de anunciar sus propias rutas. Más ASN en una región significa más redes con enrutamiento independiente, lo que se traduce en más diversidad de rutas y más puntos en los que el tráfico puede tomar un camino inesperado. Una región con pocos ASN y bloques grandes tiene una topología más plana: eficiente, pero frágil, ya que un solo problema en un proveedor upstream afecta a una gran parte del espacio de direcciones.

La proporción entre ambos es una medida aceptable de la fragmentación. RIPE NCC ronda los 0,4 ASN por bloque, LACNIC los 0,8 y AFRINIC los 0,5. Los recuentos en bruto se quedan cortos a la hora de mostrar lo diferente que es la construcción de estas regiones.

## El mercado secundario aquí no se ve

Uno de los hechos más importantes sobre la asignación de IPv4 no aparece en los recuentos anteriores. El espacio de direcciones se mueve. Aproximadamente entre 2015 y 2022, el mercado de transferencia de bloques IPv4 movió, según algunas estimaciones, miles de millones de dólares al año, y bloques grandes cambiaron de manos entre RIR, normalmente desde una región con excedente hacia otra con demanda.

Los archivos delegated recogen el resultado de esas transferencias, ya que muestran las tenencias actuales, pero no el flujo. Conviene recordar al leer cualquier gráfico de asignaciones que las cifras son la foto fija de un mercado y no una herencia histórica. El dominio de ARIN en IPv4 no se debe a que en 1990 se le asignara más a Norteamérica; en parte se debe a que los bloques se han movido.

## Advertencias

Estos son recuentos de asignaciones, no de direcciones, y un registro que haya emitido 100.774 bloques puede haberlos emitido más grandes que otro que haya emitido 58.336. Para comparar directamente el espacio de direcciones hace falta la suma de la columna `value`, e incluso eso mide el espacio delegado y no el enrutado, ya que una gran parte del IPv4 delegado nunca se anuncia en BGP.

Los ASN no equivalen a redes. Una organización puede tener muchos (un proveedor de nube que opera en muchas regiones tendrá decenas), y un ASN puede abarcar muchas organizaciones, como en el caso de un LIR que asigna a sus clientes.

Los recuentos cambian. Hay delegaciones a diario.

> Para reproducirlo: `curl -s https://ftp.ripe.net/pub/stats/ripencc/delegated-ripencc-latest` y, a continuación, toma las filas `*|ipv4|*|<n>|summary` y `*|asn|*|<n>|summary`.

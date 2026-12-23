# Quem distribui o quê, e o que esse retrato significa

**Atribuições de IPv4 por RIR**, o número de blocos IPv4 que cada registo delegou.

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks" width="780" alt="who-hands-out-what-and-what-"></a>

**ASN atribuídos por RIR**, quantos sistemas autónomos cada registo distribuiu.

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs" width="780" alt="who-hands-out-what-and-what-"></a>

Ponha os dois lado a lado e verá que não têm a mesma forma.

O RIPE NCC é o que mais atribui de ambos: 40 114 ASN e 100 774 blocos IPv4. Este é o ambiente de encaminhamento mais denso do mundo, onde um grande ISP ou uma grande rede empresarial costuma receber um ASN próprio. A Europa, o Médio Oriente e a Ásia Central estão repletos de redes de média dimensão, e foi também aqui que cresceram a internet comercial dos primórdios e os operadores nacionais.

A ARIN atribui menos ASN do que o RIPE, 33 123 contra 40 114, mas quase tantos blocos IPv4. O modelo norte-americano tem outro aspeto: um punhado de redes muito grandes, fornecedores de trânsito tier-one e clouds hyperscale, cada um com um espaço de endereçamento enorme, e a cauda longa a alugar-lhes endereços.

O LACNIC tem mais ASN do que o APNIC, 16 128 contra 13 981, embora detenha um terço dos blocos IPv4 do APNIC. A América Latina tem um encaminhamento muito granular sobre um conjunto de endereços comparativamente pequeno, que é precisamente o aspeto de um mercado de ISP concorrencial com uma oferta limitada de endereços.

O AFRINIC é o mais pequeno, com 5558 blocos e 2821 sistemas autónomos. Para um continente com bem mais de mil milhões de pessoas, é pouco, e é o argumento mais claro a favor da própria existência dos registos regionais. Antes da criação do AFRINIC, em 2005, as redes africanas obtinham espaço de endereçamento junto da ARIN, a milhares de quilómetros de distância, através de um processo concebido para instituições norte-americanas.

## O número de ASN é o mais revelador

As contagens de atribuições são um indicador indireto. A história mais interessante está no número de sistemas autónomos existentes, porque um ASN é uma decisão de encaminhamento e não um lançamento contabilístico.

Um ASN é emitido quando uma rede tenciona anunciar as suas próprias rotas. Mais ASN numa região significa mais redes com encaminhamento independente, o que significa maior diversidade de encaminhamento e mais pontos onde o tráfego pode seguir um caminho inesperado. Uma região com poucos ASN e blocos grandes tem uma topologia mais plana: eficiente, mas frágil, já que um único problema a montante afeta uma grande parte do espaço de endereçamento.

A proporção entre os dois é uma medida razoável de fragmentação. O RIPE NCC situa-se perto de 0,4 ASN por bloco, o LACNIC perto de 0,8 e o AFRINIC perto de 0,5. Os valores em bruto ficam aquém de mostrar quão diferente é a forma como estas regiões estão construídas.

## O mercado secundário é invisível aqui

Um dos factos mais importantes sobre a atribuição de IPv4 não aparece nas contagens acima. O espaço de endereçamento muda de mãos. Entre cerca de 2015 e 2022, o mercado de blocos IPv4 transferidos valia, segundo algumas estimativas, milhares de milhões de dólares por ano, e grandes blocos passaram de um RIR para outro, geralmente de uma região com excedente para uma região com procura.

Os ficheiros «delegated» registam o resultado dessas transferências, uma vez que mostram quem detém o quê atualmente, mas não o fluxo. Ao ler qualquer gráfico de atribuições, vale a pena lembrar que os números são o instantâneo de um mercado e não uma herança histórica. O domínio da ARIN em IPv4 não se deve a a América do Norte ter recebido mais em 1990; deve-se, em parte, ao facto de os blocos terem mudado de sítio.

## Ressalvas

Estas são contagens de atribuições, não de endereços, e um registo que emitiu 100 774 blocos pode ter emitido blocos maiores do que um registo que emitiu 58 336. Para comparar diretamente o espaço de endereçamento é necessária a soma da coluna `value`, e mesmo essa mede o espaço delegado e não o espaço encaminhado, dado que uma grande parte do IPv4 delegado nunca é anunciada em BGP.

Os ASN não são o mesmo que redes. Uma organização pode deter muitos deles, um fornecedor de cloud que opere em muitas regiões terá dezenas, e um único ASN pode abranger muitas organizações, como no caso de um LIR que atribui recursos aos seus clientes.

As contagens mudam. Há delegações todos os dias.

> Para reproduzir: `curl -s https://ftp.ripe.net/pub/stats/ripencc/delegated-ripencc-latest` e, em seguida, extraia as linhas `*|ipv4|*|<n>|summary` e `*|asn|*|<n>|summary`.

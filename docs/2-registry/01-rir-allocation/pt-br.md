# Quem distribui o quê, e o que esse formato significa

**Alocações de IPv4 por RIR**, o número de blocos IPv4 que cada registro delegou.

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks" width="780" alt="who-hands-out-what-and-what-"></a>

**ASNs alocados por RIR**, quantos sistemas autônomos cada registro distribuiu.

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs" width="780" alt="who-hands-out-what-and-what-"></a>

Coloque os dois lado a lado e o formato não é o mesmo.

O RIPE NCC é o que mais aloca nos dois quesitos: 40.114 ASNs e 100.774 blocos IPv4. Este é o ambiente de roteamento mais denso do mundo, onde um grande ISP ou uma rede corporativa costuma ter um ASN próprio. A Europa, o Oriente Médio e a Ásia Central estão cheios de redes de médio porte, e foi também aqui que cresceram a internet comercial dos primeiros tempos e as operadoras nacionais.

A ARIN aloca menos ASNs que o RIPE, 33.123 contra 40.114, mas quase a mesma quantidade de blocos IPv4. O modelo norte-americano tem outra cara: um punhado de redes muito grandes, provedores de trânsito tier-one e nuvens hyperscale, cada um com um espaço de endereçamento enorme, e a cauda longa alugando deles.

O LACNIC tem mais ASNs que o APNIC, 16.128 contra 13.981, mas detém um terço dos blocos IPv4 do APNIC. A América Latina tem um roteamento bem granular sobre um pool de endereços comparativamente pequeno, que é a cara de um mercado competitivo de ISPs com oferta limitada de endereços.

O AFRINIC é o menor, com 5.558 blocos e 2.821 sistemas autônomos. Para um continente com bem mais de um bilhão de pessoas, isso é pouco, e é o argumento mais claro para a própria existência dos registros regionais. Antes da criação do AFRINIC, em 2005, as redes africanas obtinham espaço de endereçamento da ARIN, a milhares de quilômetros de distância, por meio de um processo desenhado para instituições norte-americanas.

## A contagem de ASNs é o número mais revelador

A contagem de alocações é um indicador indireto. A história mais interessante está em quantos sistemas autônomos existem, porque um ASN é uma decisão de roteamento, e não um lançamento contábil.

Um ASN é emitido quando uma rede pretende anunciar suas próprias rotas. Mais ASNs em uma região significam mais redes roteadas de forma independente, o que significa mais diversidade de roteamento e mais lugares onde o tráfego pode tomar um caminho inesperado. Uma região com poucos ASNs e blocos grandes tem uma topologia mais achatada: eficiente, mas frágil, já que um único problema de upstream afeta uma grande parcela do espaço de endereçamento.

A razão entre os dois é uma boa medida de fragmentação. O RIPE NCC fica perto de 0,4 ASN por bloco, o LACNIC perto de 0,8, o AFRINIC perto de 0,5. Os números brutos subestimam o quanto essas regiões são construídas de formas diferentes.

## O mercado secundário é invisível aqui

Um dos fatos mais importantes sobre a alocação de IPv4 não aparece nas contagens acima. Espaço de endereçamento muda de lugar. Entre aproximadamente 2015 e 2022, o mercado de transferência de blocos IPv4 movimentou bilhões de dólares por ano, segundo algumas estimativas, e grandes blocos trocaram de mãos entre RIRs, geralmente de uma região com sobra para uma região com demanda.

Os arquivos delegated registram o resultado dessas transferências, já que mostram a posse atual, mas não o fluxo. Vale lembrar, ao ler qualquer gráfico de alocação, que os números são o retrato de um mercado, e não uma herança histórica. O domínio da ARIN em IPv4 não se deve a a América do Norte ter recebido mais alocações em 1990; deve-se em parte ao fato de que blocos mudaram de lugar.

## Ressalvas

Estas são contagens de alocações, não de endereços, e um registro que emitiu 100.774 blocos pode ter emitido blocos maiores que os de um registro que emitiu 58.336. Para comparar o espaço de endereçamento diretamente, você precisa da soma da coluna `value`, e mesmo ela mede o espaço delegado, e não o roteado, já que uma grande parcela do IPv4 delegado nunca é anunciada em BGP.

ASNs não são a mesma coisa que redes. Uma organização pode ter vários deles, um provedor de nuvem que opera em muitas regiões terá dezenas, e um único ASN pode abranger várias organizações, como um LIR que aloca para seus clientes.

As contagens mudam. Delegações acontecem diariamente.

> Para reproduzir: `curl -s https://ftp.ripe.net/pub/stats/ripencc/delegated-ripencc-latest` e, em seguida, pegue as linhas `*|ipv4|*|<n>|summary` e `*|asn|*|<n>|summary`.

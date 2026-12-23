# Espaço de endereçamento e sistemas autônomos, país a país

## O que o espaço de endereçamento de um país realmente significa

A expressão é escorregadia, então vale a pena ser preciso. O espaço de endereçamento é alocado em cadeia, de um RIR para um registro nacional, deste para um ISP e do ISP para um cliente. O que os arquivos delegated registram é o elo entre o registro e o próximo detentor na cadeia, que na exportação do APNIC vem marcado com um código de país: o país do cliente do registro, não o lugar onde os endereços são usados.

O número de um país é, portanto, o espaço de endereçamento que o registro da região delegou a organizações registradas naquele país. É um fato sobre onde está a papelada da alocação, e só de forma vaga um fato sobre onde estão as máquinas.

O mesmo vale para os ASNs, com ainda mais força, já que um ASN pertence a uma organização que pode fazer anúncios a partir de qualquer lugar do mundo.

## Espaço de endereçamento IPv4 por país (região do APNIC)

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses" width="780" alt="address-space-and-autonomous"></a>

## ASNs por país (região do APNIC)

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs" width="780" alt="address-space-and-autonomous"></a>

## Dois formatos

Os dois gráficos listam os mesmos países na mesma ordem, classificados por espaço de endereçamento IPv4. Isso é proposital, e é justamente a razão de mostrá-los juntos: um país que aparece perto do topo em um gráfico e lá embaixo no outro está dizendo alguma coisa. Leia os dois em par.

A China detém mais da metade do espaço IPv4 da região, 214,7M de endereços de um total de aproximadamente 350M neste recorte, mas apenas 6.397 ASNs. Um conjunto muito grande de endereços nas mãos de um número comparativamente pequeno de operadores de roteamento. Alocações grandes e concentradas: o formato de um mercado em que um punhado de grandes operadoras e nuvens detém o espaço e todos os outros alugam delas.

A Índia é a imagem espelhada. São 6.253 ASNs, quase tantos quanto a China, para 26,3M de endereços. Ela ocupa o quarto lugar em espaço de endereçamento e o segundo em sistemas autônomos. Muitos sistemas autônomos, menos endereços cada: um mercado de ISPs fragmentado, com milhares de operadores regionais, cada um com um bloco modesto e seu próprio roteamento.

A Indonésia mostra o mesmo de forma ainda mais nítida, 4.027 ASNs para 13,0M de endereços, oitava em espaço de endereçamento e terceira em sistemas autônomos.

Bangladesh é o caso extremo. São 2.022 ASNs para 1,5M de endereços: décimo sexto em espaço de endereçamento, mas, em número de ASNs, está à frente de Japão, Coreia do Sul e Taiwan somados. Um mercado de ISPs jovem e competitivo, com pouquíssimo espaço de endereçamento para repartir.

Na outra ponta do mesmo eixo estão o Japão, com 1.267 ASNs, Taiwan, com 419, e a Coreia do Sul, com 1.149. Dezenas de milhões de endereços cada, nas mãos de apenas algumas centenas ou um milhar de sistemas autônomos. São os mercados de roteamento menos fragmentados da região, onde um punhado de grandes operadoras detém o espaço e faz o roteamento por conta própria.

## A parte interessante é a proporção

Junte os dois gráficos e surge um terceiro número: ASNs por milhão de endereços, uma medida aproximada de quão fragmentado é o mercado de roteamento de um país e, portanto, de quanto do plano de controle da internet está ali.

- China: cerca de 30 ASNs por milhão de endereços
- Índia: cerca de 238
- Japão: cerca de 23
- Bangladesh: cerca de 1.367, o mais fragmentado da região

Por endereço, o mercado de roteamento da Índia é aproximadamente oito vezes mais fragmentado que o da China. As consequências são reais. Mais operadores independentes significam caminhos mais diversos, o que ajuda na resiliência, mas também mais pontos em que um erro de roteamento pode jogar o tráfego em um blackhole, e uma superfície muito maior de infraestrutura operada de forma independente para manter com os patches em dia.

## Por que "onde" é a pergunta errada para ASNs

Um ASN pertence a uma organização, e uma organização opera globalmente, então as contagens por país acima descrevem onde o operador está registrado, não onde está a sua rede. Um provedor de nuvem registrado em um país pode originar prefixos para todos os continentes.

O uso honesto do gráfico de ASNs é, portanto, estrutural: a quantas redes independentes pertence o espaço de endereçamento de um país e, logo, quantas organizações estão em posição de tomar decisões de roteamento sobre ele. Essa é uma questão de governança, e vale a pena levantá-la.

## Ressalvas

Este recorte cobre o registro da Ásia-Pacífico, porque o APNIC é o que publica linhas por país dentro da própria exportação delegated. O ARIN e o RIPE NCC as publicam separadamente, e a cobertura de países deles é diferente.

O IPv6 fica de fora, já que as linhas de IPv6 da mesma exportação são apenas de resumo. Delegado não é o mesmo que roteado, e uma parcela substancial do IPv4 alocado nunca é anunciada no BGP. Tudo aqui é um retrato de 2026-10-29.

> Para reproduzir: `curl -s https://ftp.apnic.net/stats/apnic/delegated-apnic-latest`, depois some a coluna `value` de todas as linhas `<cc>|ipv4|<start>|<count>|...`, e faça o mesmo para as linhas `<cc>|asn|...`.

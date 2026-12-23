# Espaço de endereçamento e sistemas autónomos, país a país

## O que significa realmente o espaço de endereçamento de um país

A expressão é escorregadia, pelo que vale a pena ser preciso. O espaço de endereçamento é atribuído ao longo de uma cadeia: de um RIR para um registo nacional, deste para um ISP e deste para um cliente. O que os ficheiros delegated registam é a ligação entre o registo e o detentor seguinte na cadeia, que na exportação do APNIC vem marcado com um código de país: o país do cliente do registo, não o local onde os endereços são usados.

O valor de um país é, portanto, o espaço de endereçamento que o registo da região delegou em organizações registadas nesse país. É um facto sobre o sítio onde está a papelada da atribuição, e só vagamente um facto sobre o sítio onde estão as máquinas.

O mesmo se aplica aos ASN, e com mais força ainda, já que um ASN pertence a uma organização que pode fazer anúncios a partir de qualquer parte do mundo.

## Espaço de endereçamento IPv4 por país (região APNIC)

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses" width="780" alt="address-space-and-autonomous"></a>

## ASN por país (região APNIC)

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs" width="780" alt="address-space-and-autonomous"></a>

## Duas formas

Os dois gráficos apresentam os mesmos países pela mesma ordem, ordenados por espaço de endereçamento IPv4. É propositado, e é a razão para os mostrar juntos: um país que esteja perto do topo num gráfico e muito abaixo no outro está a dizer-te alguma coisa. Lê-os aos pares.

A China detém mais de metade do espaço IPv4 da região, 214,7 M de endereços num total de cerca de 350 M neste recorte, mas apenas 6397 ASN. Um conjunto de endereços muito grande nas mãos de um número comparativamente pequeno de operadores de encaminhamento. Atribuições grandes e concentradas: a forma de um mercado em que um punhado de grandes operadoras e fornecedores de cloud detém o espaço e todos os outros o alugam a eles.

A Índia é a imagem em espelho. 6253 ASN, quase tantos como a China, para 26,3 M de endereços. É a quarta em espaço de endereçamento e a segunda em sistemas autónomos. Muitos sistemas autónomos, cada um com menos endereços: um mercado de ISP fragmentado, com milhares de operadores regionais, cada qual com um bloco modesto e o seu próprio encaminhamento.

A Indonésia mostra o mesmo de forma ainda mais vincada, com 4027 ASN para 13,0 M de endereços: oitava em espaço de endereçamento e terceira em sistemas autónomos.

O Bangladeche é o caso extremo. 2022 ASN para 1,5 M de endereços: décimo sexto em espaço de endereçamento e, no entanto, em número de ASN está à frente do Japão, da Coreia do Sul e de Taiwan juntos. Um mercado de ISP jovem e competitivo, com muito pouco espaço de endereçamento para distribuir.

Na outra ponta do mesmo eixo estão o Japão, com 1267 ASN, Taiwan, com 419, e a Coreia do Sul, com 1149. Dezenas de milhões de endereços cada um, detidos por apenas umas centenas ou um milhar de sistemas autónomos. São os mercados de encaminhamento menos fragmentados da região, onde um punhado de grandes operadoras detém o espaço e faz ela própria o encaminhamento.

## O interessante está no rácio

Junta os dois gráficos e surge um terceiro número: ASN por milhão de endereços, uma medida aproximada de quão fragmentado é o mercado de encaminhamento de um país e, portanto, de quanto do plano de controlo da internet ali reside.

- China: cerca de 30 ASN por milhão de endereços
- Índia: cerca de 238
- Japão: cerca de 23
- Bangladeche: cerca de 1367, o mais fragmentado da região

O mercado de encaminhamento da Índia é cerca de oito vezes mais fragmentado do que o da China, por endereço. As consequências são reais. Mais operadores independentes significam caminhos mais diversificados, o que ajuda à resiliência, mas também mais pontos onde um erro de encaminhamento pode atirar o tráfego para um buraco negro, e uma superfície muito maior de infraestrutura operada de forma independente para manter atualizada com correções.

## Porque é que «onde» é a pergunta errada para os ASN

Um ASN pertence a uma organização, e uma organização opera à escala global, pelo que as contagens por país apresentadas acima descrevem onde o operador está registado, não onde está a sua rede. Um fornecedor de cloud registado num país pode originar prefixos para todos os continentes.

A utilização honesta do gráfico de ASN é, por isso, estrutural: por quantas redes independentes se reparte o espaço de endereçamento de um país e, portanto, quantas organizações estão em posição de tomar decisões de encaminhamento sobre ele. É uma questão de governação, e vale a pena colocá-la.

## Ressalvas

Este recorte abrange o registo da Ásia-Pacífico, porque é o APNIC que publica linhas por país dentro da própria exportação delegated. O ARIN e o RIPE NCC publicam-nas em separado, e a sua cobertura de países é diferente.

O IPv6 não está incluído, já que as linhas IPv6 da mesma exportação são apenas de resumo. Delegado não é o mesmo que encaminhado, e uma parte substancial do IPv4 atribuído nunca é anunciada em BGP. Tudo o que aqui está é um instantâneo de 2026-10-29.

> Reproduz: `curl -s https://ftp.apnic.net/stats/apnic/delegated-apnic-latest` e depois soma a coluna `value` de todas as linhas `<cc>|ipv4|<start>|<count>|...`, e faz o mesmo para as linhas `<cc>|asn|...`.

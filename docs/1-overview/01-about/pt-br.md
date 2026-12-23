# Endereços, sistemas autônomos e os cinco registros que os distribuem

## Dois tipos de número, que respondem a perguntas diferentes

A maioria das pessoas imagina a internet como uma pilha de endereços: 1.1.1.1, 192.168.1.1, `2606:4700:4700::1111`. Um endereço diz onde um pacote deve ser entregue. É um identificador hierárquico, distribuído em blocos, e é o que de fato aparece na rede.

O roteamento, porém, não trabalha com endereços. A tabela de um roteador não diz "para 1.1.1.1"; ela diz "para o AS13335, passando por este vizinho". Por baixo existe um segundo sistema de numeração, o **Autonomous System Number** (número de sistema autônomo). Um ASN identifica uma rede, geralmente uma organização, que anuncia suas próprias rotas no sistema BGP global. Todo prefixo IP na internet pertence a exatamente um ASN.

Essa distinção explica muita coisa que, de outra forma, parece estranha. Espaço de endereçamento pode ser comprado, transferido e revendido; um ASN não, porque é um identificador e não um recurso, e fica com quem o registrou. Um único ASN pode deter um número enorme de endereços, e um endereço pode pertencer a um ASN que é, ele próprio, um ISP que revende para milhares de clientes. Duas redes na mesma cidade podem estar em ASNs diferentes, e dois ASNs podem ter endereços em todos os países.

## A cadeia de alocação

Nenhum dos dois tipos de número vai direto para quem acaba usando:

```
IANA  ──►  Regional Internet Registry (RIR)  ──►  National IR (or LIR)  ──►  ISP  ──►  end customer
```

A IANA controla o topo do espaço de endereçamento e delega aos cinco RIRs, que são as instituições que de fato detêm o recurso. A maioria dos RIRs então aloca para registros nacionais ou regionais, que alocam para grandes ISPs, que alocam para seus clientes. Cada elo dessa cadeia é uma delegação, e toda delegação é registrada. É por isso que os arquivos de estatísticas de delegação existem, e por isso esta página pode ser construída a partir deles.

## Os cinco registros

| Registro | Região | Alocações IPv4 | ASNs |
|---|---|---|---|
| RIPE NCC | Europa, Oriente Médio, Ásia Central | 100.774 | 40.114 |
| ARIN | América do Norte | 81.326 | 33.123 |
| LACNIC | América Latina e Caribe | 20.450 | 16.128 |
| APNIC | Ásia-Pacífico | 58.336 | 13.981 |
| AFRINIC | África | 5.558 | 2.821 |

*(contagens de alocações extraídas dos arquivos de estatísticas de delegação dos RIRs, snapshot de 2026-10-29)*

O RIPE NCC é quem mais distribui os dois, e isso diz menos sobre a Europa do que sobre como a internet foi construída e depois reorganizada. A história da alocação de IPv4 foi dominada por transferências e redelegações, e o RIPE NCC acabou ficando com a maior fatia de cada recurso.

A ARIN fica em segundo lugar em alocações, mas em primeiro em espaço de endereçamento por ASN: blocos grandes, menos operadoras.

A AFRINIC é a menor nas duas colunas, e é exatamente por isso que existem registros regionais. Um continente com bem mais de um bilhão de pessoas, 2.821 sistemas autônomos e uma pequena parcela do espaço de endereçamento representa uma fatia fina do plano de controle da internet. Os registros regionais existem para que a alocação não precise acontecer do outro lado de um oceano.

## Por que o IPv6 muda a conta

O IPv4 tem cerca de 4,3 bilhões de endereços. O IPv6 tem cerca de 3,4 × 10³⁸, um número tão grande que o jeito usual de pensar em escassez deixa de fazer qualquer sentido. A pergunta interessante sobre o IPv6 deixou de ser "há o suficiente?" e passou a ser "por que se usa tão pouco dele?", o que é um problema de implantação e roteamento, não de alocação.

Esta página fica no IPv4, porque é nele que a pressão por alocação é visível.

## As ferramentas que já fazem isso

Perguntar "de quem é este IP" ou "quem é este ASN" é fácil. Há quatro famílias de serviços que respondem, e elas respondem a perguntas bem diferentes. Saber qual usar poupa muito tempo, então aqui estão.

### Os próprios registros

Os cinco RIRs são a fonte oficial, porque foram eles que fizeram as alocações. Cada um publica um servidor whois, um endpoint RDAP e um dump legível por máquina de tudo o que delegou.

- [RIPE whois](https://www.ripe.net/manage-ips-and-asns/db/) e [rdap.db.ripe.net](https://rdap.db.ripe.net/) — as alocações da Europa, do Oriente Médio e da Ásia Central
- [ARIN RDAP](https://rdap.arin.net/registry/ip/8.8.8.8) e `whois.arin.net/rest/net/…` — América do Norte
- [APNIC whois](https://wq.apnic.net/) — Ásia-Pacífico. Note que o parâmetro é `?searchtext=`, e não `?ip=`
- LACNIC e AFRINIC, no mesmo formato

O whois é o mais antigo deles e ainda o mais útil: uma porta acessível por telnet e uma sintaxe de consulta, com saída feita para um ser humano ler. O RDAP é o sucessor, com a mesma informação via HTTP em JSON, e é o padrão que a IANA exige.

A terceira opção é a que quase ninguém usa, e é a mais interessante para esta página: o arquivo `delegated-*-latest` que cada RIR publica. Legível por máquina, completo, atualizado diariamente, sem chave e sem rate limit. O do RIPE tem 18 MB, o da ARIN 13 MB, o do APNIC 9 MB.

### Agregadores de roteamento

Estes respondem a outra pergunta: o que está sendo anunciado de fato neste momento, e por quem.

| Serviço | O que oferece | Chave | Observações |
|---|---|---|---|
| [RIPEstat](https://stat.ripe.net/) | Mais de 60 datasets: tamanho da tabela de roteamento, prefixos anunciados, visão geral de ASN, vizinhos e seu histórico, validação RPKI, relacionamentos da CAIDA, transferências de endereços | nenhuma | Gratuito, e nas palavras do próprio RIPE não há "limite para a quantidade de requisições". Oito conexões simultâneas por IP |
| [CAIDA AS Rank](https://asrank.caida.org/) | ASes classificados por tráfego, tamanho do cone dividido em provider/peer/customer e um grafo de relacionamentos entre ASes | nenhuma | GraphQL v2, 122.962 ASes |
| [RouteViews](https://www.routeviews.org/) | Snapshots da tabela de roteamento global e dumps MRT brutos desde 2001 | nenhuma | API JSON. Acesso de visitante é de 1 req/s; 10 req/s com chave |
| [PeeringDB](https://www.peeringdb.com/api/net) | Quais redes existem e onde se interconectam. 35.779 redes, 1.332 IXPs | nenhuma para leitura | Anônimo: 20/min |
| [RADb](https://www.radb.net/) | O banco de objetos IRR, com os ROAs de RPKI espelhados | nenhuma para whois | O whois na porta 43 é gratuito e anônimo; a API REST de busca é uma assinatura de US$ 595 por ano |
| [bgp.tools](https://bgp.tools/) | As melhores páginas de ASN da web: prefixos, upstreams, peers, RPKI, IRR | para as páginas interativas | Veja abaixo |
| [bgp.he.net](https://bgp.he.net/) | O toolkit da Hurricane Electric, com 11 relatórios de estatísticas da internet | nenhuma | Veja abaixo |

Dois deles merecem uma nota.

**O bgp.tools exige login nas páginas interativas** — `/as/`, `/prefix/` e `/api/query.js` redirecionam para `/login?must-login`. Três endpoints de dados ainda respondem sem autenticação: `bgp.tools/table.jsonl` (23,5 MB, 451.159 linhas), `bgp.tools/asns.csv` (4,5 MB) e `map.bgp.tools/`, um mapa interativo de todo o espaço IPv4. O robots.txt deles bloqueia expressamente ClaudeBot, GPTBot, OAI-SearchBot e outros, por isso este site não toca na camada interativa nem na API deles.

**O bgp.he.net desenha bons gráficos** — seis deles, além de um grafo de AS path renderizado no servidor —, mas não tem API oficial, nem exportação em massa, nem licença de dados clara. Terceiros já fazem scraping dele comercialmente. Quando quiser dados de BGP, use RIPEstat, RADb e RouteViews.

Vale conhecer mais um desta família: o [iptoasn.com](https://iptoasn.com/) publica o mapeamento completo de IP para ASN para download, atualizado de hora em hora. A API pública foi desativada em 2020, mas os arquivos continuam lá e continuam gratuitos.

### APIs comerciais de dados de IP

Para "onde está este IP e de quem é", estas são o caminho mais rápido.

| Serviço | Chave | Plano gratuito | O que retorna |
|---|---|---|---|
| [ip.guide](https://ip.guide/) | nenhuma | sem limite publicado | País, cidade, ASN, organização, coordenadas — o conjunto completo |
| [ipwho.is](https://ipwho.is/8.8.8.8) | nenhuma | 1.000/dia por IP de cliente | País, cidade, ASN, ISP, coordenadas, fuso horário, moeda |
| [ip-api.com](http://ip-api.com/json/8.8.8.8) | nenhuma | 45 req/min por IP | País, região, cidade, ISP, AS, nome do AS, latência. Somente HTTP, apenas para uso não comercial |
| [ipinfo.io](https://ipinfo.io/8.8.8.8/json) | token gratuito para o Lite | O Lite é ilimitado; o antigo endpoint sem chave permite 50 mil/mês e retorna menos | ASN, organização, localização, CEP, fuso horário, empresa |
| [ipdata.co](https://ipdata.co/) | `ipdata.free` funciona sem chave | 1.000 consultas de cidade/dia; país e ASN são ilimitados | ASN, organização, cidade |
| [ipapi.co](https://ipapi.co/) | cadastro por e-mail | 30.000/mês, mas ≤1.000/dia | ASN e organização |

Eles retornam campos quase idênticos, porque todos leem os mesmos bancos GeoIP por baixo.

### Linha de comando

A implementação de referência é o [github.com/nitefood/asn](https://github.com/nitefood/asn) — um script Bash com 1.944 estrelas, licença MIT, ainda atualizado em outubro de 2026 e empacotado para Alpine, Debian, Homebrew, Nix, AUR e FreeBSD. Ele faz mais do que qualquer outra coisa aqui: números de AS, prefixos, ISPs, países, cadeias de upstream e validação RPKI em cada hop, com 16 opções de linha de comando e 18 fontes de dados por trás.

O preço são oito pacotes do sistema: `curl whois bind9-host mtr-tiny jq ipcalc grepcidr nmap ncat aha`.

Outros que valem uma olhada:

| Ferramenta | Linguagem | Estrelas | O que faz |
|---|---|---|---|
| [nexttrace](https://github.com/nxtrace/NTrace-core) | Go | 8.254 | A ferramenta com mais estrelas neste segmento. Traceroute com o ASN e a localização de cada hop; `--from<country>` escolhe probes via Globalping |
| [ttl](https://github.com/lance0/ttl) | Rust | 1.489 | "Um mtr melhor", com detecção de ECMP e parsing de labels MPLS |
| [asnmap](https://github.com/projectdiscovery/asnmap) | Go | 1.145 | O caminho inverso: de ASN ou organização para CIDR. Agora exige uma chave de API da ProjectDiscovery |
| [asname](https://github.com/flyingllama87/asname) | Go | nova | LC-trie offline, de IP ou hostname para ASN e nome do AS, com `--rest` para servir como API |
| [aslookup](https://github.com/nieldk/aslookup) | C | nova | Nenhuma dependência de comandos externos — só libcurl e libcjson |

E a que já está na sua máquina é a mais subestimada. O `whois` contra o Team Cymru retorna um registro completo, de graça e para sempre, sem cadastro:

```sh
whois -h whois.cymru.com " -v 8.8.8.8"
# 15169 | 8.8.8.0/24 | US | arin | 2023-12-28 | GOOGLE - Google LLC, US
```

O Team Cymru também fala DNS (registros TXT) e tem modo em lote. O que ele não fornece é geografia em nível de cidade, e o código de país vem do registro, não de onde o endereço é realmente usado — às vezes a uma boa distância um do outro.

### O que falta em todas elas

Junte as quatro famílias e a mesma lacuna aparece em cada uma.

Elas foram feitas para responder a uma pergunta por vez. Todas recebem uma entrada e retornam um registro. Perguntar "como é o espaço IPv4 da França" ou "qual país tem o mercado de roteamento mais fragmentado" não é uma consulta que alguma delas aceite — você teria que pegar alguns milhares de linhas de saída do whois e passá-las por uma planilha.

A saída é uma tabela ou JSON, nunca uma imagem. Isso vem do modelo de dados, não de preguiça: uma consulta retorna um registro, e um registro não tem um formato que valha a pena desenhar.

E os dados oficiais ficam em outro lugar completamente diferente. A única fonte oficial, em massa e legível por máquina são os arquivos de delegação dos RIRs, e usá-los significa escrever o seu próprio parser.

Há mais uma coisa que precisa ser dita com honestidade: vários sites já desenham grafos de topologia em nível de AS — Internet Health Report, BGPTrace, as-graph, bgpmap.net, APNIC REx, ISOC Pulse, CleanIP, SecViz e os projetos AS Core e AS Reach da própria CAIDA. Só o RIPEstat oferece 86 widgets incorporáveis. Portanto, a lacuna não é que ninguém desenhe isso.

A lacuna é que todos eles são aplicações interativas. Mude um parâmetro e você ganha uma página nova; nunca uma URL para a imagem que está vendo. E o único produto que trata direito o formato da distribuição, o "Summarize IPs" do ipinfo, só funciona com a lista de endereços que você mesmo cola — não existe uma versão dele para "como é a estrutura de endereços deste RIR".

E é exatamente isso que uma URL de gráfico é. Troque `type=hbar` por `type=pie` e você tem outra imagem dos mesmos dados; troque a consulta e você tem outra pergunta. O parâmetro *é* a pergunta, e ele fica na barra de endereços.

### Um limite que vale conhecer

O Draw vem com treze tipos de gráfico: `pie bar hbar line area radar gauge scatter combo sankey qr archmap mindmap`. Entre eles não há grafo de nós e arestas com layout force-directed, o que descarta hospedar por conta própria os diagramas de topologia de AS path. Esse trabalho continua com o bgpmap.net, cuja saída em Graphviz pode ser incorporada como está.

O `sankey` é o interessante, porque os dados de relacionamento entre ASes já estão exatamente nesse formato. A CAIDA os publica mensalmente como `provider|customer|-1` e `peer|peer|0` — um grafo direcionado com uma divisão natural em três, que é justamente o que um sankey desenha.

### Três fontes que vale a pena salvar nos favoritos

| Fonte | Chave | O que você obtém |
|---|---|---|
| [bgpmap.net](https://bgpmap.net/) | nenhuma, sem cadastro | `POST /api/v1/snapshots {"resource":"1.1.1.0/24"}` retorna ASes de origem, upstreams, estado do RPKI e um SVG e um PNG de Graphviz prontos. Lotes de até 100 |
| [api.routeviews.org](https://api.routeviews.org/) | opcional | `/asn/{n}`, `/prefix/{cidr}` com os peers que reportam e os AS paths, `/rib/collectors`, `/collector/` com coordenadas |
| [CAIDA AS Relationships](https://publicdata.caida.org/datasets/as-relationships/serial-1/) | nenhuma, download público | Um arquivo mensal, de 1998-01 até hoje, com os relacionamentos entre ASes — a matéria-prima para um sankey |

## Se você só quer um registro, use estes

| Você quer | Use | Precisa de chave? |
|---|---|---|
| O registro cadastral de um IP | whois / RDAP de cada RIR | não |
| Onde está um IP, quem é o dono, qual o ASN | [ip.guide](https://ip.guide/) · [ipwho.is](https://ipwho.is/) · [ipinfo.io](https://ipinfo.io/) | não |
| O tamanho de um ASN e sua posição no ranking | [CAIDA AS Rank](https://asrank.caida.org/) | não |
| Quem anuncia um prefixo e o estado do RPKI | [RIPEstat](https://stat.ripe.net/) · [RouteViews](https://www.routeviews.org/) | não |
| Como é o AS path até um IP | [bgpmap.net](https://bgpmap.net/) · [BGPTrace](https://bgptrace.com/) | não |
| Como redes e IXPs se interconectam | [PeeringDB](https://www.peeringdb.com/) · [RADb](https://www.radb.net/) | não |

Esta página faz outro trabalho. Essas ferramentas dão um registro; esta aqui dá uma distribuição.

## Como adicionar uma página

Todo o mecanismo deste site se resume a uma coisa: transformar dados em uma URL com os parâmetros explícitos.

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

Os parâmetros substituíveis são o propósito de tudo isso. Troque `product:nginx` por `org:yourcompany` e o mesmo template vira um retrato do seu próprio parque. Ou seja, o que uma página daqui oferece não é um gráfico acabado, mas um template que você pode desmontar e modificar.

A estrutura do repositório, as regras de nomenclatura, como as rotas são geradas e o que o CI verifica estão em [CONTRIBUTING.md](https://github.com/x-cmd/asn/blob/main/CONTRIBUTING.md). As notas para agentes de IA estão em [SKILL.md](https://github.com/x-cmd/asn/blob/main/SKILL.md).

## De onde vêm os números

Tudo aqui é calculado a partir das exportações `delegated-*-latest` dos próprios RIRs, os arquivos oficiais dos registros, e não de um espelho de terceiros. Os recortes por país usam a região do APNIC, porque o APNIC é o registro que publica linhas por país dentro da mesma exportação; a ARIN e o RIPE NCC as publicam separadamente.

Uma ressalva vale para todas as tabelas deste site. São contagens de alocações, não de endereços. Um registro que distribuiu 100.774 blocos pode ter distribuído blocos maiores do que outro que distribuiu menos. A próxima página coloca os dois recursos dos RIRs lado a lado, o que torna a distinção visível.

> CLI: `x ip cidr` · `x ip map` — veja [x-cmd.com/mod/ip](https://x-cmd.com/mod/ip) Dados: [ftp.ripe.net](https://ftp.ripe.net/pub/stats/ripencc/) · [ftp.apnic.net](https://ftp.apnic.net/stats/apnic/) · [ftp.arin.net](https://ftp.arin.net/pub/stats/arin/) · [ftp.lacnic.net](https://ftp.lacnic.net/pub/stats/lacnic/) · [ftp.afrinic.net](https://ftp.afrinic.net/pub/stats/afrinic/)

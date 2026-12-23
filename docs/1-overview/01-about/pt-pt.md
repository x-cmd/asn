# Endereços, sistemas autónomos e os cinco registos que os distribuem

## Dois tipos de número que respondem a perguntas diferentes

A maioria das pessoas imagina a internet como um monte de endereços: 1.1.1.1, 192.168.1.1, `2606:4700:4700::1111`. Um endereço diz onde um pacote deve ser entregue. É um identificador hierárquico atribuído em blocos, e é o que realmente aparece no fio.

O encaminhamento, porém, não funciona de todo com endereços. A tabela de um router não diz «para 1.1.1.1»; diz «para AS13335, através deste vizinho». Por baixo existe um segundo sistema de numeração, o **Autonomous System Number** (número de sistema autónomo). Um ASN identifica uma rede, normalmente uma organização, que anuncia as suas próprias rotas no sistema BGP global. Cada prefixo IP na internet pertence a exatamente um ASN.

A distinção explica muita coisa que, de outro modo, parece estranha. O espaço de endereçamento pode ser comprado, transferido e revendido; um ASN não pode, porque é um identificador e não um recurso, e fica com quem o registou. Um ASN pode deter um número enorme de endereços, e um endereço pode pertencer a um ASN que é, ele próprio, um ISP a revender a milhares de clientes. Duas redes na mesma cidade podem estar em ASN diferentes, e dois ASN podem ter endereços em todos os países.

## A cadeia de atribuição

Nenhum dos dois tipos de número vai diretamente para quem acaba por o utilizar:

```
IANA  ──►  Regional Internet Registry (RIR)  ──►  National IR (or LIR)  ──►  ISP  ──►  end customer
```

A IANA detém o topo do espaço de endereçamento e delega nos cinco RIR, que são as instituições que efetivamente detêm o recurso. A maioria dos RIR atribui depois a registos nacionais ou regionais, que atribuem a grandes ISP, que atribuem aos seus clientes. Cada elo dessa cadeia é uma delegação, e cada delegação fica registada. É por isso que existem os ficheiros de estatísticas de delegação, e é por isso que esta página pode ser construída a partir deles.

## Os cinco registos

| Registo | Região | Atribuições IPv4 | ASN |
|---|---|---|---|
| RIPE NCC | Europa, Médio Oriente, Ásia Central | 100 774 | 40 114 |
| ARIN | América do Norte | 81 326 | 33 123 |
| LACNIC | América Latina e Caraíbas | 20 450 | 16 128 |
| APNIC | Ásia-Pacífico | 58 336 | 13 981 |
| AFRINIC | África | 5558 | 2821 |

*(contagens de atribuições retiradas dos ficheiros de estatísticas de delegação dos RIR, instantâneo de 2026-10-29)*

O RIPE NCC é quem mais distribui de ambos, e isso diz menos sobre a Europa do que sobre a forma como a internet foi construída e depois reorganizada. A história da atribuição de IPv4 tem sido dominada por transferências e redelegações, e o RIPE NCC acabou por ficar com a maior fatia de cada recurso.

A ARIN é segunda em atribuições, mas primeira em espaço de endereçamento por ASN: blocos grandes, menos operadores.

A AFRINIC é a mais pequena em ambas as colunas, e essa é precisamente a razão de ser dos registos regionais. Um continente com bem mais de mil milhões de pessoas, com 2821 sistemas autónomos e uma pequena parte do espaço de endereçamento, é uma fatia magra do plano de controlo da internet. Os registos regionais existem para que a atribuição não tenha de acontecer do outro lado de um oceano.

## Porque é que o IPv6 muda as contas

O IPv4 tem cerca de 4,3 mil milhões de endereços. O IPv6 tem cerca de 3,4 × 10³⁸, um número tão grande que a forma habitual de pensar na escassez deixa por completo de se aplicar. A pergunta interessante sobre o IPv6 deixou de ser «há que chegue?» e passou a ser «porque é que se usa tão pouco?», o que é um problema de implementação e encaminhamento, e não de atribuição.

Esta página fica-se pelo IPv4, porque é aí que a pressão sobre a atribuição é visível.

## As ferramentas que já fazem isto

Perguntar «de quem é este IP?» ou «quem é este ASN?» é fácil. Há quatro famílias de serviços que respondem, e respondem a perguntas bastante diferentes. Saber qual escolher poupa muito tempo, por isso aqui ficam.

### Os próprios registos

Os cinco RIR são a fonte autoritativa, porque foram eles que fizeram a atribuição. Cada um publica um servidor whois, um endpoint RDAP e um dump legível por máquina de tudo o que delegou.

- [RIPE whois](https://www.ripe.net/manage-ips-and-asns/db/) e [rdap.db.ripe.net](https://rdap.db.ripe.net/) — as atribuições europeias, do Médio Oriente e da Ásia Central
- [ARIN RDAP](https://rdap.arin.net/registry/ip/8.8.8.8) e `whois.arin.net/rest/net/…` — América do Norte
- [APNIC whois](https://wq.apnic.net/) — Ásia-Pacífico. Atenção: o parâmetro é `?searchtext=`, não `?ip=`
- LACNIC e AFRINIC, no mesmo formato

O whois é o mais antigo destes e continua a ser o mais útil: uma porta telnet e uma sintaxe de consulta, com uma saída pensada para ser lida por humanos. O RDAP é o seu sucessor, a mesma informação por HTTP em JSON, e é a norma que a IANA exige.

A terceira opção é a que quase ninguém usa, e é a mais interessante para esta página: o ficheiro `delegated-*-latest` que cada RIR publica. Legível por máquina, completo, atualizado diariamente, sem chave e sem limite de pedidos. O do RIPE tem 18 MB, o da ARIN 13 MB, o da APNIC 9 MB.

### Agregadores de encaminhamento

Estes respondem a uma pergunta diferente — o que está efetivamente a ser anunciado neste momento, e por quem.

| Serviço | O que tem | Chave | Notas |
|---|---|---|---|
| [RIPEstat](https://stat.ripe.net/) | Mais de 60 conjuntos de dados: tamanho da tabela de encaminhamento, prefixos anunciados, visão geral de ASN, vizinhos e respetivo histórico, validação RPKI, relações da CAIDA, transferências de endereços | nenhuma | Gratuito, e nas palavras do próprio RIPE «no limit on the amount of requests» (sem limite de pedidos). Oito ligações simultâneas por IP |
| [CAIDA AS Rank](https://asrank.caida.org/) | AS ordenados por tráfego, tamanho do cone discriminado por fornecedor/peer/cliente e um grafo de relações entre AS | nenhuma | GraphQL v2, 122 962 AS |
| [RouteViews](https://www.routeviews.org/) | Instantâneos da tabela de encaminhamento global e dumps MRT em bruto desde 2001 | nenhuma | API JSON. O acesso como convidado é de 1 pedido/s; 10 pedidos/s com chave |
| [PeeringDB](https://www.peeringdb.com/api/net) | Que redes existem e onde se interligam. 35 779 redes, 1332 IXP | nenhuma para leitura | Anónimo: 20/min |
| [RADb](https://www.radb.net/) | A base de dados de objetos IRR, com os ROA RPKI replicados | nenhuma para whois | O whois na porta 43 é gratuito e anónimo; a API de pesquisa REST é uma subscrição de 595 $/ano |
| [bgp.tools](https://bgp.tools/) | As melhores páginas de ASN da web: prefixos, upstreams, peers, RPKI, IRR | para as páginas interativas | Ver abaixo |
| [bgp.he.net](https://bgp.he.net/) | O conjunto de ferramentas da Hurricane Electric, com 11 relatórios de estatísticas da internet | nenhuma | Ver abaixo |

Dois destes merecem uma nota.

**O bgp.tools tem uma barreira de início de sessão nas páginas interativas** — `/as/`, `/prefix/` e `/api/query.js` redirecionam todos para `/login?must-login`. Três endpoints de dados continuam a responder sem autenticação: `bgp.tools/table.jsonl` (23,5 MB, 451 159 linhas), `bgp.tools/asns.csv` (4,5 MB) e `map.bgp.tools/`, um mapa interativo de todo o espaço IPv4. O robots.txt deles proíbe liminarmente o ClaudeBot, o GPTBot, o OAI-SearchBot e outros, por isso este site não toca na camada interativa nem na API.

**O bgp.he.net desenha bons gráficos** — seis deles, mais um grafo de caminhos de AS gerado no servidor —, mas não tem API oficial, nem exportação em massa, nem uma licença de dados clara. Há terceiros que já o andam a raspar para fins comerciais. Quando quiseres dados BGP, usa antes o RIPEstat, o RADb e o RouteViews.

Vale a pena conhecer mais um desta família: o [iptoasn.com](https://iptoasn.com/) publica o mapeamento completo de IP para ASN como transferência, atualizado de hora a hora. A API pública foi descontinuada em 2020, mas os ficheiros continuam lá e continuam gratuitos.

### APIs comerciais de dados de IP

Para «onde está este IP e de quem é», são o caminho mais rápido.

| Serviço | Chave | Plano gratuito | O que devolve |
|---|---|---|---|
| [ip.guide](https://ip.guide/) | nenhuma | sem limite publicado | País, cidade, ASN, organização, coordenadas — o conjunto completo |
| [ipwho.is](https://ipwho.is/8.8.8.8) | nenhuma | 1000/dia por IP de cliente | País, cidade, ASN, ISP, coordenadas, fuso horário, moeda |
| [ip-api.com](http://ip-api.com/json/8.8.8.8) | nenhuma | 45 pedidos/min por IP | País, região, cidade, ISP, AS, nome do AS, latência. Apenas HTTP, apenas para uso não comercial |
| [ipinfo.io](https://ipinfo.io/8.8.8.8/json) | token gratuito para o Lite | O Lite é ilimitado; o antigo endpoint sem chave permite 50 mil/mês e devolve menos | ASN, organização, localização, código postal, fuso horário, empresa |
| [ipdata.co](https://ipdata.co/) | `ipdata.free` funciona sem chave | 1000 consultas de cidade/dia; país e ASN são ilimitados | ASN, organização, cidade |
| [ipapi.co](https://ipapi.co/) | registo por e-mail | 30 000/mês, mas ≤1000/dia | ASN e organização |

Devolvem campos quase idênticos, porque todos leem as mesmas bases de dados GeoIP por baixo.

### Linha de comandos

A implementação de referência é [github.com/nitefood/asn](https://github.com/nitefood/asn) — um script Bash com 1944 estrelas, licença MIT, ainda atualizado em outubro de 2026 e empacotado para Alpine, Debian, Homebrew, Nix, AUR e FreeBSD. Faz mais do que qualquer outra coisa aqui: números de AS, prefixos, ISP, países, cadeias de upstream e validação RPKI em cada salto, com 16 opções de linha de comandos e 18 fontes de dados por trás.

O preço são oito pacotes do sistema: `curl whois bind9-host mtr-tiny jq ipcalc grepcidr nmap ncat aha`.

Outras que merecem uma espreitadela:

| Ferramenta | Linguagem | Estrelas | O que faz |
|---|---|---|---|
| [nexttrace](https://github.com/nxtrace/NTrace-core) | Go | 8254 | A ferramenta com mais estrelas nesta área. Traceroute com o ASN e a localização de cada salto; `--from<country>` escolhe sondas através do Globalping |
| [ttl](https://github.com/lance0/ttl) | Rust | 1489 | «Um mtr melhor», com deteção de ECMP e análise de etiquetas MPLS |
| [asnmap](https://github.com/projectdiscovery/asnmap) | Go | 1145 | O sentido inverso: de ASN ou organização para CIDR. Agora precisa de uma chave de API da ProjectDiscovery |
| [asname](https://github.com/flyingllama87/asname) | Go | nova | LC-trie offline, de IP ou nome de anfitrião para ASN e nome do AS, `--rest` para o disponibilizar como serviço |
| [aslookup](https://github.com/nieldk/aslookup) | C | nova | Sem qualquer dependência de comandos externos — apenas libcurl e libcjson |

E a que já tens na tua máquina é a mais subestimada. O `whois` contra a Team Cymru devolve um registo completo, gratuito e para sempre, sem qualquer inscrição:

```sh
whois -h whois.cymru.com " -v 8.8.8.8"
# 15169 | 8.8.8.0/24 | US | arin | 2023-12-28 | GOOGLE - Google LLC, US
```

A Team Cymru também fala DNS (registos TXT) e tem um modo em massa. O que não te dá é geografia ao nível da cidade, e o código de país vem do registo do RIR e não do local onde o endereço é efetivamente usado — por vezes, a uma grande distância.

### O que falta a todas

Junta as quatro famílias e a mesma lacuna surge em cada uma delas.

Foram feitas para responder a uma pergunta de cada vez. Todas recebem uma entrada e devolvem um registo. Perguntar «qual é o aspeto do espaço IPv4 de França?» ou «em que país o mercado de encaminhamento está mais fragmentado?» não é uma consulta que alguma delas aceite — terias de pegar em alguns milhares de linhas de saída do whois e passá-las por uma folha de cálculo.

O que produzem é uma tabela ou JSON, nunca uma imagem. Isso decorre do modelo de dados e não de preguiça: uma consulta devolve um registo, e um registo não tem uma forma que valha a pena desenhar.

E os dados autoritativos estão guardados num sítio completamente diferente. A única fonte em massa, legível por máquina e autoritativa são os ficheiros de delegação dos RIR, e usá-los implica escreveres o teu próprio parser.

Há mais uma coisa sobre a qual convém ser honesto: vários sites já desenham grafos de topologia ao nível dos AS — Internet Health Report, BGPTrace, as-graph, bgpmap.net, APNIC REx, ISOC Pulse, CleanIP, SecViz e os projetos AS Core e AS Reach da própria CAIDA. Só o RIPEstat disponibiliza 86 widgets incorporáveis. Portanto, a lacuna não é ninguém desenhar isto.

A lacuna é que são todas aplicações interativas. Mudas um parâmetro e obténs uma página nova; nunca obténs um URL para a imagem que estás a ver. E o único produto que trata bem a forma da distribuição, o «Summarize IPs» do ipinfo, só funciona com a lista de endereços que tu próprio lá colas — não há uma versão para «qual é o aspeto da estrutura de endereços deste RIR».

E é exatamente isso que um URL de gráfico é. Muda `type=hbar` para `type=pie` e tens uma imagem diferente dos mesmos dados; muda a consulta e tens uma pergunta diferente. O parâmetro *é* a pergunta, e fica na barra de endereço.

### Um limite que convém conhecer

O Draw inclui treze tipos de gráfico: `pie bar hbar line area radar gauge scatter combo sankey qr archmap mindmap`. Não há entre eles nenhum grafo de nós e ligações com disposição por forças, o que exclui alojar por conta própria os diagramas de topologia de caminhos de AS. Esse trabalho fica com o bgpmap.net, cuja saída em Graphviz pode ser incorporada tal como está.

O `sankey` é o interessante, porque os dados de relações entre AS já têm exatamente essa forma. A CAIDA publica-os mensalmente como `provider|customer|-1` e `peer|peer|0` — um grafo orientado com uma divisão natural em três, que é o que um diagrama sankey desenha.

### Três fontes para guardar nos marcadores

| Fonte | Chave | O que obténs |
|---|---|---|
| [bgpmap.net](https://bgpmap.net/) | nenhuma, sem registo | `POST /api/v1/snapshots {"resource":"1.1.1.0/24"}` devolve os AS de origem, os upstreams, o estado RPKI e um SVG e um PNG Graphviz já prontos. Lotes de até 100 |
| [api.routeviews.org](https://api.routeviews.org/) | opcional | `/asn/{n}`, `/prefix/{cidr}` com os peers que reportam e os caminhos de AS, `/rib/collectors`, `/collector/` com coordenadas |
| [CAIDA AS Relationships](https://publicdata.caida.org/datasets/as-relationships/serial-1/) | nenhuma, transferência pública | Um ficheiro mensal de relações entre AS, de 1998-01 até hoje — a matéria-prima para um sankey |

## Se só queres um registo, usa estes

| Queres | Usa | Precisa de chave? |
|---|---|---|
| O registo de inscrição de um IP | o whois / RDAP de cada RIR | não |
| Onde está um IP, de quem é, o seu ASN | [ip.guide](https://ip.guide/) · [ipwho.is](https://ipwho.is/) · [ipinfo.io](https://ipinfo.io/) | não |
| O tamanho de um ASN e a sua posição no ranking | [CAIDA AS Rank](https://asrank.caida.org/) | não |
| Quem anuncia um prefixo e o respetivo estado RPKI | [RIPEstat](https://stat.ripe.net/) · [RouteViews](https://www.routeviews.org/) | não |
| Qual é o caminho de AS até um IP | [bgpmap.net](https://bgpmap.net/) · [BGPTrace](https://bgptrace.com/) | não |
| Como se interligam as redes e os IXP | [PeeringDB](https://www.peeringdb.com/) · [RADb](https://www.radb.net/) | não |

Esta página faz um trabalho diferente. Essas ferramentas dão-te um registo; esta dá-te uma distribuição.

## Como adicionar uma página

Todo o mecanismo deste site resume-se a uma coisa: transformar dados num URL com os parâmetros escritos por extenso.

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

Os parâmetros substituíveis são a razão de ser de tudo isto. Muda `product:nginx` para `org:yourcompany` e o mesmo modelo passa a ser uma imagem do teu próprio parque. Por isso, o que uma página aqui te dá não é um gráfico acabado, mas um modelo que podes desmontar e alterar.

A estrutura do repositório, as regras de nomenclatura, a forma como as rotas são geradas e o que a CI verifica estão em [CONTRIBUTING.md](https://github.com/x-cmd/asn/blob/main/CONTRIBUTING.md). As notas para agentes de IA estão em [SKILL.md](https://github.com/x-cmd/asn/blob/main/SKILL.md).

## De onde vêm os números

Tudo aqui é calculado a partir das exportações `delegated-*-latest` dos próprios RIR, os ficheiros autoritativos dos registos, e não de um mirror de terceiros. Os recortes por país usam a região da APNIC, porque a APNIC é o registo que publica linhas por país dentro da mesma exportação; a ARIN e o RIPE NCC publicam-nas em separado.

Há uma ressalva que se aplica a todas as tabelas deste site. Estas são contagens de atribuições, não de endereços. Um registo que distribuiu 100 774 blocos pode ter distribuído blocos maiores do que um que distribuiu menos. A página seguinte coloca os dois recursos dos RIR lado a lado, o que torna a distinção visível.

> CLI: `x ip cidr` · `x ip map` — ver [x-cmd.com/mod/ip](https://x-cmd.com/mod/ip) Dados: [ftp.ripe.net](https://ftp.ripe.net/pub/stats/ripencc/) · [ftp.apnic.net](https://ftp.apnic.net/stats/apnic/) · [ftp.arin.net](https://ftp.arin.net/pub/stats/arin/) · [ftp.lacnic.net](https://ftp.lacnic.net/pub/stats/lacnic/) · [ftp.afrinic.net](https://ftp.afrinic.net/pub/stats/afrinic/)

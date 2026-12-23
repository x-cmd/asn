# 주소, 자율 시스템, 그리고 이를 배분하는 다섯 레지스트리

## 두 종류의 번호, 서로 다른 질문에 대한 답

대부분의 사람은 인터넷을 1.1.1.1, 192.168.1.1, `2606:4700:4700::1111` 같은 주소의 더미로 생각합니다. 주소는 패킷을 어디로 전달해야 하는지를 나타냅니다. 블록 단위로 하위에 내려주는 계층적 식별자이며, 실제로 회선에 실려 다니는 것도 이 주소입니다.

하지만 라우팅은 주소만으로는 전혀 돌아가지 않습니다. 라우터의 테이블에는 "1.1.1.1로 가려면"이 아니라 "AS13335로 가려면 이 이웃을 거쳐라"라고 적혀 있습니다. 그 밑에는 두 번째 번호 체계인 **Autonomous System Number**가 있습니다. ASN은 자체 경로를 글로벌 BGP 시스템에 광고하는 네트워크, 대개는 하나의 조직을 식별합니다. 인터넷의 모든 IP prefix는 정확히 하나의 ASN에 속합니다.

이 구분을 알면 얼핏 이상해 보이는 많은 일이 설명됩니다. 주소 공간은 사고, 이전하고, 되팔 수 있습니다. 반면 ASN은 그럴 수 없습니다. 자원이 아니라 식별자이므로 등록한 주체에게 계속 남습니다. ASN 하나가 엄청난 수의 주소를 보유할 수도 있고, 어떤 주소가 속한 ASN이 수천 고객에게 재판매하는 ISP일 수도 있습니다. 같은 도시의 두 네트워크가 서로 다른 ASN에 속할 수 있고, 두 ASN이 모든 나라에 주소를 가질 수도 있습니다.

## 할당 체계

두 번호 모두 최종 사용자에게 곧바로 가지 않습니다.

```
IANA  ──►  Regional Internet Registry (RIR)  ──►  National IR (or LIR)  ──►  ISP  ──►  end customer
```

IANA는 주소 공간의 최상단을 쥐고 다섯 RIR에 위임하며, 실제로 자원을 보유하는 기관이 바로 이 RIR입니다. 대부분의 RIR은 다시 국가 또는 지역 레지스트리에 할당하고, 이들은 대형 ISP에, ISP는 고객에게 할당합니다. 이 사슬의 모든 고리가 위임이며, 모든 위임은 기록됩니다. 그래서 delegated 통계 파일이 존재하고, 이 페이지도 그 파일로 만들 수 있습니다.

## 다섯 레지스트리

| 레지스트리 | 지역 | IPv4 할당 | ASN |
|---|---|---|---|
| RIPE NCC | 유럽, 중동, 중앙아시아 | 100,774 | 40,114 |
| ARIN | 북미 | 81,326 | 33,123 |
| LACNIC | 라틴아메리카 및 카리브해 | 20,450 | 16,128 |
| APNIC | 아시아·태평양 | 58,336 | 13,981 |
| AFRINIC | 아프리카 | 5,558 | 2,821 |

*(할당 건수는 RIR delegated 통계 파일 기준, 2026-10-29 스냅샷)*

RIPE NCC는 두 자원 모두 가장 많이 배분했는데, 이는 유럽에 관한 사실이라기보다 인터넷이 어떻게 구축되고 이후 재편되었는지를 보여줍니다. IPv4 할당의 역사는 이전과 재위임이 좌우해 왔고, 그 결과 RIPE NCC가 각 자원의 가장 큰 몫을 갖게 되었습니다.

ARIN은 할당 건수로는 2위지만 ASN당 주소 공간으로는 1위입니다. 블록은 크고 사업자는 더 적습니다.

AFRINIC은 두 열 모두에서 가장 작은데, 바로 이것이 지역 레지스트리가 존재하는 이유 그 자체입니다. 인구가 10억 명을 훌쩍 넘는 대륙에 자율 시스템은 2,821개이고 주소 공간의 몫도 작으니, 인터넷 control plane에서 차지하는 조각이 얇습니다. 지역 레지스트리는 할당이 바다 건너에서 이루어지지 않아도 되도록 존재합니다.

## IPv6가 셈법을 바꾸는 이유

IPv4에는 약 43억 개의 주소가 있습니다. IPv6에는 약 3.4 × 10³⁸개가 있는데, 너무 큰 수라서 희소성을 따지던 기존 사고방식이 아예 통하지 않습니다. IPv6에 관한 흥미로운 질문은 "충분한가"에서 "왜 이렇게 조금밖에 안 쓰이는가"로 바뀌었습니다. 이는 할당 문제가 아니라 배포와 라우팅의 문제입니다.

이 페이지는 IPv4만 다룹니다. 할당 압박이 눈에 보이는 곳이 IPv4이기 때문입니다.

## 이미 이 일을 하는 도구들

"이 IP의 주인은 누구인가"나 "이 ASN은 누구인가"를 묻는 일은 쉽습니다. 여기에 답하는 서비스는 네 부류가 있으며, 각각 답하는 질문이 꽤 다릅니다. 어느 것을 꺼내 들어야 하는지 알면 시간이 많이 절약되므로 정리합니다.

### 레지스트리 자체

다섯 RIR은 직접 할당을 수행한 주체이므로 권위 있는 원본입니다. 각 RIR은 whois 서버, RDAP endpoint, 그리고 위임한 모든 것을 담은 기계 판독 가능한 덤프를 공개합니다.

- [RIPE whois](https://www.ripe.net/manage-ips-and-asns/db/)와 [rdap.db.ripe.net](https://rdap.db.ripe.net/) — 유럽, 중동, 중앙아시아 할당
- [ARIN RDAP](https://rdap.arin.net/registry/ip/8.8.8.8)와 `whois.arin.net/rest/net/…` — 북미
- [APNIC whois](https://wq.apnic.net/) — 아시아·태평양. 파라미터는 `?ip=`가 아니라 `?searchtext=`라는 점에 유의하십시오
- LACNIC과 AFRINIC도 같은 형태입니다

Whois는 이 중 가장 오래되었고 여전히 가장 유용합니다. telnet 방식의 포트와 질의 문법이 있고, 출력은 사람이 읽도록 되어 있습니다. RDAP는 그 후속으로, 같은 정보를 HTTP를 통해 JSON으로 제공하며 IANA가 요구하는 표준입니다.

세 번째 선택지는 거의 아무도 쓰지 않지만 이 페이지에는 가장 흥미로운 것, 즉 각 RIR이 공개하는 `delegated-*-latest` 파일입니다. 기계 판독이 가능하고, 완전하며, 매일 갱신되고, key도 rate limit도 없습니다. RIPE 파일은 18 MB, ARIN은 13 MB, APNIC은 9 MB입니다.

### 라우팅 수집 서비스

이들은 다른 질문, 곧 지금 실제로 무엇이 누구에 의해 광고되고 있는가에 답합니다.

| 서비스 | 제공 내용 | Key | 비고 |
|---|---|---|---|
| [RIPEstat](https://stat.ripe.net/) | 60개 이상의 데이터셋: 라우팅 테이블 크기, 광고 중인 prefix, ASN 개요, 이웃과 그 이력, RPKI 검증, CAIDA 관계, 주소 이전 | 불필요 | 무료이며, RIPE의 표현으로는 "no limit on the amount of requests"(요청 수 제한 없음)입니다. IP당 동시 연결 8개 |
| [CAIDA AS Rank](https://asrank.caida.org/) | 트래픽 기준 AS 순위, provider/peer/customer로 나눈 cone 크기, AS 관계 그래프 | 불필요 | GraphQL v2, AS 122,962개 |
| [RouteViews](https://www.routeviews.org/) | 글로벌 라우팅 테이블 스냅샷과 2001년까지 거슬러 올라가는 원시 MRT 덤프 | 불필요 | JSON API. 게스트 접근은 1 req/s, key가 있으면 10 req/s |
| [PeeringDB](https://www.peeringdb.com/api/net) | 어떤 네트워크가 있고 어디서 상호 접속하는지. 네트워크 35,779개, IXP 1,332개 | 읽기는 불필요 | 익명 분당 20회 |
| [RADb](https://www.radb.net/) | IRR 객체 데이터베이스. RPKI ROA도 미러링됨 | whois는 불필요 | 43번 포트의 whois는 무료이며 익명 사용 가능. REST 검색 API는 연 $595 구독 |
| [bgp.tools](https://bgp.tools/) | 웹에서 가장 뛰어난 ASN 페이지: prefix, upstream, peer, RPKI, IRR | 대화형 페이지에 필요 | 아래 참조 |
| [bgp.he.net](https://bgp.he.net/) | Hurricane Electric의 도구 모음. 인터넷 통계 보고서 11종 포함 | 불필요 | 아래 참조 |

이 중 두 곳은 짚어 둘 필요가 있습니다.

**bgp.tools는 대화형 페이지에 로그인 장벽이 있습니다.** `/as/`, `/prefix/`, `/api/query.js`는 모두 `/login?must-login`으로 리디렉션됩니다. 데이터 endpoint 세 곳은 여전히 인증 없이 응답합니다. `bgp.tools/table.jsonl`(23.5 MB, 451,159행), `bgp.tools/asns.csv`(4.5 MB), 그리고 IPv4 공간 전체의 대화형 지도인 `map.bgp.tools/`입니다. 이곳의 robots.txt는 ClaudeBot, GPTBot, OAI-SearchBot 등을 전면 차단하므로, 이 사이트는 대화형 계층과 API를 건드리지 않습니다.

**bgp.he.net은 차트가 훌륭합니다.** 차트 6종에 서버에서 렌더링하는 AS-path 그래프까지 있습니다. 하지만 공식 API도, 일괄 내보내기도, 명확한 데이터 라이선스도 없습니다. 제3자들은 이미 상업적으로 스크레이핑하고 있습니다. BGP 데이터가 필요하면 대신 RIPEstat, RADb, RouteViews를 사용하십시오.

이 부류에서 알아둘 만한 곳이 하나 더 있습니다. [iptoasn.com](https://iptoasn.com/)은 IP-to-ASN 전체 매핑을 매시간 갱신하는 다운로드 파일로 공개합니다. 공개 API는 2020년에 종료되었지만 파일은 여전히 제공되며 여전히 무료입니다.

### 상용 IP 데이터 API

"이 IP는 어디에 있고 누구의 것인가"를 알아내는 가장 빠른 길입니다.

| 서비스 | Key | 무료 티어 | 반환 항목 |
|---|---|---|---|
| [ip.guide](https://ip.guide/) | 불필요 | 공개된 제한 없음 | 국가, 도시, ASN, 조직, 좌표 — 전체 항목 |
| [ipwho.is](https://ipwho.is/8.8.8.8) | 불필요 | 클라이언트 IP당 하루 1,000회 | 국가, 도시, ASN, ISP, 좌표, 시간대, 통화 |
| [ip-api.com](http://ip-api.com/json/8.8.8.8) | 불필요 | IP당 분당 45회 | 국가, 지역, 도시, ISP, AS, AS 이름, 지연 시간. HTTP 전용, 비상업적 용도만 허용 |
| [ipinfo.io](https://ipinfo.io/8.8.8.8/json) | Lite는 무료 token | Lite는 무제한. key 없이 쓰는 구 endpoint는 월 5만 회이며 반환 정보가 더 적음 | ASN, 조직, 위치, 우편번호, 시간대, 회사 |
| [ipdata.co](https://ipdata.co/) | `ipdata.free`는 key 없이 동작 | 도시 조회 하루 1,000회, 국가와 ASN은 무제한 | ASN, 조직, 도시 |
| [ipapi.co](https://ipapi.co/) | 이메일 등록 | 월 30,000회, 단 하루 1,000회 이하 | ASN과 조직 |

반환하는 필드가 거의 똑같은데, 밑에서 모두 같은 GeoIP 데이터베이스를 읽기 때문입니다.

### 명령줄

대표 구현체는 [github.com/nitefood/asn](https://github.com/nitefood/asn)입니다. 스타 1,944개의 Bash 스크립트로, MIT 라이선스이고, 2026년 10월에도 업데이트되고 있으며, Alpine, Debian, Homebrew, Nix, AUR, FreeBSD용 패키지가 있습니다. 여기 나온 어떤 것보다 많은 일을 합니다. AS 번호, prefix, ISP, 국가, upstream 체인, 모든 hop의 RPKI 검증까지 지원하며, 명령줄 옵션 16개와 데이터 소스 18개를 갖추고 있습니다.

그 대가는 시스템 패키지 8개입니다: `curl whois bind9-host mtr-tiny jq ipcalc grepcidr nmap ncat aha`.

그 밖에 살펴볼 만한 도구입니다.

| 도구 | 언어 | 스타 | 기능 |
|---|---|---|---|
| [nexttrace](https://github.com/nxtrace/NTrace-core) | Go | 8,254 | 이 분야에서 스타가 가장 많은 도구. 모든 hop의 ASN과 위치를 보여주는 traceroute. `--from<country>`로 Globalping을 통해 probe 선택 |
| [ttl](https://github.com/lance0/ttl) | Rust | 1,489 | "더 나은 mtr". ECMP 탐지와 MPLS 레이블 파싱 지원 |
| [asnmap](https://github.com/projectdiscovery/asnmap) | Go | 1,145 | 반대 방향: ASN 또는 조직에서 CIDR로. 이제 ProjectDiscovery API key 필요 |
| [asname](https://github.com/flyingllama87/asname) | Go | 신규 | 오프라인 LC-trie. IP 또는 호스트명에서 ASN과 AS 이름 조회. `--rest`로 서비스 제공 |
| [aslookup](https://github.com/nieldk/aslookup) | C | 신규 | 외부 명령 의존성이 전혀 없음 — libcurl과 libcjson만 사용 |

그리고 이미 여러분의 컴퓨터에 있는 도구가 가장 과소평가되어 있습니다. Team Cymru를 대상으로 `whois`를 실행하면 등록 없이, 무료로, 언제까지나 전체 레코드를 받을 수 있습니다.

```sh
whois -h whois.cymru.com " -v 8.8.8.8"
# 15169 | 8.8.8.0/24 | US | arin | 2023-12-28 | GOOGLE - Google LLC, US
```

Team Cymru는 DNS(TXT 레코드)와 bulk 모드도 지원합니다. 다만 도시 수준의 지리 정보는 제공하지 않으며, 국가 코드는 주소가 실제 사용되는 곳이 아니라 레지스트리 레코드에서 가져옵니다. 둘은 때때로 한참 떨어져 있습니다.

### 모두에게 빠져 있는 것

네 부류를 한데 놓고 보면 각각에서 똑같은 빈틈이 드러납니다.

한 번에 질문 하나에 답하도록 만들어져 있습니다. 하나같이 입력 하나를 받아 레코드 하나를 반환합니다. "프랑스의 IPv4 공간은 어떤 모습인가"나 "어느 나라의 라우팅 시장이 가장 파편화되어 있는가"는 어느 곳도 받아주지 않는 질의입니다. whois 출력 수천 줄을 가져다 스프레드시트에 밀어 넣어야 합니다.

출력은 표나 JSON이지 그림인 적이 없습니다. 게을러서가 아니라 데이터 모델 때문입니다. 질의는 레코드를 반환하고, 레코드에는 그릴 만한 형태가 없습니다.

그리고 권위 있는 데이터는 전혀 다른 곳에 있습니다. 일괄 처리가 가능하고 기계 판독이 되며 권위까지 있는 유일한 원본은 RIR delegated 파일인데, 이를 쓰려면 파서를 직접 작성해야 합니다.

솔직히 밝혀야 할 것이 하나 더 있습니다. AS 수준 토폴로지 그래프를 그려 주는 사이트는 이미 여럿 있습니다. Internet Health Report, BGPTrace, as-graph, bgpmap.net, APNIC REx, ISOC Pulse, CleanIP, SecViz, 그리고 CAIDA의 AS Core와 AS Reach 프로젝트가 그것입니다. RIPEstat만 해도 임베드 가능한 위젯을 86개 제공합니다. 그러니 아무도 이런 것을 그리지 않는다는 게 빈틈은 아닙니다.

빈틈은 그것들이 모두 대화형 애플리케이션이라는 점입니다. 파라미터를 바꾸면 새 페이지가 뜰 뿐, 지금 보고 있는 그림의 URL은 끝내 얻을 수 없습니다. 게다가 분포의 형태를 제대로 다루는 유일한 제품인 ipinfo의 "Summarize IPs"는 직접 붙여 넣은 주소 목록에만 동작합니다. "이 RIR의 주소 구조는 어떤 모습인가"를 보여주는 버전은 없습니다.

차트 URL이 바로 그것입니다. `type=hbar`를 `type=pie`로 바꾸면 같은 데이터의 다른 그림이 나오고, 질의를 바꾸면 다른 질문이 됩니다. 파라미터가 *곧* 질문이며, 그 질문은 주소창에 그대로 남습니다.

### 알아둘 만한 한계 하나

Draw는 13가지 차트 유형을 제공합니다: `pie bar hbar line area radar gauge scatter combo sankey qr archmap mindmap`. force-directed 노드-링크 그래프는 없으므로 AS-path 토폴로지 다이어그램을 자체 호스팅하는 것은 불가능합니다. 그 작업은 Graphviz 출력을 그대로 임베드할 수 있는 bgpmap.net의 몫으로 남습니다.

흥미로운 것은 `sankey`입니다. AS 관계 데이터가 이미 정확히 그 형태이기 때문입니다. CAIDA는 이를 `provider|customer|-1`과 `peer|peer|0` 형식으로 매월 공개합니다. 자연스럽게 세 갈래로 나뉘는 방향 그래프이며, sankey가 그리는 것이 바로 이것입니다.

### 북마크해 둘 만한 소스 세 곳

| 소스 | Key | 얻을 수 있는 것 |
|---|---|---|
| [bgpmap.net](https://bgpmap.net/) | 불필요, 등록 없음 | `POST /api/v1/snapshots {"resource":"1.1.1.0/24"}`는 origin AS, upstream, RPKI 상태, 그리고 바로 쓸 수 있는 Graphviz SVG와 PNG를 반환. 일괄 요청은 최대 100개 |
| [api.routeviews.org](https://api.routeviews.org/) | 선택 사항 | `/asn/{n}`, 보고 peer와 AS path를 포함한 `/prefix/{cidr}`, `/rib/collectors`, 좌표를 포함한 `/collector/` |
| [CAIDA AS Relationships](https://publicdata.caida.org/datasets/as-relationships/serial-1/) | 불필요, 공개 다운로드 | 1998-01부터 현재까지의 AS 관계를 담은 월간 파일 — sankey의 원재료 |

## 레코드 하나만 필요하다면

| 알고 싶은 것 | 사용할 곳 | Key 필요 여부 |
|---|---|---|
| IP의 등록 레코드 | 각 RIR의 whois / RDAP | 아니요 |
| IP의 위치, 소유자, ASN | [ip.guide](https://ip.guide/) · [ipwho.is](https://ipwho.is/) · [ipinfo.io](https://ipinfo.io/) | 아니요 |
| ASN의 규모와 순위 | [CAIDA AS Rank](https://asrank.caida.org/) | 아니요 |
| prefix를 광고하는 주체와 RPKI 상태 | [RIPEstat](https://stat.ripe.net/) · [RouteViews](https://www.routeviews.org/) | 아니요 |
| IP까지의 AS path 모습 | [bgpmap.net](https://bgpmap.net/) · [BGPTrace](https://bgptrace.com/) | 아니요 |
| 네트워크와 IXP의 상호 접속 방식 | [PeeringDB](https://www.peeringdb.com/) · [RADb](https://www.radb.net/) | 아니요 |

이 페이지가 하는 일은 다릅니다. 위의 도구들은 레코드 하나를 주지만, 여기서는 분포를 보여줍니다.

## 페이지를 추가하는 방법

이 사이트의 작동 원리는 단 하나입니다. 데이터를 파라미터가 드러나게 적힌 URL로 바꾸는 것입니다.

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

핵심은 바꿔 끼울 수 있는 파라미터입니다. `product:nginx`를 `org:yourcompany`로 바꾸면 같은 템플릿이 여러분 자산의 그림이 됩니다. 따라서 이곳의 페이지가 주는 것은 완성된 차트가 아니라 뜯어보고 고칠 수 있는 템플릿입니다.

저장소 구조, 명명 규칙, 라우트 생성 방식, CI 검사 항목은 [CONTRIBUTING.md](https://github.com/x-cmd/asn/blob/main/CONTRIBUTING.md)에 있습니다. AI 에이전트를 위한 안내는 [SKILL.md](https://github.com/x-cmd/asn/blob/main/SKILL.md)에 있습니다.

## 수치의 출처

여기의 모든 수치는 제3자 미러가 아니라 권위 있는 레지스트리 파일, 즉 RIR이 직접 내보내는 `delegated-*-latest`에서 계산했습니다. 국가별 분류에는 APNIC 지역을 사용합니다. APNIC은 국가별 행을 같은 export 안에 함께 공개하는 레지스트리이기 때문입니다. ARIN과 RIPE NCC는 이를 별도로 공개합니다.

이 사이트의 모든 표에는 한 가지 주의점이 있습니다. 이 수치는 주소 수가 아니라 할당 건수입니다. 100,774개 블록을 배분한 레지스트리가 더 적게 배분한 레지스트리보다 더 큰 블록을 나눠 주었을 수도 있습니다. 다음 페이지에서는 두 RIR 자원을 나란히 놓아 이 차이가 드러나도록 합니다.

> CLI: `x ip cidr` · `x ip map` — [x-cmd.com/mod/ip](https://x-cmd.com/mod/ip) 참조. 데이터: [ftp.ripe.net](https://ftp.ripe.net/pub/stats/ripencc/) · [ftp.apnic.net](https://ftp.apnic.net/stats/apnic/) · [ftp.arin.net](https://ftp.arin.net/pub/stats/arin/) · [ftp.lacnic.net](https://ftp.lacnic.net/pub/stats/lacnic/) · [ftp.afrinic.net](https://ftp.afrinic.net/pub/stats/afrinic/)

# 누가 무엇을 나눠 주며, 그 분포가 뜻하는 것

**RIR별 IPv4 할당**, 각 레지스트리가 위임한 IPv4 블록 수입니다.

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks" width="780" alt="who-hands-out-what-and-what-"></a>

**RIR별 할당 ASN**, 각 레지스트리가 내준 자율 시스템의 수입니다.

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs" width="780" alt="who-hands-out-what-and-what-"></a>

둘을 나란히 놓고 보면 모양이 같지 않습니다.

RIPE NCC는 두 항목 모두에서 가장 많이 할당했습니다. ASN 40,114개와 IPv4 블록 100,774개입니다. 이곳은 세계에서 라우팅 환경이 가장 조밀한 지역으로, 대형 ISP나 기업 네트워크는 대개 자체 ASN을 받습니다. 유럽, 중동, 중앙아시아에는 중간 규모 네트워크가 가득하고, 초기 상용 인터넷과 국영 통신사들이 성장한 곳도 바로 여기입니다.

ARIN은 ASN을 RIPE보다 적게 할당해 40,114개 대 33,123개이지만, IPv4 블록 수는 거의 비슷합니다. 북미의 모델은 다르게 생겼습니다. 소수의 초대형 네트워크, 즉 tier-1 transit 사업자와 하이퍼스케일 클라우드가 각자 막대한 주소 공간을 보유하고, 긴 꼬리를 이루는 나머지는 이들에게서 빌려 씁니다.

LACNIC은 ASN이 APNIC보다 많아 16,128개 대 13,981개이지만, IPv4 블록은 APNIC의 3분의 1만 보유합니다. 라틴아메리카는 비교적 작은 주소 풀 위에서 라우팅이 잘게 나뉘어 있는데, 주소 공급이 제한된 경쟁적 ISP 시장이 바로 이런 모습입니다.

AFRINIC은 블록 5,558개, 자율 시스템 2,821개로 가장 작습니다. 인구가 10억 명을 훌쩍 넘는 대륙치고는 빈약하며, 지역 레지스트리가 도대체 왜 존재하는지를 가장 분명하게 보여 주는 근거입니다. 2005년 AFRINIC이 생기기 전까지 아프리카의 네트워크들은 수천 킬로미터 떨어진 ARIN에서, 북미 기관에 맞춰 설계된 절차를 거쳐 주소 공간을 받았습니다.

## 더 많은 것을 드러내는 숫자는 ASN 수입니다

할당 건수는 대리 지표입니다. 더 흥미로운 이야기는 자율 시스템이 몇 개나 존재하는가에 있습니다. ASN은 장부상의 항목이 아니라 라우팅에 관한 결정이기 때문입니다.

ASN은 네트워크가 자체 경로를 광고하려 할 때 발급됩니다. 한 지역에 ASN이 많다는 것은 독립적으로 라우팅하는 네트워크가 많다는 뜻이고, 이는 라우팅 다양성이 크고 트래픽이 예상 밖의 경로를 탈 지점도 많다는 뜻입니다. ASN은 적고 블록은 큰 지역은 토폴로지가 더 평평합니다. 효율적이지만 취약합니다. upstream 한 곳의 문제가 주소 공간의 큰 비중에 영향을 주기 때문입니다.

둘 사이의 비율은 파편화를 가늠하는 꽤 괜찮은 척도입니다. RIPE NCC는 블록당 ASN이 약 0.4개, LACNIC은 약 0.8개, AFRINIC은 약 0.5개입니다. 단순 건수만 보면 이 지역들이 얼마나 다르게 구성되어 있는지가 과소평가됩니다.

## 2차 시장은 여기에 보이지 않습니다

IPv4 할당에 관한 가장 큰 사실 중 하나는 위의 건수에 드러나지 않습니다. 주소 공간은 이동합니다. 대략 2015년부터 2022년까지 IPv4 블록 이전 시장은 일부 추산에 따르면 연간 수십억 달러 규모였고, 큰 블록들이 RIR 사이에서 주인을 바꿨는데, 대개 남는 지역에서 수요가 있는 지역으로 옮겨 갔습니다.

delegated 파일은 현재 보유 현황을 보여 주므로 이러한 이전의 결과는 기록하지만 흐름은 기록하지 않습니다. 어떤 할당 차트를 읽든, 이 숫자가 역사적으로 물려받은 유산이 아니라 시장의 한 순간을 찍은 스냅숏이라는 점을 기억해 둘 만합니다. ARIN이 IPv4에서 우위를 차지하는 것은 1990년에 북미가 더 많이 할당받았기 때문이 아닙니다. 블록이 이동한 것도 한 가지 이유입니다.

## 주의 사항

이 수치는 주소 수가 아니라 할당 건수이며, 블록 100,774개를 발급한 레지스트리가 58,336개를 발급한 레지스트리보다 더 큰 블록들을 발급했을 수도 있습니다. 주소 공간을 직접 비교하려면 `value` 열의 합계가 필요합니다. 그마저도 라우팅되는 공간이 아니라 위임된 공간을 측정한 것인데, 위임된 IPv4의 상당 부분은 BGP에 광고된 적이 없기 때문입니다.

ASN은 네트워크와 같지 않습니다. 한 조직이 여러 개를 보유할 수 있어 여러 리전에서 운영하는 클라우드 사업자는 수십 개를 갖기도 하며, 고객에게 할당하는 LIR처럼 ASN 하나가 여러 조직을 아우를 수도 있습니다.

건수는 변합니다. 위임은 매일 일어납니다.

> 재현 방법: `curl -s https://ftp.ripe.net/pub/stats/ripencc/delegated-ripencc-latest`를 실행한 다음 `*|ipv4|*|<n>|summary` 및 `*|asn|*|<n>|summary` 행을 추출합니다.

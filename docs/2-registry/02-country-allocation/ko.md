# 국가별 주소 공간과 자율 시스템

## 한 국가의 주소 공간이 실제로 의미하는 것

이 표현은 모호하므로 정확히 짚고 넘어갈 필요가 있습니다. 주소 공간은 RIR에서 국가 레지스트리, ISP, 고객으로 이어지는 체계를 따라 내려가며 할당됩니다. delegated 파일에 기록되는 것은 레지스트리에서 그 바로 아래 보유자로 이어지는 연결이며, APNIC의 export에서는 여기에 국가 코드가 붙습니다. 이 코드는 주소가 사용되는 곳이 아니라 레지스트리 고객의 국가를 나타냅니다.

따라서 한 국가의 수치는 해당 지역의 레지스트리가 그 국가에 등록된 조직에 위임한 주소 공간입니다. 이는 할당 서류가 어디에 있는지에 관한 사실일 뿐, 장비가 어디에 있는지에 관해서는 느슨하게만 말해 줍니다.

ASN은 더욱 그렇습니다. ASN은 조직에 속하며, 그 조직은 전 세계 어디에서든 announce할 수 있기 때문입니다.

## 국가별 IPv4 주소 공간 (APNIC 지역)

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses" width="780" alt="address-space-and-autonomous"></a>

## 국가별 ASN 수 (APNIC 지역)

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs" width="780" alt="address-space-and-autonomous"></a>

## 두 가지 형태

두 차트는 같은 국가들을 IPv4 주소 공간 기준으로 정렬해 같은 순서로 나열합니다. 이는 의도한 것이며, 두 차트를 함께 보여 주는 이유이기도 합니다. 한 차트에서는 상위권인데 다른 차트에서는 한참 아래에 있는 국가가 있다면 거기에는 무언가 시사하는 바가 있습니다. 두 차트를 짝지어 읽어 보십시오.

중국은 이 지역 IPv4 공간의 절반 이상을 보유하고 있습니다. 이번 집계의 약 350M 가운데 214.7M개이지만 ASN은 6,397개에 불과합니다. 매우 큰 주소 풀을 상대적으로 적은 수의 라우팅 사업자가 보유하고 있는 것입니다. 대규모 할당이 집중되어 있는 이 모습은 소수의 대형 통신사와 클라우드가 공간을 쥐고 나머지는 모두 이들에게서 빌려 쓰는 시장의 형태입니다.

인도는 정반대입니다. 주소 26.3M개에 ASN이 6,253개로, ASN 수는 중국에 육박합니다. 주소 공간으로는 4위, 자율 시스템 수로는 2위입니다. 자율 시스템은 많고 각각이 가진 주소는 적습니다. 수천 개의 지역 사업자가 저마다 크지 않은 블록을 보유하고 자체 라우팅을 운영하는 파편화된 ISP 시장입니다.

인도네시아는 같은 점을 더 선명하게 보여 줍니다. 주소 13.0M개에 ASN이 4,027개로, 주소 공간으로는 8위, 자율 시스템 수로는 3위입니다.

방글라데시는 극단적인 사례입니다. 주소 1.5M개에 ASN이 2,022개입니다. 주소 공간으로는 16위이지만, ASN 수로는 일본, 한국, 대만을 모두 합친 것보다 앞섭니다. 나눠 가질 주소 공간이 매우 적은, 신생의 경쟁적인 ISP 시장입니다.

같은 축의 반대쪽 끝에는 ASN 1,267개의 일본, 419개의 대만, 1,149개의 한국이 있습니다. 각각 수천만 개의 주소를 불과 수백에서 천여 개의 자율 시스템이 보유하고 있습니다. 소수의 대형 통신사가 주소 공간을 보유하고 직접 라우팅하는, 이 지역에서 파편화가 가장 덜한 라우팅 시장들입니다.

## 흥미로운 것은 비율입니다

두 차트를 합쳐 보면 세 번째 수치가 나옵니다. 바로 주소 100만 개당 ASN 수입니다. 이는 한 국가의 라우팅 시장이 얼마나 파편화되어 있는지, 따라서 인터넷의 컨트롤 플레인이 그곳에 얼마나 자리 잡고 있는지를 대략적으로 보여 주는 척도입니다.

- 중국: 주소 100만 개당 ASN 약 30개
- 인도: 약 238개
- 일본: 약 23개
- 방글라데시: 약 1,367개로, 이 지역에서 가장 파편화됨

주소당으로 따지면 인도의 라우팅 시장은 중국보다 약 8배 더 파편화되어 있습니다. 그 영향은 실질적입니다. 독립 사업자가 많으면 경로가 다양해져 복원력에 도움이 되지만, 라우팅 실수로 트래픽이 블랙홀에 빠질 수 있는 지점도 늘어나고, 계속 패치해야 하는 독립 운영 인프라의 범위도 훨씬 넓어집니다.

## ASN에 "어디"를 묻는 것이 잘못된 질문인 이유

ASN은 조직에 속하고 조직은 전 세계에서 활동하므로, 위의 국가별 수치는 사업자의 네트워크가 어디에 있는지가 아니라 사업자가 어디에 등록되어 있는지를 나타냅니다. 한 국가에 등록된 클라우드 사업자가 모든 대륙에서 prefix를 originate할 수도 있습니다.

따라서 ASN 차트를 정직하게 활용하는 방법은 구조를 보는 것입니다. 즉, 한 국가의 주소 공간이 몇 개의 독립 네트워크에 속해 있는지, 그래서 그 주소 공간에 대해 라우팅 결정을 내릴 수 있는 위치의 조직이 몇 개인지를 보는 것입니다. 이는 거버넌스의 문제이며, 던져 볼 만한 질문입니다.

## 유의 사항

이번 집계는 아시아·태평양 레지스트리를 대상으로 합니다. APNIC이 같은 delegated export 안에 국가별 행을 게시하는 곳이기 때문입니다. ARIN과 RIPE NCC는 이를 별도로 게시하며, 국가 커버리지도 다릅니다.

IPv6는 빠져 있습니다. 같은 export의 IPv6 행은 요약만 제공하기 때문입니다. 위임되었다고 해서 라우팅되는 것은 아니며, 할당된 IPv4 가운데 상당 부분은 BGP에 한 번도 announce되지 않습니다. 여기의 모든 내용은 2026-10-29 시점의 스냅샷입니다.

> 재현 방법: `curl -s https://ftp.apnic.net/stats/apnic/delegated-apnic-latest`를 실행한 다음, 모든 `<cc>|ipv4|<start>|<count>|...` 행의 `value` 열을 합산하고, `<cc>|asn|...` 행도 같은 방식으로 합산합니다.

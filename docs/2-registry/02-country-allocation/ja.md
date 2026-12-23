# 国別に見るアドレス空間と自律システム

## 国のアドレス空間が実際に意味するもの

この言い方は曖昧なので、正確に押さえておく価値があります。アドレス空間は、RIR から国別レジストリ、ISP、顧客へと、連鎖をたどって割り振られます。delegated ファイルが記録しているのはレジストリから一段下の保有者へのつながりで、APNIC のエクスポートではそこに国コードが付いています。これはレジストリの顧客の国であって、アドレスが使われている国ではありません。

したがって、ある国の数値は、地域レジストリがその国で登録された組織に割り振ったアドレス空間です。これは割り振りの書類がどこにあるかを示す事実であり、機器がどこにあるかについては大まかな手がかりにすぎません。

ASN にも同じことが、より強く当てはまります。ASN は組織に属し、その組織は世界のどこからでも経路を広告できるからです。

## 国別の IPv4 アドレス空間（APNIC 地域）

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=214719744%2C57649152%2C54393088%2C26313216%2C21224704%2C19878912%2C19008000%2C12987136%2C12063744%2C6200576%2C4043264%2C3815424%2C3424512%2C3337728%2C2222848%2C1478656&title=IPv4%20address%20space%20by%20country%20%28APNIC%20region%29&unit=addresses" width="780" alt="address-space-and-autonomous"></a>

## 国別の ASN 数（APNIC 地域）

```text
https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=China%2CSouth%20Korea%2CJapan%2CIndia%2CSingapore%2CAustralia%2CTaiwan%2CIndonesia%2CVietnam%2CHong%20Kong%2CThailand%2CPakladesh%2CPhilippines%2CMalaysia%2CNew%20Zealand%2CBangladesh&values=6397%2C1149%2C1267%2C6253%2C682%2C2956%2C419%2C4027%2C1049%2C1180%2C604%2C470%2C656%2C390%2C694%2C2022&title=Autonomous%20systems%20per%20country%20%28APNIC%20region%29&unit=ASNs" width="780" alt="address-space-and-autonomous"></a>

## 二つの形

どちらのグラフも、同じ国を同じ順序で、IPv4 アドレス空間の大きい順に並べています。これは意図的なもので、二つを並べて示す狙いもそこにあります。一方のグラフでは上位近くにいるのに、他方ではずっと下にいる国があれば、それは何かを物語っています。二つは対にして読んでください。

中国は地域の IPv4 空間の半分以上を保有しており、この集計では約3億5,000万アドレスのうち2億1,470万アドレスを占めますが、ASN は6,397しかありません。非常に大きなアドレスプールを、比較的少数のルーティング事業者が握っています。大口の割り振りが集中している状態であり、少数の大手通信事業者とクラウドが空間を保有し、ほかは皆そこから借りるという市場の形です。

インドはその鏡像です。ASN は6,253と中国に迫る数ですが、アドレスは2,630万です。アドレス空間では4位、自律システム数では2位です。自律システムは多く、それぞれのアドレスは少ない。つまり、何千もの地域事業者が、それぞれ控えめなブロックと独自のルーティングを持つ、細分化された ISP 市場です。

インドネシアは同じことをさらに鮮明に示しています。1,300万アドレスに対して ASN は4,027で、アドレス空間では8位、自律システム数では3位です。

バングラデシュは極端な例です。150万アドレスに対して ASN は2,022。アドレス空間では16位でありながら、ASN 数では日本、韓国、台湾の合計を上回ります。歴史が浅く競争の激しい ISP 市場ですが、行き渡らせるアドレス空間はごくわずかです。

同じ軸の反対の端にいるのが、ASN 1,267の日本、419の台湾、1,149の韓国です。いずれも数千万のアドレスを、わずか数百から千程度の自律システムで保有しています。少数の大手通信事業者が空間を保有して自らルーティングしている、地域で最も細分化されていないルーティング市場です。

## 面白いのは比率

二つのグラフを重ねると、第三の数字が浮かび上がります。100万アドレスあたりの ASN 数です。これは国のルーティング市場がどれほど細分化されているか、ひいてはインターネットのコントロールプレーンがどれだけそこにあるかを測る大まかな指標になります。

- 中国：100万アドレスあたり ASN 約30
- インド：約238
- 日本：約23
- バングラデシュ：約1,367で、地域で最も細分化されています

インドのルーティング市場は、アドレスあたりで見ると中国の約8倍細分化されています。その影響は現実的なものです。独立した事業者が多いほど経路は多様になり、耐障害性には有利ですが、ルーティングのミスでトラフィックがブラックホール化しうる場所も増え、パッチを適用し続けなければならない、個別に運用されるインフラの範囲もはるかに広くなります。

## ASN に「どこ」を問うのが的外れな理由

ASN は組織に属し、組織はグローバルに活動します。そのため、上記の国別の数は事業者がどこで登録されているかを示すもので、そのネットワークがどこにあるかを示すものではありません。ある国で登録されたクラウド事業者が、あらゆる大陸向けのプレフィックスを広告していることもあります。

そのため、ASN のグラフの誠実な使い方は構造を見ることです。ある国のアドレス空間がいくつの独立したネットワークに属しているか、したがって、そのアドレス空間についてルーティングの判断を下せる立場の組織がいくつあるか、ということです。これはガバナンスの問いであり、問う価値があります。

## 注意点

この集計はアジア太平洋地域のレジストリを対象としています。同じ delegated エクスポート内で国別の行を公開しているのが APNIC だからです。ARIN と RIPE NCC は別々に公開しており、対象とする国の範囲も異なります。

IPv6 は含まれていません。同じエクスポートの IPv6 の行はサマリーのみだからです。割り振られていることと経路が流れていることは同じではなく、割り振られた IPv4 のかなりの部分は BGP で一度も広告されていません。ここに示した内容はすべて、2026-10-29 時点のスナップショットです。

> 再現方法：`curl -s https://ftp.apnic.net/stats/apnic/delegated-apnic-latest` を実行し、すべての `<cc>|ipv4|<start>|<count>|...` 行の `value` 列を合計します。`<cc>|asn|...` 行も同様です。

# 誰が何を配っているのか、その形が意味するもの

**RIR 別の IPv4 割り当て**、各レジストリが委任した IPv4 ブロックの数です。

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CAPNIC%2CLACNIC%2CAFRINIC&values=100774%2C81326%2C58336%2C20450%2C5558&title=IPv4%20allocations%20by%20RIR&unit=blocks" width="780" alt="who-hands-out-what-and-what-"></a>

**RIR 別の ASN 割り当て**、各レジストリが払い出した自律システムの数です。

```text
https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs"><img src="https://x-cmd.com/draw?type=hbar&labels=RIPE%20NCC%2CARIN%2CLACNIC%2CAPNIC%2CAFRINIC&values=40114%2C33123%2C16128%2C13981%2C2821&title=ASNs%20allocated%20by%20RIR&unit=ASNs" width="780" alt="who-hands-out-what-and-what-"></a>

2 つを並べると、同じ形にはなりません。

RIPE NCC はどちらの割り当ても最多で、ASN が 40,114、IPv4 ブロックが 100,774 です。ここは世界で最も密なルーティング環境であり、大手 ISP や企業ネットワークは自前の ASN を持つのが一般的です。欧州、中東、中央アジアには中規模のネットワークがひしめいており、初期の商用インターネットや各国の通信事業者が育った地域でもあります。

ARIN の ASN 割り当ては RIPE より少なく、40,114 に対して 33,123 ですが、IPv4 ブロックはほぼ同数です。北米のモデルは様子が違います。Tier 1 のトランジット事業者やハイパースケールクラウドといった一握りの巨大ネットワークがそれぞれ膨大なアドレス空間を抱え、ロングテールはそこから借りています。

LACNIC は ASN が APNIC より多く、13,981 に対して 16,128 ですが、IPv4 ブロックは APNIC の 3 分の 1 です。ラテンアメリカは比較的小さなアドレスプールの上で細かくルーティングされています。アドレス供給が限られた中で ISP が競い合う市場は、こういう姿になります。

AFRINIC は最も小さく、ブロック数は 5,558、自律システム数は 2,821 です。10 億人を優に超える大陸にしては少なく、地域レジストリがそもそも存在する理由をこれ以上明快に示すものはありません。2005 年に AFRINIC が設立されるまで、アフリカのネットワークは何千キロも離れた ARIN から、北米の組織向けに設計された手続きを通じてアドレス空間を取得していました。

## より多くを物語るのは ASN の数

割り当て件数は代理指標にすぎません。もっと興味深いのは自律システムがいくつ存在するかです。ASN は帳簿上の記載ではなく、ルーティング上の意思決定だからです。

ASN は、ネットワークが自分の経路を広告しようとするときに発行されます。ある地域に ASN が多ければ、独立してルーティングするネットワークが多いということであり、ルーティングの多様性が増し、トラフィックが思わぬ経路をたどる箇所も増えます。ASN が少なくブロックが大きい地域はトポロジーが平坦で、効率的ですが脆弱です。上流で 1 つ問題が起きれば、アドレス空間の大きな部分に影響が及びます。

両者の比は、細分化の度合いを測る手ごろな指標です。ブロックあたりの ASN は、RIPE NCC が 0.4 前後、LACNIC が 0.8 前後、AFRINIC が 0.5 前後です。生の件数だけでは、これらの地域の成り立ちの違いは過小に見えてしまいます。

## ここでは見えない流通市場

IPv4 割り当てをめぐる最大級の事実の 1 つは、上の件数には現れません。アドレス空間は移動するのです。おおよそ 2015 年から 2022 年にかけて、移転される IPv4 ブロックの市場は一部の推計では年間数十億ドル規模に達し、大きなブロックが RIR をまたいで持ち主を変えました。多くは、余っている地域から需要のある地域への移動です。

delegated ファイルは現在の保有状況を示すため、こうした移転の結果は記録されますが、流れは記録されません。割り当てのグラフを読むときは、その数字が歴史的に受け継いだ遺産ではなく、市場のある一時点を切り取ったものであることを覚えておくとよいでしょう。IPv4 で ARIN が優位なのは、1990 年に北米が多く割り当てられたからではありません。ブロックが移動してきたことも一因です。

## 注意点

これらは割り当ての件数であってアドレス数ではありません。100,774 ブロックを発行したレジストリが、58,336 ブロックを発行したレジストリより大きなブロックを出していた可能性もあります。アドレス空間を直接比較するには `value` 列の合計が必要です。それでも測れるのは委任された空間であり、経路が流れている空間ではありません。委任済みの IPv4 のかなりの部分は、BGP で一度も広告されないからです。

ASN はネットワークと同じではありません。1 つの組織が多数の ASN を持つこともあれば（多くのリージョンで事業を展開するクラウド事業者は数十個持っています）、1 つの ASN が多数の組織をカバーすることもあります（顧客に割り当てを行う LIR などです）。

件数は動きます。委任は毎日行われています。

> 再現方法: `curl -s https://ftp.ripe.net/pub/stats/ripencc/delegated-ripencc-latest` を実行し、`*|ipv4|*|<n>|summary` と `*|asn|*|<n>|summary` の行を取り出します。

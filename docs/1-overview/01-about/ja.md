# アドレス、自律システム、そしてそれらを配る5つのレジストリ

## 2種類の番号は、それぞれ別の問いに答える

多くの人は、インターネットをアドレスの山として思い浮かべます。1.1.1.1、192.168.1.1、`2606:4700:4700::1111` といったものです。アドレスが示すのは、パケットの届け先です。ブロック単位で上位から下位へ割り当てられる階層的な識別子であり、実際に回線上を流れるのはこれです。

ところが、ルーティングはアドレスだけではまったく成り立ちません。ルーターのテーブルに書かれているのは「1.1.1.1 宛て」ではなく、「AS13335 宛て、このネイバー経由」です。その土台には、もう1つの番号体系である**自律システム番号(Autonomous System Number)**があります。ASN は、グローバルな BGP の世界に自前の経路を広告するネットワーク(通常は1つの組織)を識別します。インターネット上のすべての IP プレフィックスは、ちょうど1つの ASN に属しています。

この区別を知ると、一見奇妙な多くのことに説明がつきます。アドレス空間は購入も移転も転売もできますが、ASN はできません。ASN は資源というより識別子であり、登録した組織のもとに残り続けるからです。1つの ASN が膨大な数のアドレスを保有することもあれば、あるアドレスが属する ASN が、何千もの顧客に再販する ISP だということもあります。同じ都市にある2つのネットワークが別々の ASN に属することもあれば、2つの ASN がどちらもあらゆる国にアドレスを持つこともあります。

## 割り振りの連鎖

どちらの番号も、最終的な利用者に直接渡るわけではありません。

```
IANA  ──►  Regional Internet Registry (RIR)  ──►  National IR (or LIR)  ──►  ISP  ──►  end customer
```

IANA はアドレス空間の最上位を管理し、5つの RIR に委任します。資源を実際に保有しているのはこの RIR です。多くの RIR は次に国別または地域のレジストリに割り振り、そこから大手 ISP へ、さらにその顧客へと割り振られます。この連鎖の環はどれも委任であり、委任はすべて記録されます。delegated 統計ファイルが存在するのはそのためであり、このページをそこから作れるのもそのためです。

## 5つのレジストリ

| レジストリ | 地域 | IPv4 割り振り件数 | ASN 数 |
|---|---|---|---|
| RIPE NCC | 欧州、中東、中央アジア | 100,774 | 40,114 |
| ARIN | 北米 | 81,326 | 33,123 |
| LACNIC | 中南米・カリブ海地域 | 20,450 | 16,128 |
| APNIC | アジア太平洋 | 58,336 | 13,981 |
| AFRINIC | アフリカ | 5,558 | 2,821 |

*(割り振り件数は RIR の delegated 統計ファイルに基づく。2026-10-29 時点のスナップショット)*

どちらの資源も配布数が最も多いのは RIPE NCC ですが、これは欧州の事情というより、インターネットがどう作られ、その後どう再編されたかを物語る事実です。IPv4 の割り振りの歴史は移転と再委任が中心で、結果として RIPE NCC がそれぞれの資源で最大の割合を持つことになりました。

ARIN は割り振り件数では2位ですが、ASN あたりのアドレス空間では1位です。ブロックが大きく、事業者が少ないということです。

AFRINIC はどちらの列でも最下位ですが、これこそが地域レジストリが存在する理由そのものです。10億人を大きく超える人口を抱える大陸に、自律システムは2,821、アドレス空間のシェアもわずかで、インターネットのコントロールプレーンのほんの薄い一切れにすぎません。地域レジストリは、割り振りが海を越えて行われなくて済むように存在しています。

## IPv6 で計算が変わる理由

IPv4 のアドレスは約43億個です。IPv6 は約 3.4 × 10³⁸ 個で、ここまで大きいと、希少性についての通常の考え方がまったく当てはまらなくなります。IPv6 をめぐる興味深い問いは、「数は足りるのか」から「なぜこれほど使われていないのか」に変わりました。これは割り振りの問題ではなく、展開とルーティングの問題です。

このページでは IPv4 に絞ります。割り振りの逼迫が目に見えるのは IPv4 だからです。

## すでにこれをやってくれるツール

「この IP の持ち主は誰か」「この ASN は何者か」を調べるのは簡単です。これに答えるサービスは4つの系統に分かれ、それぞれ答える問いがかなり違います。どれを使うべきかを知っていれば大幅に時間を節約できるので、順に紹介します。

### レジストリそのもの

5つの RIR は、割り振りを行った当事者なので、権威ある情報源です。各 RIR は whois サーバー、RDAP エンドポイント、そして委任したすべての資源の機械可読なダンプを公開しています。

- [RIPE whois](https://www.ripe.net/manage-ips-and-asns/db/) と [rdap.db.ripe.net](https://rdap.db.ripe.net/) — 欧州、中東、中央アジアの割り振り
- [ARIN RDAP](https://rdap.arin.net/registry/ip/8.8.8.8) と `whois.arin.net/rest/net/…` — 北米
- [APNIC whois](https://wq.apnic.net/) — アジア太平洋。パラメータは `?ip=` ではなく `?searchtext=` なので注意
- LACNIC と AFRINIC も同様の構成

この中で最も古く、今でも最も役立つのが whois です。telnet で接続できるポートと問い合わせ構文があり、出力は人が読むことを前提としています。RDAP はその後継で、同じ情報を HTTP 上の JSON として提供するもので、IANA が必須としている標準です。

3つ目の選択肢は、ほとんど誰も使っていませんが、このページにとっては最も興味深いものです。各 RIR が公開している `delegated-*-latest` ファイルです。機械可読で網羅的、毎日更新され、キーもレート制限もありません。サイズは RIPE が 18 MB、ARIN が 13 MB、APNIC が 9 MB です。

### ルーティング情報の集約サービス

こちらが答えるのは別の問いです。今この瞬間、実際に何が、誰によって広告されているのか、です。

| サービス | 提供内容 | キー | 備考 |
|---|---|---|---|
| [RIPEstat](https://stat.ripe.net/) | 60以上のデータセット: ルーティングテーブルのサイズ、広告中のプレフィックス、ASN の概要、ネイバーとその履歴、RPKI 検証、CAIDA の関係データ、アドレス移転 | 不要 | 無料。RIPE 自身の表現では「リクエスト数に制限はない」。同時接続は IP あたり8まで |
| [CAIDA AS Rank](https://asrank.caida.org/) | トラフィックによる AS ランキング、provider/peer/customer 別のコーンサイズ、AS 関係グラフ | 不要 | GraphQL v2、122,962 AS |
| [RouteViews](https://www.routeviews.org/) | グローバルルーティングテーブルのスナップショットと、2001年まで遡る生の MRT ダンプ | 不要 | JSON API。ゲストアクセスは 1 req/s、キーがあれば 10 req/s |
| [PeeringDB](https://www.peeringdb.com/api/net) | どんなネットワークがあり、どこで相互接続しているか。35,779ネットワーク、1,332 IXP | 閲覧は不要 | 匿名では 20/min |
| [RADb](https://www.radb.net/) | IRR オブジェクトデータベース。RPKI ROA もミラーされている | whois は不要 | ポート43の whois は無料・匿名で使える。REST 検索 API は年額595ドルのサブスクリプション |
| [bgp.tools](https://bgp.tools/) | Web 上で最も優れた ASN ページ: プレフィックス、アップストリーム、ピア、RPKI、IRR | 対話型ページには必要 | 下記参照 |
| [bgp.he.net](https://bgp.he.net/) | Hurricane Electric のツールキット。11種類のインターネット統計レポート付き | 不要 | 下記参照 |

このうち2つは補足しておきます。

**bgp.tools の対話型ページにはログインの壁があります** — `/as/`、`/prefix/`、`/api/query.js` はいずれも `/login?must-login` にリダイレクトされます。それでも3つのデータエンドポイントは認証なしで応答します。`bgp.tools/table.jsonl`(23.5 MB、451,159行)、`bgp.tools/asns.csv`(4.5 MB)、そして IPv4 空間全体の対話型マップ `map.bgp.tools/` です。同サイトの robots.txt は ClaudeBot、GPTBot、OAI-SearchBot などを全面的に拒否しているため、本サイトは対話型の部分にも API にも手を出しません。

**bgp.he.net のグラフは良くできています** — グラフが6種類に、サーバー側でレンダリングされる AS パス図もあります。ただし公式 API も一括エクスポートもなく、データのライセンスも明確ではありません。すでに商用目的でスクレイピングしている第三者もいます。BGP データが必要なら、代わりに RIPEstat、RADb、RouteViews を使ってください。

この系統でもう1つ知っておく価値があるのが [iptoasn.com](https://iptoasn.com/) です。IP と ASN の完全な対応表をダウンロード形式で公開しており、1時間ごとに更新されます。公開 API は2020年に廃止されましたが、ファイルは今も公開されていて、無料のままです。

### 商用の IP データ API

「この IP はどこにあり、誰のものか」を調べるなら、これが最短ルートです。

| サービス | キー | 無料枠 | 返される情報 |
|---|---|---|---|
| [ip.guide](https://ip.guide/) | 不要 | 公表された上限なし | 国、都市、ASN、組織、座標 — 一式そろっている |
| [ipwho.is](https://ipwho.is/8.8.8.8) | 不要 | クライアント IP あたり 1,000/日 | 国、都市、ASN、ISP、座標、タイムゾーン、通貨 |
| [ip-api.com](http://ip-api.com/json/8.8.8.8) | 不要 | IP あたり 45 req/min | 国、地域、都市、ISP、AS、AS 名、レイテンシ。HTTP のみ、非商用利用に限る |
| [ipinfo.io](https://ipinfo.io/8.8.8.8/json) | Lite は無料 token | Lite は無制限。従来のキー不要エンドポイントは月5万件で、返る情報も少ない | ASN、組織、所在地、郵便番号、タイムゾーン、企業 |
| [ipdata.co](https://ipdata.co/) | `ipdata.free` はキーなしで動く | 都市の検索は 1,000件/日。国と ASN は無制限 | ASN、組織、都市 |
| [ipapi.co](https://ipapi.co/) | メール登録 | 月30,000件、ただし1日1,000件以下 | ASN と組織 |

返ってくる項目はどれもほぼ同じです。裏で同じ GeoIP データベースを参照しているからです。

### コマンドライン

代表的な実装は [github.com/nitefood/asn](https://github.com/nitefood/asn) です。スター数1,944の Bash スクリプトで、MIT ライセンス、2026年10月時点でも更新が続いており、Alpine、Debian、Homebrew、Nix、AUR、FreeBSD 向けにパッケージ化されています。AS 番号、プレフィックス、ISP、国、アップストリームチェーン、全ホップの RPKI 検証まで、ここで紹介する中で最も多機能で、16個のコマンドラインオプションと18のデータソースを備えています。

代償は、8つのシステムパッケージが必要になることです: `curl whois bind9-host mtr-tiny jq ipcalc grepcidr nmap ncat aha`。

ほかにも注目に値するものがあります。

| ツール | 言語 | スター数 | 機能 |
|---|---|---|---|
| [nexttrace](https://github.com/nxtrace/NTrace-core) | Go | 8,254 | この分野で最もスターが多いツール。全ホップの ASN と所在地を表示する traceroute。`--from<country>` を指定すると Globalping 経由でプローブを選べる |
| [ttl](https://github.com/lance0/ttl) | Rust | 1,489 | 「より優れた mtr」。ECMP の検出と MPLS ラベルの解析に対応 |
| [asnmap](https://github.com/projectdiscovery/asnmap) | Go | 1,145 | 逆方向の検索: ASN や組織から CIDR を引く。現在は ProjectDiscovery の API キーが必要 |
| [asname](https://github.com/flyingllama87/asname) | Go | 新規 | オフラインの LC-trie で、IP やホスト名から ASN と AS 名を引く。`--rest` でサーバーとして提供できる |
| [aslookup](https://github.com/nieldk/aslookup) | C | 新規 | 外部コマンドへの依存がまったくない — 必要なのは libcurl と libcjson だけ |

そして、最も過小評価されているのは、すでに手元のマシンに入っているものです。Team Cymru に `whois` で問い合わせれば、完全なレコードが返ってきます。登録不要で、ずっと無料です。

```sh
whois -h whois.cymru.com " -v 8.8.8.8"
# 15169 | 8.8.8.0/24 | US | arin | 2023-12-28 | GOOGLE - Google LLC, US
```

Team Cymru は DNS(TXT レコード)とバルクモードにも対応しています。得られないのは都市レベルの地理情報です。また国コードはレジストリの登録情報に基づくもので、アドレスが実際に使われている場所ではありません。両者が大きくかけ離れていることもあります。

### どれにも欠けているもの

4つの系統を並べてみると、どれにも同じ穴があることがわかります。

どれも、一度に1つの問いに答えるように作られています。すべて、入力を1つ受け取ってレコードを1件返すものです。「フランスの IPv4 空間はどんな姿か」「ルーティング市場が最も細分化されている国はどこか」といった問いを受け付けるものはありません。数千行の whois 出力を取り出して、表計算ソフトに流し込むしかないのです。

出力は表か JSON で、図になることはありません。これは手抜きではなく、データモデルから来る必然です。クエリが返すのはレコードであり、レコードには描くに値する形がありません。

しかも、権威あるデータはまったく別の場所に置かれています。一括取得でき、機械可読で、権威もある情報源は RIR の delegated ファイルだけで、使うには自分でパーサーを書く必要があります。

もう1つ、正直に認めておくべきことがあります。AS レベルのトポロジーグラフを描くサイトはすでにいくつもあります。Internet Health Report、BGPTrace、as-graph、bgpmap.net、APNIC REx、ISOC Pulse、CleanIP、SecViz、そして CAIDA 自身の AS Core と AS Reach プロジェクトです。RIPEstat だけでも86個の埋め込みウィジェットを提供しています。つまり、穴は「誰も描いていない」ことではありません。

問題は、それらがすべて対話型アプリケーションだという点です。パラメータを変えれば新しいページが表示されますが、今見ている図の URL は手に入りません。分布の形をきちんと扱っている唯一の製品である ipinfo の「Summarize IPs」も、自分で貼り付けたアドレス一覧にしか使えません。「この RIR のアドレス構成はどんな姿か」を見る版は存在しないのです。

チャート URL とは、まさにそれを実現するものです。`type=hbar` を `type=pie` に変えれば同じデータの別の図になり、クエリを変えれば別の問いになります。パラメータ*そのもの*が問いであり、それはアドレスバーに残り続けます。

### 知っておきたい限界

Draw が備えるチャートは13種類です: `pie bar hbar line area radar gauge scatter combo sankey qr archmap mindmap`。力学モデルによるノードリンクグラフはこの中にないため、AS パスのトポロジー図を自前でホストすることはできません。その役目は引き続き bgpmap.net に任せます。同サイトの Graphviz 出力はそのまま埋め込めます。

面白いのは `sankey` です。AS 関係データは、すでにまさにその形をしているからです。CAIDA は毎月これを `provider|customer|-1` と `peer|peer|0` の形式で公開しています。自然に三分割できる有向グラフであり、これはまさに sankey が描くものです。

### ブックマークしておきたい3つの情報源

| 情報源 | キー | 得られるもの |
|---|---|---|
| [bgpmap.net](https://bgpmap.net/) | 不要、登録も不要 | `POST /api/v1/snapshots {"resource":"1.1.1.0/24"}` で、オリジン AS、アップストリーム、RPKI の状態、生成済みの Graphviz SVG と PNG が返る。一括処理は最大100件 |
| [api.routeviews.org](https://api.routeviews.org/) | 任意 | `/asn/{n}`、報告元ピアと AS パスを含む `/prefix/{cidr}`、`/rib/collectors`、座標付きの `/collector/` |
| [CAIDA AS Relationships](https://publicdata.caida.org/datasets/as-relationships/serial-1/) | 不要、公開ダウンロード | 1998-01 から現在までの AS 関係を収めた月次ファイル — sankey の素材になる |

## レコードが1件欲しいだけなら、これを使う

| 知りたいこと | 使うもの | キーは必要? |
|---|---|---|
| IP の登録情報 | 各 RIR の whois / RDAP | 不要 |
| IP の所在地、持ち主、ASN | [ip.guide](https://ip.guide/) · [ipwho.is](https://ipwho.is/) · [ipinfo.io](https://ipinfo.io/) | 不要 |
| ASN の規模と順位 | [CAIDA AS Rank](https://asrank.caida.org/) | 不要 |
| プレフィックスの広告元と RPKI の状態 | [RIPEstat](https://stat.ripe.net/) · [RouteViews](https://www.routeviews.org/) | 不要 |
| ある IP までの AS パス | [bgpmap.net](https://bgpmap.net/) · [BGPTrace](https://bgptrace.com/) | 不要 |
| ネットワークと IXP の相互接続状況 | [PeeringDB](https://www.peeringdb.com/) · [RADb](https://www.radb.net/) | 不要 |

このページの役割は別のところにあります。上のツールが返すのはレコード1件ですが、このページが示すのは分布です。

## ページを追加するには

このサイトの仕組みはただ1つ、データを、パラメータを明記した URL に変えることです。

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

置き換え可能なパラメータこそが肝心です。`product:nginx` を `org:yourcompany` に変えれば、同じテンプレートが自社の資産の図になります。つまり、ここのページが提供するのは完成したチャートではなく、分解して作り替えられるテンプレートです。

リポジトリの構成、命名規則、ルートの生成方法、CI のチェック内容は [CONTRIBUTING.md](https://github.com/x-cmd/asn/blob/main/CONTRIBUTING.md) にあります。AI エージェント向けの注意事項は [SKILL.md](https://github.com/x-cmd/asn/blob/main/SKILL.md) にあります。

## 数値の出どころ

ここにある数値はすべて、サードパーティのミラーではなく、権威あるレジストリファイルである RIR 自身の `delegated-*-latest` エクスポートから算出しています。国別の集計には APNIC 地域を使っています。APNIC は、国別の行を同じエクスポート内で公開しているレジストリだからです。ARIN と RIPE NCC は別途公開しています。

本サイトのすべての表に共通する注意点が1つあります。これらは割り振りの件数であって、アドレスの個数ではありません。100,774ブロックを配ったレジストリが、それより少ないブロックを配ったレジストリより大きなブロックを配っていた可能性もあります。次のページでは2つの RIR 資源を並べて示すので、この違いが目で確認できます。

> CLI: `x ip cidr` · `x ip map` — [x-cmd.com/mod/ip](https://x-cmd.com/mod/ip) を参照 データ: [ftp.ripe.net](https://ftp.ripe.net/pub/stats/ripencc/) · [ftp.apnic.net](https://ftp.apnic.net/stats/apnic/) · [ftp.arin.net](https://ftp.arin.net/pub/stats/arin/) · [ftp.lacnic.net](https://ftp.lacnic.net/pub/stats/lacnic/) · [ftp.afrinic.net](https://ftp.afrinic.net/pub/stats/afrinic/)

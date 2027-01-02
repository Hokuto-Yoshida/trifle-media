# 保守作業ログ

新しい作業を先頭に追記する。各回の最後に「次回候補」を更新する。

## 次回候補

- **「2025年最新入国情報」の対応後の残り**（12/25・12/26で見出しのある全12記事を対応）：キューバ電子ビザの料金（予算表は3,000円の目安のまま「料金は申請先で確認」と注記。evisacuba.cu はこの環境から接続不可、報道では約50USDとの記載もある。2026年11月に consular.cu への移行の報道もあり、公式で確認できたら予算表と合計を更新）、cuba の「延長可能」「90日」の記述は削除し原則30日とした。tunisia の酒1L・タバコ200本の免税範囲、macau のパスポート残存30日以上、goldcoast の「渡航3日前までに申請推奨」は一次情報で未確認のまま据え置き。cambodia-siemreap の「アライバル$30／eビザ$36」は既存の次回候補（カンボジアのe-Visa料金）のとおり。5記事末尾の「最終更新日」は記事全体を再確認したら更新
- **エクアドル記事の残り**（ecuador-solo-travel-guide-2025、12/24に入島料を修正、次は**12/31以降**）：title・description の「予算50万円」と本文の総予算518,000円（見出しは「50万円台」）のずれ。title・description は11/28に設定（git log）のため、**2027/1/27以降**に必要なら「50万円台」へ小幅修正を検討。為替1USD=150円（実勢161.8円、ずれ-7.3%で閾値未満、8%を超えたら円換算を更新）。予算表の「2025-10-16時点」・導入の「2025年10月最新の治安情報」は外務省の危険情報（エクアドル）を確認したら更新。国内線・ツアー料金は未確認。入島料の現金払いの要否は公式ページに記載がなく、入島料の「現金のみ」表記は2記事とも削除した
- **ウィーン関連記事の残り**（12/21に入場料・ウィーンカード・CAT・空港バスを2記事で対応、次は**12/28以降**）：ウィーン市交通（Wiener Linien）の運賃（austria の「72時間パス21.30 EUR」「1回券・トラム2.60 EUR」、vienna の「地下鉄24時間券 8€」）と S7 の空港〜市内（austria 4.80 EUR・vienna 4.40€。空港公式は「ab Euro 4,10」）は、wienerlinien.at がJS描画で curl・WebFetch とも取得できず未確認。国立歌劇場の立ち見10 EUR も未確認。vienna の総予算が159,400円になり見出し・本文の「予算15万円」と約9,000円ずれる（description にも「予算15万円」。description は60日ルール確認のうえ判断）。一次情報：ベルヴェデーレ `https://www.belvedere.at/en/tickets`、美術史美術館 `https://www.khm.at/en/visit`、ウィーンカード `https://www.viennacitycard.at/en/`（data-name/price 属性）、要塞 `https://www.festung-hohensalzburg.at/en/your-visit/tickets`、モーツァルト生家 `https://mozarteum.at/en/museums/mozarts-birthplace/`、空港バス `https://www.viennaairportbus.com/en/informationen/tickets-und-preise`（すべて curl 可）
- **weekend-solo-travel-osaka-kobe-2025 の title・description**（12/19に本文の予算を修正）：本文は「新幹線プラン約5万円／往復夜行バスなら3.5万円以内（ホテル1泊＋車中2泊）」に直した。title（11/14変更）の「2泊3日を予算3.5万円で制覇」と description（11/19変更）の「予算3.5万円で」は、夜行バス案で3.5万円に収まるため矛盾はないが、ホテル2泊の基本プランとは合わない。**2027/1/18以降**に seoTitle・description を「新幹線約5万円・夜行バスなら3.5万円」等に小幅修正を検討（H1は大きく変えない）。夜行バス運賃（高速バスネット `https://www.kousokubus.net/BusRsv/ja/vacantseat/entry?LINE_CD=246&JOSHA_DT=<MMDD>&JOSHA_ST_CD=130039&KOSHA_ST_CD=270010&WEB_HOW_TO_BUY=1`、curlで取得可。帰りは JOSHA_ST_CD=270010&KOSHA_ST_CD=130018）。スマートEXの料金PDFは `https://smart-ex.jp/product/<hayatoku21|hayatoku7|plan/service>/pdf/...`（curl可）。**EXサービスは2027年7月1日予約分から価格改定**（自由席・ひかり/こだま指定席は対象外）なので、2027年7月以降に早特の料金を再確認
- **GW記事へのアンカー「おすすめ15選」の残り**（12/27〜12/31に計46記事を「10選」に修正）：残り公開7記事（boracay-solo-december-2025・cuba-female-solo-travel-complete-guide-2025・hanoi-solo-travel-budget-guide-2025・hochiminh-solo-travel-november-2025・hoian-solo-travel-lantern-festival-2025・hongkong-year-end-solo-travel-2025・jakarta-bali-year-end-solo-guide-2025）は直近7日に変更があるため、**2027/1/3以降**に `git log --since="7 days ago"` で確認してから。`grep -l "GW海外一人旅おすすめ15選" content/posts/*.mdx` で抽出（draft の2本は対象外）。置換は `sed -i 's/おすすめ15選｜ゴールデンウィーク完全ガイド/おすすめ10選｜ゴールデンウィーク完全ガイド/'`
- **saudi-arabia-solo-travel-guide-2025 の入国情報**（12/27にビザ欄の誤リンクを修正、次は**2027/1/3以降**）：e-Visa「395 SAR ≒ 15,800円」は二次情報で300〜535 SARと食い違い、公式 visitsaudi.com はこの環境から料金を取得できず未確認。「イスラエルの出入国スタンプがあると入国不可」は外務省の安全対策基礎データ（050、2025/8/22更新）に記載がなく未確認。基礎データにある「ホテル・空港・市中銀行で日本円の両替は行っていない」「6万SAR以上の現金は申告義務」は本文に未記載。一次情報が取れたら更新
- kanazawa-solo-2nights-3days-winter-2025 の「[トリフレ](/posts/solo-travel-fun-guide-2025/)で旅行者を探す」は、正しいリンク先がサイト内にないためオーナー判断で据え置き
- **外部リンクの残り**（12/11に公開記事の外部URL 564件を走査）：europe-year-end のプラハのリンクは12/14に修正済み。403（138件、ボット対策が大半）と、この環境から接続できない約20サイト（bambooairways.com＝DNS解決不可、tazawako.org・tourism.gov.bt・mongoliatourism.gov.mn・sansebastianturismo.com・hokutetsu.co.jp・rdb.rw・kws.go.ke 等）は未判定。転送で到達できる旧URL（swpc.noaa.gov→spaceweather.gov、czechtourism.com→visitczechia.com、eurail.com→interrail.com 等）は据え置き。走査は `grep -o -P "https?://[\x21-\x7e]+"` で抽出し（日本語を含むURLは別途）、`<title>` の「404/not found/見つかりません」でソフト404も確認した
- **ヨーロッパのクリスマスマーケット記事の残り**（12/6に europe-year-end・central-europe-prague-budapest・slovenia-croatia・europe-rail を対応し、2025年の開催期間の記載は解消）：slovenia-croatia-winter-solo-2025 の導入「2025年冬は、ザグレブのクリスマスマーケットが『ヨーロッパベスト3』に選ばれる」と本文の「3年連続第1位」は未確認（European Best Destinations の受賞歴で確認、**12/13以降**）。リュブリャナのマーケット日程は未調査。europe-year-end-solo-7days-2025 のプラハ城入場料250コルナ（hrad.cz は curl で取得できず未確認）、シェーンブルン宮殿22ユーロ・CAT 12ユーロも未確認。2026年の日程の一次情報：プラハ（prague.eu/en/christmas-markets/）、ブダペスト（vorosmartyclassicxmas.hu/en/opening-hours）、ウィーン（christkindlmarkt.at・weihnachtsmarkt-schoenbrunn.at）、ザグレブ（adventzagreb.com のページ内JSON「main_date」）、タリン・リガ・ヴィリニュスは12/5の項を参照
- **central-eastern-europe-christmas-market-solo-2025 の残り**（12/23に夜行列車の時刻を修正、次は**12/30以降**）：プラハ城250 CZK（hrad.cz は curl・WebFetch とも403）、国会議事堂ガイドツアー5,000 HUF（CAPTCHA）、空港バスAE 100 CZK は未確認で据え置き。夜行の「移動費＋宿泊費 約6,000円」（予算表・節約テクニック1）は寝台・クシェットの実売価格で未確認（ČD e-shop はJS描画）。予算合計「約155,000円」と title の「予算15万円」のずれ（約5,000円）は据え置き。ČD の線区時刻表PDFは `https://www.cd.cz/jizdni-rad/tratove-jizdni-rady/` の一覧から取得可（2027年版は `files/k002-zmena-za-tisku.pdf`、pdftotext -layout で読める）。Metropol は IC 577 プラハ本駅21:58→（EN 477）ブダペスト・ニュガティ8:29（ČD の夜行列車ページ `https://www.cd.cz/nase-vlaky/nocni-vlaky/ceske-drahy/Budapest/-33074/`）。運休日の脚注は列の対応が読み取れず未記載
- **ハンガリー記事の残り**（hungary-solo-travel-guide-2025、12/23に予算内訳を修正、次は**12/30以降**）：国会議事堂11,000 HUF（本文中に「日本語オーディオガイド 11,000 HUF」もあり要整理）・ドナウ川クルーズ・ケーブルカー3,600 HUF・漁夫の砦1,200 HUF・ブダペスト歴史博物館3,800 HUF は未確認。BKK の料金（1回券500・24時間2,750・72時間5,750・空港バス2,500 HUF）は12/23に bkk.hu/en/tickets-and-passes/prices/ で一致を確認。72時間パス所持者の空港バス（100E）は「Add-on 1,000 Ft」の要否を未確認。末尾の「最終更新日 2025年10月7日」は記事全体を再確認したら更新。為替は記事内0.49円/HUF・実勢0.4716円（ずれ4%で閾値未満）
- **germany-christmas-market-solo-travel-2025 の残り**（12/12に鉄道・入場料・合計を修正、次は**12/19以降**）：予算合計が約16.8万円になり、title・seoTitle・description の「予算15万円」と食い違う。title は11/08、description は11/29に変更しているため、**2027/1/28以降**に seoTitle・description を「15万円台〜」等に小幅修正（H1 の title は大きく変えない）。また行程はフランクフルト（Day 1）・ニュルンベルク（Day 2-3）・ミュンヘン（Day 4-5）・フランクフルト（Day 6）で**現地6泊**なのに「5泊7日」「宿泊（5泊）」になっている。直すなら泊数・宿泊費・合計・title をまとめて（Day 6 を帰国便の夜発にする等）。為替1EUR=165円（12/12の実勢174.1円、ずれ5.5%で閾値未満）
- **germany-solo-travel-complete-guide-2025 の残り**（12/22に予算・レイルパス・入場料を修正、次は**12/29以降**）：title・description の「予算30万円」は本文の「目標30万円・標準約35.5万円／節約版約30万円」と矛盾しないため据え置き（description は11/18変更、変えるなら**2027/1/17以降**）。クリスマス博物館6€・聖ペーター教会の塔5€・各市の1日券（ベルリン8.80€等）・空港Sバーン5.50€、サンスーシの「日本語オーディオガイドあり」は未確認。節約テクニック1（オフシーズンで約10万円）・4（リージョナルパスで約15,000円）の金額は根拠未確認。ETIAS の記述（2026年10月時点）は導入発表があれば更新。ツェツィーリエンホーフ宮殿の再開が発表されたら本文を戻す（SPSG `https://www.spsg.de/en/palaces-gardens/object/cecilienhof-palace/`）
- **カンボジアのe-Visa料金の食い違い**（12/3調査。12/4も evisa.gov.kh はボット認証、在カンボジア日本大使館サイトは403、駐日カンボジア大使館は接続不可で未確認）：cambodia-solo-travel-guide-2025 の FAQ Q5「e-Visa 30USD／到着ビザ 36USD」と、cambodia-siemreap-solo-travel-guide-2025・vietnam-cambodia-year-end-tour-2025 の「アライバル$30／eビザ$36」が逆。公式 evisa.gov.kh はボット認証で自動取得できず未修正。WebFetch や大使館サイトで一次情報が取れたら統一する。cambodia-siemreap は11/26以降の変更で7日ルール対象（12/4以降）。同記事の危険情報の記載有無も確認
- **カンボジアの危険情報の定期確認**（004、2026年7月2日発出：タイ国境30km以内レベル3・30〜50kmレベル2・他レベル1）。変更があれば vietnam-cambodia-year-end-tour-2025・cambodia-solo-travel-guide-2025 を更新
- **【重要】11/29にオーナーが203記事を一括修正**（コミット 89f81e2「確認できない経験の主張を203記事から一括削除」。147記事の title/seoTitle/description を含む）。このため**12/6まではほぼ全記事が7日ルールの対象**（11/29時点で直近7日に変更のない公開記事は約100本）、**一括修正で description 等を変えた記事は2027/1/28まで60日ルールの対象**。対象抽出は必ず `git log` で確認する。これにより「確認できない一人称の体験談」と description の「実体験ベース」の次回候補はほぼ解消（11/29に公開記事を再検索し、本文の「一人旅歴○年／実際に検証／リアルな体験談／検証済み」は0件）
- **year-end-solo-travel-hidden-spots-2025 の残り**（11/29に輪島を修正、**12/6以降**）：輪島の Day 3「千里浜なぎさドライブウェイ」は冬は高波で通行止めになりやすく、震災後の通行状況も一次情報で未確認。末尾の「最終更新日 2026年9月19日」は記事全体を再確認したら更新。summer-beach-island-solo-travel-2026 の「輪島の朝市」も夏前に必要なら出張朝市の補足を
- **トルコ記事のリラ建て交通費**（izmir・bursa・antalya、11/29調査）：İZBAN は2026年4月1日から距離制（報道では最初の20kmまで40TL＋1kmごと1.5TL）で、本文の「15TRY」は大幅に安いが、公式サイト（izban.com.tr）はJS描画で運賃を取得できず未修正。「バスマネ駅からİZBANでセルチュクへ」も、İZBANはテペキョイ乗換・TCDD地域列車はバスマネ発のため路線の記述も要確認。turkey-safety-female-guide-2026 の危険レベル表は外務省（052、2024年5月15日版）と一致していることを11/29に確認済み
- **ケニア記事の残り**（kenya-solo-travel-guide-2025、11/22以降）：「マサイマラ国立保護区入場料 80 USD/日」は、業界サイト・報道ではナロク郡が2025年から7〜12月200USD・1〜6月100USDに改定とされるが、一次情報（ナロク郡の告示）が取れず未修正。etakenya.go.ke はJS描画で料金を自動取得できず、eTA料金（本文30 USD／予算内訳3,500 KES）と、報道にある「2026年10月から非アフリカ国籍者に旅行保険の加入が必須」も未確認。一次情報が取れたら更新。title・description の「実体験ベース」も60日ルール確認のうえ修正候補
- **冬のイベント記事の日程確認の続き**（11/30にウィーン・国内クリスマス・草津、12/8に国内クリスマス記事の残り6会場を実施）：yamagata-zao-juhyo の仙台〜山形蔵王の冬季高速バス（前シーズンの情報のまま）とはながさバスの冬ダイヤ（両社サイトは12/1時点でこの環境から接続できず）。ほか kinosaki・ise-jingu の冬記事、ヨーロッパのクリスマスマーケット記事（baltic・europe-rail 等。7日ルール確認）に前年の日程が残っていないか確認。vienna 記事の末尾「最終更新日 2025年11月1日」と予算表の注記（1ユーロ=163円）は記事全体を再確認したら更新。christmas-solo-travel-domestic-illumination-2026 の description「札幌・函館・横浜は12/25で終了」は公式と一致（変更不要）
- **中国・韓国の入国免除の期限（定期確認）**：中国の単方面ビザ免除（日本含む49か国、30日以内）は2028年12月31日まで（中国外交部 2026/12/1 記者会見 `https://www.mfa.gov.cn/web/wjdt_674879/fyrbt_674889/202612/t20261201_12070860.shtml`、curl可）。韓国のK-ETA一時免除は2027年12月31日まで（visitkorea、WebFetch可）。2027年11〜12月ごろに K-ETA の再延長の有無を確認し、busan・korea 系記事を更新。新記事が中国のビザ免除を「2026年12月31日まで」と書いていないか時々確認（golden-week-solo-travel-2026 は draft のため対象外）
- **電子渡航認証の料金の定期確認**：11/15時点の公式料金＝カナダ eTA CAN$7（canada.ca、WebFetchで取得可）、豪州 ETA AUD20・アプリのみ・12か月有効（immi.homeaffairs.gov.au、curlで取得可）、英国 ETA £20（gov.uk、curlで取得可。london-solo-travel-2025 は対応済み）、NZeTA アプリNZ$17／Web NZ$23＋IVL NZ$100（INZの料金表。newzealand記事は対応済み）
- **ETIAS の導入状況**：europe-year-end・germany・itaria・latvia-riga・pari の各記事は「2026年10月時点で未導入」。11/14時点で開始日は未発表（EU公式ページは自動取得できず、報道ベース）。開始日が発表されたら各記事を更新。2026年中の開始と書いている記事がないかも確認
- **ESTA料金は毎年10月ごろインフレ調整で改定される**（HR-1。FY2027は2026年10月16日から$40.62、連邦官報 2026-20185）。2027年10月ごろに govinfo.gov の官報（`https://www.govinfo.gov/content/pkg/FR-<日付>/html/<文書番号>.htm`、federalregister.gov 本体はアクセス制限あり。文書番号は federalregister.gov の API `/api/v1/documents.json?conditions[term]=...` で検索可）で次の改定額を確認する
- **ガラパゴス記事の title・seoTitle・description**（galapagos-solo-travel-december-2025）：description は11/29の一括修正で変更されているため、**2027/1/28以降**に title・seoTitle・description をまとめて修正する（title「乾季ベストシーズン」→「ホットシーズン入り」程度の小幅修正、seoTitle「乾季の8日間プラン」、description「乾季で海も陸も最高の季節」「予算40万円プラン」→「40万円台」）。本文の季節は11/13、入島料は12/24に修正済み。予算表の「2025年11月時点」・末尾「最終更新日 2026年9月19日」は記事全体（宿・フェリー・ツアー料金）を再確認したら更新。島間フェリー$30・ツアー料金は未確認。為替1USD=157円（12/24実勢161.8円、ずれ3%）
- **solo-daytrip-recommendations-2025 の出典付き統計**：冒頭の「エクスペディア調査：世界の旅行者の63%が第2の旅行先に関心、日本48%」（Unpack'25）と「OZmall調査：61%がリフレッシュ」は出典名があるため据え置き。原典で数字を確認できたら残し、違えば修正
- **バンクーバー記事の残り**（12/18に TransLink の運賃を2記事で対応、次は**12/25以降**）：vancouver-winter のマーケット内のホットワイン10 CAD・ソーセージ12 CADは未確認。予算表の「2025-11-27時点」・参照欄の「1 CAD = 108円(2025年11月現在)」（実勢約112.7円、ずれ-4%で閾値未満）は記事全体を再確認したら更新。vancouver-solo-travel-3nights の展望台（約2,300円）・水族館（約4,800円）は vancouverlookout.com（ボット認証）・vanaqua.org（403）とも自動取得できず未確認。空港タクシーの定額「約$35」も yvr.ca が403で未確認。Mobi のシェアサイクル「30分$1.75〜」も未確認。同記事末尾の「最終更新日 2026年9月19日」は記事全体を再確認したら更新。TransLink の運賃は `https://www.translink.ca/transit-fares/pricing-and-fare-zones`、空港追加料金は `/transit-fares/transferring-and-addfare`（どちらも curl 可。運賃改定は例年7月1日）
- **中東の危険情報の定期確認**：UAE（042）・オマーン（047）・カタール（048）・クウェート（049）・バーレーン（053）は6/25からレベル2、サウジ（050）は10/22に主要州レベル3、イスラエル（044）はガザ以外レベル2、エジプト（094）は大カイロ・ルクソール・アスワン等レベル1、モロッコ（124）は全土レベル1、チュニジア（113）は主要部レベル1（いずれも11/12確認、11/19に全9か国とサウジの更新日が変わっていないことを再確認）。URLは `https://www.anzen.mofa.go.jp/info/pcinfectionspothazardinfo_<番号>.html`。変更があればドバイ・サウジ・卒業旅行記事の注記を更新する。経由地としてのドーハ/ドバイ（乗継便の記述）は対象外とした
- **伊勢神宮の年末年始の残り**（ise-jingu-solo-travel-winter-2027、12/15対応、次は**12/22以降**）：近鉄の大晦日終夜運転（kintetsu.co.jp のお知らせ・ニュース一覧はJS描画で curl では取得できず未確認。本文は「近鉄の発表で確認を」とした）。発表が取れたら時刻を追記。冒頭の「情報確認日 2026年11月17日」は記事全体を再確認したら更新
- **チェンライ花祭りの会期**（1/2に対応済み）：開幕後の市の記事（2026/12/30、`https://www.chiangraicity.go.th/news/detail/37277/data.html`）で「2027年2月15日まで・入場無料」を確認し、「1月15日」の注記を削除した。会期終了後（2月下旬）に、本文の第23回の記述を「開催されました」等に直し、次回（第24回）の発表があれば追記
- **トルコ記事の残り**（turkey-solo-travel-guide-2025 は12/2に地下宮殿の料金を記入。次は**12/10以降**。アヤソフィアの外国人料金は turkishmuseums.com に掲載がなく未確認）：turkey-solo-travel-guide-2025 の行程内のホテル（Museum Hotel 1泊500TRY等）・気球ツアー（400TRY）・国内線（300TRY）・ハマム・Havaist（15TRY）は大幅に古い（注記で対応）。アヤソフィア（外国人有料）・地下宮殿の公式料金が取れたら記入。ほか、交通費・食事代などリラ建ての一般物価（ブルサ行き長距離バス200TRY、イズミールのタクシー初乗り15TRY、各記事の「ホテル宿泊費150-500TRY」など）がインフレで実勢より大幅に安い。バス会社・İZBAN（izban.com.tr）・TCDD等の公式運賃で確認できたものから更新。アンタルヤ考古学博物館（約500リラ）とブルサのイェシル・テュルベ（60TRY）は公式料金を確認できず据え置き（turkishmuseums.com に該当ページなし）
- **turkey-solo-travel-guide-2025 ほかトルコ記事の博物館料金**：turkishmuseums.com の各施設ページ「Biletler」欄が一次情報（外国人はユーロ建て）。`/museums?s=<名前>&l=4` で検索でき、詳細ページは curl で取得可
- **エジプト記事の残り**（egypt-solo-travel-guide-2025、**12/3以降**）：アスワン・ハイダム（160 EGP）、ツアー・クルーズ・航空料金は旧値のまま（egymonuments の API は今回の環境では取得不可）。冒頭の危険情報は11/26に更新済み。GEMの外国人料金は公式（visit-gem.com）が自動取得を拒否したため未掲載
- **韓国ビューティー記事の空港リムジンバス料金**（korea-beauty-solo-travel-2025、11/11以降）：片道8,000 KRW表記は実勢より安い可能性。公式（KAL Limousine等）で確認
- **solo-travel-trouble-guide-2025 の末尾**：「この記事の情報は2025年9月28日時点」は記事全体を再確認したら更新（description は11/25に修正済み）
- **旅券手数料の改定（2026年7月1日申請分から）**：国内10年旅券は窓口9,300円・オンライン8,900円、18歳以上の5年旅券は廃止（神奈川県パスポートセンター `https://www.pref.kanagawa.jp/docs/h6d/passport/fee.html` で確認、curl可。外務省・在外公館サイトは curl/WebFetch とも403）。国際観光旅客税も同日から3,000円。新記事が旧額（16,300円・1,000円等）を書いていないか時々確認
- **他のまとめ記事のビザ一覧表**：今回は外務省の安全対策基礎データ（タイ007・台湾008・韓国003・ベトナム015・シンガポール005・マレーシア017・フィリピン013・カンボジア004・インドネシア002、URLは `https://www.anzen.mofa.go.jp/info/pcsafetymeasure_<番号>.html`）でアジア9か国を確認した。欧米・中東・南米を含む一覧表（first-overseas-solo-travel-complete-guide-2026、budget-200k-overseas-solo-travel-best15-2026 など）も同様に照合する
- **為替の次回チェックは2027年1月下旬ごろ**（12/17に全通貨を実施）。外務省の危険情報ページ番号の調べ方：`pcinfectionspothazardinfo_<番号>.html` の `class="prefName"` に国名が入る（例：アルゼンチン241・ブラジル259・ペルー261・ボリビア262・メキシコ264・米国221・カナダ222）。12/17時点で閾値未満だが近いもの：「1ドル＝約150円」の記述（america-south・america-west-coast・cambodia-siemreap・cuba・ecuador・grandcanyon・hawaii・palau・sanfrancisco の本文、実勢162円でずれ-7.5%）、barcelona 1€＝約160円（-7.7%）、geneva・switzerland-zurich 1CHF≒172円（-7.5%）、nepal 1NPR=1.02円（-7.3%）、mexico-oaxaca 1MXN≒8.7円（+7%）。korea-christmas の注記（0.1177円）・jakarta 2記事の注記（0.0087円）・turkey-bursa（本文3.15円）は実勢と一致。ボリビアの BOB は API が約13.6円を返し記事の旧換算（21.5〜23円）と大きく異なるが、注記対応済みのため据え置き
- **リオ記事の残り**（rio-de-janeiro-solo-travel-2025、12/16に登山電車・ロープウェイを対応、次は**12/23以降**）：公式バン（Paineiras Corcovado）の料金は ingressos.paineirascorcovado.com.br がJS描画・WebFetchでもエラーで未確認（本文は「公式サイトで確認」とした）。予算内訳の「コルコバードの丘・キリスト像ツアー 200 BRL」「ポン・ジ・アスーカル 220 BRL」はツアー前提・公式の210 BRL〜と矛盾しないため据え置き。ツアー料金・植物園（80 BRL）・ニテロイのフェリー（6.8 BRL）は未確認。外務省のブラジル危険情報は `pcinfectionspothazardinfo_259.html`（大リオ圏レベル1、2026/2/20発出）
- 為替チェック用の考え方：`1<通貨>=<数値>円` / `JPY` 表記を全記事から抽出し、open.er-api.com と fawazahmed0/currency-api の2ソースで比較。範囲表記や「〜」区切りは抽出漏れがあるので正規表現を広げる
- エジプトの遺跡料金は egymonuments.gov.eg の各ページ「Tickets」欄が一次情報（個別ページはcurlで取得可。一覧は POST /umbraco/api/MapsWebAPI/GetAllMapPins）
- ボリビア・アルゼンチンは変動相場・高インフレのため円換算の全面書き換えはせず注記で対応した。現地料金が一次情報で取れたら本文を更新

## 2027-01-02（定例）：チェンライ花祭り（第23回）の会期を開幕後の公式発表で確定

### やったこと
- 次回候補「チェンライ花祭りの会期」（2027年1月上旬に再確認）を実施。チェンライ市の開幕後のニュース（2026/12/29開会式の記事 37274、12/30の記事 37277「ชมฟรีถึง 15 ก.พ. 2570」）で、**2027年2月15日まで・期間中入場無料**を確認。「Music in the Park」は1/2〜2/13の毎週土曜
- chiang-rai-solo-travel-winter-2027：フラワーフェスティバルの節を更新。会期を「12月29日開幕・2月15日まで」とし、入場無料を追記。終了日を「1月15日」とする別告知の注記を削除。終わった年末年始の行事（開会式・花の托鉢・年越し・新年の托鉢）は「行われました」に、Music in the Park は日付を明記。lastmod を2027-01-02に
- 修正件数：1記事・1節（title・seoTitle・description は変更なし。冒頭の「情報確認日 2026年11月8日」は記事全体の再確認ではないため据え置き）
- 見送り：GW記事アンカーの残り7記事・サウジ記事は次回候補どおり1/3以降。エクアドル記事の title・description は11/28変更で60日ルールの対象（変えるなら**2027/1/27以降**）

### 確認結果
- `npm run build` 成功。out/ で title（変更なし）・PR表記・更新した節を確認
- netlify.toml は変更なし

## 2027-01-01（定例）：中国のビザ免除延長（2028年末まで）と釜山記事の K-ETA 期限を反映

### やったこと
- 期限を過ぎた「2026年12月31日まで」の記述を点検。中国外交部の2026年12月1日の記者会見記録（毛寧報道官「对法国等49国单方面免签政策延长至2028年12月31日」）と、光明網の領事司通知の転載（名簿に日本、一般旅券・30日以内）で延長を確認
- beijing-solo-travel-guide-2025：導入・見出し「1. 2026年12月31日までビザ免除！」と本文（「※2026年以降は要確認」を削除）・FAQ Q4・まとめの計4か所を2028年12月31日までに修正。lastmod を2027-01-01に
- shanghai-solo-travel-guide-2025：FAQ Q4 の「2026年12月31日まで延長（2027年以降は未定）」を2028年12月31日までに修正。lastmod を2027-01-01に
- busan-solo-travel-winter-2027：次回候補どおり description の「K-ETA免除の期限（2026年12月31日）」を「K-ETA免除（2027年12月31日まで延長）」に（description は11/2設定で60日経過。visitkorea で2027年末までを再確認）。情報確認日の K-ETA 再確認日と lastmod を2027-01-01に
- 修正件数：3記事・計9か所（title・seoTitle は変更なし。両中国記事の末尾「最終更新日」は記事全体の再確認ではないため据え置き）

### 確認結果
- `npm ci` → `npm run build` 成功。out/ で3記事の title（変更なし）・PR表記・修正箇所を確認し、北京・上海記事から「2026年12月31日」が消えたことを確認
- netlify.toml は変更なし

## 2026-12-31（定例）：GW記事へのアンカー「15選」→「10選」の続き

### やったこと
- 次回候補「GW記事へのアンカー『おすすめ15選』の残り」を実施。リンク先 golden-week-overseas-solo-travel-2026 の title は「10選」のため、アンカーを「10選」に修正（7記事・各1か所。7日以内に変更した記事は除外）：laos-myanmar-deep-solo-travel-2025、maldives-solo-travel-2025、malta-valletta-gozo-comino-solo-3nights-5days-budget-250k-2026、manila-solo-travel-3nights-4days-budget-2025、mexico-city-cancun-solo-travel-4nights-6days-2025、milan-solo-travel-3nights-4days-budget-250k-2026、mongolia-ulaanbaatar-solo-travel-3nights-4days-budget-150k-2025
- title・seoTitle・description・lastmod は変更なし
- busan-solo-travel-winter-2027 の description（K-ETA期限）は次回候補どおり2027/1/1以降のため今回は見送り

### 確認結果
- `npm run build` 成功。out/ で maldives-solo-travel-2025 のアンカーが「10選」になり、title（変更なし）・PR表記が残っていることを確認
- netlify.toml は変更なし

## 2026-12-30（定例）：GW記事へのアンカー「15選」→「10選」の続き

### やったこと
- 次回候補「GW記事へのアンカー『おすすめ15選』の残り」を実施。リンク先 golden-week-overseas-solo-travel-2026 の title は「10選」のため、アンカー「【2026年】GW海外一人旅おすすめ15選｜ゴールデンウィーク完全ガイド」を「10選」に修正（10記事・各1か所。7日以内に変更した記事は除外）：germany-christmas-market-solo-travel-2025、hague-solo-travel-complete-guide-2026、halong-bay-solo-travel-guide-2025、indonesia-jakarta-bandung-whoosh-solo-travel-3nights-4days-2025、jakarta-solo-travel-guide-2025、jeju-solo-travel-guide-2025、jordan-solo-travel-guide-2025、kenya-solo-travel-guide-2025、korea-christmas-solo-travel-2025、laos-luangprabang-solo-travel-3nights-4days-2025
- title・seoTitle・description・lastmod は変更なし

### 確認結果
- `npm ci` → `npm run build` 成功。out/ で jordan-solo-travel-guide-2025 のアンカーが「10選」になり、title（変更なし）・PR表記が残っていることを確認
- netlify.toml は変更なし

## 2026-12-29（定例）：GW記事へのアンカー「15選」→「10選」の続き

### やったこと
- 次回候補「GW記事へのアンカー『おすすめ15選』の残り」を実施。リンク先 golden-week-overseas-solo-travel-2026 の title は「10選」のため、アンカー「【2026年】GW海外一人旅おすすめ15選｜ゴールデンウィーク完全ガイド」を「10選」に修正（10記事・各1か所。7日以内に変更した記事は除外）：colombo-solo-travel-3nights-4days-complete-guide-2025、copenhagen-solo-travel-3nights-4days-budget-300k-2026、costa-rica-solo-travel-3nights-4days-guide-2026、danang-female-solo-travel-november-december-2025、danang-solo-travel-4nights-5days-budget-100k-2025、egypt-solo-travel-guide-2025、finland-aurora-solo-budget-guide-2025、finland-solo-travel-guide-2025、florence-winter-solo-travel-guide-2025、georgia-tbilisi-solo-3nights-5days-budget-150k-2026
- title・seoTitle・description・lastmod は変更なし

### 確認結果
- `npm ci` → `npm run build` 成功。out/ で egypt-solo-travel-guide-2025 のアンカーが「10選」になり、title（変更なし）・PR表記が残っていることを確認

## 2026-12-28（定例）：GW記事へのアンカー「15選」→「10選」の続き

### やったこと
- 次回候補「GW記事へのアンカー『おすすめ15選』の残り」を実施。リンク先 golden-week-overseas-solo-travel-2026 の title は「10選」のため、アンカー「【2026年】GW海外一人旅おすすめ15選｜ゴールデンウィーク完全ガイド」を「10選」に修正（10記事・各1か所。7日以内に変更した記事は除外）：boston-solo-travel-2nights-3days-budget-250k-2026、brussels-solo-travel-3nights-4days-budget-220k-2026、cairns-gbr-solo-3nights-5days-budget-250k-2026、canada-yellowknife-aurora-solo-travel-2025、cancun-female-solo-travel-safety-november-2025、cebu-female-safety-guide-2025、central-europe-prague-budapest-train-solo-travel-2025、chile-santiago-valparaiso-solo-2nights-3days-2026、colombia-female-solo-travel-guide-2025、colombia-medellin-solo-female-complete-guide-2026
- title・seoTitle・description・lastmod は変更なし

### 確認結果
- `npm run build` 成功。out/ で cebu-female-safety-guide-2025 のアンカーが「10選」になり、title（変更なし）・PR表記が残っていることを確認

## 2026-12-27（定例）：アンカー文とリンク先の食い違いの再照合（12/20変更の記事）

### やったこと
- 次回候補「アンカー文とリンク先の食い違いの残り」を実施。12/20に変更され前回照合の対象外だった公開記事50本の内部リンクを、アンカー中のカタカナ語と地名・国内／海外などの語がリンク先の title・seoTitle・description に含まれるかで機械照合（該当115件＋31件）し、目視で判定。大半は「チェックリスト」「パッキングガイド」等の言い換えで問題なし
- 修正（10記事・各1か所。title・seoTitle・description・lastmod は変更なし）：
  - saudi-arabia-solo-travel-guide-2025：「[海外一人旅のビザ取得](/posts/solo-travel-guide-2025/)」のリンク先が国内向け初心者ガイドだったため、「海外一人旅の準備全般は、[初めての海外一人旅完全ガイド](/posts/first-overseas-solo-travel-complete-guide-2026/)も参考に」に変更（サイト内にビザ専門の記事はない）
  - アンカー「【2026年】GW海外一人旅おすすめ15選」→リンク先の title どおり「10選」に（9記事：alaska-fairbanks-aurora-solo-3nights-5days-budget-250k-2026、argentina-buenos-aires-solo-travel-4nights-6days-budget-200k-2026、argentina-solo-travel-guide-2025、baltic-states-solo-november-christmas-2025、barcelona-winter-solo-travel-2025、bhutan-taktsang-monastery-trekking-complete-guide-2026、bolivia-solo-travel-2025、bolivia-uyuni-lapaz-solo-4nights-6days-budget-250k-2026、bolivia-uyuni-solo-female-complete-guide-2026）。残り約45記事は次回候補へ
- サウジ記事の入国情報を外務省の安全対策基礎データ（050）と照合したが、e-Visa料金・イスラエル入国印の記述は一次情報で確認できず変更なし（次回候補へ）

### 確認結果
- `npm run build` 成功。out/ でサウジ記事の新しいリンク（/posts/first-overseas-solo-travel-complete-guide-2026/）・PR表記、bolivia-solo-travel-2025 のアンカー「10選」と title（変更なし）を確認
- netlify.toml は変更なし

## 2026-12-26：「2025年最新入国情報」の残り5記事（香港・マカオ・ゴールドコースト・チュニジア・キューバ）の入国要件を外務省の安全対策基礎データで照合・修正

### やったこと
- 次回候補から。外務省の安全対策基礎データ（香港016・マカオ036・オーストラリア071・チュニジア113・キューバ245。URLは `pcsafetymeasure_<番号>.html`、curl 可）と、香港入境事務處FAQ・香港税関（customs.gov.hk の Duty-free Concessions、curl 可）・豪州 ABF「Can you bring it in?」（curl 可）で照合。5記事とも直近7日・60日ルールの対象外（title・seoTitle・description は変更なし）
- hongkong-year-end-solo-travel-2025：「入国カードは機内で記入」→ 2024年10月16日に廃止、記入不要。免税範囲を「30度超の酒類1L・紙巻き19本（または葉巻1本・刻み25g）」に。根拠のない「持ち込み禁止：肉製品・生鮮食品」→ 電子タバコ・加熱式タバコ（2026/4/30以降は公共の場での所持も禁止）・麻薬銃器・模造品に。「申告不要：10,000 HKD以下」（誤り）→ 12万HKD以上は申告（3か所）
- macau-solo-travel-guide-2025：12万パタカの円換算 約213万円→約240万円（実勢1MOP=20.05円）、電子タバコ・加熱式タバコの持ち込み禁止を追記（2か所）
- goldcoast-spring-solo-travel-november-2025：「食品・植物製品は原則禁止」→ 生の果物・手作り食品は不可、食品・医薬品・免税超過の酒たばこは申告（1か所）。ETA 20AUD の円換算（110.5円）は実勢105.5円でずれ4.7%のため据え置き
- tunisia-female-solo-travel-guide-2025：パスポート残存「6か月以上」→「滞在日数＋3か月以上」（2か所）、外貨申告（持ち込み2万TND相当以上・出国時5,000TND相当以上の持ち出し予定）と両替証明書の保管を追記
- cuba-female-solo-travel-complete-guide-2025：2025年7月1日から電子ビザが唯一の有効な入国手段（キューバ観光省発表、外務省掲載）なのに「航空会社カウンターでツーリストカード購入」のままだったため、入国・ビザ情報と予算表・予算内訳を電子ビザに修正。D'VIAJEROS の事前入力義務、医療保険加入の義務、5,000USD超の外貨申告、カナダ乗継時のeTAを追記。根拠のない「現地で90日まで延長可能」を削除（6か所）
- 5記事の見出しを「入国情報（2026年12月確認）」等にし、lastmod を2026-12-26に。修正件数：5記事・計14か所

### 確認結果
- `npm run build` 成功。out/ で5記事の title と修正箇所を確認

## 2026-12-25：「2025年最新入国情報」の7記事の入国要件を外務省の安全対策基礎データで照合・修正

### やったこと
- 次回候補の「まとめ記事のビザ一覧表」は、first-overseas はアジア5か国のみで確認済み、budget-200k は一覧表がなく対象外と判明。代わりに、見出しで「2025年最新入国情報」とうたう公開記事（7日ルール外）の入国情報を、外務省の安全対策基礎データ（ベトナム015・フィリピン013・カンボジア004・インドネシア002・マレーシア017、curl で取得可）で照合した
- hanoi-solo-travel-budget-guide-2025・hochiminh-solo-travel-november-2025・hoian-solo-travel-lantern-festival-2025：ビザ免除の条件（残存6か月＋出国航空券、延長不可）を追記。外務省の記載にない「入国カードを機内で配布」を入国審査の説明に、hoian の根拠不明の「電子入国申告」を削除。hochiminh の税関（酒類は22度以上1.5L、持ち込み禁止の「生鮮食品」→爆発物・骨董品、電子たばこ・加熱式たばこは2025/1/1から罰金対象、現金申告に1,500万ドンを追記）
- cambodia-siemreap-solo-travel-guide-2025：e-Arrival の「2025年1月から完全オンライン化」を、到着7日前から arrival.gov.kh／アプリ CeA で提出、に修正
- boracay-solo-december-2025：「入国カードは機内で配布」→ eTravel（etravel.gov.ph）の事前登録が必要に修正。残存期間の注記を追加
- jakarta-bali-year-end-solo-guide-2025：All Indonesia の登録開始「到着2〜3日前」→「3日前」。「持込禁止品：タバコ200本以上・アルコール1リットル以上」は免税範囲の誤記のため、禁止品（違法薬物・武器・ポルノ）と免税範囲（紙巻き200本・酒類1L、超過分は廃棄。PMK 203/2017・82/2024、報道で確認）に分けた
- malaysia-solo-travel-kualalumpur-2025：MDAC の登録時期「フライト前またはフライト中」→「出発3日前から公式サイトで」（2か所）
- 7記事の見出しを「入国情報（2026年12月確認）」にし、lastmod を2026-12-25に。title・seoTitle・description は変更なし。修正件数：7記事・計18か所

### 確認結果
- `npm ci` → `npm run build` 成功。out/ で7記事の title と修正箇所を確認

## 2026-12-24：ガラパゴス国立公園の入島料（$100→$200、2024年8月改定）を4記事で公式情報に合わせて修正

### やったこと
- 次回候補の確認：「title・description に経験の主張が残る3記事」（florence・male-minimalist・year-end）は12/20のコミット 371772c で description を修正済みだったため次回候補から削除。ガラパゴス記事の title 等は description が11/29に変更されているため60日ルールで見送り（2027/1/28以降）。germany-christmas の泊数問題も title 変更を伴うため見送り。内部リンク（存在しない記事・draft・末尾スラッシュなし・孤立記事）は公開345本で0件
- ガラパゴス記事の確認中に、国立公園入場料が旧額の$100のままと判明。ガラパゴス国立公園局の公式ページ `https://galapagos.gob.ec/informacion-de-interes-para-la-llegada-a-las-islas/`（curl 可）で、**外国人12歳以上 US$200・12歳未満 US$100（2024年8月1日から）**、TCT は **US$20・キト／グアヤキルの空港で航空会社のチェックイン前に取得**（最長2か月滞在）を確認
- galapagos-solo-travel-december-2025：予算表の入島料 15,000円→31,400円（$200×157円）、総予算 398,000→414,400円、見出し・導入・まとめの「予算40万円」→「40万円台」、Day 1・入島手続きの$100→$200、TCTの取得タイミングを追記（5か所＋予算表）。title・seoTitle・description は変更なし
- ecuador-solo-travel-guide-2025：入島料 15,000円→33,000円（$200＋TCT $20、1USD=150円）、総予算・合計 500,000→518,000円、見出し「予算50万円台」、FAQ Q3 を約52万円の目安に、「機内でトランジットカード購入」（誤り）をキト空港で取得に修正、根拠のない「荷物検査手数料含む」を削除（6か所＋予算表）。title・description（「予算50万円」）は変更なし
- south-america-solo-travel-ranking-2025：「入場料100USD(約15,800円)」→「200USD(約32,000円、2024年8月改定)」（1か所）
- south-america-solo-travel-budget-guide-2026：表の「入場料15,000円」→「200USD（約3.2万円）」（1か所）
- lastmod を4記事とも2026-12-24に

### 確認結果
- `npm run build` 成功。out/ で4記事の title・修正箇所（$200、414,400円、518,000円、TCT）を確認

## 2026-12-23：中欧クリスマスマーケット記事の夜行列車の時刻と、ハンガリー記事の予算内訳の計算ずれを修正

### やったこと
- 対象：central-eastern-europe-christmas-market-solo-2025・hungary-solo-travel-guide-2025（2記事。いずれも前回変更は12/13で7日ルール外。次回候補から）
- 次回候補の rio（12/16変更）は7日ルール境界のため見送り。florence・male-minimalist・year-end・galapagos の title/description は12/24以降のため見送り
- 中欧記事：Day 3「19:00 夜行列車でブダペストへ（7時間）」→翌7:00着は所要が合わなかった。チェコ鉄道（ČD）の2027年版線区時刻表（002線、2026/12/13から有効）で Metropol（IC 577）プラハ本駅21:58発、ČD 公式の夜行列車ページで EN 477 ブダペスト・ニュガティ駅8:29着を確認し、Day 3 の発車時刻・Day 4 の到着時刻を修正。到着後の行程（ブダ城散策）を10:00開始に、チェックアウト後の過ごし方を1行追加
- ハンガリー記事：予算内訳の各項目の合計がカテゴリ額と合っていなかった（宿泊21,000 HUF×4泊＝約41,000円なのに38,000円、観光の内訳合計約18,000円なのに25,000円、食事の掛け算が「490円×5回＝2,200円」等、交通の内訳約6,750円なのに12,000円、雑費の内訳約5,730円なのに8,000円）。内訳どおりに宿泊41,000・観光18,000・交通7,000・雑費6,000円とし、食事は掛け算を直してカフェ代で22,000円に調整、差額を「予備費11,000円」として表に追加（総額200,000円は維持。title・description の「予算20万円」と整合）
- BKK の公式料金表に「7日間パス」がないため（12/23確認）、節約テクニックの「7日間パス 6,300 HUF」を1回券500 HUF（車内購入700 HUF）・10回券4,500 HUFに差し替え
- lastmod を両記事とも2026-12-23に。title・seoTitle・description は変更なし。修正件数：中欧3か所（時刻2・行程1）、ハンガリー 予算内訳1式＋交通パス1件

### 確認結果
- `npm run build` 成功。out/ で両記事の title・修正箇所（8:29到着、予備費、1回券）を確認

## 2026-12-22：ドイツ一人旅完全ガイドの予算内訳の崩れ（内訳合計40万円）とジャーマンレイルパス・入場料の誤りを公式情報で修正

### やったこと
- 対象：germany-solo-travel-complete-guide-2025（1記事。前回の変更は11/29で7日ルール外。次回候補から）
- 次回候補の ise-jingu（近鉄の大晦日終夜運転）は12/17に変更があり7日ルール対象のため見送り
- 予算：「総予算300,000円（6泊8日）」に対し内訳の合計は40万円で、クリスマスマーケットを食事（3万円）と観光（2.5万円）で二重計上していた。行程どおり現地7泊で積み上げ直し、H2 を「予算の詳細内訳（現地7泊・目標30万円）」、総予算を「約355,000円」とし、30万円に収める節約例（ユース等8,000円/泊・食事・お土産で約303,000円）を追加。FAQ Q4 も合わせて修正
- ジャーマンレイルパス：「7日間 39,000円」→ 行程で鉄道を使うのは5日（Day 2・3・5・6・7）のため **Flexi 5日間・2等 €281（約49,700円）**。一次情報はドイツ鉄道の「German Rail Pass prices 2026」PDF（int.bahn.de/en/faq/cost-of-pass からリンク、2026/1/5から有効、curl で取得可）。「パス vs 個別購入（節約額16,000円）」は根拠がないため、早割とパスを比べて選ぶ説明に
- 入場料：ノイシュヴァンシュタイン城 €13 → **€21＋オンライン予約手数料€2.50**（neuschwanstein.de/englisch/tourist/admiss.htm「Admission fees 2026」、WebFetch で取得）。サンスーシ宮殿 €19 → **€14**（SPSG 公式、curl で取得可。2027年の sanssouci+ チケットは€24）
- ツェツィーリエンホーフ宮殿（入場料10€と記載）は SPSG 公式で「修復工事のため当面休館」と確認し、休館中・再開時期未定の記述に変更
- フランクフルトのクリスマスマーケット「世界最古」→「1393年の記録が残る、600年以上の歴史をもつ」（最古は諸説あり）
- 換算は記事内の1EUR≒177円に合わせた（実勢173.0円、ずれ2%）。lastmod を2026-12-22に
- title・description は60日ルール（11/17・11/18変更）のため変更せず。修正件数：予算内訳1式、料金4件（パス・城・宮殿2）、FAQ 1件、表現1件

### 確認結果
- `npm run build` 成功。out/ で title（変更なし）・dateModified=2026-12-22・PR表記・新しい予算内訳（約355,000円／節約版約303,000円）・パス料金・城と宮殿の料金・ツェツィーリエンホーフ休館の記述を確認
- netlify.toml は変更なし

## 2026-12-21（定例）：ウィーン関連2記事の入場料・交通費を公式情報で更新

- 次回候補「ウィーン関連記事の残り」に対応。各施設の公式サイトで2026年12月21日時点の料金を確認
- vienna-christmas-market-solo-2025：ベルヴェデーレ「4€」→上宮23€、ウィーンカード72時間「21€」→37€。予算表（交通47€・観光78€・合計159,400円／977€）を再計算。Q12の「50€以上節約」など根拠のない節約額を、カードと交通券の選び方の説明に変更。最終更新日を更新
- austria-solo-travel-guide-2025：ベルヴェデーレ上宮17→23 EUR・上宮＋下宮25→32 EUR、美術史美術館21→22 EUR（オンライン。窓口24 EUR、2026/9/8から時間指定制）、ホーエンザルツブルク要塞13.50→15.50 EUR（ケーブルカー込みベーシック）、モーツァルト生家12→18 EUR、CAT「16分・12 EUR」→約21分・14.90 EUR（CAT by bus 運行中）、空港バス8→11 EUR。観光費38,500円・総予算253,500円に再計算。最終更新日を更新
- 修正：2記事・約20か所。title・seoTitle・description は変更なし。lastmod を2026-12-21に
- 確認：`npm run build` 成功、out/ で2記事の料金・予算表・PR表記を確認。netlify.toml は変更なし

## 2026-12-20（定例）：内部リンクのアンカー文とリンク先の食い違いを修正

- 次回候補「誤った内部リンクのアンカー」の続き。7日ルール対象外の公開記事の内部リンク約2,470件で、アンカー文のカタカナ語・地名がリンク先の title に含まれないものを抽出し、目視で判定
- 修正（5記事・各1か所。title・seoTitle・description・lastmod は変更なし）：
  - nhatrang-female-solo-december-2025：「ホーチミン」→ solo-travel-guide-2025（初心者ガイド）を hochiminh-solo-travel-november-2025 に
  - maldives-solo-travel-2025：「ビーチリゾート一人旅ガイド」→ 宿選びガイドを、「海・離島の一人旅ガイド」→ summer-beach-island-solo-travel-2026 に
  - poland-solo-travel-guide-2025：「クラクフの隠れた魅力」→ 国内穴場記事のリンクを外した（該当記事なし）
  - portugal-solo-travel-guide-2025：関連記事「スペイン・パリ一人旅完全ガイド」（リンク先はパリ記事）のアンカーを「パリ一人旅完全ガイド」に
  - tainan-solo-gourmet-guide-2025：「台湾一人旅持ち物完全ガイド」→ 汎用の持ち物記事を taiwan-solo-travel-packing-guide-2025 に
- 確認：`npm run build` 成功、out/ で5記事のリンク・title（変更なし）・PR表記を確認。netlify.toml は変更なし

## 2026-12-20（オーナー依頼：Search Console 12か月分の分析と改善）

- 表示回数は12/15まで約350〜490/日、12/16〜18は約170〜200/日に低下。Googleの12月コアアップデート（12/2開始・最大3週間）の展開中
- 確認できない権威づけ・統計を39記事で修正：「認定心理士監修」「セブ島在住5年」「100軒以上訪問」「200回以上の一人旅」「トリフレ調査78%」「警察庁統計68%」、ポケットWi-Fi記事の通信速度「実測値」など
- solo-travel-loneliness-guide-2025：架空の出典欄を削除、相談窓口の番号・受付時間を厚労省・外務省のページで確認して修正（いのちの電話は24時間ではない）。「14選」に変更
- トルコ2記事の役割を分離：turkey-solo-travel-guide-2025 は費用・モデルコース、turkey-safety-female-guide-2026 は治安。危険情報は12/20に外務省で再確認
- cancun に seoTitle を追加（「2026年11月最新」を外した）。誤リンク2件（ソウル・金沢）を修正。404だった旧コロンビア記事URLに301を追加
- 今回変更した記事は12/27まで7日ルール、title・description を変えた記事は2027/2/18まで60日ルールの対象
- **書かないこと**：調査名・人数・割合・監修者・編集部の経験年数や訪問回数は、一次情報で確認できない限り書かない
- 次回候補：(1) 12か月間検索表示ゼロの記事が129本（公開344本中。新しい記事を含む）。重複の多い「持ち物」「食事」「初心者」「予算・節約」系の統合を、コアアップデート完了後に検討 (2) turkey-solo-travel-guide-2025 の予算表は現地物価が古い可能性（「中級ホテル100-500TRY」等は削除済み）

## 2026-12-19：大阪・神戸週末記事の予算の矛盾を解消（新幹線運賃を公式料金で修正、3.5万円に収まる夜行バス案を追加）

- 対象：weekend-solo-travel-osaka-kobe-2025（1記事）
- 問題：予算表の交通費「往復15,000円（新幹線自由席・金券ショップ利用、片道約7,500円）」が、同記事の参照欄「自由席 片道13,870円」と矛盾。食事「5,500円」も内訳（9,000円）と不一致。節約テクニックの「回数券のバラ売りで2,000円安い」「EXこだまファミリー早特」は、スマートEXの現行商品一覧（`https://smart-ex.jp/product/`）に存在しない
- 一次情報（2026-12-19確認）：スマートEXの料金PDF＝東京⇔新大阪 EX早特21（のぞみ指定席）12,980円（2026/3/13乗車分から）、EX早特7（ひかり・こだま指定席）12,490円、スマートEX自由席13,870円。EX U22割は2027/3/31乗車分まで。JRバス関東の時刻表と高速バスネット＝2027/1/15（金）東京→大阪の青春エコドリーム 7,200〜8,200円・グランドリーム 8,200〜10,000円、1/17（日）大阪→東京の青春エコドリーム 4,000〜5,800円
- 修正内容（8か所）：①予算見出し・総額を「新幹線で行く基本プラン 約5万円（49,960円）」に、交通費をEX早特21の往復25,960円に、食事を9,000円、雑費を1,000円に（合計と内訳を一致させた）②「総額3.5万円以内に収めるなら：往復夜行バス（ホテル1泊＋車中2泊）」の節と表（約30,200〜33,000円）を追加 ③節約テクニックの回数券・EXこだまファミリー早特を、EX早特21/7・学割（乗車券のみ2割引）・EX U22割に差し替え ④学割「20%OFF」を乗車券のみと明記 ⑤導入文・Q2・まとめの「予算35,000円」を新幹線/夜行バスの両案に ⑥Day1の「新幹線自由席で」を「新幹線で」に ⑦参照欄にEX早特21の料金を追記 ⑧lastmod を2026-12-19に
- title・description は60日ルール（title 11/14、description 11/19変更）のため据え置き。夜行バス案で「予算3.5万円」は成立する
- 確認：`npm run build` 成功、out/ で該当ページの本文・表を確認

## 2026-12-18：バンクーバー2記事の公共交通運賃（DayPass・カナダライン・空港追加料金）を TransLink 公式で更新

### やったこと
- 次回候補の weekend-solo-travel-osaka-kobe-2025 は12/11の変更が `git log --since="7 days ago"` に含まれるため見送り。次回候補のバンクーバー記事（12/9以降未変更）を対応
- TransLink 公式（2026年12月18日取得）：DayPass 大人12.55 CAD（全ゾーン）、タッチ決済 1ゾーン3.50／2ゾーン5.10 CAD、平日18:30以降と土日祝は全線1ゾーン、空港（YVR・Sea Island Centre・Templeton）発は追加料金6.50 CAD（空港行きはなし、空港駅で買うDayPassにも加算）
- vancouver-solo-travel-3nights-4days-budget-200k-2025：DayPass「約¥1,600」→12.55 CAD（約¥1,400）を5か所、空港→ダウンタウン「約¥1,100」→11.60 CAD（約¥1,300、時間帯別・空港行き5.10 CADも記載）。交通費8,000円の枠内に収まるため予算表の合計は据え置き
- vancouver-winter-solo-christmas-cafe-guide-2025：「コンパスカード1日券 11.25 CAD」→DayPass 12.55 CAD（3か所）、「空港⇔市内 10.75 CAD×2」→空港発11.60 CAD・空港行き5.10 CAD（3か所）。交通費8,000円の内訳を再計算（合計は据え置き）。記事内の円換算は記事のレート1 CAD=108円。末尾の最終更新日を12/18に
- 2記事の lastmod を2026-12-18に。title・seoTitle・description は変更なし
- 計2記事・約11か所

### 確認結果
- `npm run build` 成功。out/ で2記事の title（変更なし）・dateModified=2026-12-18・PR表記・更新後の運賃を確認
- netlify.toml は変更なし

## 2026-12-17：為替レートの点検（閾値8%超えの7記事を更新）

### やったこと
- 次回候補のチェンライ花祭りの会期は chiangraicity.go.th/news（12/17取得）に新しい発表がなく、12/10以降の変更なし（記事は据え置き）。なお12月中旬はチェンライでも王室葬儀（พระราชพิธีถวายพระเพลิงพระบรมศพ）関連の行事が続いている
- 内部リンクを全記事で走査（存在しない記事・draft記事・末尾スラッシュなし・孤立記事）→ 0件
- 為替：公開記事の「1<通貨>=○円」表記292件を open.er-api.com と fawazahmed0/currency-api（12/16〜17）で比較。8%以上ずれていた記事を更新（いずれも7日ルール対象外、title・seoTitle・description は変更なし）
  - korea-female-solo-travel-2025・korea-male-solo-travel-2025：1KRW＝0.11円 → 約0.12円（実勢0.1197円）。為替欄の換算を再計算し、本文は0.11円で試算している旨を注記。女性記事の本文「昨年よりもウォン安が進み、韓国旅行がしやすいレート」（現在はウォン高方向）を削除
  - solo-travel-recommended-countries-2025：為替レート情報（USD・EUR・TWD・KRW・SGD・THB・VND）を12/17時点に更新、予算表は作成時レートで試算と注記
  - melbourne-solo-travel-guide-2025：1 AUD≒113円 → 約104円（本文の換算は110.5円で、ずれ6%）。為替欄の換算を再計算
  - jordan-solo-travel-guide-2025：1 JOD＝210円 → 約229円。為替欄の換算を再計算、本文は210円で試算と注記
  - colombia-female-solo-travel-guide-2025・colombia-medellin-solo-female-complete-guide-2026：注記の「2026年10月 1COP≒0.050円」→ 12月の約0.046円（USDも158→162円）に更新し、上振れ幅（4割→3割、3割→2割）を修正
  - 各記事の lastmod と末尾の最終更新日を2026-12-17に（solo-travel-recommended-countries は末尾の最終更新日2025-09-25を記事全体未確認のため据え置き）
- 計7記事

### 確認結果
- `npm run build` 成功。out/ で7記事の title（変更なし）・dateModified=2026-12-17・PR表記・更新後の為替欄を確認
- netlify.toml は変更なし

## 2026-12-16：リオ記事のコルコバード登山電車・キリスト像・シュガーローフのロープウェイ料金を公式情報で修正

### やったこと
- 次回候補のバンクーバー冬記事は12/9変更で7日ルール対象のため見送り、次回候補のリオ記事（12/7以降未変更）を対応
- rio-de-janeiro-solo-travel-2025（title・seoTitle・description は変更なし）
  - 登山電車「往復90 BRL」＋キリスト像「入場料80 BRL」→ 公式（tremdocorcovado.rio、curl で取得）の大人 R$139（往復乗車＋キリスト像エリア入場込み、当日料金・日により変動）。入場料は「チケットに含まれる」に修正（別料金としていたのは誤り）
  - 公式バン「往復70 BRL」→ 料金は公式で取得できず、往復＋入場込み・3つの乗り場（paineirascorcovado.com.br で確認）を記載し、料金は公式サイトで確認とした
  - ロープウェイ「往復140 BRL」→ 公式（bondinho.com.br/en/ingresso-bondinho）の「R$210〜」（2区間の往復＋公園利用込み）
  - 「8:30開場直後」→ 公式の営業時間（8:00〜）に合わせ「朝8時台の早い便」
  - lastmod・末尾の最終更新日を2026-12-16に。円換算は記事の1 BRL≒28円
- 計1記事・5か所。関連記事（rio 3泊5日は draft、south-america-ranking・budget-guide は該当料金の記載なし）は変更なし

### 確認結果
- `npm run build` 成功。out/ で title（変更なし）・dateModified=2026-12-16・PR表記・更新後の本文（139 BRL・210 BRL）を確認
- netlify.toml は変更なし

## 2026-12-15：伊勢神宮記事の年末年始の参拝時間・交通規制を2026-27年の公式発表で更新

### やったこと
- 次回候補の伊勢神宮の年末年始を再確認 → 神宮公式（isejingu.or.jp/topics/wvljw9wc.html、2026/12/11掲載「初詣のご案内と交通規制」）で発表済みを確認
- ise-jingu-solo-travel-winter-2027（11/17公開以降は未変更。title・seoTitle・description は変更なし）
  - 「2026年末〜2027年正月の参拝時間は未発表」を、公式の参拝時間表（12/31 5時〜終日、1/1〜3 終日、1/4 0時〜20時、1/5・6 5時〜20時、1/7以降 5時〜18時）に置き換え。前回より終夜参拝が1日短い（前回は1/5 20時まで）ことと、大篝火の規模縮小を追記
  - 交通規制の表を「前回の例」から2026-27年版に更新（らくらく伊勢もうで 2026/12/7掲載の交通案内図PDF〔画像〕を目視で確認）。おはらい町通りと国道23号を分け、12/26〜30の規制と1/9〜31の土日祝を反映
  - パーク＆バスライドを2027年1/1〜4・10（9〜16時、1台1,000円、帰り便18:30まで）に更新、混雑予想日（12/31〜1/4、1/9〜11）を追記
  - FAQ Q2・まとめの「未発表」を更新。近鉄の終夜運転は未確認のため「近鉄の発表で確認を」の表現に
  - lastmod を2026-12-15に（冒頭の情報確認日は記事全体を再確認していないため据え置き、該当段落に確認日を記載）
- 計1記事・6か所

### 確認結果
- `npm run build` 成功。out/ で title（変更なし）・dateModified=2026-12-15・PR表記・更新後の本文（1月4日午後8時・パーク＆バスライド）を確認
- netlify.toml は変更なし

## 2026-12-14：ウィーン関連3記事のシェーンブルン宮殿・CATの料金を公式情報で更新、プラハのクリスマスマーケット公式リンクを修正

- **europe-year-end-solo-7days-2025**：CAT「16分・12ユーロ」→ 公式（cityairporttrain.com の料金表）で約21分・片道14.90ユーロ、2027年10月31日ごろまでは専用バス「CAT by bus」で運行・市内側乗り場 Marxergasse 1b を追記。シェーンブルン宮殿「22ユーロ」→ 公式（schoenbrunn.at）の State Apartments 30ユーロ／Palace Ticket 42ユーロ。予算表の観光を72€→80€（13,000→14,500円）、合計210,000→211,500円・1,165€→1,173€、本文の観光内訳（12,000→14,400円）も修正。プラハのリンク（トップへ転送されていた /en/christmas）を `https://prague.eu/en/christmas-markets/`（title「Christmas Markets | Prague City Tourism」を確認）に修正。プラハ城250 CZK は hrad.cz が403で今回も未確認・据え置き
- **vienna-christmas-market-solo-2025**：CAT（16分・12€）とシェーンブルン（20€・グランドツアー）を同様に更新。予算の観光 8,000円（49€）→9,600円（59€）、合計152,000→153,600円・932€→942€
- **austria-solo-travel-guide-2025**：シェーンブルン「グランドツアー22 EUR／インペリアルツアー16 EUR」→ Palace Ticket 42 EUR／State Apartments 30 EUR。予算の観光35,000→36,000円、合計250,000→約251,000円（title「予算25万円」は維持）
- 円換算は各記事の既存レート（177円／163円／173円）を使用。12/14の実勢は1EUR=174.1円で、いずれも閾値8%未満
- 修正：3記事（lastmod を2026-12-14に）。title・seoTitle・description は変更なし。`npm run build` 成功、out/ で3ページの title・本文・リンクを確認

## 2026-12-13：中欧クリスマスマーケット記事・ハンガリー記事の入場料・交通費を公式料金で更新、為替の円換算を再計算

- 対象（2本）：central-eastern-europe-christmas-market-solo-2025、hungary-solo-travel-guide-2025
- 公式で確認した料金（12/13時点）：
  - セーチェーニ温泉（szechenyibath.hu/en/prices）：ロッカー付き1日券 平日13,200 Ft・金土日14,800 Ft・祝日/繁忙期15,800 Ft。タオル等のレンタルなし（販売 タオル6,900 Ft・水着6,300 Ft）。記事の「6,000 HUF」「10,500 HUF」「レンタル各2,000 HUF」を修正
  - マーチャーシュ教会（matyas-templom.hu/en/buy-tickets/）：大人3,400 Ft（記事は2,000／2,500 HUF）
  - BKK（bkk.hu）：空港バス100E 2,500 Ft、24時間券2,750 Ft、72時間券5,750 Ft（記事は2,200／2,500／5,500、予算内訳では72時間パス10,500 HUF）
  - シシィ博物館（sisimuseum-hofburg.at）：1日券 大人€27（記事は「ホーフブルク王宮 €15」）
  - CAT（cityairporttrain.com）：現在は専用バス「CAT by bus」で運行（2027年10月31日ごろまで、約21分）、片道€14.90（記事は「16分・€12」）
- 事実の誤り：プラハのヴィシェフラドを「ドナウ川沿い」としていた2か所をヴルタヴァ（モルダウ）川に修正
- 為替：中欧記事の CZK（記事6.5円→実勢7.11円、+9%）・HUF（0.4円→0.473円、+18%）が閾値超のため、本文の円換算をすべて1EUR≒174円・1CZK≒7.1円・1HUF≒0.47円で再計算（EUR は+7%で閾値未満だが、同じ記事内でレートが混在しないよう合わせた）。末尾の為替欄・最終更新日（2025年11月22日→2026年12月13日）・予算表の「2025年11月時点」・tags の「2025年12月」も更新。観光・入場料を12,000円→17,000円、合計を約155,000円に。ハンガリー記事は1HUF=0.49円（ずれ-3.5%）のため記事のレートで換算
- 修正件数：中欧記事 約30か所、ハンガリー記事 10か所。2本とも lastmod を2026-12-13に
- 確認：`npm run build` 成功、out/ で2記事の title と修正箇所の表示を確認
- 未対応：europe-year-end-solo-7days-2025 の CAT「16分・12ユーロ」（12/6変更のため7日ルール）→次回候補へ

## 2026-12-12：ドイツのクリスマスマーケット記事の鉄道料金（ジャーマンレイルパス4日間€60）の誤りを公式料金で修正し、予算表を再計算

- 対象：germany-christmas-market-solo-travel-2025（1記事。前回の変更は12/4で7日ルール外）
- 誤り：予算表・本文・FAQ Q9 の「ジャーマンレイルパス4日間（2等）€60（9,900円）」。公式の2026年料金表（int.bahn.de の PDF「German Rail Pass prices 2026」、2026/1/5から有効）では Flexi 4日間・2等・大人 **€254**、5日間 **€281**。さらに行程で鉄道を使うのは Day 2〜6 の5日間で、4日間パスでは足りない
- 修正：都市間の鉄道を「ICE 3区間を早割 Sparpreis（€21.99〜、Super Sparpreis €6.99〜。bahn.de の Sparpreise ページ、2026年12月時点）＋ローテンブルク・フュッセン日帰りはバイエルン・チケット（1人€34、bahn.de、2026年11月時点）×2」に組み替え、最安の目安 €134（22,110円）で計算。全区間パスの場合（€281、約46,400円）も併記。観光・入場料を€10→€30（ノイシュヴァンシュタイン城€21＋予約手数料€2.50を反映）
- 合計：152,000円（921€）→ 約168,000円〜（1,015€〜）。H2「予算15万円の詳細内訳」→「予算の詳細内訳（5泊7日・目標15万円）」、導入・FAQ Q2・まとめの「予算15万円で実現」を試算に合わせて修正（パスなら約19万円と明記）。節約テクニック2、Day 2〜5の移動の「ジャーマンレイルパス利用」を早割・バイエルン・チケットに。まとめの「2025年の冬」→「この冬」。lastmod と末尾の最終更新日を2026-12-12に
- title・seoTitle・description は60日ルールのため変更せず（次回候補へ）。為替（1EUR=165円）は実勢174.1円とのずれ5.5%で据え置き
- 他記事のジャーマンレイルパスの料金を検索し、germany-solo-travel-complete-guide-2025 に同種の誤りと予算合計の崩れを発見（次回候補へ）
- 確認：`npm run build` 成功。out/ で title・予算表・鉄道の節・FAQ Q9 の表示を確認

## 2026-12-11：外部リンク切れの点検（公開記事の外部URL 564件）と、移転した公式サイト6記事のリンク修正、大阪周遊パスの料金を2026年度版に更新

### やったこと
- 公開記事の外部URL（アフィリエイト・画像を除く564件）を curl で走査。404・ソフト404・別ページへの転送を確認
- 明確なリンク切れ1件：weekend-solo-travel-osaka-kobe-2025 の「大阪周遊パス公式」osaka-info.jp/osp/（404ページへ転送）→ 公式の osaka-amazing-pass.com/ に差し替え。あわせて同記事の古い料金を一次情報で修正
  - 大阪周遊パス：「2日券2,800円」→ 2026年度版 1day 3,500円／2day 5,000円（大人のみ、QRコード乗車券。スルッとKANSAI協議会 2026/3/5 の発表資料 s260305.pdf）。予算表の現地交通費（3,000円）は都度払い前提の説明に改め、パスは施設を多く回る日に検討する書き方に
  - 梅田スカイビル空中庭園展望台：1,500円 → 大人2,000円（skybldg.co.jp の料金表）
  - 大阪城天守閣：600円 → 大人1,200円（大阪観光局 osaka-info.jp のスポットページ）
  - lastmod を2026-12-11に（末尾の最終更新日・予算表の「2026-07-25時点」は記事全体を再確認していないため据え置き）
- 移転済みの公式サイトのリンクを新URLに（旧URLは転送で到達するが、転送先が別ドメイン・別運営表記のもの）：
  - hiroshima-miyajima-solo-2nights-3days-2026：hiroshima-navi.or.jp → dive-hiroshima.com（「【公式】Dive! Hiroshima」）
  - sanfrancisco-winter-solo-travel-guide-2025：alcatrazcruises.com → alcatrazcitycruises.com（City Cruises、Official Provider）
  - kanazawa-solo-1night-2days-winter-2026・kanazawa-solo-2nights-3days-winter-2025：兼六園 pref.ishikawa.jp/siro-niwa/kenrokuen/ → shiro-niwa.pref.ishikawa.lg.jp/kenrokuen-garden/（石川県金沢城・兼六園管理事務所）
  - geneva-solo-travel-guide-2026：国連欧州本部 unog.ch → ungeneva.org/en
- 計6記事・約12か所。title・seoTitle・description は変更なし。7日以内に変更した記事は対象外（europe-year-end のプラハのリンクは次回候補へ）

### 確認結果
- `npm run build` 成功。out/ で6記事の新URLを確認、旧URL（osaka-info.jp/osp）は0件。大阪記事の title（変更なし）・dateModified=2026-12-11・PR表記・更新後の本文（2day 5,000円・大人1,200円・大人2,000円）を確認
- netlify.toml は変更なし

## 2026-12-10：チェンライ記事の花祭り（第23回チェンライ・ドークマイガーム）の2026-27年の会期を公式発表で更新

### やったこと
- 次回候補の伊勢神宮の年末年始を神宮公式で再確認 → 発表なしのため変更なし
- chiang-rai-solo-travel-winter-2027（11/8公開以降は未変更。title・seoTitle・description は変更なし）：「2026〜2027年シーズンの日程は公式発表が見つかりませんでした」を更新
  - チェンライ市（chiangraicity.go.th、curl で取得）の記事（2026/12/5掲載、12/4の県・市の記者会見）で、第23回は2026/12/29〜2027/2/15、会場はハートナコン・チェンライ公園と確認
  - 期間中の行事（12/29開会式、12/30花の托鉢、12/31時計塔の年越し音楽イベント、2027/1/1仏像巡行、1〜2月毎週土曜の Music in the Park）を追記
  - 同市の12/8の記事の見出しは終了日を「1月15日」としており食い違うため、その旨と出発前の確認を促す一文を入れた
  - lastmod を2026-12-10に（冒頭の情報確認日は記事全体を再確認していないため据え置き、該当段落に確認日を記載）
- 計1記事・1か所（段落の書き換え）

### 確認結果
- `npm run build` 成功。out/ で title（変更なし）・dateModified=2026-12-10・PR表記・更新後の本文（2027年2月15日・Music in the Park）を確認
- netlify.toml は変更なし

## 2026-12-09：バンクーバー2記事のキャピラノ吊り橋（キャニオンライト）の料金・開催期間を2026年の公式情報で修正

### やったこと
- 次回候補「バンクーバー冬記事の残り」のキャピラノ吊り橋を、公式サイト（capbridge.com の events/canyon-lights・tickets-and-hours・shuttle-schedule、curl で取得）で確認
  - 2026-27年のキャニオンライト：2026/11/20〜2027/1/10、11:00〜22:00（最終入園21:00）、12/25休園、入場料に含まれる。大人の窓口料金79.95 CAD（別途GST 5%、オンライン購入は割引あり、入園時間枠の指定制）
- vancouver-winter-solo-christmas-cafe-guide-2025：
  - 入場料 69.95 CAD（約7,555円）→ 79.95 CAD（約8,635円、1 CAD=108円の記事内レートのまま）。予算内訳の「その他」を4,745円にして観光費15,000円は据え置き
  - 開催期間「11月下旬〜1月上旬」・「100万個のLED」（公式は millions of lights）を2026-27年の期間・時間・休園日に修正
  - Day 2 の行程「10:00-14:00 キャピラノ」は開園前かつイルミネーションの点灯前だったため、グランビルアイランド（10:00-12:00）→ 昼食 Go Fish（12:00-13:00）→ キャピラノ（15:00-19:30）の順に組み替え
  - lastmod・末尾の最終更新日を2026-12-09に
- vancouver-solo-travel-3nights-4days-budget-200k-2025：キャピラノの入場料「約8,000円」→ 約9,300円（79.95 CAD＋GST、記事内レート111円）。観光費を16,400円、通信・雑費を4,830円にして総額20万円は据え置き。冬のライトアップの説明にキャニオンライトの2026-27年の期間を追記。lastmod を2026-12-09に
- 為替（CAD）は実勢112.7円（open.er-api.com・currency-api）で、両記事のレート（108円・111円）とのずれは8%未満のため据え置き
- 計2記事・約12か所。title・seoTitle・description は変更なし

### 確認結果
- `npm run build` 成功。out/ で2記事の title（変更なし）・dateModified=2026-12-09・PR表記・更新後の本文（79.95 CAD・2027年1月10日・15:00-19:30・約9,300円・16,400）を確認
- netlify.toml は変更なし

## 2026-12-08：国内クリスマス・イルミネーション記事の残り6会場を2026年の公式情報で確認・修正

### やったこと
- christmas-solo-travel-domestic-illumination-2026（11/30以降は未変更。title・seoTitle・description は変更なし）：情報確認日が10/1のままだった6会場を各公式サイト（curl で取得）で確認
  - 一致を確認：札幌（大通会場 11/20〜12/25、駅前通会場〜2027/2/11、ミュンヘン・クリスマス市 11/20〜12/25）、函館（12/1〜12/25、毎日18時の花火）、横浜赤レンガ（11/20〜12/25、通常500円・特定日1,000円、優先2,000〜2,500円、12/5以降11-22時）、あしかが（2026/10/17〜2027/2/14、クリスマスファンタジーは11月下旬〜12月下旬）、なばなの里（10/17〜2027/5/31、通常2,700〜3,200円）、神戸ルミナリエ（第32回 2027/1/29〜2/7）
  - 修正：あしかがフラワーパークの入園料「大人1,400円目安」→夜の部大人1,500円（公式）。点灯時間16:30〜20:30（土日祝21時）と12/31休園を追記
  - なばなの里：「12/23〜25は特別料金で割高」を、15時からの特別営業・5,500円の日付指定前売り券（2,000円分の金券込み）が必要・コンビニ券不可に具体化。2027/1/6・7のメンテナンス休業を追記
  - 札幌：点灯時間16:30〜22:00、12/23〜25は24時まで延長（公式の会場ページ）、ミュンヘン・クリスマス市の営業時間11:00〜21:00を追記
  - 情報確認日・lastmod を2026-12-08に
- 計1記事・約9か所

### 確認結果
- `npm run build` 成功。out/ で title（変更なし）・dateModified=2026-12-08・PR表記・更新後の本文（大人1,500円・5,500円の日付指定前売り券・24:00まで・1月6日・7日）を確認
- netlify.toml は変更なし

## 2026-12-07：リオ記事の為替換算・地下鉄運賃・危険情報を最新化

### やったこと
- 内部リンクを点検（存在しない記事・draft へのリンク、末尾スラッシュなし、孤立記事）。問題0件
- rio-de-janeiro-solo-travel-2025（11/29の一括修正以降は未変更。title・seoTitle・description は変更なし）：
  - 為替：本文の円換算1 BRL≒26円が実勢28.2円（open.er-api.com 28.21円・currency-api 28.24円）と+8.5%ずれていたため、BRL建ての価格を基準に48か所の円換算を1 BRL≒28円で再計算。予算表（宿泊59,000円・現地ツアー26,000円・食事30,000円・交通11,000円・雑費9,000円）と総予算を約305,000円に更新（航空券170,000円は円建てのため据え置き）。参照欄のレートを1 BRL≒28.2円（12/7時点）に
  - 地下鉄：MetrôRio 公式（metrorio.com.br/como-pagar/meios-e-tarifas）の運賃は1回 R$7.90（2025年から据え置き）。本文の「1回券5 BRL」「1回¥130程度」を7.90 BRL（約220円）に修正。公式に案内のない「DayPass（1日乗車券）」を、1回券・Giroカード（デポジットR$4）・Visa/Eloのタッチ決済に置き換え
  - 危険情報：外務省（ブラジル、2026年2月20日発出）で大リオ圏はレベル1と確認。導入の「2025年9月現在」・参照欄の「2026年9月現在」を確認日つきの表記に
  - FAQ Q2 の「予算内に収まりました」（確認できない一人称の体験）を「約30万円に収まる計算です」に
  - lastmod・末尾の最終更新日を2026-12-07に
- rio-de-janeiro-solo-travel-3nights-5days-2026 は draft（統合済み）のため変更しない
- 計1記事・約55か所

### 確認結果
- `npm run build` 成功。out/ で title（変更なし）・dateModified=2026-12-07・PR表記・更新後の本文（7.90 BRL（約220円）・約305,000円・大リオ圏はレベル1）を確認。DayPass の記述は消えた
- netlify.toml は変更なし

## 2026-12-06：年末年始ヨーロッパ7日間記事ほか3記事のクリスマスマーケット日程を2026年の公式情報に更新

### やったこと
- 開催中のシーズンに前年の日程・誤った情報を載せているのは事実の誤りとして対応（次回候補の残り4記事）。各公式サイトを curl で取得して2026年の日程を確認
- europe-year-end-solo-7days-2025（年末年始直前の記事）：
  - 「2026-2027年クリスマスマーケット最新スケジュール」が2025年の日程のままだったのを更新。ウィーン市庁舎前 2026/11/13〜12/26・10-22時（12/24は18:30まで、christkindlmarkt.at。旧記載「18:00まで」）、シェーンブルン宮殿前 11/6〜2027/1/6（12/25以降10-19時）を追記、プラハ 11/28〜2027/1/6・10-22時（prague.eu）、ブダペスト ヴルシュマルティ広場 11/13〜12/31・日-木11-21時/金土11-22時、手工芸品の屋台は12/28まで、12/31は翌3時まで（vorosmartyclassicxmas.hu。旧記載「1月1日まで・10:00-20:00・12/31は24:00まで」は誤り）
  - Day 2 の「市庁舎前クリスマスマーケット」は、記事の想定日程（12/26〜1/3の9連休）では Day 2 が12/27で終了後になるため、12/27以降はシェーンブルン宮殿前のマーケットへ行くよう修正
  - 「12月26日以降 クリスマスマーケットは継続」「12月31日 クリスマスマーケット:特別営業」を会場ごとの実際の期間に修正
  - FAQ Q5「ウィーンとプラハはユーロ」は誤り（チェコはチェココルナ）。両替の目安にコルナを追加
  - 為替（1EUR=180円・1CZK≒7.28円・1HUF=0.5円）は実勢（174円・7.14円・0.47円、open.er-api.com）とのずれが8%未満で据え置き
- central-europe-prague-budapest-train-solo-travel-2025：導入・まとめの「2025年11月は」を年の入らない表現に、FAQ Q8 に2026年のプラハ・ブダペストの開催期間を追記
- slovenia-croatia-winter-solo-2025：FAQ Q6 にアドベント・イン・ザグレブの2026-27年の期間（2026/11/28〜2027/1/7、adventzagreb.com）を追記
- europe-rail-solo-travel-december-2025：まとめの「2025年12月、」を「この冬、」に（「開催期間：11月下旬～12月24日／一部は年末まで継続（ウィーンなど）」は一般論として正しいため据え置き）
- 計4記事・約11か所。title・seoTitle・description は変更なし。4記事の lastmod を 2026-12-06 に更新。末尾の最終更新日は記事全体を再確認していないため据え置き

### 確認結果
- `npm run build` 成功。out/ で4記事の title（変更なし）・dateModified=2026-12-06・PR表記・更新後の本文（2026年11月13日〜12月26日・シェーンブルン宮殿前・チェココルナ・翌3:00まで・2027年1月7日 等）を確認。europe-year-end の「2025年11月」は予算表の時点表記のみ
- netlify.toml は変更なし

## 2026-12-05：中欧3都市・バルト三国のクリスマスマーケット記事の開催期間を2026年の公式情報に更新

### やったこと
- 開催中のシーズンに前年の日程を載せているのは事実の誤りとして、7日ルール（オーナーの一括修正11/29）の例外で対応（12/4の germany 記事と同じ扱い）
- central-eastern-europe-christmas-market-solo-2025：各公式サイト（curl で取得）で2026年の日程・営業時間を確認して更新
  - プラハ 旧市街広場・ヴァーツラフ広場：2026/11/28〜2027/1/6、10:00-22:00（trhypraha.cz・prague.eu）
  - ブダペスト ヴルシュマルティ広場：11/13〜12/31（手工芸品の屋台と子ども列車は12/28まで、12/31は年越しイベントで翌3時まで）、日-木11-21時・金土11-22時、12/24は10-14時、12/25・26は11-18時（vorosmartyclassicxmas.hu）。旧記載「1月上旬まで」は誤り
  - 聖イシュトヴァーン大聖堂前（Advent Bazilika）：11/13〜2027/1/1、日-木11-22時・金土11-23時（adventbazilika.hu）
  - ウィーン 市庁舎前：11/13〜12/26、毎日10-22時（12/24は18:30まで）。シェーンブルン：11/6〜2027/1/6、12/23まで10-21時・12/24は16時・12/25以降19時まで（旧記載「12月26日まで・11:00-21:00」は誤り）
  - Day 7 の「8:00-11:00 市庁舎前マーケット」は開場前のため 10:00-11:30 に修正
  - FAQ Q5「クリスマス当日はほとんどのクリスマスマーケットが休業」は誤り（プラハ・シェーンブルンは1/6まで、ヴルシュマルティは12/25・26も営業）のため書き換え
  - 導入の「2025年最新」、まとめの「2025年12月」を修正。開催情報の節に確認日（2026年12月5日）の注記を追加。計約14か所
- baltic-states-solo-november-christmas-2025：タリン 11/20〜2027/1/6（Visit Estonia）、リガ 11/27〜2027/1/3（Live Riga、主催 vzt.lv で11/27開幕を確認）、ヴィリニュス 11/28〜12/27（Go Vilnius の2026年8月の発表）に更新。「2025年11月は3都市のマーケットが同時開催」を、2026年は11/28以降と修正し、モデルコースなら11/24以降の出発で3都市とも間に合う旨を注記。計約7か所
- 計2記事・約21か所。title・seoTitle・description は変更なし。2記事の lastmod を 2026-12-05 に更新。末尾の最終更新日は料金などを再確認していないため据え置き

### 確認結果
- `npm run build` 成功。out/ で2記事の title（変更なし）・dateModified=2026-12-05・PR表記・更新後の本文（2026年11月13日〜、11月20日〜2027年1月6日 等）を確認。本文の「2025年11月」の開催期間は消えた（残るのは公開日・末尾の最終更新日・予算表の時点表記）
- netlify.toml は変更なし

## 2026-12-04：ドイツのクリスマスマーケット記事の開催期間・営業時間を2026年の公式情報に更新

### やったこと
- germany-christmas-market-solo-travel-2025：4会場の開催期間が2025年のまま、営業時間も誤りがあったため、各公式サイト（curl で取得）で2026年の情報を確認して更新。7日以内の変更はオーナーの一括修正（11/29）のみだが、開催中のシーズンに前年の日程を載せているのは事実の誤りとして対応
  - フランクフルト（visitfrankfurt.travel）：11/23〜12/22、月-土10-21時・日11-21時（旧記載「金土22時まで」は誤り）
  - ニュルンベルク（christkindlesmarkt.de）：11/27〜12/24、毎日10-21時（初日22時、24日14時まで。旧記載「金土22時まで」は誤り）。開会式（プロローグ）は11/27に開催済みと修正
  - ローテンブルク（rothenburg-tourismus.de）：11/20〜12/23、日-木11-19時・金土11-20時、11/22休み（旧記載「月-木10:30-21:00」等は誤り）。名称「レヒター・クリスマスマーケット」→「ライタースマルクト」。夕方に閉まるため訪問時間の目安を追記
  - ミュンヘン（muenchen.de）：11/20〜12/24、月-土10-21時・日10-20時、24日14時まで、11/22休み
  - ノイシュヴァンシュタイン城の入場料 €17.5 → €21（2026年料金）＋オンライン予約手数料€2.50（neuschwanstein.de の Admission fees 2026）
  - 導入の「2025年11月下旬から12月24日まで」「2025年最新情報」、FAQ Q10（会場ごとの最終日）を修正
- 計1記事・約10か所。title・seoTitle・description は変更なし。lastmod を 2026-12-04 に更新。為替（1EUR=165円）は実勢約174円（open.er-api.com）とのずれ+5.4%で据え置き。末尾の最終更新日は予算表などを再確認していないため据え置き
- カンボジアのe-Visa料金は公式サイトが今回も取得できず未修正

### 確認結果
- `npm run build` 成功。out/ で title（変更なし）・dateModified=2026-12-04・PR表記・更新後の本文（2026年11月23日・11月27日・11月20日・ライタースマルクト・€21）を確認。「2025年11月2x日」の開催期間は消えた
- netlify.toml は変更なし

## 2026-12-03：ベトナム・カンボジア年末年始記事のビザ・危険情報・行程の誤りを修正、カンボジア記事の危険情報を現行版に更新

### やったこと
- vietnam-cambodia-year-end-tour-2025（年末年始直前の記事）：
  - 必須書類の「ベトナムe-Visa($25)」は誤り。外務省の安全対策基礎データ（015）で、日本国籍は45日以内ならビザ免除（旅券残存6か月以上・帰国/第三国への航空券が条件）と確認して書き換え。FAQ Q5・参考リンクのラベルも修正
  - カンボジアの e-Arrival（到着7日前から arrival.gov.kh／アプリで入国・税関・検疫をオンライン提出）を外務省の安全対策基礎データ（004）で確認して追記。e-Visa は公式サイトから申請する旨を補足
  - FAQ Q9 でプレアヴィヒア（タイ国境上の寺院）を勧めていたのを削除し、外務省の危険情報（004、2026年7月2日発出：タイ国境30km以内レベル3・30〜50kmレベル2）の注意に置き換え。安全対策の節に国境付近の危険情報の注意を追加
  - 「アンコールワット初日の出ツアー $45（アンコールパス1日券込み）」は公式の1日券$37（アンコール・エンタープライズの料金ページで確認）と整合しないため、パス料金を公式額で記載しツアー代は比較・確認を促す形に
  - 行程の矛盾：Day 5（1/2）の「初日の出」→「朝日」とし、元日に見たい場合の組み替えを補足。ハロン湾「年越しクルーズ 12/30夜〜12/31夜」は年越しにならないため、12/31出航便を選ぶ旨に修正
  - 為替（1USD≒158円、1VND≒0.0063円）は実勢（160〜161円、0.00615円）との差が約2%で据え置き
- cambodia-solo-travel-guide-2025：冒頭の「2025年10月現在、外務省は主要観光地を危険レベル1」を現行の危険情報（国境30km以内レベル3・30〜50kmレベル2・それ以外レベル1）に更新
- 計2記事・約11か所。title・seoTitle・description は変更なし。2記事の lastmod を 2026-12-03 に更新。vietnam-cambodia の末尾「最終更新日」は飲食店情報などを再確認していないため据え置き
- カンボジアe-Visa料金（$30/$36の食い違い）は公式サイトが自動取得できず未修正（次回候補へ）

### 確認結果
- `npm run build` 成功。out/ で2記事の title（変更なし）・dateModified=2026-12-03・PR表記・修正後の本文（ビザ不要・e-Arrival・国境付近レベル3・1日券$37）を確認。「e-Visa(オンライン申請、$25)」「2025年10月現在」は消えた
- netlify.toml は変更なし

## 2026-12-02：トルコ記事の地下宮殿の入場料を公式料金で記入、アメリカ西海岸記事のESTA料金の食い違いを修正

### やったこと
- 7日ルールの対象外の公開記事（119本）から、冬のイベント記事と次回候補を点検
- turkey-solo-travel-guide-2025：Day 3 の地下宮殿（バシリカ・シスタン）の「料金は変動するため要確認」を、運営するイスタンブール市の文化事業会社 Kültür A.Ş. の公式ページ（kultur.istanbul/yerebatan-sarnici-muzesi/、curlで取得可）の料金に更新。外国人 1,950TRY（9:00〜18:30）・夜間 3,000TRY（19:30〜22:00）、支払いはカードかイスタンブールカードのみ。円換算は1TRY≒3.15円（open.er-api.com・currency-api の2ソースで12/1〜2の実勢を確認）
- america-west-coast-winter-female-solo-travel-2025：FAQ A10 の ESTA 料金「$40.27」が、同記事の持ち物欄（$40.62、11/14更新）と食い違っていたため $40.62（2026年10月16日申請分から）に統一
- 計2記事・2か所。title・seoTitle・description は変更なし。2記事の lastmod を 2026-12-02 に更新
- 確認のみで変更なし：ise-jingu-solo-travel-winter-2027（神宮公式の最新情報〔12/1時点〕に2026年末〜2027年正月の参拝時間の発表はまだなし）、chiang-rai-solo-travel-winter-2027（第23回フラワーフェスティバルの日程は検索で見つからず）。国際観光旅客税・旅券手数料の旧額は公開記事に0件
- 内部リンクを全公開記事で点検：存在しない・draft 記事へのリンク0件、末尾スラッシュなし0件、孤立記事0件

### 確認結果
- `npm run build` 成功。out/ で2記事の title（変更なし）・dateModified=2026-12-02・PR表記・修正後の本文を確認
- netlify.toml は変更なし

## 2026-12-01：蔵王の樹氷ライトアップ2026-27年の日程を反映、K-ETA免除期限の残り1記事を修正

### やったこと
- yamagata-zao-juhyo-ginzan-onsen-solo-travel-winter-2027：「樹氷ライトアップは2026-27年の日程は未発表」としていた節・FAQ Q3・まとめ・導入の注記を、蔵王ロープウェイ公式サイト（zaoropeway.co.jp/winter/ の「樹氷ライトアップのご案内」「樹氷幻想回廊ツアーのご案内」に掲載の告知チラシ画像を目視確認）の内容に更新。ライトアップは2026/12/26〜2027/2/23のうち31日間・17:00〜21:00（上り最終 山麓駅19:45発）・往復おとな4,600円／こども2,300円。樹氷幻想回廊ツアー（ナイトクルーザー号）は同じ31日間、山麓駅17・18・19・20時発、おとな8,000円／こども7,000円、定員36名、利用日7日前からWeb予約のみ。計4か所
- solo-travel-budget-planning-guide-2025：「K-ETA免除で手続き不要(2026年末まで)」→「(2027年末まで。2026年11月発表)」（11/27に確認した韓国観光公社の発表に基づく）。これで公開記事に K-ETA と結びついた「2026年末まで」は busan 記事の description のみ（2027/1/1以降に修正）
- 計2記事・5か所。title・seoTitle・description は変更なし。2記事の lastmod を 2026-12-01 に更新。情報確認日は記事全体を再確認していないため据え置き（変更箇所に確認日を記載）

### 確認結果
- `npm run build` 成功。out/ で2記事の title（変更なし）・dateModified=2026-12-01・PR表記・更新後の本文（31日間・19:45発・2027年末まで）を確認。蔵王記事の「未発表」は導入の注記（記事執筆時点の扱いの説明）のみ
- netlify.toml は変更なし

## 2026-11-30：冬のイベント記事3本の開催日程を2026年シーズンに更新

### やったこと
- vienna-christmas-market-solo-2025：各マーケットの開催期間が2025年のままだったため、ウィーン観光局（wien.info のドイツ語版一覧「weihnachtsmaerkte-365008」）と各公式サイト（christkindlmarkt.at・kkweihnachtsmarkt.at・altwiener-markt.at・weihnachtsmarkt-hof.at・spittelberg.at）で2026年の日程を確認して更新。市庁舎前 11/13〜12/26（24日は18:30まで、スケートリンクは1/6まで）、シェーンブルン 11/6〜1/6（24日16時・25日以降19時まで）、シュテファン広場 11/6〜12/26、アム・ホーフ 11/13〜12/23、フライユング 11/14〜12/23、シュピッテルベルク 11/13〜12/23（平日14:00〜・土日祝11:00〜、21:30まで。旧記載「金土22時まで」は誤り）、ベルヴェデーレ 11/20〜12/31（「1月6日まで延長開催」は誤り）、カールスプラッツ 11/13〜12/23。シェーンブルンの公式URL（旧 weihnachtsmarkt.co.at は2023年で終了した旧主催者のサイト）を weihnachtsmarkt-schoenbrunn.at に。見出し「2025年最新入国情報」→「入国情報」、まとめの「2025年の冬」→「この冬」。計約13か所
- christmas-solo-travel-domestic-illumination-2026：ハウステンボスの「光の王国」が2026年に「ザ・スターライト・ミリオン」（11/6〜2027/2/25）へリニューアルし、クリスマスイベント「ヨーロピアン・ホーリー・クリスマス」は12/25まで（ハウステンボス公式のイルミネーションページとPR TIMESの同社発表で確認）。「クリスマス後も1月上旬まで続く」（2025年の日程）を修正し、12/26〜31の音楽と花火のショーを補足。表・見出し・注意点の計5か所
- kusatsu-onsen-solo-travel-winter-2027：湯もみと踊りショーの冬季時間を、熱乃湯の公演カレンダー（12/1から午前が10:00・10:30・11:00）で確認し「2026-27年冬は公式で確認」から確定情報に
- 計3記事。title・seoTitle・description は変更なし。3記事の lastmod を 2026-11-30 に更新。各記事冒頭の情報確認日は記事全体を再確認していないため据え置き（変更箇所に確認日を記載）

### 確認結果
- `npm run build` 成功。out/ で3記事の title（変更なし）・dateModified=2026-11-30・PR表記・更新後の本文（ウィーンの2026年の開催期間、スターライト・ミリオン、湯もみの冬季時間）を確認
- netlify.toml は変更なし

## 2026-11-29：年末年始記事の輪島朝市の古い記述を修正、オーナーの一括修正を次回候補に反映

### やったこと
- 同日朝のオーナーによる203記事の一括修正（89f81e2）を確認。直近7日に変更のない公開記事は約100本に減ったため、その中から季節もの・料金を含む記事を点検
- year-end-solo-travel-hidden-spots-2025（2026-2027年末年始向け）：輪島の「2025年末には受入体制が整備予定」（過去の日付の予定）を、輪島市朝市組合の公式サイト（asaichi.info）で確認した現状に修正。焼失した朝市通りでの開催は未再開、2024年7月10日からパワーシティ輪島ワイプラザ内で常設の出張輪島朝市（9:00〜13:00、水曜定休・不定休あり）。おすすめポイントと Day 1 の行程（朝市は13時まで）も合わせて修正。計1記事・3か所。title・seoTitle・description は変更なし（seoTitle 10/25変更のため60日ルール）。lastmod を 2026-11-29 に更新。末尾の最終更新日は記事全体を再確認していないため据え置き
- 確認のみで変更なし：seishun18-solo-travel-guide-2026-winter（利用期間12/11〜1/11、発売11/27〜、3日間用10,000円・5日間用12,050円、発売終了日とも、Web検索で引用された JR東日本・JR東海のプレスリリースの記載と一致）、turkey-safety-female-guide-2026（外務省危険情報 052 と一致）
- 内部リンクを全公開記事で点検：存在しない・draft 記事へのリンク0件、末尾スラッシュなし0件、孤立記事0件
- トルコ記事の İZBAN 等のリラ建て運賃は一次情報が取れず未修正（次回候補へ）
- 次回候補を整理：一括修正で解消した「体験談」「description の実体験ベース」関連の8項目を削除し、7日・60日ルールへの影響を先頭に記載

### 確認結果
- `npm run build` 成功。out/ で title（変更なし）・dateModified=2026-11-29・PR表記・修正後の輪島の本文を確認。「2025年末には」は消えた
- netlify.toml は変更なし

## 2026-11-28：確認できない一人称の体験談を10記事で修正、シンガポールのGST還付の誤りを修正

### やったこと
- 冒頭の「一人旅歴5年（シンガポールグルメ歴10年）のトリフレ編集部が実際に検証した〜プラン」「リアルな体験談とともに」「実体験に基づいた情報」を「〜モデルプラン」「具体的に」に修正：slovenia-croatia-winter-solo-2025・singapore-solo-gourmet-2025・shinkansen-solo-travel-distance-routes-2026・shanghai-solo-travel-guide-2025・seattle-solo-travel-3nights-4days-budget-200k-2026・san-francisco-solo-travel-3nights-4days-budget-200k-2026・rwanda-solo-travel-guide-2025・rotterdam-solo-travel-2026・roma-solo-travel-2025・poland-solo-travel-guide-2025
- FAQ の「実際に編集部で検証済みです」を削除し「〜実現可能な計算です」「本記事のモデルプランは〜予算に収まる計算です」に（slovenia-croatia A3・roma A2）
- singapore-solo-gourmet-2025：節約術「Government Fair Price控除／GST還付対象商品で7%の節約。年間S$100以上」は誤り（GSTは2024年から9%、条件は年間ではなく同一店舗で同日S$100以上）。IRAS の Current GST Rates と Tourist Refund Scheme のページで確認し「GST（消費税）の旅行者還付」として書き換え
- 計10記事・23か所。title・seoTitle・description は変更なし（10/1・10/25変更のため60日ルール）。10記事の lastmod を 2026-11-28 に更新（rotterdam は lastmod がなかったため追加）。情報確認日は内容全体を再確認していないため据え置き

### 確認結果
- `npm run build` 成功。out/ で10記事の title（変更なし）・dateModified=2026-11-28・PR表記を確認。10記事の HTML から「一人旅歴」「実際に検証」「リアルな体験談」「検証済み」「グルメ歴」が消えたことを確認（「実体験」は description 由来のメタ情報のみ）
- netlify.toml は変更なし

## 2026-11-27：K-ETA一時免除の2027年12月31日までの延長を8記事に反映

### やったこと
- 韓国観光公社（VISITKOREA、2026年11月24日付「K-ETA Waiver Period Extended to December 31, 2027」）で、日本を含む22か国・地域のK-ETA一時免除が2027年12月31日まで延長されたことを確認（既存のK-ETAは有効期限まで使用可）。在外公館（mofa.go.kr）の検索結果は2026年1月の前回延長の告知のみ、k-eta.go.kr の掲示板は自動取得できず
- busan-solo-travel-winter-2027：導入・「K-ETAの免除は〜」節（見出し・本文・2027年1月以降の分岐を削除）・ポイント欄・FAQ Q1・まとめの計6か所を延長後の内容に書き換え。情報確認日に「K-ETAは11/27再確認」を追記。description は60日ルールで据え置き（次回候補）
- 「2026年末まで」→「2027年末まで（2026年11月発表）」：first-overseas-solo-travel-complete-guide-2026・golden-week-overseas-solo-travel-2026・korea-christmas-solo-travel-2025・korea-female-solo-travel-2025（FAQ A3）・korea-solo-travel-cost-2025（表・情報確認日の注記）・korea-solo-travel-packing-guide-2025（導入・末尾・最終更新日）・solo-travel-itinerary-planning-guide-2026
- 対象外：solo-travel-budget-planning-guide-2025（11/24変更で7日ルール。現時点で誤りではない）、golden-week-solo-travel-2026（draft）、korea-male-solo-travel-2025（「免除継続中」で期限の記載なし）
- 計8記事・約17か所。title・seoTitle・description は変更なし。8記事の lastmod を 2026-11-27 に更新

### 確認結果
- `npm run build` 成功。out/ で8記事の title（変更なし）・dateModified（2026-11-27）・PR表記・「2027年12月31日／2027年末」の表示を確認。本文に K-ETA と結びついた「2026年12月31日／2026年末」は残っていない（釜山記事の description 由来のメタタグのみ）
- netlify.toml は変更なし

## 2026-11-26：グアム記事のETA条件の誤りを修正、エジプト記事の危険情報を現行版に更新

### やったこと
- guam-solo-travel-2025：FAQ A5 の「パスポートの有効期間が入国時点で45日以上あることが条件」は、ビザなし滞在の上限（最長45日）との混同だったため「ビザなしで滞在できるのは最長45日で、パスポートは滞在期間中有効であることが必要（2026年11月確認）」に修正。「無料」は連邦官報の規則（2024-00645「At this time, payment of a fee will not be required」）と2026年8月の I-736 情報収集告示（2026-15773、料金の記載なし）で確認し据え置き。パスポート条件はグアム政府観光局（visitguam.com「The passport must be valid for the duration of your stay」）と同規則（6か月ルール免除協定国は滞在期間分の有効期間でよい）で確認。「2024年11月30日から導入」は一次情報が取れず据え置き
- egypt-solo-travel-guide-2025：冒頭の「2025年9月現在、外務省は主要観光地を危険レベル1」を、外務省の現行の危険情報（2026年9月11日更新：大カイロ都市圏を含む主要地域レベル1、北シナイ県・リビア国境地帯レベル3、南シナイ県の大部分〔アカバ湾沿岸を除く〕レベル2に引き下げ、西部・南部の砂漠地帯〔一部を除く〕レベル2）に合わせて書き換え
- K-ETA免除の2027年末までの延長報道を確認したが、一次情報が取れなかったため記事は未変更（次回候補へ）
- 内部リンクを全公開記事で点検：存在しない・draft 記事へのリンク0件、末尾スラッシュなし0件、孤立記事0件
- 計2記事・2か所。title・seoTitle・description は変更なし。2記事の lastmod を 2026-11-26 に更新

### 確認結果
- `npm run build` 成功。out/ で2記事の title（変更なし）・dateModified（2026-11-26）・PR表記・修正後の本文を確認。グアム記事の HTML から「45日以上」が消えたことを確認
- netlify.toml は変更なし

## 2026-11-25：確認できない体験談・出典のない数字を3記事で修正、description の「実体験ベース」等を8記事で削除

### やったこと
- solo-gourmet-travel-guide-2025：冒頭の出典のない「一人旅好き4万人への調査で83%が〜」「ソロ活市場は前年比142%成長」と、「グルメ一人旅歴5年の編集部が実際に200店舗以上を一人で利用した経験をもとに」を削除し、事実ベースの表現に。description の「一人旅のプロが解説」→「詳しく解説」
- solo-daytrip-recommendations-2025：「一人旅歴5年のトリフレ編集部が実際に検証した〜20選」→「〜20選」、FAQ A1 の出典のない「近年の調査では一人旅経験者は全体の50%を超えて」を削除。description の「実体験ベースで」を削除
- solo-hotel-booking-checkin-guide-2025：「一人旅歴5年・国内外50軒以上のホテル宿泊経験を持つ編集部が、失敗談から学んだ〜」→「よくある失敗パターンから逆算した〜」、「2025年最新情報として」→「2026-2027シーズンの」、末尾の「2025年の年末年始」→「この年末年始」（過去の年を案内していた）。description は10/25変更のため据え置き
- description から「実体験ベースで」「実証済み」「一人旅歴5年の専門家が実体験で」を削除（9/26設定から60日経過、本文変更から7日経過）：winter-onsen-solo-packing-2025・thailand-solo-travel-packing-november-2025・kanazawa-solo-travel-guide-2025・jeju-solo-travel-guide-2025・cebu-solo-travel-guide-2025・singapore-solo-travel-2025・solo-travel-trouble-guide-2025（本文は変更なしのため lastmod 据え置き）
- 計10記事・16か所。title・seoTitle は変更なし。本文を直した3記事の lastmod を 2026-11-25 に更新。情報確認日は内容を再確認していないため据え置き

### 確認結果
- `npm run build` 成功。out/ で title（変更なし）・description・dateModified・PR表記を確認。3記事の HTML から「一人旅歴」「実際に検証」「4万人」「142%」「200店舗」が消えたことを確認（hotel 記事の「実体験」は自記事の description と関連記事カード〔solo-travel-accommodation-trouble-guide-2025 の title〕のみ）
- netlify.toml は変更なし

## 2026-11-24：確認できない一人称の体験談・架空の調査データを7記事で修正、description の「実体験ベース」を10記事で削除

### やったこと
- 冒頭の「一人旅歴5年（12年・延べ50カ国／30カ国以上）のトリフレ編集部が実際に検証した／実証済みの／実際に使い倒して」等を「トリフレ編集部が〜」に修正：solo-travel-packing-guide-2025、solo-travel-japan-recommend-2025、solo-travel-essential-apps-2025（「トリフレ編集部の一言」の迷子の体験談も「ワンポイント」の一般的な助言に）、solo-travel-budget-planning-guide-2025（「観光庁データと実際の旅行者調査から」も出典不明のため削除）、solo-travel-beginner-recommend-countries-ranking-top12-2026（「実際の一人旅初心者の体験談をもとに」も削除）、solo-travel-beginner-guide-2025（FAQ A6「全く寂しくないという人がほとんど」を断定しない表現に）
- solo-travel-encounters-guide-2025：架空の「一人旅実態調査2025（1,200名）」と「一人旅経験者の78％が新しい人間関係を築けた」（冒頭・FAQ A1）を削除。「成功事例」3件（30代女性同士・日本人女性とフランス人男性・20代カップル）を人物を特定しない「出会いが続くパターン」に書き換え
- description から「実体験ベースで」「経験者が選ぶ」を削除（いずれも9/26以前の設定で60日経過）：newyork-solo-travel-2025・morocco-solo-travel-2025・india-solo-travel-guide-2025（本文は11/16修正済みのため lastmod は据え置き）、solo-travel-essential-apps-2025・solo-travel-encounters-guide-2025・solo-travel-japan-recommend-2025・solo-travel-packing-guide-2025
- 計10記事・約22か所。title・seoTitle は変更なし。本文を直した7記事の lastmod を 2026-11-24 に更新。情報確認日は内容を再確認していないため据え置き

### 確認結果
- `npm run build` 成功。out/ で10記事の title（変更なし）・dateModified・PR表記を確認。10記事の HTML から「一人旅歴」「実体験」「実際に検証」「実証済み」「使い倒」「78％」「一人旅実態調査」が消えたことを確認
- netlify.toml は変更なし

## 2026-11-23：確認できない一人称の体験談・出典のない数字を10記事で修正

### やったこと
- 冒頭の「一人旅歴5年のトリフレ編集部が実際に検証した〜プラン」「リアルな体験談とともに」等を「〜モデルプラン」「具体的に」等に修正：srilanka-december-solo-travel-complete-guide-2025（FAQ A2「実際に編集部で検証済み」→「本記事のモデルプランは〜予算内に収まる計算」も）、spring-solo-travel-domestic-2026、spectacular-scenery-solo-travel-ranking-top10-2026（「実際に訪れた、または徹底調査した」も削除）、southafrica-solo-travel-2025、south-america-solo-travel-ranking-2025、solo-travel-recommended-countries-2025
- woman-solo-travel-guide-2025：冒頭の出典のない「一人旅の検索数は前年比で倍増」「#solotravelの投稿が10倍」と「一人旅歴5年以上の経験を持つ編集部」「2025年最新のトレンドスポット」を削除・修正
- solo-travel-safety-precautions-2025：冒頭「編集部が実際に遭遇したトラブル事例」、TOP10表の「実際の発生頻度」「※トリフレ編集部調べ（2025年1-8月のユーザー報告をもとに集計）」（架空の集計）を「編集部の目安」に、「実際に起こった盗難事例」3件を「よくある盗難のパターン」として一般的な場面に書き換え（監視カメラ・被害額などの具体的な作り話を削除）
- solo-travel-smartphone-passport-loss-guide-2025：冒頭の「一人旅中のスマホ・パスポート紛失は年間約3.2万件、うち約8割が国内」（末尾の統計欄のパスポート紛失件数全体を一人旅の件数として書いていた）を削除。「実際のトラブル事例」3件を「よくあるトラブルの場面」として書き換え（待ち時間・写真代・日数など確認できない具体値と「24時間対応」を削除）。末尾の統計データ欄は据え置き
- solo-travel-photography-complete-guide-2025：「編集部が実際に試した12の方法」「編集部実測レビュー」を修正、「実際の活用例」の架空のマッチング結果（30代女性同士・20代男女）を削除し募集文の例に
- description から「実体験ベースで」「体験ベースの」「実証済み」を削除（9/23設定から60日経過）：southafrica・safety-precautions・recommended-countries・woman・smartphone-passport-loss。srilanka は seoTitle を10/25に変更しているため description（「実体験ベースで紹介」）は据え置き（12/24以降）
- 計10記事・51か所。title・seoTitle は変更なし。10記事の lastmod を 2026-11-23 に更新。情報確認日は内容を再確認していないため据え置き

### 確認結果
- `npm run build` 成功。out/ で10記事の title（変更なし）・dateModified=2026-11-23・PR表記を確認。10記事の HTML から「一人旅歴」「実際に検証」「リアルな体験談」「検証済み」「実証済み」「実測」「編集部調べ」が消えたことを確認（smartphone 記事の「約3.2万件」は出典付きの統計欄のみに残る）
- netlify.toml は変更なし

## 2026-11-22：為替の定期チェック（4記事で8%以上のずれを修正）、トルコ安全ガイドの入場料を公式料金に更新

### やったこと
- 全公開記事の「1通貨=○円」表記を、2026年11月21〜22日の実勢レート（open.er-api.com と fawazahmed0/currency-api の2ソースでほぼ一致）と比較。8%以上ずれていた未対応の記事を修正（bolivia・argentina・brunei・colombia-medellin・geneva・jakarta・korea-christmas・turkey-bursa・switzerland は10/28・11/9に注記対応済みのため対象外）
  - **tunisia-female-solo-travel-guide-2025**：1TND 42円→52円（実勢51.8〜52.3円、ずれ約-19%）。本文のTND建て円換算24か所を再計算。予算表（タイトルの予算15万円）は据え置き、「旧レートで試算・現地支出は約2割上振れ」の注記に変更
  - **rio-de-janeiro-solo-travel-2025**：末尾の為替欄「1BRL=31円（2026年9月）」→26.7円（実勢、ずれ約+16%）と、同欄の円換算3行を再計算。本文の換算は1BRL≒26円で計算されていて実勢との差は3%未満のため据え置き（その旨を併記）
  - **mexico-city-cancun-solo-travel-4nights-6days-2025**：FAQの「1ペソ=約9円」→約8.3円（ずれ約+8.5%）
  - **turkey-solo-travel-guide-2025**：基本データ表の「1TRY≈4.5円（2026年3月末）」→3.1円、末尾の為替欄3.22→3.14円と円換算3行
- **turkey-solo-travel-guide-2025 の Day by Day の入場料**（旧リラ建てのままだった）を公式料金で更新：トプカプ宮殿 200TRY→外国人共通券（ハーレム・アヤイリニ込み）2,750TRY（国立宮殿管理局 millisaraylar.gov.tr の Topkapı Sarayı ページ「Bilet Fiyatları」）、ガラタ塔 100TRY→30ユーロ、イスタンブール考古学博物館 100TRY→15ユーロ、デリンクユ地下都市 60TRY→13ユーロ、ギョレメ野外博物館 100TRY→20ユーロ（turkishmuseums.com の各施設ページ「Biletler」の外国人大人料金）。アヤソフィア・地下宮殿は公式料金を取得できず（ayasofyacamii.gov.tr は接続不可、yerebatan.com に料金表示なし）、旧料金を削除して「外国人は有料、要確認」に。交通・宿泊・食事・ツアーのリラ建て料金はインフレで実勢より大幅に安い旨の注記を追加
- 4記事の lastmod を 2026-11-22 に更新、記事末の最終更新日も更新（トルコは情報確認日に入場料の再確認を併記）。title・seoTitle・description は変更なし

### 確認結果
- `npm run build` 成功。out/ で4記事の title（変更なし）・本文（新レート・新料金・注記）・dateModified・PR表記を確認
- netlify.toml は変更なし

## 2026-11-21：確認できない一人称の体験談を8記事で修正、description の「実体験」2件削除、壊れたリンク1件・グアムの渡航認証の補足

### やったこと
- 冒頭「一人旅歴5年のトリフレ編集部が実際に検証した〜プラン」「リアルな体験談とともにお届けします」→「〜モデルプラン」「具体的にお届けします」に修正：year-end-solo-travel-hidden-spots-2025、world-heritage-solo-travel-ranking-top10-2026（「実際に訪れた経験と最新情報をもとに選んだ」→「一人旅のしやすさと最新情報をもとに選んだ」）、weekend-overseas-travel-destinations-2026、vietnam-solo-travel-complete-guide-cities-routes-2026、vietnam-cambodia-year-end-tour-2025、tochigi-solo-travel-2025（「地元民おすすめ」→「地元で親しまれる」も）、tainan-solo-gourmet-guide-2025、america-west-coast-winter-female-solo-travel-2025（FAQ A3「実際に検証済みです。」も削除）
- description から「実体験をもとに」「実体験ベースで」を削除（9/22設定から60日経過）：winter-solo-onsen-travel-2025、student-overseas-solo-travel-2025、america-west-coast-winter-female-solo-travel-2025
- america-west-coast-winter-female：FAQ A9 の壊れた Markdown リンクを `[ゲストハウス初心者ガイド](/posts/guesthouse-beginner-guide-2025/)` に修正
- weekend-overseas-travel-destinations-2026：FAQ A7「10カ国はすべてビザ不要」に、グアムは ESTA または Guam-CNMI ETA の事前オンライン申請が必要との補足とグアム記事へのリンクを追加（グアム政府観光局 visitguam.com の Entry and Exit Formalities「As of November 29, 2024, travelers under the Guam-CNMI visa waiver program must apply digitally」で確認。CBP公式は curl/WebFetch とも403/404で取得できず、料金・旅券残存期間は書いていない）。lastmod を新設
- 計10記事・約24か所。title・seoTitle は変更なし。10記事の lastmod を 2026-11-21 に更新。情報確認日は内容を再確認していないため据え置き

### 確認結果
- `npm run build` 成功。out/ で10記事の title（変更なし）・dateModified=2026-11-21・PR表記・書き換え箇所を確認。10記事の HTML から「一人旅歴」「実際に検証」「リアルな体験談」「実体験」が消えたことを確認。america-west-coast の guesthouse リンクが href="/posts/guesthouse-beginner-guide-2025/" で出力、weekend-overseas の FAQ 構造化データにも補足が反映
- netlify.toml は変更なし

## 2026-11-20：確認できない一人称の体験談を10記事で事実ベースの表現に修正、内部リンク走査

### やったこと
- 冒頭の「一人旅歴5年（タイグルメ歴10年）のトリフレ編集部が実際に検証した予算○円の○日間プラン」→「予算○円の○日間モデルプラン」、「リアルな体験談とともにお届けします」→「具体的にお届けします」に修正：toronto-niagara-solo-3nights-4days-budget-200k-2026、tokai-solo-travel-recommendations-2025、tohoku-solo-travel-guide-2025、thailand-solo-gourmet-2025、tanzania-solo-travel-2025、takayama-winter-solo-travel-2nights-3days-2025、taipei-solo-travel-2nights-3days-budget-100k-2025、switzerland-zurich-solo-travel-4nights-6days-budget-350k-2026、sweden-solo-travel-guide-2025
- taiwan-november-solo-packing-guide-2025：冒頭「台湾一人旅歴10回以上の編集部が実際に11月に台湾を訪れて検証した持ち物リスト」→「11月の台湾の寒暖差と雨に合わせた持ち物リスト」、見出し「後悔したもの」「実体験から学ぶ失敗談」→「〜となりがちなもの」「見落としやすい持ち物」
- 計19か所。title・seoTitle・description は60日ルール（9/22・10/25変更）のため変更なし（次回候補へ）。10記事の lastmod を 2026-11-20 に更新（toronto は lastmod を新設）。情報確認日は内容を再確認していないため据え置き
- 内部リンク走査（公開334記事）：存在しない記事・draft記事へのリンク0件、孤立記事0件、末尾スラッシュなし1件（america-west-coast-winter-female、7日ルールで次回候補へ）

### 確認結果
- `npm run build` 成功。out/ で toronto・taiwan-november・thailand-gourmet の title（変更なし）・本文の書き換え箇所・dateModified=2026-11-20・PR表記を確認。10記事の本文から「一人旅歴」「実際に検証」「リアルな体験談」が消えたことを確認（据え置いた description にのみ「実体験ベース」が残る）
- netlify.toml は変更なし

## 2026-11-19：サウジ記事の title/description を渡航中止勧告に合わせて修正、バンクーバー冬記事のクリスマスマーケット情報を2026年版に、確認できない体験談を7記事で修正

### やったこと
- **saudi-arabia-solo-travel-guide-2025**：外務省 海外安全HP（050）で危険情報が10/22版（リヤド・マッカ・マディーナ州など主要州レベル3）から変わっていないことを確認。title から「女性も安心の」を削除（小幅）、seoTitle「サウジアラビア一人旅ガイド｜渡航中止勧告中の注意点と7日間モデルプラン」を新設、description を危険レベル3の発出中であることと、情勢が落ち着いた後の計画用のモデルプランである旨に書き換え（「安全に楽しむ方法」「実体験ベース」を削除）。注意枠の確認日・最終更新日を11/19に。為替1SAR=40.9円は実勢42.5円とのずれ約4%で据え置き。関連リンクの文言を asia-solo-travel-ranking-top10-2026・first-overseas-solo-travel-complete-guide-2026 で新 title に合わせた（lastmod は据え置き）
- 中東の危険情報の定期確認：UAE・オマーン・カタール・クウェート・バーレーン（6/25版）、イスラエル（9/10版）、エジプト（9/11版）、モロッコ（1/23版）、チュニジア（2024/7/23版）とも変更なし
- **vancouver-winter-solo-christmas-cafe-guide-2025**：Vancouver Christmas Market の公式サイト（vancouverchristmasmarket.com の Plan Your Visit・FAQ）で確認し、過去の「開催期間 2025年11月13日〜12月24日」→2026年11月16日〜12月24日、会場「Queen Elizabeth Theatre前」→Jack Poole Plaza（1055 Canada Place）、入場料「15 CAD（平日）/18 CAD（週末）」→時間指定券7.99 CAD〜（変動制・6歳以下無料）に修正。営業時間を追記し、11/16〜12/4の平日は16:00開場のため Day 3 の行程（10:00開始→11:30開始に変更）の組み替えを注記。確認できない「約70店舗」を削除。冒頭の「2025年クリスマスシーズン」、見出し「2025年最新入国情報」、まとめの「2025年の冬は」も修正、最終更新日を更新。CAD=108円は実勢111.3円でずれ約3%のため据え置き
- **確認できない体験談**（冒頭「一人旅歴5年の編集部が実際に検証した予算○円の○日間プラン」「リアルな体験談とともに」→「予算○円の○日間モデルプラン」「具体的に」、FAQ「実際に編集部で検証済み」→「実現可能な計算です」、ウガンダFAQ「編集部の検証では〜収まりました」→「本記事のモデルプランでは〜収まる計算です」、東京「実際に体験した安全対策」→「女性一人でも実践しやすい安全対策」）：weekend-solo-travel-osaka-kobe-2025、vancouver-winter-solo-christmas-cafe-guide-2025、vancouver-solo-travel-3nights-4days-budget-200k-2025、uzbekistan-samarkand-solo-travel-4nights-6days-2025、uganda-solo-travel-2025、toyama-solo-travel-guide-2025、tokyo-solo-travel-2025。計15か所
- description の「実体験ベースで」を削除：osaka-kobe・vancouver（3泊4日）・uganda・toyama・tokyo（前回の title/description 変更が9/19で60日経過）。vancouver-winter・uzbekistan は10/25変更のため据え置き（次回候補へ）
- 計10記事を変更（うち2本は関連リンク文言のみ）。8記事の lastmod を 2026-11-19 に更新

### 確認結果
- `npm run build` 成功。out/ でサウジの title（seoTitle）・meta description、バンクーバー冬の開催期間・会場、ウガンダ・東京の本文書き換え、dateModified=2026-11-19・PR表記を確認
- netlify.toml は変更なし

## 2026-11-18：確認できない一人称の体験談を10記事で事実ベースの表現に修正

### やったこと
- 冒頭の「一人旅歴5年のトリフレ編集部が（○年○月に）実際に検証した予算○円の○日間プラン」→「予算○円の○日間モデルプラン」、「リアルな体験談とともにお届けします」→「具体的にお届けします」、FAQの「編集部の実体験では〜予算内に収まりました」「実際に（編集部で）検証済みです」→「本記事のモデルプランでは〜予算内に収まる計算です」「実現可能な計算です」に修正：greece-solo-travel-2025、germany-solo-travel-complete-guide-2025（見出し「実際にかかった費用の詳細分析」→「モデルプランの費用の詳細分析」も）、florence-winter-solo-travel-guide-2025、czech-solo-travel-guide-2025、cambodia-solo-travel-guide-2025、bali-solo-travel-guide-2025、argentina-solo-travel-guide-2025、vienna-christmas-market-solo-2025、venice-solo-travel-complete-guide-2025、sydney-solo-travel-2025（「実際に体験した一人客歓迎のスポット」→「一人客でも利用しやすいスポット」も）。計35か所
- description の「実体験ベースで」を削除：germany・czech・cambodia・bali・argentina・vienna・venice・sydney（前回の title/description 変更が9/19で60日経過）。greece・florence は10/25変更のため据え置き（次回候補へ）。title・seoTitle は変更なし
- 10記事の lastmod を 2026-11-18 に更新（情報確認日は内容を再確認していないため据え置き）
- 当初の次回候補のうち「11/18以降に description を修正」の記事（winter-onsen・thailand-packing・kanazawa・jeju・cebu・newyork・morocco・india・solo-travel-trouble-guide）は、11/16〜17に本文を変更しており7日ルールに当たるため今回は見送り（11/24〜25以降）

### 確認結果
- `npm run build` 成功。out/ でドイツ・シドニー・ウィーン・バリの title（変更なし）・meta description・本文（「モデルプラン」）・dateModified=2026-11-18・PR表記を確認。10記事の本文から「一人旅歴5年」「実際に検証」「編集部の実体験」「リアルな体験談」「検証済み」が消えたことを確認（greece は据え置いた description にのみ残る）
- netlify.toml は変更なし

## 2026-11-17：トラブル対処ガイドの旧旅券手数料・架空の調査データと体験談を修正、ほか5記事の確認できない体験談を修正

### やったこと
- **solo-travel-trouble-guide-2025**
  - 「手数料：パスポート16,000円、渡航書2,500円」は2026年7月1日の改定前の額 → 在外公館では現地通貨建てであること、改定後の国内10年旅券（窓口9,300円・オンライン8,900円、18歳以上の5年旅券廃止）を記載し、渡航書を含め滞在先公館での確認を促す表現に（神奈川県パスポートセンターの手数料ページで確認。在外公館の個別金額は公館サイトが自動取得できず未記載）
  - 出典のない「2024年トリフレ調査（n=2,847）」の数値（78%、発生率・平均損失額の表、FAQ A1、参照データの1行）を削除。ランキング表は「よくあるトラブル10種と対処難易度」の表に
  - 「実体験ケース」2件（京都の財布、バンコクのパスポート盗難）を一般的なポイントに、「実際の体験談から学ぶ」（性別・年代付きの事例3件）を「ケースで学ぶ（想定例）」に書き換え。事例中の「旅行保険で現金盗難分の80%が補償」は、現金が携行品損害補償の対象外であることが一般的なため修正
  - 冒頭の「一人旅歴5年の編集部が実際に遭遇した65のトラブル事例」を修正。title・description は9/19変更で60日以内のため据え置き
- **確認できない体験談**（冒頭「一人旅歴○年の編集部が実際に検証した」、FAQ「編集部の実体験では／検証済み」→モデルプランの表現に）：winter-onsen-solo-packing-2025、thailand-solo-travel-packing-november-2025、kanazawa-solo-travel-guide-2025、jeju-solo-travel-guide-2025、cebu-solo-travel-guide-2025。description は60日以内のため据え置き
- 6記事の lastmod を 2026-11-17 に更新（情報確認日は据え置き）
- 旅券手数料・出国税の旧額を書いている他の公開記事はなし（busan 記事の「国際観光旅客税 3,000円」は現行どおり）

### 確認結果
- `npm run build` 成功。out/ でトラブルガイド・チェジュ・金沢・セブの title（変更なし）・本文の書き換え箇所・dateModified=2026-11-17・PR表記を確認。トラブルガイドから「16,000円」「n=2,847」「実体験ケース」が消えたことを確認
- netlify.toml は変更なし

## 2026-11-16：確認できない一人称の体験談・架空の検証データを10記事で事実ベースに修正

### やったこと
- 冒頭の「一人旅歴5年のトリフレ編集部が実際に検証した予算○円の○日間プラン」「リアルな体験談とともに」と、FAQの「編集部の実体験では〜予算内に収まりました」を、「本記事のモデルプランでは〜予算内に収まる計算です」等の事実ベースの表現に修正：egypt-solo-travel-guide-2025、portugal-solo-travel-guide-2025、newyork-solo-travel-2025、nagasaki-solo-travel-2025、morocco-solo-travel-2025、india-solo-travel-guide-2025、guam-solo-travel-2025（各3か所）
- kyushu-winter-onsen-solo-travel-2025：冒頭の「実際に検証した」、FAQ A6「実際に検証済みです」→モデルコースの前提（湯治宿・ゲストハウス・ビジネスホテル泊、高速バス移動。本文の予算内訳と一致を確認）を示す表現に
- solo-travel-bag-selection-guide-2025：冒頭「実際に20種類以上のバッグを検証」を削除。「【実体験】編集部の失敗談＆成功談」（年代・性別・イニシャル付きの架空の編集部員の発言4件）を「よくある失敗とうまくいくパターン」として一般的な場面例に書き換え（教訓・ポイントは維持）
- male-minimalist-winter-packing-2025：「実際に検証した結果、荷物を40%削減することに成功」「編集部メンバーが実体験ベースで」、FAQ A1「12月の東北・北陸で検証済み」、まとめの「証明されました」「という声も多数」を修正。末尾の確認できない「検証条件」（期間・目的地・装備重量）を削除（参考資料の項は既存のまま残す）
- description の「実体験ベースで」を削除：egypt・portugal・nagasaki・guam（いずれも前回の title/description 変更が9/13で60日超）。title・seoTitle は変更なし。newyork・morocco・india・kyushu・bag・male-minimalist は60日以内の変更があるため description は据え置き（次回候補へ）
- 10記事の lastmod を 2026-11-16 に更新（情報確認日は内容を再確認していないため据え置き）

### 確認結果
- `npm run build` 成功。out/ でエジプト・バッグ・男性ミニマリスト・九州の title（変更なし）・本文の書き換え箇所・dateModified=2026-11-16・PR表記を確認。10記事の本文から「一人旅歴5年」「実際に検証」「編集部の実体験」「リアルな体験談」「検証済み」が消えたことを確認（バッグ記事は据え置いた description にのみ残る）
- netlify.toml は変更なし

## 2026-11-15：電子渡航認証（豪州ETA）の誤りを4記事で修正、ケニア記事の円換算を実勢レートで再計算

### やったこと
- 各国の電子渡航認証の料金を公式情報で照合：カナダ eTA CAN$7（canada.ca）、豪州 ETA AUD20（豪内務省 ETA subclass 601 のページ、外務省 安全対策基礎データ（オーストラリア））、英国 ETA £20（gov.uk）、NZeTA NZ$17/23＋IVL NZ$100。カナダ5記事・ロンドン・NZ記事は現行どおりで変更なし
- **豪州ETA**（豪内務省：申請は公式アプリ「Australian ETA」のみ、AUD20、12か月（または旅券の有効期限まで）有効・複数回入国可・1回の滞在は3か月まで、制度上は一時ビザ）
  - australia-solo-travel-complete-guide-2026：冒頭注意枠の「アプリ（AUS$20）またはオンラインで」→アプリのみに、「eTA（電子渡航認証）」→「ETA（電子渡航許可）」、「ビザ不要」→「大使館でのビザ申請は不要」、有効期限「1年間」に旅券期限・複数回入国を補足（計5か所）
  - solo-travel-itinerary-planning-guide-2026：「eTA（AUS$20）」→「ETA（電子渡航許可。AUD20・公式アプリで事前申請必須）」
  - melbourne-solo-travel-guide-2025：「事前にオンライン申請」→公式アプリで申請
  - goldcoast-spring-solo-travel-november-2025：「公式アプリから申請可能」→アプリのみと明記
- **kenya-solo-travel-guide-2025 の為替**：本文の円換算は1KES≒1.12円で計算されていた（参照欄は1.23円と記載し不一致）。実勢1.229円（open.er-api.com・fawazahmed0、11/14〜15）とのずれ約9.7%のため、KES建ての円換算28か所を1KES≒1.23円で再計算し、食事の×6回の合計3か所も修正。予算表（タイトルの予算30万円）は据え置き、KES建て費用の合計が約20万円で表（航空券除き18万円）より上振れする旨を注記。為替の時点表記・最終更新日を更新
- 5記事の lastmod を 2026-11-15 に更新（オーストラリア・メルボルン・ゴールドコースト・ケニアは最終更新日も）。情報確認日は記事全体を再確認していないため据え置き。title・seoTitle・description は変更なし

### 確認結果
- `npm run build` 成功。out/ で5記事の title（変更なし）・本文（ETAの記述、ケニアの注記）・dateModified=2026-11-15・PR表記を確認
- netlify.toml は変更なし

## 2026-11-14：ESTA申請料金を $40.62（2026年10月16日申請分から）に10記事で更新

### やったこと
- 米国土安全保障省の連邦官報告示（2026年10月1日、文書番号 2026-20185「Certain DHS Immigration-Related Fees Required by HR-1: Fiscal Year 2027 Adjustments for Inflation」、govinfo.gov で本文確認）で、**ESTA料金が2026年10月16日から$40.27→$40.62**（$17＋$10.62＋$13、拒否時$10.62）に改定されたことを確認。前回改定（$40→$40.27、2026年1月1日）も官報 2025-20304 で確認
- 金額を明記していた公開記事のESTA料金を更新（計19か所）：america-south-winter-solo-travel-guide-2025、america-travel-cities-guide-2025（「2026年9月現在」→改定日を明記）、america-west-coast-winter-female-solo-travel-2025、boston-solo-travel-2nights-3days-budget-250k-2026、hawaii-solo-travel-guide-2025、las-vegas-grand-canyon-sedona-solo-3nights-5days-budget-280k-2026、losangeles-solo-travel-2025、san-francisco-solo-travel-3nights-4days-budget-200k-2026、seattle-solo-travel-3nights-4days-budget-200k-2026、losangeles-winter-female-solo-travel-december-2025（直近7日以内の変更記事だが、料金が現行と異なる事実誤りのため修正）
- 円換算は各記事が採用している為替レートのまま再計算（差は数十〜百円程度）。予算表の見出し金額・合計は「約」の範囲内のため据え置き。graduation-trip-university-students-ranking-top12-2026 の「約40ドル≒約6,000円」は概数で誤りではないため据え置き
- 10記事の lastmod を 2026-11-14 に更新（情報確認日はESTA以外を再確認していないため据え置き）。title・seoTitle・description は変更なし
- 確認のみ：ETIAS は報道ベースで11/14時点も未稼働・開始日未発表のため、各記事の「2026年10月時点で未導入」は据え置き

### 確認結果
- `npm run build` 成功。out/ でハワイ・ボストン・LA冬・ラスベガスの title（変更なし）・本文の$40.62・dateModified=2026-11-14・PR表記を確認。公開記事に旧額「40.27」が値上げ経緯の説明以外で残っていないことを確認
- netlify.toml は変更なし

## 2026-11-13：ガラパゴス記事の季節の誤り（12月=乾季→ホットシーズン入り）を本文で修正、確認できない体験談を8記事で事実ベースに修正

### やったこと
- **galapagos-solo-travel-december-2025**（直近7日以内の変更記事だが事実誤りのため修正）：「12月は乾季(12月〜5月)の始まり」「雨が少なく晴天が続く」「湿度も低め」は誤り。チャールズ・ダーウィン財団（darwinfoundation.org の Visit Galapagos / FAQ）と Galapagos Conservancy（galapagos.org の Planning a Trip）で、12〜5月は暖かく雨の多いホットシーズン（にわか雨あり・海が穏やか）、6〜11月は涼しく乾いたガルーア（霧雨）であること、境目は年により1か月ほど前後することを確認。冒頭・「なぜ12月が最適か」の見出しと本文・FAQ Q2・まとめの計6か所を修正し、タグ「乾季」→「ホットシーズン」。title・seoTitle・description は10/25以前60日以内の変更のため据え置き（12/24以降の次回候補へ）
- **確認できない一人称の体験・架空の声の修正**（8記事）
  - losangeles-winter-female-solo-travel-december-2025：冒頭「一人旅歴5年の編集部が実際に検証」「リアルな体験談」、FAQ Q2「実際に検証済み」
  - solo-travel-language-barrier-trouble-guide-2025：冒頭「編集部が実際に遭遇したトラブル事例」
  - female-solo-travel-safety-packing-2025：冒頭「国内外50都市を訪れた編集部が実際に使って」、出典のない「使用者の92%が回答」、年齢付きの架空の体験者A・Bさんの成功・失敗談を「よくある被害の場面」に、Cさん（26歳）の活用例を場面例に書き換え
  - korea-female-solo-travel-2025：冒頭とFAQ A2の「実際に検証」「編集部の実体験」、description の「実体験ベースで」を削除（title/description は8/22以来の変更）
  - solo-travel-accommodation-trouble-guide-2025：冒頭「実際に遭遇した15の宿泊トラブル」「100軒以上の宿泊施設で得た実体験」、「実体験談：編集部スタッフが台湾で」を一般的なポイントに
  - taiwan-solo-gourmet-2025・taiwan-solo-budget-guide-2025：冒頭「台湾グルメ歴7年/一人旅歴5年の編集部が実際に検証」、FAQ の「編集部の実体験では」、description の「実体験ベースで」を削除
  - taiwan-solo-travel-packing-guide-2025：冒頭「実際に台湾を訪れて検証」、title・description の「実体験ベースで」を削除（title は語句削除のみの小幅修正）
- 9記事の lastmod を 2026-11-13 に更新（情報確認日は内容を再確認していないため据え置き）
- 対象外：solo-travel-emergency-trouble-guide-2025（draft・統合済み）

### 確認結果
- `npm run build` 成功。out/ でガラパゴス・台湾持ち物・女性防犯・韓国女性の title・本文（ガルーア／ホットシーズンの説明、書き換え箇所）・dateModified=2026-11-13・PR表記を確認
- netlify.toml は変更なし

## 2026-11-12：ドバイ・サウジアラビア記事の外務省危険レベルの誤りを修正（UAE「レベル0」→全土レベル2、サウジ「レベル1」→主要州レベル3）

### やったこと
- 外務省 海外安全ホームページの危険情報で中東・北アフリカ各国を照合（UAE・オマーン・カタール・クウェート・バーレーン＝全土レベル2（2026/6/25）、サウジ＝主要州レベル3（2026/10/22）、エジプト主要観光地・モロッコ・チュニジア主要部＝レベル1）。エジプト（「主要観光地レベル1」）・モロッコ（「全土レベル1」）の記述は正しいことを確認
- **dubai-solo-travel-guide-2025**：「外務省も危険レベル0（安全）」は誤り → 冒頭に「UAE全土レベル2（不要不急の渡航は止めてください）」の注意枠を追加。出典のない「女性一人旅推奨都市1位」「2025年の調査で女性一人旅に最適な都市世界1位」を削除。「世界治安ランキング3位・東京32位」を NUMBEO 2025 の実数値（安全指数83.8、東京75.3）に置き換え、一般犯罪の指標であることを明記。FAQ Q1 を修正。「一人旅歴5年の編集部が実際に検証」「リアルな体験談」を削除。description から「実体験ベース」「安心して楽しめる」を外し危険情報を反映（title/description は8/14以来の変更）
- **saudi-arabia-solo-travel-guide-2025**：「2025年10月現在、主要観光地は危険レベル1」は誤り → 2026/10/22のホーシー派攻撃を受けた引き上げ（リヤド・マッカ・マディーナ・東部州ほか8州レベル3、北部5州レベル2、空港利用を避ける注意喚起）を冒頭の注意枠で明記し、観光は見合わせるよう記載。「中東では比較的安全」の記述（治安環境・安全対策・FAQ Q1・Q8・まとめ）を修正。「一人旅歴5年の編集部が実際に検証」を削除。title/description は9/19にtitle変更があり60日以内のため据え置き（次回候補へ）
- **graduation-trip-university-students-ranking-top12-2026**：予算別の行き先に挙げたドバイに、外務省レベル2の注記を追加
- 3記事の lastmod を 2026-11-12 に更新（ドバイ・サウジは最終更新日も更新）。為替（1AED=42.9円・1SAR=40.9円）は実勢（43.4円・42.5円）とのずれが8%未満のため据え置き

### 確認結果
- `npm run build` 成功。out/ で3記事の title（変更なし）・本文（危険情報の注意枠・注記）・dateModified=2026-11-12・PR表記を確認。ドバイ記事から「危険レベル0」「女性一人旅推奨都市」「一人旅歴5年」が消えたことを確認
- netlify.toml は変更なし

## 2026-11-11：確認できない一人称の体験談・架空の調査を10記事で事実ベースに修正、ヨルダンの危険レベルの誤り（レベル1→全土レベル2）を修正

### やったこと
- **ヨルダンの危険情報の誤り**（jordan-solo-travel-guide-2025）：本文・FAQで「外務省の危険情報はレベル1」「中東で最も治安が良い」としていたが、外務省 海外安全ホームページ（ヨルダン、2026年6月25日更新）では**全土がレベル2「不要不急の渡航は止めてください」**。冒頭に危険情報の注意枠を追加し、「中東で最も治安が良い国」の見出し・FAQ Q1・まとめ・Q10の安全性の言い切りを修正。description から「初心者に最適」「実体験ベース」を外し「外務省の最新の危険情報」を追加。年齢付きの架空の「旅行者の声」3件を削除。為替（1JOD=210円、実勢約223円、ずれ6%）は据え置き
- **june-rainy-season-solo-travel-2026**：ヨルダンを6月の行き先に挙げている箇所に、外務省の危険レベル2の注記を追加
- **確認できない一人称の体験・架空の声の修正**（「一人旅歴5年の編集部が実際に検証」「編集部体験談」「実体験レポート」「〇〇さん（20代女性）」など）
  - solo-travel-fun-guide-2025：「編集部体験談」7件を「たとえばこんな場面」に書き換え。title/description の「実体験で分かった」「一人旅歴5年の編集部が実体験から語る」を削除（60日以内の変更なしを確認）、タグ「体験談」を削除
  - solo-travel-merits-demerits-2025：**出典のない「当編集部の一人旅経験者1,000人調査」セクションと、本文中の調査結果の数値（96.7%・89.3%・92.1%・86.7%、デメリット見出しの○%が経験 7件）を削除**。年齢付きの引用5件・活用例2件・「体験談」3件を、場面例に書き換え。title/description の「実体験で分かった」「実体験ベースで」を削除
  - halong-bay-solo-travel-guide-2025：架空の「参加した一人旅者の体験談」A〜Cさんを「タイプ別：英語ツアー/日本語ツアーの向き不向き」に置き換え。根拠のない「約80%が一人参加追加料金不要」を修正。description の「実体験ベースで」を削除
  - solo-travel-dining-complete-guide-2025：架空の「実体験レポート：鹿児島の田中食堂」を一般的な店選びのポイントに。description の「実体験ベースで」を削除
  - student-overseas-solo-travel-2025：架空の「先輩たちの体験談」A〜Cさんを「旅の経験を次につなげるコツ」に置き換え、冒頭の「学生時代に15カ国を旅した編集部」を削除
  - winter-solo-onsen-travel-2025：「筆者が実際に体験した15の温泉地」「実際に私は3回中2回、部屋のグレードアップを受けました」「実体験レポート」2件を修正
  - tunisia-female-solo-travel-guide-2025：冒頭とFAQ Q4の「実際に検証済み」を修正
  - galapagos-solo-travel-december-2025：冒頭の「実際に検証」と「筆者が訪れた際」の体験談を修正
  - tunisia・winter-onsen・student-overseas・galapagos は title/seoTitle を60日以内に変更しているため description は据え置き（次回候補へ）
- 10記事の lastmod を 2026-11-11 に更新（ヨルダンは最終更新日も更新）

### 確認結果
- `npm run build` 成功。out/ で jordan・fun-guide・merits-demerits・halong-bay の title・本文（危険レベル2の注意枠、書き換え箇所）・dateModified=2026-11-11・PR表記を確認。4記事の本文から「一人旅歴5年」「1,000人」等が消えたことを確認（残る「実体験で」は関連記事欄に出るエジプト記事のタイトル）
- netlify.toml は変更なし

## 2026-11-10：タイのビザなし滞在「60日」のまま残っていた2記事を修正、孤立記事3本を解消

### やったこと
- 外務省 安全対策基礎データ（タイ、2026年11月2日更新）で「2026年9月15日から日本国旅券所持者の査証免除滞在は60日→30日に短縮」「2025年5月1日からTDAC登録が必要」を確認。タイ関連の全公開記事を走査し、旧情報が残っていた2記事を修正（タイ個別記事は既に対応済み）
  - **asia-solo-travel-ranking-top10-2026**：FAQのビザ一覧表のタイを「60日（2024年7月〜旧30日から延長）」→「30日（2026年9月15日入国分から短縮）、TDAC事前登録が必要」に。表の他8か国（台湾90日・韓国90日・ベトナム45日・シンガポール30日・マレーシア90日・フィリピン30日・インドネシアVOA30日・カンボジア30日ビザ）も外務省で照合し、正しいことを確認。「（2026年3月現在）」→「（2026年11月現在）」。冒頭の「一人旅歴5年の編集部が実際に検証した」「リアルな体験談とともに」という確認できない体験表現を削除。為替行（USD・THB・TWD・KRW）は実勢とのずれが8%未満のため据え置き
  - **golden-week-overseas-solo-travel-2026**：入国要件表のタイを「不要（60日）／特になし」→「不要（30日、2026年9月15日入国分から短縮）／TDAC事前登録必須」に（TDACはGW時点でも必要だったため「特になし」は誤り）
  - 2記事の lastmod・情報確認日（・最終更新日）を 2026-11-10 に更新
- **孤立記事の解消**（どこからもリンクされていなかった3本に、文脈に合う本文中リンクを追加）
  - tochigi-solo-travel-2025 ← kanto-solo-travel-recommendations-2025（日光の項）
  - fujisan-fujigoko-solo-travel ← nature-solo-travel-domestic-2025（河口湖の項）
  - solo-travel-smartphone-passport-loss-guide-2025 ← solo-travel-trouble-guide-2025（パスポート紛失の項）
  - 走査結果：公開330記事で、存在しない記事・draft記事へのリンク、末尾スラッシュなしの /posts/ リンクは0件、孤立記事は3→0件

### 確認結果
- `npm run build` 成功。out/ で2記事の title（変更なし）・ビザ表（30日・TDAC）・dateModified=2026-11-10・PR表記を確認。リンク追加3記事で新リンクの出力を確認
- netlify.toml は変更なし
## 2026-11-09：トルコ3記事の遺跡入場料・ケーブルカー料金を公式料金に、ビザ要否の誤りを修正

### やったこと
- **turkey-izmir-ephesus-pamukkale-solo-5nights-7days-budget-150k-2026**：遺跡・博物館6か所を文化観光省公式（turkishmuseums.com、外国人大人料金）で確認して更新（エフェソス遺跡700TRY→40ユーロ（エフェス体験博物館込み）、パムッカレ＆ヒエラポリス700TRY→30ユーロ、エフェソス考古学博物館60TRY→10ユーロ、聖ヨハネ教会跡・アゴラ遺跡・チェシメ城（チェシメ博物館）60TRY→各6ユーロ）。予算表の入場料が上振れする旨を注記。根拠のないクレオパトラのプール料金と国内線「150TRY」を削除。**「日本人はe-Visa必要」という誤り**を外務省 安全対策基礎データ（90日以内査証免除・旅券残存150日以上）に基づき修正、ギリシャ・ヒオス島の「シェンゲンビザ必要」も誤りのため修正。リラ建て金額の円換算23か所を1TRY=3.15円で再計算
- **turkey-bursa-solo-1night-2days-complete-guide-2026**：ウルダー山ケーブルカー往復350→500TRY（Bursa Teleferik公式の料金表）。本文の円換算19か所を1TRY=3.65円→3.15円で再計算（予算表はタイトルの予算額があるため据え置き、注記を更新）
- **turkey-antalya-solo-travel-3nights-4days-budget-120k-2026**：ペルゲ遺跡 約700リラ→11ユーロ、アスペンドス劇場 約700リラ→15ユーロ（文化観光省公式）を4か所で修正
- **turkey-solo-travel-guide-2025**（直近7日以内の変更記事だが事実誤りのため修正）：ビザ欄「30日以内は不要」とFAQ「e-Visa必要」を、外務省情報どおり90日以内査証不要に修正
- 3記事の「一人旅歴5年の編集部が実際に検証した」という確認できない体験表現を「モデルプラン」に修正
- 為替：open.er-api.com 3.154円 / fawazahmed0 3.154円（2026-11-08〜09）、1EUR≒176.7円
- 4記事の lastmod を 2026-11-09 に更新（イズミール・アンタルヤは追加）、最終更新日・情報確認日を更新

### 確認結果
- `npm run build` 成功。out/ で4記事の title（変更なし）・本文（新料金・ビザ記述）・dateModified=2026-11-09・PR表記を確認
- netlify.toml は変更なし

## 2026-11-04：エジプト記事の入場料・為替更新＋韓国ビューティー記事の予算表整合

### やったこと
- **egypt-solo-travel-guide-2025**：主要遺跡・博物館14か所の外国人料金をエジプト観光・考古省公式（egymonuments.gov.eg、各ページのTickets欄）で確認して更新（ギザ遺跡群540→700、大ピラミッド内部900→1,000、エジプト考古学博物館450→550、シタデル180→550、王家の谷450→750、ツタンカーメン王墓900→700、ハトシェプスト270→440、ルクソール270→500、カルナック270→600、エドフ270→550、コム・オンボ270→450、フィラエ540→550、アブ・シンベル540+270→750（2/22・10/22は1,200）、エレファンティネ270→200、ヌビア博物館270→400 EGP）。スフィンクスの別料金（公式ではエリア入場券に含む）と、公式に存在しない「ツタンカーメンのマスク特別室500 EGP」を削除し、ツタンカーメン秘宝のGEM移設を注記。オーディオガイドを公式の75 EGPに修正
- 同記事の円換算を1EGP=3.11円→2.85円（2026年11月3〜4日、open.er-api.com 2.855円 / fawazahmed0 2.847円）で53か所再計算。タイトルに予算額があるため「予算25万円の詳細内訳」は据え置き、旧レート・入場料値上げの注記を追加
- 同記事のカイロ地下鉄運賃「全線均一6 EGP」→ 10〜20 EGP（2026年3月改定、カイロ県公式ニュース cairo.gov.eg で確認）
- **egypt-solo-travel-winter-packing-guide-2025**：為替「1USD=約30EGP / 1EGP=約5円」→「約55EGP / 約2.85円」。根拠のないミネラルウォーター価格（0.5-1EGP）を削除
- **korea-beauty-solo-travel-2025**：予算内訳の地下鉄を1,500→1,550 KRW（×10回=約1,820円）、朝食の掛け算ミス（2,520→2,820円）を修正。内訳を積み上げると約7.6万円になる旨と7万円に収める方法を注記
- 3記事の lastmod と最終更新日（情報確認日）を 2026-11-04 に更新

### 確認結果
- `npm run build` 成功。out/ で3記事の title・本文（新料金・新レート・注記）・dateModified=2026-11-04・PR表記を確認
- netlify.toml は変更なし

## 2026-10-28：為替レートのずれ修正（8%以上）＋ソウル地下鉄運賃の更新

### やったこと
全記事の「1通貨=○円」表記を抽出し、2026年10月27〜28日の実勢レート（open.er-api.com と fawazahmed0/currency-api の2ソースで一致を確認。ボリビアはボリビア中央銀行の公定レート 1USD=12.02BOB を確認）と比較。ずれが8%以上の記事を修正した。

- **本文の円換算を現地通貨価格から再計算**（タイトルに予算額がある記事は予算内訳表を据え置き、「旧レートで試算・現在は◯割上振れ」の注記を追加）
  - brunei-solo-travel-3nights-4days-complete-guide-2025：1BND 108円→123円、本文換算21か所
  - colombia-female-solo-travel-guide-2025：1COP 0.035円→0.050円、本文換算26か所
  - macau-solo-travel-guide-2025：1MOP 17.8円→19.5円、本文換算15か所
  - jakarta-solo-travel-guide-2025：1IDR 0.0097円→0.0087円、本文換算18か所（到着ビザ50万ルピアは現行のまま、2026年8月の値上げ案を注記）
- **為替レート行の更新＋注記**（本文換算は既に現行レート相当、または予算表据え置き）
  - asia-solo-local-food-guide-2025（MYR 33→39円ほか4通貨）、barcelona-winter-solo-travel-2025（1EUR 160→176円）、geneva-solo-travel-guide-2026・switzerland-zurich-solo-travel-4nights-6days-budget-350k-2026（1CHF 172→190円）、colombia-medellin-solo-female-complete-guide-2026（1COP 0.038→0.050円）、jakarta-bali-year-end-solo-guide-2025（1IDR 0.0096→0.0087円）、korea-solo-travel-cost-2025（1KRW 0.107→0.119円）
- **変動相場・高インフレ通貨は注記で対応**
  - bolivia-solo-travel-2025・bolivia-uyuni-solo-female-complete-guide-2026：2026年6月の変動相場制移行（BCB）を明記、1BOB≒13円に更新
  - argentina-solo-travel-guide-2025・argentina-buenos-aires-solo-travel-4nights-6days-budget-200k-2026：1ARS 0.14〜0.15円→0.10円
- **ソウル地下鉄の初乗り運賃**：2025年6月28日に1,400→1,550ウォン（交通カード）へ値上げ済みなのに旧料金のままだった5記事を修正（korea-christmas / korea-female / korea-male / korea-beauty / korea-solo-travel-cost）。korea-female の「T-moneyで約10%割引」という誤記も修正
- 変更した19記事の lastmod を 2026-10-28 に更新（なかった3記事は追加）。情報確認日がある記事は、何を再確認したかを併記して更新

### 確認結果
- `npm run build` 成功。out/ で brunei・bolivia・colombia-medellin・korea-christmas の title・本文・dateModified を確認
- netlify.toml は変更なし

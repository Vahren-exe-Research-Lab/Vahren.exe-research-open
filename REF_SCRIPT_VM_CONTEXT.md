# Script grammar, command VM, context and timing — curated A/T005–T010

Target: Hakushin ver0.67 original PE SHA256 EVID-0283. Original-script/native x86 clauses STATIC, proposed implementation INFERRED, unobserved runtime effects VERIFY. Original gameplay Golden PASS=0, strict MATCH=0.
Authoritative owners: data/T005_FORMAL_GRAMMAR.md, exe/T006_TARGET_DISPATCH.md, data/T009_CONTEXT_MODEL.md and data/T010_EVENT_SCHEDULER.md. Check their correction history, not early checkpoint text in isolation.

## 1. Grammar and variant lookup (T005)
- ver0.67 has 590 script DATs, normally CP932; named structures with one parent, if/rif/while, battle blocks, line/block comments and context-sensitive semicolon handling. Switch/case/foreach/default have no use in this target corpus; later-language features are not automatically compatible.
- Expressions rank multiplication/division before addition/subtraction before comparisons, AND before OR. An @ prefix may mean a string variable; a standalone @ as a property is explicitly present but null/suppressing. Keep these separate in the AST.
- Generic scenario-qualified property lookup checks qualified child→ancestor keys before unqualified child→ancestor keys; ancestral member@rsc=@ can conditionally suppress ordinary child member. Specialized list/member reader behavior remains VERIFY.
- Duplicate assignments depend on key and parser: generic property insert-if-absent vs special/list callbacks that may clear/rebuild/merge. The independent 2017 parser's overwrite semantics do not establish ver0.67 behavior.
- Source: data/T005_FORMAL_GRAMMAR.md, grammar, explicit-null, inheritance and callback crosswalk. Any earlier denied owner HANDOFF edit remains BLOCKED and is not re-submitted here.

## 2. Command dispatch and stateful execution (T006/T010)
- Registry maps event/call to opcode0, routine to opcode1, save7, wait9, battleEvent10. Missing registry command leaves sentinel 0x80000008 and runtime cleanup/return: source typos chat3/eras/fafeout are ignored, not automatically corrected or syntax-fatal.
- event/call and routine invoke common native 0x4321B0 using different flags/return conventions and scene-dependent event markers; cannot collapse AST operations. wait stores counter at engine+0x1EED58 and resumes per interpreter pass; it is not OS sleep.
- battleEvent: 0x4930C0 evaluates registered ScriptIF roots at the three confirmed 10-tick call sites (0x492E9B, 0x492FB8, 0x49B354). A true normal if is recorded in the executed AST-pointer set (battle object +0x1EEDE8; 0x493178–0x49318F), rather than physically removed from the registered list; rif skips this insertion. A root false does not run else. 0x493300 processes the top execution frame, and a yielding command stops the remaining root scan. Distinct from ordinary scene-event invocation. See REF_SIMPLE_BATTLE_ENGINE.md §23.12 for the static cross-check and bounded DAT graph.
- Battle clocks: getTime uses resettable +0x1EED60, isInterval uses absolute +0x1EED64, getLimit uses independent 10-tick cadence. resetTime clears only the former; native isInterval(n>0) rounds n to 10*ceil(n/10). Actual per-scene display/tick outcomes remain VERIFY.

## 3. Original context defaults, duplicate precedence and corrected clamps (T009)
- Normalized context.dat SHA256 EVID-0143, 204 active assignments / 203 unique keys. battle_fast first on at line42 and later off at line83. Original generic target parser uses insert-if-absent, so effective loaded battle_fast=ON, while hardcoded fallback=off. The earlier 2017-parser “last wins/off” conclusion was superseded.
- Runtime context conversion varies by key: some values are raw integers, some are multiplied by 0.01, zero may be a preserve-default sentinel, and some scale is applied by the later consumer rather than at parser initialization. Model raw assignment, compiled result and consumer-time value separately.
- IMPORTANT ERRATUM: older T009 checkpoint32 said no initial capacity24 clamp at an early write site. Later checkpoint33 found 0x45C4EA..0x45C509 post-override MAX24 for scenario spot_capacity and war_capacity, with no minimum clamp on negative signed values. support_range/my_range/myhelp_range get MIN1. Spot-specific capacity zero falls back to scenario value before MAX24, and negative Spot.capacity can remain negative.
- Target hardcoded fallback values differ from newer Vahren701 and independent 2017 code (e.g. employ_range target1 vs independent2, btl_unitmax target500 vs independent300). Do not import newer defaults into ver0.67. Source: data/T009_CONTEXT_MODEL.md, native fallback/typed consumer sections and checkpoint33 correction.
- REIMPLEMENT/VERIFY: execute duplicate resolution per key, then typed compile and late normalization; identify actual legal scene state and downstream negative-value behavior before Golden. Old game gameplay PASS0, strict MATCH0.

## 4. イベント演出命令：画像の寿命・全画面フェード・カメラ・待機（2026-12-15、STATIC / FILE / MODEL）

対象：新約迫真戦記ver0.67同梱の通常PE32（公開証拠ID EVID-0283、2,910,720 bytes）、比較用Vahren701同梱PE32（2,957,824 bytes）。配布ZIPから実行ファイルを取り出し、objdumpのx86 Intel表記・PEセクション対応・文字列・定数・ジャンプ表を読み取り専用で照合した。以下は特記しない限りver0.67のVA。§2の既知wait opcodeを引数なしの場合まで追補し、既存の戦闘技cutinや音声フェードと区別する。STATICは局所命令の観察、FILEはDATの限定字句走査、MODELは独立した数式の検算。ゲーム実行・描画の一致・全場面の挙動は未確認。

### 4.1 登録名とディスパッチ

ver0.67の登録0x4A01D5–0x4A1243、ディスパッチ0x4A1310の表0x4A635C。Vahren701のディスパッチ0x49650C・表0x49C124を照合。以下の命令のopcodeは両版で一致したが、全実装の一致を意味しない。

| 登録名 | opcode | ver0.67ハンドラ入口 | Vahren701ハンドラ入口 |
|---|---:|---|---|
| wait | 9 | 0x4A17D8 | 0x496A88 |
| erase | 16 | 0x4A1F48 | 0x497382 |
| fadeout / fadein | 20 / 21 | 0x4A2265 / 0x4A22D7 | 0x497949 / 0x4979CD |
| shake | 25 | 0x4A27B7 | 0x49809A |
| backScroll / scrollSpeed | 28 / 29 | 0x4A28C5 / 0x4A28E4 | 0x49818C / 0x4981AA |
| scroll / scroll2 | 30 | 0x4A290A | 0x4981DC |
| image / face / picture / picture2 | 47 | 0x4A3BFE | 0x499888 |
| face2 | 48 | 0x4A41D6 | 0x499EE6 |
| showImage / showFace / showPict | 49 | 0x4A4885 | 0x49A631 |
| hideImage | 50 | 0x4A4D57 | 0x49AB0F |
| showPicture / hidePicture | 54 / 55 | 0x4A529F / 0x4A56A8 | 0x49B0DD / 0x49B467 |

同じopcodeでも命令名を再検査する分岐がある。特にpicture2、scroll2を単純な別名へ畳み込まない。face2とshowPicture/hidePictureは入口のみ確認し、以下の画像規約を自動的に適用しない。

### 4.2 画像表示・個体識別・消去

- opcode47の短形式（1～2引数、0x4A3BFE–0x4A3CFE）は新規表示ではない。第1引数を評価（0x49C450）した完全名で文脈+0x1EEC0Cの同名範囲を取得（0x49F410）し、各要素の画像へ符号反転したduration（省略20）を0x543CA0に渡して消去側のフェードを予約し、該当登録を除去する。3引数以上は新規表示の分岐。負・0の特殊durationは通常の正値と区別して追試する。
- opcode47の長形式：picture(name,x,y[,layer[,duration[,w,h[,alpha]]]]) の局所規約。x,yは画面幅/高さに対する百分率で、中心アンカー。layer省略0（画像+0x18）、duration省略20、w,h省略又は0は画像元寸法、正はpx、負は元寸法に対する絶対値の百分率。alpha省略255（画像+0x20）。0x4A3D34–0x4A4089を照合。寸法の分岐条件は引数数>=6なのに第7引数も読むので、幅だけの6引数形式の安全性は未確認。幅と高さを対で扱う。
- 0x4A3E0B–0x4A3E6Eは評価済み名前の最初の@より前を画像読込みに使う。一方0x4A4170–0x4A419Eは完全名で登録する。よって資産IDと表示インスタンスの検索キーは区別する。文字列変数を表す@とは評価段階が別。
- picture2は0x4A3E8A–0x4A3EC7で資産フォルダをpictureに変更し、画面内への位置補正を無効にする。0x4A40BA–0x4A4118：通常のpictureでは画面幅W・画像幅w・指定xに対して、L=trunc(W*x*0.01+0.5)-trunc(w/2)、L=max(0,L)、L+w>=WならL=W-w。縦も同様。画像が画面より大きい場合は最後に負の位置になり得る。picture2ではこの補正を飛ばす。例えばW=800,w=200,x=0なら通常0、picture2は-100。負座標の丸めは単純なfloorや負の四捨五入とは異なる。
- opcode49（0x4A4885–0x4A4D57）は別の座標規約。x,yが非負なら画面左上からのpx、負なら画面寸法に対する絶対値の百分率。画像左上を指定し、中心補正・画面内クランプを行わない（0x4A48DF–0x4A4949、0x4A4C8C–0x4A4CB5）。showImage / showFace / showPictの資産接頭辞はそれぞれimage/、face/、picture/（0x4A4A33–0x4A4AC2）。hideImageはopcode50の0x4A4D57–0x4A4E49で同名範囲のフェード予約と登録除去を行う。
- eraseはopcode16の0x4A1F48からPlayerの0x52BFF0を引数0で呼ぶ。このハンドラはDAT引数を参照しない。0x52C019–0x52C069の+0x45Eフラグ、0x52C0E0–0x52C154の型・場面による分岐、0x52C164以降の会話ウィンドウ処理を確認した。名前付き画像のフェード除去経路と異なり、すべての画像を一律破棄する命令と定義できない。全場面の残留対象はVERIFY。

### 4.3 個別画像のフェードと全画面フェード

個別画像の0x543CA0はsigned durationを受け、+0x10に絶対値、+0x14に非負のとき1（出現側）、+0x18に画像のその時点のalphaを保存。出現側は画像を描画登録しalphaを0にする。0x543CF0の更新はkを先に増やす。正の長さN、保存alpha Aが0..255なら、出現側はtrunc(A*k/N+0.5)、消去側はtrunc(A*(N-k)/N+0.5)。k==Nで出現側はAに確定、消去側は描画登録解除（0x4C5C40）と画像解放。k>=Nで更新物を解除する。0x543CA0の長さに最小10のクランプはない。0は後段除算の分母になるため通常の即時表示/消去と決めつけない。

全画面fadeout/fadeinは別の実体である。opcode20/21はduration省略20、0x543AE0で最小10。0x543A30が黒い全画面矩形（0x542DB0、矩形+0x18=100）を作り、出現する黒幕の初期alphaは0、消える黒幕の初期alphaは255。0x5433D0は描画と更新を登録し、文字列sheetの集合処理を呼ぶ。両コマンドはAL=1を返す（0x4A22D0、0x4A235B）。VMの全場面の停止時間は呼出側も含めて別途検証する。

0x543B10の更新では、fadeout側に限り0x87F650!=0、又は0x87F5D0!=0かつ0x87F6F0!=0で進行を保留する（フラグの完全な意味は未確定）。進行できる更新ではkを加算してq=min(255,trunc(255*k/N+0.5))を計算し、fadeoutはq、fadeinは255-qとする。完了時に255/0を明示設定する。例えばN=20,k=10なら全画面のout/inは128/127、A=255の個別画像のout/inは128/128になる。丸め順序も異なる。

fadeoutのID10001（0x431F90）、fadeinのID10000（0x48A590）では、fadeout完了側0x543C52–0x543C6Dが更新物を解放フラグ0で登録解除し黒幕を残す。fadein入口0x4A22FB–0x4A2325はグローバル0xAC08F8にある旧黒幕を描画解除・解放してから新しいalpha255の黒幕を生成。fadein完了側0x543C6E–0x543C8Aは描画解除と更新物の解放を行う。よって黒幕保持と次のfadeinを単なる同一の連続補間に畳み込まない。重複・割込み・例外経路はVERIFY。Vahren701でもfadeout/fadeinの入口（表）と0x505A00の最小10、0x505A20の更新を照合した。


### 4.4 scroll・backScroll・waitの協調

scrollとscroll2はopcode30だが、0x4A290A–0x4A294Dが命令名scrollを再検査し、通常scrollだけが現在の画面原点（文脈のカメラ+0x14/+0x18）を0xB138BC/C0へ保存する。scroll2はこの保存を行わない。backScroll（0x4A28C5–0x4A28E4）は保存値を0x5202E0へ渡す。保存域は0x4A12A7–0x4A12B3で初期化される1組の座標であり、復帰先のスタックではない。通常scrollを重ねると直近の原点が保存される。

scrollの2引数経路0x4A295E–0x4A29AFは座標変換0x4C1770を介す。1引数経路0x4A29B6–0x4A2ABCは名前の検索0x49E490/0x49E6B0/0x49E780、さらに別の参照解決を試み、得た矩形の中心を0x5202B0へ渡す。0x5202B0は画面半幅・半高さを引いて画面左上の目標に変換する。0x5202E0は地図/表示範囲に基づく境界補正の後、Player+0x438/+0x43Cに目標座標、+0x440に初期速度係数0.33（定数0x63B1B8）を設定する。backScrollは中心変換を再度行わない。

scrollSpeed（0x4A28E4）は評価値の整数を+0x440のdoubleへ直接書く。次のscrollの目標設定で0.33に戻る。0x5203A0–0x520536は、整数化距離d=trunc(sqrt(dx²+dy²))と速度sを用いる。通常の有限非負値では、s<1かつd>4なら一更新の移動量m=clamp(trunc(d*s+0.5),4,96)、s<1かつd<=4ならm=d、s>=1ならm=trunc(s)。その後方向別の成分を整数化し各軸で過大移動を補正する。移動成分が両方0になると目標座標を番兵0x80000008に戻し、係数を0.33へ戻す。一定時間の線形補間ではない。座標変換の場面差、負値・零速度、整数化により止まる端点、実際の画面はVERIFY。

wait（opcode9、0x4A17D8–0x4A18AC）の引数有無は意味を変える。数値あり：文脈+0x1EED58が番兵0x80000008なら評価値nを格納して実行位置を戻す。次回以降は1ずつ減算し、正の間は同じ命令を繰り返す。0以下で番兵を復元し再試行位置への巻戻しをしない。通常の符号付きn（番兵値と整数オーバーフローを除く）では初回登録後の再訪はmax(1,n)回。0を指定しても初回で素通りとはならない。通常/別実行モードで+0x1EED8Cまたは+0x1EEDD8の実行位置を戻す。

wait()（引数なし）：0x520280のカメラ検査（Player+0x438が番兵でない、又は+0x468と+0x46Cが異なる）で待機中かを判定する。文脈+0x1EEC3C==2かつ+0x1EEC44==0の場合は追加で3つの管理オブジェクトを0x515490で検査する。各管理の+0x48～+0x4Cの配列を走査し、要素+0x1867C==0かつ（+0x186B4!=0又は+0x186C0/+0x186C8が番兵でない）なら待機を継続する。対象操作の完全な意味は未確定。条件なしのクリック待機やすべての演出終了待ちとは定義しない。Vahren701の0x496A88–0x496B69でも引数別の経路と数値カウンタ（+0x1EEAE8）を確認。各VMパスと実時間との対応は未測定。

### 4.5 イベントshake

opcode25の0x4A27B7–0x4A284Bは引数なしでduration=50、振幅=8、1引数ならそのdurationと振幅8、2引数以上は先頭2値を0x4C3140へ渡す。AL=0を返す。戦闘技のshake（REF_SIMPLE_BATTLE_ENGINE.md §33.1）と共有する更新経路だが、既定振幅を同一視しない。

0x4C3140は共有の残り回数+0x3CE4が0のときに乱数で角度を決める（0x65D2B8≈π/4、0x65D2B0≈π/2、0x63B080=1/32768）。更新中に新しいshakeを要求すると角度を抽選し直さず、残りを旧残りの5による剰余+新durationにし、+0x3CF0の振幅を置換する。0x4C3F19–0x4C3F4Eでは正の残りを減らした後、5で割り切れるとき+0x3CE8の角度の符号を反転する。複数の独立波形の単純合算ではない。画面全体の最終座標、乱数消費順、他の演出との優先順位はVERIFY。


### 4.6 DATでの使用箇所・再現用の検算

FILE：配布ZIP内script配下590件のDATをCP932で読取り、ブロック/行コメントを正規表現で除去後、大文字小文字を区別しない命令名＋同一行・入れ子括弧なしの呼出しを抽出。コンマで引数数を推定した。文字列リテラルや条件分岐・継承・実行回数を完全には解析していないため、以下は限定字句出現数のみ。

| 命令 | 出現数 | 引数数の内訳 |
|---|---:|---|
| picture | 2809 | 1:774、2:678、3:204、4:348、5:792、7:6、8:7 |
| picture2 | 14 | 1:3、2:1、4:5、5:1、8:4 |
| image | 90 | 1:45、2:1、3:29、4:6、7:9 |
| hideImage | 12 | 1:6、2:6 |
| erase | 38389 | 0:38386、1:2、3:1 |
| fadein / fadeout | 1307 / 1394 | 全て1 |
| scroll / scroll2 | 1624 / 13 | scrollは0:3、1:1605、2:16、scroll2は全て1 |
| backScroll | 108 | 全て0 |
| wait | 17255 | 0:1199、1:16056 |
| shake | 2659 | 0:3、1:2656 |

MODEL：正の期間N=1..60、k=0..N、alpha∈{0,1,31,80,127,128,200,254,255}で画像の入/出フェードと画面の補数を整数式（2*n+d)//(2*d)とFractionによるfloor(n/d+1/2)で比較。丸め境界1件、最小期間入力-5..100、数値wait入力-10..100も検算。カメラはd=0..500、s∈{0.1,0.33,0.99,1,2,16,100}のスカラー移動量のみ。pictureは画面幅800・画像幅1,2,101,800,1000・x=-20,0,25,50,100,120の座標とクランプ順序。shakeは旧残り0..100、新duration1..100と符号反転回数の算術を比較。合計49,896件のassert成功。x87丸め誤差・実行命令のエミュレーション・画面描画・VMの完全な実行試験ではない。

VERIFY：画像未発見、同名の複数表示、同一ID再表示と消去の競合、0や負のduration、全画面フェードの割込み、入力待ちとの違い、カメラの場面差、scroll→scroll2→backScroll、wait()とユニット操作、連続shakeの画面結果。確認済みの局所規約を基に、自作画像と合成イベントで実機フレーム・操作完了・保存復帰を独立に検証する。原作DAT、画像、実行ファイル、私的記録の転載なし。

## 5. 明示会話の文字送り・区切り・入力と自動進行（2026-12-15、STATIC / FILE / MODEL）

対象：ver0.67同梱PE32（公開証拠ID EVID-0283、2,910,720 bytes）と比較用Vahren701同梱PE32（2,957,824 bytes）。提供ZIPから実行ファイルを読み取り専用で抽出し、objdumpのIntel表記・PEのセクションとRTTI/vtable・文字列・定数を照合した。以下のVAは特記しない限りver0.67。REF_SIMPLE_BATTLE_ENGINE.md §23のopcode11と戦闘発言の記録を補足する。ここで扱うMessageWndの明示会話は、戦闘中に自動で出る顔付き発言やFullbody発言の文字更新器とは別である。

### 5.1 会話ウィンドウと命令形式

既知のmsg/talk/chat、末尾2付きの命令はopcode11（0x4A1978）、Playerの0x52B600を経由して0x4DAAD0を呼ぶ（0x52B725）。MessageWnd実体は0x8B9FC0、主vtable 0x6391CC、副vtable 0x639224。RTTIのcomplete object locator 0x63E1CCは副基底変位+0x28を記録する。副vtable+4は0x4DBA80（更新）、主vtable+3C/+40は0x4DBCB0/0x4DBCE0（入力押下/解放）。更新器のthisは全体先頭+0x28なので以下のフィールド表と命令変位を混同しない。

末尾2付き命令の分岐0x4A19F3はMessageWnd+1E8（0x8BA1A8）を1にする。0x4DADB1–0x4DADD1では通常の窓上端は画面高-窓の高さ、フラグありなら60px。横は0x4DADD1–0x4DADFAで画面幅を基準に中央配置。0x4DAE91でフラグを消す。少なくともこの生成経路では2系統の違いは配置であり、即時文字表示・自動送りの別命令とは断定しない。

### 5.2 本文の制御記号はCP932バイト位置を持つ

0x4DAAD0の本文生成・文字列処理の後、0x4DAC01–0x4DAD60が加工済み本文を走査する。0x4DAC38はマルチバイト先頭判定0x5B6D85、0x4DAC5Eは次文字の取得0x5B6D9Dを呼ぶ。したがって文字コード中の第2バイトをASCII記号として単純に検索しない（例：CP932全角空白の後続バイト0x40）。

| 記号 | 境界配列への登録 | 本文の扱い・配置 |
|---|---|---|
| @ | 現在のバイト位置を登録（0x4DACC3–0x4DACE3） | バッファ内に残り、次の区間で改行として扱う |
| # | 現在のバイト位置を登録（0x4DACF8–0x4DAD48） | 0x4028F0で1バイト削除。同じ位置から走査継続 |
| $ / LF | この走査では登録しない | レイアウトの改行分岐 |

0x4DAD4F–5Cで最後に-1の番兵を追加。0x4DAEF0の0x4DB028–4DB04Dは配列の現在位置を長さとして本文先頭を0x4DB230へ渡す。-1は全体。区間ごとに前の文章を置き換えるページ方式ではなく、本文の累積する先頭部分をレイアウトする経路である。例えば合成本文「A#B@C$D」は加工後「AB@C$D」、境界[1,2,-1]で、順に「A」「AB」「AB@C$D」が対象となる。連続する#は同じバイト位置の複数境界を作り得る。レイアウト0x4DB3C8–D5、0x4DB608–17、0x4DB87E–8Cで@/$/LFを確認した。

境界配列の初期化は100個分（400bytes、0x4DAB0F–37）、行矩形・前線は20個分（0x4DAD67–98）。局所登録処理の全入力安全性や他の上限は未確認であり、これらを安全な入力上限とみなさない。合成実装では明示的な容量検査を持つこと。


### 5.3 文字の描画は行の水平ワイプ

0x4DB230はGDIのGetTextExtentPoint32A/WとTextOutA/Wを使用し、行矩形を計算する。本文の幅制約は矩形幅-24（0x4DB26C–7B）、行間の更新には48px（0x4DB486、0x4DB992）が現れる。特殊フォント・折返し条件・全場面の座標変換はVERIFY。0x4DAD80–98で行ごとの前線を-255に初期化する。

| MessageWnd全体先頭からの変位 | 今回確認した用途 |
|---|---|
| +1E0 / +1E4 | 明示会話側の状態印 / 押下ラッチ |
| +1EC | 加工済み本文 |
| +208 / +20C / +210 | 境界カーソル / 境界数 / バイト位置配列 |
| +3C0 / +3C4 | 自動進行用カウンタ / 比較閾値 |
| +3C8 / +3CC / +50C | 行数 / 行矩形（16bytes刻み） / 各行の前線（4bytes刻み） |

更新0x4DBACC–0x4DBAFCは行順に前線と各矩形のright（+3D4+16*i）を符号付き比較し、front<=rightの最初の行だけを0x4DBC4F–56で+80する。0x453C20で再描画してその更新を戻る。全行を同時に増加させる処理でも、文字数を1ずつ増やす処理でもない。比較対象は格納されたright座標で、常に幅right-leftと読み替えることはできない。初期化済み前線-255、right>=0の固定矩形の単純モデルなら、その行の更新数はfloor((right+255)/80)+1となる。実時間に換算するための実機計測は未実施。

0x453D91–0x453DC1は行矩形・前線を0x563910の共用ピクセル処理へ渡し、最後の幅調整引数は0。0x563A3D–0x563AAFはPtInRectで最初の該当矩形を求める。通常の対象画素で矩形左端L、画素x、前線Fとすると、0x563A7B–0x563AF0はx<L+Fなら前景のalphaを255にする。それ以外はa=255-trunc(255*(x-L-F)/(255+w))を算出（w=0）。a<=0で前景を出さない。通常の該当画素の整数モデルではa=clamp(255-(x-L-F),0,255)で、255px幅の濃淡が横に進む。背景とのRGB合成（0x563B08–BA7）や別のカラーキー枝（0x563BD3–EC）もあるため、全フレームバッファに対する一律のalpha式とはしない。文字単位の透明度変更というより、ラスタ化された行のマスクである。

次の区間へ進む0x4DAEF0は本文の累積部分を再配置するが、行前線の初期化ループは新規会話側にある。同一行の前線が残ることを考慮し、各クリックで全行を最初から再生する設計にはしない。行再配置・短い区間・早送り時の最終表示はVERIFY。


### 5.4 クリックと自動進行の時計

主vtableの押下0x4DBCB0は+1E4が番兵0x80000008かつ引数の印が真なら0を設定する。解放0x4DBCE0はラッチを番兵へ戻し、座標変換0x455D90とPtInRect（+120の矩形）を確認する。内部で+208<=+20Cなら境界カーソルを増やし、増加後も範囲内なら0x4DAEF0(1)、超えればVM側+1EF150とMessageWnd+1E0を0にする（0x4DBD35–6C）。最後に文脈の仮想+24へchangeを送る。解放側のこの局所経路では、行前線の完了を条件にしていない。よって「表示途中のクリックは必ず全文表示に切り替えるだけ」と固定しない。押下ラッチ・矩形外クリック・別の入力経路を区別する。

0x4DAEF0内0x4DAF7F–A1は自動進行の閾値をINT_MAXにし、所有者から辿る文脈+1B8内の+50/+54が両方0のとき150へ置換、カウンタ+3C0を0にする。フラグの意味は未確定。0x4DBBF8–4DBC4Dは前線更新を終えた側で、カーソル<=境界数のときカウンタが閾値以下なら1加算し、閾値を超え、かつ押下ラッチが番兵なら境界を進める。閾値150の局所モデルでは151回の対象更新が必要。表示途中の更新とは別の時計であり、常に150フレーム後に送りが発生するという仕様ではない。最終境界後は0x4DBC78–85でVMと明示会話の印を消す。停止解除、実時間、他の入力経路との競合はVERIFY。

### 5.5 Vahren701との照合

Vahren701ではMessageWnd実体0x6903E0、主vtable 0x63D9F0、副vtable 0x63D684（COL 0x643280、副基底+28）。更新0x59B240、押下/解放0x59B630/0x59B660。@の境界登録0x59A4C4–505、#の登録・除去0x59A50A–557、末尾-1登録0x59A583、前線-255初期化0x59A5A0、比較0x59B2E1–308と+80更新0x59B359–363を照合した。累積本文の更新入口0x59A770、閾値INT_MAX/150の選択0x59A809–846、自動進行側0x59B593–609も対応する。全体先頭の行数+3C0、行矩形+3C4、前線+504などオフセットは異なる。両版で上記の局所構造を確認したが、Vahren701の画素合成の全枝まで同一とはしていない。

### 5.6 DATの字句集計と合成検証

FILE：ver0.67のscript以下590 DATをCP932で読み、正規表現でブロック/行コメントを除去し、同一行・入れ子括弧なしのmsg/talk/chat（末尾2も検索）呼出を抽出した。50,112件（msg 37,507、chat 12,596、talk 9）、コンマ区切りによる引数数推定1/2/3は6,988/30,629/12,495。最終引数候補に@を含むもの24,937、#を含むもの7,375、両方3,018、いずれか29,294、$を含むもの18,426。@/#/$の文字出現数31,327/8,301/22,758。末尾2付き命令はこの限定抽出では0件。文字列の評価、入れ子式、実行経路、複雑な引数は完全には解析しておらず、実際の発動回数や制御記号数ではない。

MODEL：合成CP932文字列0～5文字（ASCII制御記号・全角空白等を含む）についてバイト走査と文字単位参照モデル37,449件、行前線の順次更新2,690件、通常対象画素の勾配114,912件、有限閾値と入力ラッチの時計3,216件を独立した数式と比較し全158,267件一致。原本命令のエミュレーションや実機実行ではない。検証範囲外の入力を成功扱いしない。

実装時の受入候補：@/#/$の混在と連続区切り、CP932相当の文字境界、累積表示と行折返し、前線による文字途中の濃淡、途中クリック、最後の区間終了、末尾2付きの窓位置、条件付き自動送り、入力ラッチ、保存復帰。独自の文字数基準の演出・固定時間のタイムラインと原作互換の状態管理を分ける。全画面の実機・GPU表示、フォント、入力とVMの完全な順序は未確認。

## 2026-12-19 戦闘スクリプトの時間の換算（STATIC、0x492D80・0x5656A0）
- getTime は戦闘のコマ数（+0x1EED60、1コマごとに +1）。普段の速さは 25 コマ/秒なので、getTime ≧ 30 はおよそ 1.2 秒、< 1333 はおよそ 53 秒。
- getLimit は 10 コマごとに 1 減る（0x5656A0）。getLimit 500 は残りおよそ 200 秒。
- isInterval(n) は n を 10 の倍数に切り上げ、絶対カウンタ +0x1EED64 で判定する（285 → 290 コマ ≈ 11.6 秒、345 → 350 コマ = 14 秒）。
- 高速（100 コマ/秒）のときは実時間が 1/4 になる。実機での確認は未実施。

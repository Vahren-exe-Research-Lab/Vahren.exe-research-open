# UI の仕組み（手書き。2026-10-29 Claude）

ゲームの画面部品（ウィンドウ）について、分かっていることのまとめ。アドレスの詳細は REF_ADDRESSES.md、オフセットは REF_STRUCTS.md。

## ウィンドウはグローバルの実体

- ゲームの画面部品は、ほとんどが起動時に作られるグローバルの実体（1 種類につき 1〜2 個）。一覧は REF_ADDRESSES.md の「グローバルのウィンドウ実体（自動）」。
- クラス名は RTTI に残っている（StatusWnd、ChoiceWnd、WarWnd など 180 クラス）。共通の土台は `FrameWnd → FrontView → Actionable`。
- `+0x84` が表示中の印、`+0xA4` が状態（通常 0x80000008）、`+0xBC` が名前。［WarWnd・TempStatusWnd で確認］

| 実体 | アドレス | 用途 |
|---|---|---|
| ChoiceWnd | 0x8BB6D8 | DAT の `choice` の選択肢 |
| StatusWnd | 0x67E978 | ユニット詳細（ボタンあり） |
| TempStatusWnd | 0x8BCD48 | 一時のユニット詳細。DLL の v4 一覧はこれでパネルを出す |
| WarWnd（名前 'war'） | 0x8BA538 | 戦闘時の「出撃するユニットを選んでください」 |
| MessageWnd | 0x8B9FC0 | 会話の文章 |
| GameManager | 0x8BE2F0 | 全体の管理・スクリプト VM（基準 G） |

## ユニット詳細パネル（StatusWnd）

- 組み立ては 0x55BC60。表示中に何度も（1 回開くと 10 回前後）組み立て直される。［実機確認］
- 雇用・召上げ・解雇・アイテムのボタンが出る条件（§93）:
  1. ユニットがいる場所がある（0x583CF0）
  2. その場所の勢力がプレイヤーの勢力（勢力 +0x1D）。同盟国にも出ない
  3. 出撃するユニットを選んでいる最中ではない（WarWnd +0x84）
  - そのうえで、陪臣（+0x7A）なら「召上げ」、そうでなければ「雇用」。マスター（+0x74）には「解雇」が出ない。
  - DAT のユニット・クラス設定 `noremove_unit` / `noemploy_unit` / `noitem_unit` でも個別に消せる（推定: "on" なら出さない）。
- ボタンの正体（§95）:
  - 組み立て時に、ボタンの枠と文字をパネルの画像に**描くだけ**（0x455520）。描いたボタンごとに印 +0x1C4〜+0x1C7 を立てる。
  - 矩形は全パネル共通のグローバル（0x68B578 雇用/召上げ、0x68B568 解雇、0x68B588 アイテム）。
  - マウス押下（仮想関数 15 = 0x560650）は、印が立っているボタンの矩形だけを当たり判定し、+0x1BC に番号を入れる。印が全部 0 なら何もしない。
  - マウスを離す（16 = 0x560CA0）は、+0x1BC が「なし」（0x80000008）なら何もしない。番号が入っていれば、印を確認し直さずにその動作（解雇など）を実行する。
  - したがって「押す前に印を 0、+0x1BC をなしにする」ことでボタンは動かなくなる。見た目を消すには、描く処理（0x455520 の 6 か所の呼び出し）も止める必要がある。設計は dev_lab\docs\DAT_UI_V4_STATUS_PANEL.md。

- 出す項目（組み立て 0x55BC60〜0x560600 が参照する文字、静的 2026-12-14）：名前（unit/name）、種族（race、race_suffix を「  (…)」で付ける）、性別（男性・女性）、クラス、Lv、身分（一般・上士・重臣・宿将・マスター・傭兵・浪人・陪臣）、EXP・所持金・戦功値・忠誠・信用度・陪臣数・維持費、移動型、HP・MP・攻撃・防御・魔力・魔抵抗・素早さ・技術・HP回復・MP回復・移動力・召喚・財政力、技（skill）、耐性。
- 耐性の行（0x5602D4〜）：ユニットの consti の組（名前と段階）を並べ替えてから（0x40B440、比べる関数 0x40B550。推定：属性の並び順）、1つずつ「表示名」＋段階の文を書く。段階の文は表 0xB0B898（0x1C 刻み）を consti の値で引く：0 に致死・1 に凄く弱い・2 に弱い・3 に少し弱い・4 に微弱・5 に普通・6 に微強・7 に少し強い・8 に強い・9 に凄く強い・10 に無敵。文字の色は表 0xAC0960 を同じ値で引く。
- 出さない行（0x46AF10）：attribute に「@名前@」の欄が無ければ値が 5 の行、あればその欄の値と同じ行を出さない。attribute に無い名前は、設定（0x87981C）によって「…があります。constiの記述を見直してください」を出す。
- ユニットの consti は unit → class → race の順に集める（0x58D3C1〜0x58D4B2、合わせる関数 0x46D180。推定：先に入った名前が勝つ）。

### まとめ wiki で裏付けた事（2026-12-14）
公開のまとめ wiki（ヴァーレントゥーガまとめwiki の skill 構造体・context 構造体のページ）で、解析と合う事を確かめた。
- skill の `icon = (ファイル名, ファイル名, ‥)` は「左側が一番上」に重なる。重ねて描くときは、書いた順の逆（右から）に下から描く。
- skill の `speed` は「100 で 1 フレームに 1 ドット」。読み込みの ×0.01（§27.6.2）と合う。arc の時は角度（400 で 1 フレームに 4 度）。
- 耐性（consti）は 0〜10 の 11 段階。context の `damage_consti` は耐性 0 から 10 までの 11 個のダメージ補正率。

## 説明表示（ホバー）

- 毎フレーム、プレイヤー（Player）の処理 0x521A00 → 0x521560 が、マウスの下のウィンドウに説明表示を振り分ける。
- イベント実行中は、仮想関数 +0x1C が真を返すウィンドウにだけ渡す。TempStatusWnd の +0x1C は常に偽なので、イベント中は説明が出ない（元のゲームの仕様。ユーザーも確認）。
- StatusWnd の説明表示は 0x561120、消すのは 0x562140。
- TempStatusWnd の仮想関数表（0x639CD4）は StatusWnd（0x639C5C）とほぼ同じだが、説明表示の 17 番（+0x44）が空の関数 0x406E20、閉じる 4 番が 0x55B590、20 番が常に偽の 0x43B5A0 になっている。TempStatusWnd で説明が出ないのはこのため。［静的確認、§95］


## v4 一覧のボタン抑制実装（2026-10-29 Codex）
- テストのみ：一覧が所有するTempStatusWndだけ、6描画CALLと押下/解放2スロットをCore管理で差し替える。入力保護失敗時はパネルを出さず、一覧は使用可能。
- テストのみ：詳細を閉じてから復元。復元失敗時は一覧終了後も再試行する。表だけ外部破棄されても、ゲームが生きていれば所有権を放棄せず次のUI処理で閉じる。
- 原作の新しいアドレス・フィールドの発見ではなく、§95の既知仕様に基づく拡張。実機確認（2026-10-29ユーザー）：自勢力人材・陪臣・マスター・他勢力のボタン非表示、旧位置クリック無作用、行切替・取消で詳細消去、通常詳細のボタン表示復帰。通常詳細の雇用・解雇実行は今回未試験。
- 出典：dev_lab/docs/DAT_UI_V4_STATUS_PANEL.md「実装と試験の結果」、dev_lab/_work/buttonless_20261029。

### 説明関数の所有者と埋込文脈（2026-10-29）
通常StatusWndと一覧のTempStatusWndで、+0x98の所有者とその+4の文脈は同一だった（実機確認）。0x56117A〜0x561188は文脈+0x1B8のアドレスを作る。ここはユニット定義群を持つ埋込領域で、先頭の値3をユニットポインタと解釈しない。表示対象はパネル+0x1B8に別途保持される。通常スキルで0x561120へ到達、一覧Tempの5秒の観測では未到達。出典：DAT_UI_V4_STATUS_PANEL.md「2026-10-29 説明表示の接続」。

### パネル所有者と入力処理Playerは別（2026-10-29）
実機確認：TempStatusWnd+0x98の所有者と、0x521AF0の受信者Playerは別オブジェクト。両者の+4は同じ文脈を指し、Player+0x194は文脈+0x504を指す。同一ポインタを要求すると一覧の説明処理を全拒否する。保存V9でも0x521AEEがPlayer本体をECXへ設定することを確認。出典：dev_lab/docs/DAT_UI_V4_STATUS_PANEL.md「説明が全項目で出ない不具合の修正」、dev_lab/_work/v4_hover_20261029/live_hover_preflight.json。

## コマの進み方と、パネルが画面に出るまで（2026-11-01 Claude）
- 静的確認：メインループ 0x4C24B0 は、未処理のメッセージを全部処理してから 1 コマ進める。1 コマの長さは GameTask+0x78（0x4C21F0 が round(1000/fps)）。戦略画面は 25 コマ/秒（0x48AA00）、戦闘の速度で 100 に切り替わる。
- 静的確認：コマの終わりに描画 0x4C3EB0 と Present（0x87980C の IDirect3DDevice9）。0xAC0918 にコマ開始の時刻、0xAC0914 に Present の戻り値。
- 実機確認：一時詳細パネル 0x55BAB0 の所要は、初めて開くユニットで中央値 128ms（52〜435ms）、2 回目以降で中央値 44ms（24〜90ms）。顔画像の読込み 0x584830 は 1 回約 5ms で、初回の遅さの主因ではない。初回に重い処理は未確認。
- 画像の取得はどれもゲーム自身のキャッシュ付き：顔 0x584830→0x4243C0（キャッシュ 0x879E48）、チップ 0x424C80（キャッシュ 0x87A1B8、元の表 0x879E68）、チップの矩形 0x423D70。
- 出典：dev_lab/docs/DAT_UI_V4_RESEARCH_20261101.md §1〜§2。

## 全画面（switch f）での説明表示（2026-11-01 Claude）
- 実機確認：全画面ではウィンドウがモニター全体になる。説明表示の位置はゲーム座標の Player+0x324/+0x328 で判定すればずれない（Player_DispatchHover 0x521560 と同じ値）。
- 実機確認：Direct3D 9 が同じプロセスの「D3DProxyWindow」をゲームの窓の上に置く。「カーソルの下の一番上の窓がゲームか」を調べる処理は、この窓を見通す必要がある。
- 出典：dev_lab/docs/DAT_UI_V4_RESEARCH_20261101.md §3。

## 入力保護（dinput8 プロキシ）の注意（2026-11-01 Claude）
- 実機確認：UI スレッドが長く止まる（パネル作成など）と DirectInput のバッファがあふれ、ゲートがボタンの状態を見失って ARMING（ボタンを止めない状態）から進まなくなる。表を出している間もボタン状態の取り直しを続ける必要がある。
- 実機確認：押し判定用の読取りは DISCL_BACKGROUND にする（FOREGROUND では表が前面の間 Acquire できない）。閉じた後にクリックを止める時間は 150ms で足りる。
- 出典：dev_lab/docs/DAT_UI_V4_RESEARCH_20261101.md §4、dev_lab/docs/DAT_UI_INTEGRATION_ACCEPTANCE.md「2026-10-31〜11-01」。


## RetreatVoice更新とSimpleStaticUnit無効化の検索入口

`0x4E04F0`は、保存チャットの局所報告（原資料は非公開）に基づくRetreatVoice更新の推定項目です。負/0/正のcounter状態による待機・再配置・上移動を区別し、画面上の演出や音声との実機対応を確定しません。既保存RTTI/vtableとの限定照合（原資料は非公開）が版とアドレスの対応を補います。

`0x55B030`は既保存B primary（原資料は非公開）の無効flag検査/設定と後段呼出を事典に採録しました。新規の原作解析ではありません。下位の空間処理や全死亡グラフを、この短いcallee契約から確定しません。

同チャットの`0x589150`退却メッセージ/乱数の報告は、発言単体に対象buildの明示がなく、今回は正式な関数項目にしません。本文検索と候補票（原資料は非公開）から確認でき、版対応・実機動作は未確認です。

## Skill metadata: ranks 29-31 (2026-12-15, STATIC / FILE / MODEL)

This is an independent bounded re-read of ver0.67 (EVID-0283) and corresponding V701 instructions, not a runtime or pixel-equivalence test. The earlier wiki-supported reverse-layer-order note above and rank 06 hide_help in [skill post-action](REF_SKILL_POST_ACTION.md) remain valid; do not count them as new discoveries. See the [frequency ledger](SKILL_FIELD_COVERAGE.md).

### Name and help: separate metadata lookups

- ver0.67 at 0x59FB3A-71 obtains the skill ScriptData pointer (+A08h), requests the skill/name string (0x4647D0) and copies its returned string. V701 0x556DB2-DFB uses +9B4h and 0x456990. Neither local copy helper adds an ID fallback; whether the underlying property accessor itself supplies a fallback is unverified. Do not equate the displayed name with the internal reference ID.
- The help builder at 0x5A0C2D-9A reads the name via 0x46A9F0; the name contribution is omitted when the returned string length is zero. V701 0x5579E2-0x557A34 calls 0x45DF70 and tests returned string length before adding the formatted name. This does not imply an entirely empty tooltip. The six ver0.67 help lookups at 0x5A0F71, 0x5A1538, 0x5A1E81, 0x5A2551, 0x5A2AB1, 0x5A2EE3 have corresponding V701 references at 0x557DB3, 0x5582B3, 0x558ABE, 0x5591D8, 0x55963C, 0x559B0F. The latter each call 0x456990 and append returned text via 0x423720. The existing rank 06 report establishes the ver0.67 hide_help behavior; this pass does not establish all V701 hide_help branches.

### Icon: list construction is separate from composition

| Step | ver0.67 | V701 |
|---|---|---|
| Read skill/icon list with zero default argument | 0x5A00B2-0x5A00C9 | 0x5573AE-0x5573C5 |
| Collect string and integer in forward order | 0x5A0140-0x5A01CA (record +4h/+20h) | 0x557411-43D (+4h/+1Ch) |
| Positive compiled special field gate | 0x5A01D2-0x5A0206 (+4Ch) | 0x55743F-469 (+44h) |
| Append special layer with integer 0 | 0x5A022D-0x5A0299 | 0x5574A9-BC |
| Fetch back string and append integer 0 | 0x5A02A0-0x5A0355 | 0x5574BC-0x55752A |
| Invoke compositor | 0x5A037E -> 0x424020 | 0x557546 -> 0x421350 |

Both special branches request the setting skillicon_special with default engine filename @special.png. The unconditional back lookup uses the skill's ScriptData; the string may be empty. The list is therefore explicit icon layers, optional special layer, then back layer. The compositor first checks a cache and may return a cached object (ver0.67 0x424086-B6; V701 0x4213BA-CD). Cache-key equivalence and invalidation remain unverified.

Both compositors construct a 24 x 24 surface (0x4240E0-F0 / 0x4213DA-EA), then start at list count minus one (0x424150-77 / 0x421447-6E). The reverse loops decrement the record offset by 28 / 24 bytes and the index by one (0x4242F5-FA / 0x4215F8-FC). Empty string entries and failed image loads bypass the draw. Consequently back is below special, and the first explicit icon is uppermost among successfully loaded layers. Missing middle images must not reorder the surviving ones.

- ver0.67 0x42426B-0x4242A9 and V701 0x42154B-0x421590 select the imported TransparentBlt when the entire associated integer is zero, otherwise AlphaBlend with its low byte as the constant-alpha parameter. The zero test is on the full integer, not only its low byte. For example, 256, if it reaches this stage, follows the alpha branch with byte 0, whereas 0 follows the color-key branch. This is a local instruction contract, not a claim that the parser accepts all out-of-range inputs. Exact source color-key and per-pixel alpha behavior, scaling and rounding are not established here.

### Bounded file and model verification

- 590 script DAT members, comment-stripped flat skill-block regex, 16,554 blocks: explicit line-level name 2,202, icon 2,348, help 2,227, special 574; back 0. These counts are NOT the inherited/reachable ledger denominators. Among explicit icon lines, comma field counts 1/2/3/4/5/6/7 are 45/403/866/633/387/12/2; 895 lines contain a star, with 1,111 numeric star suffixes. The scan is lexical and does not establish parser normalization, duplicate keys, inheritance or actual rendering. In particular the original text uses comma fields; the earlier wiki notation with parentheses is explanatory rather than a claim that parentheses occur in these DAT lines.
- STATIC: 72/72 selected instruction checks, 28/28 string checks and 6/6 import checks across the two PE32 builds.
- MODEL: 1,036 draw-schedule comparisons over 0-3 distinct explicit entries, absent/failed/loaded states, integers 0/1/255/256 and optional special/back. Reverse traversal and an independent reversed-list reference agreed; forward-order traversal disagreed in 923 cases. This checks schedules, not pixel output, Windows API success, or original runtime behavior.
- Remaining: name fallback inside accessors, numeric suffix normalization, context and cache key, missing/empty assets and alpha pixel behavior in the original runtime, full V701 description branch behavior and external implementation validation. No original files, image contents or private evidence links are included.

## 2026-12-16 技名とアイコンの取得結果（ver0.67、DYNAMIC・合成）

EVID-0283。上記 "Skill metadata: ranks 29-31" と [星印の登録](REF_SKILL_POST_ACTION.md) の取得段階を追試した。原作の別プロセスで同じ71条件を2回実行し、全件で取得結果が一致。重複分は条件数に含めない。

- 0x599600、0x599BD0 で自作した missile を構築。技IDを指定し、技の +A08h と skill/name を 0x59FB3A–55 と同じ順に 0x4647D0 に渡した。返却先 +4h の文字列を記録。icon は 0x5A00B2–CE と同じ引数で 0x465060 に渡し、末尾の既定引数を0にした。返却先 +4h から +8h のポインタ列をたどり、各要素の +4h の文字列、+20h の整数を記録した。
- 独立55件。name は省略、単独の @、@@、短い名前、16バイト超の名前の5種。icon は省略、@、@@、星なし、星付き整数0・1・128・255・256・300、3項目混在の11種。name の省略と @ は空文字。ここでは技IDへの置換はなく、@@ は2文字のまま。他の名前も入力と一致した。
- icon の省略と @ は0件。@@ は名前が @@、整数0の1件。星なしと *0 は同じ名前・整数0で1件ずつ。*1～*300 の上記5入力はすべて指定整数のまま各1件。*256 や *300 も取得時点では8ビットに丸められなかった。合成入力 foo.png*2,@test.png,bar.png*150 は名前順を維持した3件で、値は順に2、0、150。
- 継承16件。上の短い名前と3項目混在を持つ親に対し、子の name と icon を各々省略、@、@@、別の値にした4×4通り。各欄は独立に省略時のみ親と一致。@ は名前を空文字・アイコンを0件にし、@@ はそのまま残った。子の別名と単独の zz.png*100 は対応する親の値を置き換えた。
- この追試はプロパティ取得まで。@@ の後段の意味、負数や非整数の星指定、画像ロード、合成後の画素、実際の一覧への採用条件は未確認。

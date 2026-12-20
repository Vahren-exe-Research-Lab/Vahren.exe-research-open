# 技属性の頻度順解析台帳

2026-12-15、ver0.67（EVID-0283）。[技能発動後処理](REF_SKILL_POST_ACTION.md) の「技属性の頻度順監査」に対応する、今後の未検証項目の作業順。属性名と限定集計値のみで、原作のデータ定義本文・技能名・画像・音声を収録しない。

## 分母と判定方法

- 対象は script DAT 590件、平坦なskill 16,554定義、全unit/classにあるskill/skill2/leader_skill/assist_skill/learn/breakの既知名とskillset.memberを入口とし、next/next2/next3/next4/pair_next/just_next/afterhit/afterdeath/collisionを辿った到達候補13,009定義。親の辞書上書き・コメント除去を行う限定解析。単一の親・既知名のみで、実パーサ、シナリオ選択、使用確率、イベントによる追加等を完全再現しない。全機能の分母は今後見直す。
- 170種類の字句属性のうちこの到達集合で163種類が出現。誤記やエンジンが読まない欄も含む。属性名と内部関数の数は別。順位は継承後の到達候補にキーが出る定義数の降順、同数時は全定義数の降順、さらに名前順。off/0/@も記述があれば数える。
- Loader candidate: 0x599BD0–0x5A4000の広い命令範囲内のNUL終端文字列への参照候補。値名や隣接関数の参照も拾うため、対応属性の確定でも未解析数でもない。非検出は無効の証明ではない。
- First pass の区分は STATIC_PARTIAL（静的再照合済、未検証あり）、EVIDENCE_LINKED（既存研究への対応付け）、SEARCH_ONLY（名前検索のみ）、QUEUED（レビュー待ち）。完了条件は読み込み/型/既定値、実行/分岐/順序、通常簡易の差、実機比較、未解明の範囲を確認すること。外部実装の修正は別管理。静的解明・合成確認・実機確認を混同しない。
- 既存の研究は [戦闘](REF_SIMPLE_BATTLE_ENGINE.md)、[技能後処理](REF_SKILL_POST_ACTION.md)、[AI](REF_BATTLE_AI_MORALE.md)、[召喚・EXP](REF_UNIT_EXP_SUMMON.md)、[DAT](REF_DAT_BEHAVIOR.md) を先に参照する。誤記候補を実装する前には該当版の認識可否を確認する。
- 131/163 STATIC_PARTIAL、9/163 EVIDENCE_LINKED、23/163 SEARCH_ONLY、0/163 QUEUED。全件の初回照合を実施。SEARCH_ONLY は名前の検索のみで、技能用の認識は未確定。実機比較・通常簡易の差・修正完了はこの件数に含めない。


### Existing research linked to the queue

| Rank | Existing research | Next verification |
|---|---|---|
| 3–4 | [矩形の符号と相対移動](REF_SIMPLE_BATTLE_ENGINE.md) §57.6 | 原作入力受理、V701技能経路、前処理、実機/EX比較 |
| 5?6 | [Sort and help](REF_SKILL_POST_ACTION.md), rank 05?06 | V701 sortkey/fkey STATIC/FILE/MODEL (REF_SKILL_POST_ACTION.md, 2026-12-16); V701 hide_help six local description branches STATIC/FILE/MODEL (2026-12-16); V701 merge callers, parser normalization, native description and rendered output remain |
| 7, 9 | [Force_fire / far](REF_BATTLE_AI_MORALE.md), PR #80 | V701 near-latch producer and cover cache STATIC/FILE/MODEL (2026-12-16); EX differences, parser, full runtime verification remain |
| 8 | [Image resolution](REF_SIMPLE_BATTLE_ENGINE.md), section 51; [V701 lookup and missing records](REF_SKILL_POST_ACTION.md) | V701 STATIC/FILE/MODEL, ver0.67 local DYNAMIC (#113); runtime default record, renderer, actual pixel comparison and EX compatibility remain |
| 10, 11, 13?17 | [Slide, range, time, damage, d360, speed, next3](REF_SKILL_POST_ACTION.md), PR #86 | Remaining branches, EX differences, runtime |
| 10 | [V701 slide reservation and explicit speed coefficient](REF_SKILL_POST_ACTION.md) | STATIC/FILE/MODEL; explicit q replaces the context coefficient for sword/charge; V701 callers, midpoint, occupancy, parser, runtime and EX verification remain |
| 11 | [V701 range/check/time and marked-projectile clock](REF_SKILL_POST_ACTION.md) | STATIC/FILE/MODEL; initial mark, normal/simple threshold; q producer, alternate distance/reset, real runtime and EX verification remain |
| 12; 10?14 supplement | [Simple missile clocks, alpha and slide](REF_SKILL_POST_ACTION.md), PR #87 | Alpha/rendering and normal/simple comparison |
| 12, 98, 109 | [V701初期a・両端alpha](REF_SIMPLE_BATTLE_ENGINE.md) §38.1b | STATIC/FILE/MODEL追加、描画クラス・実機・EX互換修正は未検証 |
| 8, 18–28 | [Image, color, attr/str, anime, sound and rush boundaries](REF_SKILL_POST_ACTION.md), rank 08 / 12 / 18–28; color and mixed strength: PR #89–90 and reconciliation | Runtime rendering, RNG trace, all modes and EX verification |
| 29-31 | [Name, icon construction and help](REF_UI_SYSTEM.md#skill-metadata-ranks-29-31-2026-12-15-static-file-model) | Accessor fallbacks, icon parser normalization, cache, runtime pixels and EX comparison |
| 32-33 | [Rush interval and EXP branches](REF_SKILL_POST_ACTION.md), rank 32-33; [EXP input and V701](REF_SIMPLE_BATTLE_ENGINE.md) §31.1a | Native runtime, EX migration and growth verification |
| 34–40; 33 supplement | [Swords, summon check, dimension bounds, EXP context](REF_SKILL_POST_ACTION.md) ; existing bright §38 and slow_per PR #66 | Runtime verification, EX comparison and remaining branches |
| 41–50 | [待機・再使用・角度・接触・加速](REF_SIMPLE_BATTLE_ENGINE.md#rank41-50) | 通常と簡易の比較、実機検証 |
| 51–163 | [初回照合と個別根拠](#rank51-163) | 認識保留23件、適用順と実機比較 |

## 順位表

| Rank | Attribute | Reachable candidates | All definitions | Loader candidate | First pass |
|---:|---|---:|---:|:---:|---|
| 1 | `func` | 9,427 | 11,961 | yes | STATIC_PARTIAL |
| 2 | `center` | 8,671 | 10,334 | yes | STATIC_PARTIAL |
| 3 | `h` | 8,395 | 10,384 | yes | STATIC_PARTIAL |
| 4 | `w` | 8,386 | 10,374 | yes | STATIC_PARTIAL |
| 5 | `sortkey` | 8,118 | 10,059 | yes | STATIC_PARTIAL |
| 6 | `hide_help` | 7,900 | 9,704 | yes | STATIC_PARTIAL |
| 7 | `force_fire` | 7,370 | 8,900 | yes | STATIC_PARTIAL |
| 8 | `image` | 7,263 | 8,869 | yes | STATIC_PARTIAL |
| 9 | `far` | 7,160 | 8,659 | yes | STATIC_PARTIAL |
| 10 | `slide` | 7,123 | 8,512 | yes | STATIC_PARTIAL |
| 11 | `range` | 6,526 | 8,576 | yes | STATIC_PARTIAL |
| 12 | `a` | 6,062 | 7,400 | yes | EVIDENCE_LINKED |
| 13 | `time` | 5,941 | 7,989 | yes | EVIDENCE_LINKED |
| 14 | `damage` | 5,412 | 6,582 | yes | EVIDENCE_LINKED |
| 15 | `d360` | 4,728 | 5,377 | yes | EVIDENCE_LINKED |
| 16 | `speed` | 4,576 | 5,892 | yes | EVIDENCE_LINKED |
| 17 | `next3` | 4,220 | 5,349 | yes | EVIDENCE_LINKED |
| 18 | `color` | 4,133 | 4,692 | yes | STATIC_PARTIAL |
| 19 | `attr` | 3,792 | 4,675 | yes | STATIC_PARTIAL |
| 20 | `str` | 3,711 | 4,472 | yes | STATIC_PARTIAL |
| 21 | `anime` | 3,622 | 4,196 | yes | STATIC_PARTIAL |
| 22 | `anime_interval` | 3,403 | 3,934 | yes | STATIC_PARTIAL |
| 23 | `resize_a` | 3,214 | 3,617 | yes | STATIC_PARTIAL |
| 24 | `resize_interval` | 3,204 | 3,629 | yes | STATIC_PARTIAL |
| 25 | `sound` | 3,106 | 3,655 | yes | STATIC_PARTIAL |
| 26 | `rush` | 3,059 | 3,594 | yes | STATIC_PARTIAL |
| 27 | `joint_skill` | 2,863 | 3,566 | yes | STATIC_PARTIAL |
| 28 | `next_last` | 2,812 | 3,526 | yes | STATIC_PARTIAL |
| 29 | `name` | 2,794 | 3,917 | yes | STATIC_PARTIAL |
| 30 | `icon` | 2,754 | 3,951 | yes | STATIC_PARTIAL |
| 31 | `help` | 2,648 | 3,433 | yes | STATIC_PARTIAL |
| 32 | `rush_interval` | 2,530 | 2,913 | yes | STATIC_PARTIAL |
| 33 | `exp_per` | 2,480 | 3,064 | yes | STATIC_PARTIAL |
| 34 | `next` | 2,428 | 3,094 | yes | STATIC_PARTIAL |
| 35 | `bright` | 2,415 | 2,754 | yes | EVIDENCE_LINKED |
| 36 | `check` | 2,283 | 3,092 | yes | STATIC_PARTIAL |
| 37 | `resize_w` | 2,223 | 2,481 | yes | STATIC_PARTIAL |
| 38 | `resize_h` | 2,136 | 2,394 | yes | STATIC_PARTIAL |
| 39 | `slow_per` | 1,996 | 2,496 | yes | EVIDENCE_LINKED |
| 40 | `bom` | 1,835 | 2,346 | yes | STATIC_PARTIAL |
| 41 | `wait_time` | 1,647 | 2,143 | yes | STATIC_PARTIAL |
| 42 | `homing` | 1,625 | 1,865 | yes | EVIDENCE_LINKED |
| 43 | `gun_delay` | 1,405 | 1,851 | yes | STATIC_PARTIAL |
| 44 | `mp` | 1,356 | 1,600 | yes | STATIC_PARTIAL |
| 45 | `start_degree` | 1,311 | 1,500 | yes | STATIC_PARTIAL |
| 46 | `hard` | 1,295 | 1,511 | yes | STATIC_PARTIAL |
| 47 | `add` | 1,271 | 1,721 | yes | STATIC_PARTIAL |
| 48 | `start_random_degree` | 1,183 | 1,358 | yes | STATIC_PARTIAL |
| 49 | `start_degree_type` | 1,090 | 1,243 | yes | STATIC_PARTIAL |
| 50 | `resize_s` | 1,027 | 1,171 | yes | STATIC_PARTIAL |
| 51 | `movetype` | 1,012 | 1,254 | yes | STATIC_PARTIAL |
| 52 | `pair_next` | 977 | 1,188 | yes | STATIC_PARTIAL |
| 53 | `random_space` | 976 | 1,142 | yes | STATIC_PARTIAL |
| 54 | `offset` | 878 | 936 | yes | STATIC_PARTIAL |
| 55 | `yorozu` | 858 | 1,095 | yes | STATIC_PARTIAL |
| 56 | `next_first` | 832 | 1,210 | yes | STATIC_PARTIAL |
| 57 | `fkey` | 831 | 991 | no | STATIC_PARTIAL |
| 58 | `rotate` | 830 | 903 | yes | STATIC_PARTIAL |
| 59 | `onehit` | 819 | 1,487 | yes | STATIC_PARTIAL |
| 60 | `next2` | 778 | 911 | yes | STATIC_PARTIAL |
| 61 | `knock` | 778 | 881 | yes | STATIC_PARTIAL |
| 62 | `knock_power` | 778 | 881 | yes | STATIC_PARTIAL |
| 63 | `knock_speed` | 777 | 878 | yes | STATIC_PARTIAL |
| 64 | `rush_degree` | 753 | 885 | yes | STATIC_PARTIAL |
| 65 | `summon_level` | 706 | 1,081 | yes | STATIC_PARTIAL |
| 66 | `send_target` | 694 | 1,264 | yes | STATIC_PARTIAL |
| 67 | `height` | 630 | 809 | yes | STATIC_PARTIAL |
| 68 | `special` | 620 | 1,166 | yes | STATIC_PARTIAL |
| 69 | `resize_a_start` | 610 | 675 | yes | STATIC_PARTIAL |
| 70 | `value` | 591 | 1,046 | no | STATIC_PARTIAL |
| 71 | `rush_random_degree` | 555 | 647 | yes | STATIC_PARTIAL |
| 72 | `add2` | 539 | 869 | yes | STATIC_PARTIAL |
| 73 | `msg` | 452 | 656 | no | STATIC_PARTIAL |
| 74 | `resize_y` | 449 | 484 | yes | STATIC_PARTIAL |
| 75 | `next_interval` | 445 | 546 | yes | STATIC_PARTIAL |
| 76 | `resize_start` | 425 | 485 | yes | STATIC_PARTIAL |
| 77 | `just_next` | 419 | 572 | yes | STATIC_PARTIAL |
| 78 | `d360_adj` | 418 | 465 | yes | STATIC_PARTIAL |
| 79 | `resize_w_max` | 413 | 451 | yes | STATIC_PARTIAL |
| 80 | `next_order` | 408 | 504 | yes | STATIC_PARTIAL |
| 81 | `resize_x` | 384 | 422 | yes | STATIC_PARTIAL |
| 82 | `resize_reverse` | 381 | 414 | yes | STATIC_PARTIAL |
| 83 | `resize_s_min` | 372 | 407 | yes | STATIC_PARTIAL |
| 84 | `delay` | 361 | 499 | yes | STATIC_PARTIAL |
| 85 | `slide_speed` | 348 | 404 | yes | STATIC_PARTIAL |
| 86 | `collision` | 341 | 365 | yes | STATIC_PARTIAL |
| 87 | `resize_h_max` | 339 | 366 | yes | STATIC_PARTIAL |
| 88 | `resize_s_max` | 332 | 392 | yes | STATIC_PARTIAL |
| 89 | `type` | 315 | 733 | yes | STATIC_PARTIAL |
| 90 | `add_per` | 315 | 353 | yes | STATIC_PARTIAL |
| 91 | `slow_time` | 310 | 396 | yes | STATIC_PARTIAL |
| 92 | `wait_time2` | 309 | 386 | yes | STATIC_PARTIAL |
| 93 | `attack_us` | 262 | 614 | yes | STATIC_PARTIAL |
| 94 | `resize_x_max` | 260 | 314 | yes | STATIC_PARTIAL |
| 95 | `direct` | 254 | 415 | yes | STATIC_PARTIAL |
| 96 | `resize_y_max` | 238 | 293 | yes | STATIC_PARTIAL |
| 97 | `resize_a_max` | 236 | 284 | yes | STATIC_PARTIAL |
| 98 | `alpha_butt` | 233 | 273 | yes | STATIC_PARTIAL |
| 99 | `flash` | 223 | 295 | yes | STATIC_PARTIAL |
| 100 | `shake` | 196 | 232 | yes | STATIC_PARTIAL |
| 101 | `range_min` | 183 | 231 | yes | STATIC_PARTIAL |
| 102 | `resize_w_min` | 181 | 198 | yes | STATIC_PARTIAL |
| 103 | `resize_h_min` | 178 | 205 | yes | STATIC_PARTIAL |
| 104 | `flash_image` | 174 | 242 | yes | STATIC_PARTIAL |
| 105 | `flash_anime` | 172 | 240 | yes | STATIC_PARTIAL |
| 106 | `hard2` | 156 | 162 | yes | STATIC_PARTIAL |
| 107 | `random_space_min` | 152 | 181 | yes | STATIC_PARTIAL |
| 108 | `afterdeath` | 147 | 150 | yes | STATIC_PARTIAL |
| 109 | `alpha_tip` | 136 | 171 | yes | STATIC_PARTIAL |
| 110 | `resize_w_start` | 135 | 152 | yes | STATIC_PARTIAL |
| 111 | `resize_a_min` | 130 | 138 | yes | STATIC_PARTIAL |
| 112 | `wave` | 125 | 162 | yes | STATIC_PARTIAL |
| 113 | `origin` | 124 | 176 | yes | STATIC_PARTIAL |
| 114 | `slide_stamp` | 120 | 144 | yes | STATIC_PARTIAL |
| 115 | `resize_y_min` | 100 | 105 | yes | STATIC_PARTIAL |
| 116 | `str_ratio` | 87 | 94 | yes | STATIC_PARTIAL |
| 117 | `resize_x_min` | 87 | 92 | yes | STATIC_PARTIAL |
| 118 | `resize_s_start` | 86 | 121 | yes | STATIC_PARTIAL |
| 119 | `ground` | 76 | 82 | yes | STATIC_PARTIAL |
| 120 | `drop_degree` | 69 | 95 | yes | STATIC_PARTIAL |
| 121 | `resize_h_start` | 63 | 69 | yes | STATIC_PARTIAL |
| 122 | `drop_degree2` | 49 | 60 | yes | STATIC_PARTIAL |
| 123 | `quickreload` | 49 | 52 | no | SEARCH_ONLY |
| 124 | `next4` | 48 | 50 | yes | STATIC_PARTIAL |
| 125 | `cutin` | 44 | 79 | yes | STATIC_PARTIAL |
| 126 | `picture` | 44 | 79 | no | STATIC_PARTIAL |
| 127 | `slide_delay` | 38 | 46 | yes | STATIC_PARTIAL |
| 128 | `force_ray` | 36 | 38 | yes | STATIC_PARTIAL |
| 129 | `ray` | 36 | 38 | yes | STATIC_PARTIAL |
| 130 | `allfunc` | 35 | 87 | yes | STATIC_PARTIAL |
| 131 | `send_image_degree` | 28 | 43 | yes | STATIC_PARTIAL |
| 132 | `add_all` | 23 | 25 | yes | STATIC_PARTIAL |
| 133 | `start_degree_turnunit` | 21 | 26 | yes | STATIC_PARTIAL |
| 134 | `afterhit` | 18 | 19 | yes | STATIC_PARTIAL |
| 135 | `start_degree_fix` | 16 | 26 | yes | STATIC_PARTIAL |
| 136 | `forward` | 16 | 19 | yes | STATIC_PARTIAL |
| 137 | `360adj` | 16 | 16 | no | SEARCH_ONLY |
| 138 | `follow` | 15 | 18 | yes | STATIC_PARTIAL |
| 139 | `homing2` | 11 | 11 | yes | STATIC_PARTIAL |
| 140 | `offset_on` | 10 | 11 | yes | STATIC_PARTIAL |
| 141 | `exp` | 9 | 9 | no | SEARCH_ONLY |
| 142 | `colligion` | 8 | 8 | no | SEARCH_ONLY |
| 143 | `risize_a` | 6 | 6 | no | SEARCH_ONLY |
| 144 | `risize_interval` | 5 | 5 | no | SEARCH_ONLY |
| 145 | `talent` | 4 | 10 | yes | STATIC_PARTIAL |
| 146 | `resize_x_start` | 4 | 9 | yes | STATIC_PARTIAL |
| 147 | `degree_type` | 2 | 3 | no | SEARCH_ONLY |
| 148 | `bome` | 2 | 2 | no | SEARCH_ONLY |
| 149 | `homig` | 2 | 2 | no | SEARCH_ONLY |
| 150 | `magic` | 2 | 2 | yes | SEARCH_ONLY |
| 151 | `rime` | 2 | 2 | no | SEARCH_ONLY |
| 152 | `sttr` | 1 | 2 | no | SEARCH_ONLY |
| 153 | `d360adj` | 1 | 1 | no | SEARCH_ONLY |
| 154 | `foward` | 1 | 1 | no | SEARCH_ONLY |
| 155 | `gun_deley` | 1 | 1 | no | SEARCH_ONLY |
| 156 | `mprec` | 1 | 1 | no | SEARCH_ONLY |
| 157 | `quick_reload` | 1 | 1 | no | SEARCH_ONLY |
| 158 | `resizw_w_min` | 1 | 1 | no | SEARCH_ONLY |
| 159 | `rotare` | 1 | 1 | no | SEARCH_ONLY |
| 160 | `rush_interval_min` | 1 | 1 | no | SEARCH_ONLY |
| 161 | `rush_inteval` | 1 | 1 | no | SEARCH_ONLY |
| 162 | `rush_intrval` | 1 | 1 | no | SEARCH_ONLY |
| 163 | `scream` | 1 | 1 | no | SEARCH_ONLY |

<a id="rank51-163"></a>

## 51〜163位の初回照合（2026-12-15）

ver0.67（EVID-0283）。原作EXEの静的照合で、通常戦闘の全経路や簡易戦闘の実測ではない。下のVAは16進、+は原則として技能オブジェクトからのバイト位置。範囲末尾は共通の上位桁を省いた。属性名を指す命令と値の格納先を分け、隣接する別属性の書込みや値名との比較を除外した。§は[戦闘の研究](REF_SIMPLE_BATTLE_ENGINE.md)、一覧と計算の訂正は[技能後処理](REF_SKILL_POST_ACTION.md)、戦力評価は[AIの研究](REF_BATTLE_AI_MORALE.md)を参照。

### A　散布中心と半径（51・53・107位）

§27.4の「一部の印」を特定。0x59C622–637 の swing は+49と+4Aをともに立てる。circleは+49のみ。通常生成0x54819E–1B6で+4Aが立つと局所射程を0にし、ほかは+290を使う。0x5483A5–471では+84が0なら散布を飛ばす。非0なら整数化した距離が局所射程を超える場合、先に中心を寄せる。局所射程0かつ整数化した距離が正なら発射点に寄る。射程0を無制限として元の照準点を残すと異なる。

0x548480、0x5484C3の順で角度、半径に各1回乱数を使う。上側U=+84、下側L=+88とし、半径は L + trunc((U−L)×r/32768)。0x5484DD–4FCでは大小を入れ替えない。整数オーバーフローを除く。U=8、L=16、r=8192なら14。U=L≠0でも抽選を通る。座標成分は浮動小数のまま保持せず、例として0x548528–535で積に0.5を加え整数化。回復対象の選別で+88を使う経路とは別。

### B　召喚倍率の後書き（55・65位）

0x59BC5C–6B で summon_level を+238に格納。さらに0x59F49F–5A2で yorozu の名前と値を+338の表へ入れ、0x59F5A8–635で同名キーを検索する。終端と一致すれば書き換えを飛ばす。存在すれば0x59F63B–673で再検索し、ノード+28を+238へコピーする。コピー直前に正数かどうかの検査はない。例えば直接80、表に50が入っていればこの処理直後は50。表に0のノードが存在すれば0になる。入力からそのノードを作れる条件は別途検証が必要。実行側0x54EEDC–EF34で倍率0の場合に個体・設定を参照する経路と区別する。

### C　速度上下限の符号と適用順（83・88位）

0x59E495–4BEと0x59E749–772は各整数を一度doubleとして取り込む。0x59E537–55C、0x59E7E2–808で非0なら0.01倍、0なら上限+390に1000.0（0x63B038）、下限+3A8に−1000.0（0x63B030）を使う。既定定数をさらに0.01倍しない。0x54BDB7–BE05の通常更新は速度に符号付き変更量を足した後、**上限、下限**の順に制限する。寸法や透明度の順序とは異なる。有限値なら max(下限, min(上限, 加算後))。加算後−4・下限−2なら−2、加算後2・上限−2なら−2、下限5・上限3なら5。初速や移動方向の判定をこの式だけで決めない。

#### 88位 `resize_s_max` の配備対照：投擲と直進で軌跡と着弾を分ける

原作配備 `p_arrow3`（投擲）は速度2100・増分100・上限2400、`ippou`（直進）は1400・60・2000。両方とも速度専用開始と共通開始の明示はなく、`resize_interval=5`。原作0.67で局所の間隔入口から速度更新まで実コードを実行した（通常0x54BBD3–0x54BE0F、簡易0x55211A–0x5522D0）。違う上限3通り×2部品×2経路で12/12、840局所更新。配備値では局所カウンタ5/10/15で投擲が22/23/24、直進が14.6/15.2/15.8になり、直進は50で20。上限を広げると投擲は20で25、直進は55で20.6へ進み、上限を狭める対照では21.5／14.6を越えない。局所入力は間隔5、開始0、下限既定−1000。この比較は実DAT数値から組んだ入力であり、原作の照準・描画・着弾・戦闘全体の時計は実行していない。

EXは実配備部品を保った隔離BattleViewの通常攻撃で、登録された弾の位置列、画面向け投影位置、最初の標的HP減少を分けて採取。平地、左右、標的の早期離脱を防いだ対照、変更は比較時の上限だけ。画面確認は配備素材の該当描画行だけを表示／非表示にし、同じシミュレーション状態のGPU画素差を取得した。弾速は世界座標の非ゼロ移動量を32 px/マスで換算したもので、描画画素の移動量や描画フレームの時計ではない。

| EXの通常発火試験 | 配備上限 | 上限を下げた診断 | 上限99の診断 |
|---|---|---|---|
| `p_arrow3`、初期16マス、発火77（両向き） | 非ゼロ移動22→23→24 px。相対18も24。最初のHP減少は99／98、減少694 | 上限21.5で同じ時点の非ゼロ移動21.5。最初のHP減少100／99（各+1）、減少694 | 相対18で25 px。最初のHP減少99／98、減少694 |
| `ippou`、初期12マス、発火77（両向き） | 非ゼロ移動14.6→15.2→15.8 pxで実配備上限20には到達前。最初のHP減少93／93、減少328 | 上限14.6で移動14.6。相対15の画面向け座標が約3.9／3.6 px変化。最初のHP減少93／93、減少328 | 配備時と同じ軌跡・初回HP |

シム時計には描画上の弾が同座標を保持する更新もある。原作局所カウンタとEXのシム相対更新を1対1で同じ時刻と解釈しない。以上は意図的な上限差で変わる範囲の対照であり、配備上限での原作全戦闘との着弾差や製品の修正必要性までは確定しない。

#### 87位 `resize_h_max` の明示正値：攻撃連鎖の描画寸法と実HP

明示正値で高さを変える2部品を選んだ。原作 `astk_zan_pr3` は初期高さ32・増分80・上限500、`b_hyuk_ef5` は5・40・95、共通間隔は2。原作0.67の間隔入口から矩形更新までの実コード（通常0x54BB9D–0x54BE0F、簡易0x5520E4–0x5522D0）で、両部品に配備値・低上限・高上限・負増分の4条件を実行した（合計16条件・480局所更新）。配備値は局所カウンタ12で500、6で95。負増分に変更し下限0を与えた対照はどちらもカウンタ2で高さ0になった。幅方向の増分を0とした隔離試験では、横幅と高さ中心の整数座標は一定。明示0や特殊文字のロード、原作全戦闘の当たりはこの試験の対象外。

EX側は実配備グラフの通常攻撃を隔離BattleViewで左右から各3上限で発動。上限の対照以外は同一の攻撃グラフとし、高HPの標的を維持した。

| 部品／EXでの初回生成 | 配備上限／低／高で観測した高さ | 位置と標的HPの対照 |
|---|---|---|
| `astk_zan_pr3`／更新83 | 500／32／900。配備500は生成相対+12の採取値 | 両対照で標的のHP変化時刻・値は同じ。ただし追跡した弾列の座標は一致せず、描画だけが変化したとは言えない |
| `b_hyuk_ef5`／親発動38・子の初回行81 | 95／5／200。配備95は子の相対+6までに採取 | 両対照で幅・当該弾の位置列・最初の101更新で観測した生存行数は一致。標的のHP変化列（59/65/71/77/83/158）も一致 |

`b_hyuk_ef5` の子相対+18で同一状態の実素材GPU画像から当該描画行だけを切替。切り出し範囲内で変化した画素の縦の範囲は配備95/96 px、低上限5/5 px、高上限164/166 px（左右の順）。高上限の値は範囲内の実画素であり、200 pxの描画矩形全体を測るものではない。EXのシミュレーション更新を原作の局所カウンタと直接同じ時刻にしていない。

正の攻撃式を持つ `houden_nt1` も別に通常発火を確認。左右とも生成87から当該行は最初の2更新しか採れず、上限384/128/600の対照で初回標的のHP変化（88で1,148）および同じXの横ずれ3–6マスの4標的が無傷であることは一致した。配備上限まで育った実戦の比較ではない。以上から世代全体の当たり判定が高さに無関係、あるいは原作に対するEXの不具合とは結論しない。

### D　読み込み範囲外の名前（57・70・73・126位）

先の文字列候補範囲外にも技能の参照がある。fkeyは一覧構築、valueは戦力評価、msgは発動後、pictureはカットイン作成時に読む。別のローカル抽出で同名を1件にした16,545技能では、msg単独キーを持つ39件、人別キーを持つ408件、両方10件で和集合437件。pictureは共通キー0件、人別キー59件。順位表の属性名にまとめた時点で人別の接尾辞は見えなくなる。これらは到達件数ではない。

0x4211B1–205で picture@ に識別子を連結し、技能から得た文字列をコピー。0x421245で長さが非0なら終了側へ。空なら0x42126C–27Dで技能の共通 picture の**存在**を調べ、あれば0x42128E–2B8でその値を使う。無い場合だけ0x4212D9–303で個体+1C8を起点に picture@cutin を0x585AD0で引く。共通欄が存在して空のとき、さらに個体側を読む分岐はここにはない。特殊記法が存在判定前にどう正規化されるか、画像欠落時の処理は保留。

### E　文字列候補の限界

SEARCH_ONLY は原作の名前検索まで進めた段階。EXE全体でASCIIの小文字名と終端NULの連続を検索し、直前が英数字または下線なら独立名から除外。表中の「独立名なし」はこの検索条件に限る。例えば degree_type は start_degree_type の末尾にのみ一致し、その途中を指す絶対アドレスも見つからない。文字列の動的構成や別版は除外できない。名前が存在しても別構造用や値名だけの可能性がある。誤記らしい綴りを自動で有効化する根拠にはしない。

### 順位別の根拠と未確認点

|順位|属性|命令VAまたは照合方法|確認範囲|
|---:|---|---|---|
| 51 | `movetype` | 59C52B–657 | arc=+46、throw=+46/47、drop=+48、circle=+49、swing=+49/4A。+1FCの設定経路も異なる。 |
| 52 | `pair_next` | 59A80F–83C | +E4の文字列。just_nextのリストと別。通常の入口・突撃での発火順は分ける。 |
| 53 | `random_space` | 59C928–93C | +84。生成0x5483A5で非0なら射程補正と2回の抽選。下記A。 |
| 54 | `offset` | 59C9C7–CACC | +12Cの一覧が非空なら+1FDを立てる。単独onの一覧処理とフラグを区別。 |
| 55 | `yorozu` | 59F49F–F5A2 | +338に名前と数値を登録。召喚倍率の上書きは下記B。 |
| 56 | `next_first` | 59C301–340 | +26F。通常接触0x54DB09のnext_intervalとの組合せを参照。 |
| 57 | `fkey` | 58DCAA–AF | 一覧後処理でskillのキーを引く。0x594010のclass用とは別。§28.4。 |
| 58 | `rotate` | 59D5CC–634 | +3C0へ度換算。0x59D3DDはwaveの値名との比較。 |
| 59 | `onehit` | 59B7C9–808 | +1CC。接触終了フラグと当たり間隔を区別。§41。 |
| 60 | `next2` | 59E8CD–948 | +A8一覧。一件選択と複数生成を区別。 |
| 61 | `knock` | 59B6D3–E2 | +1E8。非致死時の0x578431以降を参照。 |
| 62 | `knock_power` | 59B76F–79C | +1F8。乱数の幅は値+1、対象のno_knockと比較。 |
| 63 | `knock_speed` | 59B70F–742 | +1F0へ0.01倍。発生判定とは別。 |
| 64 | `rush_degree` | 59C771–79E | +7C。0x550223の固定角優先、中央補正の整数化に注意。 |
| 65 | `summon_level` | 59BC5C–6B | +238。0x59F673の後書きあり。下記B。 |
| 66 | `send_target` | 59B83E–87D | +1CD。子のhoming、親のjoint_skillと区別。 |
| 67 | `height` | 59CF2F–3E | +2B4。突撃の高さと弾道での用途を分ける。 |
| 68 | `special` | 59A2DA–398 | +4C。onは1、整数取得は別枝。0x57BC10の判定とは別。 |
| 69 | `resize_a_start` | 59E0B3–E28E | +378。個別0なら共通開始。 |
| 70 | `value` | 587DF3–E14 | skillの整数を戦力評価で加算。0x587F15の個体値と別。 |
| 71 | `rush_random_degree` | 59C7C8–7F5 | +80。通常の0x55028Dは固定角分岐を通らない側。 |
| 72 | `add2` | 59E81C–897 | +158一覧。状態異常の抽選と召喚候補の解釈は別。 |
| 73 | `msg` | 57BFE5–C0B4 | 人別名と共通名を区別。§23.5、下記D。 |
| 74 | `resize_y` | 59DB8F–BAC | +358。高さの変更量。上下限・開始とは別。 |
| 75 | `next_interval` | 59C3EB–418 | +274。0x54DB09で0のときの接触連鎖を確認。 |
| 76 | `resize_start` | 59DFC7–E2B3 | 個別開始が0のときの共通値。§44.2。 |
| 77 | `just_next` | 59EA35–AB9 | +100一覧。入口同時発生の全経路は未確定。 |
| 78 | `d360_adj` | 59D643–6A5 | +3B8へ度換算。rotateの+3C0とは別。 |
| 79 | `resize_w_max` | 59E315–334 | +380。x側0のときの幅上限候補。 |
| 80 | `next_order` | 59C376–3B5 | +270。選択順の保持単位は実機照合を残す。 |
| 81 | `resize_x` | 59D872–88F | +350。幅の変更量。高さは+358。 |
| 82 | `resize_reverse` | 59D7A0–7B4 | +34C。絶対活動番号による反転は§44.2。 |
| 83 | `resize_s_min` | 59E749–807 | +3A8。符号付きの速度下限。下記C。 |
| 84 | `delay` | 59C179–18D | +20C。0x57BE30の行動待ち。名前付きgun_delayと別。 |
| 85 | `slide_speed` | 59AB9F–BCE | +258へ0.01倍。技別の適用は滑走処理参照。 |
| 86 | `collision` | 59A883–8B0 | +168の文字列。none/offと実在する連鎖先を区別する。 |
| 87 | `resize_h_max` | 59E3E7–406 | +384。y側0のときの高さ上限候補。 |
| 88 | `resize_s_max` | 59E495–55C | +390。速度上限。下記C。 |
| 89 | `type` | 59FC5E–90 | skillから整数取得、2と3を比較。0x5A0B8Cでも取得。表示経路だけで全効果を説明しない。 |
| 90 | `add_per` | 59BBCA–BFC | +230。状態異常の乱数ゲートは§26.4。 |
| 91 | `slow_time` | 59C085–116 | +208。整数0を1にした後で別途off比較。 |
| 92 | `wait_time2` | 59BCF2–D1F | +240。符号と待機カウンタの詳細は§27.5a。 |
| 93 | `attack_us` | 59A4AF–4D8 | +70。対象列の分岐と重複は§26。 |
| 94 | `resize_x_max` | 59E2AC–2C1 | +380。0ならw側を読む。直前の+37Cへの書き込みは速度開始。 |
| 95 | `direct` | 59D44E–5A4 | +3B0と+3B1を区別。§30。 |
| 96 | `resize_y_max` | 59E386–395 | +384。0ならh側を読む。 |
| 97 | `resize_a_max` | 59E458–531 | +388。0なら255。初期透明度とは別。 |
| 98 | `alpha_butt` | 599E0C–2F | +A00へ百分率換算。先端とは別。 |
| 99 | `flash` | 59BA11–3E | +248。命中光の設定。画像名・枚数とは別。 |
| 100 | `shake` | 59AD4B–DDE | +268。onの枝は30、整数指定もある。 |
| 101 | `range_min` | 59CFC5–FF2 | +298。回復判定の+88とは別。 |
| 102 | `resize_w_min` | 59E5D1–5F0 | +398。x側0のときの幅下限候補。 |
| 103 | `resize_h_min` | 59E6A3–6C2 | +39C。y側0のときの高さ下限候補。 |
| 104 | `flash_image` | 59EFB7–F059 | 画像名の存在確認と取得。直前の+6F0は枚数。 |
| 105 | `flash_anime` | 59EF13–FC1 | +6F0。未検出なら+3E8、符号付きで−32〜32へ制限。 |
| 106 | `hard2` | 59B5D7–681 | +1C8。onは1。hardのon=4と別。 |
| 107 | `random_space_min` | 59C969–996 | +88。散布下限と回復時の最小距離に使う。下記A。 |
| 108 | `afterdeath` | 59A8F7–998 | +184の文字列と+1BCの整数を別取得。 |
| 109 | `alpha_tip` | 599D82–DA8 | +9F8へ百分率換算。0x599D68の+24は別の値。 |
| 110 | `resize_w_start` | 59E18A–270 | +370。x開始が0のときにwを試し、さらに0なら共通値。 |
| 111 | `resize_a_min` | 59E70C–7DC | +3A0。w/h下限の4への補完とは別。 |
| 112 | `wave` | 59D203–314 | on/free分岐で値を0.01倍し度換算して+2F8へ。 |
| 113 | `origin` | 59AEBC–EF7 | +45。homingの値名originとは別。 |
| 114 | `slide_stamp` | 59AC53–D03 | +264。onは1、整数指定は別枝。 |
| 115 | `resize_y_min` | 59E642–651 | +39C。0ならh側を試す。 |
| 116 | `str_ratio` | 59CDAC–DFB | +280と+288。混合威力の訂正は技能後処理を参照。 |
| 117 | `resize_x_min` | 59E570–57F | +398。0ならw側を試す。 |
| 118 | `resize_s_start` | 59E10C–2B3 | +37C。個別0なら共通開始。 |
| 119 | `ground` | 599E72–ECA | +9F5のフラグを確認。配置後の寿命は§44。 |
| 120 | `drop_degree` | 59D0CB–E0 | +310へ度換算。二つ目の角度とは別。 |
| 121 | `resize_h_start` | 59E201–27E | +374。y開始が0のときにhを試す。 |
| 122 | `drop_degree2` | 59D10D–140 | +318へ度換算。落下の左右判定を別途照合。 |
| 123 | `quickreload` | 全体検索 | 独立名なし。別版との混同に注意。 |
| 124 | `next4` | 59A727–754 | +C8の文字列。期限と検出成功の発火条件は別。 |
| 125 | `cutin` | 59AE27–E3C | +26Cと0x59F41Dの+328一覧を区別。 |
| 126 | `picture` | 4211B1–132A | 人別指定、共通名の存在、個体定義の順。下記D。 |
| 127 | `slide_delay` | 59ABFC–C25 | +260。行動後のdelayと別。 |
| 128 | `force_ray` | 59F310–331 | +324。ray色の格納とは別。 |
| 129 | `ray` | 59F297–302 | +320を0にして構成要素をOR。 |
| 130 | `allfunc` | 59CC4F–C70 | +44。回復対象全体の抽出は§16。 |
| 131 | `send_image_degree` | 59B8B3–8F2 | +1CE。send_targetの+1CDと別。 |
| 132 | `add_all` | 59BB55–B94 | +234。全適用と候補抽選は§46。 |
| 133 | `start_degree_turnunit` | 59B1A4–1E3 | +2D8。発射元の条件は§27.2a。 |
| 134 | `afterhit` | 59A9CA–9F7 | +1A0の文字列。実命中者と照準先を区別。 |
| 135 | `start_degree_fix` | 59B0EA–117 | +2D4。homing2の活動開始は§28.1a。 |
| 136 | `forward` | 59BA6B–AAA | +26D。force_fireと異なる欄。 |
| 137 | `360adj` | 全体検索 | 独立名なし。d360_adjと区別。 |
| 138 | `follow` | 59B928–999 | +1D0。onは1、ほかは整数取得。 |
| 139 | `homing2` | 59B412–427 | +1E0。保存座標と整列終了は§28.1a。 |
| 140 | `offset_on` | 59BAE0–B1F | +1FD。offset一覧からも立つ。§30.3。 |
| 141 | `exp` | 58A476,58A5AC | expの参照あり。技能のexp_perと同一とは未確認。 |
| 142 | `colligion` | 全体検索 | 独立名なし。collisionと区別。 |
| 143 | `risize_a` | 全体検索 | 独立名なし。resize_aと区別。 |
| 144 | `risize_interval` | 全体検索 | 独立名なし。resize_intervalと区別。 |
| 145 | `talent` | 59A3E5–431 | skillの文字列を+50へコピーする経路。利用箇所は保留。 |
| 146 | `resize_x_start` | 59E006–270 | +370候補。0ならw開始、さらに共通値へ。 |
| 147 | `degree_type` | 全体検索 | 独立名なし。start_degree_typeの末尾のみ。 |
| 148 | `bome` | 全体検索 | 独立名なし。bomと区別。 |
| 149 | `homig` | 全体検索 | 独立名なし。homingと区別。 |
| 150 | `magic` | 59CCFD–D12 | magicはstrの値比較から+27Cに2を置く。独立した技能キーの証拠ではない。 |
| 151 | `rime` | 全体検索 | 独立名なし。timeと区別。 |
| 152 | `sttr` | 全体検索 | 独立名なし。属性と威力のどちらを意図したか未確定。 |
| 153 | `d360adj` | 全体検索 | 独立名なし。d360_adjと区別。 |
| 154 | `foward` | 全体検索 | 独立名なし。forwardと区別。 |
| 155 | `gun_deley` | 全体検索 | 独立名なし。gun_delayと区別。 |
| 156 | `mprec` | 全体検索 | mprecは文字列あり。名前を直接指すコードと技能用の解釈は未特定。 |
| 157 | `quick_reload` | 全体検索 | 独立名なし。quickreloadも別途検索。 |
| 158 | `resizw_w_min` | 全体検索 | 独立名なし。resize_w_minと区別。 |
| 159 | `rotare` | 全体検索 | 独立名なし。rotateと区別。 |
| 160 | `rush_interval_min` | 全体検索 | 独立名なし。rush_intervalとの関係未確認。 |
| 161 | `rush_inteval` | 全体検索 | 独立名なし。rush_intervalと区別。 |
| 162 | `rush_intrval` | 全体検索 | 独立名なし。rush_intervalと区別。 |
| 163 | `scream` | 589061,589118 | screamの参照あり。技能からの取得は未確認。 |

### SEARCH_ONLY の版別二次監査（2026-12-15、STATIC / FILE）

対象：ver0.67（EVID-0283）と Vahren701 の同梱 PE32。PR #100 の23件を再検索し、PR #102 統合後の main と照合。名前の認識は技能ローダの実行仕様とは区別する。PE 全体で ASCII 小文字の完全名と終端 NUL を検索し、前方が ASCII 英数字または下線なら除外。実行属性のある section から文字列 VA の little-endian DWORD を検索し、次の選択した参照は x86 命令境界でも照合した。未選択の DWORD 一致は機械語の参照と断定しない。

| 対象 | ver0.67 | V701 | 判断 |
|---|---|---|---|
| quickreload | 独立名なし | 0x63459C、参照0x554196 | [戦闘 §29.6a](REF_SIMPLE_BATTLE_ENGINE.md) の版差を再確認。旧版の技能認識は未確認 |
| exp | 4文字列、実行 section の DWORD 一致5 | 4文字列、同4 | 下記の成長用読み取り。技能の exp_per とは別 |
| magic | 16文字列、同4 | 16文字列、同4 | 下記の str の値判定。独立技能キーの証拠ではない |
| mprec | 12文字列、同0 | 12文字列、同0 | 能力名としての存在と独立技能キーを区別。間接参照・表は未調査 |
| scream | 10文字列、同10 | 10文字列、同10 | 下記の文字列選択経路。技能ローダとの接続は未確認 |
| 残る18属性（360adj, colligion, risize_a, risize_interval, degree_type, bome, homig, rime, sttr, d360adj, foward, gun_deley, quick_reload, resizw_w_min, rotare, rush_interval_min, rush_inteval, rush_intrval） | 独立名なし | 独立名なし | 両版で同じ検索条件。綴り補正・別名として自動有効化する根拠なし |

陽性対照12名（exp_per, collision, resize_a, resize_interval, start_degree_type, bom, homing, d360_adj, forward, gun_delay, rotate, rush_interval）は両版とも独立文字列と実行 section の DWORD 一致を1件以上確認した。負の検索は動的な構成・間接参照・大文字や別版の完全否定ではない。

- exp：ver0.67 0x58A400 内の 0x58A475 と 0x58A540 内の 0x58A5AB は、それぞれ exp の文字列を取得 helper 0x585AD0 に渡して record+0x20 を読む。前者は exp_max / exp_mul と同じ関数にあり、戦闘研究の通算経験値閾値と整合。V701 の 0x54274B / 0x5428EC は exp 文字列を 0x53E330 に渡し record+0x1C を読む。V701 の全成長計算はここでは未確定。
- magic：ver0.67 0x59CCA5–0x59CCC6 の取得後、0x59CCFD–0x59CD12 は文字列比較0x40B200の真で Skill+0x27C=2。V701 0x554D03–0x554D17 は比較0x41BE50の真で Skill+0x234=2。同じ値分岐であり、magic 単独キーの読み取りを証明しない。
- scream：ver0.67 0x588FF0 は 0x589060 で文字列を取得し、非空ならその文字列、空なら引数 record+0x70 の 0 / 2 / その他に応じた3経路で既定/設定済み文字列を返す。静的 CALL 索引では 0x4E0833 に呼出し1件。V701 0x4FDC5F の取得呼出し0x53E330後に record+4 を参照し、別の0x4FDDC6–0x4FDDD1では scream 文字列を渡す仮想呼出しを確認した。V701 の全分岐、音声の再生実行、技能キーとの接続は未確認。

FILE：ver0.67 590 script DAT に対し行頭の宣言・代入の近似走査を実施（コメント除去、継承なし、実効ロード順なし）。直接記載の skill ブロックは quickreload 14、360adj 16、exp 4、colligion 6、magic 2、scream 1、mprec 1。台帳上の継承近似件数とは異なる。特に magic 2件は両方 exp_per と併記、bome 2件は両方 d360_adj と併記、rush_interval_min 1件は rush_interval と併記。併記は別名・同義・作者の意図を証明しない。原文・個別技能名・原本指紋を載せない。

検証段階：23属性 × 2版の名前検索、12陽性対照 × 2版、選択した参照の静的命令確認、590 DAT の直接記載近似走査を実施。未着手は間接参照・未知キーのロード処理・実行中の影響、合成/実機試験は未実施。従来の first-pass 区分と件数は ver0.67 技能認識の根拠不足のため変更しない。EX の互換モードは未確認キーを警告・保存し、根拠なく正規名へ補正しない試験が必要。quickreload は既存 §29.6a と版別に扱う。

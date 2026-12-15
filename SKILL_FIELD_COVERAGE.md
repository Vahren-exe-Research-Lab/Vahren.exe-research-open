# 技属性の頻度順解析台帳

2026-12-15、ver0.67（EVID-0283）。[技能発動後処理](REF_SKILL_POST_ACTION.md) の「技属性の頻度順監査」に対応する、今後の未検証項目の作業順。属性名と限定集計値のみで、原作のデータ定義本文・技能名・画像・音声を収録しない。

## 分母と判定方法

- 対象は script DAT 590件、平坦なskill 16,554定義、全unit/classにあるskill/skill2/leader_skill/assist_skill/learn/breakの既知名とskillset.memberを入口とし、next/next2/next3/next4/pair_next/just_next/afterhit/afterdeath/collisionを辿った到達候補13,009定義。親の辞書上書き・コメント除去を行う限定解析。単一の親・既知名のみで、実パーサ、シナリオ選択、使用確率、イベントによる追加等を完全再現しない。全機能の分母は今後見直す。
- 170種類の字句属性のうちこの到達集合で163種類が出現。誤記やエンジンが読まない欄も含む。属性名と内部関数の数は別。順位は継承後の到達候補にキーが出る定義数の降順、同数時は全定義数の降順、さらに名前順。off/0/@も記述があれば数える。
- Loader candidate: 0x599BD0–0x5A4000の広い命令範囲内のNUL終端文字列への参照候補。値名や隣接関数の参照も拾うため、対応属性の確定でも未解析数でもない。非検出は無効の証明ではない。
- First pass = STATIC_PARTIAL（頻度順の今回の静的再照合済、未検証あり）または QUEUED（個別の既存研究があってもこの台帳のレビュー待ち）。完了条件は読み込み/型/既定値、実行/分岐/順序、通常簡易の差、実機比較、未解明の範囲を確認すること。外部実装の修正は別管理。静的解明・合成確認・実機確認を混同しない。 EVIDENCE_LINKED = existing research reviewed and indexed, not a new independent audit or gameplay validation.
- 既存の研究は [戦闘](REF_SIMPLE_BATTLE_ENGINE.md)、[技能後処理](REF_SKILL_POST_ACTION.md)、[AI](REF_BATTLE_AI_MORALE.md)、[召喚・EXP](REF_UNIT_EXP_SUMMON.md)、[DAT](REF_DAT_BEHAVIOR.md) を先に参照する。誤記候補を実装する前には該当版の認識可否を確認する。
- 37/163 STATIC_PARTIAL; 13/163 EVIDENCE_LINKED; 113/163 QUEUED. Review states, not executable completion percentages. Next queued rank: 51. Parallel PRs #93/#94 and prior ledger states are preserved.


### Existing research linked to the queue

| Rank | Existing research | Next verification |
|---|---|---|
| 5?6 | [Sort and help](REF_SKILL_POST_ACTION.md), rank 05?06 | Runtime skill merge and help display |
| 7, 9 | [Force_fire / far](REF_BATTLE_AI_MORALE.md), PR #80 | EX differences and runtime verification |
| 8 | [Image resolution](REF_SIMPLE_BATTLE_ENGINE.md), section 51 | Missing images, combined priority and EX comparison |
| 10, 11, 13?17 | [Slide, range, time, damage, d360, speed, next3](REF_SKILL_POST_ACTION.md), PR #86 | Remaining branches, EX differences, runtime |
| 12; 10?14 supplement | [Simple missile clocks, alpha and slide](REF_SKILL_POST_ACTION.md), PR #87 | Alpha/rendering and normal/simple comparison |
| 8, 18–28 | [Image, color, attr/str, anime, sound and rush boundaries](REF_SKILL_POST_ACTION.md), rank 08 / 12 / 18–28; color and mixed strength: PR #89–90 and reconciliation | Runtime rendering, RNG trace, all modes and EX verification |
| 29-31 | [Name, icon construction and help](REF_UI_SYSTEM.md#skill-metadata-ranks-29-31-2026-12-15-static-file-model) | Accessor fallbacks, icon parser normalization, cache, runtime pixels and EX comparison |
| 32-33 | [Rush interval and EXP branches](REF_SKILL_POST_ACTION.md), rank 32-33; [EXP input and V701](REF_SIMPLE_BATTLE_ENGINE.md) §31.1a | Native runtime, EX migration and growth verification |
| 34–40; 33 supplement | [Swords, summon check, dimension bounds, EXP context](REF_SKILL_POST_ACTION.md) ; existing bright §38 and slow_per PR #66 | Runtime verification, EX comparison and remaining branches |
| 41–50 | [待機・再使用・角度・接触・加速](REF_SIMPLE_BATTLE_ENGINE.md#rank41-50) | 通常と簡易の比較、実機検証 |

## 順位表

| Rank | Attribute | Reachable candidates | All definitions | Loader candidate | First pass |
|---:|---|---:|---:|:---:|---|
| 1 | `func` | 9,427 | 11,961 | yes | STATIC_PARTIAL |
| 2 | `center` | 8,671 | 10,334 | yes | STATIC_PARTIAL |
| 3 | `h` | 8,395 | 10,384 | yes | STATIC_PARTIAL |
| 4 | `w` | 8,386 | 10,374 | yes | STATIC_PARTIAL |
| 5 | `sortkey` | 8,118 | 10,059 | yes | STATIC_PARTIAL |
| 6 | `hide_help` | 7,900 | 9,704 | yes | STATIC_PARTIAL |
| 7 | `force_fire` | 7,370 | 8,900 | yes | EVIDENCE_LINKED |
| 8 | `image` | 7,263 | 8,869 | yes | STATIC_PARTIAL |
| 9 | `far` | 7,160 | 8,659 | yes | EVIDENCE_LINKED |
| 10 | `slide` | 7,123 | 8,512 | yes | EVIDENCE_LINKED |
| 11 | `range` | 6,526 | 8,576 | yes | EVIDENCE_LINKED |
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
| 51 | `movetype` | 1,012 | 1,254 | yes | QUEUED |
| 52 | `pair_next` | 977 | 1,188 | yes | QUEUED |
| 53 | `random_space` | 976 | 1,142 | yes | QUEUED |
| 54 | `offset` | 878 | 936 | yes | QUEUED |
| 55 | `yorozu` | 858 | 1,095 | yes | QUEUED |
| 56 | `next_first` | 832 | 1,210 | yes | QUEUED |
| 57 | `fkey` | 831 | 991 | no | QUEUED |
| 58 | `rotate` | 830 | 903 | yes | QUEUED |
| 59 | `onehit` | 819 | 1,487 | yes | QUEUED |
| 60 | `next2` | 778 | 911 | yes | QUEUED |
| 61 | `knock` | 778 | 881 | yes | QUEUED |
| 62 | `knock_power` | 778 | 881 | yes | QUEUED |
| 63 | `knock_speed` | 777 | 878 | yes | QUEUED |
| 64 | `rush_degree` | 753 | 885 | yes | QUEUED |
| 65 | `summon_level` | 706 | 1,081 | yes | QUEUED |
| 66 | `send_target` | 694 | 1,264 | yes | QUEUED |
| 67 | `height` | 630 | 809 | yes | QUEUED |
| 68 | `special` | 620 | 1,166 | yes | QUEUED |
| 69 | `resize_a_start` | 610 | 675 | yes | QUEUED |
| 70 | `value` | 591 | 1,046 | no | QUEUED |
| 71 | `rush_random_degree` | 555 | 647 | yes | QUEUED |
| 72 | `add2` | 539 | 869 | yes | QUEUED |
| 73 | `msg` | 452 | 656 | no | QUEUED |
| 74 | `resize_y` | 449 | 484 | yes | QUEUED |
| 75 | `next_interval` | 445 | 546 | yes | QUEUED |
| 76 | `resize_start` | 425 | 485 | yes | QUEUED |
| 77 | `just_next` | 419 | 572 | yes | QUEUED |
| 78 | `d360_adj` | 418 | 465 | yes | QUEUED |
| 79 | `resize_w_max` | 413 | 451 | yes | QUEUED |
| 80 | `next_order` | 408 | 504 | yes | QUEUED |
| 81 | `resize_x` | 384 | 422 | yes | QUEUED |
| 82 | `resize_reverse` | 381 | 414 | yes | QUEUED |
| 83 | `resize_s_min` | 372 | 407 | yes | QUEUED |
| 84 | `delay` | 361 | 499 | yes | QUEUED |
| 85 | `slide_speed` | 348 | 404 | yes | QUEUED |
| 86 | `collision` | 341 | 365 | yes | QUEUED |
| 87 | `resize_h_max` | 339 | 366 | yes | QUEUED |
| 88 | `resize_s_max` | 332 | 392 | yes | QUEUED |
| 89 | `type` | 315 | 733 | yes | QUEUED |
| 90 | `add_per` | 315 | 353 | yes | QUEUED |
| 91 | `slow_time` | 310 | 396 | yes | QUEUED |
| 92 | `wait_time2` | 309 | 386 | yes | QUEUED |
| 93 | `attack_us` | 262 | 614 | yes | QUEUED |
| 94 | `resize_x_max` | 260 | 314 | yes | QUEUED |
| 95 | `direct` | 254 | 415 | yes | QUEUED |
| 96 | `resize_y_max` | 238 | 293 | yes | QUEUED |
| 97 | `resize_a_max` | 236 | 284 | yes | QUEUED |
| 98 | `alpha_butt` | 233 | 273 | yes | QUEUED |
| 99 | `flash` | 223 | 295 | yes | QUEUED |
| 100 | `shake` | 196 | 232 | yes | QUEUED |
| 101 | `range_min` | 183 | 231 | yes | QUEUED |
| 102 | `resize_w_min` | 181 | 198 | yes | QUEUED |
| 103 | `resize_h_min` | 178 | 205 | yes | QUEUED |
| 104 | `flash_image` | 174 | 242 | yes | QUEUED |
| 105 | `flash_anime` | 172 | 240 | yes | QUEUED |
| 106 | `hard2` | 156 | 162 | yes | QUEUED |
| 107 | `random_space_min` | 152 | 181 | yes | QUEUED |
| 108 | `afterdeath` | 147 | 150 | yes | QUEUED |
| 109 | `alpha_tip` | 136 | 171 | yes | QUEUED |
| 110 | `resize_w_start` | 135 | 152 | yes | QUEUED |
| 111 | `resize_a_min` | 130 | 138 | yes | QUEUED |
| 112 | `wave` | 125 | 162 | yes | QUEUED |
| 113 | `origin` | 124 | 176 | yes | QUEUED |
| 114 | `slide_stamp` | 120 | 144 | yes | QUEUED |
| 115 | `resize_y_min` | 100 | 105 | yes | QUEUED |
| 116 | `str_ratio` | 87 | 94 | yes | QUEUED |
| 117 | `resize_x_min` | 87 | 92 | yes | QUEUED |
| 118 | `resize_s_start` | 86 | 121 | yes | QUEUED |
| 119 | `ground` | 76 | 82 | yes | QUEUED |
| 120 | `drop_degree` | 69 | 95 | yes | QUEUED |
| 121 | `resize_h_start` | 63 | 69 | yes | QUEUED |
| 122 | `drop_degree2` | 49 | 60 | yes | QUEUED |
| 123 | `quickreload` | 49 | 52 | no | QUEUED |
| 124 | `next4` | 48 | 50 | yes | QUEUED |
| 125 | `cutin` | 44 | 79 | yes | QUEUED |
| 126 | `picture` | 44 | 79 | no | QUEUED |
| 127 | `slide_delay` | 38 | 46 | yes | QUEUED |
| 128 | `force_ray` | 36 | 38 | yes | QUEUED |
| 129 | `ray` | 36 | 38 | yes | QUEUED |
| 130 | `allfunc` | 35 | 87 | yes | QUEUED |
| 131 | `send_image_degree` | 28 | 43 | yes | QUEUED |
| 132 | `add_all` | 23 | 25 | yes | QUEUED |
| 133 | `start_degree_turnunit` | 21 | 26 | yes | QUEUED |
| 134 | `afterhit` | 18 | 19 | yes | QUEUED |
| 135 | `start_degree_fix` | 16 | 26 | yes | QUEUED |
| 136 | `forward` | 16 | 19 | yes | QUEUED |
| 137 | `360adj` | 16 | 16 | no | QUEUED |
| 138 | `follow` | 15 | 18 | yes | QUEUED |
| 139 | `homing2` | 11 | 11 | yes | QUEUED |
| 140 | `offset_on` | 10 | 11 | yes | QUEUED |
| 141 | `exp` | 9 | 9 | no | QUEUED |
| 142 | `colligion` | 8 | 8 | no | QUEUED |
| 143 | `risize_a` | 6 | 6 | no | QUEUED |
| 144 | `risize_interval` | 5 | 5 | no | QUEUED |
| 145 | `talent` | 4 | 10 | yes | QUEUED |
| 146 | `resize_x_start` | 4 | 9 | yes | QUEUED |
| 147 | `degree_type` | 2 | 3 | no | QUEUED |
| 148 | `bome` | 2 | 2 | no | QUEUED |
| 149 | `homig` | 2 | 2 | no | QUEUED |
| 150 | `magic` | 2 | 2 | yes | QUEUED |
| 151 | `rime` | 2 | 2 | no | QUEUED |
| 152 | `sttr` | 1 | 2 | no | QUEUED |
| 153 | `d360adj` | 1 | 1 | no | QUEUED |
| 154 | `foward` | 1 | 1 | no | QUEUED |
| 155 | `gun_deley` | 1 | 1 | no | QUEUED |
| 156 | `mprec` | 1 | 1 | no | QUEUED |
| 157 | `quick_reload` | 1 | 1 | no | QUEUED |
| 158 | `resizw_w_min` | 1 | 1 | no | QUEUED |
| 159 | `rotare` | 1 | 1 | no | QUEUED |
| 160 | `rush_interval_min` | 1 | 1 | no | QUEUED |
| 161 | `rush_inteval` | 1 | 1 | no | QUEUED |
| 162 | `rush_intrval` | 1 | 1 | no | QUEUED |
| 163 | `scream` | 1 | 1 | no | QUEUED |

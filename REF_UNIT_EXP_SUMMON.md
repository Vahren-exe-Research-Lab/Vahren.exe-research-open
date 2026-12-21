# Unit / experience / summon: current evidence summary (T011/T012)

Scope: ver0.67 original PE SHA256 EVID-0283.
Evidence basis: existing B owner reports and independent EXP research on the authorized PC.
All points below are STATIC or INFERRED unless stated otherwise. Original gameplay Golden PASS=0, strict MATCH=0.

## 1. UnitData experience writer
- Native 0x551E50 is linked to battle EXP addition, including direct CALL sites 0x547A8C, 0x551167, 0x551C6A and 0x57F4E9.
- The identified accumulation target is a linked UnitData field at +0x16C; the exact end-to-end caller types, rounding and lifetime are not yet fully verified.
- Do not equate an inline summon cache with permanent UnitData experience.
- References: data/T011_T012_EXP_TRAINING_DEATH_CROSSWALK_NATIVE_20261029.md; exp_research_20261021/EXP_RESEARCH_PROGRESS_20261022.md.

## 2. Training and death
- Training function 0x471E80 uses UnitData+0x170 for a threshold and writes experience to UnitData+0x16C at 0x4723D8; 0x4723DE calls 0x58A650 for level update.
- The native death path references property dead_penalty at 0x588D77, calls getter 0x46F4C0 from 0x588D7C, and writes the experience result at 0x588DE0.
- The bundled context.dat has dead_penalty=95; under the normal nonnegative path this is a 95% retention factor, not an unconditional formula for every boundary value.
- References: data/T011_T012_EXP_TRAINING_DEATH_CROSSWALK_NATIVE_20261029.md; data/T011_DATA_MODEL.md.

## 3. Summon holder and group: different relationships
- The observed static holder flow is source S+0xC -> SummonFlash+0xC -> child Unit+0xC.
- Relevant native sites include 0x54ED70, 0x54ED8A, 0x54F074, 0x54F07A and 0x56F720.
- This proves a propagated holder reference, NOT a unique summon parent ID or experience refund destination.
- Child membership through 0x568710 and the source pointer used by callers are separate relationships.
- Four summon-related caller contexts include 0x54DF4B, 0x550219, 0x57F484 and 0x57F492.
- References: data/T011_SUMMONFLASH_HOLDER_CHAIN_NATIVE_20261027_14H.md; data/T011_SUMMON_CALLER_GROUP_PROVENANCE_NATIVE_20261027_15H.md; data/T011_SUMMON_CALLER_SOURCE_TRIAD_SENTINEL_NATIVE_20261027_16H.md.
- **Provenance / DUPLICATE_LINKED, not a newly curated x86 finding:** B/T013 source `B-20261013-1141-01` (canonical sanitized intake（原資料は非公開）, historical owner PR #18（非公開の旧出典） head `[非公開Gitオブジェクト参照]`) independently matched original report SHA256 `EVID-0284`. Its `0x577260` lookup/null/`node+0x28`/`ret 0x1C` interpretation is **already** represented by the existing `UnitData_FindSummonRecord` symbol and `EXP_CACHE_STRING_KEY_RECORD_ABI` evidence. The subsequent owner `B-20261013-1436-01` refines helper cursor interpretation; helper internals and runtime summon success remain VERIFY. This new link is historical source preservation and correction lineage, **not** a new semantic CURATED fact, Golden PASS or READY.

## 4. P0 remaining, no inferred READY
- Verify whether an inline summon EXP store is transferred to persistent UnitData before battle result cleanup.
- Trace normal and simple-battle EXP paths to the result, save and load boundaries.
- Compare original unmodified game with a controlled SAVE/MAP/DAT/input/RNG capture before accepting strict compatibility.
- This document is a curated entrypoint, not a replacement for the original source reports.

## 5. T011 training count and leader-keyed bonus memo (2026-10-31 06H/07H)
- Original PE SHA256 `EVID-0283` was independently read back. Native E8 at `0x472081` calls `0x595320`; the helper takes a nonzero `Power+0xD8` training count or falls back to scenario `training_up`, with a zero-to-one and negative-to-zero normalization path. Its general role was **already reported** by `dev_lab/docs/PEER_SCRIPT01_FINDINGS_20261011.md` §§61/62.1: newly documented here is the exact producer-to-turn-loop call chain, not an independent discovery of `training_up`.
- Native `0x47229E` calls already-named/inferred leader resolver `0x583DC0`. A null leader takes the base count; otherwise `0x4722BE` searches a stack-local tree through `0x4F8A80`. On a hit, node `+0x10` is added to the base count (`0x4722D0..0x4722D3`). This mapped integer is **not a second independently identified training skill**.
- On a cache miss, the native branch scans the leader's skill array, tests kind `+0x40 == 6` and name `training`, reads its integer `+0x2B0` into bonus `B`, and computes `base + B` at `0x47238E`. Native `0x4723A8` calls `0x4ED3B0` to allocate and populate a 24-byte node from `(leader pointer, B)`; `0x4723BC` calls `0x474A80` for tree insertion. This leader-pointer-keyed memoization is the **new 07H crosswalk**, not a change to the previously recorded training formula.
- Original-PE byte-window SHA256 readback: `0x595320..0x5953AD` = `EVID-0055`; `0x47230D..0x4723C1` = `EVID-0101`; `0x4ED3B0..0x4ED3EF` = `EVID-0170`. Capstone independently confirmed the key E8 sites, field loads and +0x2B0 access.
- Source IDs: `B-20261031-06H-T011-TRAINING-COUNT-PROVENANCE-01` (`data/T011_TRAINING_COUNT_PROVENANCE_NATIVE_20261031_06H.md`) and correction `B-20261031-07H-T011-TRAINING-LEADER-BONUS-MEMO-01` (`data/T011_TRAINING_LEADER_BONUS_MEMO_NATIVE_20261031_07H.md`); owner `B/T011`. The 07H correction takes precedence over any 06H suggestion that node `+0x10` and Skill `+0x2B0` are semantically different effects.
- State: original x86 **STATIC**; stack-local memo lifetime, duplicate-leader behavior, negative bonuses, overflow and realized in-game training remain **INFERRED/VERIFY**. Original-game Golden PASS **0**, strict MATCH **0**, no owner READY or MASTER promotion. The authorized 20x-modified DAT snapshot must never substitute for an unmodified original-DAT Golden fixture.


## 6. T011 temporary leader-bonus map: lifetime and erase paths (08H-11H)
- The prior 06H/07H results already identify producer-to-loop and a leader-keyed **bonus B** memo. Node+0x10 on a hit and Skill+0x2B0 on a miss are the same role; the 07H correction supersedes the 06H suggestion of two effects.
- At 0x472091, native 0x49ED90 creates a 24-byte sentinel (self-linked left/parent/right, count=0) for a stack-local training map, not a proven across-turn cache. 0x4723BC calls generic insertion; a duplicate-key branch frees the incoming node, yet the current Unit still uses precomputed base+B.
- Normal cleanup at 0x4726C1 calls 0x4DEF40 with [begin,head] and then 0x4726D9 frees the sentinel. The full-range branch calls 0x4ED030, which clears nodes through 0x49F6A0 and restores empty head/count.
- The partial-range fallback separately calls 0x4DEC70 from 0x4DEFCF. Its node+0x15 sentinel gate has an invalid-iterator branch, then conditional node-free/count decrement. Ordinary full training cleanup does NOT necessarily execute this partial helper.
- The 0x4DEF6A..0x4DEFDC partial loop saves current node, discovers a successor by right-subtree descent or ancestor walk, deletes old current through 0x4DEC70, then advances using the precomputed successor. Exact C++ type/ABI, malformed-tree behavior and exceptional exits remain VERIFY.
- Independent original-PE SHA256 (end exclusive): 0x49ED90..0x49EE20 = EVID-0086; 0x4DEF40..0x4DEFE8 = EVID-0018; 0x4DEC70..0x4DEEE2 = EVID-0197; 0x4DEF6A..0x4DEFE5 = EVID-0046.
- B/T011 research IDs and evidence paths: B-20261031-08H-T011-TRAINING-CACHE-LIFECYCLE-01 (data/T011_TRAINING_CACHE_INIT_ERASE_DUPLICATE_NATIVE_20261031_08H.md); B-20261031-09H-T011-TRAINING-CACHE-BULK-ERASE-NATIVE-01 (data/T011_TRAINING_CACHE_FULL_RANGE_ERASE_NATIVE_20261031_09H.md); B-20261031-10H-T011-TRAINING-PARTIAL-ERASE-NATIVE-01 (data/T011_TRAINING_PARTIAL_ERASE_NATIVE_20261031_10H.md); B-20261031-11H-T011-PARTIAL-RANGE-SUCCESSOR-PRESERVE-01 (data/T011_TRAINING_PARTIAL_RANGE_SUCCESSOR_PRESERVE_NATIVE_20261031_11H.md).
- Scope: original ASM/E8 and bounded bytes STATIC, generic tree invariants INFERRED, training EXP effect/exception paths VERIFY. Original gameplay Golden PASS=0, strict MATCH=0, no owner READY promotion. Summon EXP transfer to persistent parent UnitData remains unresolved.

## 7. B/T012 and B/T011 historical summon body / runtime constructor (2026-10-13) — curator-reviewed 2026-11-02
- **Source lineage:** historical IDs `B-20261013-1134-01` (T012/T013; owner intake（原資料は非公開）, report `data/T012_SUMMON_CORE_54E7B0_CONTRACT_20261013.md`, original report SHA256 `EVID-0271`) and `B-20261013-1146-01` (T011/T012; owner intake（原資料は非公開）, report `data/T011_SUMMON_RUNTIME_UNIT_56F880_CONTRACT_20261013.md`, SHA256 `EVID-0091`). Both report SHAs were independently matched on authorized PC; source from existing owner Draft PR #18（非公開の旧出典）, pinned head `[非公開Gitオブジェクト参照]`, owner blob IDs `[非公開Gitオブジェクト参照]` and `[非公開Gitオブジェクト参照]`. This is not two new discoveries; both historical IDs were already PUBLISHED_INTAKE on the owner branch.
- **Original native evidence:** independent unchanged-PE SHA256 `EVID-0283`. B1134 full `0x54E7B0..0x54F459` end-exclusive **3241B/871 x86 instructions**, SHA256 `EVID-0047`, **71** direct CALL and one local normal `0x54F458 ret`; B1146 `0x56F880..0x570C81` **5121B/1221 instructions**, SHA256 `EVID-0233`, **101** direct CALL and one local normal `0x570AE4 ret 0x18`. Both complete windows were independently redecoded after translating each PE VA through the actual .text section raw offset, **not** by subtracting the image base alone.
- **B1134 CURATED_STATIC local facts:** `0x54E82A` compares `Skill+0x14C` and chooses direct-string versus candidate-vector path; zero-length vector goes to `0x54F435` cleanup. In the vector branch, `Skill+0x270` directs signed IDIV index versus the `0x54E886 E8→0x5B6EAB` direct CRT rand route. `0x54EE82 E8→0x577260` is the **already documented** keyed record lookup; `0x54F07A E8→0x56F880` and `0x54F096 E8→0x568710` show bounded handoffs to constructor/membership logic. Original return value, count of live summons and total RNG including child calls stay VERIFY. Source `B-20261013-1141-01` is duplicate-linked in §3, not a fresh lookup discovery.
- **B1146 CURATED_STATIC local facts:** `0x56F8CF E8→0x56F6F0` passes a holder/owner input into base initialization, `0x56F8DD` writes candidate vtable `0x63A9E4`. Limited weapon/weapon2 consumer: `0x57027C` gives a unit typed lookup to `0x464290`; its local AL-true branch uses `0x627EB0` and `0x465060` while the AL-false branch uses `0x627EB8` and `0x465060` for class, **not a general property-inheritance rule**. At `0x570A9E`, `Unit+0x8D` is tested; zero chooses `owner+0x48` (at `0x570AA6`) and locally increments `owner+0x24` (at `0x570AAE`); nonzero chooses `owner+0x58` (at `0x570AB3`). `0x570ABB` returns the constructed Unit-like EBP pointer in EAX and `0x570AE4 ret 0x18` releases 24 stack bytes.
- **Overlap/errata:** the `0x54F07A` constructor CALL and `0x577260` record lookup were already present in EXP crosswalk, `B-20261027-13H-T011-UNIT-HOLDER-CTOR-SUMMON-JOIN-01`, and the `Unit+0xC` holder flow in §3; do **not** count these edges twice. Earlier child and holder evidence does not prove owner roster persistence, correct external battle settlement, visible Unit spawn, total RNG, Skill property producer, full constructor ABI or all failure cleanups. `B-20261013-1110-01` ([post-action REF](REF_SKILL_POST_ACTION.md)) uses the constructor-zeroed notification fields later; do not indiscriminately clear them on every tick.
- **Status and next gate:** CURATED_STATIC **only** for the specifically described original-native window/branch facts; all downstream callee consequences, original-game DYNAMIC, external-result G4, Golden PASS, strict MATCH and newly accepted READY remain **0/VERIFY**. Search via `kb.py addr 0x54E7B0`, `kb.py addr 0x56F880`, `kb.py docs`, `kb.py files --task T011`, `symbols.tsv` and the two owner IDs; no generated DB or raw EXE enters Git.

## 8. T011/T012 next-order and karate exp_per: original-ASM/DAT bounded curation (2026-11-03)

Source identity: unmodified research PE SHA256 `EVID-0283`, independently measured. Two existing B owner reports were source-SHA checked on the authorized PC. All facts here are `CURATED_STATIC` for bounded original x86 or declared DAT, not original gameplay/G4/Golden.

### B-20261013-1951-01 — raw next_order and next_interval compile to different Skill offsets

- Owner-sanitized original research（非公開の旧出典）, local relative report `data/T011_NEXT_ORDER_INTERVAL_NATIVE_20261013.md`, report SHA256 `EVID-0125`. Independently decoded native parser window `[0x59C368,0x59C42A)`, SHA256 `EVID-0109`.
- Original PE string operands `0x624E2C='next_order'`, `0x624E28='on'`, `0x624E40='next_interval'`. `0x59C39B E8 -> 0x4647D0` gets the first property; `0x59C3B0 E8 -> 0x40B200` compares it to `on`; `0x59C3B5 MOV BYTE [EBP+0x270],AL` stores the resulting bool. Independently, `0x59C410 E8 -> 0x4647D0`, `0x59C415 MOV ECX,[EAX+0x20]`, `0x59C418 MOV DWORD [EBP+0x274],ECX` store the numeric interval. All three parser E8 sites were matched with V9 `native_callsite` (current V9, not an old V3 inference).
- Pre-existing curated `B-20261013-1134-01` already covers candidate selection in `0x54E7B0`. Native `0x54E862` tests `Skill+0x270`; on the nonempty `Skill+0x158/+0x15C` vector path, a nonzero flag selects signed index/modulo; zero uses direct E8 `0x54E886 -> 0x5B6EAB` rand. Rechecked native window `[0x54E83E,0x54E8A4)` SHA256 `EVID-0211`. This prior consumer is **linked, not recounted**. The direct-key/empty-vector branches, effective interval time unit and complete RNG behavior remain distinct or VERIFY.
- The original normalized source `F10_missile.dat` (SHA256 `EVID-0149`) declares `next_order = on` at line 311. This is a source declaration, not proof of its dynamic caller, full inherited configuration, or game outcome.

### B-20261014-1517-01 — karate root and child have different direct exp_per declarations

- Owner-sanitized original research（非公開の旧出典）, local report `data/T012_KARATE_ROOT_CHILD_EXPPER_SPLIT_20261014.md`, SHA256 `EVID-0012`. Original normalized copy `data/normalized/hakushin067_core/a_default/script/30_スキル/F11_sword.dat` independently re-hashed, SHA256 `EVID-0044` (6,562 lines). No raw DAT was pushed.
- Two roots directly declare `exp_per = off` at L1136/L1199. The next3 chain at L1212/L1218 reaches direct child `sw_karate_js`, which declares `exp_per = 65` at L1241 (also `collision = none` and `damage = -3`). Its two derived child declarations do not explicitly contain `exp_per`; inheritance and actual runtime use **VERIFY**. The graph was already described by `B-20261014-1017-01` and is **not a new graph discovery**.
- Original PE parser `[0x59BDC8,0x59BEA0)` independently decoded, SHA256 `EVID-0223`. Literal `off` at `0x624D00` is compared by `0x59BDF2 E8 -> 0x40B200`; the true path loads the PE double constant `-123456.0` at `0x59BDFB` and writes compiled `Skill+0x2A8` at `0x59BE05`. The numeric path at `0x59BE4D/50/56` converts its integer by the PE double constant `0.01` before writing the same field. This is a conditional parser/source crosswalk; **do not assign an effective EXP rate to every derived child** without its actual compiled Skill pointer and hit path.
- The known `0x551E50` EXP-related consumer and earlier generic exp_per parser sources are antecedents, not newly validated full gameplay. Child collision, actual EXP, legal hit, next RNG and battle settlement remain VERIFY.

**Curation boundary and search:** The new curated meaning is two source-backed compiler/field facts and the observed root/child raw declaration difference. Do not count prior `0x54E7B0` selector, the child graph or generic exp_per helper again. New symbol anchors `0x59C3B5`/`0x59C418` are code sites, **not new function entrypoints**. Search `kb.py addr 0x59C3B5`, `addr 0x59C418`, `docs 0x59BE05`, `find next_order`, and `files --task T011/T012`, then follow the original report SHA and pinned owner source links above. No original-game Golden PASS, strict MATCH, new READY or G4 external-result commit.

### Related source: Skill super-parent ScriptData compiler

For the original x86 bounded super-parent producer/getter and brace-return corrections, see [REF_DAT_BEHAVIOR.md](REF_DAT_BEHAVIOR.md), ScriptData super ancestry section. Six B 2026-10-24/25 IDs are source-linked there. This does not establish effective runtime inheritance of a child Skill, any EXP transfer or external G4 settlement.

## 9. Summon parent/child link, EXP write site and a give-EXP contract (Claude PEER_SCRIPT01, 2026-11-03)

Source: `dev_lab/docs/PEER_SCRIPT01_FINDINGS_20261011.md` §96 (Japanese, full detail). Original PE SHA256 `EVID-0283` decoded directly with Capstone (`dev_lab/_work/summon_exp_20261103/`). Everything here is **STATIC**; original-game DYNAMIC, Golden PASS and strict MATCH remain 0. The legacy refused range 0x5710C0..0x571500 was not analysed.

- **Parent -> children:** parent BattleUnit `+0x178/+0x17C/+0x180` is a `std::vector<BattleUnit*>` of summoned children. The only appender is `0x5774A0(parent, child)` (stdcall, `ret 8`), which also overwrites child `+0x1E594` with parent only when that field is already nonzero. Exactly three E8 callers, each right after a summon spawn: `0x54F245` (normal summon `0x54E7B0`, child from `0x56F880`), `0x5479F0` (simple-battle summon `0x547490`, child from `0x544290`), `0x5537BF` (simple-battle missile summon `0x553390`). No writer shrinks `+0x17C`; dead children stay in the vector and are told apart by child `+0x1867C`. Earlier note: dev_lab story ON-STAND-010 already identified the vector, `0x5774A0`, `0x575A60` and `0x5445E0`; the new part is the complete caller set, the absence of removal and the absence of a reverse pointer.
- **Child -> parent:** no general back pointer. `+0x1E594` is the satellite follow target (`0x571B70`; read by `0x57A9E0`, `0x57D1D0`) and points to the parent only for followers. `+0x1D4`/`+0x1D8` are copied from the parent; `+0xC` is the propagated holder (§3). A DLL that needs child->parent should hook `0x5774A0` (first 5 bytes `53 8B 5C 24 0C` end on an instruction boundary) or scan parents' vectors.
- **Summon cap:** parent `+0x168` is compared with the vector size in `0x57F190`, `0x577600`, `0x577EE0` (when `Skill+0x4C==0`). Because the vector never shrinks, dead children appear to count. INFERRED, VERIFY.
- **Parent defeat:** normal vtable `0x63A9E4`+0x58 = `0x575A60`, simple vtable `0x63A4BC`+0x58 = `0x5445E0`; set `+0x1867C` once, then for each live child check its `element_lost` and call the child's vtable+0x58. `0x575A60` then removes itself from a coordinate bucket list (`0x575CAC -> 0x4BC3C0`), not from the side's `+0x48` unit vector.
- **EXP write:** `0x551FB2 add [edi+0x16C], edx` (bytes `01 97 6C 01 00 00`) inside `0x551E50`; EDI = destination UnitData (= actor `+0x1C8`), EDX = amount, ESI = context (`[esi]` = actor). Early exits: `Skill+0x2A8 == -123456.0` (exp_per=off, constant `0x63B290`), actor `+0x1D0 == 0`, actor `+0x18614 != 0`, context `+0xC != 0`.
- **Summoned child EXP:** goes to the child's own record R (parent-owned tree `+0x1E4B8`), never to the parent's UnitData; and only when the child has a troop (`yorozu=troop*`; never for simple-battle summons). No end-of-battle transfer R -> parent is known (unchanged from §4).
- **Level-up:** `0x58A650` (`ECX` = UnitData, no stack args) loops while EXP >= `+0x170` up to level_max. SimpleUnit (`+0x8C != 0`) checks immediately after the add (`0x551FBA..0x551FD3`); normal units are settled at battle end by `0x575110`, called for every entry of side `+0x48` by `0x514C50`/`0x5200A0` without a `+0x1867C` check (whether defeated units and summons remain in that vector is VERIFY). Strategy-side training writes EXP = threshold then calls `0x58A650` (`0x4723D0..0x4723DE`).
- **Give-EXP contract (design, not implemented):** in battle, `ud = unit+0x1C8`; `ud+0x16C += n` (saturate at `0xFFFFFFFF` in a DLL; original has no overflow guard); if `unit+0x8C != 0` and EXP >= threshold, call `0x58A650(ECX=ud)`; otherwise leave it to `0x575110`. To mirror original gating, skip units with `+0x1D0 == 0` or `+0x18614 != 0`. Outside battle: add, then `0x58A650` if EXP >= threshold. Do not call `0x551E50` directly (context, rate, minimum 10 and duplicate guard).
- **Child-to-parent share skill (design):** hook `0x551FB2`, look the actor up in a child->parent table built from `0x5774A0`, and give `floor(EDX * rate)` to the parent with the contract above. Troopless children never reach `0x551FB2`, so sharing for them needs a separate calculation at the `0x551E50` entry. Grandchildren's parents also hold an R. Clear the table per battle.
- **Runtime check prepared:** log-only x32dbg script `dev_lab/_work/summon_exp_20261103/x32dbg_summon_exp_trace_20261103.txt` (bpcond 0 at `0x5774A0`, `0x551E72`, `0x551FB2`, `0x575A60`, `0x575110`; module base + RVA). NOT RUN.

### 9.1 Original-game runtime log (2026-11-03 09:31 JST, log-only x32dbg, ACTUAL)
- Source: `dev_lab/_work/summon_exp_20261103/trace_20261103_0931.log` and PEER_SCRIPT01 findings §96.6. Normal battle (`+0x8C=0`); one summoner (lv1, has troop) used the same summon 12 times; module base 0x00DA0000.
- `0x5774A0` fired once per summon with the same parent; child count went 0 -> 11. No child died in this run, so "the vector never shrinks" is still only STATIC.
- All 12 children had troop `+0x1D0 = 0` and `+0x1E594 = 0`, and **all shared one record R** (same `+0x1C8`): ACTUAL confirmation of the same-parent/same-key reuse.
- Children reached the `0x551E50` gate 1,459 times, always with troop 0, and **never reached `0x551FB2`**: troopless summons earn 0 EXP. The only 12 adds were the summoner's own cast EXP (+10 each, the minimum).
- `0x575110` ran at battle end for the summoner and the 12 summons (children then fail its troop condition). Correction (2026-11-03): the 11 lv10 units whose `0x575A60` fired did so at the very start of every run, before any attack, so they were not defeated in combat (probably undeployed units being cleared; VERIFY). Units really defeated in combat (the lv5 enemy in run 2, JOKER in run 3) also reach `0x575110`.
- Consequence for a child-to-parent share skill: for troopless summons the hook at `0x551FB2` never fires; the would-be amount has to be computed at the `0x551E50` entry.
- Second run (09:46, `trace_20261103_0946.log`, findings §96.7): same pattern (12 troopless summons sharing one R, 805 child attack attempts, 0 adds). Summoning stopped at exactly 12 in both runs (cap `+0x168` = 12 suspected, VERIFY). Two children were defeated after the last summon, so vector shrink is still untested; defeated children still reached `0x575110`.
- A friendly troop unit with UnitData threshold `+0x170 = 0` earned 2275 EXP at lv5, was defeated, and arrived at `0x575110` as **lv100 with EXP 0**: with a zero threshold some post-defeat path ran the level-up loop to the cap. The responsible writer (death path near `0x588D77` or a `0x58A650`-type loop) is VERIFY, and the zero threshold came from the **test DAT**: the user had written `exp = 0` (DAT `exp` is the base required EXP, not current EXP) on the test summoner and enemy; not an original-DAT behavior (user-confirmed 2026-11-03, `dev_lab/_work/summon_exp_20261103/SUMMON_EXP_LV100_ROOT_CAUSE_20261103.md`). The enemy was already lv100 at `0x575110` entry, so its jump happened between defeat and settle; the summoner was still lv1 there. The summon cap of 12 is that test unit's setting.
- Third run (10:13, `trace_20261103_1013.log`, findings §96.8): JOKER "JOCAR発進！！" (self-hit `sp_jocar_dmg` + `func=summon add=jocar summon_level=100 yorozu=troop3`). The car child had a troop and **its 648 hits all added EXP (400,950 total) to the car's own R**, none to JOKER's UnitData. JOKER (parent, alive at link time) was then defeated: its EXP went 107,286 -> 101,922 (= x0.95 dead_penalty) and lv25 -> 26 at defeat, and it still received +8,250 after defeat. At settle the car's R was over threshold but R is discarded, so EXP earned while transformed is lost. A share skill hooked at `0x551FB2` works for troop summons; for chains such as JOKER -> car -> joker_re it should climb to the top parent's real UnitData.

## 10. Battle-time DAT bridge facts found while building HakushinExp (Claude PEER_SCRIPT01, 2026-11-03)

Sources: `dev_lab/_work/summon_exp_20261103/EXP_DAT_DESIGN_20261103.md` (Japanese, runtime records 1-5), logs in the same folder, HakushinExtensions main c3728c5 (`docs/EXP_PLUGIN.md`, `docs/DAT_ROUTINE_BUS.md`). STATIC = original x86 read with Capstone; ACTUAL = original game with log-only x32dbg breakpoints or the HakushinExp/DAT-routine-bus plugins.
- **Unit name -> BattleUnit (STATIC + ACTUAL):** `0x49E780` is `__fastcall` (ECX = NUL-terminated name, EDX = evaluator) returning the BattleUnit in EAX; it walks a multimap at **evaluator+0x1EEBEC** (evaluator = script context + 0x504; context = GameManager VA 0x8BE2F0) and returns the first living unit (`+0x1867C == 0`), else the first gone one. 19 call sites (isDead 600 / getDistance 605 / getLife 608 in `0x44F470`, command executor `0x4A1250`, `0x4A7A90`, `0x4B4710` incl. skillTroop, `0x56AB20`). Insert `0x49E560` from both unit constructors (`0x56F880`, `0x544290`), keyed by UnitData+0x1C, so summons are findable by name; clear `0x48ABF0` (callers `0x40D1E4/0x40E2C3/0x40F362/0x48AAEC`). x32dbg showed EDX = evaluator 0x0125E7F4 (base 0xDA0000); a live read-only peek showed size 0 outside battle at evaluator+0x1EEBEC, while context+0x1EEBEC holds unrelated data (an earlier wrong reading).
- **DAT command entries (ACTUAL):** `0x4A1250` (ECX = evaluator, 1 stack arg, ret 4) has three E8 callers. Outside battle commands go through `0x433B62` (function 0x4338D0). **In battle, battleEvent ticks and dead_event go through `0x49356A`** (function 0x493300); `0x433754` was not seen. dead_event runs at the moment of death, not after the battle. The evaluator value is the same in and out of battle.
- **DAT variables (ACTUAL via the plugins):** numbers map at context+0x4C4 (value record+0x1C, int32); string arrays at context+0x1E8B40 (vector<std::string>, nil +0x39), `@name` stored without '@'. Ordered-tree lookups (std::less<string>) work; a DAT routine call with ~6 variable lookups costs ~0.65 ms via ReadProcessMemory.
- **EXP observation and transfer (ACTUAL):** redirecting the four E8 calls to `0x551E50` and diffing UnitData+0x16C gives each change; adding EXP to a **gone** unit's UnitData is kept and settled by `0x575110` at battle end (JOKER after its self-kill transform: +433,620 and +440,055 in two battles, level-up seen in game). Normal battle cost of the hook: 18 us average per EXP change (714 changes).
- **Startup trap (ACTUAL):** if any script DAT is held open by another process (here a Desktop Commander content search left `a_default/script/10_ユニット/17_遠野の世界.dat` open), Vahren.exe shows the loading screen and exits with code 0 after ~1.5 s, before the plugin loader logs anything. Not a corrupt install; release the handle (`dev_lab/_work/summon_exp_20261103/STARTUP_LOCK_ROOT_CAUSE_20261103.md`).
- **DAT text (ACTUAL):** a DAT rewritten with LF line endings gives a syntax error at load; keep Shift_JIS + CRLF.
- **Troopless summons can earn with the original formula (STATIC + ACTUAL 2026-11-03 22:40):** inside `0x551E50` the only use of BattleUnit+0x1D0 is the non-null gate at `0x551E74`; none of its callees (0x5B6ED0, 0x5D1B80 math, 0x58A650 level-up on UnitData, 0x571A40 reads +0x8C/+0x1F8, 0x4E13F0 image-popup creation (corrected in REF_SIMPLE_BATTLE_ENGINE.md §44.5), holder vtable+0x24 "levelup" event) read it. Lending a dummy non-null troop for that single call (and restoring 0 right after) made 12 troopless `inyume` summons produce 2,216 normal EXP adds (2,070,585 total) that a rule passed to their summoner; no crash or side effect seen. HakushinExp op 32.
- **Summoning skill per child (STATIC + ACTUAL 2026-11-03 22:55):** the normal-battle summon `0x54E7B0` (fastcall, EDX = compiled skill) stores the skill at `[esp+0x44]` right after its prologue (`0x54E802`) and keeps it there; at the link call `0x54F245 -> 0x5774A0(parent, child)` the skill is at the callee's `[esp+0x50]`. The compiled skill starts with its key as an MSVC std::string (+0x00): in game the car read `sp_jocar_nt2` and twelve summons read `s_inyume`. Simple-battle summon links (`0x5479F0`, `0x5537BF`) not yet covered.

## 11. Attack/status events, unit vanish and simple-battle summon links (Claude PEER_SCRIPT01, 2026-11-04)

Sources: `dev_lab/_work/summon_exp_20261103/EXP_DAT_DESIGN_20261103.md` (runtime records 8-11), HakushinExtensions main (`core/hakushin_exp_plugin.c`, `docs/HAKUSHIN_EXP_README.md`, release exp-v1.1). STATIC = original x86 read with Capstone; ACTUAL = in game through the HakushinExp plugin.
- **Per-hit damage event (STATIC + ACTUAL):** in the damage core `0x550E70` (6 callers: SimpleUnit 0x546B53/0x546DDF/0x547F60, missile hit 0x54DAFE, unit melee 0x57E43A/0x57E7E0) the final damage incl. distance falloff is in EDI (`0x5510DB`); the victim's vtable+0x70 is called with a separately adjusted HP value (0 when Skill+0x280 is 0.0, 1,000,000 for mode 0, boss scaling with victim+0x1867E, min clamp `[0x65BDA4]`), then `0x551167 call 0x551E50(victim, damage, victim UnitData+0x178)` with EAX = context (attacker = [ctx], skill = [ctx+8]). The EXP formula divides arg1 by arg2 (damage / max HP). The call happens for every hit, also when the skill has `exp_per=off` or the attacker has no troop (gates are inside 0x551E50); mode 10 passes damage 0.
- **Per-target status-skill event (STATIC + ACTUAL):** `0x551490` (thiscall ECX = context, arg = receiver; callers 0x5461FF, 0x547CE8/0x547D46, 0x54E317, 0x54E4A3/0x54E595, 0x5531DB) applies a status skill (probability Skill+0x230, status list Skill+0x158) to one receiver and ends with `0x551C6A call 0x551E50(receiver, amount, …)`. In game the support skill 士気向上（攻撃） arrived under its own key `sp_attack` (not a child skill); 整列, 歌唱 and a negative-amount debuff (karaage_at3) also arrived here. Distinguishing the two callers by return address (0x55116C / 0x551C6F) gives attacker/victim/amount/skill for every hit and every buff without new patches.
- **Unit vanish = vtable+0x58 (STATIC + ACTUAL):** the original battle command `removeTroop` (`0x4B4710` case 4, string xref 0x4B4DAC) resolves names through `0x49E8B0` and calls each unit's vtable+0x58 (thiscall, no args) directly from DAT command context, like element_lost in `0x575A60`. HakushinExp does the same for summoned children selected by summoning skill (only for the two BattleUnit vtables 0x63A9E4 / 0x63A4BC): 105 units removed in normal and simple battles with no crash or visual glitch; the units count as defeated (their dead_event/break run). DAT also has `eraseSkill`/`removeSkill`/`addSkill2`/`storeSkillOfUnit` for skill stealing.
- **Simple-battle summon links (STATIC + ACTUAL):** `0x547490` (thiscall ECX = skill, arg = summoner) keeps the skill at `[esp+0x18]` and links at `0x5479F0 -> 0x5774A0` (callee `[esp+0x24]`); `0x553390` (ECX = skill, arg = missile; parent = missile+0x78) keeps it at `[esp+0x2c]` and links at `0x5537BF` (callee `[esp+0x38]`). In game: s_inyume 12, s_iwana_nt 130/235, sp_abesan_nt2, sp_skrn_nt2 recorded in simple battles. The recorded key is the skill that actually summons (for a missile chain, the missile-side skill, e.g. `abesan_yari1_pr1b`).
- **Simple battles run battleEvent (ACTUAL):** DAT routine calls from battleEvent reached the plugin in CPU-vs-CPU simple battles; the troopless dummy-troop loan also works there (inyume simple=1 gains).
- **Cost (ACTUAL):** per EXP change 2.9-3.1 us average over 4k-32k changes; per DAT routine call 0.28-0.35 ms.


## 12. 0x587CC0：キャッシュ返却と確認済みの集計経路（2026-11-05 訂正）

`Unit_CachedValueOrAggregate` は確認済みの分岐を表す調査用名。旧名 `Unit_ResetLinkedRuntimeFlags` と「参照元の状態を変更する」という旧説明は、後日のT011§17・300–308行（原資料は非公開）の範囲へ限定し直す。対象は迫真戦記ver0.67、VA 0x587CC0。

- 保存済み静的報告の302行：stack byte引数が0なら、Unit+0x1C4のキャッシュをEAXへ読み、ret 4で返す。
- 303–304行：非0経路では複数フィールドと要素列から重み付きの入力集計へ進むが、取得済みなのは先頭110命令の途中まで。非0経路の最終EAX、関数内部の+0x1C4書込、全体の副作用は未証明。一律のstat resetやbuff消去を証明するものではない。
- 293行と304行：状態setter側のcallerは返却EAXをUnit+0x1C4へ保存する。callerのstoreをcallee自身のstoreと混同しない。戦闘生成callerと後段0x571B70も区別する。

出典は固定保存版 `research/recovered/principal_models1/reports/data/T011_DATA_MODEL.md`、SHA256 `EVID-0192`、主根拠300–308行、callerの補助根拠293行。[関数ページ](reference/symbols/00587CC0.md)と訂正履歴（原資料は非公開）の `CORRECTION-UNIT-CACHED-VALUE-NOT-RESET` から辿れる。静的区分は元報告の範囲を維持し、今回の原作再解析・実機確認はない。

未取得の後半は取得し直していない。Unitの具体型・UnitRuntimeとの同一性、キャッシュの論理用途、戦闘跨ぎのbuff寿命、完全なABI・副作用は未確認のまま。新しいフィールド型やcalleeのwrite関係は採録しない。


### 別の実装報告との相違・確認範囲

F§64.2・1671–1678行（原資料は非公開）は「実装した関数」の `unit_strength_587cc0` を説明し、fv_*係数の各積をchopしてdef+0x1C4へ格納すると記述する。F§75・2702–2708行（原資料は非公開）にも引数1の返値を使う評価式がある。固定保存版FのSHA256は `EVID-0180`。これは参照すべき実装・静的対応の著者報告として残す。

ただし、この実装説明の引用箇所は原作calleeの完全な命令列・内部store位置を提示していない。節固有の観測日時も不明で、文書題名の日付だけでT011との新旧を決めない。「内部書込未証明」はT011§17の限定取得範囲に対する記録であり、すべての研究に格納報告が存在しないという主張ではない。Fのstrengthという命名・式・格納と、原作callee/callerの帰属・完全な返値・副作用は未照合。今回、その報告を新しいwrite関係や確定用途へ自動採用せず、保留された後半も取得しない。

## 同じnode+0x28でも保存形式を分ける

保存済みEXP save/cache境界の証拠票（原資料は非公開）26–29/50–53/74–78行（SHA256 `EVID-0252`）は、2つの木の保存形式を明示的に分けている。

| 研究用の部分レイアウト | +0x28の役割 | 既存関数との関係 |
|---|---|---|
| [SaveUnitDataTreeNode](reference/structs/SaveUnitDataTreeNode.md) | UnitDataへのポインタを格納 | 0x460000がowner+0x300の木のノードからポインタ値を読む |
| [SummonRecordCacheNode](reference/structs/SummonRecordCacheNode.md) | 埋め込み記録の先頭。欄の宣言型はunknown | 0x577260がowner+0x1E4B4のcacheから見つけた記録のアドレスを返す |

同じ数値のオフセットを型同一性・同じ間接参照段数の証明にしない。cacheの468Bという大きさは別の構造導出（原資料は非公開）358–369行（SHA256 `EVID-0183`）の限定された著者報告であり、完全なC++宣言型や実行時動作を確定しない。keyやowner全体の型・別場面の同一性は追加採録していない。

元報告の静的・未実行・VERIFYの区分を保つ。全save経路が同じwriterを使うこと、召喚EXPがsave以前に移されないこと、全間接CALLを網羅したことは証明していない。正式レイアウトへの部分採録と、実機確認・ゲーム結果の保証を分ける。


## 制作時の注意：実HP変化と経験値の入力を分ける

保存済みEXP研究 CP22–CP24（原資料は非公開）は、攻撃・回復・複数項目回復の入力を区別しています。攻撃0x550E70の確認経路では、HP用補正値とは別に保持した計算値を0x551167から渡します。実際に減ったHPだけで経験値を求め直しません。分母はHP処理から戻った後のUnitData+0x178読み出しです。

回復0x551490も、上限まで実際に回復できた量に差し替えず、元の計算量を0x551C6Aから渡します。heal(kind3)は共通helper0x551E50で固定2%の枝を選ぶため、回復量への単純比例ではありません。add_all経路で同じcontextを使い続け、外部resetがなければ、context+0xCのgateにより項目数ぶん再加算されません。全弾・全対象で1回という一般化や、満タンへの発動・経験値稼ぎの成立は未確認です。

これは保存済み著者の局所静的報告を事典へ反映したものです。今回の原作再解析・合成コード実行・実機再検証はありません。古い研究の未解決事項と後日の実機報告は、それぞれ対象と確認範囲を保って読みます。

## 13. Writing DAT arrays from native code, kills, sides, and testing facts (Claude PEER_SCRIPT01, 2026-11-04/05)

Sources: `dev_lab/_work/summon_exp_20261103/EXP_DAT_DESIGN_20261103.md` (runtime records 12-15), HakushinExtensions main (`core/hakushin_exp_dat.h`, `docs/HAKUSHIN_EXP_README.md`, release exp-v1.2).
- **DAT string arrays are vector<std::string> built by two original helpers (STATIC + ACTUAL):** setv/addv (`0x4AE0F0` variable-command dispatcher, op36 at 0x4AFFD2 / op37 at 0x4B0100) build a local vector with `0x415530` (push_back; custom ABI: ECX = source std::string, EDI = vector; copies with the game CRT) and free it with `0x4154F0` (ECX = vector: destroy strings, free buffer, zero the three pointers), then erase+insert the map entry (`0x49EC50`, `0x49F730`, `0x49FE30`, `0x49F7D0`). The arrays map is at evaluator+0x1E863C = context+0x1E8B40. Emptying an EXISTING array's vector (map node +0x28) with 0x4154F0 and refilling it with 0x415530 (source = a unit's own UnitData+0x1C name, or a std::string image in plugin memory) is safe from the DAT routine bus: 85 writes matched an immediate read-back, and DAT read the result with `countVar` and `storeIndexVar` (ACTUAL 2026-11-04).
- **Kill = the hit after which the victim's +0x1867C is set (ACTUAL):** at the damage-core call 0x551167 -> 0x551E50 the victim's gone flag is already set by the killing hit (victim vtable+0x70 runs before). Detecting the first such hit per victim identified the killer (JOKER's car `ch1_nt` killing a Lv3 test infantry, 2026-11-05).
- **Sides:** BattleUnit+0x1D4 compared between units separates allies and enemies (a rule restricted to the other side of the test summoner hit only the enemy, 546 times).
- **Testing facts (ACTUAL):** loading a save uses the unit stats and skills stored in the save, so DAT edits to units take effect only in a new game; for a unit with a class, the class `skill` was used even after changing the unit's own `skill`; a unit `hp = 500000` did not cap the in-battle HP at 500,000 (JOKER survived 999,999 damage), so `hp` is not the final maximum.
- **Hit records:** queuing (actor, victim, amount, skill) from the damage/status events and draining them in battleEvent (`hk_exp_pending` written into an existing numeric DAT cell) let DAT react to hits without running script inside the damage core; vanishing the recorded victim's summons by pointer removed exactly the attacked summoner's children (ACTUAL 2026-11-04).

現在版の著者原報告209行（原資料は非公開）を保存した。runtime12/13は旧版と同一、runtime14/15（198–209行）は今回追加回収。上記ACTUALは著者の日時・試験条件に限定した観測であり、全ユニット・全入力・全ABIの安全性を保証しない。今回のnative再解析・ログ/DLL実行・実機再試験はない。

根拠の区分：primary185行は2つのvector helperを使った85回の書込成功を報告する。ECX/EDI・解放/3ポインタ零化という内部契約、および+0x1D4/+0x1867Cの具体offsetは上のREF著者STATIC説明に依存し、このprimary追記だけで全ABI・offsetを新たに実測したとは扱わない。

## 14. 通常戦闘の召喚：予約・飛翔・出現と部隊分岐（2026-12-15）

対象: ver0.67 同梱PE、（照合済み公開識別子 EVID-0283、原本指紋は非掲載）。原本 x86 の objdump 静的再読（STATIC）。§3,7–10 と [簡易戦闘の研究](REF_SIMPLE_BATTLE_ENGINE.md) §16.1,19,27.6,37.4、および [AI研究](REF_BATTLE_AI_MORALE.md) の通常召喚入口の既知事項を照合した。既知の4呼出点や連射タイマーを新発見として数えない。今回の追加は召喚予約から活性化までの状態遷移と関連局所分岐。DYNAMIC・Golden・READY は未確認。

### 14.1 召喚は到着前に構築・配置予約される

通常戦闘の 0x54E7B0 では次の順となる。

- 0x54ED95–0x54EDC1: SummonFlash に source(+7C)、Skill(+78)、段階(+8C=-1)、画像カウンタ(+90=0)、初期 alpha(+5C=255)、Skill+2C の RGB を保存。
- 0x54F07A → 0x56F880: 子 Unit の構築。0x54F0E1 → 0x4E70E0: 配置候補。
- 0x54F22C–0x54F239: 子の仮想+54 に座標・向き・mode=1 を渡す。0x54F245 → 0x5774A0: 親とのリンク。0x54F2BC–0x54F2CC: Flash+84/+88 に到達点、+80 に子ポインタを保持。
- 通常 Unit の +54 実装 0x574F70 で mode=1 は座標設定と 0x575062→0x4E4EA0 の占有処理を行い、0x57507D で Unit+1867C=1 として早期 return。mode=2 は 0x574F7C–0x574FC7 で登録経路を通り、0x574FC0 で +1867C=0 に戻す。通常 Unit 更新の 0x57AA11 も同フラグを参照する。

確保・配置・親リンク・活性化を同じ時点として扱えない。+1867C が非零だから常に死亡とは限らない（§13 の撃破観測はダメージ処理内の観測）。敵の索敵対象になるか、予約地の占有の見え方、待機中の親死亡（0x575AE2–0x575AE9 は非零フラグの子をスキップ）についての最終挙動は要実機検証。

### 14.2 SummonFlash の二段階の時間・画像

既知の vtable 0x63A65C の画像選択 0x54F460、更新 0x54F490 を再読した。

- 0x54E9F4–0x54E9FD の初期寸法候補は 20×20。yorozu の w/h による変更分岐がある。別の初期寸法ゼロ化経路もあり、常に20とは限らない。
- 段階=-1: 0x54F4E3–0x54F502 が Skill+2A0 の速度を選び、ゼロなら定数 0x62A198 の double 8.0 を使う。方向計算・座標差による制限を 0x54F533–0x54F5CA で行う。矩形の x 中心・y 下端が到達点と一致すると +8C=0（0x54F5DE–0x54F601）、次の更新へ進む。全方向の丸めと停滞条件は未検証。
- 段階=0 の更新: 0x54F625–0x54F665 で Skill+1C/+20 の寸法、到達点への座標設定、alpha(+24)、RGB(+2C) へ切替え、画像カウンタをゼロにする。
- 0x54F667–0x54F688: 段階カウンタが Skill+2B0(time) と等しいとき、予約子 Unit の仮想+54 を mode=2 で呼ぶ。
- 0x54F68A–0x54F6A6: time + anime×anime_interval 以上で終了経路、それ未満なら 0x54F70D で段階を加算。
- 0x54F4AB–0x54F4CE: anime>0 の画像カウンタを anime×interval で折返す。0x54F460–0x54F48A: frame index は counter/interval、anime<=0 は単画像。

合成例（静的コードからの予測、実機観測ではない）: 到着次更新を t=0、time=12、anime=7、interval=2 とすれば t=0 で本来のエフェクトに切替、t=12 で子活性化、t=26 で終了経路。飛翔更新数は別。発動と同時に出現・行動開始する実装や、エフェクト到着時に初めて確保する実装はこの経路と同値ではない。

### 14.3 range=0 と負数は別

0x54E8EA–0x54E98B: 目的点なしでは Skill+290 を使用し、ゼロのみ 0x68B2D8 の96に置換。目的点ありでは距離を整数化し、同じ符号付き射程で上限を掛ける（0x54E983 の signed compare）。0x54E993–0x54E9DF の三角関数と丸めで希望座標を作る。内部 range=-1 を96に置換してはいけない。希望座標と実配置座標は別である。連射の kind4 準備にも同様の分岐（0x54FA55–0x54FB7F）。DAT読込全体を通じた正規化と最終座標の全条件は未検証。

### 14.4 弾からの召喚・連射

0x54DF0D–0x54DF4B は後続部品種別4を分岐し、所属管理側の数と btl_unitmax を比較（等値は拒否しない）。rush=0 は元弾の矩形 x中心/y下端を起点に 0x54E7B0 を呼ぶ。rush 非零は 0x54DF58→0x54E039 の RushMissile 経路。0x5501D6–0x550219 は連射更新の種別4で召喚を呼ぶ。既知の rush_interval 規則（[簡易戦闘の研究](REF_SIMPLE_BATTLE_ENGINE.md) §40）と組み合わせ、各 pulse が召喚入口へ到達する必要がある。各経路で同じ MP・summon_max 検査が繰り返されるとは局所コードからは言えない。

### 14.5 部隊モードと配置失敗

0x54EBDB–0x54ED66 は yorozu の troop / troop2 / troop3 のキー有無に応じ局所モード1/2/3を選択し、親 Unit+1D0 が無い場合はモード0へ戻す。0x54EF8A–0x54F03D: 0は部隊なし、1は親の部隊参照、2/3は連射序数0で0x567EE0、後続は親の子リスト末尾の部隊を参照する経路。部隊参照が非零の場合は 0x54F096→0x568710。troop3 固有追加分岐は 0x54F30A–0x54F353 にあるが全効果未確定。別召喚の割込み時の所属は要検証。
配置候補が得られない場合も一律中止ではない。0x54F0EA 以降は yorozu center のキー有無で、0x54F164–0x54F177 の子仮想+58を呼ぶ経路と、0x54F18A–0x54F218 の地図中心を利用するフォールバックを分ける。

### 14.6 未検証と再現時の試験

単発・rush/間隔0・弾経由で allocation, mode1, link, 到着, mode2, cleanup を別のイベントとして記録する。range 0/負/正、空きセルなし、center有無、親の死亡、troop各モード、複数召喚の交錯、通常/簡略戦闘を比較する。静的結果のみであり、ゲームの実行、描画一致、全分岐網羅、他版との互換性は未確認。原作ファイル・逆コンパイル全文は公開しない。

## 15. 召喚の上限は生成経路・所属管理数・親子記録を分けて扱う（2026-12-15、STATIC/FILE/MODEL）

対象はver0.67の同梱PE（EVID-0283）と添付Vahren701の同梱PE。いずれもZIPからVahren.exeを取り出し、objdump -d -M intelとPEセクションによる文字列位置を照合した。既報の§7,9,11,14、[戦闘AI研究](REF_BATTLE_AI_MORALE.md) 第13次V、[戦闘処理研究](REF_SIMPLE_BATTLE_ENGINE.md) §16.1,19,54の説明を確認した。既知の入口比較は新発見として二重計上せず、管理数の生成・除去時の書込、比較位置の全直接参照と発動後の境界、常時技能による上限変更、別版比較、配布DATの集計を追加する。実機再現は未実施。

### 15.1 btl_unitmax は戦場全体の絶対生存数ではない

ver0.67の直接参照を逆アセンブル全域から検索した。対象グローバル0x65BD68について、読込時の書込1箇所（0x45B143）と比較4箇所（0x547530、0x54DF21、0x5533EC、0x57F1ED）を得た。各比較の直後は符号付きJG（0x547536/54DF27/5533F2/57F1F3）。所属管理者[Unit+1D4]+24が設定値を超えるとその入口で拒否する。等値は拒否しない。直接参照の検索は間接ポインタ経由の全アクセスを保証しない。

追加の管理数の更新箇所：

| ver0.67 | 更新 |
|---|---|
| 0x544512–53D（SimpleUnit構築） | +8D=0なら所属管理者+48の一覧へ追加して+24を1増加。非0なら+58の別一覧へ追加し、この増分を行わない |
| 0x570A90–ABB（通常Unit構築、§7既報の再確認） | 同じ条件・一覧分岐と増分 |
| 0x55A7DC–80D / 0x55AF4D–78 | 同じ条件の別の構築経路で増加 |
| 0x544614–62E、0x544732–738 | SimpleUnitの除去入口で+1867Cを検査・設定し、到達経路で所属管理者+24を1減少 |
| 0x575A99–AB3、0x575C34–3A | 通常Unitの除去入口でも同様 |

この増減は親の召喚子一覧の長さとは別。特に通常の召喚子は0x54F07Aで構築され、0x54F239の配置予約・0x54F245の親へのリンクより先に構築側のカウンタ増加が起こり得る。予約中の+1867C=1と管理数に含まれていることを両立できる。管理数を画面に出た生存体だけの再集計に置き換えない。+8D非0の全種別、例外的除去の増減の釣合い、カウンタ初期化および全間接アクセスはVERIFY。

### 15.2 発動前のゲートと絶対生成上限を混同しない

通常直接召喚0x57F190、簡易直接召喚0x547490は、所属数の検査後にspecial=0の場合だけ子ポインタベクタ長（+17C−+178）/4と個体上限+168を比較する。通常は0x57F20B–211、簡易は0x547552–558。等値での拒否／別の技一覧復元経路は既報第13次V。召喚子が消えてもベクタが保持されることは§9既報。

弾起点通常0x54DF15–2D、弾起点簡易0x5533D2–3F2の比較は所属数だけであり、これらの入口の局所経路には直接召喚と同じ個体上限ゲートがない。通常の連射更新0x5501D6–219は生成0x54E7B0を呼ぶが、上記グローバルの直接参照は含まない。0x54E7B0の本文にも同グローバルへの直接参照はない。簡易側は入口で比較するが内部反復0x55362D–967に同グローバルの直接再比較はない（§54の二重反復と関連）。これは発動前の判定を個体生成毎の絶対上限と同じにできない根拠。ただし配置、割当、他の間接ゲート、生成成功を網羅していないため、実際の超過数はVERIFY。

親子リンクは成功側の0x54F245、0x5479F0、0x5537BFから0x5774A0で作る。通常の配置失敗時、centerキーのない枝0x54F164–185はリンク呼出より前に生成子の仮想+58を呼び終了へ進む（§14.5）。従ってリンク数を注文数、試行数、確保数と同じにしない。空き位置が見つからなかった注文を最初からすべて累積召喚数に加える方式とは差がある。親子リンクに達した後の不発・特殊モードの取扱いは別途確認する。

### 15.3 個体上限の初期値と status の加算

初期化0x5729C6–0x572A28は UnitData のsummon_maxを読み、値0ならunit_summon_min（未指定時1）、最後に負なら0。既報第13次Vを直接再照合した。上限を1000等に丸める分岐はこの局所にない。
追加確認：能力初期化0x574101–10Eは種別6（status）を選び、0x57422A–28Aではadd2リストが空ならattrを候補に追加、非空ならリストを複製する。0x5742C0–666の各候補でyorozuの同名値（0x574319–32D）を探し、無ければtime（0x574333–339）。文字列VA 0x6282B8はsummon_maxであり、その比較成功枝0x574395–399で符号付きの値をUnit+168へ直接加算する。directフラグをこの局所で検査することや、加算直後のゼロ下限／固定上限処理は確認されなかった。初期値正規化とstatusの加算を同じ時点に移動しない。個人・部隊・リーダー・training適用の外側条件、全再初期化経路、負の加算結果の最終消費はVERIFY。

なお unit_summon_level は0x45AE41–70で既定25、百分率へ変換して0x65BD70に保存する。個体summon_levelが0ならこの倍率を使う枝0x572A5A–71、技の召喚倍率の選択0x54EEDC–0x54EF34も再照合した（既報§16.1）。人数制限とレベル倍率を区別する。

### 15.4 召喚者死亡時の例外 element_lost=off

通常0x575AE2–E9、簡易0x544659以降は子+1867C非0なら飛ばす。通常0x575AF5→0x585AD0、簡易0x54466Cの取得先は子のUnitDataのelement_lost。文字列0x628348/0x62A2E8はoffであり、完全一致なら通常0x575B70→0x575C16、簡易0x5446F7→0x544718でその子の除去を飛ばす。通常側の除去実行枝には0x575BE1→0x4E1550（名前MissileFlash）もある。したがって親の除去で生存中の全召喚物を無条件に除去しない。予約中の子、再帰的な子、特別なフラグ、親死亡後の出現については§14.1と合わせて実機照合が必要。

#### 配備3体の親撃破・生存を通常入口で比較

原作0.67の配布を継承込みで調べ、RUの護衛 kengo・guardian とナイルの sakebone2 が element_lost=off、比較した inyume が未指定であることを確認した。通常 0x575AE2–0x575C16、簡易 0x544659–0x544718 を局所実行。両方とも、活動中のoffは子の除去を呼ばず、未指定・on・非完全一致の対照では呼んだ。予約中などの子の既存印を立てると、値を引く前にこのループを回避した。計24条件。名称辞書と子の除去末端は観測用、原作で子がその後いつ出現するかや戦闘全体は本試験の対象外。

EXの通常BattleView、平地で配備の s_goeinomi と s_crow を正規の明示発動入口へ通し、出現済みの子がいる状態で試験射撃により親を倒した。他に味方・敵がいるので戦闘終了ではない。RUの護衛2体は出現107、親と同じ116に死亡、ナイルの1体は出現118、親と同じ128に死亡。親を撃破しない対照では3体とも生存し、未指定の inyume では親と同時に死亡した。これはEXが実配備のoff対象3体を生存させない具体例であり、汎用の変身、予約中の出現、他の召喚経路には一般化しない。[EXの既存票 #2283](https://github.com/ButaMonky/vahren-extension/issues/2283) に条件を限定して追記、製品未変更。


#### 親の撃破が出現と同じ更新の条件、孫を持つ実配備例

上の3体を繰り返さず、通常直接（HSIの蟻、化け物、虫）と弾からの連鎖（土嚢）の4技を、同じEX通常BattleViewの平地・配備グラフで比較した。各技とも通常の明示発動、別味方を戦場に残して試験射撃で親を倒した。各7条件、全28走行。

| 配備の根 | 無撃破時に子が出た更新 | 親だけが同じ更新で撃破される条件 | 親をその次の更新で撃破 |
|---|---:|---|---|
| s_ari | 104・1体 | 0体 | 105に親と子が同時死亡 |
| b_fort | 112・土嚢1体 | 0体 | 113に親と子が同時死亡 |
| sp_yuh1 | 119・1体 | 0体 | 120に親と子が同時死亡 |
| s_musi | 123・4体 | 0体 | 124に親と4体が同時死亡 |

表の「同じ更新」は**親を倒す射撃を入れなかった別走行の出現更新と同じ番号**を指す。同じ走行で誕生と死亡の両方が記録された意味ではない。出現予定より1更新以上前に親が撃破された対照も出現0、予定後に撃破した場合は実在の子が同じ撃破更新に消えた。元の配布では表の選ばれた子はいずれもelement_lost=off。原作の予約子の先行除外と、自然実戦の最終出現有無を同一視しない。

4配備のユニット・隊長テンプレート・突撃・死亡技から、既存グラフ内の子参照をたどった。結合キー（根、到達した召喚部品、候補型）の重複除去後、原作のoffに対応するEX候補は502組、400根、375型。このうち86型に実装済みグラフ上の孫候補があった。静的な候補数で、発動数ではない。候補375型のEX定義にelement_lost欄はなかった。死亡起点に該当しないという読みは、この比較版で参照を解決できるグラフに限定する。

実例は a006→self_a006→inyume。中間体は原作offで、EXでは中間Lv20が108、本人の次の明示召喚で孫Lv20が224に出た。無撃破では両方生存。祖父を単独で倒した対照では233に祖父・中間・孫が同時に死亡した。原作の同じ全戦闘での孫の生存は未確認。JOCARには元の変身体定義があるものの、このEX比較の通常配備では変身と復帰の技・復帰体は見当たらないため、同一例として扱わない。

**現用4モードにおける明示値・省略・死亡経路の切り分け**：EXの4ステージ定義で所属個体に割り当たる召喚グラフの入口から連鎖をたどり、原作 v0.67 で解決した個体の有効値を照合。重複しない（グラフ・枝・個体種）の数は、既報の off が502（375種）、明示 on が3（2種）、省略が296（149種）。on は ymnyhanrei の1枝と mimimot_wood の2枝。死亡技を入口にするSSRHMの再生9枝は全て省略。通常召喚時の属性とは別に、off 集合の91種は自身の死亡で参照する実名 break を持つ。break の存在は発動確認ではなく、死亡時の演出・ダメージ・再召喚を、この親子関係だけの変更に混ぜない。

原作の有効値を与えた通常/簡易の局所実命令では、活性後の明示 on 2種と省略2種は除去コールへ、off 2種はその手前で分岐（計12条件、定義照会と除去末端を置換）。EXの縮小通常BattleViewの明示発動対照では、原作 on の ymnyhanrei は出生118、原作省略の a28a_s は出生80。親を残せば両者180まで生存、親だけを135直前に隔離撃破すると両者が同更新に消えた。調べた配備の個体定義には element_lost がなく、隔離で文字列 on / off を個体定義へ加えても除去は同じ。文字列搬送だけで原作と同等になるとは扱わない。原作の全戦闘、EX自然AI、予約中の除去、各個体の死亡技実発火はこの追加比較の対象外。


### 15.5 Vahren701の対応箇所

両版で同じ機械語アドレスを使わない。V701の設定読込0x44C069–8Bはbtl_unitmax（文字列0x6299F4、既定500）を0x65C02Cに書く。直接参照はこの書込と次の4比較。

| 種類 | ver0.67 | V701 |
|---|---|---|
| 簡易の直接発動 | 0x547530 | 0x50921B |
| 通常の連鎖召喚 | 0x54DF21 | 0x5107F5 |
| 簡易の連鎖召喚 | 0x5533EC | 0x5160A4 |
| 通常の直接発動 | 0x57F1ED | 0x53702A |

V701も全4箇所でJG、管理者はUnit+1C0から+24を参照。構築側の0x50637B、0x51DA61、0x51E16B、0x527DFCではUnit+89=0の枝で+24を増加、非0なら別一覧。0x50658E、0x52C320に除去側の減分。個体上限初期化0x529658–6A7は+158にsummon_maxを入れ、0ならunit_summon_min（既定1）、負なら0へ。0x52B360–374のstatus加算は同じ+158への整数加算。これは二つの提供PEの局所対応であり、それ以外の版・全体動作は未検証。

### 15.6 配布候補のDAT集計と合成比較

添付ver0.67 ZIP内の.datをCP932（不正列置換）で読み、ブロックコメントを除いて行頭代入を字句抽出した。複雑な構文、継承、重複ID、読込順、コメント形式の全対応、実際のevent有効化条件は未確認。件数は有効兵種数ではない。

| 属性 | 直接代入の集計 |
|---|---|
| unit_summon_min | 1行、0 |
| btl_unitmax | contextに810、event側に2000×4、3000×3、6000×1、9999×2 |
| summon_max | 680行、うち0が512行、2525が2行、@が3行 |
| element_lost | 593行、offが591行、onが2行 |
| unit_summon_level | contextに25 |

上記event指定の全有効化条件は別研究。500はエンジン既定であり作品の固定上限ではない。Vahren701同梱DATの同じ抽出では上記キーの明示代入を検出しなかった。構文未網羅であるため未指定の全ケースを保証しない。

検算：原本objdumpのアドレス・命令種別・オペランド／分岐をver0.67で32、V701で18、計50箇所直接照合。合成境界比較では、管理数を自陣営の対象カウンタと仮定し、設定上限0/1/500/810/2000/9999、自陣営・相手陣営の各15個の数値（0,1,12,24,249,499,500,501,809,810,811,1000,2000,9999,10000）を組合せた1,350条件で、「自陣営数<=設定上限」と「両陣営合計<500」の相違617条件（後者が過剰拒否580、過剰許可37）。個体初期値8通りとcontext既定4通りの32条件では、原作式（0なら既定、負なら0）と固定既定12・最大1000のモデルが11条件で相違。これらは発動入口の算術比較であり、実機での不具合件数や生成人数ではない。記録・表示・親子関係・管理数・予約・発動前ゲートを別々に実測することが残件。原本指紋・素材・非公開情報は掲載しない。

## 16. 召喚時のパッシブ初期化と隊長参照の寿命（2026-12-15、STATIC/FILE）

対象は提供版ver0.67 PE32。V701も下記の限定箇所で再照合した。元EXEのobjdump Intel逆アセンブル、直接CALL/JMP参照、DATを確認した。既報§14–15の召喚部隊選択、戦闘REF §22.1の部隊中心、§56のstatus型別処理は再発見として数えず、相互の初期化順・参照先・適用範囲を追加する。実機での隊長死亡・召喚試験は未実施。

### 16.1 部隊の現在の代表とパッシブ用の隊長定義は別

| ver0.67の処理 | 静的に確認した内容 |
|---|---|
| 通常Unit構築 0x56FEAF–0x56FEE9 | 自分のUnitDefを+0x1C8、部隊を+0x1D0に設定。+0x1CCを0に初期化。部隊があれば部隊ベクタ+0xC/+0x10を比較し、空または先頭ポインタがnullなら自分の定義、その他は先頭個体の+0x1C8を+0x1CCに設定する。生存判定を行わない。 |
| SimpleUnit構築 0x54436E–0x5443AE | 同じ選択を行う。 |
| 部隊代表検索 0x568630–0x568683 | 引数個体がなければ先頭から、有ればその個体の次から走査し、+0x1867Cの除去フラグがない個体を返す。BL非0なら+0x1867Eの退却も除外する。+0x1CCを書き換えない。 |
| 部隊加入 0x568710 | 0x5687F9でベクタへの挿入、0x568802で所属+0x1D0の代入、0x56880Aで0x569280（部隊集約）を呼ぶ。確認した直接呼出しに能力初期化はない。 |
| 部隊からの除去 0x568F30–0x568FA4 | +0x1Dが非0の場合のメンバー除去・末尾縮小（0x568F90/98）、0x568F9Cで0x569280。+0x1CCの更新・能力初期化呼出しは見当たらない。 |

構築時の+0x1CCは「現在の生存隊長」ではなく、その時点で選んだ隊長側UnitDef参照である。既存個体の移動・隊列の代表が交代しても、それだけで新しい隊長のstatusへ切り替わることを示す証拠はない。既存個体のパッシブ補正を戦闘中ずっと保持するモデルは、現在の静的証拠と整合する。戦闘中に全く変更できないという全経路の証明ではない。

### 16.2 能力初期化の直接参照の限定監査

.textのデコード済み命令から直接CALL/JMP先を検索した。
- 0x573BD0（基礎能力コピー・status・上限・異常ゲージ初期化）への直接CALLは3箇所：0x55A455、0x55AF18（壁の構築系）、0x573AE7（共通初期化）。
- 共通初期化0x571B70への直接CALLは2箇所：0x544419（SimpleUnit構築）、0x570226（通常Unit構築）。
- 0x575A60の通常個体除去、上記の加入・除去・代表検索に0x573BD0/0x571B70への直接CALLはない。レベルアップや別命令などの間接経路をすべて否定する結果ではない。
- 0x573C12で部隊+0x1D0を検査し、基礎能力をコピーした後0x573CB5でnullなら0x57470Eへ分岐。0x573CBB/0x573CC2で+0x1CCがnullの場合も同じ分岐。したがって部隊なしは隊長からの補正だけでなく**個人型type1を含むstatus処理全体**を飛ばす。この後のheal_max、上下限、7状態ゲージ初期化は別であり、部隊なしで初期値が欠けるわけではない。

### 16.3 召喚の所属による初期化差

通常召喚0x54E7B0の既報の所属選択（§14.5）を初期化と結合した。0x54F06Dで部隊ポインタを渡し0x54F07Aで0x56F880を呼ぶ。構築内部0x570226→0x571B70→0x573AE7→0x573BD0で能力初期化が行われ、その後に0x54F096→0x568710で部隊への加入を行う。

| 召喚時の条件 | 構築時の隊長参照とstatus |
|---|---|
| mode0（部隊なし） | +0x1CC=0、status全体をスキップ |
| mode1（親の部隊） | 親自身ではなく部隊ベクタ先頭のUnitDefを取得（空・null時は自身）。先頭の生存を検査しない |
| mode2/3の連射序数0 | 0x54EF9D以降の新規部隊が空なら自身のUnitDef |
| mode2/3の後続 | 0x54F004–0x54F028で親の子リスト末尾から部隊を取得。部隊があればその時点の先頭UnitDef、空・nullなら自身。参照失敗時の部隊なしも区別する |

親部隊がないときmode0に戻す分岐0x54ED55–0x54ED65も確認。パッシブのtype選別は戦闘REF §56.3と同一の初期化に入る。type2の自己適用にはUnitDef側の隊長/放浪条件があり、新しく作られた部隊の最初の戦闘個体であることだけでは十分と断定できない。アシストの段階はUnitDefの配下名ベクタを使用するため、その場の全生存召喚子を数えて補正する実装とは分ける。

簡易戦闘では直接召喚0x547906/0x54790A、飛び道具由来0x553698/0x55369Cともに部隊引数ECX=0で0x544290を呼ぶ（0x5442C1でEDIに保持、0x544380で+0x1D0に代入）。これらの構築時は個人型を含めstatusをスキップする。通常戦闘の所属付き召喚と同じパッシブを適用しない。簡易側の部隊なしという既報を具体的な能力差へ接続した結果である。

### 16.4 戦闘中の技能一覧編集とパッシブ再初期化を分離

通常の構築では0x57396C/0x57396Fがfunc=6を判定しアクティブ技能挿入経路を飛ばす。既報AI REFのイベント技能編集に対し、0x4AB946→0x574D70（技能追加）、0x4ABF81→0x574E30（技能除去）の2関数を再確認した。0x574D70は先頭/末尾へのアクティブ技能ポインタの挿入等、0x574E30はアクティブ技能ベクタから最初の一致を除去し、リストの一致ノードを除去して集合を整理する。どちらにもfunc=6の補正計算や0x573BD0の直接呼出しは見当たらない。技能の動的編集を即時の耐性・能力再計算と同一視しない。イベント側の定義更新と戦闘終了後の再出撃は別。イベントでfunc=statusそのものを追加・削除した実機結果は未確認。

### 16.5 V701限定照合

V701ではver0.67と構造体オフセットが異なる。0x526BBD–0x526C0Aと0x5061E9–0x50621Dで自己定義+0x1B4、所属+0x1BC、隊長定義+0x1B8を設定し、空/先頭nullなら自己定義、その他なら先頭Unitの定義を選ぶ同じ構造を確認した。0x52A9B8で部隊を検査、基礎能力のコピー後0x52AAD7で部隊なしをスキップ、0x52AADD/0x52AAE4で隊長定義nullもスキップする。ver0.67のVA・オフセットをV701に流用しない。V701の召喚全経路、除去、イベント技能変更の同等性までは未確認。

### 16.6 DAT側の該当候補（限定的な静的集計）

ver0.67添付ZIP内の595個の.dat拡張子のメンバーをCP932として読み、コメントを除去、平坦なskill/unit/class宣言を抽出し、曖昧な同名・未解決親を除いた単一親のフィールド上書きで解決した。16,610個のskill名のうち16,551個が解決でき、func=statusは752個、func=summonは1,506個（yorozuの部隊キーなし676、troop627、troop3が203、troop2が0）。add/add2のカンマ区切りの明示候補は1,469種類で、unit/classの片方だけが解決できたのは1,467種類。対象自身のskill欄と完全一致する名前のうち、func=statusを含む対象は788種類、type=1を含む対象は786種類。type1候補の内訳は部隊キーなしの技能から参照477種類、troopから547種類、troop3から33種類（重複あり、合計不可）。

この集計はskillset展開・レベル条件・classからunitへの全継承・条件付きロード・パーサ特殊文法を再現しておらず、全候補の実際の召喚成功・実効パッシブを確定するものではない。type1も部隊なしでは省略される差を試験するための候補検索に使用する。ゲーム資産・全文DAT・バイナリは公開しない。

### 16.7 再現試験と未確定事項

1. 隊長定義の異なる2人を編成し、同一部下のHP上限/能力/耐性を戦闘開始・隊長除去直後・代表交代後に観測。隊長由来のアクティブ技能とパッシブも区別する。
2. 自身にtype1を持つ同一召喚定義を部隊キーなし/既存部隊/新規部隊/親部隊なしで生成し、初期能力・耐性を観測。新規部隊の1体目と後続も分ける。
3. 通常/簡易の同一召喚、先頭死亡済みだが部隊ベクタに残っている場合、イベント中のstatus追加・削除を試験する。戦闘終了後は状態異常を引き継がない（戦闘REF §56.8のユーザー報告と初期化確認）。通常戦闘終了と途中保存・再開は別契約。
以上の動的試験は未実施。直接参照監査と局所命令の追跡、限定DAT集計を根拠とし、間接呼出しの網羅や完全互換を保証しない。

## 17. V701 normal summon placement and activation cross-check (2026-12-15, STATIC)

This is a cross-version extension of sections 14 and 15, not a new discovery of
the ver0.67 path. The supplied ver0.67 (EVID-0283) and Vahren701 ZIP members were
read locally as PE32 and decoded with Capstone. No original data or file
fingerprints are included. The following V701 addresses were not found in the
checked main copies of this report, REF_SIMPLE_BATTLE_ENGINE.md,
REF_SKILL_POST_ACTION.md or the reference index.

| Event | ver0.67 (previously documented) | V701 (direct instruction check) |
|---|---|---|
| Projectile-origin summon, rush=0 | 0x54DF33-4B | 0x510807-1D: projectile rectangle x midpoint and y bottom, call 0x511030 |
| Construct child | 0x54F07A | 0x511926 -> 0x5266B0 |
| Join selected troop if present | 0x54F096 | 0x51193D-44 -> 0x523AD0 |
| Find placement | 0x54F0E1 | 0x51196A -> 0x4D3BA0, then 0x51199F -> 0x4C0960 |
| No placement, center key absent | 0x54F164-185 | 0x5119AC-0x511A54: lookup of center (string VA 0x631414), absent -> child virtual +0x58, skip reservation and link |
| No placement, center key present | 0x54F18A-218 | 0x511A59-0x511AE1: center of map rectangle at battle context +0x1EEDE8, call 0x4D3BA0 again and use returned pair |
| Reserve child | 0x54F239 | 0x511AFB: virtual +0x54 with mode=1, coordinates, parent direction value |
| Parent-child registration | 0x54F245 | 0x511B17 -> 0x4348F0 with parent vector at +0x168 (child pointer) |
| Arrival changes phase from -1 to 0 | 0x54F5FB | 0x511F3B-5B: compare x midpoint and y bottom with destination, write phase +0x8C=0 |
| Activate child | 0x54F66D-688 | 0x511FC5-DD: if phase equals Skill+0x268, virtual +0x54 with mode=2 |
| Finish threshold | 0x54F68A-6A6 | 0x511FE9-0x512006: phase >= Skill+0x268 + Skill+0x390 * Skill+0x394 |

The V701 update entry is 0x511DD0. During phase -1 it reads the double at
Skill+0x258; the zero-speed fallback at 0x511E41 loads the double 8.0 from
0x6400B8. On phase 0, 0x511F7E-0x511FC2 changes the effect dimensions,
repositions it at the destination and resets the animation counter. The
activation comparison occurs before the finish comparison. Arrival returns
from the phase -1 branch; arrival itself is not the phase-0 update.

The order of construction, placement failure handling, reservation, registration
and later activation is therefore shared by the two inspected versions.
In V701, absence of the center key is tested as a lookup result rather than a
comparison of a parsed boolean. Do not treat center=off and key absence as
equivalent without verifying the DAT-to-yorozu parser. The center fallback calls
a position helper but does not repeat the same child-placement search locally.
This is not proof that every fallback cell is usable or that all children can
be successfully activated. Exact geometry of the helper, the treatment of
negative range/time, cleanup balance on failed placement, and behavior if the
parent dies before arrival still require further analysis and game tests.

Validation: 28 distinct address checks (12 ver0.67 and 16 V701) passed after
correcting one initial address assertion: 0x54F601 is the epilogue, not the
phase store, which is 0x54F5FB. The V701 center string and fallback double
were separately read. This is a static comparison; no game run or visual
comparison was performed. The original binaries were read in place, not
copied into the research checkout.

## 18. 召喚予約の生存・消滅と撃破の区別・召喚定義の再利用（2026-12-15、STATIC/FILE/MODEL）

対象は提供版ver0.67のPE32、V701は明記箇所だけ比較。objdump Intel形式の局所命令、PE vtable、全.textの直接CALL検索と配布DATの限定抽出を使用した。§9–11の過去実測、§14–17の生成・上限・初期化を前提とし、既報の式やelement_lostの存在を再発見に数えない。原作実機とEX実機の今回の比較は未実施。

### 18.1 親の除去前に予約した子は、除去ループと活性化で別扱い

通常の予約0x54F239（mode=1）は子+0x1867Cを1にし（0x57507D）、0x54F245で親子登録。§14.1の未確定だった親死亡との接続について、親の除去0x575A99–B3と子ループ0x575AE2–E9を確認すると、予約中の子はelement_lost取得より先に除外される。親が既に除去済みなら入口で戻るので同じ除去の再実行による子の再走査もない。

0x54F490–71Fの局所更新は保存Skill・子・座標・phaseを用い、親ポインタ+0x7Cの生存を検査しない。0x54F675–688の子mode=2呼出しを受ける通常Unitの0x574F7C–FC7は親の生存や旧HPを比較せず、登録と+0x1867C=0を実行する。所属管理数をこの箇所で再増加させない。従って**予約が成立した子の活性化前に親が除去されても、これらの局所ゲートだけでは活性化を取り消さない**。親死亡後にすべての予約が出現するとまでは断定しない。戦闘終了・効果自体の消去・別ゲートにより更新されない場合が残る。

V701でも除去ループ0x52C240は子+0x18640を検査し、0x511DD0–2020の召喚演出更新は親+0x7Cを直接参照せず、0x511FCD–DDで子mode=2を呼ぶ。版間で構造体オフセットを流用しない。

### 18.2 単なる除去をダメージ撃破と同一視しない（§11の表現を限定）

| 経路 | ver0.67の局所順序 |
|---|---|
| 通常Unitへの致死ダメージ | 0x578370内部の死亡側0x5787C9–8F0で条件付きbreak、0x578970で生存判定、0x5789E1で条件付きafterdeath、0x5789F0で仮想+0x58、続く0x5789F2–AF5で条件付きdead_event |
| 簡易Unitへの致死ダメージ | 0x544790内部、0x544B21（break）、0x544B4B（生存判定）、0x544BB0（afterdeath）、0x544BC5（仮想+0x58）、0x544CC2（イベント呼出し）の各条件付き経路 |
| 通常Unitの直接除去 | vtable 0x63A9E4+0x58 = 0x575A60。除去済みゲート、除去フラグとHPの変更、子の検査と0x575C10で再帰的に仮想+0x58、管理数減分、占有/座標一覧の後処理。子の非off側0x575BE1→0x4E1550はMissileFlashの効果生成であり致死ダメージ入口ではない |
| 簡易Unitの直接除去 | vtable 0x63A4BC+0x58 = 0x5445E0。0x544716で子の仮想+0x58。致死ダメージの呼出し元とは別 |

直接除去関数の局所命令は、致死ダメージ関数の前後にあるbreak/afterdeath/dead_event処理を一律に通過しない。§11の「仮想+58による除去でもbreak/dead_eventが動く」という過去観測は残すが、+58そのものが全イベントの発火を保証するという解釈は訂正する。removeTroopや改造環境からの呼出しで外側の別処理・イベントが作用するかは再試験が必要。

### 18.3 召喚先定義は初回のキー解決時に構築され、以後の召喚倍率をそのまま適用しない

同じ親の召喚用定義木（§9のR）を検索した後の3経路を追跡した。

| 入口 | 既存R発見時に飛ぶ位置 | 未発見時のレベル生成 / R登録 |
|---|---|---|
| 通常 0x54EE82 | 0x54EE8D→0x54EF8A | 0x54EEDC–0x54EF3E / 0x54EF69 |
| 簡易・直接 0x5477F4 | 0x5477FD→0x5478D6 | 0x547833–897 / 0x5478BA |
| 簡易・弾 0x55352D | 0x553538→0x55362D | 0x553580–5E4 / 0x55360C |

未発見時だけ技能+0x238の非ゼロ値×0.01、ゼロなら親+0x170の倍率、その倍率がゼロならcontextのunit_summon_levelを選び、親UnitDefのレベルを掛け+0.5して0x5D1B80で整数化。0x58B7F0に渡す明示レベルは0x58B8F2で定義へ格納され、0x58B97C–98Cには最低1の補正がある（途中の別レベル加算条件は維持）。R登録0x577310は0x5773E6で名前検索を再実行してポインタを返す。3経路とも既存Rへのヒット時には倍率の選択・レベル生成・登録を飛ばす。従って同一親で同じRを引く別技能や親のレベル変化でも、この局所経路からは毎回の子レベル再計算にならない。配置失敗前にも登録は既に起こり得る。すべてのキー同一性・別経路の再生成条件・配置失敗後の木の寿命は未確定。

また通常構築0x56FF0C–24と簡易0x5443DC–FAは共有UnitDefの+0x1B0/+0x1B1/+0x1B4をゼロ化する。直接除去0x575AB3はこのうち+0x1B1を1にする。定義上の印の変更は、他の同Rの戦闘個体の+0x1867Cの変更と同一ではない。実行中HP、状態異常、位置は引き続き個体別。R共有をユニット全体共有として実装しない。

### 18.4 satelliteの参照は全召喚子に設定される親IDではない

0x57317Bで追従先+0x1E594を0、既定距離を半径×2+32で初期化し、戦略UnitDefの隊長/放浪条件（0x57318B–19C）が真なら後続設定を飛ばす。satellite=onの0x5731EC–211と数値非0の0x57324F–284は通常かつ部隊ありなら部隊ベクタ先頭（空なら0）、それ以外なら自分を設定。数値枝0x573292は距離も指定値で上書きする。親子登録0x577520–529は追従先が非0の子にだけ親を代入する。従って部隊なしのsatellite設定と空部隊の最初の構築では、同じ親子リンクでも追従参照結果が異なり得る。0x57A9E0以降は追従先の非null・非自己・非除去を検査し、0x57D341以降で距離条件を評価する。親死亡を新隊長への自動追従と断定しない。追従先の全書込経路と移動の優先度は実機照合が残る。

### 18.5 上限は命令選択・候補表示にも作用する

§15の発動入口に加えて、0x577600の通常種別4選択0x5776DA–700、特殊kind8のsummon側0x5777D0–F4、0x577EE0の候補一覧0x577FB2–FC7、0x577A20の選択経路0x577C2C–41 / 0x577CEF–0x577D04に同じ符号付き子ベクタ長対+0x168比較を確認した。0x577600では召喚所持印+0x138を検査し、special==0の場合に長さ条件を課す（positive specialの回数条件は別）。0x577A20の2箇所は所属管理者仮想+0x18の結果によって比較を迂回する枝もあり、AIモード選択全体を単一上限条件へ置き換えない。上限負値は符号付き比較を維持した経路なら0体でも到達済みになる。UI候補・AI選択・発動時・予約・登録・消滅を別々にテストする。


### 18.6 経験値吸収は普通の経験値獲得と別、共有定義への吸収も区別

0x578D99–DD0のdrainは、計算差×unit_drain_mulの低32bitをqとし、対象UnitDef+0x16Cの経験値Eを符号なし比較でE>qならE-q、そうでなければ0へ更新した後、攻撃元UnitDef+0x16Cにq全量を加算する（0x578DCA）。この枝に通常経験値0x551E50の部隊・重複・レベルアップ用ゲートはない。全状態異常共通の前段判定は必要であり、常に吸収できるわけではない。加算は32bitであり上限飽和とは断定しない。

同じRを共有する2体間、または自身へのdrainで両者UnitDefが同一なら、非負かつ表現可能な値では更新後E=max(E,q)となる。例えばE=20,q=30なら30。別R間の転送や、戦略側親への転送とは違う。局所算術の合成モデルでE,q各0–128の16,641組を検算済み。これは原作実機での自己吸収や戦闘後残高の観測ではない。magsuckの対象はRuntimeのMPであり、Rの共有だけでは同じMP格納先にならない。§9–10の通常経験値のR格納・部隊なしゲート・変身中の経験値消失の既報と合わせ、経験値の自動親還元は独自拡張と原作互換を分ける。

### 18.7 変身解除のDAT連鎖と影響範囲（FILE）

配布候補F20_summon.datの既報JOKER系について、宣言リンクを追跡した。sp_jocarはnextからsp_jocar_nt1→next3のsp_jocar_dmg（自己対象attack_us=7・固定威力指定）へ進む枝と、pair_nextからeff_sp_jocar→eff_sp_jocar_nt1→nt2→nt3→sp_jocar_nt2へ至る別枝を持つ。後者の召喚先はjocar、troop3、倍率100。jocarはelement_lost=offでbreak=jocar_breakを宣言し、jocar_breakからnext3のjoker_resummon（召喚先joker_re、troop3、倍率100）へ到達する。joker_reの親定義名はjoker。これはDAT上の通常の攻撃・効果・撃破・召喚の連鎖であり、汎用の「以前の同一Runtimeへ戻す」操作ではない。§9.1の既存実機報告は再実施していない。各宣言の成立条件・有効な継承・発火順の完全な再現は未検証。

595 DATメンバー、コメント除去・平坦定義・単一親上書きによる限定抽出を使い、解決済みunit/classのbreakに明記された名前を起点に、next/next2/next3/next4/pair_next/afterdeath/afterhit/lost_next/dead_nextの名前リンクを最大12段たどった。召喚funcへ到達するbreak名43、該当unit/class定義の組255、到達した召喚技能名45。リンク存在のみを数え、変身解除数や実際の撃破時発動数にはしない。skillset展開、unitとclassの全合成、条件・イベント・特殊文法・全リンク種別は未解決。死亡と除去を混同する影響の候補選びに使う。

### 18.8 検証残件

受入試験候補：親死亡時点を注文前/予約後/到達前/活性化後に分け、element_lost、戦闘終結、再帰除去、breakとdead_eventを比較。同じ親・同じ召喚先を倍率50/100/200、親Lv変更、配置失敗を挟んで召喚し、RのLv/EXP/印とRuntimeのHP/状態異常を別々に記録。satelliteのon/数値/空部隊、通常/簡易、上限負値/同値/特殊技、同じRへのdrain・別R・部隊なしも比較する。状態異常は戦闘終了後に持ち越さない既定仕様を維持する。今回の実機・EX実装変更・Goldenなし。元ゲーム資産・全逆アセンブル・原本指紋は掲載しない。



## 19. Placement search: two queue branches and directional priority (2026-12-15, STATIC/MODEL)

Scope: ver0.67 original executable from the supplied Ghidra/Original research archive. This extends the shared-queue symbol 0x4E70E0 and sections 14, 17, 18; the queue operations themselves were previously recorded. V701's corresponding placement call is documented in section 17, but its helper body was not independently read in this pass.

- At 0x4E712B-13A the helper selects one of two branches using context byte +0x3C. The field's semantic name is not established. In the nonzero branch, 0x4E7140-153 divides both input coordinates by 32 with signed truncation, then 0x4E7156-172 rejects out-of-bounds tile indices using +0x40/+0x44. The start tile is enqueued before the loop.
- At 0x4E71E4-216 the queue head is read and consumed; 0x4E721A-223 tests a dword in the grid referenced by +0x48 and takes the success branch on zero. The precise meaning of that grid entry is still VERIFY. It is not a demonstrated all-purpose unit collision test.
- The eight ordered neighbor offsets are (0,-1), (-1,-1), (-1,0), (-1,1), (0,1), (1,1), (1,0), (1,-1) (table VA 0x62DD20). The order deltas at 0x62DD68 are 0,-1,+1,-2,+2,-3,+3,+4; 0x4E7232-252 selects (input direction + delta + 8) modulo 8 for ordinary direction 0..7. The normal summon caller supplies a direction masked by 7 at 0x54F0D3. The neighbor bounds check and visited-key check precede enqueue (0x4E725D-2BA). Grid value zero is tested when a node is popped, not as a condition for enqueue in this branch.
- The queue repeats until empty (0x4E72DF-2E3) or success. Success converts tile indices to 32*i+16 at 0x4E735E-367 and returns a coordinate-pair pointer; exhaustion and initial bounds failure return null at 0x4E7332. No fixed three-ring limit appears in this branch. This is not evidence for searching outside the map.
- With context +0x3C zero, 0x4E73CD-3EA instead performs coordinate conversion and requires 0x4E34E0 to return exactly 1 before starting. The popped coordinate pair is tested by 0x4E5040 (argument 5); result <=4 succeeds (0x4E7572-57A). When it fails, 0x4E75B5-5D2 takes the same direction table, multiplies offsets by 16, then uses conversion and the exact-1 predicate again (0x4E75E3-600). The visited-pair check and insertion are at 0x4E760E-67C; queue exhaustion is checked at 0x4E769B-6A6. On success, this branch returns the popped pixel pair without the other branch's tile-center conversion (0x4E76BE-6C4). The meaning of predicate 1, score 4, the bounds enforced in helpers and the full effective search region are not established. Do not substitute a simple walkable/occupied predicate for these without tracing the helpers.

Compatibility test targets: original placement callers include normal projectile-origin 0x54F0E1, direct simple 0x547932 and simple projectile-origin 0x5536C4 (existing call index). A synthetic model of the nonzero branch, with a 9x9 grid and the only zero four tiles north of the start, reaches that zero; a three-ring search cannot. A 5x5 model with north and northwest equally eligible selects north for direction 0; row-major ring order selects northwest. Additional cases: direction 4 prefers south, all nonzero returns null, zero at start succeeds. These are five synthetic assertions, not native game executions.

Validation: objdump Intel instructions independently checked at 28 addresses and both tables read via PE section mapping. Five grid-model assertions passed. The archive executable remained outside the public checkout. No runtime or V701 helper recheck performed. Remaining: trace both predicates, identify context +0x3C, compare V701 helper body, compare all callers and the occupancy map producers, map edge/negative coordinates, placement failure/counter balance, and dynamic tests including reservation interactions. See the skill coverage ledger for the broader queue; this does not close the summon or whole-game research.

## 20. V701 placement queue and boundary predicate (2026-12-15, STATIC/MODEL)

This extends sections 17 and 19 with direct PE32 instruction checks on the supplied V701 and ver0.67, not a new claim that the original uses a queue. VAs are version-specific: V701 0x4C0960 is the placement function, whereas the same numeric VA in ver0.67 is the unrelated sound loader. V701 normal summon calls the placement function at 0x51199F, after the direction is masked by 7 at 0x51198E.

| Operation | ver0.67 (section 19) | V701 (new direct check) |
|---|---|---|
| Select search | 0x4E712B, context +0x3C | 0x4C09A3-B0, context +0x34; zero selects 0x4C0D7A |
| Divide x/y by 32, signed truncation | 0x4E7140-153 | 0x4C09B6-CA; bounds at 0x4C09CD-EB use +0x38/+0x3C |
| Check popped tile | 0x4E721A-223, grid +0x48 | 0x4C0B52-5F, grid +0x40, zero succeeds |
| Direction ordering and visited lookup | 0x4E7232-2BA | 0x4C0B65-BBA, 0x4C0BD4-DB; tables 0x62E910 and 0x62E960 identical to ver0.67 tables |
| Queue exhaustion and success | 0x4E72DF-2E3, 0x4E735E-367 | 0x4C0C8D-91, 0x4C0D25-3C returns tile center 32*i+16 |
| Pixel branch initial bounds | 0x4E73CD-3EA | 0x4C0D7A-93 calls 0x4B8540 with margin 0 |
| Pixel branch score | 0x4E7572-57A | 0x4C0E51-60 calls 0x4BEC10 with argument 5, accepts <=4 |
| Pixel branch neighbors and success | 0x4E75B5-600, 0x4E76BE-6C4 | 0x4C0E87-B6 uses 16px offsets and same bounds helper; 0x4C0F3F-44 repeats while nonempty; 0x4C0F8B-9E returns raw pixel pair |

### Boundary contract and remaining ambiguities

The pixel-branch predicate is not a generic occupied-cell test. In ver0.67 the coordinate conversion 0x4C1690 precedes 0x4E34E0, whose IAT call at 0x4E34EF resolves to USER32 PtInRect; the rectangle is map +0xB4 (0x4E73DC). V701 0x4B8540 calls conversion 0x4B8330 at 0x4B8564, uses map +0xB4 and calls USER32 PtInRect at 0x4B857F, comparing the result with 1 at 0x4B8585. Both V701 placement calls pass margin 0. The helper can inflate the rectangle for nonzero margins, but that branch is not taken in these placement calls. The boundary is applied to the converted point; do not replace it with an assumed raw pixel rectangle. The separate score function still needs full tracing.

The nonzero branch uses signed truncation toward zero, not floor: for the raw coordinate passed to the helper, -31 through -1 map to tile 0 while -32 maps to -1 and is rejected. This is a helper-local boundary, not proof that the normal summon caller can supply those values after earlier position correction. In both versions the pixel branch's visited ordering packs the low 16 bits of x and shifted y (ver0.67 0x4E7628-3F, V701 0x4C0EC9-DF). This is a key representation, not an observed gameplay collision; effective coordinate ranges and alias reachability are unverified.

The same absence of a fixed three-ring cutoff is now verified in the V701 tile branch. Synthetic tests derived from the directly read direction tables passed for negative coordinate boundaries (-31/-32), upper bound, four-tile displacement, north/south tie order, and queue exhaustion. This does not assert game execution or map coordinate-unit equality with EX. Remaining: selector writers, occupancy-grid producers, full 0x4E5040/0x4BEC10 score semantics, failure/counter balance and original runtime, including ordinary/simple and caller-specific boundaries. See section 18 for reservation lifetime and the skill coverage ledger for the wider queue.

Validation: 35 V701 and 7 ver0.67 direct instruction assertions, two PE import-name checks, two cross-version direction-table comparisons and seven synthetic assertions passed. No original assets, file fingerprints, or copied disassembly are published.

## 21. Pixel placement score: tolerated penetration and threshold-limited scan (2026-12-15, STATIC/MODEL)

Extends §§19–20 with direct instruction reads on both supplied PE32 versions. The score helper is not a Boolean collision predicate, nor is its threshold a unit count. The tile and pixel branches have different return contracts.

| Operation | ver0.67 | V701 |
|---|---|---|
| Tile selector, return 1 iff in-bounds grid dword is zero, otherwise 0 | 0x4E504A–50A1 | 0x4BEC24–98 |
| Initial pixel score from candidate rectangle versus map bounds; exit if score >= supplied threshold | 0x4E5141–50 (helper 0x4C1920) | 0x4BED9E–0x4BEEBD |
| Skip unit candidate if it is the query object itself or global/context exclusion byte is set | 0x4E5213–2C | 0x4BEF93–AA |
| Conditional effective radius substitution (8), not universal | 0x4E5292–A3, 0x4E52AF–ED | 0x4BF01A–28, 0x4BF034–85 |
| Non-unit candidate branch (entry byte +0x65 zero): center +0x114/+0x118, extent +0x11C plus query extent | 0x4E52F4–5306 | 0x4BF11E–134 |
| Euclidean distance and rounded subtraction; keep larger score | 0x4E5314–333 (distance 0x44D8F0) | 0x4BF09A–B2 (distance 0x441E30) |
| Early return at score >= threshold | 0x4E5337–3B | 0x4BF0B5–B8 |
| Placement caller passes 5 and accepts <=4 | 0x4E7572–57A | 0x4C0E51–60 |

For ordinary non-overflowing positive geometry, each scanned candidate contributes effective combined extent minus trunc(sqrt(dx²+dy²)+0.5). The distance helpers square and sum integer coordinate differences; the sqrt and 0.5 constants are directly checked in both versions. The pixel branch starts with the map-edge score, then retains the larger score, not a sum of overlaps. It stops once the supplied threshold is reached; the returned number need not be the global maximum. The tile branch does not use this numeric contract. The initial edge score evaluates the converted rectangle against map +0xB4..+0xC0; this is additional to the point bounds check in §20.

Thus at a pixel-placement call with threshold 5, an eligible candidate of combined effective extent 32 and center distance 28 has contribution 4 and is not rejected by this test alone; distance 27 gives 5 and rejects. Two candidates each contributing 2 do not sum to 4. These are synthetic local arithmetic examples, not game observations or an assertion that all overlapping units are legal. Unit candidate extents depend on flags, same-owner comparisons and different query/candidate fields; the alternate object type and map-edge contributions must be retained. The exact semantic names of these fields, spatial bucket membership, effective extent selection in every branch, overflow boundaries, and reservation/counter effects still require tracing. V701 has additional conditional instructions, so identical full behavior is not established.

Validation: 23 direct instruction assertions per version, both 0.5 constants, ten synthetic score assertions (edge 4/5, tangency, penetration 4/5, separated objects, max versus sum, early exit and 3-4-5 distance). No original executable run, EX runtime test or copied original data. Remaining summon coverage: selector writers, occupancy producers and spatial membership, complete effective radius conditions, placement failure/counter balance, caller-specific and runtime checks; §§15–20 retain the existing upper-limit, chain, reservation, simple-battle and queue evidence.


## 22. Failed normal summon: counter rollback before parent registration (2026-12-15, STATIC/MODEL)

Sections 14–15 and 17 already identify the failed placement branch and separately identify manager increment/decrement. This pass connects them through the actual constructor-installed virtual table in each supplied PE. Scope is the ordinary counted child (constructor flag zero), initially not removed, with no children of its own, after the summon entry gate has been passed.

| Operation | ver0.67 | V701 |
|---|---|---|
| Construct child and install vtable | 0x54F07A -> 0x56F880; 0x56F8DD installs 0x63A9E4 | 0x511926 -> 0x5266B0; 0x526732 installs 0x63F414 |
| Initialize removed flag to zero | 0x5707E7 | 0x527ACE |
| Counted construction (flag zero) | 0x570A90–AB1, Unit+0x8D, manager Unit+0x1D4, increment +0x24 | 0x527DD8–527DFF, Unit+0x89, manager Unit+0x1C0, increment +0x24 |
| Placement returns null; missing center-key branch | 0x54F0E1–EA, 0x54F162–16D | 0x51199F–AE, 0x511A45–51 |
| Actual vtable slot +0x58 | 0x575A60 | 0x52C1D0 |
| Removal checks/sets flag, skips already removed | 0x575A99–AC | 0x52C1DF–F4 |
| Decrement same manager field | 0x575C34–3A | 0x52C319–20 |
| Failed branch skips reservation and parent append | 0x54F177/185 bypass 0x54F239/245 | 0x511A54 bypasses 0x511AFB/0x511B17 |

Thus this ordinary failed attempt temporarily contributes +1 at construction, then -1 through removal and does not append to the parent's child vector. Do not charge the failed attempt against the parent's cumulative registered-child limit, nor equate manager count with the parent vector. If the center key exists, the fallback branch instead continues toward mode-1 placement and registration; the key's presence is not a proof of eventual successful gameplay. A constructor with the nonzero flag takes an alternate list and does not increment this counter; the removal branch's wider invariants, all modes and exceptional exits need separate checks. The failed branch is a removal call, not a proof that memory or the cached summon definition is immediately freed, nor a proof about dead_event/break execution.

Validation: 21 ver0.67 and 18 V701 direct instruction assertions plus both vtable slot reads; 36 synthetic local path assertions varying starting count, parent registrations and search/key conditions (not actual cast eligibility, game execution or a measurement of transient state). Remaining: simple battle failure branches, special/noncounted child balance, all flag producers, reservation-time death and runtime observation, selector writers, occupancy producers and full effective radius conditions. Sections 15–21 retain upper-limit, chain and placement findings. No game or EX runtime test and no original assets or fingerprints included.

## 23. Failed simple-battle summon: rollback and direct-action postprocessing (2026-12-15, STATIC/MODEL)

This extends section 22 to the two separate simple-battle entrances, using direct instruction reads from both supplied PE32 versions. Section 18 and REF_SIMPLE_BATTLE_ENGINE sections 16, 19 and 33 already identify these entrances and repeat/registration differences; the new result is the actual failure-to-removal/counter connection and the direct-action completion branch. Scope: ordinary counted child, initially not removed, with no children of its own, after entry eligibility has passed.

| Operation | ver0.67 | V701 |
|---|---|---|
| Direct / projectile-origin construction | 0x54790A / 0x55369C -> 0x544290 | 0x50968B / 0x516378 -> 0x5060E0 |
| Installed simple Unit vtable, zero count-exclusion byte | 0x5442DE -> 0x63A4BC; 0x5442E4 | 0x506134 -> 0x63ED44; 0x50613D |
| Counted construction, manager +0x24 increment | 0x544520-533, manager Unit+0x1D4 | 0x50635D-37E, manager Unit+0x1C0 |
| Direct placement / null and missing center key | 0x547932, 0x54798F -> 0x547ABD | 0x5096AF, 0x509759 -> 0x50983B |
| Projectile placement / null and missing center key | 0x5536C4, 0x553744 -> 0x55396F | 0x51639C, 0x51643E -> 0x51655A |
| Virtual removal calls (direct / projectile) | 0x547AC4 / 0x553976 | 0x50983F / 0x51655E |
| Actual virtual table +0x58, remove-once gate and manager decrement | 0x5445E0, 0x544614-627, 0x544738 | 0x506470, 0x50647E-493, 0x50658E |
| Success-only parent append (direct / projectile) | 0x5479F0 / 0x5537BF | 0x5097B1 / 0x5164C7-CD |

Both simple entrances temporarily increment manager count for an ordinary counted child before placement. If placement returns null and the center key is absent, the actual virtual removal decrements the same manager count and the current child is not appended to its parent. Earlier successful repeats are not undone by these local failure paths. The center key is directly confirmed in each entrance (ver0.67 0x62A248 / 0x629F10; V701 0x631368 / 0x6316F0): presence instead takes a map-center fallback toward mode-0 placement and registration, not a second placement search in the local instructions. No runtime guarantee of fallback success is implied.

The direct simple failure exits its internal repeat loop but enters action postprocessing: ver0.67 0x547AE0 -> 0x547A68, then 0x547A8C calls the experience routine and 0x547A91 returns AL=1; V701 0x50983F through 0x50988B, 0x5098BC calls its experience routine and 0x5098C1 sets AL=1. This is a successful local action return, not proof of a generated unit, a positive experience award, or successful placement. The projectile-origin failure instead exits its current internal routine at 0x5539B3 / 0x5165AE; do not equate this with cancellation of the outer projectile chain (see REF_SIMPLE_BATTLE_ENGINE section 33). Keep action return, experience-call eligibility, placement result, manager counter and parent registration separate.

Validation: 24 ver0.67 and 21 V701 instruction assertions, two actual vtable slot reads, four center-string checks, 96 synthetic local path combinations (starting manager/parent counts, previous successful repeats, search/key conditions and entrance). Model covers local count and failure exits only, not full entry eligibility, actual experience award, full loop or native execution. Remaining: original and EX runtime tests, noncounted child invariants, exceptional exits, occupancy/selector producers, effective radius conditions, reservation/other lifetime cases and broader skill coverage. No original assets, fingerprints, or copied disassembly are included.

## 24. Count-excluded static units and type-specific removal (2026-12-16, STATIC/MODEL)

Extends §§15, 22–23 by resolving the static-unit case separately from ordinary summon rollback. REF_SIMPLE_BATTLE_ENGINE and the symbol dictionary already describe the ver0.67 static types and SimpleStaticUnit disable entry; the new comparison reads their construction/count branches and both versions' actual virtual removal slots. The flag is a byte, not the entire adjacent word.

| Operation | ver0.67 | V701 |
|---|---|---|
| Normal static initialization of adjacent flags (high byte 1) | 0x55A26B writes word 0x0100 at Unit+0x8C | 0x51D448 writes word 0x0100 at Unit+0x88 |
| Simple static initialization (high byte 1) | 0x55AE35 writes word 0x0101 | 0x51E00E writes word 0x0101 |
| Normal static count/list choice | 0x55A7F0–0x55A808 | 0x51DA46–0x51DA69 |
| Simple static count/list choice | 0x55AF5B–0x55AF73 | 0x51E14D–0x51E173 |
| Normal static vtable +0x58 | 0x63A85C -> 0x55AA50 | 0x63F258 -> 0x51DBF0 |
| Simple static vtable +0x58 | 0x63A8E4 -> 0x55B030 | 0x63F1D0 -> 0x51E1D0 |

The constructor registration branches test the high byte (+0x8D / +0x89). With nonzero high byte they register in the alternate manager list (+0x58 / +0x48), bypassing the local manager+0x24 increment; zero selects the other list (+0x48 / +0x3C) and increments. For comparison the ordinary normal and simple constructor writes at 0x56FE50 / 0x5442E4 and 0x526B64 / 0x50613D initialize that high byte to zero. Do not conflate the low byte (different between normal and simple initialization) with count exclusion.

The static virtual removal bodies check and set the removed byte once (normal 0x55AA5B/69 and 0x51DC00/0D; simple 0x55B033/43 and 0x51E1D3/E3). Both versions' normal static body has two local routes to spatial removal (0x55AB25/86 and 0x51DC9A/B8); simple static calls a registry helper (0x55B04A / 0x51E1EA), then spatial removal (0x55B055 / 0x51E1F6). Across these four bounded static removal bodies there is no direct write at offset +0x24, unlike the explicit ordinary removal decrements in §§22–23. This resolves the local accounting asymmetry for the static classes: one must not apply ordinary removal blindly to an object registered in the alternate list. Indirect callees, all subsequent writers of the exclusion flag, and whether all DAT-created fixed objects or any special summoned child use these types are still VERIFY. This is not a claim that arbitrary nonzero-flag ordinary units are safe or that every static unit has identical gameplay behavior.

Compatibility acceptance targets: mix ordinary and static registered objects on the same side near the configured limit, then remove each type separately, including repeated removal and both battle modes. Record the actual type, manager count, list membership, occupied cell and parent child count independently. A local synthetic example with 500 counted objects and one count-excluded live static object still has manager count 500, not 501; it does not prove that an arbitrary DAT building is excluded or that a cast passes all other gates.

Validation: direct Capstone instruction assertions (25 ver0.67, 26 V701), eight actual virtual-slot reads and four bounded static removal-body checks passed. 144 synthetic counter-versus-live-count cases passed (starting count, ordinary/static additions and independent removals); these are local models, not native executions. No source assets, fingerprints, or copied disassembly included. Remaining: runtime type selection for all DAT-defined summons/buildings, indirect removal callees, flag writers and exceptional exits, reservation/death, spatial-grid producers and selector writers, effective radius conditions, original/EX runtime tests and the wider skill coverage ledger.


## 25. Static removal: separate local tree invalidation and identity-gated spatial erase (2026-12-16, STATIC/MODEL)

This extends §24 and the existing ver0.67 T028 spatial erase evidence in REF_BATTLE_AI_MORALE. The new evidence is a direct two-version comparison of the simple static removal callees, not a rediscovery of the ver0.67 scalar/vector distinction.

| Operation | ver0.67 | V701 |
|---|---|---|
| Simple static removal calls tree helper then spatial helper | 0x55B04A -> 0x49D9F0; 0x55B055 -> 0x4E4F60 | 0x51E1EA -> 0x492B10; 0x51E1F6 -> 0x4BEAF0 |
| Tree helper flag gate | 0x49D9F8–FF (argument object +0x1EED40) | 0x492B1A–21 (receiver +0x1EEAD0) |
| Signed division by 32 and local window around tile | 0x49DA05–46 | 0x492B2E–5F |
| Matching keyed node erase, exclusive upper loop bounds | 0x49DB1A–46 | 0x492C26–A1 |
| Spatial selector byte | 0x4E4F65, context +0x3C | 0x4BEB05, context +0x34 |
| Tile grid bounds and identity-gated clear | 0x4E4F8A–BE | 0x4BEB1B–5B |
| Bucket selection and first matching pointer erase | 0x4E4FC8–0x4E5036 | 0x4BEB74–0x4BEBF1 |

In the tree helper the local candidate window is [tile-2,tile+2) on each axis, further clipped by four stored bounds; it searches packed tile keys and erases matching tree entries. This is not a four-ring placement search or an assertion that all four-by-four entries exist. The gate and calling roles differ by version; do not assume the two object layouts coincide. The spatial helper separately clears a scalar cell only if its stored pointer equals the removed object. In bucket mode it clamps negative coordinates to zero before shifting by the context shift, clamps the bucket indices to the upper bound, finds the first matching pointer, shifts the remaining entries, and reduces the vector end by one pointer; missing entries are not removed and a duplicate pointer is not necessarily fully purged in one call.

Neither of these bounded helper bodies directly writes manager+0x24. This narrows the indirect accounting question for the simple static route but does not prove the complete transitive call graph, all virtual normal-static routes, tree ownership, or destruction behavior. The tree erasure and spatial erasure are separate effects; an implementation using an alive-unit scan need not copy the original container layout, but must establish equivalent placement and target eligibility at each lifecycle boundary. Test an already-empty cell, an occupied cell belonging to another object, two objects in one bucket, and repeated removal; distinguish actual count, placement reservation, spatial membership and object lifetime.

Validation: 18 direct Capstone assertions per version and 45 synthetic first-match list-removal cases passed. Synthetic cases are not native execution, not EX execution, and do not validate the tree algorithm. Remaining: transitive callees and normal-static virtual routes, DAT type-selection, grid insertion/movement and selector writers, reservation-time death, effective radius conditions, runtime tests and the wider skill coverage ledger.

## 26. Spatial insertion and movement: scalar overwrite versus ordered bucket append (2026-12-16, STATIC/MODEL)

Extends §§20–21, 25 and the existing ver0.67 T028 movement-call evidence in REF_BATTLE_AI_MORALE. Direct reads of the two supplied PE32 versions now identify insertion and the two movement branches. These are low-level helper contracts, not cast eligibility or proof that every coordinate is reachable in play.

| Operation | ver0.67 | V701 |
|---|---|---|
| Explicit-coordinate insertion entry | 0x4E4EA0 (selector +0x3C) | 0x4BEA00 (selector +0x34) |
| Scalar: signed truncation by 32, bounds rejection before writes | 0x4E4EB0–DB | 0x4BEA17–4E |
| Scalar: replace cell pointer, then write object coordinates | 0x4E4EE3–F3 (+0x220/+0x224) | 0x4BEA5E–70 (+0x204/+0x208) |
| Bucket: clamp coordinates for index calculation and append pointer | 0x4E4EF7–4F3C (append 0x4C1290) | 0x4BEA77–C7 (append 0x4348F0) |
| Movement entry; scalar erase then insert | 0x4E4C70, calls 0x4E4C82/95 | 0x4BE770, calls 0x4BE79F/A9 |
| Bucket movement: compare both masked coordinates; equal means coordinate-only update | 0x4E4CA1–E0, mask context+0x58 | 0x4BE7C3–802, mask context+0x50 |
| Changed mask: erase first matching old pointer, then append at destination even if old entry absent | 0x4E4CE3–4D96 | 0x4BE805–8BB |
| Explicit insertion call sites (ordinary normal/simple placement paths) | 0x575062 / 0x5445CA | 0x52C0E8 / 0x506454 |

Scalar insertion does not itself check whether the destination cell is empty: it overwrites the pointer after bounds checks. Out-of-bounds insertion skips both the cell and the object-coordinate writes. The scalar movement wrapper erases first and then calls insertion, so do not assume it has a transactional rollback on invalid destination. Earlier caller validation may rule out such cases; this pass does not establish reachability. Signed division is truncation toward zero (-31 maps to cell 0, -32 to -1). Bucket insertion instead clamps each index to the available bucket range but stores the raw requested coordinates, and appends rather than replacing an existing pointer. The append fast paths (0x4C12D8–E0 and 0x434900–908) directly store a pointer and advance the end; capacity growth and failure behavior are not covered here.

Bucket movement compares old/new coordinates after applying a stored mask on both axes. When equal, it changes coordinates without removing or reinserting, preserving list order. When unequal it searches the old bucket, removes the first matching entry if found, and appends to the new bucket. This can change ordering even when the clamped bucket indices coincide; the mask comparison is not a comparison of clamped indices. Do not assume a fixed mask value or that duplicate entries occur in native gameplay. This matters for first-match target queries as well as summon reservation/placement. An equivalent implementation need not copy the container representation, but should distinguish unchanged-mask movement, changed-mask movement, missing old entries and scalar overwrite/bounds semantics in isolated tests.

Validation: 25 direct instruction assertions per version, 13 synthetic cases (signed bounds, overwrite, coordinate-only update, crossing, clamped same-bucket reappend, missing and duplicate old entries) passed. Model uses an illustrative mask of ~31 and two buckets per axis; not a determination of the original mask configuration or runtime behavior. Remaining: mask/shift and selector producers, other insertion entry and static-object type selection, caller bounds guarantees, reservation-time death, transitive effects, radius conditions, native/EX runtime and wider skill coverage. No executable, DAT, original fingerprints or copied disassembly are published.

## 27. Spatial setup: 64-pixel buckets, 32-pixel scalar cells and selector-specific dimensions (2026-12-16, STATIC/MODEL)

Extends §26's illustrative mask with the actual constructor initialization in both supplied PE32 versions. REF_SIMPLE_BATTLE_ENGINE §42.1 already identifies the ver0.67 selector writers; the new evidence is the two-version initialization of mask/shift, the V701 selector callers, and the setup dimensions/reset distinction.

| Operation | ver0.67 | V701 |
|---|---|---|
| Store bucket width 64 and mask 0xFFFFFFC0 | 0x4E4966–0x4E496E (context +0x54/+0x58) | 0x4BE49B–0x4BE4A7 (+0x4C/+0x50) |
| Derive shift by successive arithmetic right shifts until width becomes 1, store 6 | 0x4E4980–0x4E4988 (+0x5C) | 0x4BE4B7–0x4BE4C7 (+0x54) |
| Store bucket array side count from constructor argument | 0x4E4999 (+0x50) | 0x4BE4BF–0x4BE4CC (+0x48) |
| Setup stores selector; zero stores absolute map extents, nonzero divides extents by 32 | 0x4E4B30–0x4E4B98 | 0x4BE640–0x4BE6B5 |
| Selector 1 / selector 0 direct call sites | 0x41034A/4C, 0x48E1FA/FC (previously documented) | 0x568253/66, 0x481EAE/C7 |
| Setup resets bucket vector ends and clears scalar grid | 0x4E4BE3, 0x4E4C10–59 | 0x4BE6DE, 0x4BE6F2–759 |

The constructor's bucket size is 64, not the illustrative 32 in §26. For a positive allocated bucket side count N, the insertion index on each axis is min(N-1, max(0, coordinate) >> 6); movement compares raw coordinates masked with 0xFFFFFFC0 before clamping. Thus movement from 31 to 32 or 32 to 63 keeps the same mask, while 63 to 64 changes it. Negative or upper-clamped coordinates can still change the raw mask without changing the index. These are local arithmetic consequences, not a claim that those moves are legal in game. Scalar cells still use signed truncation by 32; the two spatial scales must not be conflated.

Setup stores the absolute differences of map fields +0xC4/+0xCC and +0xC8/+0xD0 in pixel units when selector is zero; for nonzero selector it divides the differences by 32. Both setup branches reset the bucket lists and the 255-by-255 scalar pointer grid; this allocation is not a unit-count or map-size limit by itself. The bucket array side count is a separate constructor input, not the width or shift. The two V701 direct call candidates were checked at their instruction boundaries, with selector 0 and 1 respectively; upper-level call conditions and possible indirect calls are not fully resolved. No proof of every subsequent writer or runtime configuration is claimed.

Validation: 23 direct instruction assertions per version and 37 synthetic arithmetic assertions (shift derivation, signed/clamped bucket indexing, 32/64 boundary comparisons, reversed map extents and selector-dependent dimensions) passed. No original runtime or EX runtime executed; the models do not validate allocation failure, grid reset side effects or all coordinate reachability. Remaining: bucket side-count producer, complete selector call contexts, DAT static-type selection, reservation-time parent death, full effective radius conditions, transitive accounting and runtime checks; wider skill coverage remains open. No original assets, fingerprints or copied disassembly included.

## 28. 場外からの召喚配置と開始点の境界判定（ver0.67、2026-12-16、STATIC・実機合成）

通常戦闘の弾を起点とする召喚では、配置探索の開始点が判定矩形の外にある場合、近くの場内まで探索して救済するとは限らない。以下は §19–20 の探索構造 +0x3C が0の経路を実測したもの。

**STATIC**　0x54F09B–0x54F0B1 は座標と末尾引数1で 0x4FACA0 を呼ぶ。0x54F0CB–0x54F0E1 はその結果と方向（下位3ビット）を 0x4E70E0 に渡す。探索構造 +0x3C が0なら、0x4E73BB–0x4E73EA は 0x4C1690 を経て地図 +0xB4 の矩形を 0x4E34E0 で調べる。戻り値が1以外なら、開始点のキュー登録前に 0x4E7332 へ分岐して null を返す。探索を開始した後の隣接候補にも 0x4E75E3–0x4E7600 で境界判定がある。配置失敗時に呼出し元が行う yorozu の center キーの判定と地図中央への代替処理は §14、§17 を参照。

**座標の条件**　0x4FACA3–0x4FACC3 と 0x4C16A4–0x4C16BC はいずれもグローバル 0x65BD9E が0、または地図 +0xE4 が非0ならそれぞれ入力のまま返す経路へ進む（0x4FAE9E、0x4C1749）。これ以外では 0x4FACA0 のキャッシュ命中時に 0x4FAD1D–0x4FAD29 で y に補正値を加える。未命中時は 0x4FAD35–0x4FAD59 で各座標を非負にした上で4の倍数に切り下げて2を加え、候補を調べる。後段の 0x4C1690 には 0x4C1700 で D3DXVec3TransformCoord を使う経路もある。生の座標だけから判定結果を決定できない。

**実機合成**　探索構造 +0x3C を0、地図 +0xE4 を1、+0xB4 の矩形を左上 (0,0)・右下 (320,320) とした。ver0.67 の 0x4FACA0（末尾引数1）で下記14点はすべて入力位置のまま返った。0x4E34E0 の判定と、場外点だけを対象にした 0x4E70E0 の結果は次の通り。

| 候補 | 0x4E34E0 | 0x4E70E0 |
| --- | --- | --- |
| (160,−6)、(160,−31)、(160,−32)、(160,−1)、(−1,160)、(−6,160)、(320,160)、(160,320) | 8点とも0 | 各点で方向0～7、全64回とも null |
| (319,319)、(160,0)、(0,0)、(0,160)、(160,319)、(160,160) | 6点とも1 | 場内の配置探索は今回未実行 |

この条件で上端から6ピクセル外れた開始点は、方向を変えても場内へ移されない。探索構造 +0x3C が非0の場合は §19 の符号付き32除算を経て負の小値が0に切り詰められる別経路。今回の試験は補正有効時、実際の地図や通常戦闘ごとの分岐選択、配置後の登録数、他バージョンを実測したものではない。

## 29. 通常配置の呼び手レベルと、個人・軍の上限を分離する実例

### 配備と比較条件

原作0.67の本人 ssrn の初期Lv25、summon_level 70、summon_max 3、および summon_max を2加算する ps_sm2 を確認した。通常直接の s_inyume と弾からの sp_ssrn→s_ncnc1_2 は異なる経路。権利召喚の発動者は別人の ncncbase2（初期Lv25）であり、sp_kenri_summon_nt1 には倍率100と重複を含む9候補・3種がある。候補9枠は生成数ではない。EX比較用の既存配備4種で各定義・候補・倍率を確認した。実配備グラフを平地の隔離通常BattleViewに載せ、本人の根一つを正規の明示発動へ通した。戦略画面からの出撃、自然AIの技能選択は含まない。

### 呼び手の入力レベル

原作の初回キャッシュミス時のレベル計算区間0x54EEDC–0x54EF34を16条件で実行し、親Lv25に対し本人70%は18、技の明示100%は25を整数化結果として得た。倍率選択を経るこの局所を、後続のキャッシュヒット・能力初期化・原作実戦と区別する。

EXの一部配備モードでは定義にclassic_level=25を持つが、隊長の配置行には leader_level がない。既存の配備と同じ省略を再現すると、通常戦闘実行時の呼び手はLv1、70%・100%の子もLv1。隔離の同じ配置行に25だけを与えると通常2技能の子がLv18、権利版の子がLv25になり、観測した生成数・時刻は変わらなかった。inyume は初期HP8000・定義攻400/防350、ncnctv は25252・252/252、権利版SSRHMは65000・500/750で、今回の比較では両レベルの値が一致。レベルの差から能力低下や戦略経由への波及を断定しない。これは召喚後の子のレベル保存や倍率0の選択とは別の入力経路である。

### 数・上限・死亡の対照

- 通常直接の召喚は同一の繰返し操作で本人補正込み5体、補正だけを除くと3体で止まった（両方の観測用MP回復同値、1800更新）。軍の設定上限を1にした別の比較では、自軍1・敵6でも1体出て、自軍2では0。これは本例の上限判定が敵軍を合算しないことを確認する対照で、他種別や原作の全カウンタの一致ではない。
- 弾起点は別集計。sp_ssrnは同じseedの1回で24体、権利召喚は1回でMidocha4・SSRHM1の計5体。候補の重複を保持するといっても、基礎体を常に出す、または9枠全部を出すという意味ではない。
- 死亡で出る攻撃が別の敵を倒す条件で、初代ncnctvは巻き込んで倒せる敵0/1/2体に対して次世代を0/1/2体生成（2体時の観測更新24・33、親Lv18なら子も18）。終端世代は低HPの敵を置いても再召喚なし。権利テレビの死亡では別の攻撃が出るが、本対照の召喚は0。これを無条件の「死亡1回につき子1体」とは扱わない。

以上は配備・局所実行・EX比較であり、原作同一戦場の全経路、成長後の能力、画面の素材や表示寸法は対象外。

#### 突撃連鎖に出る卵2種：発生・生存・個別撃破の切り分け

対象は迫真戦記 v0.67 豪華版と EX の隔離比較（配置を縮小した通常の BattleView、描画/音の実測ではない）。原作の定義では `icg_charge` の子のうち魔力40%の範囲攻撃 `icg_charge_js2` の命中後にだけ、この突撃経路から卵の抽選に入る。第1分岐は4候補中1枠が当たり、第2分岐は通常卵4枠・外れ卵1枠。個別の命中数やゲーム全体で体感する確率はこの候補数だけから断定しない。両卵は基本HP5000、移動0、有効な通常技なし、`element_lost=off`。通常卵の個別撃破は回復連鎖、外れ卵の個別撃破は固定2000指定・混乱付きの攻撃枝を含む。この定義は放置による時間孵化ではなく、自身の死亡時の `break` を指す。原作の通常/簡易の親撃破処理を局所実行し、原作と同じ `off` を与えた2種は活性済みでも子への削除コールなし（定義照会・削除末端は置換）。属性なし/ `on` の活性済み対照では削除コールあり。原作実戦の各卵の植付位置・死亡効果の実HPは未測定。

EX では実配備の軽騎兵の部隊・技能を保持し、平地で先に13マスの歩行命令、次に通常の攻撃命令。8シードすべてで通常卵が出現（更新184–465、外れ卵の自然出現は未確認）。同じ配置・命令で突撃登録を外したシード1では更新550まで無し。シード1の標的(20,18)に対する出現例は(18.5,19.5)。別の隔離試験では命中枝だけを通常の技発動口へ渡し、シード1/22で命中後に各1体。射程外で0、命中後の枝だけ外した対照は敵のHP低下が同値（296/309）でも0体。命中しても抽選で0体となる対照も観測した。出現座標は標的中心と同一ではなく、固定セル差は仮定しない。

卵を生成する2部品をそれぞれ指定位置へ発動した追加対照では、両方とも更新21、位置(21.5,19.5)、HP5000・各1体。無介入では更新180まで時間変身なし。卵だけの強制撃破では死亡通知のみで別ユニットは出現せず、周囲HPにも定義に対応する回復/固定攻撃の変化なし。親だけを強制撃破すると、両卵は現行EXで親と同じ更新に死亡。この最終試験は通常AIの自然な撃破でなく、隔離したHP変更による因果対照。比較したEX配備定義には両卵の `death_skill` / `element_lost` が無い。既存 EX #2244 の個別 `break` と #2283 の親子破棄で分けて扱い、変更は行わない。

### 連鎖召喚の出現位置と召喚元は同じ情報ではない

原作 v0.67 豪華版の通常召喚の候補点計算を局所実行（0x54E8C0–0x54E9EA、ゲーム全体の呼出しと占有探索を含まない）。起点(600,640)、参照点(650,640)、指定距離30では候補(630,640)となり、術者向きを0→180にしても同じ。参照を(600,600)にすると(600,610)、参照と起点をともにX+32で候補もX+32。同じ点を参照した場合は距離30でも起点に留まった。参照を渡さない合成対照では向きが反映され、この条件の距離0は既定96を使用。これは候補点の算術であり、特定スキルがどの参照を設定するか、占有下の最終セルが何かは未確認。

召喚体の到達判定は別入口（0x54F5CF–0x54F619）。実命令12条件の局所対照では、整数矩形の下辺中央が保存ゴール(X,Y)と完全に一致した場合のみ到達に移行し、どちらか1pxの差で未到達。奇数幅および負座標の比較も同じ。

EXでは実配備の `sp_sakenomi7_first` を縮小した平地の通常BattleViewで明示発動。固定シード42で同じ分岐が選ばれるのを確認し、立ち位置と召喚元を別に記録した。

| 条件 | 標的の発動時座標 → 出現時座標 | 出現位置 / 更新 | 召喚元 |
| --- | --- | --- | --- |
| 基準 | (20,18) → (20,18) | (22.5,16.5) / 112 | 発動した術者 |
| 発動後に術者だけ移動 | (20,18) → (20,18) | (22.5,16.5) / 112 | 同じ術者 |
| 発動後に標的だけ移動 | (20,18) → (20.45,20.32) | (19.5,16.5) / 106 | 同じ術者 |
| 標的を初めからX+3 | (23,18) → (23,18) | (25.5,16.5) / 117 | 同じ術者 |
| 技だけ除去 | (20,18) | 150更新までなし | — |

別の開始距離1マスでも、標的側の変更で出現座標が動き、術者移動だけでは不変、召喚元は元の術者、技除去では0を確認。実際の接触・子弾経路・占有が混じるため「全て標的追従」とは解釈しない。原作同技の通常画面との一致・不一致はまだ判定できない。

追試：原作の `sp_sakenomi7_first` の実7候補を通常の子発火入口（0x54DCA0）へ与え、乱数・名前解決の境界を制御して1/2/7枠を選ばせた。実命令は直後の召喚予約（0x54E7B0）へ、(a) 元の親弾の所有者、(b) 発火時の親弾の矩形下辺中央、(c) 参照点なし、を渡す。同じ弾位置で接触対象を差し替えてもこれらは変わらない。局所入力では、親弾が(600,640)→(632,610)と変われば、候補は(600,544)→(632,514)。この差96は、今回の範囲0・方向条件の候補オフセットであり、実マップ上の召喚位置ではない。陣営の上限超過で予約を呼ばない負対照も確認。`s_yn` → `s_yn_nt`（範囲−1）の同入口では、候補は発火時の親弾の位置そのまま。EX側の近距離例 `s_yn` は試した入力で発動が確認できず、差判定の対象外。

別の原作遅延発火入口（0x5501A0、上の技で利用されることは未確認）には、予約に保存した参照点を渡す実分岐がある。局所6条件で、待ち中は呼ばず、発火時は親弾の座標と所有者、対象自身の座標と対象ポインタ、または親弾に埋め込まれた構造を条件で切り替えた。保存済み参照点が同じなら非参照の対象を移動しても同じ候補だった。原作の親弾飛行から実際のマップ占有・召喚生成までの全体は未実行で、EXの標的を動かしたときの差が原作と不一致とはいえない。

### 召喚予定位置が塞がれた場合：探索順と実際の出現を分離

原作 v0.67 の探索本体（0x4E70E0、§§19–21）は、合成の地図・格納コンテナを与えてタイル分岐8条件とピクセル分岐6条件を実命令で再確認した。従来の候補順の静的読取りやモデルとは別に、方向計算と採否分岐を実行している。

- タイル分岐：開始タイル(4,4)が不適格、北と北西が適格なら、方向0で北、方向1で北西。東/南の対照にも従った。他に適格点がなく4タイル北だけ適格でも到達、全不適格の9×9では81点を検査して候補なし。FIFOおよび訪問集合のコンテナは試験側で置換し、格子の0判定・方向・範囲は原作命令。格子値と実際の地形・占有・陣営との関係は分ける。
- ピクセル分岐：開始(145,147)で供給した評価4は採用、5は不採用。北(145,131)と北西(129,131)で方向0/1による優先の切替を確認。適格点が4ステップ北(145,83)だけでも到達し、範囲内の全候補を不適格にすると候補なし。FIFO/訪問・座標変換・境界・評価値の供給を置換したため、合成評価4/5を実ゲームの同一地形や味方個体の意味とは見なさない。

EX 側は既載の実配備 `sp_sakenomi7_first` を同じ縮小BattleView・シード42で正規の明示発動。参照の出現座標(22.5,16.5)と召喚元を基準にし、通行不可セルや既存個体だけを変えた。

| 条件 | 子の出現座標・更新 |
| --- | --- |
| 出現セル(22,16)を通行不可にする | (22.5,17.5)・111 |
| 遠いセル(27,16)だけを通行不可にする | 基準の(22.5,16.5)・112 |
| 基準座標に停止した味方がいる | (22.5,19.5)・112 |
| 基準セルを通行不可かつ隣接セルを味方／敵が占有 | 両者(22.5,18.5)・111 |
| 基準座標にいた味方が発動後早めに退く | 基準の(22.5,16.5)・112 |
| 同じ味方が発動後遅く退く | 出現時に味方は元のセルを離れていたが、子は代替(22.5,18.5)・111 |
| 発動は成立し、周囲の広い範囲を通行不可にする | 観測150更新以内は子なし |

出現したものの召喚元はいずれも元の術者。別試験で既存味方を基準位置に近づける場合も、移動命令の時点により別候補が選ばれた。EXコードの候補決定は予約時と実体化時の両方にあり、この試験ではその内部更新時刻を直接記録していない。原作とEXの探索順・範囲は同じとみなさない。原作で同じ技・実マップ上のどちらの探索分岐が選ばれるか、原作の占有値の生成と最終出現は未確認であり、製品の変更を行っていない。

### 同じ召喚位置への二者予約と占有の解除

原作 v0.67 の局所実行で、タイル探索が見る格子の生成側を接続。通常 Unit の予約 mode=1 の末尾（0x57504A–0x575083）が実際の登録関数 0x4E4EA0 を呼び、タイル分岐では探索 0x4E70E0 が見るのと同じ格子 (+0x48) に予約中 Unit のポインタを書き、座標を Unit に保存した後で保留フラグを1にする。合成格子で空き(144,144)にAを予約後、Bが同一点を探すと方向0なら(144,112)、A/Bを交換し方向4なら(144,176)。Aの解除（0x4E4F60）はAのセルだけを再利用可能にし、Bの予約は保った。位置探索を経由せず同じセルへの書込みを強制した対照では新しいポインタが上書きし、旧のUnitを解除しても新しいUnitのセルは消えなかった。ここでは座標更新補助とFIFO/訪問コンテナを試験側で置換。タイル分岐の実登録・実解除・探索の値判定を接続したもので、ピクセル分岐や、実戦のUnit移動を含む全世界順序は別。

EX は実配備の `sp_sakenomi7_first` を持つ別個体2体で、縮小BattleViewの正規経路を比較。各単独の武装対照に同じ位置の非該当個体を残し、どちらを発動者にしても最初の同種の子は(22.5,16.5)。双方の武装を有効にすると発動は更新63/64、先行者の子は(22.5,16.5)・更新111、後行者の同種の子は(22.5,19.5)・更新112。召喚元はそれぞれの術者。これは同一フレームの発動例ではない。

競合だけを固定したEX隔離対照では、同じ実配備の子部品を別術者2体から同じ標的座標・同じ更新に直接発動。単独ならどちらも(22.5,16.5)・32。同時なら先に渡した側が(22.5,16.5)、後に渡した側が(22.5,19.5)、両方更新32。順番を反転すると占有する術者も反転し、敵味方に分けた場合も同じ予約座標を共有しなかった。召喚元はネイティブの値で確認した。

先の術者を出生前の更新14に除去した別対照では、先の子は生まれなかったが、次を直後の更新15に要求すると代替位置(22.5,19.5)・46。次を更新34まで待つと元の位置(22.5,16.5)・65。既に生まれた先の子が親と共に除去された後も再利用できた。これは隔離HP強制変更であり、EXの保留枠消去の正確な更新境界や原作の自然な死亡順までは外挿しない。既存EX #2243 の演出・生成時計、および #2283/#2284 の数上限とは区別し、この調査で製品変更は行っていない。

### ゴースト召喚：予約中の親喪失と活性化の境目

迫真戦記 v0.67 の実配備 `sp_ghost` は `next3` で `sp_ghost_nt1` に続く。原作の召喚体 `ghostnomi` には `element_lost=off` があり、個別死亡技 `break` は未指定。子側の範囲30・時間12を別に扱う。実名を渡した局所の連鎖選択では、通常子発火入口（0x54DCA0）が親弾の発火位置と所有者を予約（0x54E7B0）へ渡し、参照点はなし。方向0・起点(600,640)では予約候補(600,610)、発火起点(630,650)では(630,620)（候補のみ、名前解決末端は置換）。

原作局所の時系列対照は、実配備と同じ時間12を設定した合成予約体を使用した。通常mode=1の終端は実際に格子への占有ポインタを書き、保留を1にした。除去済み状態の親に対する子走査（0x575AE2以降）を通しても保留中の子は属性照会・削除分岐に入らず、占有を維持して次の召喚候補を隣へ押し出した。予約体を時刻11まで更新しても mode=2 を呼ばず、時刻12で子の通常mode=2を呼んだ。保留が0になり空間登録呼出しへ到達した時点でも、先の占有ポインタはそのまま。活性化後に親走査を再現した別対照では、明示 `off` は削除せず、属性なしは削除分岐へ進んだ。最後に子の占有解除を独立実行したときだけ元セルが再利用できた。親自身の戦闘死全体・空間登録の末端・属性照会/比較・コンテナはこの試験に含まないか置換した。合成時刻12をEXの更新番号に変換しない。

EX の正規BattleView明示発動では `sp_ghost` を持つ実配備個体の発動を更新74、召喚子弾の行を75、子 `hk_ghostnomi` の実体生成を96、座標(22.0625,18.0)で確認。親だけのHPを更新76/91/95/96の直前に除去した4対照は、発動・子弾行が観測された後でもすべて出生なし。親を97/101直前に除去した対照では子は96に生まれたが、親と同じ除去処理で消えた。実配備スキルを使ったが地形・除去・配置を独立制御しており、原作の同シナリオ・自然な死亡順の再現ではない。比較したEX配備と原作相当の親子寿命に関わるため既存EX #2283 が近い。新規の修正票や製品変更は行わない。

### 未活性予約体に当たる弾と、HPが減る条件は別

迫真戦記 v0.67 の通常 Unit コンストラクタには接触側で使う +0x65 を1にする命令（0x56FE4C）がある。通常の予約 mode=1 の末端から実際に書いたタイル占有格子を、局所の通常弾接触探索 0x4E5860 に渡す8対照を行った。予約保留（+0x1867C=1）のUnitも、接触許可(+0x65)=1・射線内なら返却された。未登録・射線外・明示の接触許可0だと返却なし。ここで実行した通常弾の後段（0x54C9C6→0x54DAE0）では、保留中の子に当たっても弾の接触済み印 +0xF8 が1になる。別の +0x66 を立てた場合は接触印だけでダメージ呼出しを省略するため、保留の印とは異なる。

接触した同個体でダメージ計算・HP書込みを局所実行すると、保留中はHP100000を保ち、保留を解除した同座標の対照は99970。+0x66の対照はHP関数を独立に明示実行した場合であり、上の通常弾分岐がその関数を呼ぶという意味ではない。地図・個体・弾の矩形を合成し、比較側で一部末端を置換。構築時の +0x65 の書込みは静的確認。原作実戦でこのタイル分岐を選ぶ条件や、敵AIが攻撃目標として選択するかは未確認。通常Unit自身の更新0x57AA11が保留中に止まることと、敵側が弾を接触させることは別の経路である。

EX比較は、実配備の `sp_ghost` を縮小した正規BattleViewで発動し、敵の比較用弾だけを明示発射した。予約演出後で実体生成前に弾を通した条件では、弾は将来の子の出現位置(22.0625,18.0)を通過し、更新93で後方術者のHP5000→4950。弾を遅く発射した対照では、更新96に出生した子が更新98で同じ固定50を受け、7500→7450、後方術者は無傷。これは予約が弾に対して遮り得るかの対照であり、自然な敵AIの目標選択や原作同ステージの実戦を比較したものではない。既存 EX #2283 の予約・活性判定と関連する資料とし、製品・配備は変更しない。

### 予約中の子に対する敵AIの目標と、距離・登録順

原作 v0.67 の通常Unit更新の実際の目標選択箇所（0x57AD7E → 0x4E53B0 → 0x57AD9A）を局所実行し、選んだ個体ポインタが敵の目標欄に書かれるところまで確認した。通常予約 mode=1 の末端から書いた占有を受けた試験であり、前節の弾の接触探索とは別の入口。ピクセル側では実登録関数が登録バケツに子のポインタを書いたことも直接照合した。

- ピクセル分岐：水平方向16pxの敵対候補は、保留=1でも活性化済みでも選択。同じ試験の距離58pxと(X30,Y45)では選択なし。未登録・接触許可なし・同陣営も選択なし。
- 同じバケツに活性敵がもう1体いる対照では、予約子が先に登録され近接条件を満たせば予約子、活性敵を先に登録すれば活性敵。予約子を先にしたまま接触許可を落とすか遠くに置くと活性敵へ。距離内候補の登録順はこの局所条件の結果で、全距離・全バケツを横断した優先規則ではない。
- タイル分岐は別対照。東隣の予約子/活性子はともに選択され、東に離れた候補は選択なし。距離判定の記述をピクセル分岐と同じ式としては扱わない。

EXは実配備 `sp_ghost` の発動を指示し、敵側には攻撃対象を命令せず、正規BattleViewのネイティブ目標表を読んだ。平地（高さ入力4）と召喚側を高さ6とした縮小マップ、敵型の距離設定を狭めた対照、観測敵を離した対照のいずれでも、子は更新96に出現し、敵は更新44から術者を選び、予約中に子を選ばない。子への切替は出生後の更新134/136。各条件で召喚技を除去すると更新170まで術者を選んだ。これはEXでの敵AI選択を確認したもので、命中や個別の再索敵周期の仕様は推定しない。

原作は合成した地図・個体と決定論の局所条件で、原作の実シナリオがどの分岐を選ぶか、同じ高さ差で実戦の攻撃選択まで進むかは未確認。既存 EX #2283 と関連するが、上限や寿命そのものと同じ論点ではない。製品は変更していない。

### 召喚陣営・位置・初期向きをいつ引き継ぐか

別の実配備例 ymny_summon は next3 に召喚枝と別演出枝を持つ。ここでは ymny_summon_nt → ymnyhanrei のみ。原作 v0.67 の局所実命令でこの枝の実名を選ばせると、予約候補入口へ親弾の所有者と発火位置を渡す。参照点なし・方向0・範囲100の対照で発火座標(600,640)→候補(600,540)、(630,650)→(630,550)。名前解決の末端は置換。地形探索を経た最終位置はこの候補点とは別。

原作の別の局所対照では、召喚体を作る実呼出し（0x54F05A–0x54F07A）と構築側の所属ポインタ書込み（0x56FEB5）を接続し、予約（0x54F21D–0x54F239・通常Unit mode=1）と活性化（同 mode=2）を実行した。4条件で、所属は構築時の親の所属、座標は予約に渡された点、向きは予約時の親から保存された。子が保留している間に、親の向き・位置・所属ポインタを試験で変更しても、活性化入口は子側の3値を書き換えなかった。所属ポインタの変更は合成対照で、原作の自然な陣営転換を確認した意味ではない。構築の割当/地形/実登録などの末端は置換した。

EXは同じ召喚枝を実配備の術者から縮小BattleViewで正規の明示発動に通した。東向きの基準では発動85、召喚子弾87、子は(20.5,19.5)に118で出生。西向き・反対側からは(23.5,19.5)に同時刻で出生して西を向いた。両方を陣営0/1で試し、召喚元IDと陣営は元の術者と一致、技なしの2対照は出生なし。

東向き基準で、子弾以降の更新88または97に術者へ南向きの移動命令を出すと、同じ(20.5,19.5)・118でも子の最初の向きは出生時の術者と同じ南寄りになった。移動しない対照の (1,0) と、出生時に向きが変わる対照の約 (-0.12,0.99) / (0.12,0.99) は、EX通常2Dスプライトの左右反転条件 facing.x - facing.y < 0 も反転する。これは表示に渡る入力までの確認で、実画素比較は行っていない。原作の通常画面で同じ技・同じ転向を通した比較、同じ所属が変わるEXの通常戦闘は未確認。製品・実配備は変更しない。

**描画と初回行動の追加対照**：EXの同一座標・同一誕生更新118における ymnyhanrei を、通常BattleViewが生成した個体描画行だけ抜き出して同一の実アトラスでGPU描画した。無旋回では行の横幅+32、予約後の旋回指示88/97では−32で、足元・UVは同じ。旋回2件の画素差は0。無旋回とのスプライト有無差分マスクは左右反転時に9画素差、反転なしの水平位置最良でも337画素差（39×37領域）。これは一体の実描画の対照であり、背景を含む左右の完全な画素対称や原作GPUの比較ではない。

別の実登録 biim_iwana → biim_iwana_nt のEX縮小戦闘では、親のMPを300にした明示入力で発動後、召喚2体が更新104/111に誕生した。親を予約後に旋回させない対照と、更新88/97に旋回させる2条件では、初期向きだけが変わり、各子の位置・最初の自動発動更新182/191・選ばれた技プロファイル・発動時の向きは同じとなった。親発動も自動だった試験ではなく、開始位置や陣営まで変えた別対照はこの一致の根拠に含めていない。原作の初回攻撃選択および、向き条件を持つ別種の子での差は未確認。

### 実配備 b_fort で「召喚枝の時間」と「個体寿命」を分離

原作 v0.67 の有効定義では、b_fort の next3 に召喚 b_fort_nt1 と攻撃・演出の兄弟3枝があり、召喚枝だけの time は1。既載の親撃破後の挙動は再集計しない。局所実命令の召喚予約処理（VA 0x54F667–0x54F68A、登録末端を置換）に生 time 0/1/8/34 と経過齢を独立入力した12対照では、各値と齢が等しい場合のみモード2に達して予約フラグが解除された。早すぎる対照および一致齢を飛ばした対照はこの区間で予約のまま。通常の全戦闘で更新を飛ばした場合の最終処理や、原作の絶対更新番号を示すものではない。

EX の実登録技を通常 BattleView に入力して、召喚枝の time だけを隔離変更（配備1、対照0/8/34）。全4条件で親の発動85、兄弟4枝の初出101、敵HPの最初の減少102に556、召喚実体が出る座標は同じ。出生更新は1/0/8/34の順に116/114/124/155、親が生存した4条件ではいずれも430まで召喚個体が残った。配備1で出生後120更新に親を隔離処置で撃破すると、子はすぐ消えた（従来のEX親連動と整合）。よってこの対照では time を独立した子の生存時間とは扱えない。出生後の敵HPには合成 time 値によって差が出たため、兄弟の初撃が一致しても戦闘全体が同じとはしない。原作実戦の自然発動・着弾との比較ではない。

### 実配備召喚枝の time=0 と省略

原作 v0.67 の有効値で hzn_fire_s と sp_znm_nt2 は明示0、ninja_back_nt1 は省略。原作局所の time 読み込み（VA 0x59CF5D–0x59CF9E、属性木の検索末端を置換）を hzn_fire_s・ninja_back_nt1・s_yn_nt の3識別子で対照し、継承先なしの欠落は0、明示0は0、陽性値8は8と格納された。これは通常戦闘や『継承先に値がある省略』の確認ではない。

EXの移植データでは time キーの有無は区別したまま。Native受け口では省略時−1、明示0は0だが、召喚子弾から個体を出す条件は負値を0へまとめてから召喚演出の時間を加える。通常BattleViewの同じ発動入力に対して hzn_firehamachi / sp_ninja_back / sp_znm の各召喚部品だけを省略・0・陽性8に置換。省略と0では初回出生が102/80/96で一致し、観測終了180までの出生順・個体位置・所有者も各技能内で一致（順に10体/1体/6体）。8へ置換すると最初の出生が112/89/106となり、比較から外れないことを確認。入力は実配備技の明示発動で、親の自然AIや別機能の弾の寿命、候補表にある未発動の直接召喚 setup_pinegakitalk へは一般化しない。EXの新規修正票・製品変更なし。

### RUの直接護衛召喚：昇格段別の個人上限

- **配布DAT（原作ver0.67）**：RUの直接召喚は s_goeinomi。候補は剣豪・ガーディアの2個体、順序指定あり、1発動につき2体、召喚Lvは術者の100%。兵種 c_ru / c_ru2（Lv15）/ c_ru3（Lv25）の個人上限は4 / 6 / 8。これは護衛個体の定義Lv25、部隊・全軍上限、親死亡後の消滅とは別の値。原作のイベントに登場する別個体を召喚候補には含めない。
- **原作の局所実行計24対照**：配布DATの各段の値を属性照会境界に渡し、実初期化 0x5729C6 から個体+0x168への格納を確認。通常の直接召喚（個人上限比較 0x57F20B）と簡易（0x547552）はともに、保持子が3/5/7なら段別の判定を通過、4/6/8またはその1つ上では不通過。special≠0の合成負対照は上限を越えてもこの検査を通過。部隊位置や全軍上限を含む自然昇格・全戦闘の通し試験ではない。
- **EX 208a78d6、通常戦闘の明示発動入口**：実配備から取り出した本人のグラフを使用し、隔離平地でMPを十分に確保し、通常移動で出生位置を空けた。配備上限4では術者Lv5/15/25のすべて計4体（剣豪＋ガーディアを各2波）。データの上限だけを6/8にした合成対照ではLv15/25で計6/8体。各波の順序、各子のLv（術者と同じ）は維持。静止で出生位置を塞いだ別対照は上限に達する前の2体で止まった。開発版への変更・自然AI昇格の確認ではない。
- 護衛の初期技は剣豪が斬撃・乱舞、ガーディアが闇弾・バリア、両者に整列技と別々のパッシブがある。これらは召喚を構成する後続枝ではない。本項のEX追跡は[兵種段別上限差 #2668](https://github.com/ButaMonky/vahren-extension/issues/2668) に限定する。隊長Lv未指定時の値や護衛ステータスの元エンジンとの比較をこの試験から一般化しない。

#### RU護衛個体の出生後初回技（配布DAT・原作局所・EX隔離）

- 原作0.67の護衛2定義は learn=@・兵種change=@。剣豪の斬撃／乱舞、ガーディアの闇弾／バリアに、護衛個体自身のLvで差し替える定義はない。乱舞とバリアは special=on。特殊技の回数検査後の0x57BC6Fから始めた対象なし合成12対照では、軍管理ID 0かつHP51%以上でこの判定を拒否、50%・49%では通過。管理ID 1/4の全快では通過。これは候補制限の局所確認に過ぎず、原作の護衛が実際に最初に選んだ技の観測ではない。
- EX 208a78d6の隔離通常戦闘で、実配備召喚グラフを明示発動して護衛が出生した後、二体の攻撃は自動選択。相手の初期距離1.8/4/9マス × 明示術者Lv5/15/25の9対照。近・中で剣豪は更新33に hzan1、遠では更新33に seiretsu2、更新84に hzan1。ガーディアは全距離で更新33に m_dark、出生MP100から発動直後0。これは表示部品と攻撃元を使った測定で、発音要求（実再生ではない）・初回命中は別に記録した。
- 距離を固定すると、9対照のLv間で初回部品・発音要求・初回命中、および440更新後の敵累積HP変化、護衛の終了HP/攻撃/防御/魔力は一致。原作の段別能力成長、フル戦闘での初回技と同一とは結論づけない。新規のEX修正対象は設けない。

### 肉丸の召喚弟子2体：出生から突撃プロファイルへの引き継ぎ

- **原作0.67の配布DAT**：sp_nikumaruから分岐する弟子2体 anidesia / anidesib はともにa082で、先頭の突撃は sumoch（func=charge、height=4）。召喚した術者自身の突撃や通常技一覧の順とは別。
- **原作局所8対照**：クラスにある突撃に対応する試験技能を実初期化分岐0x573963へ渡すと個体+0x130に登録、召喚の型コピー0x54FF25で子へ保持。突撃入口0x57E1D9は蓄積3を拒否し、蓄積4で次の判定に進む。非突撃funcの合成対照はポインターを登録せず、蓄積4でもこの入口を通らない。実技能オブジェクト生成・自然な召喚から命中までを連続実行した証拠ではない。
- **EX 208a78d6の隔離通常戦闘**：実配備sp_nikumaruの明示発動後、双方が実際に出生。同じ合成平地、敵の初期配置6 / 11 / 16マスに対して、現状は全3例でsumochの部品が出ない。試験内で既存の同じ突撃グラフだけを子の兵種型に登録すると全3例で出る。11マスは双方が更新193 / 213にsumoch_joiを生成し、敵累積HP変化0→7006。16マスは片方が更新260に発火し0→12119。敵HP差は合計であり、全部を突撃の一発に帰属させない。
- 現用・確認版の4モードは召喚元の2参照と子の未登録が同じ。EXでは[弟子2体の突撃登録 #2669](https://github.com/ButaMonky/vahren-extension/issues/2669)として限定追跡し、未配備の別召喚や、既存の隊長の突撃・歩行経路、子の生存には一般化しない。

### 初期随伴のレベル習得例（原作0.67、FILE/STATIC）

- 配布候補の 02_迫真空手道場.dat で MUR（mur）の member とポッチャマ（murpo）の人物定義を照合すると、初期随伴のポッチャマはLv5で、本人の learn にLv6の ch1_png がある。
- これは初期随伴の所属・レベルと本人の習得定義の対応で、召喚や隊長からの技能伝達とは別。原作の通常戦でこの随伴がLv5→6へ上がり、同じ戦闘中に技が登録・発動するかは未確認（VERIFY）。

#### ポッチャマの初期随伴を試験戦で確認（原作0.67、DYNAMIC・初期状態）

- 原作0.67エンジンの隔離イベント戦で、MURの初期随伴のポッチャマが固有のLv5で入ることを確認。初期技能の pes_mgc2 と、既習として表示される c_st1 は陽性対照。習得Lv6に定義される「つつく」（ch1_png）は表示されなかった。
- 戦闘中の表示で、全体試行は残り5236、個別試行は残り5539までLv6を観測しなかった。確認できたのは初期編成と初期技能のみで、Lv6における習得・登録・発射は未判定（VERIFY）。隔離イベント戦を配布シナリオの自然進行とは扱わない。

## 30. 正規兵の後続指定と動員兵の例外（迫真戦記 ver0.67、DAT 静的確認）

§14 の召喚の光を使うシナリオ側の例。技の末尾を切るだけでは召喚先を復元できない。以下は配布データから抽出した宣言単位の集計で、戦場で使用可能な技数や兵種数とは異なる。

- `self_summon_skills.dat` の入口は基底 `self_a000` とそれを親にする377宣言。各入口の next3 をたどり、後続の add を読む。例外として `self_a0822` は同名に対応する後続も定義されているが `self_a082_nt0` を指定する。また `self_a500_nt0` ～ `self_a509_nt0` の10宣言は番号末尾に3を足した別IDを add に持つ（例 `self_a5003`）。意図的な例外か誤記かは未判定。
- `self_summon_classes.dat` の448クラスを直接の親・skill2・summon_max で集計。接頭辞 self_ を除いた名前と親IDが等しいのは426。skill2 でレベル1から self_doinhei を指定するのは401、@ 指定は47。summon_max は0が409、正値が39。全員が同じ弱体化を持ち、全召喚が禁止されるとは限らない。
- 基底後続の summon_level は80。別途、self_doinhei の add2 はHPを含む5項目、yorozu の個別指定は攻撃・防御・魔力・技術の4項目で time は−10。これらを同一の倍率として二重に適用しないこと。HPの最終値や各例の実戦での発動はこの調査では未確認。
- 光の基底後続は time 8、anime 5、anime_interval 2。§14 の 0x54F490（0x54F625–665、0x54F667–688、0x54F68A–6A6）に照らすと到着時に絵の時計が再開し、段階8で子の起動、18で終了判定となる。飛行開始からの経過時間とは区別する。原作実機のフレーム撮影による検証は未実施。

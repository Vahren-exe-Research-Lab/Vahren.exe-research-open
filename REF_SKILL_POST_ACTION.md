# T012/T013 — skill post-action, cooldown and linked-message boundary

State: **CURATED_STATIC (bounded native facts only)**. Original-game Golden PASS=0; strict MATCH=0; newly accepted READY=0. Neither a completed skill effect nor G4 external-result settlement is established.

## Evidence and correction lineage
- Source research ID: `B-20261013-1110-01` (B/T012 primary, T013 cross-reference; historical 2026-10-13 11:10 JST). Canonical source: B original intake（原資料は非公開）, originally owner PR #18（非公開の旧出典） at pinned head `[非公開Gitオブジェクト参照]`, owner blob `[非公開Gitオブジェクト参照]`.
- Authorized-PC report `data/T012_SKILL_POST_57BE30_CONTRACT_20261013.md`, independent SHA256 `EVID-0094`; owner saved source and native-list path `exe/T012_SKILL_POST_57BE30_NATIVE_20261013.txt`.
- Original PE SHA256 independently read back: `EVID-0283`. The original `0x57BE30..0x57C173` (end-exclusive) 835-byte window SHA256 independently matched `EVID-0059`. Capstone 32-bit re-decoded **224 instructions, 835/835 bytes**, with **20 direct CALL instructions** and one normal `0x57C170 ret 4`; this is not a whole-program or exception-path audit.

## Admitted native contract (not gameplay semantics)
- At `0x57BE65`, the stack-supplied Unit-like pointer is moved to EBP; `0x57BE6C` copies ECX into ESI (owner's Skill-like argument). One normal `RET 4` cleans the caller's four-byte stack argument. Input types beyond the observed loads remain VERIFY.
- At `0x57BE78/0x57BE80`, `Unit+0x1E54C` is compared and conditionally written from the `Skill+0x208` loaded at `0x57BE6E`; `0x57BE8C` stores an x87 double to `Unit+0x1E550`. Exact tick/priority gameplay meaning and signed boundary remain VERIFY.
- `Skill+0x210` has a zero gate at `0x57BEA3`; the following branch prepares `Unit+0x1E53C` and `Skill+0x214` for `0x57BEC3 call 0x4C1200`. At `0x57BECC` the cursor is compared with `Unit+0x1E540` and at `0x57BEDB` the hit path writes node `+0x28`. The owner records a separate missing-node creation path via `0x510FD0/0x436680/0x463280`; allocation/duplicate failures and internal effects are VERIFY.
- `0x57BFB8` loads a linked object at `Unit+0x1C8`; the owner identifies linked-byte gates `+0x75/+0x77` before message work. `0x57C0FC` calls `0x49EB50`, then the local body conditionally writes `Unit+0x1E4F8` and `Unit+0x1E518` (observed at `0x57C114/0x57C11A`). `0x57C120` tests `Skill+0x26C` before `0x57C131 call 0x4210A0`; neither visible message nor battle result is proven.
- Previous `B-20261011-0408-02` reaches `0x57BE30` from support-skill dispatch, while another caller sets AL=1 **after** return; do not treat this callee's EAX/AL as proof of hit, HP/MP change or target acceptance. Prior B skill-post/cooldown studies are overlaps, not new independent events.

## Search, verification and hold
- Search `kb.py addr 0x57BE30` (new named symbol), `kb.py docs 0x57BE30`, `kb.py find Skill_PostAction`, or source ID `B-20261013-1110-01`; `REF_BATTLE_AI_MORALE.md` covers related AI selection, not this post-action effect.
- Need original-game same-SAVE/seed contrast of Skill `+0x208/+0x20C/+0x210/+0x26C`, linked `+0x75/+0x77`, message present/absent, effect/MP/RNG and failure paths before any DYNAMIC/Golden/READY promotion. The local CALL list does **not** prove absence of lower-callee RNG or side effects.

## T012 — add_per parser normalization and two chance-draw paths (2026-11-03 curator)

**CURATED_STATIC (bounded x86 only) for two pre-existing owner B IDs.** Owner source remains in private Draft PR #18（非公開の旧出典） at pinned head `[非公開Gitオブジェクト参照]`; these IDs are not new discoveries, and their PR status remains PUBLISHED_INTAKE/NOT_CURATED. Both original reports were read and their PC SHA256 independently matched. Original ver0.67 PE independently SHA256-matched `EVID-0283`; bounded native bytes were disassembled independently as 32-bit x86 with Capstone 5.0.7.

- **Producer / `B-20261013-1322-01`** (owner source（非公開の旧出典）): original PC `data/T012_ADDPER_SKILL230_SOURCE_20261013.md`, SHA256 `EVID-0212`. Native `0x59BBCA` loads original literal `add_per` at `0x624CA0`; `0x59BBEF call 0x4647D0`, `0x59BBF4` reads returned object `+0x20`, and `0x59BBFC` writes Skill-like `+0x230`. `0x59BC39..0x59BC48` replaces a **zero value at this field** by 100 and preserves a nonzero value in this local sequence. It does not prove missing-attribute, inheritance or alternate-loader semantics. Distinct original literal `add_all` at `0x624C90`, `0x59BB8F call 0x40B200` and `0x59BB94` byte write to Skill `+0x234` cannot be collapsed into the `add_per` percentage field.
- **Conditional RNG contrast / `B-20261013-1336-01`** (owner source（非公開の旧出典）): original PC `data/T012_ADDPER_HEAL_POSTDAMAGE_RNG_SPLIT_20261013.md`, SHA256 `EVID-0207`. At Heal `0x5514D7`, signed `cmp [Skill+0x230],100; 0x5514E2 jge 0x551511` skips its **local** `0x5514E4 call 0x5B6EAB` for effective values >=100; `0x551505` compares the converted roll on the other path. At a separate Post-damage branch, `0x55119B` tests Unit byte `+0x8D` and `0x5511AB..0x5511BF` tests a candidate pointer/vector. When eligible, it reaches `0x5511C5 call 0x5B6EAB` **before** `0x5511E6 cmp roll,[Skill+0x230]`, with no earlier `+0x230>=100` skip in this window. Thus effective 100 can mean 0 **local chance** draws in Heal but 1 in eligible Post-damage, **not** a total RNG count or a guarantee of runtime reachability.
- **Independent original-PE window receipts (start inclusive/end exclusive)**: `0x59BB55..0x59BBA0` 75 B SHA256 `EVID-0235`; `0x59BBCA..0x59BC50` 134 B SHA256 `EVID-0166`; `0x5514D4..0x551516` 66 B SHA256 `EVID-0270`; `0x55119B..0x5511F2` 87 B SHA256 `EVID-0199`. These are bounded static checks, not whole-function ABI proof.
- **Correction/next validation:** `B-20261013-1322-01` is the distinct producer; `B-20261013-1336-01` crossjoins two native chance sites. Earlier `B-20261013-1212-01` (Heal core) and `B-20261011-1112-01` (Post-damage chance) are predecessor-source overlaps; neither is counted as a newly curated ID. Missing/explicit-zero property provenance, parent lookup, caller Skill pointer identity, FPU/conversion, extra RNG calls, candidate reachability, visible HP/status, save boundaries and native Golden remain VERIFY. Do not share Heal's >=100 skip with Post-damage. Original-game Golden PASS 0, strict MATCH 0, new READY 0, G4 external result settlement not passed. No protected VA or previously refused source was investigated.
- **Lookup and next cursor:** Search original source with `kb.py research add_per --task T012`, `kb.py docs 0x59BBFC` / `0x5511C5`, `kb.py files --task T012`; follow two pinned owner IDs and report SHA links above. `symbols.tsv` / `structs.tsv` intentionally unchanged: a bounded parser segment cannot safely name the whole function or define a complete structure. Next independent source/PE review: `B-20261013-1404-01` child effect pool plus predecessor `B-20261013-1400-01`.

## T012 — 16-byte L link pool versus R effect registration sinks (2026-11-03 curator)

**CURATED_STATIC for three historical B owner IDs**: `B-20261013-1404-01` (L pool), `B-20261013-1411-01` (two R registration sinks), and `B-20261013-1415-01` (**type/alias erratum**). These are older studies, **not** three new discoveries. Their owner notes remain PUBLISHED_INTAKE/NOT_CURATED on private B Draft PR #18（非公開の旧出典） pinned to `[非公開Gitオブジェクト参照]`. Original-PC reports and the original ver0.67 PE were independently SHA256-checked; all cited machine-code windows were decoded as 32-bit x86 (Capstone 5.0.7). Target PE SHA256 `EVID-0283`. The R/P/L **record identity correction below supersedes ambiguous earlier 'child' terminology**.

- **L factory / `B-20261013-1404-01`** (pinned owner source（非公開の旧出典）): original PC `data/T012_HEAL_CHILD_POOL_41E1D0_CONTRACT_20261013.md`, SHA256 `EVID-0267`. In native `0x41E1D0..0x41E34B` (379 bytes, 137 instructions), global `[0x879E28]` begin/`[0x879E2C]` end form a 4-byte-stride pointer array of **L records**, not R effects. A stored L with byte `L+0==0` is reused (`0x41E1F5/1F8/1FB` then `0x41E276..0x41E28A`), updating `L+4=R`, `L+8=X`, `L+0xC=Y`, `L+0=1`. If none is reusable, `0x41E203/205` requests 16 bytes via `0x5B6C2B`, writes the same fields and appends **L*** to the global pool array; normal new-record return ends at `0x41E34A`. It is false that every effect call allocates a fresh L or that R is the 16-byte pool element.
- **Two R sinks / `B-20261013-1411-01`** (pinned owner source（非公開の旧出典）): original PC `data/T012_EFFECT_REGISTRATION_DUAL_SINK_20261013.md`, SHA256 `EVID-0134`. Caller `0x41E134` invokes **R** virtual slot `+0x48`, `test AL; JE 0x41E144` gates `0x41E13F call 0x4C3DC0`; the same reached normal route then calls `0x4BC920` at `0x41E149` even if the first gate was false. `0x4C3DCE` changes **R+0x54** after updating owner-like `+0x30`; a virtual `+0x38` signed return selects distinct linked sinks (exact game role VERIFY). `0x4BC920` computes a rectangle midpoint from **R+0x40/+0x44/+0x48/+0x4C** with signed SAR, calls `0x4BC3C0` for a vector header, appends **R***, then increments `[arg+8]` and overwrites **R+0x54** at `0x4BC9A7`. The two writers' order is real, but visible effects and the meaning of either value are not. The sink returns are `0x4C3E34 ret` and `0x4BC9AF ret 8`; do not collapse their ABI or owners.
- **Definitive pointer/erratum crosswalk / `B-20261013-1415-01`** (pinned correction（非公開の旧出典）): original PC `data/T012_EFFECT_LINK_RECORD_IDENTITY_CORRECTION_20261013.md`, SHA256 `EVID-0246`. **R** is the separately-sized, vtable-bearing effect record formed at `0x551CD9 IMUL index,0x264` and `0x551CE6 LEA R,[Unit-like base+0x928+index*0x264]`. **P** is read via `0x4DFCC2 [R+0x6C]` and passed to `0x41E060`; P has a local active **L*** vector at `P+0x6C/+0x70/+0x74`. `0x41E072 call 0x41E1D0` returns **L*** (saved EBX at `0x41E077`). `0x41E104` retrieves L, `0x41E10E` reads `R=[L+4]`, then `0x41E119`, `0x41E124/128`, `0x41E13D/13F` and `0x41E147/149` pass **R** to virtual/Task/priority/spatial operations (the Task call at `0x41E128` has its own earlier virtual+8 gate). Removal `0x41E17A` compares `[L+4]` against R and `0x41E18B` clears **L+0**, swapping the parent active L pointer entry; it does not clear `R+0` or remove the L pointer from the global reusable pool. Earlier `B-20261013-1356-01`, `B-20261013-1400-01`, `B-20261013-1404-01`, `B-20261013-1407-01`, `B-20261013-1411-01` that loosely call both records 'child' are corrected **only for pointer identity and consumer types**. Unverified P concrete class, Task lifetime and gameplay remain VERIFY.
- **Independent bounded original-PE receipts (start inclusive/end exclusive):** parent caller `0x41E060..0x41E152` 242B/95 instructions SHA256 `EVID-0111`; removal `0x41E160..0x41E1CB` 107B/47 `EVID-0067`; L factory `0x41E1D0..0x41E34B` 379B/137 `EVID-0196`; priority `0x4C3DC0..0x4C3E35` 117B/48 `EVID-0052`; spatial `0x4BC920..0x4BC9B2` 146B/62 `EVID-0165`. The owner B1415 correction separately records `0x4DFBBF..0x4DFCC9` 266B/98 `EVID-0287`, `0x41E079..0x41E149` 208B/79 `EVID-0250`, and `0x41E20A..0x41E285` 123B/36 `EVID-0219`, all independently SHA-matched and Capstone-decoded.
- **Limits, reuse and next cursor:** predecessor `B-20261013-1400-01` PC report SHA256 `EVID-0141` was verified for source and direct caller bytes but is **not** an additional newly curated research ID. No original game ran. Original same-seed child0/1/2, pool reuse1/8/9, simultaneous owner, malformed vector, allocation failure, Task stage, scene/HP/MP/RNG and G4 settlement are VERIFY. Golden PASS **0**, strict MATCH **0**, newly formal READY **0**. AI lookup `kb.py research 0x41E1D0 --task T012`, `kb.py docs 0x4BC920`, pinned IDs and sha; do not infer confirmed struct types or add unverified symbols. Next B cursor: `B-20261013-1440-01` flash timing/ordering, with `B-20261013-1415-01` R/P/L correction applied. No denied evidence or protected address was examined.


## T012 — flash post-damage wrapper joins the heal R-effect callee (2026-11-03 curator)

**CURATED_STATIC, two existing B IDs, not new research:** `B-20261013-1440-01` (upstream stage-order contrast) and `B-20261013-1614-01` (bounded wrapper implementation). Original owner abstracts remain PUBLISHED_INTAKE/NOT_CURATED on private B Draft PR #18（非公開の旧出典）, pinned owner HEAD `[非公開Gitオブジェクト参照]`. Source blob SHAs: 1440 `[非公開Gitオブジェクト参照]`, 1614 `[非公開Gitオブジェクト参照]`.

- **Independent original-source receipts:** `data/T012_FLASH_DAMAGE_HEAL_CALL_ORDER_20261013.md` SHA256 `EVID-0106` (5665 bytes); `data/T012_FLASH_DAMAGE_WRAPPER_576F10_CONTRACT_20261013.md` SHA256 `EVID-0001` (4689 bytes). Verified read-only on authorized research PC. The isolated **original** PE SHA256 was independently read as `EVID-0283` (2,910,720 bytes), not the user's live game.
- **Post-damage ordering / 1440:** original x86 `0x551143..0x55119B` (88 B, 30 independently decoded instructions, SHA256 `EVID-0025`): `0x55116E` tests context byte `+0xE`, `0x551177` tests Skill-like `+0x248 > 0`, `0x551181/187` pass count `+0x6F0` and source `+0x6F4`, and `0x551196` directly calls `0x576F10`. Only **after** that call, `0x55119B` tests Unit-like `+0x8D` (following 42 B/8 instructions, SHA256 `EVID-0032`) before the separate eligible post-damage chance site `0x5511C5` discussed above. The wrapper can be invoked before the caller's `+0x8D` early exit; invocation does **not** mean a visible effect was created.
- **Wrapper / 1614:** the **entire bounded normal x86 body** `0x576F10..0x576F61` is 81 B/21 instructions, SHA256 `EVID-0142` (independent pefile+Capstone re-decode). `0x576F11` tests Unit `+0x1867C`, `0x576F1B` tests `+0x8D`; either nonzero skips the ring and branches to `0x576F5C/5E` cleanup/`ret 4`. The eligible path increments `Unit+0x185F8` and resets it to 0 when >=8; `0x576F50` forms R-record `Unit+0x928+index*0x264`, then `0x576F57` directly calls `0x4DFBB0`. One normal `ret 4`; no direct CRT-rand CALL **in this wrapper**, not proof of no lower-callee RNG.
- **Heal contrast / 1440:** independent x86 `0x551C7F..0x551CF2` (115 B, 25 instructions, SHA256 `EVID-0232`) shows `0x551C83` context `+0xE`, `0x551C90` Skill `+0x248`, `0x551CAC/0x551CB5` Unit `+0x1867C/+0x8D` gates and direct `0x551CED -> 0x4DFBB0` after preceding Heal stages. **Correction/relationship:** 1440 saw different *immediate* callees on damage vs Heal; 1614 refines that, for eligible Units, damage's gated `0x576F10` wrapper **converges on the same lower `0x4DFBB0`**. This does not erase distinct upstream ordering, gate placement, R/P/L ownership or the separate chance-draw paths. Prior `B-20261013-1336-01`, `B-20261013-1404-01`, `B-20261013-1411-01` and `B-20261013-1415-01` remain predecessors/overlap, not additional newly curated IDs.
- **Explicit VERIFY:** parser-to-raw-literal naming of `+0x248/+0x6F0/+0x6F4` from prior studies; lower `0x4DFBB0` child effects, Task ownership, RNG totals, ring-record lifetime, any valid original flash-bearing damage Skill, visibility, HP/MP/status, runtime/legal reachability, original-game Golden and G4 settlement. Refused property-string or other denied callee content was **not** acquired or analyzed; no alternate-route retry. Original-game Golden PASS=0, strict MATCH=0, new formal READY=0.
- **AI lookup:** `kb.py addr 0x576F10`, `kb.py docs 0x576F10`, `kb.py find SkillFlash_PostDamage_GatedRingDispatch`, `kb.py files --task T012`; owner originals at 1440（非公開の旧出典） and 1614（非公開の旧出典）. Next independent cursor: `B-20261013-1356-01` lower callee evidence only if permitted, otherwise `B-20261013-1417-01` unrelated numeric slowpath; never repeat refused operations.

## T012 - 0x4DFBB0 R effect-record initializer and bounded call/return (2026-11-03 curator)

**CURATED_STATIC for one existing B owner ID, not a new study:** `B-20261013-1356-01` (T012/T013), originally PUBLISHED_INTAKE on private B Draft PR #18（非公開の旧出典）, pinned owner HEAD `[非公開Gitオブジェクト参照]`; owner note（非公開の旧出典）, blob SHA `[非公開Gitオブジェクト参照]`. Authorized-PC original report `data/T012_HEAL_EFFECT_RECORD_4DFBB0_CONTRACT_20261013.md`: **4,948 bytes**, independently rehashed SHA256 `EVID-0153`. Predecessor `B-20261013-1350-01` identifies the heal caller only, and the already-curated `B-20261013-1440-01` / `B-20261013-1614-01` identify the damage-wrapper/heal convergent call routes: neither is a second new initializer finding.

- **Original native receipt:** the isolated, unmodified ver0.67 research PE (not the user's active game) is 2,910,720 bytes, SHA256 `EVID-0283`. PE-section mapped `0x4DFBB0..0x4DFCD5` (end exclusive): **293 bytes**, SHA256 `EVID-0002`, independently decoded as **112 x86-32 instructions**, one normal `0x4DFCD2 ret 0xC`. Direct `0x4DFBC7 -> 0x41E160` and `0x4DFCC9 -> 0x41E060`; **indirect** `0x4DFC03 call edx` loaded from the R vtable `+0x28`. No direct CRT-rand call in this *bounded body*, not evidence of no lower-callee RNG. V9 `--inspect 0x4DFBB0` agrees on two original direct E8 callers (`0x551CED` and `0x576F57`) and the two outgoing E8 edges; V9 metadata alone was not treated as behavior.
- **Heal caller, separately verified:** `0x551C7F..0x551CF2` (115 bytes, 25 instructions), SHA256 `EVID-0232`. Gates on context `+0xE`, Skill `+0x248>0`, Unit `+0x1867C/+0x8D == 0`; circular index `Unit+0x185F8` wraps at 8. The direct `0x551CED` call passes `&Skill+0x6F4` source, `Skill+0x6F0` count and `Skill+0x248` scalar on stack, with **EDI** pointing to `R = Unit+0x928 + index*0x264`. This shows this single caller and callee `ret 0xC`, not a complete ABI for every caller.
- **Verified R-local writes:** `0x4DFBBA` tests old `R+0x78` before a possible `0x41E160` call; `0x4DFBD0..` resets `R+0x40/+0x44`, derives `+0x48/+0x4C` from scalar, resets `+0x50/+0x54/+0x58`, seeds `+0x5C/+0x60/+0x64`, calls the indirect vtable slot and reads a byte via the linked pointer `R+0x6C`. For positive count the `0x4DFC33..` loop copies **six dwords/24 bytes per source record** into `R+0x84` and advances source/destination by `0x18`; nonpositive count skips that copy. Later native sites set `R+0x78=1`, `+0x7C=0`, `+0x80=6*count`, derive `R+0x70/+0x74` metrics and call `0x41E060`. No capacity check, exact C++ type or memory safety for arbitrary count has been independently established.
- **Pointer correction / dedup:** prior `B-20261013-1415-01` fixes the R/P/L identity: R is the slot record, the `R+0x6C` referent is P, and pooled L is a separate pointer-bearing record. Do not reinterpret R as the 16-byte L pool or assign P an unverified UnitData type. Prior `B-20261013-1404-01` and `B-20261013-1411-01` establish distinct L factory/R sink contexts and are links, not new curated counts here.
- **VERIFY / not demonstrated:** old-slot release `0x41E160` effects, vtable-slot callee, `0x41E060` registration/Task/visibility, source-count capacity and allocation failure, source producer field names, exceptional return/overflow, RNG of descendants, HP/status/MP, legal original-game reachability, original-game Golden PASS (**0**), strict MATCH (**0**), newly approved READY (**0**) and G4 external-result settlement (**NOT PASSED**). No blocked original evidence/callee was reopened or republished. Search via `kb.py addr 0x4DFBB0`, `kb.py docs 0x4DFBB0`, `kb.py find SkillEffectRingRecord_InitializeAndDelegate`, `kb.py files --task T012`; source IDs and SHA above distinguish meaning from text-index mentions.

**Next independent curator cursor:** `B-20261013-1417-01` numerical slow path (first check for pre-existing math-helper alias/correction), or a distinct nonblocked REA/E source; avoid re-reviewing the same `0x4DFBB0` body unless source/content SHA or errata changes.

## T012 — Unit HP-tier / registration post-update (B-20261013-1850-01; 2026-11-03 curator)

**CURATED_STATIC only for bounded original x86.** Historical B/T012 owner study B-20261013-1850-01（非公開の旧出典） remains PUBLISHED_INTAKE in private Draft PR #18, pinned head [非公開Gitオブジェクト参照] (source blob [非公開Gitオブジェクト参照]). Independent authorized-PC report data/T012_HEAL_HP_POST_577100_CONTRACT_20261013.md: **5,018 bytes, SHA256 EVID-0079**. The isolated original ver0.67 research PE, not the active user game: SHA256 EVID-0283; 2,910,720 bytes.

- **Native receipt and ABI:** Original 0x577100..0x577220 (end-exclusive), independently mapped and Capstone-32 decoded **288/288 bytes, 85 instructions, two ret 4** at 0x577143 and 0x57721D; window SHA256 EVID-0236. 0x577108 copies EAX Unit-like pointer into ESI; byte mode comes from [ebp+8]. V9 --inspect 0x577100 resolved FUN_00577100, eight native E8 callers, five E8 callees, zero unresolved owned sites, pseudo-C present; these are bounded STATIC observations, not full ABI or game READY.
- **Guard / disable branch:** 0x57710A tests Unit+0x1867C, 0x577117 tests Unit+0x8C, either nonzero routes to common cleanup. When mode byte=0, 0x57712A forms Unit+0x6CC, 0x577130 E8 calls 0x41E160, 0x577135 clears Unit+0x185F4 and returns. Predecessors B-20261013-1400-01 and type/alias erratum B-20261013-1415-01 distinguish R/P/L ownership; using a common registration helper is not proof that their objects are identical.
- **Enabled HP-tier branch:** 0x577146 FILD Unit+0x90; 0x57714C FIDIV Unit+0xDC; 0x577152 FDIV 0x63B198 (original PE binary64 0.05); 0x577158 E8 calls numeric converter 0x5D1B80. 0x57715D..0x57716C clamps the result to signed 0..20 and 0x577178 writes Unit+0x738. Rounding/FPU, HPmax=0 and nonfinite behavior remain VERIFY. This is a *tier* write, not proof of HP gain or damage.
- **Conditional registration, unconditional timer refresh in enabled paths:** At 0x57717E, nonzero Unit+0x185F4 skips the registration block but the +0x738 tier is already updated. When timer zero, the local block calls 0x46F4C0 (0x577192), 0x5D1B80 (0x5771D5), and 0x41E060 (0x57720A, Unit+0x6CC). Both branches then execute 0x57720F write Unit+0x185F4 = 0x96 (**150**). The actual tick unit, rendering, registration success and lifetime are **not proven**.
- **Independent original caller bytes:** 0x551CFE E8FD530200 and 0x57BB21 E8DAB5FFFF both directly target 0x577100, corresponding to the earlier Heal post-attribute and poison-like owner notes. V9 identifies other callers, so two cross-links are not exhaustive nor proof of legal reachability. Earlier B-20261013-1440-01 / B-20261013-1614-01 concern other upstream flash paths, not a new HP effect.
- **Correction/VERIFY:** Unknown side effects of 0x41E060 / 0x41E160 / 0x46F4C0, timer decrement, all-eight caller semantics, HPmax zero, FPU conversion boundary, actual HP/MP and display differences, failure paths and legal same-seed original/new game comparisons remain VERIFY. **Original gameplay Golden PASS 0, strict MATCH 0, new READY 0; G4 external settlement NOT PASSED**. No refused operation, payload or protected VA was acquired or republished.

**AI search:** kb.py addr 0x577100; kb.py docs 0x577100; kb.py find Unit_PostHpTierRegister; kb.py files --task T012. The manually verified function entry is in symbols.tsv. Next independent candidate is B-20261013-1841-01 only for an allowed native subset without historical refused material; B-20261013-1417-01 stays VERIFY while another curator owns a dirty relevant REF.


## 技中移動力の正規化と吹き飛ばし経路の予約（2026-12-15、STATIC）

対象：ver0.67、EVID-0283。同一PEのx86命令・定数・仮想関数表を再照合した。旧T012の条件付きコピーと REF_SIMPLE_BATTLE_ENGINE.md §2、§26.3 の補足・訂正。以下は局所的な静的契約と合成計算であり、実機一致（DYNAMIC/Golden）ではない。

### 1. slow_per / slow_time の入力正規化

- 0x59BE94–0x59BEC6: context の btl_slowper が存在すればその名前、なければ unit_slow_per を選択。0x46F4C0 の既定引数は75（0x59BEC3）。取得関数は 0x46F675 の既定値経路と 0x46F6A4 の値+20h取得を持つ。
- 0x59BEE9–0x59BF78: Skill+200h に原数値を読み、数値部分が0ならcontext値に置換し、0.01倍する。数値部分が0だったことを一時フラグに残す。slow_per=off の文字列分岐（0x59BFEA）は1.0、on（0x59C06B、定数0x63B148）は-1.0。数値 -1 は -0.01 であり、on と格納値まで同一ではない。
- 0x59C08C–0x59C0F6: slow_time を Skill+208h に格納し、整数0を1にする。文字列offは0x59C161で-1へ置換する。
- さらにfunc決定時、sword（0x59CB4D–90、Skill+40h=1）とcharge（0x59CC07–1B、同=5）は、上記の数値部分0フラグが立っていれば倍率1.0に上書きする。数値非0では保持する。status（0x59CC2E–3B、同=6）は倍率1.0。missile=2、heal=3、summon=4にはこの上書きがない。単純な数値と単独on/offを対象に確認し、複合表記の全例外は未検証。
- したがって技種別を確定する前に全技へ同じ既定減速率を埋め込むと区別が失われる。なお旧§26.3.1のslide_speedの倍率分岐も数値5はstatusではなくcharge。内部func番号はこのローダの文字列照合で確認した。

### 2. 術者の行動待ちと倍率の優先関係

- 0x57BE78–8C は残り時間と新しいSkill+208hを符号付き比較し、旧値が大きいときだけスキップ（jg）。新値が同じでもタイマーと倍率を両方上書きする。0x545DED–0x545E01、0x5464C6–DAにも同型のコピー。最も強い減速を選ぶ方式ではない。負のslow_time=offは通常の非負タイマーを上書きしない。
- 0x545B14–2F、0x57AF94–AF は行動更新側の訪問時に、旧タイマー>0なら1減らす。旧値<=0なら倍率を1.0に戻す。旧値1→0の瞬間に倍率そのものを戻すわけではない。実際の倍率利用側はタイマー>0を確認するため、格納値と有効値を分けて考える。
- 通常移動開始の0x57C620–35は有効タイマー中に倍率<=0なら0x57C997へ分岐し、+1868Ch/+1869Chを0にして戻る。負倍率を単なる極小正速度に置換するものではない。通常の移動計算0x57904B–89、簡易側0x544E6B–0x544EB4は有効タイマーを条件に倍率を乗算し、通常速度を別途制限する。既存の移動経路進行・押し出しとこの歩行開始条件は同一ではない。
- 0x550E70周辺の打撃処理、0x54DAE0周辺の接触処理の限定命令列には上記タイマー・倍率への直接書込みを確認しなかった。slow_perを命中対象への減速や戦闘時計停止と同義にする根拠はない。間接呼出しまで含めた全経路の不在証明ではない。

### 3. 通常戦闘の吹き飛ばし：残距離と予約済み経路は別

- 通常Unitの仮想表0x63A9E4の+4=0x57AA00、+74h=0x578FD0。0x57AACD以降でゲージを進め、0x57AB91–ACは既存経路の指標+186D4hが0x80000008でなければ0x5795E0を呼ぶ。経路が続くとその更新で戻る。残距離を更新した打撃処理（0x57848A、0x5784EF、0x57851A、0x578532）自体はこの経路配列を作り直さない。
- 残距離rを処理する0x57ABB2–0x57AC07は区間長L=max(4,min(abs(r),Unit+228h))。0x57AC54–56で占有照会0x4E5040の返値aをLから引く。L-a>=1ならその短縮距離を用いて経路を生成する（0x57AC8C/ACA6、仮想+74h）。ただし残距離から引く値は元のL。L-a<1なら経路生成を通らず、L>=8の場合はLを整数半分にして残距離から引く（0x57ACCB–D7）。0x57ACEE–0x57AD0Eは残距離の符号越えを0で止める。r<4でも通常側の区間長は4になり得る。
- 0x578FDD–0x579003は吹き飛ばし速度+1E4F0hを取得し、残距離非0では通常の歩行速度計算を迂回する。0x5790BD以降の距離Dと、0x57914F–17Bの正の高さ差Hから、正の有限速度vについて区間フレーム数N=min(1998,max(1,trunc(D/v+0.5),trunc(max(0,H)/max(1,0.75*v)+0.5)))。0x627D00=0.75、0x57917F–0x5791C5で長さを決定。平地でH=0なら単純な距離/速度の丸めと上下限になる。
- 0x579203–39はx/y/高さの整数経路を先に書く。0x5795F2–0x579625等は保存された経路値を読む。0x57AD22は経路生成した更新でも経路進行を呼び、経路継続または残距離非0なら0x57B36E側へ戻る。実経路長や当たり方を無視して毎フレーム速度を引くモデルとは異なる。
- 合成例：平地、占有による短縮なし、残距離12px、区間上限>=12px、v=0.05px/更新ならN=240（25更新/秒なら9.6秒）。残距離を繰り返し上書きする技では既存経路と次の区間の残距離を分けて検証する必要がある。これは条件付き計算であり、実際の拘束時間の測定ではない。

### 4. 簡易戦闘との差

- 簡易Unitの仮想表0x63A4BCの+4=0x545740、+74h=0x544E10。0x545856–A9はabs(r)<=16なら残距離を0にして戻り、その枝では移動経路を作らない。大きい残距離は八方向の32px区間（0x545900/906）、占有照会（0x545912）、阻止時の16px消費（0x54595B）。0x544EFE–0x544F0Aの区間長上限は198更新であり、通常側の1998更新と異なる。
- 小さな距離・非常に遅い吹き飛ばしの組合せを移植する際は、通常/簡易を明示する。通常側の行動拘束を単純な移動速度低下だけで模倣しない。負の距離の向き変換や乱数・耐性は既存§26.3参照。

### 確認範囲

- STATIC：上記の関連命令102箇所、文字列6、double定数4、仮想関数表2スロットを期待値と照合して一致。
- MODEL：入力正規化1152組、タイマー比較1156組、残距離/半径/占有照会返値102930組（阻止条件12480組を含む）、区間時間4896組、合計110134組を計算。正規化はfunc1〜6・未指定/0/1/80/100/-1/on/off・context 0/75/80/120・time未指定/-1/0/1/3/off。距離モデルは残距離1〜64、半径0〜64、返値0〜L+2。時間モデルは距離1〜32、高さ差0〜16、正の速度0.01〜16の9値。原作実行による差分試験ではない。
- 未確認：実行時の全アクション順、同一更新内の多重命中、座標丸めと地形の特殊例、画面停止演出との組合せ、異常値、原作実機での拘束継続。公開記録には原本・素材・非公開データを含めない。

## 連鎖部品の可変目標引数・追従リンク・死亡後の参照（2026-12-15、STATIC）

対象 ver0.67、EVID-0283。公開済み REF_SIMPLE_BATTLE_ENGINE.md §27.6, §28.1, §37.4, §41, §51 の補足。原作PEの局所命令と仮想表を確認し、STATICと合成MODELを区別する。とくに「死亡済み」と「参照可能なレコード」「弾の消滅」を同じ条件として扱わない。

### 1. next3の走査中に発火引数が変わる

通常Missileの仮想+58h=0x54DCA0。開始時、発火引数Cは呼出側の接触対象または0、Tは弾に保存された目標+0xB4。0x54DCF0–0x54DDB8の選択はCが0かつnext4非空ならnext4、それ以外はnext3の現在要素、next、next2（既出）。ただし0x54E041–73の末尾はnext3の要素数だけを使ってループし、0x54DCF0へ戻る。**最初の選択結果を固定して全件ループするのではない。**

通常の非heal・非summon分岐の、有限なhoming値についての契約（0x54DF96–0x54E039）：

| 条件（上から優先） | 子に渡す目標 | 角度ポインタ | 次の兄弟のC |
|---|---|---|---|
| 子homing非0 | T | 親の角度を保持 | T |
| 親send_target有効 | T | T非0ならNULL、T=0なら保持 | T |
| 親joint_skill有効 | T | 親の角度を保持 | T |
| 上記以外 | C | 親の角度を保持 | C |

角度ポインタは親swingまたはsend_image_degreeにより+118h、それ以外+108h。0x54DFD7/0x54DFF8が引数スロット[ebp+8]を書き換え、0x54DCF0が次回読み直す。子homing非0を親send_targetより先に判定する。角度を渡すことと、子の全生成処理で角度が変更されないことは別。

healはこの表より先の0x54DF61–91で、その時点のCが非0、候補+65h非0、+8Dh=0なら0x54E0B0を呼ぶ。条件を満たさなければ次の兄弟へ進む。Cを独自のhoming条件で選び直さない。summonは0x54DF15–27で所有者の陣営人数>上限ならループ全体を終了する。0x54DF07で技能取得結果がNULLなら同様に終了するが、未定義名が常にNULLになるとは限らない。

合成例：C=0、next4=X、next3=[A,B,D]、Xが通常部品でhoming=0、親send_target/joint_skillなしなら、Cを変えないためXを3回選ぶ。Xのhoming非0かつT非0ならX,B,Dとなり得る。C=命中者の状態で最初の子がhoming非0なら後のhealはTを受ける。このループではnext4を常に1回だけ発生させる説明や、全兄弟に最初のCを固定する説明は不十分。原作実戦の全発生結果は未確認。

簡易Missile仮想+58h=0x552EF0も0x5532DB–0x553311で[ebp+8]を更新し、0x55336Cから選択へ戻る。ただし簡易側は子rushごとのループがあり、固定rush_degreeまたは乱数rush角の枝（0x553217–B0）では上記目標書換えを迂回する。通常側の表を全モードに無条件適用しない。

### 2. 生成時の発射元・所有者・目標の区別

0x580280の発射元Sは現在の発射主体（Unitまたは親部品）。0x5803BC–D0では目標引数が0ならSを仮目標にし、0x580F03/41で新弾+B4hへ保存する。0x5811BA–C3で仮目標==Sなら新弾+78h（根の所有者）へ置換する。簡易生成0x547FC0の0x5480EF–0x54810C、0x548DB5、0x54904B–57にも同型の処理。したがって、発火時の引数0（next4選択等に使う）と新弾の保存目標0を同一視しない。

0x580A4F–0x580AC7はS+65hが非0なら所有者+78h=S、零ならS+78hを引き継ぐ。簡易側0x548896–0x548913も同様。親部品の中心座標と根の術者の座標を別々に使用する。0x54F990の連射予約も元の発射元+1D8h、目標+1DCh、技能+1D4hを持ち、発射元が非Unitなら0x54FD50で予約内+8hへ複製する。0x550223–0x55037Fの生成は非Unit発射元の枝でその複製を使う。生存判定を一律に代入して発射元を消さない。

### 3. 死亡マークは即時メモリ破棄ではない

通常Unit vtable 0x63A9E4の+58h=0x575A60、簡易0x63A4BCの+58h=0x5445E0。通常側0x575AAC/BCで死亡フラグ+1867Ch=1、HP+90h=0を設定。0x575C34–43で陣営人数を減らし0x4E4F60へ、占有セルでは対象ポインタを0、空間区画では候補列から除去する。通常側は仮想+34h等を呼び描画/更新用の登録も外す。簡易側0x544627/637/732–41も死亡マーク、HP0、人数減算、占有除去。これらの局所経路にUnit自身を直ちに解放する命令はない（個々の下位呼出しや戦闘終了時の全所有権は未確定）。Unit更新側0x57AA11–17、0x54574E–56は死亡フラグで終了する。

通常弾の停止型homing 0x54C5A4–D6は保存所有者+78hの矩形を読む。移動するhoming 0x54CE97–0x54CEB8は正の場合+B4h、負の場合+78hを読み矩形中心を求める。簡易側0x5529BD–C8も同型。これらの局所座標読取の直前にはUnit+1867ChまたはHPによる生存ゲートがない。連射更新0x5501A0–0x550405にも同フラグで予約を一律終了する直接分岐は確認できない。

このことから、死亡で直ちに全弾を消す、死亡目標への誘導を必ず解除する等の互換仕様は支持されない。死亡後のポインタ有効期間、対象の移動/残像、例外的な発火の停止、実機における全技の残存時間は未確定。座標参照の可否と生存・命中候補の可否を独立に検証する。

### 4. followは直前の弾を追う。後続生成で付け替える

- 読み込み0x59B928–0x59B999はfollow=onなら1、その他は整数をSkill+1D0hへ保存する。0x55038F–0x5503B8でfollow非0の場合、新弾と直前に生成した弾（予約+1F8h）が両方非NULLなら、新弾+194h=直前弾、直前弾+198h=新弾。新弾のポインタ（NULLを含む）を予約+1F8hへ保存する。全弾を最初の弾に直結しない。通常の新弾初期化0x580F72/78では両リンク0。
- 既出§51にある0x54CD24–0x54CE58は+194hが非0なら前方弾の矩形中心へ進行角を向ける。中心間距離dがfollow以下なら移動量0、超なら自身の現在速度+E8hを使用。停止位置へ強制スナップも、rank×間隔の座標へワープもしない。この局所枝では距離d-followによる移動量上限を確認しない。前方弾+6Ch=0なら移動量・方向計算の後0x54CE4Eで+194hを消す。その更新では通常homing枝に入り直さない。
- 0x54E008でrush=0の普通の子弾を生成したあと、親+194hがあれば子+194hへコピー（0x54E01A）、親+198hがあればその後方弾+194hを新しい子へ差し替える（0x54E02A）。後方弾の次の追従先を更新する処理で、前後の全リンクを相互に修復する処理ではない。次の兄弟でも通れば同じ後方弾の参照が更新され得る。rush非0側（0x54E039）ではこの即時のリンク差し替えを通らない。
- 合成例：A←B←Cの途中Bが普通の子Dを生成すると、Dの前方はA、Cの前方はDへ変わる。原作の全ポインタ寿命、同一更新内の生成/削除順、再利用による世代の違いは未確認。EXで再現する場合は安定IDと世代・活動状態を使うことを提案し、生ポインタの再利用を仕様としてコピーしない。

### 5. 確認範囲と未検証事項

PE照合96箇所の命令と5個の仮想スロットが一致。合成モデル：通常の発火引数書換え1296組（初期C/TのNULL有無、親2旗、3子のheal/普通/誘導、next4なし/普通/誘導）、不変引数モデルと477組で異なる。追従列と移動量の条件49400組（2〜20弾、閾値1/20/30/48、正速度1〜10、距離0〜64）。合計50696組。合成計算は実機試験件数ではない。

未確認：生存・退場の全状態での参照寿命、空欄@の実行時解決、next3の兄弟が他の効果を通じて変える状態、簡易側の全rush枝、原作ゲームの戦闘・描画・発音の動的比較。公開資料には原作DAT/EXE/素材や非公開データを含めない。

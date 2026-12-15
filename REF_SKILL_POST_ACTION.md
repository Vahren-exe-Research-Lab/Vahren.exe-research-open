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

## 技属性の頻度順監査 01–04：func=0・通常突撃・矩形基準（2026-12-15、STATIC/FILE/MODEL）

ver0.67 EVID-0283。既存の [戦闘エンジン](REF_SIMPLE_BATTLE_ENGINE.md) §29.1–2、§28、§41、[戦闘AI](REF_BATTLE_AI_MORALE.md) §Xを補足する。DATから参照される属性を使用定義数順に検査する初回。原作動作の全経路や外部実装の合格を意味しない。

### 01. func 未指定・非認識値は0、直接発動と連鎖生成は別

- 0x59994DはSkill+40hを0で初期化。ローダ0x59CAE7も0をセットしてから6文字列を照合する。sword=1 (0x59CB7A)、missile=2 (0x59CBAA)、heal=3 (0x59CBCB)、summon=4 (0x59CBE9)、charge=5 (0x59CC0C)、status=6 (0x59CC34)。どの名前にも一致しない側0x59CC32は+40hを書き換えず、倍率+200hへ1.0を保存する。親の継承値が見つからない場合の未指定はこの0枝であり、原作のmissile=2と同一のデータではない。継承後の未指定と、子ブロックの記述省略を区別する。
- Unit初期化0x573965–98は6を通常発動一覧から除外、5は最初の一件を+130hへ保存して通常一覧から外す。他の値は後段の重複検査へ進む。0x5739E4–0x573A38で1/2/3/4別の印を設定し、0にはこれらの印を設定しない。通常の技選択0x57C36D–76と簡易側0x545EC5–D2はfunc-1を符号なし0..3に限定する。したがって0が通常一覧に存在することと直接発動できることは別。
- 通常弾の子生成0x54DF0D–96と簡易0x55316C–217は4=召喚、3=回復を先に分け、それ以外は通常弾生成経路へ進む。0の構成部品はここで発生可能。連射更新0x5501D6も4を別扱いする。0を一律に禁止する実装も、全入口で2へ書き換える実装もこの区別を失う。特殊な全発動入口は別途確認。
- 経験値0x551EB5–0x551F2Bでは0は範囲外の共通枝0x551F16、1/2も同じ枝を使う。ここで0と2の経験値係数が必ず異なるとはしない。一方、上記のローダ倍率と直接発動資格は区別する。独自エンジンのenum番号を原作に合わせる必要はなく、変換境界で意味を保持する。

### 01b. 通常戦闘のcharge処理は通常技の反復ではない

簡易側は既出0x546A30。通常側は0x57AEBCで指示済み特殊技を先に試し、成功しなければ0x57AECA→0x57E1D0。局所入口は+130hあり、C0/D0>=0、近接目標+1E570hあり、溜め>=height、向きの環状差<=2（0x57E1D9–27C）。別途距離を比較しないが近接目標が必要。任意の遠方目標を渡せば使えるという意味ではない。

消費は0x57E282–BC、rush<=0なら0、正ならh=max(1,height), min(溜め,rush*h)-h。入口のheight比較は生値。0x57E2BEで+1E4A0hに元技能を保持し、slide=0なら係数1、非0ならslide×0.01（0x57E2C4–E2）。
- next（+9Ch非0）優先、なければnext2（+A8/AC）の一件抽選（0x57E2E6–0x57E37C）。両者なしなら0x57E31Bの移動仮想+80hへ。選択ありなら親next_first（+26Fh、0x59C340で格納）を検査し、非0時は子rush=0なら0x57E3BC→0x580280、非0なら0x57E3CF→0x54F720で発動したうえで移動入口0x57E3F9へ進む。next_first=0の枝は子技能を同仮想呼出しの引数へ渡す。移動中の子発火条件は引き続き別調査。
- 0x57E420–43Aは元技能damage>=0かつstrの種類非0のとき、近接目標+1E570hに直接0x550E70を一回呼ぶ。簡易側0x546B4B–53の対象+1E574hとは異なる。
- 0x57E445–4ADでpair_next（+E4h文字列、+F4h長さ）が非空なら解決し、子rushにより0x580280/0x54F720へ近接目標を渡す。その後0x57BE30を一回呼ぶ（0x57E490/4BC）。この局所入口には親rush回数だけ通常castを繰り返す処理はない。親rushは溜め消費、子rushは子発生数として分離する。MPや幻覚等については上位/下位呼出しを含む完全な不在証明をしない。

### 02. centerとd360の初期再配置：未確定だった抑止フラグの由来

- 0x59AF69のcenter印+2B8hと0x59AFDEのend印+2B9hを独立に読む。0x59B024–4Aでendならcenterを1にする。joint_skill=onかつcenter未検出では0x59F767もcenterを立てる。明示offを自動onにしない。
- 通常生成0x580394–BC / 簡易0x5480C7–EFの初期基準は center || arc/throw(+46h) || circle/swing(+49h) || d360(+3B1h)。真なら矩形中央、偽なら下端基準（0x5803D0–412、0x54810C–156）。後段でorigin・投射型等の座標選択があるため、この式を最終座標そのものとしない。
- 0x581214–2Cのd360初期再配置は、d360が非0、局所抑止フラグ[esp+1Ah]=0、かつcenter=0又はend=1で行う。フラグは0x5805FCで0、origin(+45h)と局所位置モード=1の条件下でランダム位置差を両起点へ加える0x5807ED–827で1、drop(+48h)の0x58082C–832でも1。簡易側の[esp+4Fh]は0x548338で0、0x5485F9/608で1、0x5490B5で検査する（既存§28.2の未確認事項の補足）。
- 再配置0x58123E–2A6/0x5490D2–140は直近発射元の矩形中央を取り、**生成済み弾矩形の高さの絶対値の整数半分**を画像角+118hの方向に加えて0x4A0000へ渡す。center=endだけでなくcenter=offのd360にもある。通常の進行角ではなく画像角を使う。originによる移動済みの起点を再配置で元へ戻したり、dropの位置を上書きしたりしない。
- 停止型homing更新0x54C5A4–664では、center印で所有者の中心/下端を分ける。offなら0x4C60F0で弾の下端を揃え、endなら画像角+118hへ半高さを加えて中央配置0x4C5EF0。fix/holdはその後の別のずれ補正。初期生成と毎更新を同じ式にしない。
### 03–04. h/wの未指定値とゼロ寸法

- Skillロード0x599C60=幅+1Ch、0x599CB6=高さ+20h。共通スカラ参照0x464847は数値初期値0、親探索を完了して該当値なしの枝0x464B4F–7Cはその数値を返す。この2項目をロードする範囲に32への既定置換は見られない。単純な未指定（親にもない）で0とし、画像の寸法による別処理がある場合を区別して追う。
- 通常生成0x5809C4–0x580A30はこの2値を渡す。簡易0x5487F0–0x54886Cも同様。通常/簡易の弾vtable +18hはいずれも0x455FA0。0x455FB2–C3は渡された左/上座標と幅/高さを加算して矩形4辺を保存する。下限32や1をこの関数では課さない。
- 非負の幅W、高さHで基準点(X,Y)に対し左=X-trunc(W/2)。中央基準なら上=Y-trunc(H/2)、下端基準なら上=Y-H。右=左+W、下=上+H。奇数寸法は整数丸めを含む。通常弾0x54C911–92Aのゼロ幅又はゼロ高は接触・相殺の検出経路を飛ばす。後のresizeで非0になれば別の更新で判定可能となる。初期ゼロ寸法を便宜的に32へ変えない。表示素材の大きさ・当たり矩形・d360探索用の最小幅を分ける。
- 参考：aのロード0x599D41–68では0以下を255にし、255超を255に制限する。これはaの順位に達した時点でalpha/resizeと合わせて再監査する。

### 監査分母と現在のカーソル

FILE（限定的な平坦ブロック/単一親上書き、全unit/class定義からskill/skill2/leader_skill/assist_skill/learn/breakの既知名を抽出、skillset.memberと9種類の連鎖キーを探索）：590 script DAT、16,554 skill定義、13,009到達候補。func 9,427（未検出3,582）、center 8,671（on 7,333、end 1,245、off 93）、h 8,395、w 8,386。breakを除く直接候補とskillset展開の2,491件にはfunc未検出3件。実際のロード順・全文法・イベントによる動的追加を完全に再現しない。170種類の字句属性中163種類がこの到達候補に現れるが、誤記・表示専用・未対応キーを含む。属性数はx86関数数ではない。

STATIC：期待命令106/106、ジャンプ表/仮想スロット15/15。MODEL：突撃入口成立19,520組のうち消費用heightの下限0/1モデル間で2,325組差。d360再配置12組中単純end-only式との差2組。矩形座標76,050組、合計95,582組。合成条件であり原作実機の不具合数ではない。

未確認：特殊入口・連鎖の全func分岐、通常突撃中の子の発火位置、数値の異常値、画像寸法と描画の別経路、実機同等性。次カーソルは頻度5位sortkey（既存のfkeyとの順序・同値順を精査）、6位hide_help、7位force_fire。公開資料に原作DAT/EXE/素材・非公開データを含めない。

## 技属性の追加照合：range/time/damage/a の活動時計と slide の予約経路（2026-12-15、STATIC / FILE / MODEL）

対象：ver0.67通常PE（EVID-0283）。x86局所命令、文字列参照、既存研究、限定DAT集計を照合した。実機・GPU・完全なロード順は未検証。頻度台帳のrange(11)、a(12)、time(13)、damage(14)、slide(10)を補足する。force_fire/far/check/range_minの既存研究（REF_BATTLE_AI_MORALE.md の2026-12-15追加解析、PR #80）と、REF_SIMPLE_BATTLE_ENGINE.md §41、44、49、54、57の既知事項を重複新発見としない。

### 1. range到達、接触停止、登録解除を分ける

ローダ0x59CE3F–5CはrangeをSkill+290、checkの存在を0x59CE7B–ACで調べ、存在するなら整数取得0x59CEAE–D0、なければrangeを採用0x59CED2–DD。明示check=0と省略は別。timeは0x59CF5D–98で+2B0、damageは0x59AA8C–C3で+24C。共通整数getterの未指定既定は0（0x464847）。個別の特殊文字列・継承全枝は未検証。

通常Missileの直進（初期speed非0、投射・drop・円/振り回し以外）の局所契約：
- 0x54C57C–8B等はSkillの初期speed(+2A0)で経路を選ぶ。現在speed(+E8)がresizeによって0になったことと停止型の選択を同一にしない。
- 活動更新番号nは+180を加算後、f=n-1は加算前。0x54C7B7–808で未マーク時に累積+100の整数化を使いrangeと比較する。累積を当更新で加算するより前に、>=rangeなら0x54C810–831でnext_last（条件付き1回）を発動し+F8を1にする。range>0の追加条件はない。range=0や負値はこの経路では初回比較から到達になる。円の半径検査・swingの角度・曲線終端は別。
- 0x54C838–84Cはabs(現在speed)を累積に加算。0x54C852–877はhoming2非0かつ増加後n<damageで累積を0へ戻す。既に到達マークを立てたことを取り消す処理ではない。既報の誘導角とは独立の射程時計。
- +F8が立っても通常の直進は直ちに登録解除しない。0x54C87B–8B4で停止側時計+1A4を先に1増やし、その値>=timeなら登録解除へ。未マークで飛翔する間はこのtime比較を通らない。マーク済みの通常直進は以後の累積加算を飛ばす一方、解除前の0x54C8B9–D9では活動nに対するnext_intervalを処理し得る。0x54C93D付近と0x54C99C–CA7Cのマーク検査で相殺・通常接触を抑止し、0x54CA7C–CAB3から移動側へ進む。画像頂点生成0x54D480には独立した待機/alphaゲートがある。
- 0x54DAE0–0x54DB55の通常命中はdamage>=0かつstr種別非0ならダメージ関数。next_interval=0かつnext_first偽なら命中対象を引数に後続を呼ぶ。next_lastを除外する比較はここにはない。onehitは+F8=1かつ+1A4=1000000、hard=0は+F8=1。通常の解除経路0x54C1EB–201は既にマークされた弾のnext_last再発火を抑止する。接触結果と後続、解除を一つの処理へ統合しない。

簡易SimpleMissile（0x552030）は冒頭+F8非0で削除一覧へ入り+6Cを0にする（0x55203F–A2）。通常直進相当は0x55234C–3BEで初期speedと型を検査し旧累積を比較、到達なら0x5523C0→0x5525BB（未マークnext_last）→0x5525D2（解除）。未到達ならabs(現在speed)を加算し0x5523E0以降の周期発火・接触へ進む。通常直進の到達後timeによる尾を同じ形では持たない。

衝突・地形・画面外・resize・特殊分岐なしの合成例：初期/現在速度2px/更新、range=6、time=4。活動更新1,2,3で旧累積0,2,4を検査し移動し、4で到達する。通常は4でnext_lastとマーク、停止側時計1、7で時計4となり解除。簡易は4で解除。range=0の直進は1回目の比較で到達する。これは局所時計モデルであり描画されたフレーム数の実測ではない。

### 2. 停止側のtime/damage/hardとnext_interval

通常の静止・付着枝0x54C728–78F、簡易停止枝0x5525A0–62Aでは、停止経過eの旧値>timeで期限へ（移動中マーク後の>=と異なる）。未期限ならeを1増加し、next_interval非0でe_newの剰余0なら後続を要求する。接触の候補条件は更新前fに対するhard非0かつf%hard=0 **又は** e_new=damage+1。hardが非0でも後者は有効。通常移動側0x54C8DB–911はf>=damageかつ(hard=0又はf%hard=0)、周期発火は活動nに依存。零寸法、抑制印、相殺、通常命中の個別ゲートは§41・54。damage<-1でも移動型の相殺経路は別に検査する。time未指定の整数0は無期限とは異なり、静止ならe=0から一回の停止側処理を許し次回期限。負timeもこの局所では無期限にならない。曲線・drop等の到着前後の時計は§47、49参照。

### 3. aと簡易戦闘のresize

初期aは0x599D41–68でa<=0又はa>255を255へ（既報）。通常0x54BD61–99のresize_aは整数加算を行い、下限、上限の順で制限。0x54D4A2–50Cは待機を先に検査し、線オブジェクトと表示印が有効なら0x5B2980へrayを渡す。その**後**0x54D511–15で弾画像alpha<=0を描画棄却する。従ってrayの色/alphaと弾画像のaは別、a=0を全演出停止や削除条件にしない。

簡易0x55211A–2D0は活動nのresize_interval剰余0を検査し、w(0x552137–1C3)、h(0x5521C3–25F)、s(0x55225F–2D0)を個別startより厳密に大きい時に更新。寸法はabs(現在辺長)+step+0.5を整数化し上下限へ、速度はdouble加算し上限/下限を検査。通常のreverse係数(+34C)もalpha更新(+360等)もこの局所更新器にはない。単純なresize_reverseの共通適用は通常/簡易のw/h/sを変え得る。簡易でのalphaや他の表示処理全体の不存在までは主張しない。

### 4. slideのcontext既定・予約経路・途中発火

ローダ0x59AB3A–71でslideをSkill+254、slide_speed(+258)の百分の一変換は既報。context 0x45B068–D3はunit_sword_slide=12、unit_charge_slide=13、unit_missile_slide=400を既定引数に読み、各値×0.01を0x879740/748/738へ格納する。これは固定4px/更新を全funcに使う仕様ではない。sword/chargeの速度は距離等から計算する枝0x57933C–3F5があり、slide_speed非0はこれらに倍率、他funcは速度を置換（0x5793F5–42C）。sword/chargeの距離係数全域は要追試。供給contextの明示値はFILEとエンジン既定を区別する。

通常missileの0x57EEE0–0x57EF3Eは目標方向にsigned slideで座標を用意し、移動仮想+80を呼ぶ。弾生成/連射予約はその後の0x57EF44–A9。通常Unitの特殊経路初期化0x579290–5CEは開始・目標と子技能(+1E49C)、stamp(+1E4AC)、homing由来印(+1E4B0)、経路指標(+186D4)、特殊経路印(+186D0)を記録。

通常missileの正の有効速度v、非負delay、有限の正距離Dの局所モデル：0x579479–499でD/vを0x5B6ED0（正値のceil）と整数化へ渡す。0x57949E–4C8でN=min(999,max(delay+1,ceil(D/v)+delay))、経路長+186D8=2*N。0x5794D1–5C9はx/yを増分（移動量/(N-delay)）で構成し、開始側0と末尾2N-1は原点、i=1..N-1と2N-1-iに同じ整数化座標を保存。delay前は原点、以後増分を足す。中央のN-1,Nが同じ値で、delay=0では端点が要求距離より短くなる合成例がある。極端なdelay/零除算、符号負速度、他funcの特殊係数はこのモデルの外。

0x5795E0–654は通常歩行経路ならUnit+214/+218/+21Cも更新するが、特殊経路では予約座標を0x4C60F0へ渡して表示矩形を配置し、この枝では同じ3値を書かない。0x579661–672で経路指標==Nのときのみ中央処理へ。0x579678–6C4の元技能time>0による0x4E1550要求と、0x5796D2–78Cの子技能のrush別の即時生成/連射予約はここにある。子の発火点・保存目標/原点への角度を選択する枝は0x5796D8–733と0x579735–78C。chargeのnext_firstで発火位置が変わる先行研究と結び付く。0x57978F–8A2はstamp非0で地形/占有補正、stamp>1では代替探索（既報§45.3）。成功時は占有・内部位置を更新し経路指標を末尾へ、失敗時は戻り経路を進める。0x5798A8–F9は指標を増加し満了で予約と印を解除する。通常slideの表示矩形・占有位置・経路指標を別に記録すべきである。簡易0x544FBA等の経路は別途検証し、同じ2Nの描画経路と断定しない。

### 5. 適用候補と検算（FILE/MODEL）

FILE：590 script DAT、平坦なskillブロック16,554件を単一親の辞書上書きで近似解決した全定義の集計（到達集合13,009とは別）。range記載8,576（0が1,245、-1が514）、time記載7,989（0が789）、damage記載6,582、a記載7,400（a=0かつresize_a記載98）、slide記載8,512、slide_delay記載46、slide_stamp記載144。直進候補（movetypeの未指定/normal/@/offを字句上選択、speedを非零整数と限定）3,568のうちrangeが未指定又は整数0以下350、timeが正整数689。reverse非零の整数かつw/h/s系の非零整数変更量を持つ350。単なる指定数であって実行数、不具合数、原作の確定した継承後の値ではない。

MODEL：ゲームコードを実行する代わりではなく、上記局所命令を転記した算術モデルの有限入力を検査した。移動range/time 8,712組（range -1..64、速度の絶対値0.25..4の6候補、time -1..20）、通常/簡易の解除更新差7,524。停止側接触ゲート119,808組（f/e 0..31、hard 0..8、damage -3..9）、hard非0時に等値枝を捨てる式との差1,670。resizeの周期・符号46,080組（interval 1..8、start 0..7、reverse 0..8、n 1..80）、通常/簡易の符号差6,067。正方向の1次元slideの予約経路3,520組（D 1..64、速度5候補、delay 0..10）は左右対称な配列の式と逐次構成が一致、中央座標が要求終点と異なる256組。計178,120組を算術検査。これは原作命令エミュレーション・画面検証・実ゲームでの不具合数ではない。

残件：原作実機の画像/接触/解除トレース、他の移動型、地形と壁・死亡した術者・相殺・負の特殊値の全枝、簡易slideの詳細、timeの他funcでの意味、通常/簡易のアクション時計と座標変換。台帳は他の監査作業と競合しないよう本節では変更しない。原本・素材・私的識別情報は掲載しない。

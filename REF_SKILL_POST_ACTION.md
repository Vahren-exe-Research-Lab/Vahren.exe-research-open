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

**通常直進子の初期矩形（ver0.67、STATIC・局所命令実行）**。上表の「子に渡す目標」と、生成直後の矩形の基準は別。0x54E001–08 では子の技能、親弾、現在の目標、0 を引数として 0x580280 に入る。以下は親角あり、散布・origin・特殊移動なしの経路。

- 0x580394–412 で親矩形の中央を保存する。0x58042E–44C の浮動小数点比較で、有限な速度が非0なら局所モード0、0なら1。親角から計算した照準点があっても、モード0では 0x5809BA→0x5809F7–A30 で親矩形から子の生成矩形を組み立てる。正速・負速に共通。center または d360 有効なら親の中央から子の幅・高さの半分をそれぞれ引く。両方無効なら親の下端中央から半幅と高さを引く。正の奇数寸法の半分は切り捨て。
- 速度0・目標ありでは 0x58053A、0x5809C4–F5 を通り、射程内かつ +24Ch が −3 でない今回の条件では目標の中央または下端中央に置く。この結果を +24Ch=−3 の射程端配置、目標なしの静止子、後段の d360 再配置に拡張しない。
- 追試は 0x580394 から 0x580A30 の生成呼出直前まで。親矩形の中心 (100,100)、幅24、高さ40/41、子幅26/27、高さ20/21、目標中心 (122,106)、目標高28、射程80、親角0。center・d360・子 joint_skill の各印を独立に0/1、wave型を0/1/2とした。速度 −4, −0.01, 0.01, 25 では目標あり/なしの1,536条件、速度0では目標あり192条件で生成引数の左上と寸法が上記に一致。技能読込時の印の連動や連鎖選択はこの試験に含めず、実戦での全組合せの到達可能性、後続の動きや命中は未判定。

**静止連結での射程端の整数化（ver0.67、STATIC・局所命令実行）**。上記の除外条件 +24Ch=−3 のうち、親角ポインタあり、静止・中心基準、散布・origin・特殊移動なしの経路を追った。0x580837–48 で親角 θ を読み、0x5808B5–CA で局所モード1と +24Ch=−3 を検査する。0x5808CC–925 は射程 R の変位を成分ごとに +0.5 後に0方向へ整数化し、縦成分はその後で符号反転して発射元へ加算する。0x58094D 以降の再計算も経た生成矩形の左上を比較した。

- 追試は 0x580394 から 0x580A30 の呼出直前まで。幅と高さが0の親子、発射元 (100,100)、子は joint_skill 印あり、速度0、+24Ch=−3。目標なしまたは目標中心 (122,106)、親角 45°・135°・225°・315°、射程1～128の整数を組み合わせた1,024条件。変位はすべて `(trunc(−sin θ × R + 0.5), −trunc(cos θ × R + 0.5))` と一致した。trunc は0方向への切り捨て。
- 射程40では順に (−27,−28)、(−27,27)、(28,27)、(28,−28)。同一角で各段の生成位置をそのまま次の発射元としたモデルでは、135°を8段で (−216,216) となる。一度に射程320の変位を計算する場合とは区別する。この試験は後段での角度変更、親の移動、命中、他の角度の半整数境界を検証していない。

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

#### 3 補足：標的が倒れた後の通常誘導（ver0.67、2026-12-27、静的）

- 移動する直進弾の通常誘導（homing≠0、`0x54CE5D` 以降）は、倒れた標的（homing が負なら撃ち手）の矩形中心を読み続ける。移動量は `0x54CFD2–E7` の「中心までの距離と現在速度の小さい方」。
- ここから、wave の角度の加算や follow がなければ、弾は倒れた地点へ向きを変え（旋回上限の範囲で）、中心に達すると移動量が0になると読める。再照準はこの局所にない。射程の時計は別に進む。
- 倒れた個体は占有・空間区画の候補から外れるので、その個体には当たらない。同じ地点の別の敵は別の判定になる。
- homing2 単独の枝（§28.1a）には適用しない。
- 未確認：原作実機での弾の位置と消滅、後続の生成位置、退却した相手の扱い。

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

#### 0.67 通常戦闘での突撃の子生成時刻（DYNAMIC）

上記 [0x57E1D0](reference/symbols/0057E1D0.md) と 0x579290 の予約経路の補足。検証用戦闘で、突撃の入口による最初の正の被害を確認した12条件を各1回集計した。入口の被害記録を F=0 とし、同戦闘の生成記録から対応する next と pair_next の最初の生成フレーム、位置記録から術者の F=0 に対する変位を読んだ。条件は技能定義の継承を解決して分類した。表の各行の値は該当する全条件で一致。F は通常戦闘の更新単位。

|slide_speed|next_first|条件数|pair_next|next|
|---|---|---:|---:|---:|
|指定なし|なし|7|0F|+9F|
|400|なし|3|0F|+2F|
|1000|なし|1|0F|+2F|
|1|あり|1|0F|0F|

- 既定の7件では +1F まで始点、+8F と +9F で同じ位置（始点からの距離 34.44〜35.34 px）、+16F に始点を再観測。高速の4件は +1F、+2F とも変位ゼロで、+2F に後続が発生した。変位の有無だけでは発動を判別できない。
- **MODEL**　通常の移動予約で既報の係数 0.13、4、10、遅延ゼロから片道の長さ N はそれぞれ 8、1、1。next_first なしの11件では後続の時刻は N+1 に一致した。pair_next は同じ条件でも待たなかった。
- **未確認**　戦闘中の親子ポインタを追跡していないため、子の対応は識別名と時刻による。発火判定の内部命令、同一フレーム内の全処理順、別の係数・遅延・着地妨害、入口の正の被害を欠く場合、簡易戦闘への一般化は未確認。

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

## 技属性の頻度順監査：slide・range・time・damage・d360・speed・next3（2026-12-15、STATIC/FILE/MODEL）

対象は提供された ver0.67 の Vahren.exe（公開証拠ID EVID-0283）。添付ZIP内の実行ファイルと今回の解析用バイト列を照合し、objdump の x86 命令と文字列を確認した。既存の [戦闘エンジン](REF_SIMPLE_BATTLE_ENGINE.md) §26.3.1、§30、§37、§41、§45、§47、§49、§54、§57 と本書の連鎖・突撃・矩形監査を照合。以下では新たな時計・速度・発火位置を主に記録し、既知の幾何・連鎖規則は再確認として区別する。他版や特殊移動型まで同一とは断定しない。

### 1. slide：技の種類による速度・往復経路・中間発火

- 読込0x59AB71でslideはSkill+254h、0x59ABCEでslide_speed×0.01は+258h、0x59AC25でslide_delayは+260h。contextの0x45B068–D3は unit_sword_slide（既定12）、unit_charge_slide（13）、unit_missile_slide（400）を各0.01倍して別のdoubleに保存する。添付版contextの直接値は12/13/300。既定値は作品側設定を上書きするための固定値ではない。
- 通常の移動予約0x579290–5CE。関数番号1（sword）、5（charge）では、0x57933C–3F1で距離に基づく速度を算出する。入力2点の距離d、呼出側倍率m、半径フィールドR=Unit+228hについて、有限・非負、整数オーバーフローなしの局所式は、swordならL=min(d*m,R+(R>>1))、chargeならL=min(d*m,2R)を求め、m>1ならLにさらにmを掛ける。速度はLにそれぞれcontextの係数を掛けた値。0x5793F5–42Cではslide_speed非0なら種類1/5の実効距離に掛け、context係数を置換する（2026-12-16追補参照）。他の種類はunit_missile_slideを既定の速度とし、非0のslide_speedで速度そのものを置換する。種類6（status）を倍率側に入れない。§26.3.1の「既定の速さ」は一律4px/更新を意味しない。
- swordの呼出側0x57E8A2–CAはslide=0なら0.75、非0ならslide×0.01を倍率として渡す。charge側0x57E2BE–E2は0なら1（既存突撃監査）。一方、通常射撃の0x57EEE0–0x57EF3Eと簡易射撃0x5471AC–206は符号付きslideによる位置指定と移動予約を行い、その後の発射分岐に進む（0x57EF44/0x547210）。全技でslideを符号付きpx距離として一律扱うものではない。
- 通常側0x579434、0x579491–4CBで予約の半分の長さNを計算し、Unit+186D8hに2*Nを保存。入力が有限、実効距離D>=0、速度v>0、delay>=0の範囲では N=min(999,max(delay+1,ceil(D/v)+delay))。0x57950A–53Eでは待機部分、0x579540–57Dでは整数化された座標を前後の対応する経路スロットに設定。0x57959C–5C2で始端・終端を起点にする。中央スロットは往路側の末尾と対称になる。単純に毎フレーム固定速度で目的点へスナップするモデルとは異なる。丸めを含む中央の厳密な位置は動的比較が必要。
- 通常0x5795E0–8A8は経路番号で位置を更新し、0x57966Cで経路の半分に到達したことを検査。保留中の演出（+1E4A0h）がありtime>0なら0x5796B2で処理、保留中の子技能（+1E49Ch）があればrush有無に応じて0x579713/72B/770/787で生成する。元技能のhomingの非0フラグによって、元位置から導いた角度と保持位置の引数を分ける。その後slide_stamp着地分岐0x57978F–8A8。先の突撃監査で保留した「移動中の子発火」の具体位置。子の発動を常に最初に移さない。
- 簡易側0x544F80–0x5450A2は2点距離×倍率を作り、1/5のcontext係数とslide_speedの倍率を適用する。上記通常側の半径制限と同じ計算とは限らない。0x545067–8Dでは正の有限比に対してNを1..99に制限し、2*Nを保存。通常側と異なりこの局所関数には+260hのdelay加算や整数座標列を組み立てるループがない。簡易更新0x5457A1–5814には中央での着地・占有処理がある。これらの配列上限は旧エンジンの実装制約であり、新規エンジンに無条件の固定制限を課す根拠としない。
- slide_stampのon=1と整数探索（§45.3）は既出。予約された移動、実座標、技の発火、着地探索の各結果を別々に検証する。

#### 追補　通常戦闘の剣の相手と実測した往復（0.67）

静的確認。通常の剣の入口 0x57E690 で使う相手は近接候補 Unit+1E570h。0x57E69A–6BE で術者と相手の矩形の左右中点と下端を取り、通常の直接被害分岐 0x57E7D8–E0 でも同じ候補を渡す。0x57E8A2–CA の倍率を用いる。次の部品があり +26Fh（next_first）が非ゼロの経路では 0x57E999–9CB の分岐から部品を先に処理し、0x57EA84–99 で仮想 +80h に移動を渡す。幻覚による照準変更は別扱い。

実機記録の再集計。二者での通常戦闘で剣の入口を指定した161試行のうち、その入口の被害記録あり117、初回の被害記録を0Fとして2Nコマ後まで両者の位置が連続するもの115。同じ入口の別条件を含む試行数で、技の種類数とは異なる。全て next_first 有効、slide_delay の指定なし。

- 0Fの術者画像中心に術者矩形の半高を足した点と、被害矩形の下端中点から距離 d を推定。R は定義の継承をたどった術者半径。上記の式で距離 L を計算し、正の指定値で N = ceil(100 / slide_speed) とした。
- 0Fの術者中心からの変位の大きさを比較。1〜2Nコマ目の i について L × min(i−1, 2N−i) / N との差が毎コマ1.5px以内で、かつ i と 2N+1−i の平面座標が全て一致した試行を下表の合致とした。1.5px はこの集計の許容差。

|slide_speed|片道 N|合致 / 比較可能|
|---:|---:|---:|
|13|8|90 / 105|
|16|7|7 / 7|
|24|5|1 / 1|
|1000|1|2 / 2|

例えば R=20、slide=100、d が30px以上なら L=30。13の場合の理論上の頂点は 30×7/8=26.25px で、実際に8Fと9Fで同位置、16Fで始点に戻る例がある。1000の場合は1Fも2Fも始点のまま。残る15試行は5試行で術者が動かず、10試行は座標が非対称。同じ技でも次回は往復する例がある。通常移動、通行可否、別の発動との競合、記録時点の影響は未分離。予約配列自体を読んだ測定ではなく、移動方向、命中保証、全例への適用まで確定しない。

### 2. range と time：移動量、射程到達状態、消滅を区別する

Skill+290hにrange（0x59CE5C）、+294hにcheck（0x59CEDD、check未検出ならrange）、+2B0hにtime（0x59CF98）。rangeは発動可否のcheckとは別。原作の符号付き値を読んでいるため、読み込み段階で負値を一律に0へ変換する根拠はない。

**0.67 STATIC・指定した親が未登録の場合。** 0x59CF5D–90 は skill の time を 0x4647D0 で取得し、返り値の +20h を 0x59CF98 で Skill+2B0h に格納する。探索先の定義に time がなく、super の名前は空でなくても、0x464B2C の同型表検索が終端を返すと 0x464B35–38 から 0x464B4F に分岐する。0x464847 で初期化した数値0を 0x464B73–7C で返すため、この経路でも time は0になる。親自体の指定がない場合と同じ戻り先である。探索上限は [継承の解説](REF_SIMPLE_BATTLE_ENGINE.md) にある 0x464B46 の比較を参照。ここで確認したのは登録済みの子の数値取得に限る。親を解決できない定義の登録可否や戦闘での発生は未確認。

通常の直進系で、停止型・曲線型・swingその他の特殊枝を除いた経路：
1. 0x54C57CでSkillの基準speedが非0なら移動型へ。0x54C808–831は整数化した更新前の累積移動量とrangeを符号付き比較し、以上なら+F8hを立てる。この比較にはrange>0の追加条件がない。next_lastがあり既に+F8hでなければ、その遷移時に0x54C82Dから子生成を呼ぶ。
2. 0x54C838–84Cでは現在速度の絶対値を+100hの累積へ加える。新規の関連条件：0x54C852–871はhoming2（Skill+1E0h、ローダ0x59B412–427）の非0かつ更新後の活動番号n<damageなら累積を0にする。通常のdamage遅延だけではこのリセットを通らない。homing2の向き更新0x54D028–139は別の遅延/到達ラッチも検査する。
3. 射程到達等で+F8hを立てた後は0x54C7C0–879で射程・累積更新を迂回し、0x54C88Cで停止側経過+1A4hを加算。0x54C8A3–A9は新経過>=timeなら除去側へ。ここでのtimeは飛行開始からの一律寿命ではない。0x54C8B9–D9に到達すればnext_intervalを更新後の活動番号nで判定する。さらに0x54C99Cの接触除外から0x54CA7C–95の座標更新入口へ進み得る。**+F8hは新規接触を止める状態であり、この印単独で座標が停止することを意味しない。**
4. 位置更新前に相殺とユニット接触がある（0x54C93D–54CA7C）。単体0x54C9EF、複数0x54CA5Eの0x54DAE0呼出と、後段0x54D3FAの位置更新を区別する。この通常直進系に対して移動後の座標だけを使うと検出順がずれる。

停止型のtimeは別の境界：0x54C734–3Aは旧経過<=timeなら継続し、0x54C749で1加算。0x54C75Cのnext_intervalはこの停止側経過を用いる。time=0を無期限扱いしない。移動型の>=と停止型の>の比較を混同しない。既存§11.4/§41を補足する。drop/throw/arc/circle/swingの時計、地形、場外除去、相殺、初回・末尾発火は各個別の既存節と合わせて読む。

例（他の効果・衝突・場外条件なし、整数速度10、range100、time3）：局所モデルでは第11更新で射程到達状態へ遷移し、第13更新で除去。射程到達フレームから残存時間を数える。このモデルはその間の描画位置を予測するものではない。

#### 0.67 通常戦闘の周期連鎖で後続が生まれる位置

**実機記録の再集計**　上記 0x54C8B9–D9 の周期判定と 0x54D3FA の位置更新の順序を、直進する中継の生成時刻と後続の生成矩形で照合した。術者を記録したフレームから300フレーム後まで、各矩形の左右・上下の中点を取り、最初の術者中心からの距離を計算した。距離は画面拡大前の px。親子の個体対応を推定せず、親ごとの予測をフレーム・距離帯別に合算し、後続の実測件数と比較した。

- 速度換算値60、射程1200、`next_interval=3` の4例。中継の発生距離は99.6～100.2。中継の発生から3、6、9、12、15、18フレーム後、距離約220、400、580、760、940、1120に後続を置く予測に対し、各距離の±2以内で全フレームの件数が一致した。例別の中継数と後続数は36→216、36→216、12→72、24→144。記録内の中継数には同時発生や複数回の発動も含み得る。
- 速度換算値40、射程1000、`next_interval=1` の1例。中継は術者中心に発生。次のフレームの距離0から毎フレーム約40ずつ進み、25フレーム後の距離959.4まで25件。後続の種類は発生順に2件、2件、21件の3群に分かれた。

**位置の解釈**　中継の生成を0、更新を1始まりの n とすると、周期に該当する更新の距離は「初期距離＋(n−1)×速度」で説明できる。例えば速度60、周期3では最初の後続が中継から約120先に生まれ、以後の間隔は約180になる。この例で移動後の距離を使うと最初から60先にずれる。測ったのは生成矩形であり、同じ距離にいる対象への命中、画面に描かれるタイミング、他の移動型や簡易戦闘での成立は未確認。

##### 周期中継に隣接する静止中継と、後続の再接触

**0.67 通常戦闘・実機記録**　上の速度60の4例では、直進中継と並行して静止中継も生成された。術者から約100pxの起点ごとに、`rush=3`、`rush_degree=90`、`next_order` 有効、`next2` が3候補の静止中継を調べた。起点から中央の前方、左右の直角方向にそれぞれ射程分進めると、射程44なら術者からの距離は約144と109、射程88なら約188と133になる。各例の最初の3点の実測は次の通り。中央の後続は親と同じ座標で発生した。これはこの構成の初期配置であり、静止弾全般を射程端へ置く根拠にはならない。

| 例（上の記載順） | 射程 | 1点目 | 中央 | 3点目 |
| --- | ---: | ---: | ---: | ---: |
| 1 | 44 | 108.6 | 143.6 | 109.9 |
| 2 | 88 | 133.0 | 187.9 | 133.3 |
| 3 | 44 | 108.9 | 143.9 | 110.2 |
| 4 | 88 | 132.8 | 187.6 | 133.2 |

**例1の接触**　直進中継から生成された静止範囲216個は、すべて生成時100×200、6フレーム後の除去時136×200。設定は `time=4`、`hard=4`、幅変化は毎回+6。術者の記録フレームを0としたとき、この部品の被害処理は101から149まで4フレームごとに発生。最初と最後は3件ずつ、中間11回は6件ずつ、計72件だった。

**照合モデル**　0x54C734–78F の旧経過による期限と接触周期、0x54BBD3 以降の寸法更新を組み合わせると、生成後1・5更新目が探索対象で、幅は106・130。いずれも高さと幅の整数比が2未満のため、0x4E6509–659E の分割をしない矩形として扱った。各生成中心にその矩形を置き、同フレームの標的中心と画像高さ128から足元を求めて、0x571B00・0x4B7840 に従う正方形との厳密な重なりを数えた。半径を16、20、24、30、40、45、50、60とした各試行でフレームごとの被害処理件数と一致。1更新目だけを検査する対照ではいずれも36件に減った。半径は実測から一意に定まらず、小型の静止標的に当たらない隙間が生じるかはこの実戦からは特定できない。

##### 生成時の矩形と同じフレーム内の初期再配置を分ける

0.67 通常戦闘の実測。上記の生成中心は弾の登録時点。登録後、同フレームの位置一覧でも同じ中心になるとは限らない。例えば例1の射程44の中央の後続は登録時に親中心と一致し、同フレーム内の位置一覧でさらに前へ横23・上7px動いていた（高さ48）。一方、幅・高さとも0の直進中継は登録時と同じ位置だった。0x581214–2A6 の `d360` 初期再配置と整合する。直進中継の後続が生まれる距離と、演出用の後続が最初に描かれる位置を混同しない。

**固定角と接触終了の併用**　別の7部品について、`onehit`、`d360` が有効、`center` は無指定、`joint_skill` は無効、`rush_degree=60`、同時発射、速度換算値8、射程40、`time=4` の組合せを集計した。すべて通常戦闘。生成と同じフレームの位置一覧を弾の識別子で結び付け、登録時の矩形中心からの距離を計算した。方向差は同じ発射組で登録順が隣り合う弾について、画面右を0度、下を正として測定。短い変位を整数座標から測るため、角度にばらつきがある。

| 発射数 | 高さ | 計測弾数 | 初期変位の長さ（px） | 隣接差の平均 | 生成後9で除去 | 生成後2～6で除去 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 6 | 24 | 420 | 10.0～12.4 | −58.8度（350組） | 180 | 240 |
| 2 | 32 | 336 | 14.3～16.5 | −60.0度（168組） | 322 | 14 |

生成時の移動量は速度8より半高さ12・16に近い。発射順の角度差は 0x550223–288 の固定間隔に対応する。早期除去254個は、記録と部品種ごとに除去の1フレーム前に同数の被害処理があった。9で除去された502個は、5更新で40進み、次の更新から停止経過を数えて4回目で除去するモデルと一致。除去時の登録中心からの距離は高さ24で73.6～75.9、32で77.5～80.3pxだった。停止印が立った後も座標更新が続く説明と整合する。被害処理と除去の個体対応や実際の画面合成は未確認。

**射程付きの静止放射との対照**　同じ0.67通常戦闘の別記録2件で、速度0、射程20、高さ48、`d360` 有効、`center` 無指定、発射角と連射角に乱数を用いる部品を比較した。各13個が最初の生成から2フレームごとに24フレーム後まで発生。同じ連鎖で最初の生成と同時刻に登録された他の4種類が同じ中心を持つので、その点を基準にした。26個の登録矩形中心は基準から18.4～20.4px、各生成と同じフレームの位置一覧では22.8～24.4pxだった。登録中心から一覧位置への変位自体は4.0～43.2px。登録位置へ一定の半高さ24を足すモデルには合わず、直近の発射元を基準に半高さ分を置き直す解釈に合う。乱数列や、別途標的を指定したときの優先順は未確認。

#### 固定角と乱数幅を同時指定した連射の実測

0.67 通常戦闘。上の初期再配置を使って、[通常戦闘の固定角と乱数幅](REF_SIMPLE_BATTLE_ENGINE.md)（0x550223–288、0x55028D–305）を実戦で照合した。角度は画面右を0度、下を正とし、差は−180度から180度の範囲に換算。

- 固定角40、乱数幅200、9個同時発射、開始角の乱数指定なし。静止中継の生成から82フレーム後に、順に選ばれる高さ64の後続が9個同時に発生した。2組18個について、後続の登録矩形中心から同じフレームの位置一覧への変位が30.6～32.4px。各組内の登録順で隣り合う方向差16組は−42.9～−37.9度だった。角度は整数座標からの推定。固定角に大きなばらつきが重なる形は見られなかった。
- 対照は固定角なし、乱数幅130、開始角の乱数指定なしの16個同時発射。3組48個について生成と同じフレームと3フレーム後の間に約100px進んだ方向を計算した。各組の角度の最小値～最大値は−76.1～17.0、−92.3～21.9、−88.8～37.2度。基準方向が異なり得るので組同士の絶対角を比較しない。組内ではそれぞれ93.1、114.2、126.0度の広がりがあった。

前者は固定角の分岐が優先される静的解析と整合する。後者で観測した広がりから、抽選端点、分布、乱数の消費回数までは決められない。開始角にも乱数がある場合と簡易戦闘はこの比較に含めていない。

#### 0.67 通常戦闘での onehit と除去の順序

**0.67 通常戦闘での接触連鎖と初期位置（STATIC・局所命令実行）**。0x54DAE0 の接触関数では、+274h と +26Fh がともに0なら 0x54DB1B–23 で後続生成を呼ぶ。呼出しから戻って 0x54DB25–3C で初めて onehit 印（技能+1CCh）による親の停止印と停止経過の更新を行う。onehit を理由に、生成する移動子を接触相手の中心に再配置する処理はこの局所にはない。

親の初期矩形と子の初期矩形を次の三つの局所試験で区別した。各試験の間は位置だけを引き継いだモデルであり、実戦の通し再生ではない。

1. 0x581214–0x5812A6。発射元中心 (100,100)、幅38・高さ94、d360 と center=end 有効、再配置抑止印なし。再配置呼出直前の中心変位は画像角 0°、90°、180°、270°の順に (0,−47)、(−46,0)、(0,46)、(47,0)。正負の変位を対称に丸めない。
2. 0x580394–0x580A30。これを発射元にする直進子を想定し、親中心をローカルの (100,100) に置き直し、目標中心を (122,106)、親角あり、子は中心基準、d360・onehit 有効、幅と高さ18、速度と射程24、散布なし。0～359°の整数360方向で、初期矩形の左上は (91,91)。親中心と同じ点から始まる。
3. 0x4E5AB5–0x4E5B4F は通常矩形を先に保存し、回転分割に使う幅と高さを32以上にしても比が2未満、+4Ah=0なら分割せずその矩形を使う。0x4E5F31–0x4E5FC6 の局所重なり判定では、半径8の足元中心と18角の中心が同じ高さのとき、横差16は重なり、17では重ならない。第1段の中心変位を第2段の発生点に使うモデルで、元の発射点と同じX、矩形中心Y差 0, −32, 32, 64、高さ32・半径8の4体を固定し、画像角 −170～−10°の整数161方向を検査。少なくとも1体とこの段で重なるのは11方向。真右では元の1体に戻らず、発生点に別の足元を置けば重なる。これは配置を変えた幾何比較で、抽選確率、候補収集、陣営、命中後の被害、実戦の連鎖回数は含めない。


**実戦記録の再集計**　`onehit`（0x59B7C9–808、技能+1CCh）の接触側の終了処理 0x54DB25 付近と、前記の周期判定を照合した。時刻は各部品の生成を0としたフレーム差。静止部品では生成・除去を個体と生成時刻で対応させ、被害処理は同じ部品種とフレームごとの件数で集計した。被害処理から個体を直接特定したものではない。

- `time=60`、`hard=3` の静止した回転・拡大部品は3記録で9、1、24個。全34個に除去を記録。被害処理は生成後1、4、7、…、40の周期に合う時刻に計34件。被害処理の各フレームの件数が、その次のフレームの除去件数と部品種ごとに一致した。最終探索機会の61更新目まで残ったものはなかった。
- `time=0`、`hard=1` の静止部品3個でも、生成後1で被害処理、2で除去。時間0でも最初の接触を確認できた。
- `time=10000`、`hard=10` の静止範囲5個のうち、記録内で除去まで観測した1個に対応する被害処理は生成後251、除去は252。残り4個の終端は不明。

**周期で後続を出しながら術者へ戻る移動部品**　`onehit`、`next_last`、`next_interval`、術者への追尾を併用。個々の親の生成から除去までに、後続の生成記録がその親を参照した時刻を数えた。生成・除去がそろった8個の結果は次の通り。

| 周期 | 親の数 | 除去時刻 | 各親の生成回数 | 1回の後続数 |
| ---: | ---: | ---: | ---: | ---: |
| 5 | 2 | 114 | 22 | 2 |
| 5 | 2 | 104 | 20 | 2 |
| 3 | 1 | 64 | 21 | 3 |
| 3 | 1 | 66 | 21 | 3 |
| 3 | 2 | 68 | 22 | 3 |

全件で最初は周期と同じ時刻、以後はその倍数で、除去時刻より前まで。除去が66の例では63が最後。親が除去された時刻に追加の後続は見られなかった。114の2個は `time=23`。生成後23を過ぎても周期生成が続いており、飛行開始から23で終了する説明には合わない。移動部品では被害処理の記録がなく、接触が除去原因だったか、接触フラグがどの時刻に立ったかはこの計測から特定できない。

### 3. damage：HP処理と接触資格と更新番号

読込0x59AAC3はSkill+24Chへ整数を保存。§41の通常更新を再確認した。活動経過+180hの旧値fと新値n=f+1、停止側経過+1A4hは区別する。
- 移動直進型の接触機会は旧f>=damageかつ（hard=0又はf%hard=0）（0x54C8DB–90C）。停止型はhard!=0かつ旧f%hard=0という周期条件、又は新しい停止経過=damage+1という条件（0x54BBB4–CE、0x54C76A–8F）。初期から停止している通常例なら後者はf=damage。hardが非0でもこの単発条件を消さない。
- 上記に矩形非ゼロ・+F8h等の共通ゲートがある。damage>=-1なら接触候補処理へ進めるが、-1はHP等の通常ダメージ処理なし。damage<-1はユニット接触の局所枝を抑止し、相殺まで常に抑止するわけではない（相殺は先行）。0x54DAE7–54DB09はdamage>=0かつstr種別非0で初めて数値ダメージへ進み、その後の連鎖条件とは別。str未指定であることだけからdamage=-2へ書き換えない。
- next_lastの設定を理由に接触時の子発火を抑止する処理ではない（0x54DB09–23）。接触・射程到達・時間切れ・相殺の各終了原因と、実接触引数を区別する。

### 4. d360：表示回転、矩形基準、衝突用形状を分ける（既存§30.2/§39/§57の再確認）

0x59D4E4でd360印+3B1h、direct=rollも0x59D5A4で立てる。0x59D5AB–D3では+3B1hが非0なら方向別画像の+3B0hを0にする。d360とdirect=onを同時に別々の方向切替として適用しない。表示生成0x54D521–52Dはd360でないと通常矩形、回転側0x54D5C1–C8は画像角+118hとd360_adjを加える。移動方向+108hと画像角を独立に保持。回転弾の接触は既出0x4E5860/0x4E6110の形状分割・支点・候補探索を参照。単に画像だけを回転して矩形当たりを軸平行のままにしない。§57のcenter/end・特殊生成抑止フラグも同時に確認する。

### 5. speed：DAT単位、基準値と変動値、符号

0x59AE88–8EはDAT整数speed×0.01をSkill+2A0hに保存。0x548E27/33は弾の+E8h（現在速度）と+F0h（基準速度）に初期値を保存。通常の0x54C57Cおよび0x54CA82–95の移動型選択はSkillのspeed、実際の移動量計算0x54D1A7/1C2は現在速度を読む。resizeで現在速度が0になっても型判定が自動的に停止型へ切り替わるわけではない。初期速度0からの加速も同様に個別確認する。累積射程には絶対値を用いるが、座標差の積算には符号付き値を用いる。0x54D3B6–3FAの整数座標化と小数余りの保持を含めて比較する。曲線・誘導・dropの負速度等は§47/§49/§51の個別式を使用し、この直進系の式を全型へ流用しない。

### 6. next3：全部生成の意味と選択の優先順位（既存§37.4/§45/§54の再確認）

0x54DCA0以下は毎反復で優先順位を評価する。接触引数がNULLかつnext4名があればその分岐、次にnext3の一覧、next単一、next2の1候補。0x54DD37のnext3は28byte刻み、0x54E041–73はnext3の件数を使った反復境界。next_orderをnext3全体の1件選択に流用しない。next3とnext4併存時に初期引数がNULLで、途中で引数を書き換えない合成例ではnext4をnext3件数分選び直す。next3の兄弟間で接触引数が変わる場合は既出§54および本書「連鎖部品の可変目標引数」を参照。重複候補と数付き記法の展開を保持する。名前解決失敗、召喚上限等でディスパッチ全体から抜ける枝もあるため、全要素が必ず生成されるとはしない。

### 7. 今回の範囲と再現用合成条件

FILE：595個の.dat拡張子メンバーをCP932置換で読込み、ブロックコメント・行コメントを除去し、限定的なskillブロックと行頭属性を数えた。継承や実行時の値ではなく直接代入行。既存の到達候補13009定義・使用頻度集計とは異なる分母。
| 属性 | skill内の直接行数 | 参考 |
|---|---:|---|
| slide | 249 | 0:34、負整数:63 |
| range | 3700 | 0:284、負整数:63 |
| time | 4053 | 0:144、負整数:137 |
| damage | 3202 | -3:2564、-2:256、-1:30、off:27 |
| d360 | 2732 | on:2638、off:91、@:3 |
| speed | 2946 | 0:181、負整数:215 |
| next3 | 4784 | 全体が@:263 |

slide_speed 156、slide_delay 28、slide_stamp 88、homing2 11行。全ての継承・テンプレート・イベント・文字列リテラル・空欄の実行時解釈を再現した集計ではない。

STATIC：上記領域の期待命令76/76をobjdumpテキストでアドレス別・オペランド別に照合。MODEL：以下は原作の局所条件と、単純化した対照モデルの計算であって、原作/他エンジンの実機実行ではない。
- 移動型の除去時計：range=0..30、time=0..7、整数速度1..10、2480組。前述の状態遷移を逐次評価し、閉形式 ceil(range/speed)+max(1,time)と照合。移動後range到達又は活動番号>timeで除去し、range=0を無制限とする対照モデルとは2470組で除去更新が異なる。衝突、特殊枝、場外なし。
- 初期から停止の接触ゲート：f=0..15、time=-1..7、damage=-3..7、hard=0..5、9504組。旧経過<=timeとORゲートを、負time無期限・新経過<=time・hardと単発の択一ゲートの対照と比較し615組で異なる。接触済み状態・形状・補助削除処理は除外。
- 次部品選択：nextの有無相当0..2、next2/3各0..2件、next4・接触引数有無・next_order各2状態、216組。一件抽選は添字0、引数変化・名前失敗等なし。全リスト走査・next_orderを全リストに適用する対照とは190組で選択列が異なる。
- slide時計：距離1/8/16/32/64/128/300/1000/4000、速度0.5/1/3/4/8/16、delay0/1/6/90、216組。通常と簡易の予約長は179組で異なる。個別の速度算出や描画経路はこのモデルに含めない。
- next_intervalの活動番号：旧f=0..19、周期1..8、160組。旧fと新nでの判定は68組で異なる。

合計12576組の限定モデル比較。未検証：原作の実機/描画、同時弾・接触・相殺の全処理順、異常値と乱数、他版、座標変換、全属性の8段階の完了。原作の素材・実行ファイル・非公開情報・原本指紋は含めない。

## 技属性の追加照合：簡易弾の寿命・resize差、alpha/ray、slide表示位置（2026-12-15、STATIC / FILE / MODEL）

対象：ver0.67通常PE（EVID-0283）。x86局所命令、文字列参照、限定DAT集計を照合した。実機・GPU・完全なロード順は未検証。並行PR #86の直前節で通常range/time/damage、slideの予約・中間発火、d360/speed/next3が記録されたため、重複した説明を除き通常と簡易の差・alphaと表示座標を補う。force_fire/far/check/range_minはREF_BATTLE_AI_MORALE.mdの2026-12-15追加解析（PR #80）を参照。

### 1. 簡易戦闘のrange到達と終了・活動時計

SimpleMissile（0x552030）は冒頭+F8非0で削除一覧へ入り+6Cを0にする（0x55203F–A2）。通常直進相当は0x55234C–3BEでSkillの初期speedと型を検査し、旧累積+100を整数化してrangeと比較、到達なら0x5523C0→0x5525BB（未マークnext_last）→0x5525D2（解除要求）。この比較にはrange>0の追加条件はない。未到達ならabs(現在speed)を加算し0x5523E0以降の活動nによる周期発火・接触へ進む。通常直進0x54C87B–8B4の到達後timeによる尾を、同じ形では持たない。0x54DAE0–0x54DB55の共用命中処理はonehit時に+F8=1かつ+1A4=1000000、hard=0時に+F8=1を設定する。通常直進のマーク済み弾は解除前に移動と周期発火を続け得るが、簡易では次の更新入口で解除要求となる。登録解除要求と実際のオブジェクト回収を同一視しない。

簡易停止枝0x5525A0–62Aは通常の静止・付着枝0x54C728–78Fと同様、停止経過eの旧値>timeで期限へ、未期限ならeを1増加しnext_interval非0かつe_newの剰余0なら後続を要求する。hard非0かつ活動旧f%hard=0 **又は** e_new=damage+1の接触候補条件（0x55260A–62A）。hardが非0でも後者は有効。timeの既定0は無期限と異なる。曲線・drop・他func、零寸法、抑制印、相殺、個別命中ゲートは既存節を参照する。

**頻度75位の補足：負の next_interval も停止枝の除数になる（ver0.67 EVID-0283、2026-12-15、STATIC/MODEL）**

- 0x59C3EB–418で技能+274hに整数を保存。通常0x54C728–768、簡易0x5525A0–608の両方で旧停止経過e（+1A4h）がtime以下なら1加算して保存し、I=技能+274hについて0だけを除外する。通常0x54C759–75Cと簡易0x5525F7–5FAは符号拡張後に符号付き除算し、余り0のとき仮想+58hを呼ぶ。よってこの局所枝ではI=−1も毎回、I=−2も偶数回に要求する。0へ丸めると要求が消える。
- 初期e=0、time=3、途中終了なしの場合、更新1〜4でI=±1は1,2,3,4すべて、I=±2は2,4、I=0はなし。time=0でも初回にe=1へ進む。非負time T、非零Iでオーバーフローを除くと要求数は floor((T+1)/|I|)。T=0..63 と I=−8..8 の1,088組で逐次計算と照合した（I=0は別分岐）。
- 0x54DB09の接触時条件はI=0を要求するため、−1と0はこの点でも分ける。要求数は実際に生成される子の数ではない。発生元の消滅、対象選択、別の終了条件、移動中の弾や他の型への一般化は未検証。


#### 75位・実配備の終端と周期の分離：b_skrn_joi / hecate_fire_nt1

原作0.67の配備値は b_skrn_joi が next_interval=8 / time=40、hecate_fire_nt1 が15 / 239で後者は next_last あり。通常側の停止経過区間 0x54C3AB–0x54C3DC と活動区間 0x54C8B9–0x54C8D9 を、各配備値・周期0・周期2倍で計12条件実行した。仮想連鎖関数の入口だけを捕捉した局所試験である。正周期の停止・活動は分離された各カウンタの8・15の倍数で呼んだ。周期0の hecate は停止経過1だけで呼び、活動区間では呼ばない。b_skrn は周期0で両区間とも呼ばなかった。入力した年齢の範囲は40/239までであり、この区間単独での除去時刻・実当たり・子の描画ではない。

EX正規BattleViewの平地で、各本人の本来の根スキルだけを選択可能にして通常攻撃を命令し、対象との初期距離4/7マスで比較した。変更したのは観測対象の周期のみ。行の初回・最終可視管理更新、子の個体ID、最初の該当行のGPU差、敵HP変動を別に取得した。

| 根 / 周期（左から配備値・0・2倍） | 第1発の観測対象行 | 第1発の対象子の生成数と最初の更新 | 観測460更新の敵HP減少量 |
|---|---|---|---:|
| b_skrn / 8・0・16 | 最初74、2行の最終121/122、全条件同じ | nt1とnt2それぞれ12・2・8行、初回74・122・74 | 86・17・57 |
| hecate_fire / 15・0・30 | 5行82–369、全条件同じ | nt2が85・5・45行、初回83・370・83 | 5333・308・2805 |

b_skrn のHPは第2発（更新354）を含む全観測値であり、第1発の生成数と混同しない。hecate の正周期では5行ずつ初回83、以降18または36更新間隔、どちらも終端370に加えて5行。周期0も終端370の5行が残った。b_skrn も周期0で終端付近122/123の子を保持したため、このEX事例では周期0を「子が一切出ない」と読めない。正周期でEXの初回観測が早いことを、原作の局所入口のカウンタ値と直接同じ時計とはみなさない。原作実戦で同じ開始時・終端の子がどう並ぶかは未確認。

該当行だけを表示/非表示にするGPU対照で、最初の b_skrn_nt1 は各条件312画素、hecate_fire_nt2 は各441画素の差があった。親行の初回差は432/2675画素で各条件一定。画素数は固定観測域内であり、親の寿命や敵HPの判定には使っていない。既存局所の分岐結果と本例のEX実配備を区別し、原作通常全体の差が未確定のため製品修正は提案しない。


#### 75位・通常停止経路から子の選択・枠登録まで

上例を補完し、原作0.67通常の静止・付着側 0x54C728 から期限分岐 0x54C1E4、実際の仮想後続処理 0x54DCA0 を経て、次部品の名前選択と生成関数 0x580280 の引数を追った。旧停止経過がtimeを超えた更新を期限とし、それ以前の周期発火では増加後の停止経過を使う。名前と生成要求を観測する経路で名称辞書を代用した。要求を子の配備寸法15/40/12で別の隔離器の 0x5803BC へ受け渡すと、既存枠の確保、矩形への反映、2つの管理配列への登録、活動印を確認できた。空間索引や索引割当の一部は代用、各要求は独立しており、原作全戦闘の同時処理・描画やHPは計測していない。

| 停止状態の入力 | 周期 | 無接触印の子要求数 | 接触停止印を立てた対照 | 期限更新 |
|---|---|---:|---:|---:|
| b_skrn_joi / time=40 | 8 / 0 / 16 | nt1、nt2それぞれ5 / 0 / 2 | 同じ | 42 |
| hecate_fire_nt1 / time=239 / next_lastあり | 15 / 0 / 30 | 17 / 1 / 9 | 16 / 0 / 8 | 241 |

b_skrn の最終周期は40、期限発火はなかった。hecate の正周期では240に周期由来、連続する241に終端由来の子が一つずつ生成入口に達し、停止印は後者だけを抑えた。周期0の241に子が残るのも、周期ではなく期限分岐である。上の既報EX実配備では b_skrn の周期0でも終端付近で子が観測されたが、この原作停止局所と起動からの経路が同じとは未確認。移動・接触・別停止入口まで接続してから実戦差として扱う。


### 2. aと簡易戦闘のresize

初期aは0x599D41–68でa<=0又はa>255を255へ（既報）。通常0x54BD61–99のresize_aは整数加算、下限、上限の順で制限。0x54D4A2–50Cは待機を先に検査し、線オブジェクトと表示印が有効なら0x5B2980へrayを渡す。その**後**0x54D511–15で弾画像alpha<=0を描画棄却する。rayの色/alphaと弾画像のaは別、a=0を全演出停止や削除条件にしない。

簡易0x55211A–2D0は活動nのresize_interval剰余0を検査し、w(0x552137–1C3)、h(0x5521C3–25F)、s(0x55225F–2D0)を個別startより厳密に大きい時に更新。寸法はabs(現在辺長)+step+0.5を整数化し上下限へ、速度はdouble加算し上限/下限を検査。通常のreverse係数(+34C)もalpha更新(+360等)もこの局所更新器にはない。単純なresize_reverseの共通適用は通常/簡易のw/h/sを変え得る。簡易でのalphaや他の表示処理全体の不存在までは主張しない。

### 3. slideの予約位置と占有座標は独立する

通常0x5795E0–654は通常歩行経路ならUnit+214/+218/+21Cも更新するが、特殊経路印+186D0非0では予約座標を0x4C60F0へ渡して表示矩形を配置し、この枝では同じ3値を書かない。経路中央における子技能の生成とslide_stampの着地判定はPR #86で記録済み。0x5797EB–8A2は着地成功時に占有・内部座標を更新し経路指標を末尾へ、失敗時は戻り経路へ進む。表示矩形、内部位置、占有を独立に検証する。通常の正の有効速度v、非負delay、有限正距離Dの予約配列について、0x5794D1–5C9のiと2N-1-iの対応を確認。0と2N-1は原点、i=1..N-1ではi<delayなら原点、それ以外は移動量/(N-delay)の増分を加算して整数化。N-1とNは同じ値。delay=0では中央が要求終点に満たない合成例がある。負座標の丸めや特殊係数、実機の正確な中央位置は未検証。

#### 通常戦闘での位置の推移（0.67、DYNAMIC）

術者の記録開始を F0 とし、F0～300 の連続301点から、術者の記録座標と F0 の座標とのユークリッド距離を求めた。正の slide_delay を持つ入口ごとに最初に得た1試行、計27件中25件で距離が初めて非零になる F が指定値と一致した。残る2件は 90 に対して F220、198 に対して F268。術者の記録開始と予約作成の時差や演出停止の影響は切り分けていない。

| slide | slide_speed | slide_delay | slide_stamp | 観測した距離（小数第1位まで） |
|---:|---:|---:|---:|---|
| -24 | 1000 | 90 | 未指定 | F90～96 は 7.6、14.8、22.4、22.4、14.8、7.6、0.0 |
| -400 | 30000 | 6 | 100 | F6～8 は 199.0、398.5、398.5 |
| -600 | 6000 | 未指定 | -300 | 2例とも F1 は 60.4、F9 と F10 は一方で 538.9、他方で 538.0 |
| -100 | 1200 | 未指定 | -100 | F1 は 11.2、F8 と F9 は 87.7 |
| 600 | 30000 | 6 | 100 | F6～8 は 300.1、599.7、599.7 |
| 600 | 30000 | 12 | 100 | F12～15 は 199.9、400.3、600.2、600.2 |

待ち指定のない負の stamp の2条件は、原点が1枠を占める上記の予約モデルの 540 と 88.9 に近い。末尾2例は同じ距離・速度の指定でも分割数が異なる。別の技能であり、差を delay だけに帰せない。予約配列の内部値、占有セルの更新、着地成功の判定を直接観察したものではない。

### 4. 適用候補と独立検算（FILE/MODEL）

FILE：590 script DAT、平坦なskillブロック16,554件を単一親の辞書上書きで近似解決した全定義の集計（到達集合13,009とは別）。range記載8,576（0が1,245、-1が514）、time記載7,989（0が789）、damage記載6,582、a記載7,400（a=0かつresize_a記載98）、slide記載8,512、slide_delay記載46、slide_stamp記載144。直進候補（movetype未指定/normal/@/offを字句上選択、speedを非零整数と限定）3,568のうちrangeが未指定又は整数0以下350、timeが正整数689。reverse非零の整数かつw/h/s系の非零整数変更量を持つ350。指定数であり実行数、不具合数、原作の確定した継承後の値ではない。

MODEL：局所命令を転記した算術モデルの有限入力。移動range/time 8,712組（range -1..64、速度6候補、time -1..20）、通常/簡易の解除要求更新差7,524。停止側接触ゲート119,808組（f/e 0..31、hard 0..8、damage -3..9）、hard非0時に等値枝を捨てる式との差1,670。resizeの周期・符号46,080組（interval 1..8、start 0..7、reverse 0..8、n 1..80）、通常/簡易の符号差6,067。正方向の1次元slide予約経路3,520組（D 1..64、速度5候補、delay 0..10）は左右対称な配列の式と逐次構成が一致、中央座標が要求終点と異なる256組。計178,120組。これらは独立した合成検算（PR #86との対象重複を含む）であり、原作命令エミュレーション・画面検証・実ゲームの不具合数ではない。

残件：実機の画像/接触/解除トレース、他の移動型、地形と壁・死亡した術者・相殺・負の特殊値の全枝、簡易slideの詳細、timeの他funcでの意味。頻度台帳は並行作業と競合しないよう本節では変更しない。原本・素材・私的識別情報は掲載しない。

## 技属性の頻度順監査 05–06：sortkey / fkey と hide_help の評価時点（2026-12-15、STATIC / FILE / MODEL）

対象ver0.67、EVID-0283。既存[戦闘エンジン](REF_SIMPLE_BATTLE_ENGINE.md) §28.4、§32.1、§34.2–3を補足。並行研究PR #80（force_fire/far）、#86・#87（slide等）の再投稿は避け、本節では技能一覧の後処理と説明生成に絞る。

### 05. sortkey は重複・fkey競合を整理した後に評価する

- ローダ0x59A503–52Cはsortkeyのスカラ数値をSkill+6Chへ保存。未検出のスカラ初期値は0（0x464847）。技一覧後処理0x58DA40は、まず0x58DAE0–0x58DB6Aで文字列名の重複を消す。先に見た名を集合に入れ、後から見た同名要素を0x417160で詰めてベクタ終端を28byte減算する。
- 0x58DCAA–0x58DCC4で技能名とスクリプト参照からfkeyを取得。文字列長0のときはグループ競合処理を飛ばす。0x58DCF8がグループ照会、0x58DDDE–E1は新しい符号付き数値と記録値を比較し、新値<=旧値なら後から来た技能を除外候補にする（0x58DF7F–97）。新値が大きい枝0x58DDE7–0x58DF29は旧値側を除外する経路とグループ記録の差替えを持つ。0x58DFFD–0x58E05Eで除外名を技能ベクタから探して消す。
- 整理後の一覧を0x58E100–264で再走査してSkillを解決し、0x58E16Aでその時点の添字をSkill+A14hへ保存する。0x58E26E–279は比較関数0x582A70を指定してポインタ一覧をソート（0x47BB50）。比較の主キーは符号付きSkill+6Ch昇順（0x582A74–87）、同じなら+A14h昇順（0x582A8C–9B）。0x58E2B8–C3で並び替え後の技能名を元ベクタへコピーする。
- したがって同一fkeyの技能は優先度の大きいものを残し、同値なら整理前の先着を残す。その後sortkeyで並べる。同値sortkeyの順位は元の登録順そのものではなく、重複・fkey競合の削除を経た入力一覧での順序である。先にsortkeyで並べてからfkey競合を解消すると、同値fkeyの勝者が変わり得る。合成例：入力A,B、同一fkeyで同値、sortkeyがA=10/B=-10ならAを残す。
- §32.1/34.2の隊長・部下技能の伝達後にも0x58DA40が呼ばれる。事前変換時のfkey競合除去だけでは、戦闘準備時に別々の一覧から競合する技能を追加した場合を再現できない。0x58E100–0x58E2D0のループは実ベクタの長さを使用し、9件固定の切詰めをこの局所には確認しなかった。UIのページ数や他の入口の制約の不存在まで断定しない。

#### 技能 fkey の継承・省略と数値（ver0.67、実機・合成18件）

技能一覧の後処理 0x58DCAA–0x58DCC4 で使う 0x4647D0 を、ver0.67 の実機で読込済みの合成技能に対して呼び出した。0x4647D0 の6,000回目の呼出しから戻る時点で同じ参照を使い、技能名、fkey、skill を指定し、返却レコードの文字列（+04h、長さ +14h）と符号付き整数（+20h）を記録した。全件で func は missile。表の「空」は長さ0を表す。

| 定義・記法 | 結果（名前、整数） |
| --- | --- |
| 親に `zfk*4` を指定。子で省略。孫でも省略 | 3件とも zfk、4 |
| 同じ親の別の子に `@` または `zab*6` | 順に空、0 と zab、6 |
| 親なしで省略、`@`、`0` | 3件とも空、0 |
| `foo` と `foo*0` | 両方とも foo、0 |
| `foo*1`、`foo*-1`、`foo*-4`、`foo*99` | 名前は foo、整数は順に 1、−1、−4、99 |
| `off` と `on` | 順に off、0 と on、0 |
| `x * 5` と `Yy*3` | 順に x、5 と Yy、3 |

数値を伴わない名前でもグループ名は残り、`off` にも長さがある。単独の `@` で親からの継承を止めた場合は、名前が空なので競合判定を飛ばす。ここで測ったのは取得結果まで。戦闘中の一覧再構成や発動、大小文字の異なるグループ同士の一致判定、他のバージョンでの挙動はこの試験の対象外。

#### 同じ技能定義内に fkey を2行書いた場合（ver0.67、実機・合成5件）

前項と同じ実機の取得手順で、技能定義の同一ブロック内に `fkey` を改行して2回記述した。0x58DCAF が使う 0x4647D0 の取得結果は5件とも最初の指定に対応した。前項の合成18件も同時に再測定し、全件で前項と一致した。

| 先の行 | 後の行 | 取得した名前と整数 |
| --- | --- | --- |
| `ax*1` | `bx*2` | ax、1 |
| `bx*2` | `ax*1` | bx、2 |
| `ax*1` | `ax*9` | ax、1 |
| `@` | `bx*2` | 空、0 |
| `bx*2` | `@` | bx、2（親に `zfk*4` あり） |

異なる技能が同じグループに属するときの優先度比較は、この取得のさらに後に行われる。ほかの属性やクラスの同名属性、同名の技能定義が複数ある場合の読み込み順は未検証。

### 06. hide_help は説明生成時に文字列として取得する

- 0x5A0450からの0x5A081A–69は最初の技能のScriptData参照(+A08h)を使ってhide_helpを取得し、文字列onとの比較に加え長さ2を確認、結果を局所[esp+1Bh]に保存する。Skillの一般ローダで単純な数値フラグにする経路とは異なる。単独のonに対する契約で、継承や文字列パーサによる正規化前の任意表記の可否は別。
- 0x5A0F34–CA、0x5A14FB–1591、0x5A1E44–EDA、0x5A2514–259D、0x5A2A74–2B0A、0x5A2EA8–2F30は共通の局所フラグを読み、非0ならhelpの前の色指定マーカーを付けず、help本文の取得/追加と改行は行った上で0x5A3BABの終了側へ分岐する。各取得キーはhelp（文字列6箇所照合）。既に共通ヘッダ等が出力されていることがあるので、hide_help=onを「技能そのものを非表示」や「画面上の全内容を必ず空」に置換しない。
- helpを追加する枝を経ない場合にも0x5A15AE–B3、0x5A1EF3–F8、0x5A25B6–BBの終了ゲートがある。0x5A3BABは生成済み文字列の末尾整理と返却に進む。色マーカーと数値詳細の省略、説明の本文、技能一覧の表示・発動資格を別扱いとする。説明ウィンドウ全体の実機観察は未実施。

### 確認範囲

STATIC：期待命令71/71、文字列16/16一致。MODEL：3つの異なる技能、A/Bは同一fkey・Cは別グループ、重みとsortkey各-1/0/1、入力順6通りの4,374組を比較。先にグループ整理してから並べる式と別実装が一致し、グループ整理なしの比較対象とは全組で一覧が異なった（このモデルは意図的に競合を含む）。同一fkey同値1,458組。hide_help文字列11条件は局所の完全一致比較のモデル。計4,385条件であり原作実機の試験回数ではない。

FILE：台帳の分母を維持し、sortkey 8,118、hide_help 7,900の到達候補定義。外部移植の限定照合で見つかった情報欠落、発動一覧の切詰めは外部開発側で個別に管理する。今後は実行時に追加された技能とfkey、順序変更後のAI選択、説明・色付けの実機比較、他版差を確認する。原本や非公開素材は公開しない。

## 技属性の頻度順監査 08 / 12 / 18–28：色・威力・画像・連射発火の境界（2026-12-15、STATIC / FILE / MODEL）

対象は提供されたver0.67（EVID-0283）。V701でも色の整数合成・strの種別と明示ratio・anime上限/interval既定の対応命令を確認したが、全経路の版間同一性は未検証。既存[戦闘研究](REF_SIMPLE_BATTLE_ENGINE.md) §9、§25、§27、§37–41、§44、§47、§51、§53–54、§57、およびPR #80、#86–88と照合し、重複した発見は再計上しない。順位5–6は並行PR #88、a/resizeと簡易弾は#87を正本として尊重する。色・威力に関する並行PR #89と独立に調査が重なったため、両版の実定数を再読して以下を訂正し、重複を新発見として数えない。

### color / a：整数パックと描画時alphaは別処理

0x59A22C–248で数値列を取得。0x59A282–28Fでは空列のSkill+2Chを0x00FFFFFFとする。非空では0x59A291–2CAで0を初期値とし、各整数を16,8,0,…ビット左シフトしてORする。通常の3成分ならRGBに一致するが、この局所処理には各成分の0..255クランプ、3成分への限定がない。x86のシフト数は下位5bitを使用する。V701 0x5533EF–476にも空列白とOR合成の経路がある。パーサがこのローダへ渡す前の異常表記の正規化は別問題。

通常弾の生成0x580EB5–BD、簡易側0x548D43–4B、別生成0x54E12B–145でSkill+2Chを0x00FFFFFFでANDしてから弾+60hに保存する。0x54D80C–815、0x54D853–856、0x54D895–898では描画頂点色のalpha上位バイトと弾+60hの色をORする。合成入力color=256,0,0はローダで0x01000000となるが、この生成経路では下位24bitの0となりalphaに漏れない。#90当初のalphaへの漏出の推測は生成時のマスクを見落としていたため撤回し、#89 §38.1aに統一する。実際のGPU出力は未確認。初期a<=0またはa>255を255とする既出0x599D41–68、ray処理が画像のalpha<=0棄却より先という#87の結果はそのまま使用する。色の欠落・空列、初期a、変化後a、ray、brightの合成をそれぞれ確認する。

### attr / str：文字列の意味の使い分け、混合能力値と固定値

attrは0x59A559–60BでSkill+110hに文字列として保存。0x550E8D以降の対象耐性照会は名前なし/検索不成立時に5を使い、取得した段階を0..10へ制限する。offsetの照合0x4E6F85は候補Skill+110hの文字列を読むので、耐性表に未登録の名前と相殺用の名前同一性は別の問題である。healのローダ末尾0x59F76E–77Aはfunc=3の場合0x59FA40を呼ぶ。そこでは+A18h/+A1Chを0で初期化し、0x65BC60の19名を照会して一致時に0x65BCB0/0x65BD00の表から対応値を書き込む。消費箇所は0x54606D、0x5460AE、0x547C53、0x57F706、0x57F84B、0x57FDC7。2フィールドの全意味・healの対象選択の全分岐は引き続き未確定。単一の数値属性IDへの変換でこれらの役割を失わないようにする。

strのローダ0x59CCD3–0x59CDBCは種別0..6と倍率を分けて保存し、0x59CDC2–C4で**str_ratioの内部既定を1.0**とする。指定があると0x59CDF5–FBで整数×0.01を保存し、この局所に0..1クランプはない。0x550D80–0x550E68の威力基礎値は整数化前に次の式を使う（有限値、桁あふれなし、整数化trunc）。

| 種別 | 原作の基礎値 |
|---|---|
| attack / magic | trunc(X * pct/100 + 0.5) |
| attack_magic | trunc((attack*r + magic*(2-r))*pct/100 + 0.5) |
| attack_dext | trunc((attack*r + dext*(2-r))*pct/100 + 0.5) |
| magic_dext | trunc((magic*r + dext*(2-r))*pct/100 + 0.5) |

rはstr_ratio/100、未指定なら1。0x550DC8/DFF/E36が読む0x63B0B0とV701の0x640058のbinary64値をPEから再読し、双方2.0を確認した。PR #90の当初記述(1-r)は誤りで、PR #89および既存辞書2-Rが正しい。攻撃120・魔力80・pct100なら未指定で200、ratio=0で160、ratio=100で200、ratio=200で240。V701の対応する既定値もPR #89参照。

0x550F38–53では上記整数基礎値を使ってさらに耐性係数・乱数・丸めを適用する。混合種別3の防御値は0x550F8B–9Aで(def+magdef)/2を整数化し、攻撃側ratioで重み付けしない。固定値では0x551020–35でpct相当を丸めた値に置換し、距離補正へ進む。§9・§53の順序を再確認：0x550F09/0x550FD2の2抽選は威力適用枝に入った後、固定/耐性10/倍率0の最終分岐より先。0x5510E5–0x551117の優先順は耐性10（HP適用を飛ばす）→倍率0（0を適用）→fix（計算済み固定値）→耐性0（1000000）→通常の処理。耐性0がfixや倍率0より常に先ではない。固定値も他の接触・状態異常・距離補正・HP適用処理から切り離さない。状態異常抽選、最低被害、補正の全分岐・他版・EX独自高さ補正は別々に検証する。

### image / anime / anime_interval：失敗記録と時計

既出§51.1の連番画像/方向画像/@@の優先順位を前提とする。画像名解決0x423E80は0x423EBC以降で24byteの空記録を0初期化する。空文字列は0x423F1E–5A、名前検索不成立は0x423F7F–85から0x423FB8–FEDへ進み、いずれもその空記録をコピーする。検索成功は0x423F8C–FACで登録記録6DWORDをコピー。この局所に直前/最近傍フレームへの代替処理はない。最終的に空記録が画面でどう扱われるかは実機未検証。

0x59EB43–4Dはanime>32を32に制限するが下限1を課さない。0x59EB68–B9のinterval読み込みは0だけ4に置換する。anime<=0の画像選択は通常単一画像経路と方向等の条件に従い、anime=1の番号付き画像経路と同一でない。V701 0x5563E7–404、0x55642E–44Bでも上限32とinterval=0の既定4を確認。通常0x54BA75以降はanime>0で活動更新に伴いカウンタを増加し、anime*interval以上で0へ戻す。0x54D8E0はこのカウンタをintervalで割って画像を選ぶ。正のanimeと負のintervalが内部に届く合成条件では更新毎に0へ戻る（有限整数、積の桁あふれなし）。負値の実行を保証する仕様ではなく、入力正規化・欠落コマ・描画との比較が必要。発火待機を含む表示側の壁時計のみを使うと、既出の活動時計との差が生じ得る。

### resize_a / resize_interval：既報との接続

通常の整数alpha更新0x54BD61–99、活動nの剰余・厳密なstart・符号反転、簡易弾0x55211A–2D0におけるreverse/alphaの局所差は#87および§44を参照。0x59DEE8–0x59DFB3は変更量が非0のとき未指定/0のintervalを1に補正し、明示offでは無効化する。個別start=0の共通startへのフォールバックも区別する。非0の変更量だけを根拠に明示offを無視してはならない。初期aの正規化と途中のalphaが0に到達した状態を混同しない。今回はこの範囲の新規時計研究とは数えない。

### sound / rush：一覧の展開、発音と発射試行時点

0x599FC8–0x59A07DでSkill+30hの文字列ベクタ（28byte/項）を構築。ちょうど1項目がattackの場合（0x59A099–E6）にのみ、0x59A119/148/15C/1C2/D6でattack0,attack1,attack2の3名へ展開する枝がある。0x4B9F70–0x4BA00Fは非空列なら候補1件であっても0x4B9FA0から乱数を呼び、通常の有限件数でtrunc(r*N/32768)（r=0..32767）を添字にする。空列はこの抽選をしない。発音処理0x4BA020以降では@を0x4BA05A–69で棄却するため、抽選対象としての無音項と、最初から候補がないことは別。発音位置・画面内外等の後段分岐、SE再生デバイス側は未検証。§25・§51の生成時点/待機終了時点の発音との差も確認する。

rushの0x59C733–747は符号付き回数、intervalの0→5、-1/off→0は既出。通常連射予約0x54F990以降で+1F0hを0、+1F4hをSkill+78hのintervalとして初期化（0x54F9D1–D4）。0x5501AE–D4は+1F4hを増加してintervalとの符号付き比較を行うので、通常の非負interval・桁あふれなしでは予約の**最初の更新**が発射試行条件を満たす。予約した瞬間と同一とは断定しない。発射枝の末尾0x5503BE–D3で試行カウンタ+1F0hを進め、rush以上で終了する。生成ポインタがNULLでもこの末尾へ到達した場合は試行数を進める。interval=0なら0x5503D5–D9で同更新内のループへ戻る。正intervalなら後の更新まで待つ。連射分の全オブジェクト/乱数を最初に一括生成し個々のwaitだけ変えるモデルと区別する。召喚連射・失敗時の例外・発射後の実際の発音時点は個別の追跡が必要。

### joint_skill / next_last：読み込みで決まる値と発火条件

0x59F6CD–76Eのjoint_skill=onは+244hを有効にし、next_lastを1、damageを-3へ上書きし、center未指定時にcenterを有効にする既出経路。この局所でfuncやnext一覧の種別を全部発火へ置換することは確認できない。next_lastは終了条件そのものではない。接触の0x54DB09–23にはnext_lastによる抑止条件がなく、期限側は既に停止印があれば再発火を抑止し得る。next4のNULL引数分岐とnext3/next/next2の優先順位、通常と簡易の差は§41/§54とPR #86–87を正本とする。原作の非衝突連鎖、実接触、射程到達、期限、相殺、術者死亡、特殊生成失敗を別ケースとして確認する。rank5 sortkey/6 hide_helpは#88の重複整理と説明生成の詳細を採用し、本節で再投稿しない。

### FILE / MODEL：今回の新規確認範囲

FILE：595個の.dat拡張子メンバーについて直接代入行のみを抽出した限定集計。skill以外のブロックも含み、継承済み定義数・発動数・不具合数ではない。color 3450（数値3成分3382、そのうち範囲外成分を含む2）、str 2776、str_ratio 22（直接値0）、image 7766、anime 2090、anime_interval 1992、sound 2038（カンマ付き93、@399）、resize_a 2502、resize_interval 2290、joint_skill 2592、next_last 1191。原作名や値列を転載しない。頻度台帳の分母とは異なる。

MODEL：局所命令の算術モデルと単純化した対照モデルを有限入力で比較。color 1464組（生成時下位24bitマスク込みで再計算、成分0..255へのクランプと3成分制約の対照との差734）、混合威力3780組（訂正後の2-r式で再実行、対照との差2246：mode3=848、mode4/5=各699。対照はmode3の未指定または負ratioで二能力の和、それ以外は0..100クランプした1-r混合、mode4/5は和、最終丸めはstd::round相当。各能力1/10/20/55/100/200、pct 0/13/100/125/-50、ratio 未指定/-50/0/25/50/100/150。旧差2833は誤式によるため撤回）、damage分岐優先42組（差4）、画像時計9520組（負intervalを1へ制限する等の対照との差2416）、soundの抽選添字524288組（候補数1..16、全r=0..32767、範囲内）、rush/interval 288組（248組は複数発かつ正intervalで予約後の別時点生成）。合計539382組の独立した限定モデル入力。原作実機・GPU・音声・乱数列の統合試験件数ではない。全属性の解析完了やEX修正完了は主張しない。

## 技属性の頻度順監査 32–33：連射間隔の負値境界・経験値の三分岐（2026-12-15、STATIC / FILE / MODEL）

対象ver0.67、EVID-0283。既存[戦闘エンジン](REF_SIMPLE_BATTLE_ENGINE.md) §40.3、§31.1、[経験値・召喚](REF_UNIT_EXP_SUMMON.md) の既存実機報告を補足。並行PR #93のname/icon/helpは再投稿せず、既存節にない局所条件を追加する。

### 32. rush_intervalの負の非0値は同時発火とは異なる

0x59C889–89Eの正規化は整数0→5、-1→0、それ以外の整数は保持。0x59C917の文字列offは0にする。-2以下を一律に0へ丸める枝はこのローダにはない。予約初期化0x54F9D1–D4は間隔そのものを+1F4hへ保存する。0x5501AE–CAはカウンタを1増加し、符号付きで間隔未満なら待機、到達すれば0へ戻す。発生試行後0x5503BE–D9で回数を増やし、rushに達しないとき**間隔が厳密に0**の場合だけ同じ更新内で繰り返す。従って負の非0間隔が到達した合成条件では初回の予約更新から各更新に1試行、0なら同じ更新に残回数分を試行する。初回予約更新が戦闘全体の何フレーム目かは別契約。特殊な失敗・削除・整数オーバーフローの全条件は未検証。配布データで負の非0間隔が実際に生成されることは未確認。

### 33. exp_per の 0 は off ではない

- ローダ0x59BD57–BE56はoffを-123456.0、onを1.0、その他のスカラ整数を0.01倍してSkill+2A8hへ格納。未検出の通常スカラは0。0x551E58–92はsentinel、部隊参照+1D0hの欠如、個体印+18614h、context+0Chの既計上印を検査し、許可時に0x551E9Fで既計上印をセットする。技能の全寿命につき一度という意味ではなく、この呼出contextの初期化と共有期間に依存する。
- 既存§31.1の係数r（heal=.02、summon=.01、charge=clamp(x,.01,.2)、その他=clamp(x,.01,.33)、分母0の場合x=0）を使う。0x551F2B–4Bの整数化は、正の有限な範囲では**ceil(r×対象+185FCh)**。0x5B6ED0のSSE経路0x5B6F92–C9は小数部を落とした値と比較し、正の端数があれば1.0（0x609930）を加える。後段0x5D1B80の整数変換とは別。旧§31.1の「切り捨てて丸め」を訂正する。浮動小数点の異常値や全環境の丸めは未検証。
- E=上記の整数値、M=Skill+2A8h。0x551F68–81でMが0でなければ trunc(E*M+0.5) を書込側0x551FB2へ直接送る。後段の最低10・連射除算・特殊技の10固定を通らない。例えばE=3でonなら3、50%なら2。明示倍率1と未指定は違う。
- M=0の枝0x551F83–ADではallfunc非0又はspecial>0ならEを10に置換。rush>0かつfunc!=1なら符号付き整数除算E/rushを行う。その後max(E,10)を加算。例えばE=101、rush=3の通常missileなら33、明示onなら101、offなら加算入口自体を通らない。下位ゲート通過時の式であり、命中しない技・死亡等で必ず経験を得るという意味ではない。
- 0x551FB2はUnitDef+16Chへの32bit加算。0x551FBA–FD3は個体+8Chを検査してから経験値と閾値+170hを符号なし比較し、即時レベルアップを呼ぶ。戦闘終了時の精算、召喚の親への付与、状態異常の吸収、独自成長仕様は同じ計算と決めつけない。数値0/未指定・明示倍率・offを独立に保存し、元の技能の計上contextと結果イベントを分ける。

### 補足：icon の星印のパーサ登録（PR #93との差分）

[UI研究のrank29–31](REF_UI_SYSTEM.md) で既報の合成処理に対し、ver0.67の文字列icon（0x62C540）は0x6025B2–BCで登録キー0x65DF6Cへ。0x50F734–764はこのキーをパーサ0x507F60へ結び付ける。星印分岐0x5082ED–3A3は名前レコード+20hへ整数を保存し、ポインタ列終端を4byte増やす（1項目）。星なし側0x5084AF–F1は整数0のレコードを1項目追加する。next2等の反復展開用0x508AA0とは異なる。0x5A014E–163で画像名+4hと整数+20hを別々に集め、既報の0x42426B–2A9へ渡す。この局所の整数付き1項目を重複枚数とみなさない。星値の全字句形式・不正入力・実機ピクセルは未確認。

### 確認範囲と未確認事項

STATIC：今回のrank29–33の独立確認全体で期待命令97/97、文字列・import・定数18/18。29–31は並行PR #93との重複確認を含み新発見数として数えない。MODEL：3層の整数係数512組、間隔-8..12×rush1..24の504組（負を0にする直読対照との差184）、経験値の3モード等52,920組（M=0をoffとみなす対照との差8,820）。合成条件であり原作実機の試験回数ではない。FILE：到達候補にrush_interval 2,530、exp_per 2,480の定義。移植データの差は別の開発台帳に記録。実機・V701の経験値計算全体・特殊入力・再レベルアップ順・context再初期化の網羅は未確認。

## 技属性の頻度順監査 34–40：近接連鎖・召喚check・寸法境界・経験値context（2026-12-15、STATIC / FILE / MODEL）

対象は提供されたver0.67（EVID-0283）。同梱PEと解析用PEをバイト比較し一致。別版V701の同梱PEも同一性を確認したが、本節の新規命令契約はver0.67限定。並行PR #93（name/icon/help）、#94（rush_interval/exp_per）、既存§38・§42・§44、REF_SKILL_POST_ACTION.mdの先行節を尊重し、既知事項の再発見数には加えない。

### 34. next：術者の近接発動は飛び道具の汎用連鎖と別

- 通常のsword発動0x57E650内、0x57E8CA–E900ではSkill+9Ch（nextの文字列長）と+ A8h/ ACh（next2の候補列）を検査。両方空なら子指定なしで移動仮想+80hを呼ぶ。0x57E907–E991はnextが非空ならその1名を解決し、そうでなければnext2から1件選ぶ。順次指定(+270h)時の添字は0x57E921–949で(rush - 術者+1E4D8h - 1)の候補数による符号付き剰余。通常の初回予約は0x57E769–782で残数rush-1。乱数側は0x57E96B。ここではnext3を直接走査していない。
- 0x57E999–E9C4で親のnext_firstが0なら、解決した子を移動仮想+80hへ渡す（移動後の発火は既報の経路中央処理）。非0なら子のrush=0で0x580280、非0で0x54F720へ分岐する（0x57E9CB–EA70）。親homingの非0側は角度を渡し対象を0、0側は近接対象+1E570hを渡し角度指定なし。0x57EA78以降は子指定なしで移動を要求する。次に出す子のhomingを一律にこの選択へ流用しない。
- 簡易swordの0x546D83–DFで親rush=0を1とする反復。各回で攻撃contextを初期化、0x546DE4–EA2でnext優先／next2一件（next_orderなら外側反復番号%候補数）。子rush=0なら1、負なら反復なし、正ならその回数、親homingに従って0x547FC0を呼ぶ（0x546EA4–F1C）。この局所ループは親next3を直接走査せず、通常のnext_firstに応じた移動予約分岐を共有していない。次の親反復は0x546F23–30。その後移動要求0x546F36–59。
- 以上は近接発動入口の直接の子選択についての限定契約である。後続の弾、pair_next/just_next、汎用連鎖、別の技能付与入口までnext3が無効であるとはしない。通常/簡易の攻撃の回数、乱数、再発火時点、親子rushの組み合わせは実機比較が必要。

### 35. bright：既存描画経路への接続

0x599F20–90を再読。ground側で決まったSkill+28hを、解決済み文字列が正確にonである場合に2へ置換する。§38.2のD3D9ではRGBのテクスチャ段COLOROP=ADDと通常のSRCALPHA/INVSRCALPHAブレンドを分離する。groundとの優先・描画グループを保持すること。今回の範囲では別の新規合成式を主張しない。既存研究リンク済みとして台帳に反映。

### 36. check：召喚時の0・負値・指定座標の意味

- 既報PR #80の単体missileにおけるcheck=0は距離制限なしの意味ではない。全体射撃ではrangeを使う別入口がある。ここでは召喚直接発動の追加確認。
- 通常召喚0x57F2A9–2C6は術者の当たり矩形下端中央と指定座標を取得。0x57F2CB–328はSkill+294hが0、または指定座標のxが番兵0x80000008以外ならこの距離検査を迂回。それ以外は目標+1E574h必須、術者と対象の矩形下端中央の距離<=checkで通過する。等値を許可。符号付きcheckが負で有限非負距離なら通常の対象経路では拒否。0x57F372–3C3は指定座標を優先し、指定なしでcheck非0なら対象下端中央を取得、check=0なら座標の番兵を維持する。
- 簡易召喚0x5475BE–611はcheck=0なら距離検査を迂回、非0なら対象必須。対象のx中央・y下端を使い同じ上限比較を行う。この局所に通常側の指定座標番兵による迂回を確認しない。召喚地点決定の既報§14とは別に、入口の発動資格と座標決定を区別する。
- この判定は他のMP、gun_delay、特殊、近接ラッチ、召喚管理上限などを通過する保証ではない。剣・回復・allfuncを同じ距離関数へ無条件に統合しない。負のcheckが実際のデータで利用されるかは別途確認。

### 37–38. resize_w / resize_h：小数の各更新整数化、既定4..1000

- 0x59D7E1–DA2Aと0x59DB1C–DD4Aのalias選択はresize_x/yを先に読み、0のときw/hへフォールバック。文字列内の小数点検出0x59D823、0x59D9BC等と0x5B849Bへの変換を確認。0以外のaliasが優先。開始値・上下限のaliasも既報と同様の0フォールバック。
- 新たに0x59E7AC–D0を確認。内部下限+398h/+39Chが0なら4へ置換。0x59E4F8–51Cは上限+380h/+384hが0なら1000。従って明示0と未指定はこの内部既定値へ合流し、0を無制限あるいは消滅寸法と決めつけない。これは通常の寸法更新用の局所既定であって、初期w/hを必ず4..1000に制限する仕様ではない。
- 通常0x54BB9D–BE0Dでは既報の活動番号n>start、n%interval、reverseによる符号を適用。0x54BC3A–7A、0x54BCE0–BD1Eは旧矩形辺長の絶対値に符号付き変化量と0.5を足し、0x5D1B80で整数化、**下限→上限の順**で調整する。旧矩形中央を保存し、0x402CE0と0x4A0000で幅/高さを調整し中心へ戻す（整数座標）。通常の正寸法・有限入力では端数を次の更新へ累積しない。例：幅20で変化+0.25、4回更新しても20。+0.5なら21,22,23,24。反転・開始・零寸法や特殊値は個別試験を要する。
- 簡易側の寸法更新は既報PR #87の局所差を保持する。幅/高さの小数保存と一律クランプを原作互換と見なさない。初期w/h、描画画像の原寸、当たり矩形、寸法更新での上下限は別の概念。既定1000をEXの全画像・全モードの固定上限として追加してはならない。

#### 通常戦闘での出生・削除矩形の追試（ver0.67、DYNAMIC・MODEL）

幅または高さの変化量が0でない1,999種類について、同一部品・弾識別子・出生フレームで対応がとれた52,374発を集計した。同一部品は最大60発。各軸の初期値は出生矩形の辺長を用い、上記の開始・周期・反転・各回の整数化を順に適用し、削除時の幅と高さを同時に照合した。別名 x/y を優先し、同一ブロック内の重複する寸法指定は最初の値を使った。

- 出生から削除までのフレーム差から待機を引くと52,314発で一致した。このうち wait_time2 による抽選を含む4,760発は、両軸を同時に説明する待機時間が許容範囲にあることを確認した。各抽選値を観測したものではない。
- 残る60発は4記録に集中した。各記録で弾の位置一覧と件数が変わらない連続区間を照合し、それぞれ159、130、22、62更新分を除外すると2、43、13、2発で一致した。例えば初期幅と高さが0、両軸の変化量が5、上限50、反転間隔10の例は、観測差44から22を引いた活動22更新で最終19×19になる。この除外は位置一覧による推定であり、停止処理の原因や実際の活動カウンタを確定したものではない。
- 組み合わせは重複ありで、負の変化量11,646発、開始指定5,644発、反転5,216発、小数の変化量385発、初期幅または初期高さ0が3,318発。例えば初期32×32、周期2、25更新の例では幅・高さの変化量がそれぞれ3と4の順に記述され、6発とも削除時68×68だった。後の4を使うと80×80になる。

中間フレームごとの寸法、接触先、ダメージ、描画時の拡大率と簡易戦闘については今回の集計からは判断できない。

### 39. slow_per：既存入力正規化の再確認

本書の「技中移動力の正規化と吹き飛ばし経路の予約」§1–2（PR #66）を採用。context btl_slowper優先→unit_slow_per→既定75、元の数値0の場合のsword/charge補正、statusの倍率1、on=-1.0/off=1.0、行動タイマーの同値上書き、歩行開始と予約経路進行の区別。今回の追加文書では既存契約をリンクし直し、新規の倍率式を主張しない。

### 40. bom：対象候補列・接触の続行とEXPのcontext

- 0x59B455（文字列bom）、0x59B494で真偽結果をSkill+1C0hに格納。通常の範囲探索0x54CA23→0x4E6110、簡易0x552728→同関数。取得後、通常0x54CA40–7A／簡易0x552747–77Bで候補列を順に処理する。候補+66hが非0なら弾に+F8hを立ててその候補への0x54DAE0を飛ばすが、ループそのものは継続する。各候補の処理後に弾+F8hでループを中断する検査はこの局所にはない。候補のalive/+1867Ch再検査もこのループ入口では直接行わない。後段のダメージ関数・仮想関数の条件が残るため、同一対象の複数回ダメージや死亡対象への実作用を保証しない。既報§42の占有方式別の順序・重複はそのまま保持。
- 追加の経験値関連：0x580A61/AD3と0x5488A8/891Fは生成時に弾の+84h（攻撃context+0Ch）を0にする。0x54DAFA–FEは同じ弾+78hをダメージcontextへ渡す。0x551E58–92のoff、部隊参照、個体印、計上済みゲートを通過して0x551E9Fに到達するとcontext+0Chを1にする。通常・簡易の上記bomループには候補ごとの再初期化がない。従って一つの生成済み弾の同一contextで複数対象へ作用しても、EXPを対象数だけ加算することと等しくない。全寿命・全特殊入口のreset有無は未確認。
- 近接の直接発動側は0x57E7A5–E0で術者+7Chのcontextを初期化、簡易は0x546DA6–DFで親rush各反復に再初期化。弾と近接で同じ計上単位としない。

#### 40.1 通常戦闘での範囲判定、後続生成と消去の時点（0.67）

実測。生成を F0 とし、同じ弾の生成と消去を個体識別子・生成時刻で照合した。同名の弾が重なった標本を除き、生成から消去までに同じ技能名で記録されたダメージ処理を数えた。ダメージ処理には弾の個体識別子がないため、発生源の対応は時刻と名前による推定。HP の減少量や描画回数は数えていない。

- 静止した通常直進型で範囲判定あり、威力式あり、初期待機なし、硬直間隔指定なし、onehit 無効のうち、ダメージ処理のあった標本を比較した。継承後の time が省略の420発と解除記号の65発は全て F1 で1件の処理後、F2 に消去。明示1の5発は全て F1 で1件の処理後、F3 に消去。接触した更新と消去の更新は異なる。この群だけから複数対象時の件数は決められない。
- 別の静止型で bom 有効、hard=5、time=150、onehit 無効の2発では、各発とも異なる2対象にそれぞれ F1, F6, …, F151 の31回、合計62件の処理があり、F152 に消去された。少なくともこの例では範囲内の最初の対象で探索を打ち切らず、同じ対象にも繰り返し処理した。
- 移動する通常直進型で bom と onehit が有効、hard 省略の2種を比較した。next のある25発は全てダメージ処理1件の直後の記録が、同じ更新での指定先の生成だった。親はその次の更新に消去された。後続なしの11発も処理1件の次の更新で消去された。後続の親識別子は未取得で、同時に複数対象へ当たる場合の後続数や簡易戦闘への適用は未確認。

### 33. exp_per補足：対象の基礎EXPと召喚の計上入口

PR #94のceil、明示倍率/未指定/off、既定最低10・rush除算を前提とする。 並行PR #95は [戦闘エンジン §31.1a](REF_SIMPLE_BATTLE_ENGINE.md) にhasexpの生成、通常弾context、V701の対応を記録済み。本節の一致した部分は独立再照合であり、新発見として重複計上しない。ここでは簡易・近接・召喚のcontextとbomの候補処理を補足する。

0x5732AB–D0でUnitDefの文字列hasexp（0x62820C）を0x585AD0で取得し、返却記録+20hをUnitDef+168h（レベル）と整数乗算、戦闘個体+185FChへ格納する。EXP関数0x551F2Fが読むのは対象のこのキャッシュ。hasexp未指定の全解決経路・別オブジェクト型の初期化・戦闘中レベル変更時の再計算は未確定。通常の対象に対する経験値の基礎は実際のHP減少そのものでも、攻撃者と対象のレベル比だけでもない。
通常召喚0x57F4C7–E9と簡易0x547A68–8Cは術者のcontextを初期化し、術者を対象、自身+ A0hの値を分子と分母の引数として共通0x551E50を呼ぶ。func4の係数.01は既報。召喚の計上を敵への命中だけに依存させない。この呼出し地点まで到達する条件と実際に召喚された個体数は別。部隊・計上済み・倍率等のゲートを無視して常に獲得するとはいえない。

### 照合結果と残件

STATIC：上記の50命令アンカー、hasexp/bom/resize_w/resize_h等の文字列および0.5定数を原本から再照合。FILE：添付ZIPの全595 DAT拡張子メンバー、CP932置換・行コメントとブロックコメント除去後の行頭直接代入（skill以外も含む）。next 2595、bright 1862、check 986（0が8）、resize_w 1763（小数7）、resize_h 1704（小数6）、resize_x 333、resize_y 350、resize_w_min 132（0が2）、resize_h_min 125（0が17）、slow_per 907、bom 839、hasexp 157、exp_per 1459。継承後の有効定義数ではない。台帳の590 script DAT／13,009到達候補と分母を混同しない。

MODEL（実際にPythonで評価した局所式の比較、実機ではない）：
- 寸法5600組：初期0/1/4/5/20/1000/1001、step -5/-1/-.5/-.25/.25/.5/1/5、下限未指定/0/2/4/10、上限未指定/0/3/20/1000、更新1/2/4/8。整数化＋既定4/1000モデルと、float累積＋指定のみ制限（非負化を含む）モデルの最終値差2882。矛盾する上下限も境界入力として含む。描画座標の比較は含まない。
- 召喚check 280組：check -1/0/1/32/100、距離0/1/31/32/33/100/101、対象有無、指定座標有無、通常/簡易。局所ゲートと正のcheckだけを検査する単純対照との差72。他の発動条件を除外。
- EXP context 320組：同一contextの対象数1..8、共通ゲート通過/不通過、ceil後の基礎値0/1/3/10/100、倍率既定/0.5/1/2。既計上印を反映した額と対象毎に同額加算する対照との差119。特殊技・rush・死亡・対象毎の基礎値差を除外。
- 近接next 32組：nextの有無、next2/next3候補数各0..3、next_orderなし。直接の選択経路と全リスト発生対照との差29。候補の乱数・生成成否・後続弾・移動中央発火は別試験。

合計6232組。差の数は実機での不具合数ではない。PR #93/#94の成果、既存bright/slow_perの記録は独立した新規成果として数え直さない。V701の今回の新規分岐、全実行時の再初期化、画像/音声、原作と外部実装の実機検証は残件。原作素材・DAT本文・私有識別情報は収録しない。

## 2026-12-15 実行時追試　func・center の継承と明示解除

ver0.67（EVID-0283）／DYNAMIC（隔離したプロセス内でローダを直接呼出し）。上記の §01 と slow_per の入力正規化、joint_skill の補足。通常の技選択・発射を経由せず、ロード結果だけを測った。

### 条件と観測点

独立した合成技を用意し、DAT 読み込み後の 0x4647D0 で使われている ScriptData を使用。各回ゼロ埋めした 0xA20 バイトを 0x599600 で初期化し、0x599BD0 の復帰直後に同一個体を観測。2プロセスで共通570条件を再実行し、+40h、+1Ch、+20h、+6Ch、+2B8h、+2B9h、+254h、+298h、+1FCh、+200h の10値は全件一致。共通条件には空定義5件、163キー各々に on / off / 数値17 を単独で与えた489件を含む。型に合わない値も含み、この10値に差がないことからキーの無効性は判断できない。2回目はさらに240条件を追加。実行環境での基準倍率は0.8。別の context で同じ倍率とは限らない。

### 子の func を省略する場合と @ を明示する場合

親を missile / heal / charge / status / 未知名 の5通りとし、親の w=77、center=end を継承対照にした。各親について子の func を省略、未知名、@、sword の4通りに変更した。20組すべてで子の幅は77、中心印と終端印はいずれも1。func 省略では親の +40h が残る。未知名と @ ではいずれも +40h=0、+200h=1.0 となり、親が missile でも倍率0.8は残らない。sword 指定では +40h=1 となる。これは最終値の観測であり、@ と未知名が同じ構文処理を通ることまでは示さない。

追加の親なし56条件での +200h（倍精度、表示は丸め）。各行の種別ごとに7条件を独立に実行した。

|func|省略した slow_per|on|off|0|17|-1|@|
|---|---:|---:|---:|---:|---:|---:|---:|
|省略・未知名・status|1|1|1|1|1|1|1|
|sword・charge|1|1|1|1|0.17|-0.01|1|
|missile・heal・summon|0.8|-1|1|0.8|0.17|-0.01|0.8|

### joint_skill 継承中の center

親の joint_skill を on / off、親の center を省略 / off / on / end、子の center を省略 / @ / end / off / 未知名として40組。+2B8h と +2B9h をこの順に読む。

- 子が省略すると親の結果を保持。親の center も省略したときだけ joint_skill=on で (1,0)、off で (0,0)。親の明示 off は (0,0)、on は (1,0)、end は (1,1)。
- 子で @ を明示すると全8組が (0,0)。親の joint_skill=on かつ center 省略でも、自動補完の (1,0) には戻らない。未知名と明示 off も全組 (0,0)。子で end を指定すると全組 (1,1)。
- 親なしの joint_skill=on でも center の数値1と未知名は (0,0)。0x59F74B–67 の補完を再現する際は、値の解釈より先に記述の有無を区別する必要がある。

技一覧・通常戦闘・簡易戦闘での採用、描画原点、移動中の実速度、別バージョンは未確認。

## 2026-12-15 通常戦闘の d360 初期補正と整数化の方向差

対象は ver0.67（EVID-0283）。§02、[0x420900 の事典](reference/symbols/00420900.md)、[既存の三角関数解析](REF_BATTLE_AI_MORALE.md) を補う。初期補正条件と角度変換そのものは既出。今回の追加は符号別の実測値と境界入力の比較。

**STATIC**　0x581214–23C の条件を通った後、0x581260–27F で生成済みの弾矩形の縦幅の絶対値を整数で半分にする。0x581283–28C は画像角 +118h とその半高さを 0x420900 に渡す。得た整数変位を発生元矩形の整数中央へ加え、0x5812A6 から 0x4A0000 を呼ぶ。このため奇数高さの切り捨てと、方向成分の整数化は別の段階になる。

**DYNAMIC（関数単体）**　隔離プロセスで 0x420900 に角度と距離を渡し、出力の符号付き整数2個を取得。実測した +π/2 相当値は 0x65C708 の 1.5707963705062866。0xB14A40 は1。各成分に0.5を足す 0x420918 / 0x420932 の後に 0x5D1B80 がこの環境では0方向に整数化し、y成分はさらに 0x42093D で符号反転する。

|入力角（度換算）|距離1|距離8|距離16|
|---|---|---|---|
|0|(0,−1)|(0,−8)|(0,−16)|
|90|(0,0)|(−7,0)|(−15,0)|
|180|(0,0)|(0,7)|(0,15)|
|270|(1,0)|(8,0)|(16,0)|

**MODEL と照合**　距離 L は 0,1,2,3,7,8,9,16,17,32,63,64。整数度 k=0..359 について倍精度で θ=k×π/180、A=θ+実測値とし、(trunc(L cos A + 0.5), −trunc(L sin A + 0.5)) は4,320組すべて実測と一致。比較用に加算値だけを倍精度の数学的 π/2 に替えると27組が不一致（例 L=1、k=60 で実測 (0,0)、比較 (0,−1)）。角度入力を θ=k×0.017453293005625408 とする別の4,320組でも実測値を使う式は全件一致した。

例えば矩形高さ17なら L=8。上記の角度で右・上は8、左・下は7の変位になる。絶対値を四捨五入してから符号を戻す実装とは結果が異なる。これは指定角での局所変位であり、実戦の画像角が常にこの4方向になることや、移動・追従・描画後のピクセル位置を示すものではない。別の浮動小数点環境・変換範囲外は未確認。

## 2026-12-15 通常の静止弾　寸法が0から変わる更新と単体探索の実測

ver0.67（EVID-0283）、DYNAMIC（通常弾更新関数の単体試験）。上記 §03–04、§37–38 と [戦闘エンジン §41](REF_SIMPLE_BATTLE_ENGINE.md) を補う。既知の周期式と寸法式を組み合わせ、寸法変化が対象探索へ反映される更新を測った。

### 測定範囲

隔離プロセス内の 0x54BA00 を合成弾ごとに繰り返し実行。矩形の左・上をともに200、初期の活動回数・停止経過・待機経過を0、初期不透明度を255とした。速度0、追従・落下・相殺・範囲攻撃なし、time=100。0x54C911 の寸法検査への到達と 0x54C9CC から呼ぶ 0x4E5860 の入口を区別し、更新復帰後の矩形も記録した。探索用のグリッドは +3Ch=1、縦横のセル数0。**空の探索先に対する呼び出しの観測**であり、対象の取得、命中、HP減少、実戦の発射頻度は測っていない。

### 寸法を固定した対照

技の内部値を直接設定。幅・高さはそれぞれ −3,0,1,8,33、hard は0,2,3、damage は−2,−1,0,1,2,3,4。525条件×7更新。寸法検査1,475回、単体探索832回。片方以上の寸法が0の189条件では検査まで531回到達し、単体探索は0回。負の寸法はこの検査では非ゼロ扱い。負のまま実戦で描画・命中するという結論には使えない。

更新前の活動回数を f=0..6 とする。8×8、hard=2 での単体探索は、damage=−2 ならなし、−1 または0なら 0,2,4,6、1なら 0,1,2,4,6、3なら 0,2,3,4,6。0x54C76A–78F の周期条件と単発条件はどちらかでよく、両方に該当する回も探索は1回。damage 下限検査は別に働く。

### 読み込み済みの技と合成弾を接続した試験

自作した技を 0x599600 で初期化し 0x599BD0 で読み込み、その技を参照する合成弾を更新した。幅か高さの一方だけを変化させ、他方は8。初期寸法0,1,8、変化量0,+0.25,+0.5,+1,−1、対応する下限は省略,0,1、hard=0,2、wait_time=0,2。共通で func=missile、damage=1、resize_interval=2、resize_a=−30。360条件について待機分と活動7回、計2,880回を実行し、寸法検査1,080回、単体探索960回。下限は省略・0で4、1で1、上限は1000。待機中は活動回数が進まず、以下の番号は待機後から数える。

初期幅0、下限省略、hard=2 の例。列の幅は f=0..6 の各更新直後。

|resize_w|幅の推移|単体探索した f|
|---|---|---|
|0|0,0,0,0,0,0,0|なし|
|+0.25|0,4,4,4,4,4,4|1,2,4,6|
|+0.5|0,4,4,5,5,6,6|1,2,4,6|
|−1|0,4,4,4,4,4,4|1,2,4,6|

初期寸法0のうち非ゼロ変化量の96条件は、**負の変化量でも** f=1 の最初の寸法更新と同じ回に単体探索を開始。変化量0の24条件では下限の適用自体がなく全回探索なし。hard=0 では f=1 の単発機会だけなので、寸法更新と探索の順を交換するとこの条件で探索機会を失う。

**STATIC / MODEL**　0x54BBD3–54BD5B は更新後の活動番号 n=f+1 が周期に合い、かつ変化量が非ゼロで開始値を超えた場合に寸法を整数化し下限・上限を適用。0x54C728–78F の停止経過と周期を経て 0x54C911–937 で変更後の矩形を検査する。各更新の整数中心を維持し、今回の条件で n が偶数のときだけ変化量非ゼロの軸を clamp(trunc(abs(旧寸法)+変化量+0.5), 下限, 上限) とするモデルと、全360条件で矩形・活動回数・不透明度・両観測点の到達回が一致した。移動弾、期限到達、対象が存在する場合の打ち切り、別バージョンには未適用。

## 2026-12-15 技の比較と説明生成を実測（sortkey / hide_help / help）

ver0.67（EVID-0283）、DYNAMIC。上記 §05–06 の静的解析と [説明画面 §34.3](REF_SIMPLE_BATTLE_ENGINE.md) の追試。自作した73定義を 0x599600、0x599BD0 で読み込んだ。各々の +A14h に試験順序0..72を設定し、0x582A70 の AL を全順序対で記録した。また 0x5A0450 の第1引数に技、第2引数に0を指定し、復帰後の 0xB0AF78 の文字列長と自作の目印の位置を確認した。原作の説明文そのものは掲載しない。

### 並べ替え

- 0x599C60 以降のロード完了時点で +6Ch は省略・@・on・小数表記 −3.8 でいずれも0。整数 −500,0,17,±2,000,000,000 はその値を保持した。親が −500 のとき子の省略では −500、子で @ を指定すると0、1の指定で1。
- 同一ポインタ同士を含む73×73=5,329組で「符号付き +6Ch が小さい、または等しくて +A14h が小さい」と戻り値が全件一致。添字は人工的に設定したため、どの一覧が元になるか、fkey による除外、ソート呼び出し自体は既出の静的解析を参照。

### 説明表示

共通条件は技名に6バイト、説明本文に7バイトの別々の ASCII 目印を設定、range=231。func ごとに hide_help の省略、off、on、ON、1、on2、@、on,off の8入力を与えた。出力長はこの試験環境でのバイト数であり固定長の仕様ではない。

|func|省略時|on 時|on 時の技名・説明本文|
|---|---:|---:|---|
|missile|83|32|両方あり|
|heal|86|28|両方あり|
|sword|54|30|両方あり|
|summon|57|28|両方あり|
|charge|70|30|両方あり|
|status|74|50|両方あり|
|省略|25|25|技名のみ|

- 6種とも単独の小文字 on だけが短い結果になった。その他7入力の出力長・目印位置は各種別内で一致。missile / heal / summon で省略時に存在した数字列231は on 時には現れなかった。func 未指定では今回の8条件すべてで説明本文の目印が現れず、hide_help だけで説明本文の有無は決められない。
- 親 missile で hide_help=on、子で省略すると0x4647D0の取得文字列は on、生成結果は32バイト。子の @ で空文字・83バイトに戻る。子の ON、1、on2、on,off ではそれぞれ取得文字列がそのまま残り、83バイト。on,off を先頭の on だけで判定していない。
- 画面上の色、改行後の折り返し、使用者指定時、既存一覧に表示される条件は未確認。説明の短縮と技そのものの非表示を区別する。

## 2026-12-15 画像記録の欠落と通常弾のアニメーション時計を実測

ver0.67（EVID-0283）。上記 image / anime / anime_interval と [連番・方向別画像 §51.1](REF_SIMPLE_BATTLE_ENGINE.md) の DYNAMIC 追試。原作の通常弾更新0x54BA00と画像記録選択0x54D8E0を隔離プロセス内で使用した。ここで「空」は Skill+3F0h 以降の該当24バイトが全て0という意味。画面が透明になったことを意味しない。

### 試験条件

- ゲーム側に末尾0..5だけが登録され、番号なしの記録がない基底名を仮に B とする。入力は B、既に0を付けた B0、存在しない名前、@@、@ の5種。固有名と画像データは収録しない。
- anime は省略,0,1,3,7,33,−1、anime_interval は省略,0,1,2,−1、wait_time は0,2。計350条件。func=missile、time=500、damage=−2、速度0、方向別画像なし。0x599600 と0x599BD0で生成した技を合成弾に設定。時計を0から開始し各16回更新。更新直後の +180h と +1A8h、および画像選択時に返された記録の添字を観測した。@@ かつ anime 非正の30条件は術者の仮想呼出しになるので、時計とフラグのみ測定し画像取得を実行していない。

### 画像名を変えた対照

|入力|anime 省略・0・−1|anime=1|anime=7|
|---|---|---|---|
|B|空|先頭に記録あり|先頭6件に記録、添字6は空|
|B0|記録あり|空|全件空|
|未登録名・@|空|空|全件空|

B に anime=7、interval=1、待機なしを指定したとき、活動6回目に添字6の空記録を返し、7回目に添字0へ戻った。登録に成功した枚数に合わせてループ長を短縮したり直前の有効コマを再選択したりしていない。B0 は番号なしの経路なら有効でも、anime=1 を書くと末尾にさらに番号が付くため同じ結果にならない。@@ では +9F4h が1でも anime が正なら画像選択は技内の連番記録を返し、この試験では全て空だった。

**既存定義の対照（ver0.67、DYNAMIC）**。合成名での試験とは別に、単画像・連番のもう一方が存在する既存定義で確認した。非公開の同版の起動プロセスで 0x599600 による初期化後に 0x599BD0 へ技能名を渡し、Skill+3F0h から24バイトずつ先頭12枠を検査した。画像名を N として区別する。

| 条件 | 定義数 | 先頭12枠 |
|---|---:|---|
| anime 省略、N なし、N0 あり | 6 | すべて空 |
| anime が2～10、N あり、N0 から指定枚数分がすべて欠番 | 16 | すべて空 |
| 連番がある対照、anime が4・7・10 | 各1 | 指定枚数だけ先頭から非空 |

N 自体が数字で終わる場合も2行目に含む。文字列の末尾を既存のコマ番号と見なして数え直す例は今回観測しなかった。画像名の存在は当該版の個別画像と抽出済み索引で確認した。標本は条件に合う定義を選んだもので全件数ではない。検査したのは画像記録の有無までで、画像の透明度、実描画、音・攻撃・召喚などの挙動は別に検証する。

### 更新と選択

- 0x59EB43–B9 の結果は anime=33 が32、−1は−1。interval は省略と0が4、−1は−1。待機2回では最初の2更新後まで両カウンタが0のまま。
- 試験した正の枚数 N、正の間隔 I では、待機を除いた活動回数を n とすると +1A8h は n mod (N×I)、添字はその値を I で整数除算したもの。N=3、I=2、待機2のとき最初の8更新直後は 0,0,0,1,1,2,2,0。I=−1 では正の N でも毎回カウンタ0、添字0だった。
- 5,600回の両カウンタと、取得を実行した5,120回の添字は上の規則（非正枚数・通常単一画像は0）に一致。初回更新前に描画されるか、空記録で描画命令が出るか、方向別画像・落下・着地後の時間補正、実際の術者画像は未確認。

### 通常戦闘の slide 予約経路と符号付き投影の追試（ver0.67、EVID-0283）

**DYNAMIC**　既報の 0x579290 を合成入力で実行し、Unit+186D8h の長さと +186DCh からの全座標を取得。半径16、開始点 (100,100) と (−100,−100)、差分 (1,0),(3,0),(4,0),(8,0),(−8,0),(10,0),(12,0),(3,4),(−3,−4),(48,0)、遅延0,1,2。関数番号0,2では倍率1、内部速度0,1,2,3,4。番号1,5では倍率0.75,1,1.5、内部速度0,0.25。今回の読み込み後の係数は順に通常3、剣0.12、突撃0.13。計1,320件。剣・突撃で内部速度0のとき片道長から遅延を引くと各9・8、0.25では両方4。

**DYNAMIC**　0x57EEEE–0x57EF3E の呼出順に合わせ、0x420900 の投影結果を始点 (100,100) に加え、番号2・倍率1で 0x579290 に渡す追加432件。投影角0,90,180,270度、符号付き長さ±1,±3,±4,±8,±10,±12、内部速度0,3,4、遅延0,1,2。角270度、速度3の例を相対xで示す。

| 長さ | 投影後の差 | 遅延 | 予約順 |
|---|---|---|---|
| 8 | 8 | 0 | 0,3,5,5,3,0 |
| 8 | 8 | 1 | 0,3,5,8,8,5,3,0 |
| −8 | −7 | 0 | 0,−2,−5,−5,−2,0 |
| 1 | 1 | 0 | 0,0 |
| 1 | 1 | 1 | 0,1,1,0 |

**MODEL**　計1,752件で既報の実効距離L、実効速度v、N=遅延+max(1,ceil(L/v))、全長2N。0x57944E–48A に対応して差分から atan2(Δx,Δy)+3.1415927410125732+1.5707963705062866 を求め、cos と負の sin に L を掛け各々 N−遅延で割る。添字1からN−1のうち遅延以上の各回で、この増分を絶対座標に逐次加算し、各成分に0.5を足して0方向へ切り捨てる。後半は前半の逆順。倍精度で全予約点が一致。例として始点x=100、差分(10,0)、番号2、速度3、遅延0で前半の相対xは0,2,5,7。負座標では始点(−100,−100)、差分(1,0)、同速度、遅延1で中央は(−98,−99)。相対変位だけを丸めると異なる。実戦での向き決定、表示更新、通行判定、着地、子技能発火はこの測定に含まない。

#### 通常戦闘の射撃で見た斜め方向の往復（0.67）

**実機記録を用いた照合**　上の合成入力の測定と別に、二者での通常戦闘で、入口が飛び道具、slide_delay なし、着地指定なし、発動記録と同じコマから往復分の位置が途切れず双方記録された試行を比較した。対象は下表の5群。初期の照準を術者から相手への下端中点間の向きと仮定した。術者の画像中心に術者矩形の半高を、相手の画像中心に共通の半高64pxをそれぞれ足した。

**照合方法**　画面の右と下を正とし、向きの単位ベクトルを (u,v)、符号付き slide を s とした。0x57EEE0–0x57EF3E と 0x420900 に対応して、先に X=trunc(u×s+0.5)、Y=−trunc(−v×s+0.5) と置く。trunc はゼロ方向への切り捨て。距離をこの (X,Y) の長さとし、上記の速度で片道のコマ数 N を求めた。照合用の近似では 0F から 2N−1F までの i について k=min(i,2N−1−i) とし、(X×k/N,Y×k/N) の成分ごとに0.5を足して床関数を取り、術者の0F位置からの相対座標と比べた。始点は正の座標。上の三角関数による再投影と逐次加算を省いたため、特に端数が0.5付近で差が出うる。

|slide|往復中の全座標が一致 / 比較可能|
|---:|---:|
|−8|858 / 873|
|32|89 / 89|
|−32|32 / 32|
|16|7 / 8|
|−24|0 / 1|

例えば右上を狙い s=−8、(X,Y)=(−6,3)、速度3の条件では、(0,0) → (−2,1) → (−4,2) → (−4,2) → (−2,1) → (0,0) を実測。符号付きの長さだけを先に等分して向きのベクトルを掛けると同じ座標列にならない。合計986/1,003試行が全コマで一致した。差のあった17試行には1コマ進んで以降の位置が動かない例もあり、照準変更、時間停止や別の動作との重なり、補間の端数誤差を分離していない。照準決定そのものや全方向、後続部品ごとの再予約、負座標での挙動を確認した結果ではない。

#### 直接召喚でも術者の移動を予約する（0.67、通常戦闘）

**静的確認**　通常の直接召喚 0x57F190 では、消費処理 0x57F366–36C の後、0x57F372–3BF で照準点を用意する。点の指定があればそれを使う。指定がない場合、Skill+294h（check）が非ゼロで Unit+1E574h の目標があれば、その矩形の下端中点を使う。ここでの目標は剣の近接候補 +1E570h と区別する。

0x57F3C3 で Skill+254h（slide）がゼロなら 0x57F46D に進む。非ゼロなら、照準点ありの場合は 0x57F3E7–418 で方向を求め 0x420900 に符号付きの長さを渡し、点なしの場合は 0x57F41A–429 で Unit+18688h の向きから 0x40EDF0 で変位を作る。0x57F42C–45F で変位を術者の座標に加え、倍率1で術者の仮想 +80h を呼ぶ。召喚先の決定や召喚の光の移動量とは区別する。

**実機記録**　直接召喚、check 非ゼロ、slide=−8、slide_speed と slide_delay の指定なしの1試行。右上に相手のいる配置で、入口を記録したコマを0Fとし、術者の平面座標を0Fとの差で追うと (0,0) → (−2,1) → (−4,2) → (−4,2) → (−2,1) → (0,0) となった。上記射撃の例と同じ往復で、整数終点 (−6,3)、内部速度3の予約と整合する。照準点の二つの取得経路のどちらを通ったか、点なしの向き代用、召喚失敗時、後続部品からの召喚、簡易戦闘での移動はこの実測からは決められない。

### 通常直進弾の射程と停止側経過の追試（ver0.67、EVID-0283）

**DYNAMIC・読込**　0x599BD0。合成 missile の range（省略,−1,0,1,4,5,9,@）×time（省略,−1,0,1,3,6,@）×speed（0,100,250,−200）の224件。単独定義で親なし、checkなし。省略と @ は今回どちらも0、明示の負値は残り、check は range と一致。速度は指定の0.01倍。

**DYNAMIC・通常更新**　削除を避けるため読込後の time だけ100に揃え、初期累積0、現在速度は基準速度と同じ、障害物・接触対象なしで 0x54BA00 を各12回実行。うち非零速度168件、計2,016更新について、0x4E5860 の呼出と更新後の状態を照合。更新番号は1始まり。以下は range=5、速度2.5の例。

| 更新 | 累積 +100h | 到達 +F8h | 経過 +1A4h | 矩形上端 | 探索呼出 |
|---|---|---|---|---|---|
| 1 | 2.5 | 0 | 0 | 198 | あり |
| 2 | 5 | 0 | 0 | 196 | あり |
| 3 | 7.5 | 1 | 1 | 193 | なし |
| 4 | 7.5 | 1 | 2 | 191 | なし |

**MODEL**　初回到達を R=1+ceil(max(0,range)/abs(速度)) とすると、更新 n の後の累積は min(n,R)×abs(速度)、到達印は n≧R、停止側経過は max(0,n−R+1)、探索呼出は n<R の場合のみ各1回。全2,016更新で一致。射程省略と0、−1は初回から探索なし。到達後も累積が変わらず矩形が移動した例がある。速度0の対照56件はこの式の対象外。

**DYNAMIC・連鎖指定の読込**　別に next3 を持つ親なし定義で joint_skill、next_last、next_first のうち1つだけ on。range（省略,0,10）×func（省略,missile）×speed（800,1000,2400）×start_degree_type（省略,4,6）で各54件。全件 time 省略は0、range 省略は0。+26Eh と +24Ch の組は順に (1,−3)、(1,0)、(0,0)。この162件は読み込みのみ。上の更新試験も time=0 での削除、子の生成位置、実際の着弾、特殊軌道、簡易戦闘は未測定。

#### 通常戦闘での消滅時刻と再接触（ver0.67、DYNAMIC・既存記録の再集計）

上の更新試験で未測定だった消滅時刻を、正の射程・正の一定速度で後続指定のない通常直進弾について追試した。誘導、追従、波動、能動相殺、特殊な二段待機は集計から除いた。出生と消滅を同じ弾の識別子・部品・開始フレームで対応付け、フレーム差を寿命とした。

- 接触を調べない `damage=-3` の183種類、8,245発（部品ごとに最大400発）。全件で寿命は `初期待機 + ceil(range / 速度) + max(1, time)` と一致。速度は読込後の値。time の内訳は省略5,474発、`@` 38発、明示0が159発、正値2,574発。例えば射程60、速度6、初期待機なし、time省略なら式の予測は11更新で、最終移動と消滅が1更新ずれる。
- ダメージの記録がある time 省略の63種類、463発。ダメージ記録には弾の識別子がないため、同じ部品の弾が生存中に重なった場合は試行境界をまたぐ重複も除外し、時刻と部品で対応付けた。hard 省略または off の448発は全てダメージ記録が1回で、その翌更新に消滅した。うち onehit 有効は1種類3発のみ。
- 残る hard 正値の15発（2、7、10のいずれか）は全件で上の射程による寿命と一致。うち6発で複数回のダメージを記録し、各弾内の間隔は hard の正の整数倍だった。例えば hard=2 で出生後21、23、25、27、29、33更新に記録し、41更新で消滅した例がある。探索の機会が来てもダメージが発生するとは限らない。

ダメージ群には範囲攻撃57発と相殺の受け側指定399発が含まれる。相殺発生時の寿命、同フレームの複数対象への命中数、対象ごとの再命中、onehit と正の time の併用は今回の集計では確定しない。

#### 後続を持つ直進弾と、加速誘導弾に併走する周期中継（ver0.67、DYNAMIC）

**通常戦闘の既存記録を再集計**　上と同じ出生・消滅の照合と同一部品の重複除外で、後続を持つ通常直進弾も調べた。条件は正の射程、正の一定速度、time 省略、威力式あり、next 系の指定あり。誘導、周期、初回連鎖、連結、onehit、能動相殺は除外。132種類1,542発で次の結果を得た。

| hard | ダメージ記録 | 発数 | 消滅時刻 |
|---|---|---:|---|
| 正値なし | あり | 1,085 | 最初のダメージの翌更新 |
| 正値なし | なし | 399 | 上の射程による寿命と一致 |
| 正値 | あり | 42 | 同上 |
| 正値 | なし | 16 | 同上 |

**別試験・加速誘導**　通常戦闘の2記録で、同じ32×32、速度200、射程800、homing=0.7、resize_interval=2、resize_s=100、resize_s_max=1600 の本体と周期中継を比較。どちらも damage・time・str は省略、next_last 有効。本体は next3、周期中継は next と next_interval=2 を持つ。開始フレーム、消滅フレーム、消滅時矩形の組を多重集合で突合すると、36組と9組で全件一致した。

- 寿命は33～39更新の18組と64更新の27組。接触で寿命が短くなる本体と同様に周期中継も止まると解釈できる。
- 出生からの経過を1始まりとし、消滅更新を除く偶数更新に各1回、64更新まで続いた場合だけ消滅更新にも1回と予測。通常周期923＋末尾22、通常周期223＋末尾5。実測の周期子の出生945件と228件は**各フレームの件数まで一致**した。
- この集計は親子のポインタを直接追っていない。射程到達と接触終了は寿命・静的処理との照合による推定。速度の異なる中継や、能動的に相殺する弾は対象外。

#### 非接触中継の端数と終了時の後続（ver0.67、DYNAMIC・MODEL）

前記の `ceil(range / 速度)` は、移動回数を求めるときに端数の累積が境界をまたがない範囲の近似。通常戦闘で `joint_skill` が有効な正速直進の中継に、数学的な商より1回多く移動する例があった。time はいずれも省略。出生・消滅は部品名、弾の識別子、開始フレームで対応付け、同一部品につき最大100発を集計した。

| speed 指定 | 射程 | 初期待機 | 商の回数だけ単精度で加算した距離 | 実測寿命 | 発数 |
|---|---:|---:|---:|---:|---:|
| 80 | 40 | 2 | 50回で39.999981 | 54 | 359 |
| 360 | 90 | 0 | 25回で89.999977 | 27 | 83 |
| 480 | 48 | 0 | 10回で47.999996 | 12 | 24 |

**再計算方法**　読込後の速度を単精度にし、距離0から1更新ずつ同じ速度を足して毎回単精度へ丸める。初めて射程以上となった加算回数に初期待機と `max(1,time)` を足す。上表の466発で一致。加算前の射程検査と整合する。表の距離はモデルによる計算値で、実行中のメモリで直接測った値ではない。

**終了連鎖の観測**　別に記録単位で先頭の後続部品の出生数を調べた。speed=480 の15発と360の12発で、各中継の消滅フレームに後続がそれぞれ15発、12発生まれた。speed=80、初期待機2、next_interval=4 の680発の記録では、出生から6、10、…、50更新後の周期分と54更新後の終了分を各1回として合計8,840発。実測と各フレームの件数まで一致した。54更新後に周期分と終了分を両方足すと過大になる。親子の直接対応は追っていない。

正の一定速度、正の射程、初回連鎖・回転・追従・誘導・相殺なしの非接触中継を同じ方法で集計した。joint_skill 有効の212種類5,148発中5,143発、joint_skill なしで damage=-3、next_last 有効の154種類1,887発中全発が寿命モデルと一致。例外5発はいずれも同一部品で同じ位置から発生し、1更新で削除されて終了時の子は現れなかった。同じ記録内で別の位置から生まれた同じ部品の5発は3更新で削除され、5回とも終了時の子が現れた（試行境界をまたぐ1発も含む）。前者は矩形の上端が負だが、上側には余白があり、当該記録に戦場の判定矩形がないため、場外判定が原因とは確定できない。

### 初期不透明度が非正の場合の上限適用と反転（ver0.67、EVID-0283、DYNAMIC）

初期値の正規化と更新時の上下限処理を分けて追試。親なしの合成 missile、幅・高さ8、速度0、time=100、接触相手なし。0x599BD0 で読んだ Skill+24h を、生成時の転記 0x548D3D–40 と同じく合成弾の +5Ch に設定。0x54BA00 の更新直後に +5Ch を記録した。初期 a=0 の85件と負値2件（設定の重複を含み、異なる数値の組は33通り）で全件読込値255。各12更新、代表例を示す。

| a | resize_a | 間隔 | 追加指定 | 更新1から12の不透明度 |
|---|---|---|---|---|
| 0 | +6 | 2 | 上限144、反転12 | 255,144,144,144,144,144,144,144,144,144,144,138 |
| −50 | −30 | 3 | 下限60、反転80 | 255,255,225,225,225,195,195,195,165,165,165,135 |
| −30 | −50 | 5 | なし | 255,255,255,255,205,205,205,205,205,155,155,155 |

先頭例で上限144は読込時にも更新1にも適用されず、最初の周期である更新2に適用。更新12は反転後の符号で144から6減る。負の初期値をそのまま保持して変化量を加算する場合とも異なる。既報の 0x599D41–68 と 0x54BD61–99 に対応。実弾生成、画面の頂点色、合成結果、他の移動型はこの実測に含まない。

### damage の明示解除と通常接触時の連鎖入口（ver0.67、EVID-0283、DYNAMIC）

上記の接触周期を親子定義・重なり有無で追試。0x599BD0 で合成 missile を読込み。親なし／親に damage=−3、子の damage（省略、@、off、−3、−2、−1、0、1、3）、hard（0、2）、speed（0、100）、next_last（off、on）の直積144件。幅高さ32、time=76、range=200、str・next_first・next_interval・後続参照なし。親ありで子が省略なら +24Ch は−3、@ と off はいずれも0。親なしの3通りはいずれも0。

0x54BA00 に対して、対象なしと、敵1体を矩形に重ね続ける条件を各8更新。敵は +65h=1、+66h=0、半径8。単体探索 0x4E5860、接触関数 0x54DAE0、連鎖入口 0x54DCA0、更新後の +F8h を観測。親あり、hard=0、next_last=on、敵ありの場合を抜粋。

| 子の damage | 停止時の連鎖入口到達 | 速度1の直進時の連鎖入口到達 |
|---|---|---|
| 省略 | なし | なし |
| @、off、0 | 更新1 | 更新1 |
| −1 | なし | 更新1 |
| 3 | 更新4 | 更新4 |

**MODEL**　更新前の活動番号 f を0から数える。周期条件を「hard が非零かつ f が hard の倍数」とする。+F8h が未設定で damage≧−1 のとき、停止なら f=damage または周期条件、直進なら f≧damage かつ（hard=0 または周期条件）で探索。重なりありなら探索時に接触と連鎖入口を各1回通り、hard=0 の場合だけ +F8h が立つ。計2,304更新で全観測項目と一致。連鎖入口は計252回。例えば停止・damage=3・hard=2 は更新1,3,4,5,7で到達。next_last の on/off による接触側の入口到達差はなかった。

実際の後続先は指定していないため、入口到達は子生成数を意味しない。+F8h を立てた後も停止弾の経過は進む。期限切れ時の再呼出・表示・HP変化・範囲接触・簡易戦闘は未測定。

### 方向指定の競合と直進速度の反転（ver0.67、EVID-0283、DYNAMIC）

**読込**　0x599BD0 で合成 missile。direct（省略,roll,on,off）、d360（省略,on,off）、角度指定（d360_adj の省略,−90,0,30,90,180,270,360,@ および別綴り 360adj=90,d360adj=90）、start_degree_turnunit と send_image_degree（それぞれon/off）の直積528件。

- +3B1h は d360=on または direct=roll のとき1。d360=off と direct=roll の同時指定も1。+3B0h は direct=on かつ +3B1h=0 の場合だけ1。
- +3B8h は回転印の有無と独立して正規名の数値をラジアンに換算。90 は約1.57079637、360 は約6.28318548。省略・@・上記別綴り単独では0。角度が保存されることと実際の回転適用を分ける。+2D8h と +1CEh はそれぞれの on/off に一致した。
- 既報の 0x59D4E4–5D3、0x59D68E–6A5 を補足。画像の頂点、発射者の向きの更新と後続への角度伝達は未測定。

**更新**　幅高さ8、range=1000、time=100、接触対象なし。speed（−200,0,200）、resize_s（−100,100）、resize_s_min（省略,−200,−100,0,100）、resize_s_max（省略,−100,0,100,200）、resize_interval（1,2）の直積300件。合成弾の +E8h と +F0h に読込後の基準速度を転記し、0x54BA00 を各12回実行。

**MODEL**　更新1始まりの周期該当回で現在速度に変化量を加算、上限、下限の順に制限。非零の各指定は0.01倍。上下限の省略と0はこの試験範囲では制限なし。下限が上限より大きい条件も含め全3,600更新の現在速度と一致。実際の既定限界の大きさはこの試験からは決まらない。基準速度0の100件は現在速度が非零になっても矩形と累積距離が変わらなかった。

**追加4件**　range=100、speed=1500、resize_s=−1500、resize_s_start=5、resize_interval=1、下限を省略,0,−200,100とした。省略と0は9更新の全記録が一致。更新5～9の速度は15,0,−15,−30,−45、累積距離75,75,90,120,165、到達印は更新9で初めて立った。下限−200では同区間の速度15,0,−2,−2,−2。原点からの正味距離と絶対値の累積は反転後に異なる。特殊軌道・画面上の寿命は別途確認が必要。

#### 使用頻度83位の実配備例：速度下限と短い飛翔・命中時刻

実配備の3部品について、正の初速・負の変更量と正の下限を分けた。原作0.67では実配備の速度属性を、通常 0x54BBD3 と簡易 0x55211A の更新局所へ入れた（接触・描画なし）。速度の初期値／変化量／周期／下限は、ef_knife が 18／−18／2／0.2、kn_arrow が 15／−0.6／5／12、bombarrow が 21／−1.2／5／16。通常・簡易とも、それぞれ局所の年齢2、30、25で下限に達した。kn_arrow の年齢25は倍精度で 12.000000000000002 のため、12と表示しても実際の下限制限は年齢30。比較用の読み込み後の下限メモリ値0、および高い下限5／14.9／20.5との18条件・1,260更新は、周期の回で加算して下限を適用する式と一致。メモリの下限0は合成対照であり、原作DATの0が下限を指定する意味ではない（上記の読込試験参照）。

EXは隔離した空地で、登録済み術者の技を対象グラフに絞り、通常の攻撃命令で左右両方向を試した。床だけを変え、相手を高HPにした。同時に画面出力側で対象の描画行だけを残した／除いた実GPU画素を照合。年齢は原作局所とは別のシミュレーション更新番号であり、連続する同一画像の表示間隔ではない。

- ef_knife：通常発動から生成された描画行は、配備0.2で最初の4移動更新に約0.2 px/更新、比較0ではその区間は移動しない。最初の行から4更新後、配備状態のGPU差は右476・左468画素（該当行の有無の差、比較0との画素差そのものではない）。高い下限でも初回の相手HP減少は全6条件で更新62、348。描画行が複数なので、任意の1行の不在は個々の弾寿命や未生成を意味しない。
- bombarrow：両向きとも描画行開始77。配備16と比較0は範囲内の軌道・採取GPU画素数・初回HPが一致。この距離では差が現れない。比較20.5に限り、開始18更新後の画面投影上の中心が右約18.2 px・左約18.5 px進んだ。同一時点の描画を除いた場合との差は、右1,986→1,900画素、左1,817→2,011画素。初回HPは右104→101、左107→102に前倒しで、減少量792は不変。高い下限は表示だけでなく命中の時刻も変更する。
- kn_arrow：この配置の全6条件で初回HP減少は65・674。比較可能な飛翔描画行は採取できず、画素・軌道について結論は出さない。

原作比較は更新局所のみ。EXの上記結果は当該配置・発火と対照に限定し、素材そのものの変更や他の速度の上下限・着弾距離全般の仕様は導かない。

### next の単一名と一覧風の文字列（ver0.67、STATIC・DYNAMIC）

通常の `next` は次節の `next2`・`next3` と異なり、コンマがあっても一つの名前を保持する。0x59A63E–668 は 0x4647D0 から文字列を得て、0x59A66B 以降で Skill+8Ch に格納する。通常弾で他の優先枝が選ばれていなければ、0x54DD93–A1 は +9Ch の長さを見て +8Ch の名前を渡す。0x467932–52 で名前の登録表を検索し、未登録なら 0x46797B–9BF で技能を構築して 0x599BD0 を呼ぶ。未登録だから直ちに NULL とは限らない。

隔離した起動プロセスで、一覧風の記述を持つ三つの親について 0x4647D0 の戻り値と、0x599600 で初期化して 0x599BD0 で読み込んだ Skill+8Ch を比較した。名前を記号に置換すると2件は `A, B`、1件は `A*2,B*3,@*2` の形式で、空白・コンマ・反復数を含む全文が両方に残った。全文を1個の名前として同じ読込関数へ渡すと、3件とも func・幅・高さ・速度・射程が0で next が空。別の未定義名1件も同じ結果。対照として A と B を個別に読むと全6件で幅・高さが正だった。

これらの記述から A と B の個別発生数を数えない。比較は通常の読込と上記の名前選択経路に限る。未定義名による空部品の実際の生成・除去、別の区切り記法、簡易戦闘では未確認。

### next2・next3 の繰返し記法と color の読込追試（ver0.67、EVID-0283、DYNAMIC）

親なしの合成定義（func=missile、w=h=8）を 0x599BD0 で読み、復帰後の値を記録。以下の A・B は相異なる自作の短い英数字名の略記。発動結果とは区別する。

- REF_SIMPLE_BATTLE_ENGINE.md の 0x59E8CD～0x59EA22 の一覧追加処理を追試。next3 のみ指定した13条件のうち、別名を列挙した1、31、32、33、64、128、256、257件の8条件は Skill+0xB8～+0xBC の始端・終端の差を28で割った件数と全要素の文字列順が入力と一致。32件を超えても保持した。257件が上限とは判断できない。
- 残る5条件で `A,A,B` の重複、`A,@,B` の中央の @ は残った。`A*3,B` は A が3個と B が1個。単独の `@` は空一覧。一方 `A,,B` は A と、先頭にカンマが付いた文字列 `,B` の2要素になった。この1例から一般的な空欄規則は決めない。
- 別の12定義で next2（+0xA8～+0xAC）と next3 に同一入力を指定。両一覧は全12組で同じ。A の反復数 0、1、2、3、4、5、10、33 を含む試験で、`A*0,B` は B のみ、`A*2,B*3,A` は A,A,B,B,B,A、`A * 3,B` は A,A,A,B。`@*5` は文字列 @ が5要素、`A,@*5,B` は7要素。単独 @ による空一覧と区別が必要。@ の名前解決、選択確率、同時生成の可否や他の参照欄は未検証。

**color**　§38.1a の整数合成と照合。color のみを変えた19条件で Skill+0x2C の32bitを観測。省略と単独 @ はいずれも 0x00FFFFFF。例として `1` → 0x00010000、`1,2` → 0x00010200、`1,2,3,4` → 0x04010203、`1,-1,2` → 0xFFFFFF02、`0,0,256` → 0x00000100、`1,2,1024` → 0x00010600。成分を先に0～255に制限すると一致しない。通常弾生成の 0x580EB5～BD で下位24bitを取る点は既出の静的確認。今回の実測は読込までで、描画結果や親からの継承は含まない。

### attr の選択関数と str の倍率省略（ver0.67、EVID-0283、DYNAMIC）

親なし合成定義83件を 0x599BD0 で読み、Skill の +110h、+27Ch、+280h、+288h、+A18h、+A1Ch を記録。§38 の静的結果および REF_BATTLE_AI_MORALE.md の 0x59FA40 の表を追試した。

- heal の19既知名で比較・除外の両アドレスは既報の表と一致。大文字 HP、ch、unknown は文字列が残るが両アドレスは0。単独 @ と省略は空文字列で両方0。missile に hp を指定しても両方0。誤記を模した sttr=hp のみでは func 省略・heal・missile とも属性名は空。func 省略時に attr=hp と sttr=mp を併記した場合は attr=hp 単独と同じ hp になった。
- 読み込んだ +A1Ch の除外関数8個を合成候補に対して呼び出した。Unit+0xBC から +0xD4 の7整数に −1、0、1 を各々入れた全2,187組。poi、para、sil、conf、ill、stone、fear は対応値が正の729組ずつで除外、all は全値が正の1組だけで除外。計17,496呼出しで表との不一致0。状態の付与・解除成功や実際のAI選択までを示すものではない。
- missile の str に attack、magic、attack_magic、attack_dext、magic_dext、fix、none を指定。種別は順に1～6、0。各々で倍率省略、*0、*1、*100、*-25、*135 の6条件を測定した。+280h は順に 0、0、0.01、1、−0.25、1.35。**種別だけの指定は100%にならない**。none でも倍率は保存される。str=100 は種別0・内部倍率1、単独 @ と数値0は種別0・内部倍率0。空白を含む attack * 50 は種別1・内部倍率0.5。
- attack_magic*100 の +288h は str_ratio 省略時1、−50、0、50、100、150、200 指定時はそれぞれ指定値の0.01倍。**str_ratio=@ は0**。親付きの場合や種別0の接触・威力処理は今回の試験に含めていない。

### 命中光の空き枠と不透明度変化の綴り（ver0.67、EVID-0283、DYNAMIC）

**画像記録**　[通常弾の命中光 §39.2](REF_SIMPLE_BATTLE_ENGINE.md) と本資料の画像選択試験を接続。親なしの合成技を 0x599BD0 で読み、通常画像（+3F0h）と命中光（+6F4h）の各32枠を観測。1枠24バイトの全てが0なら空とした。通常は anime=3、image は B と B0 の2条件。B は番号なしが存在せず連番0～5だけが登録された名前、B0 はその先頭の名前。flash=1、flash_image は B・B0・省略、flash_anime は下表の10条件で計60件。

| flash_anime | 省略 | 0 | 1 | 3 | 7 | 33 | −1 | −3 | −33 | @ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 読込後 +6F0h | 3 | 0 | 1 | 3 | 7 | 32 | 1 | 3 | 32 | 0 |
| flash_image=B の非空枠数 | 3 | 0 | 1 | 3 | 6 | 6 | 0 | 0 | 0 | 0 |
| flash_image=B0 の非空枠数 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 3 | 32 | 0 |
| flash_image 省略、image=B の非空枠数 | 3 | 3 | 3 | 3 | 3 | 3 | 1 | 3 | 32 | 3 |

明示2行は通常画像に依存しなかった。image=B0 で flash_image を省略した場合は全て空。いずれの行も非空枠は先頭から連続。特に flash_anime=@ の読込後枚数は0で、省略時の3とは異なる。また通常画像からのコピーでは記録の有無と利用枚数は独立していた。画面に表示された枚数は未計測。

**変化量と間隔**　func=missile、time=500、damage=−2、幅高さ8、速度0。初期 a と変化量の組を (50,+50)、(255,−50) とし、変化量の欄を resize_a または risize_a、間隔の欄を resize_interval または risize_interval、値を0、1、2、3とした32件。通常更新 0x54BA00 を各12回実行した。

- risize_a では全件で弾+5Ch が初期値のまま。正しい resize_a で risize_interval を指定した場合は数値にかかわらず Skill+348h が1で毎回変化した。両方が誤記なら +348h は0。
- 正規の両欄では間隔0は1になり、それ以外は指定どおり。活動回数を n、読込後の正の間隔を I として、初期値に変化量×floor(n/I) を加え 0～255 に制限するモデルと一致。変化量が無効な場合の据え置きも含め384更新を確認した。別の変化欄・反転・開始待ちがある場合にはこの限定式を適用していない。

### Vahren701 の画像名検索と欠落記録（rank 08、2026-12-15、STATIC / FILE / MODEL）

対象は提供済み Vahren701 の PE32。ver0.67 の公開証拠 EVID-0283、REF_SIMPLE_BATTLE_ENGINE.md §51.1、上記の画像記録の実測（PR #113）と照合した。今回の新規部分は V701 の検索・格納経路であり、既出の連番規則や方向表そのものを新発見として数え直さない。

- V701 の 0x421070 は検索文字列を構築する。長さ0の分岐 0x4210BB–0x4210D8 は 0xABE5F0 と 0xABE600 の合計24バイトを出力へコピーする。非空の場合は 0x6B9380 の木からバイト列と長さを比較して探す（0x421140–0x421288）。大文字小文字の変換や共通先頭だけでの一致を行う処理はこの局所にない。成功側 0x421291–0x4212A9 はノード+28h/+38hから24バイト、失敗側 0x4212D6–0x4212EC は長さ0と同じ既定記録をコピーする。検索失敗を直前の成功記録で補う分岐は見つからない。既定記録は PE の .data のファイル非格納かつ仮想範囲内（初期ロード時はゼロ埋め）。実行中の間接書込み・初期化後の値は未検証であり、常時ゼロと断定しない。
- 技ローダの 0x55648A–0x55650C は +390h>0 で0始まりの番号を文字列化し、0x5564D4から同検索関数を呼び、+398hから24バイト刻みに保存する。0x55654D は単一画像経路、0x5565BD は方向画像経路の呼出し。同じ名前検索が各スロットに適用される。方向名表 0x63F860 とUV表 0x63F840 は既出の ver0.67 表（0x68D908 / 0x68D928）と16要素すべて一致する。0x556590–0x556601 は8回の独立した検索・記録書込み・UVコード書込み。欠けた方向に別方向の成功記録を補う処理はこのループにない。@@印の保存は 0x55662B、後段の選択・UV・実際の描画は別検証。
- FILE：ver0.67 の画像音声除外配布の script DAT 590件を CP932 の限定的コメント除去・行頭キー照合で走査。image 7,761、anime 2,089、direct 178 行の代入（技能以外の構造体も含む、継承や資産解決の件数ではない）。V701 の script 250件は同じ字句抽出で有効な代入を取得できなかったため集計比較に使わない。形式・文字コード・前処理を別途調査する。
- 検証：V701 の18箇所の命令とオペランド、2版の方向表各16要素、既定記録24バイトの仮想範囲を確認。MODEL は自作6名の存在/欠落の全64組、空名・大小文字違い・共通先頭・番号欠落・方向名欠落を含む12検索、計768条件。バイト順の二分探索と辞書の完全一致が一致。これは既定記録をゼロと仮定した検索モデルで、原作機械語の実行試験ではない。

残件：V701の実行時の既定記録、描画で空記録を棄却する条件、実際の方向選択・角度境界、通常/簡易の全分岐、移植での大小文字・欠落スロット保持と代替表示を比較する。合成の非対称な方向画像、番号0/2のみ存在、名前の大文字違い、空名、明示名の全欠落を別の受入条件にする。原作素材・定義本文は掲載しない。
### sound の反復展開と rush_interval の明示解除（ver0.67、EVID-0283、DYNAMIC）

上記 sound / rush の静的確認を親なしの合成定義241件で追試した。0x599600 で初期化し 0x599BD0 復帰後の値を読んだ。画像や音源の登録、発音、実際の弾生成はこの試験の対象外。

**sound**　missile 16件。+30h と +34h の差を28で割った件数と各文字列を観測。x、y は合成名の略記。

- 省略と単独 @ は空列。`@*3` は @ が3枠、`x,@,y` の中央は @ のまま。`none*2,y` は none,none,y、`x,none,y` の中央は none のまま。名前 none が再生時にどう扱われるかは別の問題。
- `attack` と `attack*1` はともに attack0,attack1,attack2。`attack*2` と `attack,attack` はいずれも attack が2枠だけ。`x,attack` は2枠のまま、大文字始まりの Attack はその1枠のみ。反復展開と「ちょうど1項目」の判定の順序を区別できる。
- `x*0,y` は y のみ。`x*3,y*2` は x,x,x,y,y。`x * 2, y` と `x,x,y` はともに x,x,y。

**連射**　func（missile、sword、heal、summon、未指定）× rush（未指定、0、1、3、−1）× rush_interval（未指定、0、1、4、5、−1、−2、off、@）の225件。全件で +74h は rush 未指定が0、他は指定整数と一致。+78h は上の間隔の順に 5,5,1,4,5,0,−2,0,5。特に単独 @ は off と異なり、明示0と同じ5。負の整数を一律0に変換していない。読み込み結果が共通でも、各 func の連射回数や処理経路が同じとは限らない。

## V701 の sortkey / fkey：整理後の添字と符号付き比較（2026-12-16、STATIC / FILE / MODEL）

提供された Vahren701 の PE32 を読取専用で確認し、ver0.67（EVID-0283）の rank 05、PR #88 の競合整理、PR #111 の比較器実測と照合した。今回は V701 固有のオフセットと後処理の確認であり、旧版の実測結果を V701 の実機結果に置き換えない。

- V701 0x55354C–0x553563 は sortkey の取得結果の +1Ch を技能 +60h に格納する（旧版 +6Ch）。0x545EE2–0x545EFE は fkey を取得し、文字列長が0なら競合処理を飛ばす。
- 既存グループの比較 0x54610F–0x546115 は新値と記録 +28h の符号付き比較。新値が小さいか等しい場合は 0x54642E の除外候補登録側へ進む。大きい場合は 0x546196、0x5461D6 のグループ記録差替えと 0x5462E6 の旧側除外登録へ進む。従ってこの局所でも同値は後着を残さない。全入力型の変換規則は未確認。
- 0x5464A4–0x546536 は除外候補名を一覧から照会し、該当時は要素を詰め、終端を24 byte縮める。0x546671 は整理後のループ添字を技能 +9C0h に保存する（旧版 +A14h）。0x5466BE–0x5466C4 は比較器 0x53B1F0 をソート入口へ渡す。比較器は +60h が異なるときその符号付き昇順、同値なら +9C0h の符号付き昇順（0x53B1F9–0x53B213）。同値 fkey の勝者を先に sortkey で決める処理ではない。
- 外部互換実装では、fkey 競合を伝達後に整理し、その結果の順序を同値 sortkey の第二キーとする必要がある。独自データの小数順序、表示件数制限は原作互換処理と分離する。既報の外部課題の版差根拠を補うもので、別の欠陥を新規に断定しない。

STATIC：局所命令22箇所と名前文字列2件の一致を確認。FILE：ver0.67 の script DAT 590件を読み、行頭の字句代入は sortkey 1,174件、fkey 1,956件（継承、コメント、ブロックの厳密な解析ではなく頻度台帳の分母とは異なる）。MODEL：符号境界を含む7種のキーと4種の添字の全784順序対、同一グループ3件の7種優先度・6入力順（2,058固有条件）を独立した最大値選択と比較した。後者は無関係な3種の sortkey の組合せも反復したため実行回数55,566だが、固有条件数で報告する。いずれも合成モデルであり原作コードの実行ではない。

未確認：V701 の同名重複除去の全入口、fkey 数値構文・継承、隊長/部下伝達後の実際の再整理呼出し、UI と AI の選択、通常/簡易戦闘および実機比較。外部実装の変更・動的検証なし。


## V701 rank 06: hide_help comparison and six description branches (2026-12-16; STATIC / FILE / MODEL)

This supplements the ver0.67 EVID-0283 rank 06 and the dynamic description tests in PR #111, and the V701 name/help accessors in REF_UI_SYSTEM.md (PR #93). The new scope is the supplied Vahren701 PE32, read-only; it is not a native execution test.

- At 0x557737-0x55776F the description path obtains hide_help through the script-data reference at Skill+9B4h, calls 0x456990 and compares the returned string at +4 with lowercase on via 0x41BE50. AL is saved at [EBP-23Dh]. The helper obtains the C-string length, chooses inline or heap storage (capacity threshold 16), and calls 0x41BEE0. The latter rejects unequal lengths (0x41BEE0-0x41BEE4), compares the bytes and returns AL=1 only for equality (0x41BF41), otherwise AL=0 (0x41BF44). This is a comparison of already-resolved bytes, not evidence about every input syntax or inheritance rule.
- Six local paths have a conditional marker append, unconditional help retrieval/append on that path, newline append, and a second flag check that jumps to the common finalization at 0x55A5AB if set. The marker literals are the same two-byte color introducer in all six; the help keys and newline literals also match. In the third and fourth paths the current node must first equal the original node (0x558A98 / 0x5591B2); a different node bypasses the help block and has a separate flag-dependent exit at 0x558B2E / 0x559248. Thus hide_help does not unconditionally append the help for every descendant.

| V701 marker flag test | Help append CALL | Detail exit branch |
|---|---|---|
| 0x557D95 | 0x557DDF | 0x557E06 |
| 0x558295 | 0x5582DF | 0x558306 |
| 0x558AA0 | 0x558AEA | 0x558B11 |
| 0x5591BA | 0x559204 | 0x55922B |
| 0x55961E | 0x559668 | 0x55968F |
| 0x559AF1 | 0x559B3B | 0x559B62 |

STATIC: 38 instruction/operand assertions and 19 literal assertions passed. MODEL: 12 synthetic resolved byte strings (including empty, on, uppercase, suffix, whitespace and embedded NUL) match the exact two-byte predicate. No original machine code was executed by this model. FILE: all 595 DAT archive entries of the supplied stripped ver0.67 were scanned using a line-start byte regex (not a parser; includes non-script DAT); 314 direct hide_help=on assignments and no other matched values. This count is not the inherited/reachable ledger count, nor a V701 DAT comparison.

Compatibility acceptance: preserve the name and custom help independently of the detail flag, test lower-case exact on versus off/omitted and nonmatching values, and distinguish root and descendant nodes. Do not disable registration, selection or casting merely because hide_help is present. Existing external issue and prior dynamic ver0.67 results remain separate. V701 parser normalization, inherited values, native execution and rendered output, other description paths and external implementation remain unverified.

### ver0.67 追試 — exp_per の親子指定と解除（通常技の読み込み）

上記「33. exp_per の 0 は off ではない」の読込部分を原作実行中に追試した。合成した missile の親なし・親が off・on・50 の4条件と、子の13条件の直積。各定義を別個に初期化（0x599600）し、0x599BD0 の復帰後、Skill+0x2A8 の倍精度値を観測した。プロセスを変えた2回の試験で各52件の値が一致した。

| 子の入力 | 親なし | 親 off | 親 on | 親 50 |
| --- | ---: | ---: | ---: | ---: |
| 欄を省略 | 0 | -123456 | 1 | 0.5 |
| @、0、3.5、bad（各別試行） | 0 | 0 | 0 | 0 |
| off | -123456 | -123456 | -123456 | -123456 |
| on または 100 | 1 | 1 | 1 | 1 |
| 1、-1、17、50、150 の順 | 0.01、-0.01、0.17、0.5、1.5 | 同左 | 同左 | 同左 |

子で欄を省く場合と、子で @ を書く場合は異なる。後者では親の off も解除され、明示 0 と同じ値になる。3.5 も今回の入力では整数 3 に切り捨てた結果にはならなかった。数値の形式全般や負倍率での付与結果には一般化しない。既報の 0x551E50 の計算・重複防止・レベル上昇はこの試験で実行していない。

### ver0.67 通常弾の後続名選択と検索失敗時の位置（0x54DCA0）

既報の優先順と一覧読込に対する局所追試。実行中の原作で合成した missile 定義を 0x599BD0 に渡し、合成弾の +0xB0 に載せて 0x54DCA0 を反復。**名前検索 0x4678A0 は試験用に置換**し、要求名を記録した。成功時は機能番号3の代役と効果を適用しない接触条件、失敗時は NULL を返した。観測したのは検索要求と弾 +0x1AC の値。実際の名前解決や子の生成数ではない。

- next=N、next2=A*2,B、next3=C,D、next4=X、next_order=on の各有無32通り。別に順次 next2=A,@,B または A,Z,B、next3=C,@,D または C,Z,D の4通り。@ と Z だけ失敗を返す。各定義につき接触引数の有無と +0x1AC の初期値0・2・5を組み合わせ、同じ弾で6回呼んだ。別プロセス2回とも216組×6回の要求列と位置が以下の条件に一致した。ランダム側は選択された名前の集合と1件であることを判定した。
- 接触なしで next4 があれば X（next3 が C,D なら X,X）、それ以外は C,D → N → next2 の順で最初に存在する欄だけを使う。別の欄を使った場合は +0x1AC は変化しない。ランダムの A,A,B では各試験54回中 A が36回、B が18回。独立な乱数列や長期確率の証明ではない。
- 順次 next2 は **弾の +0x1AC** を参照。0x54DE7E–86 は件数以上なら選択前に0へ戻す。3件で初期値5なら先頭であり、5の剰余の位置ではない。0x54DEF5 の検索直後に 0x54DEFA で加算し、0x54DF05–07 の失敗判定より早い。したがって初期値0で A,@,B なら要求は A,@,B,A,@,B、復帰後の位置は 1,2,3,1,2,3。失敗枠を除いて縮めるとずれる。
- **連射時の開始位置（ver0.67、STATIC）**。上記の「初期値5」は弾の +0x1AC に直接5を書いた場合。通常の連射で生成する6発目（0始まりの発射番号 i=5）とは区別する。連射オブジェクトの +0x1F0 は0から始まり、0x55036B–37F などで生成関数 0x580280 の第4スタック引数として渡し、0x5503BE で増やす（REF_SIMPLE_BATTLE_ENGINE.md §37.4）。生成側 0x581189–1B4 は Skill+0xA8 と +0xAC の差を28で割って next2 の枠数 N を得る。N≠0 なら [esp+0x124] の i を N で符号付き除算し、**余りを新しい弾の +0x1AC に保存**。N=0 ならこの除算と書き込みを飛ばす。対応経路 0x54901E–045 でも [ebp+0x10] を同じ方法で処理する。
- したがって通常の非負の連射番号で next2=A,B,C を順次選択する場合、各弾の初回要求は A,B,C,A,B,C,… となる。i=5 では生成時に2を保存し、選択時は C を要求する。既存の弾を繰り返し使う場合の範囲外リセットと両立する。これは生成時の命令と前記の選択試験をつないだ局所例。生成失敗、候補より優先される指定、各弾の複数回の発火、実戦での到達数は含めない。
- next3 の C,@,D と C,Z,D はそれぞれ2件目で復帰し、D を要求しない。これは検索が失敗した場合に限る。実際に @ や任意の未定義名がどう解決されるか、連射時の初期位置、子の目標変更、近接・簡易戦闘はこの試験からは確定しない。

### learn の前に行う class の change 反復（ver0.67、STATIC・MODEL・実機）

[UnitDef_ApplyClassSkills](reference/symbols/0058AFA0.md) は、転職の条件を満たす間、転職先の class でも再び change を調べる。同じレベルを条件にした次の段も、この呼出しの中で処理し得る。

**STATIC**　0x58AFE6–0x58B00E は現在のクラス名（+0x54）、文字列 class（0x627804）と change（0x6277FC）を使って 0x464C90 を呼ぶ。取得側の 0x464F0C–0x464F56 はキーが見つかると値の名前と整数（レコード +0x20）を取り出す。

1. 0x58B055–0x58B06F は取得した名前が空、または本人のレベル（+0x168）が指定整数より小さいときに 0x58B181 へ抜ける。符号付きの比較で、等値なら進む。
2. 0x58B080–0x58B089 は +0x54 に次の名前を代入して 0x58C0E0 を呼ぶ。続く 0x58B09E の判定が偽でも 0x58B0A5 から 0x58B11D へ合流する。0x58B166 と 0x58B17C の戻り先はいずれも 0x58AFE6。learn の取得はループを出た後の 0x58B1E8 以降。
3. この比較・代入区間では、変更前後のクラスが固有か一般かを比較する分岐や、前段の閾値より高いことを求める比較を確認しなかった。

**MODEL**　解決済みの A→B・B→C をともにレベル15、C→D を25とする合成例。レベル14、15、24、25、35の到達先は順に A、C、C、D、D。C の取得結果が空なら35でも C に止まる。

**実機・合成定義**　ver0.67 で class の親に `change = D * 25` を明記し、子の指定だけを変えて試した。0x4647D0 の6,000回目の呼出しが戻った時点のデータを使い、0x58B00E の呼出しと同じように 0x464C90 にクラス名・change・class を渡した。起動を2回行い、合成9件について同じ名前と整数を取得した。以下の記号は説明用。

| 定義 | 条件 | 取得した名前・整数 |
| --- | --- | --- |
| 親 P | unique は off、D * 25 を明記 | D、25 |
| 子 A | unique は on、fkey は親と別、change は省略 | 空、0 |
| 子 B | unique は on、fkey は親と同じ、change は省略 | 空、0 |
| 子 C | unique は off、fkey は親と別、change は省略 | 空、0 |
| A の子 | change は省略 | 空、0 |
| 子 E、D | それぞれ change に @ を指定 | ともに空、0 |
| 子 F、G | F に A * 15、G に F * 15 を明記 | 順に A、15 と F、15 |

この取得経路では、子で省略した change に親の変更先とレベルを補うと実測と食い違う。子の unique や fkey だけで親からの補完を判断できる結果も得られなかった。

**未確認**　静的に19命令と文字列2点を照合した。実機で測ったのは読込後の取得結果まで。親子を格納する内部処理、存在しない変更先や循環定義の扱い、実際のレベル上昇から変更後の他の処理を経た最終状態は未確認。

### learn の同段習得と挿入位置（ver0.67、STATIC・MODEL）

[UnitDef_ApplyClassSkills](reference/symbols/0058AFA0.md) の習得処理を補足する。作成時の呼出しは 0x583585、レベル更新時は 0x575935 と 0x58AE65。以下は同関数内の局所経路で、技名と段を解決した後の話である。

**STATIC**　0x58B1E8–1FA で unit の learn を取得し、0x58B274–276 で結果の一覧が空のときだけ class の learn を取得する（0x58B28D–2A2）。両者の一覧はここで連結しない。

1. 0x58B381 で現在段を 1 に初期化。0x58B3AD–3B8 でレコードの +0x20 が非零なら、その符号付き整数を現在段とする。零なら名前側へ進む。この分岐だけで生の「0」や特殊記法の解釈は決められない。
2. 名前側の 0x58B3BD–3D4 は、現在段の絶対値が本人のレベル（+0x168）以下のときだけ、その絶対値で最高段を更新する。したがって末尾に数字だけあっても最高段にはならない。0x58B3D8–42F では名前をキーに、符号付きの段を作業用の木へ登録する。同名が既にあれば 0x58B3F7 で旧要素を処理する。
3. 0x58B470–4AC は最高段に対応する名前を既存一覧（+0xEC～+0xF0）で探す。欠けている名前があれば 0x58B4D1 で [技能一覧を再構築](reference/symbols/0058C0E0.md) し、二巡目に入る。すべて見つかればこの再構築・追加入力は省かれる。
4. 0x58B4DC–64F は元の一覧を先頭から再走査する。0x58B518 と 0x58B549 で、現在段とその名前に登録された段の絶対値がともに最高段と一致すれば、0x58B57F で名前を解決する。**同段の複数名は記述順にそれぞれ処理される。** 数値順に書かれていない場合も絶対値で比較する。
5. 0x58B5C0–628 は解決結果の各要素について、木から得た段が非負なら末尾へ追加（0x58B5E1）、負なら先頭側へ挿入（0x58B608）。挿入位置は 0x58B4D8 で零にし、0x58B60D で挿入ごとに 1 進める。別の名前に移っても先頭側の順は保たれる。続く delskill2 の削除処理（0x58B677–788）と [後処理](reference/symbols/0058DA40.md)（0x58B798）により、最終的な所持数・表示順は変わり得る。

**MODEL**　再構築する場合を仮定し、各名前が同名の1件に解決する合成例を使った。段5に A,B、段−5に C,D、段10に E を置くと、Lv5では C,D、基本一覧、A,B の順となり、Lv10では基本一覧と E になる。段1の A、段10の B、段5の C の順なら Lv10で B が対象となる。

別に、段 p に A,B、段 q に C、段 r に D を配置し、p,q,r をそれぞれ ±1,±2,±3、本人のレベルを 1,2,3 とした648組を計算した。二巡のモデルと、条件を満たす最大絶対値で直接絞って負と正に分ける計算は全組で一致した。複数名が対象となるのは352組。条件内で最後の名前だけを取る対照と選択列が異なるのは408組。これは実機での不具合件数ではない。

**未確認**　局所命令29か所と文字列6か所を照合した。原作での実行、重複名の最終結果、未定義名、名前の展開内容、クラス変更との組合せは検証していない。

### Vahren701 slide reservation and explicit speed coefficient (rank 10, 2026-12-16, STATIC / FILE / MODEL)

Scope: supplied Vahren701 PE32 and ver0.67 (EVID-0283); prior rank 10 audit, PR #86/#87 and the ver0.67 local execution in PR #116. This is a version comparison of the reservation entry points, not a new observation of the existing ver0.67 runtime trace. No original files or raw instruction dump are published.

- V701 loader: 0x55384F stores slide at Skill+208h, 0x553888 stores slide_speed at +210h (integer times 0.01; 0x5530AD/BD initializes the local coefficient from 0x63FF48), 0x5538B5 stores slide_delay at +218h. At 0x5538FE the on branch stores 1 at +21Ch; the alternative 0x55392A stores the integer value. Exact input normalization and inheritance remain untested.
- Context setup 0x44BF97-0x44C018 loads unit_sword_slide, unit_charge_slide, unit_missile_slide with defaults 12, 13, 400, scales by 0.01 and stores at 0x6B9050, 0x6B9048, 0x6B9058 respectively. These are defaults, not the values of every scenario.
- Normal reservation 0x530780: d is the Euclidean distance of the two input points, m is the caller's multiplier, R is Unit+20Ch, L starts as d*m. For func 1/5 (Skill+38h), 0x530851-0x5308CE caps L to R+(R>>1) or 2R respectively, then multiplies L again by m if m>1. Default speed is L times the corresponding context coefficient. **Correction to the wording in the earlier rank 10 audit:** for a nonzero internal slide_speed q, 0x5308FF computes L*q, not (L*context)*q. The equivalent ver0.67 normal sequence 0x57933C-0x57942C stores the default speed separately; the x87 value multiplied at 0x57941E is L, not the stored speed. The simple sequence 0x545043-0x54505F first discards the default speed, then uses L*q. This also explains the already measured four-step undelayed half-path at q=0.25 in PR #116, independent of the default sword/charge coefficient. For other func values the nonzero q replaces the absolute default missile speed (V701 0x5308F7). Do not apply the sword/charge rule to status (func 6).
- In V701 normal mode, for finite positive L/v, integer nonnegative delay D below 999, and safe arithmetic, 0x530975-0x5309C9 computes N=min(999,D+max(1,ceil(L/v))) and stores 2*N at Unit+186A0h. The rounding helper 0x5E91A0 (positive finite SSE branch 0x5E9262-99; constant 1 at 0x6146B0) supports the ceil interpretation. The subsequent loop 0x530A60-0x530ADE builds mirrored integer point pairs; endpoints are the input origin (0x530AE0-0x530B06). The pre-delay branch retains origin; the movement branch adds 0.5 and truncates absolute coordinates. It does not follow that the actual displayed or occupied position has already advanced to the reserved point.
- V701 simple reservation 0x506DB0: 0x506E10-0x506E8D uses Ls=d*m without the normal radius caps and without the second multiplier. Func 1/5 uses Ls*context or Ls*q, other funcs use default absolute speed or q. 0x506E8D-0x506ED4 computes Ns=max(1,min(99,ceil(Ls/vs))) and writes 2*Ns to +186A0h; +1869Ch is zero. There is no delay addition or point-pair loop in this function. This is consistent with the already documented ver0.67 simple reservation. Downstream movement, stamp placement, midpoint child dispatch and callers in V701 are still VERIFY.
- FILE: read-only scan of all 595 DAT entries in the supplied ver0.67 stripped archive, CP932 replacement decode, case-insensitive line-start assignments only: slide 254, slide_speed 161, slide_delay 28, slide_stamp 92. These are lexical counts across all DAT, not effective skills or actual usage. V701 archive has 254 DAT entries; no equivalent attribute count is asserted because its DAT extraction is unresolved.
- MODEL: 4,608 finite rational combinations (func 1/5/2/6; d=1/8/16/64/128/1024, R=8/16/32, m=0.75/1/1.5/2, q=0/0.25/1/4, D=0/1/6/90; default coefficients 0.12/0.13/4). Closed-form reservation lengths matched enumeration of the first integer movement count meeting the modeled distance, with clamps. Normal/simple half-lengths differed in 3,630 combinations; the erroneous context-times-q formula gave a different unbounded movement count in 1,728 combinations (only sword/charge and q nonzero counted). E.g. sword with d=16, R=16, m=1, D=0, q=0.25: L=16, v=4, N=4; q=0 uses v=1.92, N=9. The old double-multiplier formula would give v=0.48, N=34. 25 instruction anchors and 4 numeric constants were rechecked across the two versions. These are static and mathematical checks, not native instruction execution or actual battle counts.
- EX comparison: prototypes-02-09 scripts/classic_skill.gd L517-522 still converts sword/status using a fixed 4px factor; native/core/battle_classic.cpp L524-536 sets one speed and uses abs(slide) after cast. Existing #2277 handles type classification and #2292 handles reservation/midpoint/return. The new acceptance case must also distinguish explicit coefficient replacement from multiplication by the default coefficient, with changed context coefficients and multiple distances. Preserve independent EX behavior.
- Remaining: V701 native local execution, parser inheritance and abnormal values, exact floating rounding/overflow, callers, midpoint dispatch/occupancy/blocked placement, real scene and EX native/runtime comparison. No original runtime claim, no EX code change.

## V701 range/check/time and marked-projectile clock (rank 11, 2026-12-16, STATIC/FILE/MODEL)

Scope: supplied ver0.67 (EVID-0283) and Vahren701 PE32. This supplements PR #86/#87 (ver0.67 normal/simple), #117 and #130 (ver0.67 local execution), and the force_fire/far selection audit. This is a read-only local disassembly and synthetic model, not execution of either game. Distinguish skill activation distance, travelled distance, contact inhibition, post-mark lifetime and unregister request.

### Loader and straight-update branch

| Meaning | ver0.67 field | V701 field / local anchor |
|---|---|---|
| range | Skill+0x290 | +0x248 at 0x554E4B |
| check | Skill+0x294 | +0x24C at 0x554EB3 |
| time | Skill+0x2B0 | +0x268 at 0x554F2F |
| next_last | Skill+0x26E | +0x226 at 0x554648 |

The V701 lookup at 0x554E67 tests presence of check; the absent branch 0x554EA7 copies the already-read range and the present branch uses its own numeric result. These are separate signed integer fields, not a positive-only limit. The parser's treatment of inheritance, explicit reset, and malformed strings is not inferred from these local stores.

The local normal update at 0x50E701?0x50E828 has a straight case (Skill+0x41=0) and a further alternate distance case (not covered by the model). Let d be old projectile+0x100 double, m be projectile+0xF8, s be current speed at +0xE8, and q be the byte at Skill+0x42. The exact producer/meaning of q remains unverified. The initial gate at 0x50E701?0x50E71E is true if q=0 or trunc(d)>=range. If m and that gate are both true, the code skips the distance accumulation block. Otherwise the signed comparison at 0x50E77E tests the selected old distance; at or beyond range it requests next_last through virtual +0x58 only if not already marked (0x50E786?0x50E799), and writes m=1 at 0x50E7B0. For the straight case it adds abs(s) to d at 0x50E7B9?0x50E7D0, including the first newly marked update. The sign-bit clearing mask at 0x640650 confirms absolute magnitude, not signed displacement. A separate conditional reset follows at 0x50E7D8?0x50E804; exclude it from the model.

Only m and the initial gate both true cause the post-mark counter +0x1C4 to increment (0x50E80A?0x50E812). Signed >=time at 0x50E822?0x50E828 goes to the removal path. The contact path has an independent m check at 0x50E8A9. For an initially unmarked straight projectile without collisions, resets or other branches, the old-distance check gives first mark on update 1+ceil(max(0,range)/abs(s)) for finite nonzero constant speed. If already marked before the range threshold, q=0 and q!=0 differ: the former begins the post-mark counter immediately; the latter may continue accumulating until the threshold. Do not assign a DAT attribute name to q without its producer, or infer the actual contact-mark entry conditions from this local case.

The simple straight case (0x514C93?0x514D45) checks nonzero base speed, selects the old cumulative value +0x100 when +0x41=0 and truncates it at 0x514CC6; the signed comparison 0x514D02 has no extra range>0 guard. At threshold, the unmarked next_last case calls virtual +0x58 at 0x514D2A, then joins the unregister request at 0x51595C?0x515985 (including +0x6C=0); otherwise it adds abs(current speed) to +0x100. No normal-style post-mark tail in this local threshold path. The other simple/normal alternate-motion cases, collision writers, initial counter values, vtable target identities, and full unregister-to-destruction sequence are not established by this supplement.

### Verification and remaining work

STATIC: 5 ver0.67 and 25 V701 instruction anchors re-decoded, plus V701 next_last name/store and absolute-value mask checked. FILE: 595 DAT members of the supplied ver0.67 image/audio-reduced archive, CP932 replacement decode, block/line comments removed, line-start signed integer assignments with delimiter required. range 3685 (zero 284, negative 63), check 986 (zero 8, negative 0), time 4009 (zero 144, negative 137). This narrower integer-only count is not the inherited skill frequency, and excludes nonnumeric spellings. No V701 DAT decoding claim.

MODEL: range -2..16, speed {0.5,1,2.5,4,-2.5}, time -1..6, q 0/1, initially marked false/true, initial d=0 and counter=0. In 3040 cases the direct local state-machine transcription agreed with the independently calculated removal update. In 640 premarked positive-range cases the q values differ in when the post-mark clock starts (counts include both time and speed variants). Separate simple threshold loop: 95 cases agreed with the first-mark formula. This uses exact rational arithmetic for these finite inputs and omits alternate distance, reset, collision, and initialisation branches. It is not an emulation or full-game test. Example range=5, speed=2.5, time=4, initially unmarked: mark on update 3 and normal removal request on update 6, simple threshold removal request on update 3.

EX read-only comparison: prototypes-02-09, `prototypes/09_strategy/native/core/classic_core.cpp` lines 618?629 at the time of audit: the common ending block tests positive range and post-motion travelled distance, or elapsed > lifetime, and immediately calls finish. This remains a separate contract from the V701/ver0.67 straight local pre-update threshold and post-mark clock. Existing EX #2293 is the reporting target; preserve independent EX mode and do not treat the unresolved q producer as an implementation requirement. Acceptance: range omitted/0/negative/positive, check absent versus explicit 0, time 0/1/4, signed fractional speed, prior collision mark below threshold, normal versus simple, next_last once, contact inhibition, unregister separately from removal and actual visual position. No native runtime, EX patch or full-game comparison was made.

### 不透明度と変更周期を同じ技能ブロック内で二度指定した場合（0.67）

通常弾の変更時刻は [戦闘研究 §44](REF_SIMPLE_BATTLE_ENGINE.md) を参照。ここではその前段でどの値を読むかを調べた。

**FILE・実行観測**　ver0.67（EVID-0283）。同じ技能ブロック内で同じ属性に異なる値を代入する既存定義を抽出した。DAT 読込後の ScriptData を用い、各技能について 0x599600 で新しい領域を初期化し、0x599BD0 復帰直後の整数を確認した。下表の件数は当該属性を直接重複指定した定義数。親から受け継いだものは数に含めない。

| 属性 | 読取先 | 件数 | 観測結果 |
|---|---|---:|---|
| a | +24h | 3 | 先の値。後の方が小さくても置き換わらない |
| resize_a | +360h | 12 | 先の値。うち7件は先に解除記号を指定して後に負数を指定し、結果は0 |
| resize_a_start | +378h | 2 | 先の値。後の方が大きい場合と小さい場合を各1件確認 |
| resize_interval | +348h | 1 | 先の値。後に長い周期を指定しても変わらない |

**追試と限界**　同一ブロックでの指定順を保持し、上記の位置を同じ技能の読込直後に比較する。変更周期と個別開始については、+34Ch の反転周期、+3A0h・+388h の下限・上限を別に扱う。ここでの結果は読込値についての観測で、個々の技が発動するか、途中で消えるか、描画結果がどう見えるかを測っていない。親と子がそれぞれ一度ずつ指定した場合や、すべての属性への一般化は本試験の対象外。

### 同一技能ブロックの異値重複を一覧型にも広げた追試（0.67）

**FILE**　ver0.67（EVID-0283）の script DAT 590件を走査し、技能ブロック内で同じキーを異なる値で二度指定した197定義、212組、45属性を抽出した。対象は同じブロック内の指定とし、同じ値の反復・イベント名で限定したキー・別ブロックや親子間の上書きは除いた。直前の不透明度・周期4属性18組を含む。出現数は実行回数を表さない。

**実行観測**　原作の DAT 読込後、0x4647D0 の個別値、または 0x599600 で初期化した技能について 0x599BD0 復帰直後の該当欄を照合。確認できた範囲では先の指定が有効だった。次の件数は抽出条件別の内数で、全属性の組合せを任意に変えた試験ではない。

- wait_time 62組、range 17組、sortkey 12組、time 9組、speed・start_degree_type・shake 各8組について、0x4647D0 の取得文字列は先の指定と一致した。speed は格納値 +2A0h の倍精度数が先の値の百分の一となり、range は +290h、time は +2B0h でも先の値と一致した。
- 色は10組で +2Ch が先の指定による合成値と一致した。先に解除すると後に有効色があっても白の既定値となる例を含む。
- sound は4組で +30h、next2 は5組で +A8h、next3 は3組で +B8h の文字列ベクタが、先の候補と件数・順序とも一致した。next2 の5組は先に各6項目、後に解除を指定しており、6項目すべてが残った。offset は先に2項目、後に on とした1組で +134h が2、+1FDh が1。単独 on だけの場合と区別できる。
- 候補一覧は単一値として取得した文字列が空でも、読込後の一覧が空とは限らない。追試時には 0x599BD0 直後の一覧そのものを検査する。色・一覧の格納先は [通常戦闘の研究](REF_SIMPLE_BATTLE_ENGINE.md) と [属性台帳](SKILL_FIELD_COVERAGE.md) 参照。

**限界**　未観測の指定順、未知の属性や同じキーを3回以上反復した場合への一般化は保留。後続技の発火、候補抽選後の実行、音声再生、戦闘中の見た目はこの読込試験とは別である。

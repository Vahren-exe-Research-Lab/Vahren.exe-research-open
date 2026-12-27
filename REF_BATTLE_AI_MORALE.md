# Battle, targeting, AI and morale: curated source map (T012/T013/T024/T028)

Target: ver0.67 original PE SHA256 EVID-0283.
All native statements are STATIC; simulation and original-game behavior remain VERIFY until independently observed.
Original gameplay Golden PASS=0, strict MATCH=0. No B result below is newly promoted to READY.

## T028 10/30 05H/06H bounded retry and mode1 cleanup correction (2026-11-04 curator)

**CURATED_STATIC +2 pre-existing B owner research IDs; new intake/IDs 0.** Current authorized-PC original report SHA256 **2/2**, full original ver0.67 PE hash EVID-0283, historical native window receipts **5/5** plus a new independently hashed 20-byte window at 0x5AC5E3, original direct E8 target pairs **8/8**, and selected JE/JL/CMP native branches were independently matched. Existing PRIVATE B Draft PR #18（非公開の旧出典） head [非公開Gitオブジェクト参照] is the source; no new owner PR/ID or owner branch mutation.

| Source ID, owner report SHA256 | Exact original-x86 facts and correction, not gameplay conclusions |
| --- | --- |
| B-20261030-0515-T028-DUAL-RETRY-POSTRET-MODE1-JUMP-01（非公開の旧出典）; data/T028_RETREAT_DUAL_ATTEMPT_POSTRET_EDGE_NATIVE_20261030_05H.md; EVID-0226 | Native 0x495026 sets trial index 0. In the NULL-link branch, 0x495041/043 SETG yields an index-dependent candidate flag before direct 0x495050 -> 0x5AC1A0 (0 on first iteration, 1 on second under normal valid index). On failure 0x49506A/06B/06E increments and only loops while index<2; Unit byte +0x77 can inhibit the second attempt at 0x49502C/030. Within 0x5AC1A0, 0x5AC3AF/B3 and 0x5AC3B5/B9 gate on candidate bytes +0x77/+0x75; if both zero, **JE 0x5AC3B9 -> 0x5AC5E3** is a real native CFG edge, followed by PUSH1 and 0x5AC5E7 direct E8 to previously-curated 0x598450. Thus the helper after a preceding RET is **statically reachable from this branch**, correcting the older possible RET-implies-unreachable reading; actual runtime reachability and game side effects are NOT shown. Stack [ESP+0x6F] at 0x494F98 versus 0x495596 cannot be assumed identical across intervening SUB ESP. |
| B-20261030-0615-T028-MODE1-CASCADE-DTOR-01（非公開の旧出典）; data/T028_RETREAT_MODE1_CASCADE_DTOR_NATIVE_20261030_06H.md; EVID-0027 | In previously-curated 0x598450, nonzero-mode branch permits 0x598543 E8 -> 0x467DE0 resolver; 0x598548/54A skips the per-resolved-object destruction when EAX is NULL. On non-NULL, 0x598553 moves the returned pointer to EBX and 0x598555 calls 0x463590 with an owner-like argument, then 0x59855A restores EBX from the loop-index local. Separately 0x598591/596 branches on mode, with 0x5985A2 owner-like push and 0x5985A5 another E8 -> 0x463590 on the nonzero-mode path, potentially including a zero-element vector. Downstream 0x4635EE -> 0x4591F0 and 0x4635F4 -> 0x5B6BBB were directly verified here but their bodies/side effects were earlier studied, hence DUPLICATE_LINKED. Full ABI, real vptr/object ownership, exceptional states, double-free safety and actual retreat remain VERIFY. |

**Native SHA receipts (VA,bytes,SHA256):** 0x495020,96,EVID-0077; 0x5AC340,144,EVID-0098; 0x598539,37,EVID-0148; 0x598591,33,EVID-0150; 0x4635E9,17,EVID-0117; new 0x5AC5E3,20,EVID-0021. E8 sites: 0x495050->0x5AC1A0; 0x5AC384->0x597D50; 0x5AC5E7->0x598450; 0x598543->0x467DE0; 0x598555/0x5985A5->0x463590; 0x4635EE->0x4591F0; 0x4635F4->0x5B6BBB. The two prior helper symbols 0x598450 and 0x5AC1A0 remain dedup-linked; **no new symbol or struct** justified. Original gameplay Golden PASS 0, strict MATCH 0, new READY 0, external G4 commit NOT PASSED. Prior refused kb.py CLI smoke remains blocked, not retried.

**Next:** source-SHA and correction crosswalk for B/T028 10/30 07H/08H/09H together (later 09H correction must not be missed), REA Draft PR #16 and E #17 semantic backlog. Previous safety refusals, protected VA, other owners and original game untouched. No runtime rollback/settlement, save or ABI claim.

## T028 10/30 02H/03H partial-node erase versus full-tree destruction (2026-11-04 curator)

**CURATED_STATIC +2 existing B owner IDs; new PUBLISHED_INTAKE 0; new study IDs 0.** The authorized-PC original Markdown SHA256 matched **2/2**, unmodified ver0.67 PE SHA256 EVID-0283 matched, original byte-window SHA receipts **5/5**, and selected native direct E8 opcode/target pairs **9/9** matched independently. Source remains in existing PRIVATE B Draft PR #18（非公開の旧出典） pinned HEAD [非公開Gitオブジェクト参照]; owner checkout/branch was not modified.

| Existing ID and PC source SHA256 | Bounded original x86 findings, correction and VERIFY |
| --- | --- |
| B-20261030-0215-T028-SPOT-TREE-ERASE-STRING-RELEASE-01（非公開の旧出典） / data/T028_SPOT_TREE_ERASE_STRING_RELEASE_NATIVE_20261030_02H.md / EVID-0290 | Key/string compares at 0x4160F4, 0x416150, 0x4161D9 make three direct E8 calls to earlier-known 0x402C40; length/capacity fields at node+0x1C/+0x20 distinguish inline bytes from heap string for capacity <16 versus >=16. Partial-node erase helper 0x416220 validates the iterator at 0x416224/228; at 0x41646A/46E it conditionally frees heap string (0x416474 -> 0x5B6BBB), resets string fields, then frees node (0x41648F -> 0x5B6BBB). At 0x4164A2/A6/A7 it decrements container count only when nonzero. The 0x402C40 comparator body is DUPLICATE_LINKED, not a new discovery. Actual key encoding, alias lifetime, exception behavior and game outcome are VERIFY. |
| B-20261030-0308-T028-FULL-TREE-CLEAR-POSTORDER-01（非公開の旧出典） / data/T028_SPOT_FULL_TREE_CLEAR_RECURSIVE_DESTRUCTOR_NATIVE_20261030_03H.md / EVID-0281 | The earlier-known 0x415CF0 full-range branch E8-calls 0x416870 at 0x415D0A. A nil/sentinel guard at 0x41687E/881 returns; valid nodes recurse (0x416889 -> 0x416870) and loop over the other branch, conditionally free a heap string at 0x41689A -> 0x5B6BBB and free node at 0x4168B0 -> 0x5B6BBB. 0x415D0F..1D resets header links and 0x415D23 clears container count **in bulk**. This full-range path does not directly call the 02H 0x416220 partial-node eraser and does not prove a Spot+0xB8 reservation decrement. Object aliasing, malformed trees, runtime control flow and G4 settlement remain VERIFY. |

**Original native receipt hashes (VA,length,SHA256):** 0x402C40,113,EVID-0131; 0x4160C0,349,EVID-0195; 0x416220,657,EVID-0058; 0x416870,86,EVID-0293; 0x415CF0,190,EVID-0216. Verified direct E8: 0x4160F4/0x416150/0x4161D9 to 0x402C40; 0x416474/0x41648F/0x41689A/0x4168B0 to 0x5B6BBB; 0x416889/0x415D0A to 0x416870. The separately validated 01H full/partial-range split is **corrected** by these distinct teardown paths; do not equate tree count with Spot+0xB8. Two verified STATIC-only function symbols added (0x416220 and 0x416870); no new structs or gameplay claim.

**Unverified and next:** container owner, exact key, lifetime, counter balance, original gameplay and externally committed G4 result are unproven. Original Golden PASS=0, strict MATCH=0, new READY=0, G4 NOT PASSED. Prior kb.py CLI smoke safety refusal was not retried or bypassed. Next safe candidate IDs B/T028 2026-10-30 05H/06H, then REA #16 correction queue and E #17 semantic backlog. Protected VA/previous denied content HOLD.

## T028 10/30 00H/01H/04H post-retreat vector/index mutation and notification gate (2026-11-04 curator)

**CURATED_STATIC +3 previously published historical B IDs**, **new PUBLISHED_INTAKE 0 / new research IDs 0**. Independently matched authorized-PC original report SHA256 **3/3**, original ver0.67 PE SHA256 `EVID-0283`, original x86 SHA windows **7/7 receipts (6 unique windows)**, original E8 **17/17**, and relevant native flags/branches. Existing private B Draft PR #18（非公開の旧出典） owner source pinned at `[非公開Gitオブジェクト参照]`. No actual game run or E READY upgrade.

| Existing B owner ID, report SHA256 | Narrow independent original-x86 findings and corrections |
| --- | --- |
| B-20261030-0010-T028-SPOT-VECTOR-FLAG-SPLIT-01（非公開の旧出典）, `data/T028_SPOT_VECTOR_HELPER_FLAG_SPLIT_NATIVE_20261030_00H.md`, SHA256 `EVID-0285` | The retreat-side call `0x495544 -> 0x598450` (already corrected from the older mislocated `0x49553C` label), also `0x495079`, passes a literal `flag=0`, whereas `0x5AC5E7` is an original direct E8 site after PUSH1 (whether normally reached at runtime stays VERIFY). `0x598450` iterates 0x1C-byte vector records, invokes `0x416080` and `0x415CF0` before its flag checks `0x5984DF` and `0x598591`. Zero flag skips some resolver/destructor `0x463590` branches; **does not** suppress prior pair of tree lookup/erase calls. Known 23H Unit+0x1B4 equality and Spot+0xB8 DEC are duplicate-linked, not rediscovered. |
| B-20261030-0113-T028-SPOT-INDEX-EQUALRANGE-ERASE-01（非公開の旧出典）, `data/T028_SPOT_INDEX_EQUAL_RANGE_ERASE_NATIVE_20261030_01H.md`, SHA256 `EVID-0122` | Refines 00H: **before** reading vector bounds, `0x598469 -> 0x416080` and `0x59847C -> 0x415CF0` act on a preliminary key; every visited vector element repeats at `0x5984C7 -> 0x416080`, `0x5984DA -> 0x415CF0` before flag gate. Thus even a zero-entry vector still has the preliminary pair when the helper is called. `0x415CF0` native code branches to `0x416870` on a full-range boundary and to `0x416220` on a partial range, consistent with **tree-erase range mutation**, not read-only lookup. Exact key equivalence, tree owner identity and runtime effects remain VERIFY. |
| B-20261030-0417-T028-RETREAT-NOTIFY-INDEPENDENT-GATE-01（非公開の旧出典）, `data/T028_RETREAT_NOTIFICATION_POSTRELEASE_FLAG_GATE_NATIVE_20261030_04H.md`, SHA256 `EVID-0282` | After the previously curated conditional `0x495580 DEC Spot+0xB8`, `0x495586/8A/8C/90` checks Unit bytes `+0x77/+0x75`, and `0x495596/9B` checks stack byte `[ESP+0x6F]`. Only when **(byte77!=0 OR byte75!=0) AND stackFlag!=0** does the local notification-building branch continue, independent of whether the earlier DEC ran. Separate native mode branch `0x4955A8` selects direct call paths `0x49566D -> 0x436BC0`, `0x4956AA -> 0x52CF50` vs `0x495758 -> 0x436BC0`, `0x49579E -> 0x434B10` (last already known from an older T028 result-record source, not recounted). Visible text, target/winner and actual GUI notification are NOT established. |

**Native receipts:** `[0x598450,+366)` `EVID-0205` (same window in 00H and 01H), `[0x495522,+105)` `EVID-0005`, `[0x463590,+117)` `EVID-0159`, `[0x416080,+408)` `EVID-0247`, `[0x415CF0,+182)` `EVID-0023`, `[0x49553C,+118)` `EVID-0056`. The 17 listed original E8 site bytes and destinations independently match. Both helper-tree and flag-split conclusions are limited to their native control flow, not an original-game Spot/retreat settlement outcome. Golden PASS 0, strict MATCH 0, newly READY 0, **G4 external result COMMITTED=not proven**. New narrow `symbols.tsv` entries: `0x598450`, `0x415CF0`. Prior rejected `kb.py` smoke not retried; search via this REF/tsv/intake index is independently linked, full-text CLI unverified. Next: B/T028 10/30 02H–03H branch/cleanup crosswalk only if safely independent, plus REA #16 and E #17 historical semantic backlog.

## T028 20H/22H/23H retreat postpass, Spot capacity and conditional release (2026-11-04 curator)

**CURATED_STATIC: 3 existing B owner IDs; new research IDs/new intake 0.** Independent authorized-PC report SHA256 **3/3**, ver0.67 original PE SHA256 `EVID-0283`, original native windows **8/8 exact SHA**, selected original E8 direct call sites **13/13** after correcting one historical site-offset error; original x86 signed-branch, register and indirect-dispatch instructions reviewed read-only. Source owner remains existing private B Draft PR #18（非公開の旧出典） pinned head `[非公開Gitオブジェクト参照]`; the owner histories are not blindly merged.

| Original B ID / report SHA256 | Independently admitted narrow original-native facts and corrections |
| --- | --- |
| B-20261029-2013-T028-RETREAT-POSTPASS-VTABLE68-01（非公開の旧出典）, `data/T028_RETREAT_OK_POSTPASS_VTABLE68_NATIVE_20261029_20H.md`, `EVID-0269` | A condition branch can skip the preceding `[EBP+0x20]=4` state write and still enter common postpass `0x52216E`, but other global branches skip postpass altogether. `0x522170` E8 -> `0x528700`, `0x52217B` E8 -> `0x525C90`, and `0x5221B7` E8 -> `0x5681C0` form a bounded list/Unit dispatch path. Although a V9 pseudocode signature suggested void, original caller `0x5221BC` consumes returned EAX (nullable/string-like); callee can construct a nonzero failure text or return zero. `0x56834D` gates on Unit +0x1867C and `0x568355/57/5A/5C` performs **indirect** vtable+0x68(PUSH 1), not another direct E8. Existing T013 16H vtable map and earlier T024 list helper are prior/deduplicated; Unit identity, original message presentation and actual outcomes remain VERIFY. |
| B-20261029-2213-T028-RETREAT-SPOT-CAPACITY-STRICT-GATE-01（非公開の旧出典）, `data/T028_RETREAT_SPOT_CAPACITY_STRICT_GATE_NATIVE_20261029_22H.md`, `EVID-0036` | Candidate/self/null and type/reference checks precede a bounded Spot-like acceptance test: `0x5AC342 -> 0x597B00` checks a reference; `0x5AC356 -> 0x597A50` supplies a count; `0x5AC35B` adds candidate `+0xB8`, `0x5AC361` compares against `+0x88`, and **signed JL** `0x5AC367` accepts only when `(count + fieldB8) < field88` (subject to signed overflow and pointer/type preconditions). Equal values are not immediate acceptance; rejection can continue other candidates. `+0xB8` is a **capacity/reservation-counter candidate**, not confirmed generic reference count. |
| B-20261029-2315-T028-RETREAT-SPOT-RESERVATION-RELEASE-01（非公開の旧出典）, `data/T028_RETREAT_SPOT_RESERVATION_RELEASE_NATIVE_20261029_23H.md`, `EVID-0187` | `0x495032` tests Unit+0x1B4, with a conditional `0x495050 -> 0x5AC1A0` fallback; `0x495578` compares the candidate against the current link, and on equality `0x495580` **DEC [EBX+0xB8]**. That is the opposite opcode to earlier 21H `0x56832F INC [EAX+0xB8]`, but actual same-object INC/DEC pairing or timing is **not** proven. Original `0x597A50` counts only linked nodes whose resolved object is nonnull and has byte `+0x78 != 0` (`0x597A94/99/9D/A3`); the condition is not all-node count. `0x495580` lies within original battle-finish-related `0x493630` range but does not alone validate external G4 result commit. |

**Historical site-offset erratum (23H):** the saved 23H source refers to `0x49553C CALL 0x598450`; actual original x86 at `0x49553C` is `MOV EDX,[ESP+0x40]`; the **E8 CALL site is `0x495544 -> 0x598450`**. Full 104-byte window SHA still matches the owner receipt, so this is a *site labeling correction*, not proof of different binary. Direct E8 verified 13/13 using corrected `0x495544` location; old 0x49553C is **not** counted as a call. Crosslinks: prior B/T028 19H queue, 21H failure/counter INC, T013 16H virtual slot mapping; 22H count is refined by 23H resolved-node `+0x78` gate. No synthetic or original-game Golden rerun, strict MATCH=0, new READY=0, no G4 external-result commit. Source report SHA and relevant native receipts retained in owner reports; original 20H windows `0x52216E,+242`, `0x5681C0,+493`, `0x525C90,+163`; 22H `0x5AC308,+128`; 23H `0x495028,+72`, `0x49553C,+104`, `0x597A50,+176`, `0x597B00,+156` were independently rehashed and all eight matched. Search paths: this REF, `symbols.tsv` verified `0x597A50` entry, intake crosswalk（原資料は非公開）; previous `kb.py` full-text smoke was safety-refused and is not reported PASS. Next ID- and SHA-scoped safe queue: B T028 2026-10-30 00H→01H→04H corrected Spot paths, REA #16 01H/02H divisor/mapping, E #17; leave prohibited sources and rejected operations HOLD.

## T028 19H/21H retreat eligibility and destination failure (2026-11-04 curator)

**CURATED_STATIC +2 existing B IDs; new owner study IDs and new intake files 0.** Original authorized-PC report SHA256 2/2, original ver0.67 PE SHA256 `EVID-0283`, native-window SHA256 receipts **7/7** (including the 53-byte string), and independently decoded direct original E8 sites **11/11** match. Pinned PRIVATE owner B Draft PR #18（非公開の旧出典） head `[非公開Gitオブジェクト参照]`, no wholesale source merge.

| Existing ID / original source SHA256 | Admitted static facts; unresolved boundaries |
| --- | --- |
| B-20261029-1908-T028-RETREAT-OK-DRAIN-ELIGIBILITY-01（非公開の旧出典）, `data/T028_RETREAT_OK_QUEUE_DRAIN_ELIGIBILITY_NATIVE_20261029_19H.md`, `EVID-0065` | The original `0x5220D9` pushes ASCII `retreat_ok` and `0x5220E3` E8 calls `0x43F330`. Subsequent native branches gate the path on global `[0x87F6F0]==1`, the containing `[EBP+0x18]==0`, and a prior `0x49D030` predicate; `0x522121` E8 invokes the previously curated `0x49D1B0` drain using `[EBP+0x194]`, **not automatically** the `manager+0x504` caller object from B/T013 18H. An outer entry with `+0x1C==0` conditionally passes through `0x522150 -> 0x5694E0`, whose nested Unit flags `+0x1867C/+0x1867E` can inhibit the bounded `0x522167 MOV [EBP+0x20],4`. This write's battle meaning and temporal effects remain VERIFY. |
| B-20261029-2112-T028-RETREAT-NO-SPOT-EARLY-FAIL-01（非公開の旧出典）, `data/T028_RETREAT_NO_DESTINATION_EARLY_FAILURE_NATIVE_20261029_21H.md`, `EVID-0100` | In `0x5681C0`, context gates can **skip search without proving failure**. If reached, `0x5682A6` fetches Unit `+0x1C8`; `0x5682C3` E8 calls `0x5AC1A0` with literal zero third argument. The callee sets `ESI=0` at `0x5AC1D4`; `0x5AC1D6/1D9` tests `[EAX+0x10]==0` and jumps to a zero-result path. A NULL search result takes the failure-string path and skips later Unit virtual `+0x68`. A non-NULL result stores `[EBP+0x1B4]=EAX`, then increments `[EAX+0xB8]` **before** subsequent Unit dispatch; neither a visible UI notification nor completed retreat is proven. `0x5221B7` E8 calls `0x5681C0`, and nonzero return can reach `0x522239 -> 0x52CCF0`. |

**Independent receipts and corrections:** 19H original windows `0x521D90,+5269)` SHA256 `EVID-0015`, `[0x49D030,+95)` `EVID-0010`, `[0x5694E0,+70)` `EVID-0009`. 21H windows `[0x5681C0,+493)` `EVID-0126`, `[0x5682C0,+117)` `EVID-0241`, `[0x5AC1A0,+1378)` `EVID-0299`; literal `[0x628B4C,+53)` `EVID-0245`. The 19H drain callee, earlier T024 predicate and 20H caller are **duplicate-linked prior work**, not new function discoveries. The 22H capacity and 23H Spot +0xB8 decrement studies are **not** silently curated by admitting 21H's increment. Original-game Golden/strict MATCH/READY=0; G4 external-result application NOT PASSED. Missing: actual Unit/Spot lifetime, counter balance, runtime winner/retreat and next-tick/save effects. Searchable semantic map: this REF, `symbols.tsv` (0x5681C0; 0x49D1B0 prior), [intake index（原資料は非公開）; full-text `kb.py` runtime smoke remains a separately blocked prior verification, **not PASS**. Next: B T028 20H/22H/23H independent review, REA #16 and E #17 semantic queues; no rejected command/content retry.

## T013 15H-18H class-vtable mode1 routing and prepass callback drain (2026-11-04 curator)

**CURATED_STATIC: 4 pre-existing B research IDs; newly discovered IDs=0.** Source originals SHA256 **4/4**, original isolated PE whole-file SHA256 EVID-0283; bounded original native windows **6/6 exact SHA receipts**, original/V9 E8 edges **11/11**, four immutable vtable +0x68 DWORDs **4/4**, native virtual dispatcher opcodes **4/4** verified. All source reports are already owner-published on private B Draft PR #18（非公開の旧出典） pinned head `[非公開Gitオブジェクト参照]`. No original gameplay test or new formal ABI validation; do not treat indirect slots as runtime calls that demonstrably occurred.

| Existing B owner ID, original report SHA256 | Verified native facts and correction boundary |
| --- | --- |
| B-20261029-15H-T013-CALLER-MODE-ENTRY-NATIVE-01（非公開の旧出典）, `data/T013_POSTSELECT_FOUR_CALLER_MODE_NATIVE_20261029_15H.md`, SHA256 `EVID-0105` | Direct 0x544D9C and 0x5782B9 E8 call `0x57D8B0` after two distinct unit-latch setup functions 0x544D10 / 0x578110; prior direct mode0 callers 0x545CA2 and 0x57B35B are deduplicated. At 0x544D1A/21/23 a nonzero Unit+0x1867E returns AL=0; absent latch writes +0x1867E=1 and +0x1867F, then caller sends literal mode=1. At shared callee 0x57D9B7/CE the nonzero mode skips local 0x57D9D2 -> 0x5146B0 and 0x57D9E2 -> 0x40ED80 gates, **not** overall eligibility/distance/output. This does not establish visible retreat or successful target selection. |
| B-20261029-1613-T013-MODE1-VTABLE68-CLASS-DISPATCH-01（非公開の旧出典）, `data/T013_MODE1_VTABLE68_CLASS_DISPATCH_NATIVE_20261029_16H.md`, SHA256 `EVID-0075` | Native `[0x63A4BC+0x68] == 0x544D10`, `[0x63A85C+0x68] == [0x63A8E4+0x68] == [0x63A9E4+0x68] == 0x578110`, corresponding to owner RTTI-labelled SimpleUnit / StaticUnit / SimpleStaticUnit / Unit class tables. Original dispatcher 0x44D033 `MOV EDX,[ECX]`, 0x44D035 `MOV EAX,[EDX+0x68]`, 0x44D038 `PUSH 1`, 0x44D03A `CALL EAX` is virtual, not direct E8. Zero direct E8 callers does not imply these implementations are dead; actual runtime vptr and ABI remain VERIFY. |
| B-20261029-1713-T013-UPSTREAM-FOUR-CALL-GROUP-FILTER-01（非公開の旧出典）, `data/T013_MODE1_UPSTREAM_FOUR_CALLER_GROUP_FILTER_NATIVE_20261029_17H.md`, SHA256 `EVID-0031` | Four original upstream direct E8 sites 0x44AEBF / 0x44B700 / 0x44C705 / 0x44CF3E -> 0x44CF80; entry 0x44CF80 optionally E8 calls 0x49D1B0 at 0x44CFA0 before iterating group vector. Native 0x44D002 excludes Unit+0x1867C != 0; 0x44D00B/14/1D/27/2D filter on +0x18615 and pointer +0x1D0 fields, ending in already-curated 16H virtual +0x68. This upstream branch does **not** check lower-level +0x1867E latch; actual game group type and x87 unordered checks stay VERIFY. |
| B-20261029-1813-T013-PREPASS-CALLBACK-BREAK-DRAIN-01（非公開の旧出典）, `data/T013_MODE1_PREPASS_CALLBACK_BREAK_DRAIN_NATIVE_20261029_18H.md`, SHA256 `EVID-0017` | 0x44CF97 / 0x44CF9A prepares ESI=[manager+4]+0x504 for 0x44CFA0 E8 -> 0x49D1B0, **not manager itself**. Native `0x49D1B0` body traverses pointer range at ESI+0x1EEBBC/+0x1EEBC0, calls record vtable+0x58 at 0x49D1D4, reloads begin/end after callbacks at 0x49D1D6/DC and conditionally invokes virtual +0x24 with a literal break-like string when +0x1EEC3C == 2. At 0x49D214..240 the logical end is reset to begin; this is NOT proof physical free, universal break execution, victory or G4 result write. Only this one of its seven known callers was independently caller-provenanced here. |

**Reproducible native receipts:** original x86 `[0x544D10,+152)` SHA256 `EVID-0163`; `[0x578110,+486)` `EVID-0146`; `[0x57D8B0,+762)` `EVID-0258`; `[0x44CF80,+219)` `EVID-0033`; `[0x44AEAC,+31)` `EVID-0186`; `[0x49D1B0,+163)` `EVID-0242`. Independent PE/V9 opcode+target matched E8 sites 0x544D9C, 0x5782B9, 0x545CA2, 0x57B35B, 0x44AEBF, 0x44B700, 0x44C705, 0x44CF3E, 0x44CFA0, 0x57D9D2 and 0x57D9E2 (11/11). Vtable count 4/4, `0x44D033/35/38/3A` dispatcher bytes 4/4.

**Correction/dedup:** 15H distinguishes mode1 and prior mode0 callers; 16H explains the virtual route; 17H adds upstream callsites and explicit filters; 18H narrows prepass pointer provenance and callback/drain. Previously-curated `0x44CF80` function name is kept; 0x57D8B0 source link extended, and new **one** limited native symbol `0x49D1B0 Ai_Mode1PrepassVectorDrain` records the directly checked 163-byte body only. No speculative structure fields, no full ABI certainty. Golden PASS=0, strict MATCH=0, formal READY=0, and battle-takeover G4 external settlement NOT PASSED. Next independent cursors: T028 19H/21H retreat result prerequisites or REA #16 residue/mapping; the **six other 0x49D1B0 caller contexts** remain VERIFY.

## T013 11H-13H quadrant helper, call ABI and two-distance gate (2026-11-04 curator)

**CURATED_STATIC: 3 existing historical B IDs, not 3 new findings.** Independent authorized-PC original-report SHA256 3/3, original ver0.67 PE SHA256 EVID-0283, seven selected original-native SHA256 window receipts 7/7, V9/native direct E8 edges 7/7 and one E9 tail target 1/1 checked read-only. Owner sources remain **PUBLISHED_INTAKE** on existing private B Draft PR #18（非公開の旧出典）, pinned head `[非公開Gitオブジェクト参照]`; no bulk merge. V9 functions 0x4F93A0 (365 bytes), 0x57D8B0 (762 bytes) and 0x5D1D90 (505 bytes) have **verified_abi=0**, so no new formally verified ABI or full object layout is asserted.

| Historical ID and exact local source SHA256 | Independently bounded original x86 interpretation and corrections |
| --- | --- |
| B-20261029-1112-T013-ANGLE-QUADRANT-CORRECTION-NATIVE-01（非公開の旧出典）, `data/T013_ANGLE_QUADRANT_GEOMETRY_NATIVE_20261029_11H.md` SHA256 `EVID-0257` | At 0x57DA93 E8 to 0x4F93A0, original caller passes five stack values; callee 0x4F93CC E8 to 0x5E743A, adds finite-binary approximations of pi (0x62A190), optionally pi/4 (0x65D9C8) for a +0xE4 predicate, divides by approximated pi/2 (0x65D9C0), then converts/masks a four-sector index at 0x4F93F2/FA/FF. Three 8-byte entries with 24-byte stride at 0x4F940E/19/23 form an input table. Original section names, live ownership and coordinates remain VERIFY. |
| B-20261029-1216-T013-POSTSELECT-ATAN2-FLOOR-ABI-JOIN-01（非公開の旧出典）, `data/T013_POSTSELECT_ATAN2_FLOOR_ABI_JOIN_NATIVE_20261029_12H.md` SHA256 `EVID-0275` | Refines 11H: 0x57DA81..93 caller pushes two coordinate-like differences plus output and receiver arguments; 0x5E743F is **E9 tail JMP** to 0x5E4F10, not direct E8. Four-sector indexing is atan2-like for ordinary finite inputs but exact floor semantics, FPU control, NaN/Inf and actual gameplay target are unverified. The existing 0x420900 cosine/sine output (14H T013) is prior separately curated evidence, NOT a new ID in this batch. |
| B-20261029-1310-T013-POSTSELECT-DUAL-DISTANCE-FPU-GATE-01（非公開の旧出典）, `data/T013_POSTSELECT_DUAL_DISTANCE_X87_GATE_NATIVE_20261029_13H.md` SHA256 `EVID-0176` | Refines 11H/12H: primary distance-like D and optional secondary S are **distinct**; absent/ineligible S defaults to double 2147483647.0 at 0x63B0D0. Original 0x57DB13/18 early clock branch and 0x57DB1A/20/24/27/29/2D/30/32 x87 compare/flags gate use doubles 500.0 and 1000.0 at 0x63B298/0x63B038. Under prior outer eligibility and ordinary ordered finite distances, correction branch is compatible with `(signed clock<=100) OR (D>500 AND S<=D)`; unordered/exceptional FPU cases do **not** satisfy this simplified contract. No downstream refused callee body was inspected. |

**Native receipts:** `[0x4F93A0,+365)` EVID-0217; `[0x57DB13,+76)` EVID-0084; `[0x57DA81,+35)` EVID-0162; `[0x4F93A0,+90)` EVID-0133; `[0x5D1D90,+178)` EVID-0215; `[0x57DA81,+146)` EVID-0096; `[0x57DAF0,+170)` EVID-0045. Direct original/V9 E8 targets: 0x57DA93 -> 0x4F93A0, 0x4F93CC -> 0x5E743A, 0x4F93F2 -> 0x5D1D90, 0x4F93FA -> 0x5D1B80, 0x57DB60 -> 0x5E743A, 0x57DB75 -> 0x420900 (**prior 14H, dedup**), 0x57DB99 -> 0x5767B0; E9 0x5E743F -> 0x5E4F10. Existing 0x57D8B0 and 0x4F93A0 `symbols.tsv` names remain **inferred**, with only source-ID crosslinks added; no speculative struct, new symbol or full ABI promotion.

**Correction chain:** 11H supplies scoped four-sector source; 12H corrects call argument direction/tail-JMP and limited conversion; 13H adds second-distance sentinel and ordered x87 gate. 14H 0x420900 and older 2026-10-21 signed-entry-gate facts are prior sources, not repeated findings. Original-game Golden PASS=0, strict MATCH=0, new READY=0; external-result G4 remains unproven. Search with `kb.py addr 0x4F93A0`, `kb.py addr 0x57D8B0`, `kb.py find Ai_ComputeBattleAreaTargetPoint`, `kb.py docs 0x4F93A0` and `kb.py files --task T013`. The production full-text SQLite must be incrementally refreshed later for the new REF prose.

## T028 07H/10H corrected geometry and native mode-dispatch (2026-11-04)

**CURATED_STATIC: 2 pre-existing B IDs; new IDs 0.** Original PC reports SHA256 2/2, original 0.67 PE SHA256 EVID-0283, original x86 six native windows 6/6, five direct E8 5/5, and 12-entry DWORD jump table 12/12 independently checked. B source existing PRIVATE Draft PR #18（非公開の旧出典）, pinned HEAD [非公開Gitオブジェクト参照]. No original game run (Golden PASS0; strict MATCH0; new READY0; external result G4 NOT PASSED).

**07H corrected 06H object geometry:** B-20261029-0716-T028-INNER-POINT-OUTER-CENTER-NATIVE-01（非公開の旧出典）, PC original data/T028_LINKED_INNER_POINT_COLLAPSE_OUTER_CENTER_NATIVE_20261029_07H.md SHA256 EVID-0157. In original x86, 0x5AA6F3 MOV EDI,[ESI+0x6C] obtains linked L from receiver N; 0x5AA703 LEA EAX,[EDI+0x160] and 0x5AA709 E8 to 0x5A9CC0 passes **embedded I=L+0x160**. Its inner rectangle I+0x40/+0x44/+0x48/+0x4C equals L+0x1A0/+0x1A4/+0x1A8/+0x1AC, **not** L's outer +0x40..+0x4C. Original 0x5A9D14/17/1A/1D load four dwords, 0x5A9D22/25 duplicate the initial horizontal member, 0x5A9D2E/31 duplicate initial vertical member, 0x5A9D28 and 0x5A9D40 SAR1 and 0x5A9D59/66/69/6C final writes confirm embedded point-collapse-like geometry for ordinary inputs. This corrects 06H's generic rectangle interpretation without retracting its already checked three helper E8 edges. Native windows 0x5A9CC0..0x5A9D15 SHA256 EVID-0173; 0x5A9D14..0x5A9D72 SHA256 EVID-0115; 0x5AA6E0..0x5AA784 SHA256 EVID-0136. Outer-render purpose, pointer ownership, overflow and Golden remain VERIFY; no speculative structs.tsv change.

**10H native mode dispatch and conditional registration:** B-20261029-1016-T028-EFFECT-MODE-MATRIX-ONCE-REGISTER-01（非公開の旧出典）, PC original data/T028_EFFECT_MODE_PALETTE_REGISTRATION_GUARD_NATIVE_20261029_10H.md SHA256 EVID-0024. Original 0x5AA130 body: 0x5AA136 sets [ESI+0x5C]=255, 0x5AA13D sets [ESI+0x7C]=29, 0x5AA144 writes mode EAX to [ESI+0x78]; 0x5AA147 unsigned CMP EAX,11 and 0x5AA14A JA 0x5AA223 bypass the 12-way table for out-of-range modes. Table at 0x5AA360 has 12 checked entries (0..11) to 0x5AA157,169,17D,188,19A,1AB,1B3,19A,1C2,1CA,1E7,206 (each 0x5AAxxx); 4 and 7 **share a jump target**, not proven same visual effects. 0x5AA312 checks byte [ESI+0x74], 0x5AA316 skips registration if set; unchecked path has original E8 0x5AA32F -> 0x4C2240, 0x5AA346 -> 0x4C3DC0, 0x5AA350 -> 0x4BC920, and 0x5AA355 writes [ESI+0x74]=1. The *additional* original caller 0x49E064 E8 -> 0x5AA130 differs from already-curated 09H 0x4189CB caller (DUPLICATE_LINKED). Exact native windows: [0x5AA130,+560) SHA256 EVID-0248; table [0x5AA360,+48) EVID-0179; [0x49E020,+96) EVID-0022. Mode-specific palette stores/overrides, graphics, lifecycle, ABI and actual battle remain VERIFY because their full case bodies were not independently verified this run.

**Correction links:** 06H -> 07H, 09H -> 10H; earlier 04H/05H/08H and 09H callsite are prior/dedup sources, not new ID count. Next cursor: remaining B/T028 owner reports after 10H by owner ID+actual original SHA (not index rows), then the REA #16 and E semantic backlog; do not treat these STATIC results as G4. Search kb.py addr 0x5AA130, find T028_ModeTable_RegistrationGate, docs 0x5AA130, files --task T028; production full text DB refresh still pending.

## T028 pre-registration and signed-mode subobjects ? bounded native curation (2026-11-04)

**CURATED_STATIC for 2 historical B IDs, newly discovered research IDs 0.** Original PC report SHA256 2/2 remeasured, original 2,910,720-byte ver0.67 PE SHA256 EVID-0283 independently remeasured, 16/16 direct x86 E8 rel32 edges plus selected branches/loads redecoded. Source: existing private B Draft PR #18（非公開の旧出典）, pinned owner HEAD [非公開Gitオブジェクト参照]. All facts are STATIC-only; original gameplay Golden PASS0, strict MATCH0, new READY0, and P0 G4 external result not passed.

**06H: conditional pre-registration helper routing** ? owner ID B-20261029-0608-T028-AL1-PREREG-DETACH-GEOMETRY-01（非公開の旧出典）. Original PC data/T028_AL1_PREINSERT_DETACH_GEOMETRY_V9_20261029_06H.md SHA256 EVID-0103. At 0x5AA6E9 AL is written to receiver+0x8C; 0x5AA6EF TEST AL and 0x5AA6F1 JE skip the conditional 0x5AA709 E8 to 0x5A9CC0 if AL=0. Original 178-byte 0x5A9CC0 body contains three E8 sites: 0x5A9CE7 -> 0x4C22B0, 0x5A9CFD -> 0x4C3E40, 0x5A9D0F -> 0x4BC9C0. Also 0x4BC9E1 -> 0x4BC3C0 and 0x5AA7B1 -> 0x4BC920. Independently hashed original body [0x5A9CC0,+178): SHA256 EVID-0193. Previous 04H/05H/08H established basic AL flag and registration sites; do not count them again. **Correction:** later 07H ID B-20261029-0716-T028-INNER-POINT-OUTER-CENTER-NATIVE-01 distinguishes linked inner object point-collapse from receiver outer centre-adjustment; local follow-on report SHA256 EVID-0157 was rechecked, but its geometry/alias instructions were NOT all independently decoded here and remain VERIFY. No unconditional registration, gameplay effect or virtual ownership conclusion.

**09H: distinct signed-mode paths** ? owner ID B-20261029-0910-T028-SIGNED-MODE-TWO-EFFECT-SUBOBJECTS-01（非公開の旧出典）. Original PC data/T028_SIGNED_MODE_TWO_EFFECT_SUBOBJECTS_NATIVE_20261029_09H.md SHA256 EVID-0054. At 0x4A3A46 CMP count,2 / 0x4A3A49 unsigned JB, the non-skip path directly E8-calls 0x415750 and 0x4528A0 (0x4A3A4E/55). Signed EBX split: 0x4A3AD0 TEST EBX; 0x4A3AD2 JS. Nonnegative path 0x4A3AD5 E8 -> 0x4189B0; native wrapper indirect-calls vtable+0x64 (0x4189B6/BB) and, past its AL predicate, adjusts ESI by +0x1E0 at 0x4189C5 and E8-calls 0x5AA130 at 0x4189CB. Negative path 0x4A3ADF CMP EBX,-1 / 0x4A3AE2 SETE CL, then 0x4A3AEB E8 -> 0x431BE0; wrapper reads AL from stack [ESP+4], forms ECX=ESI+0x260 at 0x431BF1 and E8-calls 0x5AA6E0 at 0x431BF7. Additional original edges 0x4A3A82 -> 0x49E490, 0x4A3B33 -> 0x593400, 0x4A3B8F -> 0x4189B0, 0x4A3BA7 -> 0x431BE0 matched. Prior exact native window receipts confirmed: [0x4A3A00,+0x1DA) SHA256 EVID-0070; [0x4189B0,+0x25) SHA256 EVID-0028 and [0x431BE0,+0x1D) SHA256 EVID-0034. **Correction:** 08H earlier proved stack AL wrapper and calls (dedup); 10H ID B-20261029-1016-T028-EFFECT-MODE-MATRIX-ONCE-REGISTER-01 local source SHA256 EVID-0024 checked, but palette/registration guard still VERIFY until separately redecoded. Do not combine +0x1E0 and +0x260 as one identical effect object.

Two limited function symbols were added only for individually decoded native bodies; speculative object structures were not added. Unknown: indirect target/ABI, pointer aliases, dynamic modes, full effect lifecycle, combat result, original-game Golden and G4. **Next cursor:** independent native correction audit of 07H geometry and 10H palette, then B/REA/E remaining uncurated IDs. Search via kb.py addr 0x5A9CC0, addr 0x4189B0, find T028_PreReg_ThreeHelperDispatch, docs 0x5A9CC0 and files --task T028; full production text DB rebuild not performed.

## T028 dual-vector result flags and bounded callback evidence (2026-11-03 curator)

**CURATED_STATIC (three existing IDs, no new discovery IDs).** Source owner: existing private B Draft PR #18（非公開の旧出典）, pinned HEAD `[非公開Gitオブジェクト参照]`. Curator read-only verification reproduced **3/3 actual authorized-PC report SHA256**, full original PE SHA256 `EVID-0283`, original native x86 windows and the selected direct E8 sites. V9 is corroborating STATIC indexing, not a game experiment.

| Owner ID and report SHA256 | Independently confirmed original-x86 subset | Meaning not established |
| --- | --- | --- |
| B-20261029-0415-T028-ALTVECTOR-FIRE-REGISTRATION-JOIN-01（非公開の旧出典）; `EVID-0064` | Two distinct paths in `0x48C880` have `0x48CFB7/0x48D069 -> 0x49E490` and `0x48CFD7/0x48D089 -> 0x5AA6E0` direct E8 edges. Additional native `0x5AA7B1 -> 0x4BC920` E8 confirmed. | Full object ABI and virtual +0x64 target, actual visible `spot_fire` action, fire/retreat/morale result, old incomplete 03H exceptional-path conclusion. |
| B-20261029-0515-T028-ALFLAG-ONE-SHOT-DRAIN-01（非公開の旧出典）; `EVID-0092` | `0x48CFCF` and `0x48D081` prepare ECX=ESI+0x260; `0x48CFD5` passes AL=1 but `0x48D087` passes AL=0. Callee `0x5AA6E9` stores AL at receiver+0x8C, `0x5AA6EF/F1` skips a conditional `0x5AA709 -> 0x5A9CC0` on AL=0. `0x48D2C2/0x48D328/0x48D388` call `0x417160`; respective EAX stores to owner `+0x1EEC78/+0x1EEC98/+0x1EECA8` confirmed. | Source's logical three-vector drain interpretation beyond the checked CALL/write sites, full helper ABI, capacity/freeing, all exceptions and gameplay. |
| B-20261029-08H-T028-EFFECT-ALFLAG-CALLSITE-SENTINEL-MATRIX-01（非公開の旧出典）; `EVID-0240` | All eight direct E8 to `0x5AA6E0`: `0x431BF7, 0x435246, 0x48CFD7, 0x48D089, 0x494A41, 0x495B7D, 0x4977E4, 0x4A6DC9`. Local AL sources: **four immediate 1**, **three immediate 0**, **one stack byte**. Wrapper `0x431BE0` first indirect-calls vtable+0x64 at `0x431BE7`, tests AL, then reloads AL from `[ESP+4]` at `0x431BED`, prepares ECX=ESI+0x260 and E8-calls `0x5AA6E0`; `0x4A3AEB/0x4A3BA7/0x4A8ED2` direct E8-call this wrapper. | Dynamic vtable target, indirect-call coverage, object identities, wrapper caller input domain and effect execution. |

**Independent original-byte receipts:** 05H native end-exclusive windows `[0x48CFA9,0x48CFDC)` SHA256 `EVID-0110`; `[0x48D05B,0x48D08E)` `EVID-0266`; `[0x48D2AC,0x48D3D2)` `EVID-0081`. Wrapper `[0x431BE0,0x431BFD)` SHA256 `EVID-0034`. Original target checks: 8/8 flag-helper E8, 3/3 wrapper-caller E8, 3/3 post-processing E8, both `0x49E490` E8; Capstone one-instruction disassembly verified local AL and memory operations. No native game execution.

**Correction/lineage:** 04H establishes two queue paths; 05H adds their different AL/receiver/conditional helper and normal-path post-processing; 08H supersedes any suggestion that these two are *all* callers by identifying eight direct callsites. The 06H AL1 geometry and 09H signed-mode subobjects remain separate uncurated candidates, not automatically merged findings. No unverified object-field names were added to `structs.tsv`. Use `kb.py addr 0x5AA6E0`, `addr 0x431BE0`, `find ResultFlag_StoreAndConditionalPrecall`, `docs 0x5AA6E0`, `files --task T028`; the local production search DB requires normal incremental update to include new REF text. Original-game Golden PASS=0, strict MATCH=0, newly READY=0, **external-result G4 NOT PASSED**.

## AI rapid source map (B12–21 crosswalk; NOT end-to-end target proof)

| Verified native part | Addresses / fields | Curated provenance | Do not infer |
|---|---|---|---|
| Script-owned candidate list register/remove | `0x4A7A90 -> 0x574D70/0x574E30`, `Unit+0x18650/+0x18654` | B20 | Actual DAT command or complete alias/writer coverage |
| Candidate category and score/rank | `0x449500`, `0x448E90`, mode2 `+0xA0C` / others `+0xA10` | B04, B12, B13 erratum | Adjacent-tie model; B13 uses fixed ANCHOR |
| Per-candidate RNG penalty/bonus | `0x57A7D0` writes `candidate+0xA14` | B19 | B18's `record+0x28` is a DIFFERENT field |
| Record creation and merge | `0x5A3DF0 -> 0x579EB0 -> 0x57A830 -> 0x5A3EA0`, splice `0x4C5800` | B15–18 | Final selected target, ABI, original-game timing |
| Head-to-sentinel or two-value output | `0x57DD10`, `Unit+0x186C8/CC`; adjacent `0x577600` | B21 | Coordinates/attack destination meaning or completed movement |

**Evidence rule:** a direct E8 site is an ASM relationship, not execution proof. `0x57DED8 -> 0x543DE0` is an **E9 tail JMP**. STATIC ≠ READY; unmodified-game Golden PASS0 / strict MATCH0. B20 corrects unsigned `(0x3FFFFFFE-count)>=1` in place of the abbreviated V9 equality description. Follow the dated owner IDs in the detailed sections below, and preserve old B HOLD21 and 10/25 gaps.


## T013 two-status eligibility and branch-local trig output (2026-11-03 bounded native curation)

**CURATED_STATIC, original-x86 scope only:** two previously preserved B/T013 owner IDs; no new research ID or native gameplay experiment. Original PE SHA256 `EVID-0283` independently verified. Pinned owner B Draft PR #18（非公開の旧出典） HEAD `[非公開Gitオブジェクト参照]`. Both sanitized owner notes remain PUBLISHED_INTAKE in the existing owner Draft PR; no new owner-source path is admitted into develop because the current source-file allowlist excludes them. The independently verified meaning here is curated through the permitted REF/dictionary path.

| Existing owner ID / independent source SHA256 | Bounded facts admitted from original native bytes | Scope excluded |
| --- | --- | --- |
| `B-20261021-2117-01`（非公開の旧出典）; `EVID-0082` | In `0x57D8B0`, signed `[EBP+0xC0]<0` at `0x57D8B9/C2` or `[EBP+0xD0]<0` at `0x57D8C8/CF` branches to shared `0x57DB9E` epilogue before later correction. Direct `0x57DA93 -> 0x4F93A0` and `0x57DB75 -> 0x420900` E8 sites verified. At `0x4F93DA/E1/E3`, byte `[ESI+0xE4]` gates the addition of a constant; no human-readable meaning of this field is inferred. | Full ABI, actual Unit eligibility, downstream effects, angle meaning and all other callers VERIFY. |
| `B-20261029-1410-T013-TRIG1000-OUTPUT-ALIAS-NATIVE-01`（非公開の旧出典）; `EVID-0102` | Native `0x420900` (70 bytes) takes an implicit `ESI` two-DWORD output pointer: `0x420927` stores the cosine-side converted `EAX` to `[ESI]`; `0x42093D/3F` negates/stores the sine-side converted `EAX` to `[ESI+4]`. `0x42090F/1E/29/38` call cosine/conversion/sine/conversion helpers. In one caller `0x57DB6E` selects the earlier local two-slot buffer, `0x57DB75` overwrites it, and `0x57DB81/83` add the deltas to two local coordinate-like values. | Unmodified-game movement, target acceptance, exception/overflow/FPU conversion behavior, output type and final world result VERIFY. |

**Independent receipts:** PC source SHA256 2/2; original PE SHA256 1/1. Original windows `[0x420900,0x420946)` SHA256 `EVID-0040` and `[0x57DB32,0x57DB9E)` SHA256 `EVID-0050` matched owner native receipts. Seven bounded direct E8 targets matched original x86, and V9 identifies `0x420900` as a 70-byte function. Data constants read directly as IEEE754 doubles: `0x63B038=1000.0`, `0x63B050=0.5`, `0x65C708≈π/2`, `0x62A190≈π`; stored finite precision matters. On this caller path the output resembles `(Q(1000*cos(θ+π/2)+0.5), -Q(1000*sin(θ+π/2)+0.5))` using native conversion `0x5D1B80`, **not** a tested cross-platform rounding/geometry contract.

**Correction/dedup:** 2026-10-21 source establishes the two signed gates and high-level trig relationship; 2026-10-29 native study refines its ESI output alias, sign, constants, branch-dependent overwrite and continuation. The earlier 19H clock/candidate report and other B trig/AI studies are prior evidence, **not** new discoveries here. No refused downstream body was inspected or included. Named `TrigCosNegSinToTwoInts` only for its native helper body; no speculative new struct fields or generic target-selection conclusion. Find via `kb.py addr 0x420900`, `kb.py find TrigCosNegSinToTwoInts`, `kb.py docs 0x420900`, or `kb.py files --task T013`. Original-game Golden PASS=0, strict MATCH=0, new READY=0; P0 G4 external-result commit remains unproven.

## T011/T024 historical group selection and mode-3 list (2026-11-02 native curation)

Three pre-existing B 10H-12H research IDs have independent original-source SHA256 checks and **bounded native x86 site rechecks** (36 selected instruction sites including direct E8). Each ID is **CURATED_STATIC only for the stated branch, load, accumulator and direct-call evidence**. Report-level radius/rank interpretation, FPU details and gameplay consequences remain INFERRED/VERIFY, never a new READY or original-game Golden (PASS0, strict MATCH0).

| Unique owner research ID | Independently confirmed original-PE evidence | Original PC source and actual SHA256 | Private GitHub intake |
|---|---|---|---|
| `B-OFFLINE-20261101-10H-T011-T024-GROUP34-PROXIMITY-GATE-01` (**CURATED_STATIC**) | `0x569392/0x56939B` compare distinct Unit `+0x1867C/+0x1867E` bytes with zero. `0x5693ED/0x5693F2` load `[EBP+0x34]` and form `ECX + 2*EAX`; `0x56ADC1/0x56AE85 -> 0x569360` E8 edges. `0x5680BE` initializes DWORD `[ESI+0x1C]=0x100`, i.e., little-endian `+0x1D=1`; `0x56AB6D` increments `[EBP+0x3C]`. | `data/T011_T024_GROUP34_PROXIMITY_RATIO_100TICK_NATIVE_20261101_10H.md` SHA256 `EVID-0208` | B 10H（原資料は非公開）, PR #9 head `[旧非公開Gitコミット参照]` |
| `B-OFFLINE-20261101-11H-T011-T024-GROUP34-DUAL-BUCKET-GATE-01` (**CURATED_STATIC**) | `0x56962A/33/3C/45/4E` test **two zero-valued bytes and three signed-relevant dword fields** on candidate Unit; `0x56965F/6D` write AL=0/1. `0x52906D -> 0x569610` E8. `0x5290A7/AA` add `group+0x34` to stack sum `+0x18` while `0x5290DD/E0` add to separate sum `+0x20`. `0x56971A -> 0x569730` E8 adapter edge. | `data/T011_T024_GROUP34_DUAL_BUCKET_ELIGIBILITY_NATIVE_20261101_11H.md` SHA256 `EVID-0167` | B 11H（原資料は非公開）, PR #9 |
| `B-OFFLINE-20261101-12H-T011-T024-DUAL-LIST-MODE3-VECTOR-01` (**CURATED_STATIC**) | `0x5290A2 -> 0x5299E0`, `0x5290BE/0x5299E9 -> 0x4C52D0` E8 sites; `0x529138` compares owner `+0x474` with 3; `0x52913F` branches if not 3. `0x52916C` then `0x529186` call `0x52AB50` in sequence. **ASM erratum:** `0x5299F1/0x5299F6/0x5299F8/0x5299FB` implement unsigned `0x3FFFFFFE-count >= 1` branch, NOT merely a Ghidra shorthand equality test. `0x5291DE` writes an x87 qword to `[EBP+0x28]`. | `data/T011_T024_DUAL_LIST_MODE3_VECTOR_NATIVE_20261101_12H.md` SHA256 `EVID-0057` | B 12H（原資料は非公開）, PR #9 |

**Provenance / corrections:** all three original B reports matched SHA256 from the current authorized PC; original PE `rea_lab/targets/hakushin067_Vahren.exe` independently matches SHA256 `EVID-0283`. Selected x86 sites 36/36 matched their expected mnemonic and operands, including branch/CALL destinations; no new reverse-compilation or original execution. These IDs were pre-existing owner reports, not three newly discovered algorithms. 11H narrows 10H's vague "two uses" of `+0x34` to separate stack accumulators and expands the eligible candidate filter; 12H adds sequential helper CALLs and corrects the V9 shorthand equality-versus-unsigned-capacity branch. No duplicate of B09H's earlier `0x569280` field calculation.

**Do not infer:** the precise proximity ratio, eligible-set semantics under all branches, signed overflow/FPU rounding, whether the two insertion sets are ultimately ordered B-to-A in all states, the actual Unit record identity for `[EBP+0x28]`, or final AI target/movement/retreat. Source reports describe some of these as INFERRED/VERIFY. No `symbols.tsv` or `structs.tsv` field name was promoted. Unrecovered 03H/07H/10-25 and 21 previous safety holds remain unchanged. Real original-game Golden PASS=0 and strict MATCH=0.

## T013/T024 bounded conditional dispatch (independent 2026-11-02 native review)

Two distinct owner research IDs are now **CURATED_STATIC only for the bounded original-x86 instructions and edges**. One related ID is **PARTIAL_CURATED** for two E8 edges and remains VERIFY for V9-inferred parameters. All three original B report hashes and the authorized original PE SHA256 were independently rechecked. No original gameplay or synthetic worker was run. Golden PASS=0, strict MATCH=0, newly READY=0.

| Research ID, status | Independently verified fact | Original owner report and SHA256 | Private GitHub intake source |
|---|---|---|---|
| `B-20261101-20H-T013-T024-528E86-ONEC-DISPATCH-GATE-01` (**CURATED_STATIC**) | At `0x528E6A`, byte `[EAX+0x1C]` is compared with zero; nonzero skips this element's `0x528E86 -> 0x569730` E8, not the whole loop. `0x529750` and `0x529921` also directly E8-call `0x569730` through different preparation branches. | `data/T013_T024_528E86_GROUP1C_GATE_DISPATCH_NATIVE_20261101_20H.md`; `EVID-0278` | owner B 20H（原資料は非公開）, source PR #7 head `[旧非公開Gitコミット参照]` |
| `B-20261101-21H-T013-T024-MODE0-DISPATCH-FOUR-GATE-01` (**CURATED_STATIC**) | This **specific** callsite additionally requires `[EBP+0x34C]!=0`, `[EBP+0x474]==0`, nonempty list at `[EBP+0x348]`, and byte `[candidate+0x1C]==0`. `0x528E8B/0x528E93` advance and test the next list element. | `data/T013_T024_MODE0_DISPATCH_UPSTREAM_GATES_NATIVE_20261101_21H.md`; `EVID-0030` | owner B 21H（原資料は非公開）, source PR #7 |
| `B-20261101-22H-T024-DUAL-CALLER-FACTOR-PROVENANCE-CROSSJOIN-01` (**PARTIAL_CURATED / VERIFY**) | Only native `0x5272AB -> 0x528DB0` and `0x528A04 -> 0x528DB0` E8 edges independently checked. Source's differing floating-value producers, parameter ABI and branch semantics rely on V9 interpretations, **not admitted as independent native meaning**. | `data/T024_DUAL_CALLER_FACTOR_PROVENANCE_STATIC_20261101_22H.md`; `EVID-0013` | owner B 22H（原資料は非公開）, source PR #9 head `[旧非公開Gitコミット参照]` |

Original PE `rea_lab/targets/hakushin067_Vahren.exe` SHA256 `EVID-0283`. End-exclusive native-window SHA256 verified: `[0x528E53,0x528E9D)` `EVID-0172`; `[0x528DFB,0x528E9A)` `EVID-0224`; `[0x529724,0x52975B)` `EVID-0289`; `[0x5298FA,0x52992E)` `EVID-0049`. Direct E8 sites 5/5 and selected mnemonic-level x86 instruction checks 10/10 passed.

**Precedence and de-duplication.** `B-20261023-18H-T013-TROOP-DISPATCH-ROUTE-01` already described the `0x569730` dispatch family, so it is not rediscovered. B 20H adds only the specific byte gate and three-site crosswalk. B 21H extends 20H with enclosing four-gate reachability and next-node loop, not another `+0x1C` discovery. B 22H links older 2026-10-25 T024 caller/selector studies; only its two E8 edges are independently admitted here. B 18-19H transformed-coordinate / ftol history remains separate.

**Still VERIFY.** The candidate Unit/Troop object identity, the meaning of `+0x1C`, the role of owner offsets `+0x34C/+0x474`, final target selection, real movement, native floating ABI, other callers, live RNG and external-result settlement remain unresolved. The four gates describe reachability of **only `0x528E86`**, not all calls to `0x569730` or gameplay correctness. Ambiguous fields do not justify new `symbols.tsv` or `structs.tsv` entries. No protected VA, rejected operation, raw game asset or giant generated DB was imported.

## T024: local list-merge and dual reference-call sites (2026-11-02 curator native review)

Two **previously published**, distinct B owner IDs from PR #15（非公開の旧出典）, pinned owner head `[非公開Gitオブジェクト参照]`, are **CURATED_STATIC only within the following original-x86 windows**. The source Markdown files already existed on private develop: this is not new intake or evidence of original gameplay. The curator rehashed both exact PC source reports and the independently stored original PE; the SHA256 values match the owner receipts. Capstone verified 13 explicitly expected instruction-byte sequences across the two IDs, both 41-byte B18 window SHA256s, and the stated direct-call targets. Original-game Golden PASS=0, strict MATCH=0, new READY=0.

| Unique owner research ID and independently admitted static meaning | Source and corrections |
| --- | --- |
| `B-20261101-17H-T024-52AD00-MERGE-TIE-LOCAL-STABILITY-01` (**CURATED_STATIC** for the bounded E8/branch sites) | Owner source `data/T024_52AD00_MERGE_TIE_LOCAL_STABILITY_NATIVE_20261101_17H.md`, actual SHA256 `EVID-0107`; private source receipt（原資料は非公開）. Native `0x52AD35 -> 0x526030` E8; `0x52AD3A` TEST AL; `0x52AD3C` JE `0x52AD59` on zero; `0x52AD4C/0x52AD72 -> 0x4C5800` E8. Three caller sites `0x529EAE/0x529F04/0x529F74 -> 0x52AD00` E8 independently decoded. Local left-first **equal-distance** interpretation is an owner static-pseudocode + comparator inference, not proven global stable sorting, complete splice behavior or live target order. |
| `B-20261101-18H-T024-DUAL-REFERENCE-COORD-AND-PC-RESTORE-01` (**CURATED_STATIC** for the bounded stores/calls) | Owner source `data/T011_T024_DUAL_REFERENCE_COORD_NATIVE_20261101_18H.md`, actual SHA256 `EVID-0220`; private source receipt（原資料は非公開）. Original PE windows `[0x529691,+0x29)` SHA256 `EVID-0140`, `[0x529851,+0x29)` SHA256 `EVID-0272`. At `0x529691` and `0x529851`, respectively EDI and ESI are stored at common `0x8BE048`; both call `0x5D1B80`, store EAX to common `0x8BE04C`, and then E8-call `0x529DC0` via `0x5296A8/0x529868`. The difference of argument registers and stack slots is static; actual reference-coordinate semantics, values, ABI and re-entrancy are VERIFY. |

**Dedup / corrected scope:** Earlier B13 had already cited the two `0x529DC0` caller sites and the three `0x52AD00` callers; these edges were **rechecked**, not counted as five new native findings. B15's earlier NaN/nontransitive comparator study and B16 midpoint rounding are separate prior research, not independently adopted here. B17 does not establish stability across 26 buckets, aliasing, NaN, overflow or input ordering. B18 does not establish that EDI and ESI always differ, nor that either global represents a durable external Unit identity. No new `symbols.tsv`/`structs.tsv` rows: neither formal ABI nor semantic field names have been established. Final AI target, movement, the G3-only NOOP and external G4 result application stay unproven; consult [battle takeover boundary](REF_BATTLE_TAKEOVER.md).

**Review receipt:** Original PE read-only SHA256 `EVID-0283`; 2/2 source report SHA256 matched; 2/2 B18 bounded-window hashes and 13/13 selected instruction byte sequences matched; 12 call/branch decodes printed. The original game was **not executed**. Next meaningful B cursor: B19H reference/ftol/Y-flip original receipt and independently bounded native evidence; never double count the B13, B17 or B18 callsite overlaps.

## B group-score, midpoint and transformed-reference provenance (2026-11-02 bounded original-x86 review)

Three **existing** B owner research IDs, already safely staged as source text on private develop, were independently reviewed with original PE SHA256 `EVID-0283` and current PC report-byte SHA256. The owner V9 interpretations and historical synthetic results are preserved separately from the instructions actually redecoded below. **CURATED_STATIC** applies to specific native operations and CALL targets; arithmetic interpretation is conditional on the shown register model and input bounds, not actual in-game movement or damage. Original gameplay Golden PASS=0, strict MATCH=0, new READY=0.

| Owner research ID and PC source receipt | Independently checked bounded original x86 | Evidence limit / corrections |
| --- | --- | --- |
| `B-OFFLINE-20261101-09H-T011-T013-GROUP34-WEIGHTED-SQRT-01`, intake（原資料は非公開）, `data/T011_T013_GROUP34_WEIGHTED_SQRT_AL1_NATIVE_20261101_09H.md`, source SHA256 `EVID-0137` | Function `0x569280` original 222-byte SHA256 `EVID-0262`. Confirmed `0x56928C` store group `+0x34`, `0x5692ED` LEA for two-times operand, `0x56930D` signed IDIV, `0x56930F` compare group `+0x30` to 1, `0x56931C` signed JGE, native E8 chain `0x56933A -> 0x5E3B70`, `0x569345 -> 0x5B6ED0`, `0x56934D -> 0x5D1B80`, `0x569352` IMUL, `0x569355` final `+0x34` store and existing `0x56902C -> 0x569280` E8. | This proves bounded arithmetic/control-flow ingredients, not the **meaning** of group `+0x34`. Owner's weighted average/capped-vs-sqrt branch and full member eligibility interpretation remain INFERRED/VERIFY; no new morale/HP/power symbol name. B08's earlier `0x56902C` and downstream B10/11 group+0x34 studies are dedup-linked, not re-discovered. |
| `B-OFFLINE-20261101-16H-T011-T024-MIDPOINT-SAR-ROUNDING-OVERFLOW-01`, intake（原資料は非公開）, `data/T011_T024_NATIVE_MIDPOINT_SAR_ROUNDING_OVERFLOW_OFFLINE_20261101_16H.md`, source SHA256 `EVID-0249` | Original six instructions redecoded in order: `0x526074` `MOV EDX,[ECX+0x40]`; `0x526077` `MOV EAX,[ECX+0x48]`; `0x52607A` `MOV ECX,[ECX+0x4C]`; `0x52607D` `SUB EAX,EDX`; `0x52607F` `SAR EAX,1`; `0x526081` `ADD EAX,EDX`. | For signed 32-bit operands `a,b`, the x86 sequence computes `wrap32(a + SAR(wrap32(b-a),1))`. Without difference overflow this gives mathematical floor midpoint, **not generally C integer truncation of (a+b)/2** for negative odd sums. With overflow the swapped endpoints need not agree. Old B13 identified the position fields and `0x52AD35` comparator call; B16 adds only the SAR/overflow arithmetic distinction. Historical 263169-pair synthetic count was NOT rerun here. The real-game input domain and global ordering remain VERIFY. |
| `B-20261101-19H-T024-GROUP-REF-FTOL-YFLIP-CROSSJOIN-01`, intake（原資料は非公開）, `data/T024_GROUP_REF_FTOL_YFLIP_NATIVE_20261101_19H.md`, source SHA256 `EVID-0206` | Both 67-byte original chains independently SHA256 matched: `0x529666..0x5296A8` = `EVID-0063`; `0x529826..0x529868` = `EVID-0147`. Native `0x529666/0x529826` invoke IAT `0x6092BC`; independent PE import resolves to `d3dx9_35.dll!D3DXVec3TransformCoord`. Both sequences load stack `+0x94`, `FCHS` at `0x529673/0x529833`, store stack `+0x94`, load `+0x90`, call `0x5D1B80` twice, then store the common globals and call `0x529DC0` (B18 overlap). `0x5D1B80` original 28-byte SHA256 `EVID-0003`: global `0xB14A40` zero selects JE `0x5D1BB6`; nonzero includes `0x5D1B95` CVTTSD2SI. | FCHS proves x87 sign inversion in the selected data path; not a claim about screen Y or complete transform inputs. Both ftol routes may differ: the `0x5D1BB6` separate path's full rounding semantics/control word were NOT reverified and stay VERIFY. Prior B18 covers shared stores and callers; B19 is an upstream producer review, **not** a new ftol symbol or two independent target systems. |

**Review integrity and next cursor:** PC report SHA256 matched the B09/B16 prior owner receipts and was freshly measured for B19. Four native source-window SHA256s matched (B09 222 bytes, B19 two 67-byte windows and 28-byte ftol), with B09 12, B16 6 and B19 27 selected disassembly sites printed and inspected; IAT symbol was independently resolved. These native read-only rechecks did not run the game or recreate historical synthetic tests. No new `symbols.tsv`/`structs.tsv` semantic names are justified. The remaining prior B08 25-call/AL classification, B15 NaN comparison and other B/E/REA historical owner IDs require independent source/errata and scope review, not speculative automatic promotion.

## T011/T013 B08 group+0x1E caller AL provenance (2026-11-02 curator)

Research ID `B-OFFLINE-20261101-08H-T011-T013-GROUP1E-CALLSITES-AL-POSTCALL-01` was **already PUBLISHED_INTAKE** in the B source（原資料は非公開）. Curator independently rehashed the PC original `data/T011_T013_GROUP1E_ALL25_CALLER_AL_POSTCALL_NATIVE_20261101_08H.md` to SHA256 `EVID-0178`, checked original PE SHA256 `EVID-0283`, then decoded **all 25 owner-listed** direct E8 callsites into `0x5695B0` and verified their preceding input-setting bytes: **21 XOR AL,AL** (AL=0), **4 MOV AL,1** (AL=1). These are **CURATED_STATIC only for this enumerated callsite set**; the audit did not prove that all possible indirect or direct calls are covered, or any site actually executed in original gameplay.

Immediate native successor partition also rechecked: of 21 AL=0 sites, **18** directly proceed via PUSH ESI / E8 `0x568FB0`, and **3** (`0x420269/0x528356/0x528416`) have distinct MOV-ESI / E8 `0x568460`. One AL=1 site `0x52830C` directly proceeds to `0x529B60`; the other three have none of these three recognized immediate helpers. Independently compared **nine original instruction-byte windows**: `0x5695B6` stores AL into group+0x1E, `0x568FB6/0x568FBC` test/branch on *different* group+0x1D, `0x568FDD` touches Unit+0x1867D, and `0x568487/0x56848D` store to distinct Unit+0x186A4/0x186A8. Native direct E8 `0x568FED -> 0x576F70` and `0x56902C -> 0x569280` were checked. Do NOT conflate group+0x1C, +0x1D, +0x1E or the two continuation helpers into one semantics/ABI.

**Dedup and limitations:** B07 previously identified the `0x5695B0` setter; B09's `0x569280` group aggregation and its `0x56902C` caller were already examined. Only the exact enumerated AL input and post-call control-flow split adds independently admitted evidence here. Neither complete group ownership, Unit game effects, morale/retreat, ABI nor original gameplay Golden is established; no new `symbols.tsv`/`structs.tsv` name. Original Golden PASS=0, strict MATCH=0, new READY=0. Next cursor: possible indirect callers and the safety-eligible remaining B historical IDs, not a forced global behavioral claim.

## T012 Damage and healing context
- Native context loader treats raw damage_max, damage_min, damage_max2, damage_min2 == 0 as a sentinel preserving compiled effective defaults, not as literal zero-percent damage.
- Listed PE defaults: damage_max=1.2, damage_min=0.8, damage_max2=1.0, damage_min2=0.6.
- Source: data/T012_BATTLE_CALC.md, section 1 (damage random-context zero sentinel).
- Timed effects use GameTask virtual update and type-dependent gates. Rush and Heal cannot be collapsed into identical callback schedules.
- Sources: data/T012_RUSH_GAMETASK_VIRTUAL_STATUS_GATE_NATIVE_20261027_17H.md; data/T012_RUSH_SKILL_INTERVAL_FIRST_TICK_BURST_NATIVE_20261027_18H.md.
- Damage/heal outputs, exact RNG frame ordering and end-of-battle commit remain P0/VERIFY.

## T013 Target search cadence
- Context key unit_search_bdr is loaded at native 0x45AD54; fallback 100 is stored in global 0x65BCAC.
- Unit+0x1E534 is a per-unit search counter. Native 0x57B870 uses the cached target below threshold and full search when the threshold is reached.
- At B=100 the full-search counter reset has a static range -10..9, so ordinary retarget is not a simple every-100-ticks modulo event.
- Other relevant sites: 0x545774, 0x57AADF, 0x57E5AD (forced refresh).
- Source: data/T013_AI.md, opening section 'target search cadence'.
- The detailed final target eligibility and prioritization are still VERIFY.

## T013 / T024 AI category and issue-to-Unit
- Native 0x449500 category dispatch labels are: 0 hold; 1/2/7 even; 3 push; 4/5 hold; 6 advance; 8 back.
- Label equality does NOT imply identical numeric behavior: category 0 uses coefficient 0.6 while categories 4/5 use 0.8; category 6 uses 0.3.
- Native 0x44963B..0x4496E5 traverses a candidate Unit pointer array and conditionally calls 0x577220 via 0x4496C4 to update Unit+0x1E4FC and Unit+0x1E4F8.
- The last caller's category source at 0x44C76E and the final movement/attack consumer are VERIFY.
- Bundled context.dat btl_limit=1300 and btl_limit_c=1500 correspond to time thresholds 260/300 in the ordinary positive-number branch through 0x449500 and getter 0x46F4C0.
- Sources: data/T013_AI.md, sections B-20261031-02H..04H; data/T013_BTL_LIMIT_EFFECTIVE_DAT_AND_GETTER_CACHE_NATIVE_20261031_03H.md; data/T013_CATEGORY_LABEL_WEIGHT_VECTOR_FANOUT_NATIVE_20261031_04H.md.
- T024 adds battleEvent / Ai戦闘制御_* scripts on top of native T013 behavior; do not conflate a script-layer tactical order with native target choice.
- Source: data/T024_HAKUSHIN_BATTLE_AI.md, opening engine/script boundary and activation sections.

## T028 Morale, death callbacks, retreat
- Parser name dead_event is at VA 0x627FF8; construction copies callback name to Unit+0x1861C; native death path 0x5789F2 checks nonempty and invokes dispatcher 0x4321B0 for named events. Special 'count' takes a distinct route.
- Source: data/T028_MORALE.md, 'Unit dead_event' opening section.
- In mode1 temporary retreat-tree release, the correct native range-erase CALL site is 0x5AC611 -> 0x510850.
- The prior claim that 0x5AC609 is a CALL site is an explicit ERRATUM, not a second valid caller.
- Sources: data/T028_POSTRET_TEMP_TREE_RANGE_ERASE_CALLSITE_CORRECTION_NATIVE_20261030_08H.md; data/T028_POSTRET_FULLRANGE_CALLER_ARGUMENT_PROOF_NATIVE_20261030_09H.md.
- Real retreat choice, state lifetime and battle-result persistence are not determined by static container cleanup alone.

## P0 acceptance
- Require same-run original EXE/DAT/SAVE/MAP/input/RNG and observed target, HP/status, Unit fields, tactics and next tick before marking Golden PASS.
- Keep failed/safety-refused evidence and unresolved 10/25 research recovery separate from verified conclusions.
- Work from the original referenced reports and index if any later correction contradicts this summary.


## T013 category-3 input producer (05H)
- B-20261031-05H-T013-EBX3-INPUT-01 (data/T013_MODE3_EBX_CATEGORY_PRODUCER_NATIVE_20261031_05H.md): 0x44C72B MOV EBX,3 to 0x44C76C PUSH EBX / 0x44C76E CALL 0x449500. The nested indirect-call path leaves the complete ABI unproven; category=3 at entry requires ordinary register preservation.
- With eligible Units, the category-3 branch can select 'push' if manager+0x98>10, 'advance' (category 6) otherwise, and 'even' (category 7) under an additional group/manager condition. This adds origin evidence, not another count of the 04H category loop; downstream behavior stays VERIFY.

## T013 dual mode-dependent score fields (12H)
- B-20261031-12H-T013-DUAL-SCORE-COMPARATORS-01 (data/T013_DUAL_SCORE_RANK_FIELD_NATIVE_20261031_12H.md) maps 0x448E90 and native E8 callers 0x449792/0x449959/0x449F96/0x48E61D. No proven final attack target follows solely from these callers.
- At 0x448FA6..0x448FBF, mode==2 selects candidate +0xA0C; other modes use +0xA10 for score reset. At 0x448F84/0x44926E, comparison routines 0x447240/0x447260 are passed to 0x47BB50, both comparing the corresponding field with signed-greater SETG.
- At 0x449280..0x4492C8, rank starts at 10000, but B13 corrects the 12H interpretation: the first non-sentinel raw score becomes a fixed comparison ANCHOR (not the preceding candidate's score); each later candidate differing from that anchor decrements rank, even when adjacent lower scores tie. The 2..32-item comparator sort path is STATIC; 33+-item tie stability, final target, score meaning and gameplay remain VERIFY. See the explicit B13 erratum below.
- Independent source PE SHA256 (exclusive end): 0x447240..0x44727A = EVID-0078; 0x448FA6..0x448FC9 = EVID-0253.
- Correction to B 04H provenance: the expected SHA EVID-0177 for '0x4495C3..0x4496F2' matches 0x4495C3..0x4496F3 as an end-exclusive range (304 bytes), NOT the 303-byte exclusive end. This is a one-byte endpoint notation correction, not a new finding.
- Both IDs remain STATIC/INFERRED/VERIFY/NOT READY, with original gameplay Golden PASS=0 and strict MATCH=0; two comparator codelets are absent from current V9 function entries, not absent from original PE.

## T013 two category score writers and bounded RNG evidence (B 00H/01H)
- Owner B/T013 IDs B-20261031-00H-T013-CATEGORY-WEIGHT-RNG-INLINE-HELPER-01 and B-20261031-01H-T013-HALFBIAS-FPTOL-LOOP-01. Sources data/T013_CATEGORY_WEIGHT_RNG_INLINE_HELPER_NATIVE_20261031_00H.md and data/T013_HALF_BIAS_FPTOL_RNG_LOOP_NATIVE_20261031_01H.md. Earlier 04H category labels and 05H category3 producer are not independent findings here.
- Both original-x86 paths 0x44CB29..0x44CBBF and 0x449688..0x4496C4 load integer 200 and select coefficient category0=0.6, category6=0.3, otherwise=0.8. The local original-PE doubles at 0x63B1E8/0x63B248/0x63B0C8 independently matched; x87 start/restart value at 0x63B050 is 0.5.
- The 0x44CB3B/6D/9A path inlines bounded RNG; 0x4496B9 instead calls already-named helper 0x40ED80 and 0x4496C4 calls 0x577220 with Unit/label/integer score. Native 0x5B6EAB updates an LCG and masks return with 0x7FFF, yielding integer 0..32767. PE scale constant 0x63B080 is exactly 1/32768.
- Under a normal finite-positive x87 path the inferred bounded sample is 1+trunc((rand/32768)*(trunc(0.5+200*c)-1)); nominal N=120/60/160 yields maxima N-1, not N. Actual RNG call order, rounding controls, all Unit-eligibility gates, speed/movement semantics and game observations remain VERIFY. Existing symbols Rng_RangeInclusive, rand and ftol remain unchanged.
- Provenance correction only: B00's four original expected SHA256 values each match the bounded original PE when the report's ending 0x44CBC6/0x4496C8/0x577254/0x40EDAC are treated as INCLUSIVE, i.e. end-exclusive 0x44CBC7/0x4496C9/0x577255/0x40EDAD. This 1-byte upper-end convention is NOT new behavior. Do not rewrite owner research.
- B01's 0x449500+0xF0 and 0x5B6EAB+33-byte windows matched. Its quoted 0x5D1BB6+0xB0 ftol SHA did NOT match independent source bytes and is HELD for provenance clarification; it cannot justify whole-function/ABI or all-value rounding claims. However individual Capstone 0x5D1B80 CMP, 0x5D1B95 CVTTSD2SI, 0x5D1BBF FLD, 0x5D1BDB TEST and the numeric constants did match independently.
- Original-x86 bounded constants/E8/commands STATIC; positive-finite formula INFERRED; x87 control, negative/NaN, overflow and gameplay VERIFY. Original Golden PASS=0, strict MATCH=0, new B READY=0.

## T013 correction: fixed-anchor rank, small-list sort ABI (B 13H supersedes 12H inference)
- Research ID B-20261031-13H-T013-SORT-ANCHOR-TIE-CORRECTION-01, owner B/T013; primary data/T013_DUAL_SCORE_SORT_ANCHOR_TIE_CORRECTION_NATIVE_20261031_13H.md and the 13H B HANDOFF receipt. The earlier 12H report correctly discovered mode-dependent +0xA0C/+0xA10 signed comparators, but its interpretation that equal adjacent scores retain a shared rank was overbroad.
- At 0x449273..0x44927B, caller passes comparator pointer, element budget, end and begin and cleans 16 bytes after E8 0x449276→0x47BB50. For 2..32 elements, native 0x47BBF6 invokes comparator-based insertion sort at 0x44D6A0. Comparator 0x447240/0x447260 returns signed SETG on the matching field. This locally proves descending ordering and tied relative order for the 2..32 branch only. 33+ uses a partition/recursive path, tie stability VERIFY.
- Native 0x449285 initializes EDI=0x80000008 (sentinel), 0x4492AF/B7 captures the first raw score once, 0x4492BB compares all later elements to that FIXED score, and 0x4492BF decrements EBP from 10000 for each nonmatching candidate. EDI is not updated every iteration; equal lower scores still decrement. Low-threshold exclusion at 0x4492C0 can skip a write but does not undo the decrement.
- Synthetic derived counterexamples, not original gameplay: sorted [20,20,8,8] -> [10000,10000,9999,9998]; [20,8,8,8] -> [10000,9999,9998,9997]. This is the correction relation 13H > 12H, not a second independent first discovery of the score fields.
- Independent original PE readback 4/4 bounded windows SHA matched B13: 0x449296..0x4492CE = EVID-0095; 0x47BB50..0x47BC52 = EVID-0288.
- Limits: exact final target consumer, eligible scene and mode, real 33+ tie behavior, sentinel raw score cases and original gameplay remain VERIFY/NOT READY. Original Golden PASS=0, strict MATCH=0; no E MASTER or owner READY promotion.

## T013 post-rank cleanup and per-Unit kind-8 dispatch (B 14H; new crosswalk)
- Research ID **B-20261031-14H-T013-RANK-CLEANUP-UNIT8-CALLCHAIN-01**, owner **B/T013**. Primary owner report: `data/T013_RANK_CLEANUP_TO_PERUNIT_EVENT_CALLCHAIN_NATIVE_20261031_14H.md` (PC source SHA256 `EVID-0042`); confirmation in `data/T013_AI.md` and `evidence/LANE_B_HANDOFF.md`. Source is read-only on the authorized research PC; original PE SHA256 `EVID-0283`.
- After the B13-known rank writeback, native `0x4492CF..0x449320` follows vector-buffer release `0x4492DB -> 0x5B6BBB` (conditional), temporary-tree range erase `0x4492FB -> 0x510850`, and head release `0x449305 -> 0x5B6BBB` before `RET 4`. **Rank completion is not evidence of a final selected target or target-pointer return.** The exact callee exception/side effects remain VERIFY.
- Scheduler A: `0x449792 -> 0x448E90` is followed by a Unit-pointer-vector walk, `Unit+0x1867C==0` test and mode-dependent additional `0x44D070` index gates. On the admitted local path `0x44982B -> 0x577A20` is called with `ECX=Unit, EDX=8`. Scheduler B: `0x449959 -> 0x448E90` checks its own vector and `Unit+0x1867C==0`, then `0x44999D -> 0x577A20` with the same registers; **B does not show A's two-stage index gate**. No claim about the other two known rank callers (`0x449F96`, `0x48E61D`).
- In the `0x577A20` callee the native gates inspect `Unit+0x8C/+0x1F8/+0x1F9` and branch on dispatch kind 8. This confirms a **static per-Unit kind-8 call contract**, not eventual attack selection, an emitted notification, or executed behavior. Native `0x625012` and `0x625013` are NUL bytes; the two PUSH sites do not prove distinct named actions.
- Independent read-only PE evidence: native `E8` targets independently matched at seven sites (`0x4492DB/FB/305, 0x449792/82B, 0x449959/99D`). Four bounded end-exclusive source SHA256 windows matched the owner report: `[0x4492CF,0x449321)` = `EVID-0080`; `[0x449792,0x449837)` = `EVID-0171`; `[0x449952,0x4499AD)` = `EVID-0121`; `[0x577A20,0x577A91)` = `EVID-0037`. V9 read-only inspect `0x44999D` reports enclosing function `0x4498E0` and its verified outgoing E8.
- **Dedup/correction**: B12 established the score-mode fields and four rank callers; B13 corrected fixed-anchor ranking and small-list sort. Do **not** recount these as B14 discoveries or infer a different final target. New B14 evidence is the cleanup order plus the contrast of two post-rank per-Unit dispatch paths. Owner status **STATIC** (bounded native call sites/branches), **INFERRED** (scheduler/dispatch semantics), **VERIFY/NOT READY** (final target, full ABI, causality). Original-game **Golden PASS=0, strict MATCH=0, DYNAMIC=0**; no E MASTER or READY promotion.

## T013 per-Unit candidate records, bucket merge and bounded RNG provenance (B 15H–18H)
- Source authority: original unmodified PE SHA256 `EVID-0283`; B owner/T013. All following behavior is **STATIC at bounded original x86 sites**; collection interpretations are **INFERRED**, actual target / RNG stream / game results **VERIFY**. This extends B14 but does not recount B12–14 score/rank/caller discoveries. Original gameplay Golden PASS **0**, strict MATCH **0**, new B READY **0**.
- **B15** `B-20261031-15H-T013-KIND8-RANDOM-PAYLOAD-QUEUE-01` — `data/T013_KIND8_RANDOM_PAYLOAD_QUEUE_NATIVE_20261031_15H.md`: after the previously established kind-8 `0x577A20` dispatcher, `0x577D82 -> 0x5A3DF0` builds a temporary Unit-linked record; `0x577DCB -> 0x579EB0` processes a collection. A non-kind-8 path separately uses `0x577ADE -> 0x5A3DF0` and `0x577B27 -> 0x579EB0`. At `0x5A3E55` the producer calls original RNG `0x5B6EAB`, multiplies by original `100/32768` constants and converts before storing record `+0x28`; rounding/endpoint remain VERIFY. `0x579F04` checks source-list `+4` against 2, corresponding to `Unit+0x18654` at this caller; 0/1 bypasses the multi-element branch but does not prove the earlier RNG call is skipped. Four bounded source SHA windows independently match.
- **B16** `B-20261031-16H-T013-BUCKET-LIST-MERGE-COMPARATOR-01` — `data/T013_BUCKET_LIST_MERGE_COMPARATOR_NATIVE_20261031_16H.md`: `0x579EB0` uses 26 intermediate 12-byte buckets, E8 `0x579FF9/0x57A097/0x57A14D -> 0x57A830` merge, `0x57A890 -> 0x5A3EA0` comparator and `0x57A8AB/0x57A8D7 -> 0x4C5800` node splice. Comparator selects candidate `+0xA0C` in mode 2, otherwise `+0xA10`, with conditional `+0xA14` and secondary comparisons `+0x40/+0x4C/+0x60/+0x110/+0x290/+0x294`; their game meaning and final order remain VERIFY. **Source-range notation correction**: all three original-PE hashes labeled `0x57A830..0x57A909`, `0x5A3EA0..0x5A4006`, `0x4C5800..0x4C5875` match **inclusive** end points (218/359/118 bytes; 3/3), not end-exclusive points (217/358/117 bytes; 0/3). This is a one-byte notation fix, not an additional finding.
- **B17** `B-20261031-17H-T013-INPUT-DRAIN-RETURN-LIST-CAP-01` — `data/T013_INPUT_DRAIN_RESTORE_LIST_CAP_NATIVE_20261031_17H.md`: `0x579F7D -> 0x4C5800` moves each source node into temporary carry, `0x57A0D9` repeats while count is nonzero, then `0x57A14D` folds remaining buckets and `0x57A182 -> 0x4C5800` restores a bulk range to the original source list. Generic splice checks unsigned capacity against `0x3FFFFFFE` at `0x4C5808`, with overflow caller `0x4C5819 -> 0x5B5B6D`. **This is not a Unit/gameplay limit.** Five independently matched bounded original-PE SHA windows; input-vs-output alias, exceptional states and final target remain VERIFY.
- **B18** `B-20261031-18H-T013-RNG-CONTEXT-CARRY-NONUSE-01` — `data/T013_RNG_CONTEXT_CARRY_NO_DIRECT_CMP_NATIVE_20261031_18H.md`: record `+0x28` is copied by `0x577DC4/0x577DC8` (kind 8), `0x577B20/0x577B24` (other kind) and `0x579FF6/0x57A094/0x57A14A` before merge. In bounded native `0x5A3EA0..0x5A4006`, this callback **does not directly load context+0x28**. Do not infer that this value is the comparator tie-break or that no indirect/other consumer exists. Eight matching bounded source SHA windows; actual target / next tick / indirect aliases remain VERIFY.
- **Verification receipt**: independent original-PE full SHA matched, 20/20 B15–18 bounded windows matched after the above explicit B16 inclusive-end interpretation, and 14 relevant native E8 CALL targets matched. V9 is a STATIC cross-reference index only; same VA, shared caller and source mentions are not distinct discoveries. The earlier 12H adjacent-tie interpretation remains superseded by 13H fixed-anchor correction.
- **P0/next**: determine the actual `Unit+0x18654` writer, any direct or indirect `record/context+0x28` consumer beyond this callback, exceptional/overflow comparison behavior, final selected target and original unmodified-game Golden observations. HOLD21/forbidden VA, missing 10/25 original, and all original EXE/DAT/ZIP remain untouched and are not source-promotion evidence.

## T013 per-candidate score jitter: separate RNG channel (B 19H)
- Research ID `B-20261031-19H-T013-CANDIDATE-A14-PER-NODE-RNG-01` (owner B/T013), original report `data/T013_CANDIDATE_A14_PER_NODE_RANDOM_SCORE_NATIVE_20261031_19H.md` and source-specific probe. Native `0x577AA7/0x577D47 -> 0x57A7D0` traverses nonempty linked candidate list; for each node `0x57A7E3 -> 0x5B6EAB` draws RNG, `0x57A7FC -> 0x5D1B80` converts after multiplying original constants `1/32768` and `-8.0`, then `0x57A808` writes candidate `+0xA14 = -4 - ftol(rand * -8/32768)`. Under a normal truncation-toward-zero 0..32767 rand path this implies -4..+3; actual FP control and distribution are **INFERRED/VERIFY**. The loop skips draws when source list is empty.
- **Correction of possible overgeneralization**: B18 established only that `context/record+0x28` is not **directly read** by the `0x5A3EA0` comparator. B19 proves a *different* RNG-derived candidate field, `+0xA14`, is directly added when the candidate's mode-dependent base score exceeds signed sentinel `0x80000065`. Thus RNG can influence comparator ordering under those conditions; it is incorrect to conclude the sort is RNG-independent. Whether changed scores change actual selected enemy, result/tick or visible gameplay remains VERIFY. Prior B16 comparator `+0xA14` mention and B15 producer `record+0x28` are not recounted as new findings.
- Independent original PE proof: B19 has 4/4 bounded end-exclusive SHA windows and 4/4 direct E8 targets matched, full original PE hash matched. This extends the B15–18 receipt (24/24 windows with the B16 inclusive-end correction) to **B15–19 24/24 bounded windows**, with **18/18 matched examined direct E8 sites**. Original gameplay Golden PASS 0, strict MATCH 0, B READY 0. Remaining critical gaps are the actual `Unit+0x18654` writer, priority sentinel edge behavior, per-node RNG draw order and final target consumer.

## T013 candidate-list lifecycle: script registration/removal and head consumers (B 20H–21H)

### B20: list count writer and unlink, not a proven attack command
- Source: B/T013 ID `B-20261031-20H-T013-UNIT18654-LIST-WRITER-REMOVE-01`, `data/T013_UNIT18654_LIST_WRITER_ERASE_NATIVE_20261031_20H.md`, file SHA256 `EVID-0194`. The original PE SHA at this REF's top matched independently; native windows for `0x574D70` (187B) and `0x574E30` (186B) matched **2/2**.
- The World script dispatcher `0x4A7A90` directly calls `0x574D70` at `0x4AB946` and `0x574E30` at `0x4ABF81`, original direct E8 **2/2 matched**. `0x574D70` increments `Unit+0x18654` and connects a list node; `0x574E30` unlinks a matching element and decrements `Unit+0x18654` at `0x574EAC`. The existing `0x56F880` initializes the related count/head; the previously curated `0x579EB0` consumes the list.
- **ASM-versus-V9 precision**: the insert gate at `0x574DDD..0x574DE0` is unsigned `(0x3FFFFFFE-count) >= 1`, not merely a universal equality check. Under the ordinary valid-list invariant it blocks a full list; for an already-invalid count above the cap, unsigned wrap may pass. No proof of reachable corruption, guaranteed overflow safety, a concrete DAT command or a game-specific Unit cap.
- Independent E/T020 source crosscheck `E-AUDIT-20261031-20H-T020-T013-SCRIPT-LIST-COUNTER-GATE-01` models 704 synthetic operation sequences; **704/704 are conditional synthetic**, not original-game or new B READY. The 19H candidate+0xA14 RNG discovery and B15–18 merge/readers are antecedents, not new discoveries.

### B21: first candidate head to sentinel/coordinate branch, NOT a final target
- Source: B/T013 ID `B-20261031-21H-T013-FIRST-NODE-SENTINEL-TO-COORD-01`, `data/T013_FIRST_HEAD_SENTINEL_COORD_BRANCH_NATIVE_20261031_21H.md`, file SHA256 `EVID-0191`. Independently matched original-PE windows `0x57DD10` 461B and `0x577600` 1043B (**2/2**).
- In `0x57DD10`, `Unit+0x18654 == 0` returns locally. With a nonempty list, the head node's candidate is inspected. Candidate `+0x40==1` **or** byte `+0x26D!=0` enters a branch writing sentinel `0x80000008` to both `Unit+0x186CC` and `Unit+0x186C8`. Another branch after `0x57DE95 -> 0x4C1860` with true AL writes the current ESI/EBP pair to `+0x186C8/+0x186CC`, invokes `0x576660`, and tail-jumps `0x543DE0` at `0x57DED8`. ESI/EBP source meaning, reachable branch combinations and final target remain VERIFY.
- The adjacent `0x577600` reader has count-zero and nonzero local paths, including `0x5779CD -> 0x576450` and conditional `Unit+0x18638/+0x1863C` updates. B20 already identified it as a count reader; B21's new delta is the deeper branch-and-write structure. The older `Unit+0x186D4` sentinel must not be confused with `Unit+0x186C8/+0x186CC` just because both may contain `0x80000008`.
- Independently checked E8: `0x545C6E/0x57B339 -> 0x57DD10`, `0x57DE95 -> 0x4C1860`, `0x57DECB -> 0x576660`, `0x5779CD -> 0x576450`, and native **E9 JMP** `0x57DED8 -> 0x543DE0`; never count the E9 as CALL. Independent E/T020 `E-AUDIT-20261031-21H-T020-T013-HEAD-SENTINEL-COORD-GATE-01` has **192/192 synthetic branch fixtures**, not game Golden.
- **Status and next**: local x86 source bytes and specified control branches are STATIC; names for the two values, downstream state lifetime, script command discrimination, list alias/indirect writers and actual target selection are INFERRED/VERIFY. Original-game Golden PASS **0**, strict MATCH **0**, DYNAMIC **0**, B READY **0**. Check `0x4AB946/0x4ABF81` command discriminator, `0x577600/0x57DD10` downstream consumers and legal same-run unmodified-original gameplay; keep HOLD21, prior refusals and forbidden VA outside analysis.


## Historical B/T011-T024 distance-list evidence (13H–15H, curated 2026-11-02)

- **B13 CURATED_STATIC** `B-OFFLINE-20261101-13H-T011-T024-DISTANCE-SORT-MODE-GATE-01`; PC source `data/T011_T024_NONMODE3_DISTANCE_ORDER_AND_MODE3_MEMBER_GRID_NATIVE_20261101_13H.md`, SHA256 `EVID-0200`. In the **bounded original PE**, `0x5296A8` and `0x529868` each call `0x529DC0`, followed separately by `0x529750` / `0x529921` calls to `0x569730`. They operate on two list paths, not one proven concatenated list. `0x529E02` compares count to 2; `0x529E3D` pushes 26 and then element length 12; merge sites `0x529EAE/0x529F04/0x529F74` call `0x52AD00`. Its `0x52AD35` calls comparator `0x526030`, and `0x52AD3A/3C` branches on the returned AL. Actual group/coordinate semantics and global stability remain VERIFY.
- The B13 native mode3 path at `0x52920F` tests `Unit+0x1867C`, then `0x529328..0x529352` computes an element count and calls square-root and numeric-conversion helpers. The count after vector expansion belongs to **Unit entries**, not B12's earlier **group vector**; an exact final formation or observed target is VERIFY. B11 group+0x34 buckets and B12 vector concatenation are **antecedents**, not B13 discoveries.
- **B14 CURATED_STATIC for x86 instructions only**, `B-OFFLINE-20261101-14H-T011-T024-DISTANCE-COMPARE-BOUNDARY-01`; PC source `data/T011_T024_DISTANCE_COMPARATOR_BOUNDARY_CROSS_GATES_OFFLINE_20261101_14H.md`, SHA256 `EVID-0295`. At `0x52607D/7F/81`, subtraction, arithmetic right shift and addition operate as signed 32-bit midpoint arithmetic. At `0x52608E/91/94`, two signed 32-bit multiplications and addition can overflow; `0x526117` FCOMP, `0x52611D` TEST AH,0x41, `0x526120` JNZ and `0x526122/134` return 1/0. On normal ordered comparisons, the result is one-sided strict ordering, not a universally stable sort guarantee. `0x569392/39B/40B/414` show a different local Unit filter (`+0x1867C==0` **and** `+0x1867E==0`) from the distance comparator's `+0x1867C` check; do not unify the predicates.
- **B14 INFERRED/SYNTHETIC, not gameplay proof:** 32-bit model gives midpoint(10,7)=8 and squared distance component 46341² wrapping to -2147479015. Actual extreme coordinate reachability, FP status/rounding, negative-square-root path and resulting node order remain VERIFY. **B15** `B-OFFLINE-20261101-15H-T011-T024-NAN-COMPARATOR-TRANSITIVITY-01` PC source `data/T011_T024_DISTANCE_NAN_COMPARATOR_NONTRANSITIVE_OFFLINE_20261101_15H.md`, SHA256 `EVID-0297`: a *synthetic-only* NaN comparator counterexample based on the B14 x87 branch. This is **VERIFY/NOT_NEWLY_CURATED**, not an independent native feature or established game NaN/bug. Existing B13（原資料は非公開）, B14（原資料は非公開） and B15（原資料は非公開） owner texts remain the searchable intake bodies; no duplicate publication.
- Curation evidence: independent PC source SHA 3/3 and original PE SHA matched, targeted x86 CALL, branch, compare, 26-bucket and Unit filters independently decoded. The original PE was **not executed**; V9/ZIP full reanalysis was not performed; source owner PR history was not changed. No original-game Golden PASS, strict MATCH, DYNAMIC or formal READY was established. Later original observation must distinguish distinct source points, mode3 Unit list, overflow/FP edges, final `0x569730` effect and selected attack target.


## B/T024: distance-8 angle sentinel writer and two-axis reader (00H/01H; independently curated 2026-11-02)
- **Distinct source IDs:** `B-20261102-01H-T024-5421D0-8DIST-SENTINEL-WRITER-01` (writer) and `B-20261102-00H-T024-542280-NATIVE-ATAN2-SENTINEL-ERRATUM-01` (reader/correction). Owner B/T024, final T013 target still VERIFY. These are two bounded native functions, not evidence of two gameplay actions or original Golden. Curated source bodies: writer intake（原資料は非公開）, reader intake（原資料は非公開）.
- **Original provenance:** ver0.67 PE SHA256 `EVID-0283` was rehashed read-only. PC owner reports `data/T024_5421D0_DISTANCE8_SENTINEL_WRITER_NATIVE_20261102_01H.md` SHA256 `EVID-0202`, and `data/T024_542280_NATIVE_ATAN2_SENTINEL_ERRATUM_20261102_00H.md` SHA256 `EVID-0156`. Local read-only Capstone/pefile verifiers reproduced original-function SHA256 `EVID-0089` for 161 bytes at `0x5421D0` and `EVID-0276` for 61 bytes at `0x542280`. This is a native byte check, not game execution.
- **Writer STATIC:** `0x5421D0` stores two signed coordinate pairs at object `+0x34/+0x38/+0x3C/+0x40`; computes signed integer squared deltas and calls `0x5E3B70` at `0x5421FC` for sqrt. Native `0x542201` loads double `8.0` from `0x62A198`, tests x87 status via `0x542209..0x54220E` and, on its writer branch, `0x542210..0x542216` stores double `10000.0` from `0x63B0B8` into object `+0x50`. For ordinary finite non-overflowing distances the writer branch corresponds to distance >8.0; <=8.0 does not update +0x50 **at this site**. Integer overflow, unmasked FP exceptions and prior +0x50 lifetime are VERIFY.
- **Additional writer bounds:** an input-dependent route scales by double `1.25` at `0x542221` and can update object `+0x48`; `0x54224A/4D` increments/compares counter `+0x30` against 32, and first-init `+0x2C` controls `0x542268 -> 0x4C3D30`. The meaning of input mode, clamp and ABI remains VERIFY. Indexed direct caller `0x527344 -> 0x5421D0` does not prove indirect-call exhaustiveness.
- **Reader STATIC:** `0x542280` compares object `+0x50` with **exact** double `10000.0` by `FUCOMPP/FNSTSW/TEST AH,0x44/JNP`. For ordinary ordered unequal values it returns existing +0x50. For equality it loads *both* signed coordinate deltas `(+0x3C - +0x34)` and `(+0x40 - +0x38)` with `FILD`, calls `0x5E743A` (previously identified CRT atan2 dispatch) at `0x5422B0`, then adds double `3.1415927410125732` from `0x62A190`. NaN return/exception behavior, x87/stack ABI and actual facing-angle semantics remain VERIFY.
- **Correction and dedup:** this **supersedes only** the single-coordinate pseudocode inference in `B-20261101-23H-T024-542280-OPTIONAL-DOUBLE-FALLBACK-01`; it does **not** count the previously known `B-20261026-20H-T028-ATAN2-TRUNC-DISPATCH-01` CRT atan2 helper as a new discovery. The later 01H writer is independently distinct from the 00H reader, but does not demonstrate initialization of +0x50 on all routes.
- **Source trace:** B owner PR #15（非公開の旧出典） head `[非公開Gitオブジェクト参照]` (reader), PR #18（非公開の旧出典） head `[非公開Gitオブジェクト参照]` (writer), with canonical in-develop intake links above. Native checks are limited STATIC; game-semantic interpretation is INFERRED/VERIFY. Original game Golden PASS **0**, strict MATCH **0**, DYNAMIC **0**, new READY **0**.
- **Next cursor:** confirm independent +0x50 initialization/consumers and actual owner/Unit targeting through `0x5271A0` and `0x542280 -> 0x528DB0/0x569730`; legal unmodified-game <8/=8/>8 observations and same-state comparison still NOT RUN. No denied VA, forbidden XREF or previously refused operation was revisited.

## B/T013 historical troop-sort comparator and mode handoff (2026-10-23; independently curated 2026-11-02)

**Stage:** Three existing B owner research IDs were `PUBLISHED_INTAKE` in B owner PR #18（非公開の旧出典）, source head `[非公開Gitオブジェクト参照]`. The three safe source abstracts（原資料は非公開）, setter abstract（原資料は非公開）, and later producer abstract（原資料は非公開） have been taken over without changing the B owner PR. These are three previously researched IDs, not three newly discovered behaviors.

- `B-20261023-20H-T013-TROOP-SORT-1BC-NATIVE-01` (T013, original `data/T013_TROOP_SORT_1BC_COMPARATOR_NATIVE_20261023_20H.md`, actual PC SHA256 `EVID-0291`): independently decoded the complete **26-byte** original-native callback at `0x567EC0..0x567EDA` (end exclusive), SHA256 `EVID-0154`. The callback reads first-argument `+0x1BC` to ECX, compares it with second-argument `+0x1BC`, and `SETL AL` after `XOR EAX,EAX`; it returns **1 iff signed32(first field) < signed32(second field)** and **0 for equality**. Original `0x5697DA` and `0x569929` push the callback address `0x567EC0`, and the nearby `0x5697E5` and `0x569934` directly E8-call `0x47BB50`. This proves the bounded comparator/callback wiring, **not** a named gameplay priority, a stable full sort or a guaranteed live Unit type.
- `B-20261023-22H-T013-TROOP-FORM-MODE-SETTER-01` (T013, original `data/T013_TROOP_FORM_MODE_SETTER_FIRST_LIVE_V3_20261023_22H.md`, actual PC SHA256 `EVID-0074`): independent original-native **113-byte** window at `0x569530`, SHA256 `EVID-0280`. `0x569531` stores incoming EAX to `[EDI+0x30]`; `0x569534/537` read member-vector begin/end `+0x0C/+0x10`, and the empty-member branch `0x569547 JE 0x569582` returns without local dispatch. For a nonempty vector, its bounded loop tests byte `[member+0x1867C]` and the first locally qualifying zero-valued candidate uses `+0x214/+0x218`, owner `+0x28`, then direct `0x56957D E8 -> 0x569730`; it returns after that one call. Independently checked E8 callers `0x4B5A00`, `0x4F9837`, `0x4FA043` all target `0x569530`. Current V9 read-only inspect also finds function `FUN_00569530`, 3 direct callers, 2 outgoing E8 sites and composite SHA256 `EVID-0209`. This does **not** establish actual roster movement, complete ABI or that one call processes all members.
- `B-20261023-2317-T013-TROOP-MODE-SOURCE-CASE8-01` (T013, later source-producer crosswalk, original `data/T013_TROOP_MODE_SOURCE_CASE8_NATIVE_20261023_2317.md`, actual PC SHA256 `EVID-0071`): independently checked original-native `0x4B5957` **221-byte** window, SHA256 `EVID-0119`. On this particular upstream route `0x4B5976 E8 -> 0x49CCA0`, EAX is saved at `[EBP-0x80]`; `0x4B597E CMP EAX,2` followed by `0x4B5981 JG 0x4B5A44` excludes **signed >2**, not negative values. The bounded loop checks `[candidate+0x1D0]` for null and a local pointer/identity comparison before loading that saved EAX at `0x4B59FD` and E8-calling `0x569530` at `0x4B5A00`. This narrows the earlier setter's input provenance; it does **not** prove that only mode values 0/1/2 occur at runtime or that all callers share this gate.

**Original source target:** verified unchanged ver0.67 PE SHA256 `EVID-0283`; report SHA **3/3** matched PC bytes. `CURATED_STATIC` applies only to the independently decoded original x86 fields, branch instructions, direct-call edges and local return. Prior B/T013 18H dispatcher, 19:15 scratch and 21H compaction remain prior distinct evidence/links; the 23:17 source is a later crosswalk to the 22H setter, not another discovery of `0x569531`. No `structs.tsv` field names are created because real Unit/Troop field semantics and C++ ABI are not established. Callback sort stability (especially the 32/33 candidate changeover), multiple callers, candidate identity, mode provenance on other routes, final AI movement and link to G4 external settlement remain `VERIFY`. Original gameplay Golden PASS **0**, strict MATCH **0**, new READY **0**. Search starting at `symbols.tsv` `0x567EC0`/`0x569530`, then this REF and the three canonical research IDs.


## T028 grid-cell removal and bounded route-cache behavior (2026-11-03)

Status: CURATED_STATIC for permitted bounded ver0.67 original x86 only; no original-game Golden, no new READY, no G4 external-result settlement. Two PREEXISTING B owner research IDs remain PUBLISHED_INTAKE in private B Draft PR #18, pinned head [非公開Gitオブジェクト参照]. PC original report SHA256 matched 2/2; isolated original PE SHA256 EVID-0283 matched. Six native function windows matched owner SHA256 6/6; fifteen selected native E8 caller destinations matched 15/15. These limited byte/branch facts are not proof that the route runs or that all side effects are known.

- B-20261026-09H-T028-SPATIAL-GRID-DUAL-ERASE-01: pinned owner source（非公開の旧出典）; original data/T028_SPATIAL_GRID_DUAL_ERASE_AND_MOVE_NATIVE_20261026_09H.md SHA256 EVID-0210. Native 0x4E4F60 (222 bytes; SHA256 EVID-0128) branches on [EDI+0x3C] at 0x4E4F65. Scalar-cell mode checks [cell]==ESI at 0x4E4FB2 then clears only on equality at 0x4E4FBE. Vector mode compares stored pointers at 0x4E5007..0x4E501D; on a match E8 0x4E502E -> 0x5B6720 shifts later entries, then 0x4E5036 reduces the end pointer by four bytes. The death-related native path contains distinct direct calls 0x55B04A -> 0x49D9F0 (prior tree removal) and 0x55B055 -> 0x4E4F60 (grid removal). Movement has 0x4E4C82 -> 0x4E4F60, then 0x4E4C95 -> 0x4E4EA0. Do not infer full death cleanup, pointer lifetime, collision correctness, or external G4 result application.
- B-20261027-01H-T028-ROUTE-CACHE-BOUNDED-PROMOTION-01: pinned owner source（非公開の旧出典）; original data/T028_ROUTE_CACHE_THRESHOLD_PROMOTION_NATIVE_20261027_01H.md SHA256 EVID-0093. Native 0x4EC411 compares cache count [EBP+0xB0] against 0x1F40 (8000), and 0x4EC41B JBE skips relinking at or below 8000. Above that threshold, if head key differs, calls 0x4EC434 -> 0x4EC680 and 0x4EC43D -> 0x4EC640 remove/reappend a key. At 0x4EC4D1 comparison against 0x2000 (8192), 0x4EC4DB JB bypasses post-insert eviction while count <8192. Universal LRU-on-every-hit is incorrect. Native 0x4EC1E0 935-byte and 0x4EC720 189-byte original windows SHA matched prior owner receipts; hash/key identity, abnormal memory state, actual pathfinding quality and gameplay are VERIFY.

Dedup/errata: B-20261026-0816-T028-SIMPLESTATIC-SPATIAL-TREE-ERASE-01 already covers the separate tree removal; B-20261027-0013-T028-ROUTE-LIST-RANGE-ABI-CORRECTION-01 remains the preceding list ABI correction. They are not recounted as new studies. Only exact native function descriptions enter symbols.tsv, not speculative structures. Search by ID and VA here and in research/intake/README.md. Original-game Golden PASS=0, strict MATCH=0, newly READY=0, G4 NOT PASSED.


## 保存済みTroop研究の関数入口を事典へ接続（2026-11-05）

未コミット変更の関数キーを手掛かりに、既に固定保存した一次報告から辞書へ採録した。これは保存済み静的研究の整理であり、今回の原作・native・実機検証ではない。関数名は参照用の説明名で、ABI・正式型・実動作を確定しない。

| 関数 | 保存済み根拠 | 採録範囲・未確認 |
|---|---|---|
| [TroopVirtualSlot4_PeriodicCandidateRoutine](reference/symbols/0056AB20.md) `0x56AB20` | T013_TROOP_RTTI_HALF_RATIO_GATE_V9_20261023_1708.md:7-11（原資料は非公開） | Troopのvtable+4に対応すると原報告が記録する候補処理。入口の条件を通ると局所カウンタを更新し、周期条件付きで0x569360を呼ぶ。実仮想CALL到達・士気や逃走との関係・ABIは未確認。 |
| [TroopFirstEligiblePartnerRatioGate](reference/symbols/00569360.md) `0x569360` | T013_TROOP_RTTI_HALF_RATIO_GATE_V9_20261023_1708.md:12-18（原資料は非公開） | 最初の適格Unitをアンカーとして他の適格候補の近接比率を判定すると原報告が解析。通常有限値のモデルではM/N>=0.5、比較相手なし等は1。FPU特殊値・ABI・実動作は未確認。 |
| [TroopPositionCandidateScratchProducer](reference/symbols/005699C0.md) `0x5699C0` | T013_TROOP_POSITION_SCRATCH_MODE_V3_20261023_1915.md:5-14（原資料は非公開） | 構成員候補を列挙し、局所mode別に配置候補pairを共有scratchへ積む処理候補。原報告は角度候補のowner+0x28保存と8byte単位のscratch再利用を記録。型・座標系・ABI・実出力は未確認。 |

各行のSHA・確度は採録表（原資料は非公開）へ固定した。局所記号owner/thisを正式な構造体型へ昇格させず、新しいフィールド・呼出関係・Golden/READYを機械的に増やしていない。


## 2026-12-15 第10次追加解析：戦力値・軍の撤退・個体逃走・DAT AI

対象は配布版 ver0.67 の原作PE32、V9索引、配布DAT。以下の STATIC は機械語・分岐先・定数の照合、FILE は配布物の読み取り、MODEL は式と状態遷移の合成検査を意味する。原作を起動した観察ではない。既存の関連解説は [戦闘発言 §23・逃走 §32](REF_SIMPLE_BATTLE_ENGINE.md) を参照。戦略地図の撤退先探索、戦場AI、個体の逃走、台詞、スクリプトによる移動を別の層として扱う。

### A. 1ユニットの戦力値（STATIC）

0x587CC0 の引数byteが0なら 0x587CDF で UnitDef+0x1C4 のキャッシュ値を返す。非0なら再計算し 0x587F7F で同フィールドへ書く。生存中の現在HPそのものを毎回読む関数ではなく、UnitDefの数値を入力とする。

trunc は0方向の整数化。下記は通常の有限値・非オーバーフロー条件での数学的記述。原作x87の演算順、整数幅、変換時の丸め境界まで同一と主張しない。

    S = trunc((attack+defense+magic+magdef+dext)*fv_attack_per/100)
      + trunc((hprec+mprec)*fv_hprec_per/100)
      + trunc(move*fv_move_per/100)
      + trunc(speed*fv_speed_per/100)
      + trunc(mp*fv_mp_per/100)
      + trunc(hp*fv_hp_per/100)

    E = sum((resistance-5)*fv_consti_mul)
      + max(element_max-unit_summon_min,0)*fv_summon_mul

    V = max(0,trunc(0.5 + (0.1*(S+E)+sum(skill.value)+unit.value)
                           *(1+level*fv_level_per/100)))

根拠:
- UnitDefのhp/+0x178、mp/+0x17C、攻撃系5能力/+0x180～0x190、speed/+0x194、回復2能力/+0x198・0x19C、move/+0x1A0、level/+0x168。6グループは個別に整数化（0x587D25/46/59/6C/7F/92 → 0x5D1B80）。一括丸めではない。
- 技一覧の+0xEC～0xF0、1件0x1Cバイト。0x587DF8→0x4647D0 で各記録の value を取得して加算。このループに重複排除はない。耐性mapは+0x130、node+0x28を5からの差として積算（0x587E60～69）。
- element_max は0x587EC7→0x585AD0、unit_summon_min は0x587EF5でcontextを参照、unit.value は0x587F15→0x585AD0。最終式は0x587F40～7F。レベルによる乗算は基礎点、耐性・召喚寄与、技と個体の value を加えた後。
- これは与ダメージ・命中率の式ではない。キャッシュ更新の全経路、戦闘中の能力変化との関係は別途検証する。

**70位 `value` のEX移植戦闘での対照。** EXのWindows隔離テストで、原作由来の型に書き出された戦力を通常Mainから読み込み、2軍の平地戦闘をheadlessで実行した。対象型のHP520000・技能・初期配置・seedを固定し、退却閾値を2、再評価周期を試験上12更新に固定した。敵戦力27000に対し、配備型15757は240更新まで撤退せず、技能valueだけを除いた再計算値12382では更新12に全軍撤退の通知、更新60に隊長が生存帰還（HP不変）。後者で敵24764（比2）は撤退せず、24765（比2.00008）は同じ順に撤退した（4/4）。この結果はEXが技能のvalueを直接引くことではなく、型の戦力に反映された差を戦闘で消費することを示す。敵戦力と閾値は合成条件。原作の同一通常シナリオ、65隊の無改変EX戦闘、戦闘中の戦力再計算は未確認。

**配備係数と退却先の追加対照。** EX移植舞台の係数（kosen 50、20/5/200、再評価400原作フレーム、25fps）を使い、同じ2軍の隔離試験を実施。戦力12382に対して敵26496は1650更新まで退却なし、26497は更新480で退却通知・526で生存帰還（HP不変）。同じ敵26497で通常のテスト戦闘設定を通し、退却先の無指定は両陣営可となり同じ時刻で退却、対象陣営だけ退却先なしでは反対陣営の許可を維持しても退却しなかった。実配備舞台は全軍退却を有効にするが、陣営別設定はテスト戦闘の編成が補う。戦略上の自領への退却先、原作の同じ実戦は別。

| 設定 | ハードコード既定値 | 配布DAT直接記述 |
|---|---:|---:|
| fv_hp_per | 10 | 10 |
| fv_mp_per | 100 | 10 |
| fv_attack_per | 100 | 100 |
| fv_speed_per | 200 | 200 |
| fv_move_per | 200 | 50 |
| fv_hprec_per | 200 | 400 |
| fv_level_per | 10 | 1 |
| fv_consti_mul | 10 | 10 |
| fv_summon_mul | 20 | 25 |
| unit_summon_min | 1 | 0 |

既定値と配布値を混ぜない。架空の入力 hp1000, mp100, attack100, defense80, magic60, magdef50, dext40, speed60, move100, hprec10, mprec5、耐性[5,7,3]、element_max=2、技value=[20,10]、unit.value=5 での MODEL: 配布係数では S=670、E=50、レベル乗算前107。Lv1/10/30/100 の V は108/118/139/214。既定係数では S=880、E=20、レベル乗算前125、V=138/250/500/1375。

### B. 軍の戦力集計と全軍撤退（STATIC）

0x515000 は manager+0x48～0x4C のUnitポインタ列について、Unit+0x1867C=0 の記録の UnitDef+0x1C4 を合計（0x515030～4B）。0x515060 は同条件の総計を manager+0x88 に、さらに Unit+0x1D0 が非nullの部分集合の合計を+0x8Cに入れる。両ループに現在HP割合・逃走フラグの直接チェックはない。したがってこの場で逃走中を一律除く、あるいは負傷者を残HPに比例して減点する式ではない。部隊所属の部分集合と総数を区別すること。

全軍撤退用閾値は0x447810内で manager+0xD0 に設定される。btl_retreat_coe の配布値は20,5,200（既定も同じ）。0x447DA4でリスト取得、先頭3項目まで0.01倍。0x447DF5でkosenを取得。r は0～32767の整数乱数。

    B = kosen * coe[1] / 100
    W = B * coe[0] / 100
    T = max(coe[2]/100, B-W+2*W*r/32768)

0x447DFE～447E56の計算を通常有限値で表した式。毎回の発言や毎フレームにTを再抽選する実装ではなく、この初期化経路で値を保持する。managerのPower+0x10がnull又は局所許可条件不成立の経路では0x447E82/88がT=1000000を設定する。許可条件には0x447BCD～447C69の退却先探索（該当分岐における0x583CF0→0x597BA0→0x5AC1A0）、Unit+0x1ADの検査がある。全経路の退却可否をこの条件だけで断定しない。

| kosen | 配布係数でのTの範囲（MODEL） |
|---:|---:|
| 0 / 15 | 2.0 |
| 50 | 2.0～2.9999694824 |
| 70 | 2.8～4.1999572754 |
| 80 | 3.2～4.7999511719 |
| 90 | 3.6～5.3999450684 |
| 100 | 4.0～5.9999389648 |

実際の比較は「敵の部隊所属部分集合の戦力／自軍の総戦力 > T」。0x44AE70（AI mode0）、0x44B240（1）、0x44BBB0（2）、0x44CD70（3）の撤退分岐から0x44CF80へのE8はそれぞれ0x44AEBF/44B700/44C705/44CF3E。自軍総戦力が0なら分母を1に置くのであり、比率そのものを1にするのではない。通常の方針分岐で用いる全体同士の戦力比とも区別する。mode0には部分集合同士の比もある。

0x591570→0x5916E0は勢力の盟主相当のUnitDefを解決する。非null・+0x77と+0x10が非0の場合、0x585580のunit側シナリオ修飾／通常キーから数値を得る（未指定50、0～100に制限）。この経路でkosen未指定の場合にpower値を再検索するとはしない。他の経路は0x591500→0x5914D0のpower側プロパティ（未指定50）であり、同じ局所クランプを確認したわけではない。配布590DATのkosen直接代入84件の内訳はunit71、power13（100: unit46/power8、80: unit20、90: unit2、50: unit2、15: unit1、0: power4、70: power1）。

0x44CF80はmanager+0xA5=0なら+0x20=4とし、さらに+0x18=0なら0x49D1B0を呼ぶ。+0xA5非0でモード書込を省く分岐でも、ユニット列が非空なら部隊走査へ進む。部隊先頭の+0x8C非0又は+0x1F8=0という条件と、各Unit+0x1867C=0、+0x1D0非null、+0x18615=0又は参照先+0x1Fと+0x40が非0という条件を満たすと、vtable+0x68(1)（0x44D002～3A）を呼ぶ。全ユニットを即座に消す処理ではなく、個体の逃走開始処理への指示である。ここではno_escapeの直接検査をしていない。上流の閾値初期化条件と混同しない。

### C. 個体の逃走閾値・開始・復帰（STATIC）

0x585430による数値brave取得はunitのシナリオ修飾／通常キー、見つからない場合にrace通常キー（UnitDef+0x38）、未指定50、最終0～100クランプ（0x585558～6C）。このヘルパーに直接のclassフォールバックはない。配布DATではbraveの直接代入362件（unit342/class4/race16）、うちunitに on*整数 という複合形2件がある。複合形の値を単純整数へ置換した実測は行っていない。0x5732FA～32Cの別の文字列検査は+0x18604を設定するため、意味を数値braveと混ぜない。

逃走開始HP割合 H は Unit+0x18608 に保存される。0x573349～57345Bの通常有限値の処理:

1. H=0で初期化し、Unit+0x1D0非nullかつUnitDef+0x74=0のときだけ次へ進む。
2. H=(100-brave)/100。ただしUnitDef+0x77/+0x75が共に0、かつUnit+0x18610=0ならHを0に戻す。
3. Unit+0x1D8の参照先+0x10が非0なら、context trust_morale（既定100）と0x5916E0で解決したUnitDef+0xC4から、Hに (100-参照先+0xC4)*trust_morale/10000 を加える。+0xC4はtrust（第11次Gで既存セーブ資料とaddTrustの書込みを再照合）。全更新経路・戦闘中のH再計算は未確定。
4. Unit+0x18610非0ならH=max(2*H,0.5)。最後にH=min(H,0.9)。ここで下限0へのクランプは確認されていない。

+0x18610は0x57284A～5Cの Unit+0x1D8 と [Unit+0x1D4]+0x14 の不一致フラグ。所属不一致系の判定と見られるが、政治上の帰属を無条件に命名しない。通常国内の非人材相当の個体と人材相当の個体に同一brave式を一律適用すると異なる。

0x57DBB0: Unit+0x1ADが非0なら全処理を省略する。これは0x572409→0x585AD0(no_escape)、厳密なon比較から0x57245Eで作る。H>0、未逃走、現在HP/最大HP < H ならvtable+0x68(0)、戻り値1。逃走解除はno_escape=0、+0x18610=0、+0x1867F=0、managerのvtable+0x18の値が4以外、逃走中、かつ HP比 > 1.2*H のすべてを要する。開始・解除とも不等号は厳密。0x545B47/57AFC9から呼ばれる。

| 補正がなくbrave基本式が有効なとき | 自発逃走開始 | 解除（他の条件も満たす場合） |
|---:|---:|---:|
| brave100 | なし | — |
| 99 | HP<1% | HP>1.2% |
| 95 | HP<5% | HP>6% |
| 90 | HP<10% | HP>12% |
| 85 | HP<15% | HP>18% |
| 70 | HP<30% | HP>36% |
| 50 | HP<50% | HP>60% |
| 0 | HP<90% | HP>108%（通常のHP上限では成立しない） |

no_escape直接記述はon135件、@25件（FILE、継承後人数ではない）。+0x18610非0なら補正前H=0でもHは少なくとも0.5になる。普通の非人材相当で同フラグ0、追加補正も0なら、brave50でも開始閾値0の例がある。

0x578110はすでに逃走中なら先に戻る。新規開始時は+0x1867E=1、+0x1867F=引数（0x578193/9A）、移動状態を初期化し、速度をtrunc(0.5 + Unit+0x1B0の基本速度 * unit_retreat_speed/100) とする。配布DATはunit_retreat_speed=300（既定200）。retreat文字列が非空なら台詞を発生させ、対象情報を消去し0x57D8B0で退却経路を求める。0x578300ではmanager modeが4以外で逃走中なら速度と逃走状態を戻す。逃走中の攻撃スキップは既存§32.4。vtableの6スロット実値も照合: 0x63A8C4/63A94C/63AA4C→578110、各+4→578300。

0x57D8B0はC0/D0非負を検査し、特定戦場状態では別オブジェクト+0x114/+0x118の座標を使う。通常経路には戦場+0x1EEC60/64/68/6Cの矩形中心、時間<101、距離・経路リンクの条件がある。経路補助関数の結果によってvtable+0x5Cも呼ぶ。一律直線移動、目標に着いたら必ず戦略地図に帰還、という結論はまだ出さない。

### D. 配布物のAIファイルとネイティブAIの境界（FILE/STATIC）

590件の a_default/script の内、ファイル名にAi戦闘制御を持つ4件。さらに a_default 直下に軍楽隊入り版が1件ある。後者はこの590件の集計外であり、実際の有効ロード範囲を実行時に確認したものではない。字句集計ではCP932、コメント除去、名前・波括弧を持つ宣言ヘッダを識別し、命令形を数えた。命令の実行回数ではない。

| ファイル（Ai戦闘制御_ 接頭辞略） | 直接宣言 | 主な確認 |
|---|---|---|
| 入れ替え必殺技.dat | skill158（親あり157） | gun_delay158が全てID*整数の形、check71 |
| 軍楽隊なし版.dat | story2/event3/skill12 | battleEvent2、smoveTroop207、addSkill617、eraseSkill617、removeSkill111、isDead136 |
| 追加部分.dat | event609/unit301 | addUnit605、routine603、301件ずつのchangeClass/changeRace/setLevel/roamUnit系命令形 |
| 速度・待機スキル.dat | skill18（親あり16） | gun_delay6（ID*整数）、slow_per14、slow_time5、special7 |
| 軍楽隊入り版.dat（script外） | story2/event3/class4/unit23/skill65 | battleEvent2、smoveTroop261、addSkill143、eraseSkill137、removeSkill151、isDead194 |

なし版は戦闘開始storyから2件のbattleEventを登録する。開始側addSkill207とeraseSkill207、周期イベント側408/408、時間切迫側2/2、各区分では引数タプルの多重集合が一致する。これを「直ちに全効果が相殺される」と解釈しない。ネイティブの技一覧、発動済み効果、予約の関係を調べる必要がある。getTime>=30の比較15件、<1333が103件、>=1333が1件。周期345/285はVMの10刻みへの切上げを通すと350/290。getLimit>=500という周期処理側の条件、getLimit<500かつcpu_red==1で速度変更用処理を呼ぶ条件がある（7種類の減速技をremoveSkill）。配布物が時間切れ近くに移動制御を変えることを示す字句上の経路であり、全戦闘の逃走無効を意味しない。入り版では周期215（VMでは220）の記述1件。追加部分は仮ユニット・編成管理等のスクリプト層である。これらのデータ依存AIを0x44B240などの一般AIと置き換えない。

ネイティブ側登録: addSkill=0x23（0x4A7644～7662）、eraseSkill=0x24（0x4A769D～76BA）、removeSkill=0x25（0x4A76CB～76E8）、smoveTroop=0x6（0x4B43D4～43F2）。0x4B4710内の一経路では0x4B52EAで引数数4以上を検査、0x4B5352でUnit候補を列挙、+0x1D0非nullの部隊を0x44D070で重複検査し0x4B5408/5418→0x569880/5686A0へ進む。DAT側の2引数表記に対応する分岐は第11次Jで追加確認した。登録番号と局所分岐までの確認であって、全opcodeの実行意味を確定したわけではない。gun_delayはID*整数のクロス技参照を含むので、一律に整数の待ち時間として解析しない。

配布直接記述: btl_mode_coe=33、btl_chargemode=80（既定25）、btl_attackmode=100、btl_auto=-1、btl_limit=1300、btl_limit_c=1500、btl_prepare_min=30/max=40（既定50/100）、btl_raidback=75（既定50）、btl_healer=10、btl_intercept=50、btl_battlemode=100、unit_keep_form=on。trust_moraleは直接設定を検出せず、既定100と区別。戦場で使われる全上書き・有効値は未検証。

### E. 照合範囲と次の検証

- 原作PEのV9登録直接CALLを16対象関数で再読込、82/82一致。仮想スロット6/6。直接CALL列挙は間接経路の網羅を保証しない。
- T式はkosen0～100×全32768乱数の3,309,568件を有理数モデルと浮動小数点モデルで比較、最大絶対差約1.78e-15。これは乱数の分布仮定における計算比較であり、ゲームでの逃走確率を測定したものではない。
- 戦力式8640合成入力のうち丸め境界近傍106を別扱い、残り8534でモデル一致。個体閾値の組合せ19392件、開始・解除状態294112件の合成検査を実施。原作x87の全ビット一致と実機の正当性は未証明。
- 未確定: UnitDef+0xC4の正確な意味と更新、brave複合形、AIモード4/5の全遷移、撤退先と最終除去、技追加/消去/解除命令の副作用と2引数移動命令展開、AIファイルの全実行条件。EXへの反映は別課題とし、既存の独自フォーマット・作者指定値を上書きしない。

## 2026-12-15 第11次追加解析：離脱判定・信頼補正・強制自動・スクリプトの技切替

対象は第10次と同じ配布版 ver0.67 PE32・V9索引・配布DAT。STATIC／FILE／MODEL の区別を維持する。原作実行、改造実行、実機の発生頻度測定はしていない。第10次の未確定事項のうち以下の局所経路を再確認した。既存研究の再確認と新しい接続を分け、未確認の全体仕様を確定扱いしない。

### F. 個体逃走から戦場離脱まで（STATIC）

0x57D8B0 は逃走動作だけの関数ではないが、逃走中（Unit+0x1867E 非0）に限る局所経路がある。0x57D8B9/C2、0x57D8C8/CF で C0/D0 の負値を先に除外する。現在位置として Unit+0x220/224 を保存する（0x57D8DC～EC）。W+0x1EED18 非0 かつ外側 G+0x1EF770 非null なら、その参照先+0x114/118 へ 0x5767B0 を呼ぶ特殊経路を通り、下記の矩形離脱判定を飛ばす。

通常の逃走側では 0x57D94C～974 で縮小余白 M を選ぶ。

| 状態 | M | 近傍の候補探索 |
|---|---:|---|
| Unit+0x8C 非0 | 600 | 0x4E53B0 を呼ばず、候補なし扱い |
| +0x8C=0、+0x18610 非0 | 400 | 0x57D982 → 0x4E53B0 |
| 両方0 | 200 | 同上 |

0x56FE90/95 で Unit+0x1E4=G+0x1EF570 と設定される。既存 [戦場構築の研究](REF_SIMPLE_BATTLE_ENGINE.md) で地図読み込みに用いられるオブジェクトと同じアドレス。0x57D994→0x4C1860 はそこにある +0xB4/B8/BC/C0 の矩形を使う。0x4C1880→0x4C1690 は条件に応じて座標変換（D3DXVec3TransformCoord と整数化）を行い、その結果に対して 0x4C18EB の InflateRect(-M,-M)、0x4C1899→0x4E34E0 の PtInRect を行う。戻り値は PtInRect が1なら1、その他0。矩形と位置を同じ座標系で扱う必要がある。未確認の画面座標系やマス換算を仮定しない。

0x57D999～9AB は、縮小矩形の外（AL=0）かつ近傍探索結果がnullの場合に vtable+0x5C を呼び AL=1 で戻る。したがって「出撃地点の中心に着いたら離脱」とは異なる。通常の半開矩形モデルでは内側は left+M<=x<right-M、top+M<=y<bottom-M。右端・下端の等号、矩形の幅/高さが2M以下のケースを区別する。

0x4E53B0 は Unit+0x1D4 の参照先+0x0C が1または4かというグループ判定、候補+0x65、自己除外、近傍の距離等を使う。混乱系+C8負値では乱数によって判定グループを変える枝もある。通常グリッド側の距離は整数化したsqrtと hand_range（Unit+0x194）、双方の半径候補（+0x228）を比較する。別グリッド経路は8方向の候補を走査する。これを単純に全敵の最短距離へ置換しない。返す候補の全状態・グリッド管理・接触条件はさらに検証対象。

| vtable実値（基底） | +0x5C 離脱側 | +0x68 開始 | +0x6C 解除 |
|---|---|---|---|
| 0x63A4BC | 0x544770 | 0x544D10 | 0x544DB0 |
| 0x63A85C / 0x63A8E4 / 0x63A9E4 | 0x575D10 | 0x578110 | 0x578300 |

0x544778/0x575D21 の両関数は仮想+0x58による除去を先に呼び、+0x18680=1（0x54477A/0x575D43）を設定する。0x575D10 はさらに MissileFlash と t_retreat に関連する視覚処理を呼ぶ。対応する既知の除去実装（例0x5445E0/0x575A60）は+0x1867C=1、HP=0、UnitDef側+0x1B1=1、部隊カウンタの減算、グリッド除去等を持つ。通常死亡のイベント呼出し関数とは異なる入口であり、+0x1867Cだけで実際の戦死と判定しない。0x401D18～3B の部隊情報描画では除去状態の表示選択後に+0x18680を検査し、非0なら専用表示データ0x879870を使う。この別マーカーが保持される。戦略マップでの帰還・戦果の最終確定は未網羅。

**すでに逃走中への強制指示。** 0x578149～157 / 0x544D1A～29 は+0x1867E非0なら新規開始側に入らず戻る。したがって自発逃走中（+0x1867F=0）の兵を仮想+0x68(1)で再指示しても、この関数内では強制フラグを1へ昇格しない。軍mode4による解除禁止（0x57DC1B、0x578300、0x544DB0）とは独立。0x578300と0x544DB0の復帰側は+0x1867Eを0にするが、+0x1867Fの明示クリアはここにない。次の新規開始で引数を書き直す。

**経路の再設定。** 0x57D9B7以降では移動速度補正を初期化。引数0なら 0x5146B0（+0x186B4=0、+0x186C0/C8 が sentinel 0x80000008）を調べ、偽の場合は0x40ED80で0～7相当を抽選し0以外なら経路再設定を飛ばす。引数1はこの局所ゲートを飛ばす。絶対時計<=100、目標ポインタ+0x1E580がnullなら0x514D60を使い、戦場矩形中心を0x4F93A0へ渡す。以降の距離比較には500.0、未解決目標用2147483647.0、方向ベクトルの長さ1000.0を確認。4F93A0の四方向補正などは既存T013の記述と合わせて読む。常に中心への直線とはしない。

### G. 信頼trustと忠誠loyalを区別（STATIC／FILE）

第10次で士気計算の参照先+0xC4の意味を保留したが、既存 [セーブ形式](REF_SAVE_FORMAT.md) にUnitDef+0xC0=loyal、+0xC4=trustの対応がある。今回、スクリプト実行経路との接続を確認した。

0x4A6E40の登録から、addLoyal=opcode0x1C、addTrust=0x1E。0x4A7A90のジャンプ表0x4ACD58によりそれぞれ0x4AB1BB/0x4AB32Cへ進む。引数1で対象集合、引数2で増減値を解決し、0x467DE0でUnitDefが取得できた対象について次を行う。
- addLoyal: 0x4AB23A～257で+0xC0へ加算して0～100へ制限。
- addTrust: 0x4AB3AA～3C7で+0xC4へ加算して0～100へ制限。
- UnitDefの初期trust=100は0x5831DA。既存のセーブ項目と一致する。

0x5733E0→0x5916E0の参照先UnitDefの+0xC4を0x5733EAで読み、Hに (100-trust)*trust_morale/10000 を足す。信頼が低い対象の追加補正は大きい。ここで用いる信頼は現在の兵自身のUnitDef+0xC4とは限らない（0x5916E0はPower+0x24の文字列を定義IDとして解決する）。第10次Cの該当記述はこの範囲で訂正する。通常のユニット生成で閾値を算出する処理と、その後のaddTrustが即座に戦場内Hを再計算するかは別。後者の即時反映は未証明。

配布版590DATの字句走査でaddTrust4命令形（3ファイル、2引数・数値増減4件）、addLoyal0件を検出。文中の命令形の存在であり、全実行回数や更新経路の全数ではない。

### H. AI mode5（強制自動操作）と時刻条件（STATIC）

既存第10次でmode4を全軍撤退側として確認。今回mode5への入口0x526140を確認した。0x5656A0は0x492FA9/0x49B346から、絶対時計%10==0の枝で呼ばれる。制限時間設定0x67B938がsentinel 0x80000008（無制限）なら0x67B93Cを増加させて戻る（0x5656A0～B4）。有限側では残りが正なら1減算し0x564CD0を呼ぶ。その後、0x5656DBのbtl_auto取得（既定100）と残り0x67B93Cを0x5656E5で比較する。等値のときのみ0x5656F3→0x526140。<=比較ではない。

0x526140はmanager+0x18=0、Power非nullなどを検査し、Power+0x1D非0、または別のプレイヤー参加・人物状態に関するゲートを満たす場合に0x5261CDでmanager+0x20=5、通知生成へ進む。通知文字列には強制自動操作の意味がある。manager vtable+0x18 の3基底（0x638030/638B60/639B08）の実値0x5146E0は+0x20をそのまま返す。0x44A084～90（0x4498E0内）はmode>3なら通常0～3のジャンプ表を飛ばすため、4・5を通常の戦術計算関数へ機械的に割り当てない。すべてのAI処理が停止するという意味ではない。

迫真戦記の配布DATのbtl_auto=-1。残り時間が非負の有限通常カウントダウンでは等値に到達しない。無制限分岐でもこの比較を行わない。別ルートによるモード変更、セーブ復元や異常値、全解除経路は未確認。残り時間の表示を実秒と直結しない。

### I. addSkill / addSkill2 / eraseSkill / removeSkill の実体（STATIC）

0x4A6E40の登録でaddSkillとaddSkill2は同じopcode0x23、eraseSkill=0x24、removeSkill=0x25。0x4A7A90のジャンプ表0x4ACD58の実値を照合すると次の入口になる。いずれも元スクリプトの文字列／対象集合の解決を含む。定義名と戦闘個体のIDを同一視しない。

| 命令 | 入口 | 独立した局所作用 |
|---|---|---|
| addSkill / addSkill2 | 0x4AB6F4 | 定義一覧への挿入、戦闘個体が取得できれば実行時一覧への登録も行う |
| eraseSkill | 0x4AB9DF | 取得したUnitDefの文字列一覧から削除する。戦闘中の個体への0x574E30呼出しをこのcaseは持たない |
| removeSkill | 0x4ABE77 | W+0x1EEC3C=2を要求し、取得した戦闘個体へ0x574E30。定義一覧のeraseSkillとは別 |

addSkill側の詳細: W+0x1EEC3C=2では0x49E6B0→必要なら0x49E780の個体検索を試し、成功ならUnit+0x1C8を定義として使う。通常は0x467DE0で定義取得。0x4AB7F0～818で元命令名をaddSkill2と比較し、挿入方向のフラグを得る。addSkill2ならUnitDef+0x10Cと+0xEC（先頭挿入）、addSkillなら+0xFCと+0xEC（末尾挿入）を操作し、0x4AB8F1→0x58DA40を呼ぶ。0x58DA40の冒頭には重複文字列を整理する経路があるが、全リストの効果解決は別途検証。戦闘個体が取得できたとき0x4AB946→0x574D70。0x574D88/92はUnit+0x1865C側の集合操作を行い、フラグ0では+0x18640ベクタ末尾、+0x18650リスト末尾、フラグ1では両方の先頭へ技ポインタを挿入する。集合への登録とベクタ/リスト挿入は別処理なので、集合の存在だけで挿入抑制とはしない。

eraseSkill側: 0x4ABA50でUnitDefを取得。引数1個だけなら0x4ABA7A→0x41DE00で+0xECの一覧を空にする。名前指定があるときは0x4ABB3A～4ABB8B、0x4ABB8D～4ABC25、0x4ABC2A～4ABD17、0x4ABD1C～4ABE07で、+0xEC/F0、+0xFC/100、+0x10C/110、+0x11C/120の4一覧を走査し一致名を除去。各要素の幅0x1C。戦闘個体の技ポインタを直接除去するcaseではない。

removeSkill側: 0x4ABF17の戦闘状態2検査、0x4ABF33/55の個体検索、0x4ABF79の技ポインタ取得を経て0x4ABF81→0x574E30。0x574E48～78は+0x18640/44のベクタにおける**最初の一致1個**を除去。0x574E90～B8は+0x18650のリストにある一致ノードを走査して全て除去。続いて0x574ECA/DFで+0x1865Cの集合を操作。ベクタとリストで重複削除の単位が違う。ここにはgun_delayの表+0x1E53Cへの直接クリアはない。既に発動した飛び道具や状態効果がどうなるかは別経路の検証が必要。

このため、addSkill→eraseSkillの連続は定義側の記録を削除しても戦闘個体の登録を同じcaseでは消さない。戦闘中限定の技切替を表現し得る構造である。実機で常に成功するという意味ではない（対象解決、技の定義、状態、後続処理が必要）。

### J. smoveTroop の2引数経路（STATIC）

第10次で未確定だった2引数側を0x4B4710内で確認した。先頭引数を0x4B52E1→0x49C450で解決。4引数以上側とは別に0x4B5466/69で正確に2引数の場合を選ぶ。

0x4B5480で第二引数を文字列解決し、0x4B549B→0x49E780で戦闘個体を取得。nullなら処理を続けない。取得個体の+0x220/224を行先座標に使用（0x4B54A8～B4）。0x4B54C6→0x49E8B0で第一引数のUnit候補を列挙し、各Unit+0x1D0が非nullの部隊について0x4B552Dで重複検査。初回のみ0x4B5564→0x447150で当該選出個体と行先の座標差からatan2＋piを計算して0x4B5570→0x569880へ行先・角度を渡す。その後0x4B5580→0x5686A0、処理済み部隊集合への挿入。0x5686A0は部隊メンバーの0x5765A0にフラグ0/1を渡し、+0x186C0/C4にsentinel、+0x186BC=0を書き込む。0x5765A0は個体の+0x18684を設定し、mode5・混乱・その他の状態で別分岐を持つ。

0x569880は生存側候補を探し、部隊+0x48を0、+0x4C/50を行先座標にし、0x5699C0等で配置候補を作る。既存0x567EC0の比較関数で並べ替え、各有効メンバーへ0x5769B0を呼ぶ。部隊メンバーを単純に同一点に瞬間移動する命令ではない。隊列配置の全数式・経路障害・失敗時の挙動は未確定。

### K. 共有gun_delayキーとAIファイルの相互参照（STATIC／FILE）

0x599BD0の0x59C1BA/DFと0x59C218/23Dは同一のgun_delayプロパティを取得する。前者は戻り値+0x20の数値をSkill+0x210へ、後者は戻り値+4の文字列をSkill+0x214へ保存する。文字列と数値は別フィールド。これを技自身のIDのみの固定クールダウンに置き換えない。

0x57BE30の0x57BEA3～BF09（画面あり）と0x545CC0の0x545E18～5E83（簡易側）はSkill+0x210>0なら、Skill+0x214をキーとしてUnit+0x1E53Cの木を検索し、既存ノードなら値+0x28をgun_delay+1で**上書き**、なければ挿入する。別の技が同一キーを用いる場合は同じノードを参照する。現在の値とのmax比較ではない。0x57AF76～92 / 0x545AF6～B12は正の残りだけ1減らす（0になったノードをこのループでは除去しない）。発動側の0x547B7A～A4 / 0x547E02～2Aは対象技の数値gun_delayが正、同一キーがあり、残り>0なら不許可。数値<=0側はこの局所検査を飛ばす。個体共通delay+0x1E538と区別する。原作パーサの複合値の全例・空キーや変数展開・全発動経路は未網羅。

配布版2ZIPで、script内AI4件とscript外の軍楽隊入り版1件のCP932復号後の内容が一致。590 script DAT・16554 skill宣言を再確認。字句的にID*非負整数の形を解析した結果:

| script内ファイル | gun_delay代入数 | キー種類 | 同名skill宣言のあるキー | 数値の内訳 |
|---|---:|---:|---:|---|
| 入れ替え必殺技 | 158 | 76 | 76 | 1:81、9:48、12:27、16:2 |
| 軍楽隊なし版 | 5 | 3 | 2 | 2/5/19:各1、9999:2 |
| 速度・待機スキル | 6 | 2 | 0 | 2:3、3/9/999:各1 |

計169代入はこの構文。キーと同名のskill宣言が存在しない例があるので、文字列キーに必ず実在する技IDを要求するバリデーションは原作互換の観点から要検証。これは字句上の一致で、実際のロード順・継承・既定値の解決結果ではない。

軍楽隊なし版はaddSkill617、eraseSkill617、removeSkill111、smoveTroop207すべて2引数。技操作の第二引数は上記3種すべて既知のskill宣言名、smoveTroopの第二引数はすべて@から始まる字句変数。addSkillの直後（空白とセミコロン以外なし）に、同一引数のeraseSkillが続く組が439件ある。第10次の多重集合一致からさらに局所順序を確認した。この使い方はIの定義一覧・戦闘個体一覧の分離と対応するが、実行順と効果の成否は条件による。全590 DATにはaddSkill2の命令形140（31ファイル、2引数135、3引数4、7引数1）も存在する。全て実行されることは意味しない。

### 数字だけの gun_delay と長い待ちの読込（ver0.67）

上記の静的調査を、提供版 ver0.67（EVID-0283）の読み込みで追試した。通常の起動中に 0x4647D0 で取得した定義表を用い、別途 0x599600 で初期化した領域へ 0x599BD0 を実行。復帰直後の Skill+0x210 の符号付き整数と +0x214 の文字列を読み取った。手元の中間集計で当該欄を持ち、識別名を ASCII で指定できた 1,329 定義が対象。ユニットからの到達数や戦闘中の使用回数とは母集団が異なる。別プロセスでの2回の読み取りで全組が一致した。

- 正の整数だけを書いた16定義では、数値はそのまま残り、文字列は全て空だった。たとえば数値3の異なる2定義で、どちらも整数3、文字列長0となった。この段階で各技の識別名は補われていない。
- 数値が10,000を超えたものは320定義で、最大114,514。少なくともこの読み込みでは10,000に切り詰められない。
- 既報の通常戦闘 0x57BEA3〜0x57BF09 がこのまま文字列を用いる場合、空文字の技は同一個体で同じ待ちを共有すると予想できる。今回は読込直後の実測。後段の再設定、空文字同士で実際に使用が阻止される組合せ、長時間待った後の再使用、別版は未確認。

### L. 第11次検証と残件

- 19対象関数に対するV9収録の直接E8命令250/250について原作PEのバイトと相対分岐先が一致。間接CALLの全網羅ではない。重要な分岐・書込み・CALL 73命令、命令ジャンプ表5枠、仮想関数表15枠を別に確認。以前の研究との重複を含み、250個の新関数を発見したという意味ではない。
- 合成モデル: 離脱局所ゲート576状態、半開矩形境界10800ケース（独立した2式を照合）、逃走開始ラッチ8、定義/実行時技操作36、有限/無制限時計と自動化閾値81204ケース。モデルは分岐の限定条件を検査するもので、実機の全座標系、検索、原作API、メモリ管理を再現したものではない。
- 第10次から進展: trustの名称とaddTrustの更新、離脱の局所条件・別マーカー、mode5の入口、2引数smoveTroop、3系統の技操作、共有待ちキーを確認した。残件: trustの全更新/閾値再計算、brave複合形のパーサ、AI全状態遷移、離脱後の戦略マップ確定と撤退先、隊列・経路探索全仕様、技の状態効果/予約/重複解除の全副作用、AIスクリプトの全発火条件、原作との実機比較。公開資料には原本や台詞・固有ID一覧を追加しない。


## 2026-12-15 第12次追加解析：索敵・支援対象・回復役割当・陣形修正

対象は第10～11次と同じ迫真戦記ver0.67のPE32・V9索引・配布590 DAT。以下 STATIC は機械語、FILE は配布物の字句読取り、MODEL は限定モデルの検証。今回原作ゲームを起動していない。過去の実機観測値は当時の資料として保持する。

### M. 2種類の索敵一覧と目標の保持（STATIC）

0x514D60は単純な全候補の最短距離探索ではない。引数の陣営管理者をM、探索する個体をUとする。候補はM+0x48/4CとM+0x58/5Cの2つのポインタベクタ。両方で候補+0x1867C非0と自己を除外する。距離は各+0x214/218の座標差から平方根を求める（0x514E09～19、0x514EB5～C5）。初期最短距離は2147483647.0（0x63B0D0）。

1. 第1一覧を走査（0x514DAA～E42）。候補+0x1C0（stealth）が**非0**ならその場でrandを1回消費し、符号付きstealth > trunc(100*r/32768)なら候補を飛ばす（0x514DC4～F3）。距離の比較より前なので遠い候補でも乱数を消費する。stealth=100ならこの枝では必ず除外、負値なら乱数は消費しても通常除外しない。近接索敵等の全経路を無効化するという意味ではない。
2. 真に短い距離で最良値を更新する。等距離なら先に見た候補を保持。第1一覧の最良候補があり、その**候補自身**の+0x18C >= 距離なら第2一覧を調べずに返す（0x514E48～72）。探索者のattack_range/escape_rangeではない。
3. 上記条件を満たさない場合は第2一覧を追加走査する（0x514E75～EE8）。第1一覧の最良距離を維持し、それより真に近い候補だけで更新する。第2一覧ではstealth検査なし。第1候補を破棄して最初から探し直すわけではない。
4. 結果構造体+0に最終最良個体、+8にdouble距離、+0x10に第1一覧の最良個体（それがなければ最終最良個体）を返す（0x514E48～72、0x514EF2～F0B）。0x57B983/9AD/9B3/9FBの呼出側は順にUnit+0x1E574、+0x1E580、+0x1E578へ反映する。二つのポインタが異なり得る。+0x1E578はfloat32ではなく8バイトのdouble。

例（第1候補A、別一覧B、いずれも除外されない合成条件）:

| Aの距離 | Aの+0x18C | Bの距離 | 最終目標+1E574 | 保持目標+1E580 |
|---:|---:|---:|---|---|
| 90 | 100 | 20 | A | A |
| 90 | 80 | 20 | B | A |
| 90 | 80 | 90 | A | A |
| 90 | 80 | 100 | A | A |

これは局所仕様の合成例であり、Bが必ず召喚物などの特定種類という推定を追加していない。

近接ラッチ0x4E53B0は独立経路である。C8負値の混乱判定でP=trunc(100*r/32768) < unit_confusion_missなら選ぶ陣営グループを反転する（0x4E53CB～5422）。通常グループ分けは管理者+0x0Cが1または4か否か。cram枝ではさらにrandを消費して2種の8方向順序表を選ぶ。非cram枝の接触距離探索を含め、stealth=100でも本関数全体の索敵拒否が保証されるわけではない。

**非cram側の距離境界（原作0.67、静的照合と局所命令列のエミュレーション）**　候補一覧に入った相手について、0x4E5784 と 0x4E5822 はどちらも符号付きの厳密な小なりで 0x4E57A0（候補を返す）へ進む。距離が閾値と等しければ採用しない。

- 自身と候補の有効半径 R は各々独立に決まる。Unit+0xB0 と +0xA8 がともに0、かつ行動ゲージ +0x1E530 が 0x65BC5C の値未満なら R=0。それ以外は +0x228 の値を使う。自身側は 0x4E5509–0x4E5551、候補側は 0x4E574C–0x4E5776 と 0x4E57E7 付近から 0x4E5811。ゲージが閾値に達した時点では、両能力が0でも半径を足す。
- 中心座標 +0x214/+0x218 の差を dx、dy とすると、比較は `trunc(sqrt(dx² + dy²) + 0.5) < 自身の+0x194 + 自身のR + 候補のR`。座標差の二乗和に整数オーバーフローが起きない範囲。例えば閾値48なら (47,3) は距離47で採用し、(47,8) は距離48となり採用しない。実数距離をそのまま比べると後者の結果が変わる。
- 追試は 0x4E5509 から 0x4E5551 直前まで実行してから、0x4E5718 または 0x4E57B3 へ移り、比較直後の EAX（距離）、EDX（閾値）および分岐先を記録した。0x65BC5C の値は4000に設定し、各個体の (+0xA8,+0xB0,ゲージ) を (0,0,3999)、(1,0,3999)、(0,1,3999)、(0,0,4000) とした。半径の組は (16,16)、(8,24)、(12,10)、自身の +0x194 は16と24。閾値を L として (L−1,0)、(L,0)、(L+1,0)、(L−1,3)、(L−1,8)、(3,4) を入力した。2枝×4×4×3×2×6の1,152条件で上式と一致。
- これは指定候補との距離条件のみの検査。候補列の構築、陣営・除外判定、cram側の経路、実戦での採用頻度は試験外。

### N. 索敵時刻・混乱と支援候補のキャッシュ（STATIC）

Unit+0x1E534は探索カウンタ、設定unit_search_bdrは0x65BCAC（0x45AD54～6B、既定100）。生成時0x5708DA/0x571840は閾値をそのまま書き、更新側0x545774/0x57AADFは増加させる。ただし移動や行動ゲージ等のゲートがあるため、経過するすべての反復で探索関数が実行されるとはしない。

0x57B870の局所分岐:
- 閾値未満かつ近接ラッチ+0x1E570なしなら、目標・距離を更新せず返る。ラッチありなら両方の目標ポインタと距離をラッチから更新するが、カウンタはリセットしない（0x57B87F～8DB）。
- 閾値以上なら、ラッチの有無より前に乱数を1回使い、lo=trunc(-B/10)、hi=trunc(B/10)、lo+trunc(r*(hi-lo)/32768)を設定（0x57B8DC～92A）。B=100なら-10～9。毎回厳密に100反復という意味ではない。別の強制探索経路0x57E5A0～ADはカウンタを閾値へ設定後に呼ぶ。
- ラッチなしなら、混乱C8<0のときだけさらに乱数を引き、P()<unit_confusion_missなら自陣営の管理者を、その他なら相手管理者+0x1Cを0x514D60に渡す（0x57B938～983）。
- 支援能力側フラグUnit+0x137が非0なら、完全探索の後で別の支援候補一覧を作る（0x57B9F4～BA97）。混乱中には攻撃目標の抽選とは独立した乱数判定0x57BA10～34を行い、成功時は相手管理者、その他は自陣営の管理者を0x514F10に渡す。攻撃と支援の対象陣営を単一の乱数で固定する実装に置換しない。

0x514F10の局所処理は選んだ管理者の+0x48/4Cを走査し、除去済みを外す。unit_element_healのフラグ0x87984Fがoffなら+0x1D0がnullの個体も外す（0x514F91～FAA）。onならこの部隊所属検査を省く。自己除外の比較はこの関数にはなく、第2一覧+0x58/5Cもここでは走査しない。距離を含む24バイトの記録を作り、0x57BA53/97の経路で支援一覧Unit+0x1E584/588へ反映する。個別の回復技はこの一覧内の保存距離を参照し、属性ごとの候補除外と並べ替えには現在の能力値も使う。したがって全支援技が全対象の距離を毎回ゼロから再検索するとはいえない。全ての一覧更新経路の網羅は未実施。

配布版の直接指定（FILE）: unit_search_bdr=100、unit_action_bdr=4000、unit_element_heal=on、unit_confusion_miss=25（エンジン既定50）、unit_illusion_miss=66、unit_hand_range=16。unit_element_healの取得0x45B020～50は既定offとの文字列比較である。作品設定とエンジン既定を区別する。

### O. 支援19属性の候補除外と比較順（STATIC／MODEL）

Skillのfunc=3の場合、構築側0x59F76E～775は0x59FA40を呼ぶ。0x59FA4A～50はSkill+0xA18（比較関数）、+0xA1C（除外判定）を0にし、0x65BC60の19属性文字列を完全一致で検索する。対応する2つの関数ポインタ表0x65BCB0/0x65BD00から値を設定（0x59FAC3～DC）。未知のattrはこの局所初期化で両方0のまま。0x54A170は判定のALが真の候補を削除する（0x54A184～1A2）。以下の「残す」はこの属性判定を通る条件だけであり、死亡・距離・技の使用可否など別条件は含まない。

| attr | 残す条件 | 比較順 | 比較VA | 除外VA |
|---|---|---|---|---|
| hp | HP<最大HP かつ Unit+D8>0 | HP率昇順、同率は距離昇順 | 0x598FF0 | 0x599330 |
| mp | MP<最大MP | MP率昇順、同率は距離昇順 | 0x599060 | 0x599360 |
| attack | 現在値<上限 | 現在値降順、同値は距離昇順 | 0x5990D0 | 0x599380 |
| defense | 同上 | 同上 | 0x599110 | 0x5993A0 |
| magic | 同上 | 同上 | 0x599150 | 0x5993C0 |
| magdef | 同上 | 同上 | 0x599190 | 0x5993E0 |
| speed | 同上 | 同上 | 0x5991D0 | 0x599400 |
| dext | 同上 | 同上 | 0x599210 | 0x599420 |
| move | 同上 | 同上 | 0x599250 | 0x599440 |
| hprec | 同上 | 同上 | 0x599290 | 0x599460 |
| mprec | 同上 | 同上 | 0x5992D0 | 0x599480 |
| poi | 状態値<=0 | 距離昇順 | 0x599310 | 0x5994A0 |
| para | 同上 | 同上 | 同上 | 0x5994C0 |
| sil | 同上 | 同上 | 同上 | 0x5994E0 |
| conf | 同上 | 同上 | 同上 | 0x599500 |
| ill | 同上 | 同上 | 同上 | 0x599520 |
| stone | 同上 | 同上 | 同上 | 0x599540 |
| fear | 同上 | 同上 | 同上 | 0x599560 |
| all | 7状態値のいずれか<=0 | 距離昇順 | 0x599310 | 0x599580 |

能力の現在値は+0x98～B8、各上限は+0xE4～104。能力強化の順位は不足量の大きい者からではなく、現在値の大きい者から。状態異常の局所治療候補は負値だけでなく**0も含む**。後述の軍全体の需要計算では負値だけを数えるため、2つの判定を混同しない。

#### HP回復の追加制限D8

0x573BD0内の0x574714～78Fでheal_maxを取得し、D8=trunc(0.5+HP*heal_max/100)を設定。整数結果が0なら現在HP初期値を代入する。このためheal_max=0を無条件の回復禁止とするモデルは不適切。値・丸め次第で負の設定も扱いが異なる。
0x599330のHP候補除外がD8<=0を検査する。回復効果適用側0x551C73～79は正のHP回復経路で実際に戻したHP分だけD8を減らす。既存の回復制限・吸収に関する[戦闘エンジン§26.3b](REF_SIMPLE_BATTLE_ENGINE.md)の「D8を見るのはsuckだけ」はここを考慮して訂正する。0x578D09～4Eのsuck側もD8正値を検査するが、通常HP効果適用側そのものが常にD8<=0で禁止されるとは証明していない。ターゲット選択と効果適用は別である。

### P. 支援対象の決定・上位4候補の乱択・全体支援（STATIC）

0x57F570は通常戦闘の支援技。近接ラッチがありrange_minが非0なら局所不許可（0x57F5A4～B7）。allfunc+0x44が非0なら0x57FC90へ委譲。通常側は支援一覧の空、状態C0/C4とMP消費の組合せ、特殊条件、共有gun_delayなども検査（0x57F5E2～685）。

候補作成0x54ADA0、属性除外0x54A170の後、通常側0x57F728→0x576E80等の指定位置検索がある。位置を中心とした±32の矩形を0x52A440へ渡し（0x57F73C～76A）、得た個体がフィルタ後の一覧に存在し距離条件を満たす場合はその個体を使う（0x57F780～B3）。この枝は後述のソートと乱択を経由しない。
通常の自動対象選択は0x57F83Bのベクタ作成後、比較関数が非nullなら次の手順（0x57F84B～89A）:
1. 0x54A1C0で候補全体を属性比較順に並べる。
2. 候補数が**4より大きい**ときだけ、先頭4記録（0x60バイト）を0x54A7B0で混ぜる。k=2,3,4ごとにrand15 % kの添字と入れ替えるためこの範囲ではrand3回。5番目以降はそのまま。候補数4以下ならこの混ぜ処理を行わない。
3. その順序で距離が下限以上・上限以下の最初の候補を採る（0x57F8C0～901）。先頭4に射程内の相手がいなくても後続を調べる。比較関数がnullならこの属性ソートと上位混ぜ処理を飛ばす。
距離上限=Skill+0x290、下限=Skill+0x88（既存のrandom_space_min）。等号を両端とも許す。候補間の同順位でのソート安定性・最大HP/MP=0のx87例外は未検証。最も負傷した者が必ず毎回選ばれるとはいえない。

通常側allfunc 0x57FC90は距離条件を満たす各候補へ0x57FE17→0x54E0B0の作用要求を出す。候補が1件以上該当すれば0x57FE72～78でMPを1回差し引く。候補ごとの実際の命中・add_per・効果量とは区別する。
簡易戦闘側0x547AF0の0x547C80～CE8も両端含む距離条件を使用。0x547CB3で該当フラグを1にした**後**に幻惑CC<0なら乱数による見送り判定をする。そのため、射程内候補がいてすべて幻惑判定で外れた場合を、そもそも候補がいない場合と同一視しない。0x551490の作用実行・後続の発動結果とは別の局所フラグである。

### Q. 軍全体の回復・治療役割当と能力構成（STATIC）

個々の技の対象選択とは別に、0x448640は陣営のUnit+0x18640/44の技ベクタを調べ、func=3の技のattrに応じて個体ポインタを管理者内の木に登録する（0x4488D4～BC3）。

| attr | 管理者側集合 |
|---|---|
| hp | +0xE8 |
| poi | +0xF8 |
| para | +0x108 |
| sil | +0x118 |
| conf | +0x128 |
| ill | +0x138 |
| stone | +0x148 |
| fear | +0x158 |
| all | +0x168 |
| 上記以外のfunc=3 | +0xD8 |

0x44A800はAIの複数のモード経路から呼ばれる（0x44B13D、0x44B25E、0x44BBE5、0x44CE76）。第1一覧の除去されていない部隊所属個体について、HP率<0.5の人数と7状態値<0の人数をそれぞれ数える（0x44A834～908）。HP率がちょうど0.5、状態値がちょうど0では需要を増やさない。HPの需要数は人数の2倍（0x44A9BC～D2）。
処理する需要の順番はstone、para、conf、fear、sil、poi、ill、hp（0x44A90A～9D2、文字列表0x68C474）。状態異常の需要では先にall用集合を走査、次に個別集合を使う。HP需要はall用の先行走査を飛ばす（0x44AA48～56）。各枝は除去状態と既割当集合M+0x178を検査し、必要に応じて0x577A20へモード3と文字列allまたは対応attrを渡す（0x44AB45、0x44ACC8）。既に割当済みの候補を需要数に数えて再設定しない経路もある。各カテゴリでカウントと需要を比較し、既割当集合の整理を行う。一人の治療者が全体で一度しか数えられない、あるいは対象一人に必ず治療者一人を対応させるという仕様にはしない。これは技構成・優先処理側の割当で、個々の回復発動・成功を保証しない。途中追加した技の分類更新と全割当解除の意味は未確認。

別に0x448640の0x448874～99はUnit+0x1A4が0、1、それ以外の3種類を数え、0x448C12～58で管理者+0xA0を設定する。全第1一覧の件数が正の場合、種類0の割合が0.25未満なら、種類1の件数>=その他の件数で1、そうでなければ2。それ以外は0。+0xA0はAI作戦番号+0x20とは別の構成区分である。
0x448D30はfunc=3の技に対して管理者の種類+0x0Cが2ならSkill+0xA0C、その他なら+0xA10を選び、初期0を設定後、属性11種類の表0x68C3C0/0x68C3F0から構成区分別の数値を設定する（0x448D90～E35）。読み取った表:

| attr | 区分0 | 区分1 | 区分2 |
|---|---:|---:|---:|
| hp | 0 | 0 | 0 |
| mp | 0 | 0 | 0 |
| attack | 9 | 9 | 1 |
| defense | 8 | 7 | 6 |
| magic | 3 | 3 | 9 |
| magdef | 7 | 6 | 8 |
| speed | 6 | 5 | 7 |
| dext | 4 | 8 | 3 |
| move | 5 | 4 | 4 |
| hprec | 2 | 2 | 2 |
| mprec | 1 | 1 | 5 |

これは実際の属性別書込み値。値が大きい技がいつ選択されるか、全消費側との照合はまだ未完了。表だけから最終的な優先順位や発動確率を断定しない。

### R. 迎撃・向き・準備時間の追加境界（STATIC）

0x44A5F0はモード0の0x44AF77から呼ばれる局所修正。除去されていないかつ+0x1E574が非nullの個体を数え、対象との方向差を8方向の環状差として計算し、2方向以上ずれている人数を数える（0x44A620～69F）。方向比較側は矩形+0x40/44を使う。
対象あり人数が正で、ずれた人数の割合が**0.5を超える**ときだけ後段へ進む（0x44A6D2～E5）。後段は除去されていない、+0x1A4非0、目標ありの個体を走査し、+0x214/218の座標と目標から求めた角度、unit_escape_run（既定100、0x635864）を使って移動目標+0x186C0/C4を更新（0x44A71C～7C7）。ちょうど半数ではこの修正は行われない。これが全迎撃・包囲・迂回ルートを表すものではない。
また0x447B79～BC1はbtl_prepare_min/max（既定50/100）からmin+trunc((max-min)*r/32768)を管理者+0x94に設定。配布30/40では通常30～39。0x447C6E～CA9のbtl_raidback（既定50、配布75）はP()<設定値で管理者+0xA7を設定する。初期値の生成を確認したのであり、全消費先の戦術的な意味・実際の陣形結果は未確定。btl_intercept/btl_healerの完全なモード遷移は残件。

### S. 配布DAT全件の支援・索敵設定調査（FILE／MODEL）

590 DATのCP932テキストにおける16554 skill宣言について、同型親を自分を含め50段以内探索し、最初に見つかった字句値を用いる限定集計を行った。原作の全パーサ・読み込み順・既定値は再現していない。func=healに到達したのは320定義。func未検出4556、親不明等37（これらをheal等に割り振らない）。

| attr | 件数 | attr | 件数 |
|---|---:|---|---:|
| hp | 71 | mp | 20 |
| attack | 26 | defense | 23 |
| magic | 20 | magdef | 1 |
| speed | 8 | dext | 24 |
| move | 37 | hprec | 6 |
| mprec | 3 | all | 33 |
| poi | 1 | para | 2 |
| sil | 0 | conf | 1 |
| ill | 0 | stone | 2 |
| fear | 1 | その他・明示空 | 6 |
| attr未検出 | 34 | 親不明 | 1 |

allfunc=on 80、off 2、未検出237、親不明1。add2に到達20（非単純値）、add_all=on 15。これらは定義数であり、実戦で使う技・人数・頻度ではない。heal_maxの直接代入はunit39、class119。stealthの直接代入はunit42、class8（うち100は35、4）。負のheal_maxや0の指定も存在するため、構文段階で一律に正値に制限する設計は原作互換の観点から要確認。原作の技・人物IDや本文は公開しない。

### T. 検証と残件

- V9に収録された18対象関数への直接E8命令53/53について原作PEの命令バイトと相対分岐先を照合した。間接呼出しの全網羅ではない。
- 19属性の実際の比較・除外関数ポインタ表から31個の異なる入口を読み、有限・非ゼロ分母の範囲で限定命令評価器（整数フラグ、分岐、有限値の有理数比較）と独立した高水準モデルを照合。属性ごとに400ケースずつ、除外7600・比較7600の計15200一致。これは原作ゲーム実行やx87例外・丸めまでの完全エミュレーションではない。
- 2一覧探索の距離・閾値・候補除外を変えた500合成ケース、上位4件入替の24剰余組合せをモデル照合。後者は全24順列になることと後続不変の確認で、乱数の厳密な均等分布を証明しない（mod 3には偏りがある）。
- 第12次で原作機械語から明確にしたのは攻撃/支援目標の局所選択、更新時期、回復候補19属性、heal_max制限、全体支援の境界、治療役割当と構成表、向き修正等。残件は全戦術モードの統合遷移、索敵グリッドと経路探索、弓兵・騎兵・召喚の技一覧再編、btl_intercept/healerの全消費先、全状態変化と全効果適用、AIスクリプト条件の実機トレース、撤退後の戦略マップ処理、原作とEXの実機比較。STATIC/FILE/MODELの結果を動的検証へ格上げしない。

## 2026-12-15 第13次追加解析：必殺技・召喚上限・距離維持・射撃制限・作戦移行

対象は同じ迫真戦記 ver0.67 の原作PE（EVID-0283）と配布DAT。STATICは原作機械語の局所読解、FILEは配布テキストの字句調査、MODELはその境界の合成検証。原作実行・実機比較は行っていない。旧記述のうち訂正した箇所は [戦闘エンジン](REF_SIMPLE_BATTLE_ENGINE.md) にも反映する。

### U. special のコンパイル・使用回数・自動判断

**回数記録の訂正（STATIC）。** 0x59A2DA～59A398 のプロパティ読込みでは、文字列 on（0x624864）に一致する経路が Skill+0x4C=1 を設定し（0x59A372）、別経路では数値を設定する。0x57BC10 の 0x57BC1D～20 は値100以上でこの判定を通過させる。これは他の使用条件まで無効化する意味ではない。

1～99 の値について、0x57BC32 から 0x579AA0 に渡される探索キーは対象Skillポインタのアドレスである。Unit+0x1E4C4 の木について、0x579AB8/BB・0x579AF1/F3 はノード+0x0Cのキーを比較し、0x579B0D/0F で同じキーの範囲を返す。0x4E2D90 はその範囲のノード数を数える。0x57BC5E～62 は count < special を必要とする。従来の「周りの一覧を数える」という説明は誤りで、ここは同じ技の記録件数である。

書込み側は通常戦闘 0x57BF3D～62 と簡易戦闘 0x546580～5A5。0<special<100 の場合に 0x565780 / 0x5469B0 経由で当該Skillポインタのエントリを1件追加する。技名だけでグループ化した回数表や、全必殺技の共有上限ではない。局所的な使用後処理の1回と、飛び道具・命中・効果適用の回数を同一視しない。全寿命・途中の消去条件は残件。

**自動選択の追加条件（STATIC）。** 0x57BC10 の有限値・最大HP正・距離正常の経路を整理すると次の順序になる。

| 条件 | 結果・根拠 |
|---|---|
| special>=100 | この判定を通過（57BC20） |
| 1～99 で当該記録件数>=special | 拒否（57BC5E～62） |
| func!=4、管理者の仮想+0x18が0、HP率>0.5 | 拒否（57BC75～9D）。0.5ちょうどではこの拒否をしない |
| 対象+0x1E574なし、またはfunc=3/4 | 上記を通ればこの判定を通過（57BCA0～BE） |
| 上記以外で対象+0x8D非0、または対象速度+0xA8=0 | それぞれ独立した拒否条件（57BCCA/D2） |
| 対象距離<自身+0x188、かつHP率<0.5 | 早期通過（57BCD4～57BCFE） |
| それ以外で対象距離>check+64 | 拒否（57BD04～20） |
| 残り | 下記の局所矩形探索と密集度を判定 |

仮想+0x18は軍の内部作戦番号を返す経路（確認済み管理者3種では0x5146E0が+0x20を返す）。「AI陣営なら常にHP率50%未満に限る」という読みは適切でない。最後の分岐では対象の矩形の横中心・下端を基準に±200の範囲を組み立て、0x57BDA5の陣営種別判定を使い、0x57BDC4→0x4E8210で候補を集める。陣営種別が1/4の場合のマスクは2、それ以外は5。

Nをこの結果ベクタのポインタ要素数、Eを相手管理者+0x24の値とする。E>0の通常経路で次を評価する（0x57BDD2～57BE1D、0x5D1B80の整数変換）。

    trunc(100 * N / min(E, 500)) >= unit_specialuse_per

unit_specialuse_per の読込みは 0x45AE9E/A9/BD（文字列0x6345C0、格納先0x65BD98）。実行ファイル既定値10、配布contextの直接指定80。例えばE=100ならN=80が境界、E=1000なら分母が500に制限されN=400が境界である。これは式の合成例で、実戦の発動確率ではない。E=0の例外・x87の非有限値は未確定。

0x4E8210は位置のグリッドから候補を列挙し、非cram側では+0x65非0、+0x8D=0、+0x1867C=0、陣営マスク及び矩形の厳密な重なりを検査して追加する。cram側ではこの経路の+0x8D除外が見当たらない。局所追加処理 0x4C1290 に重複排除は見当たらないため、Nを「重複のない敵兵数」と断定しない（0x4E830C～835E、0x4E8448～849F）。グリッド全体の生成・更新との組合せは未確認。

**指示済みspecialとの分離（STATIC）。** 通常の一覧選択 0x57C180 では正のspecialに0x57BC10を呼ぶが、別入口0x57E4E0は選択済み技+0x4C非0、行動ゲージ閾値等を検査する。0x57E50Fでゲージを消費し、逃走中なら一覧を復元して指示を解除する。逃走中でない場合0x57E54F→0x5799D0で同キーの件数を数え、上限到達側は0x576450でベクタから実行一覧を復元し、現在指示を0xAAFBB8に戻す経路で真を返す。待ちが残る側は減算して偽を返す。その他は検索値を強制閾値へ設定して再探索（0x57E5A5/AD）、func=1～4に振り分ける。この入口から0x57BC10を直接呼ばない。指示の処理済み・一覧復元と実際の攻撃成功は別である。0x57C180では指示種別8、文字列specialで通常技を飛ばす分岐も確認した（0x57C335～359）。

### V. 召喚上限・不足MP・技一覧復元

**通常0x57F190と簡易0x547490（STATIC）。** 両入口の共通局所拒否は、近接ラッチがありrange_min!=0、C8<0、C0<0かつmp=0、C4<0かつmp!=0、及び管理者+0x24 > btl_unitmax。軍の管理値を使用し、戦場全体のaliveフラグを数え直す実装とは異なる。0x57F1F3 / 0x547536 のJGにより上限と等しい値はこの比較を通過する。他の上限検査・配置成否まで保証しない。

btl_unitmaxは0x45B129/133/143（文字列0x634700、格納先0x65BD68）、既定500。召喚者側の上限+0x168は0x5729C6/D0/DDで読まれる。得た数値が0ならunit_summon_minを取得（0x572A09/0E、既定1）、最後に負値を0にする（0x572A19～28）。配布contextのunit_summon_min=0。従って0指定の解釈はcontextの値と切り離せない。

special=0の入口では、記録された子のポインタ数 (+0x17C - +0x178)/4 >= +0x168 の場合に新規召喚へ進まない。この子ベクタは [召喚研究 §9](REF_UNIT_EXP_SUMMON.md) の既存結果によれば死亡した子も保持するため、現存数だけを数える方式ではない。簡易側0x547558は拒否。通常側0x57F213～238は次の別経路を持つ。

- 0x571A40 が偽なら拒否（この補助関数はUnit+0x8C=0 かつ+0x1F8非0を検査）。
- 真で0x576570の指示検査（種別8と文字列special）が真ならそのまま真を返す。
- 真で指示検査が偽なら0x577540経由で技ベクタから実行技一覧を復元、指示ポインタを0xAAFBB8へ戻し、0x56BA80を呼んで真を返す。

この真の戻り値は召喚完了を意味しない。この枝は新規召喚、MP消費、経験値付与の本処理を通らない。入口判定にはrush全体を足した上限比較が見当たらないが、下流の各生成条件を未網羅なので実際に上限超過して生成できると断定しない。

**MPと指定位置（STATIC）。** 通常側の早期MP検査0x57F248～26Eと後段0x57F340～35Aを分離する。正のspecial、または前述の+0x8C/+0x1F8条件に該当する早期拒否があり、それ以外の後段不足MP経路ではmprec>0を真として返す。簡易側にも0x547560～72及び0x547617～634がある。どちらも不足MPで真を返す分岐を、召喚成立やMP消費として計上してはいけない。

通常側0x57F2C6→0x576E80で取得する位置が番兵0x80000008でないとき、check!=0でも対象距離の検査を迂回する経路がある。位置が番兵なら対象が必要で、対象の矩形下端中央への距離がcheck以下であることを検査する（0x57F2E1～328）。0x576E80は状態や管理オブジェクトを検査して+0x186A4/A8を返す場合と番兵を返す場合がある。全ての入力元を画面のマウス座標とみなさない。

通常側では0x57F36C以降で消費MPを更新し、rush=0の直接生成呼出し（0x57F484/492→0x54E7B0）と非0の別経路（0x57F4BF→0x54F720）を分ける。その後の経験値処理0x57F4E9→0x551E50、使用後処理0x57BE30も確認した。実際に生成された人数・非0rushの時間展開・配置失敗時の後処理は引き続き検証する。

### W. cavalry_range：距離維持と被弾タイマー

**0x57DD10（STATIC）。** 呼出し位置は簡易0x545C6E、通常0x57B339。入口でcavalry_range（+0x198）の非0、戦場+0x1EED40と管理者+0x18の組合せ、保持目標+0x1E580の存在、管理者仮想+0x1Cの結果、近接ラッチ+0x1E570なしを検査する。確認した管理者3種類の仮想+0x1Cは0x40C930で+0xAAを返す。このフラグの意味を兵種名に固定しない。

距離は保持目標と自身の+0x220/224から再計算する。攻撃の最終目標+0x1E574及び保存距離+0x1E578だけでこの分岐を置き換えない。追跡ポインタ+0x186BCがタイプ2、またはタイプ1で定義+0xE8=0の場合も、後述の退避候補作成ではなく別分岐へ進む（0x57DD8B～57DE0E）。

| 局所条件 | 処理 |
|---|---|
| +0x1E55C<=0、距離>cavalry_range | 0x576620に進み経路・追跡・退避の座標を消す |
| +0x1E55C<=0、距離<=cavalry_range | 退避候補を計算。等号は退避側 |
| +0x1E55C>0 | 距離の比較を飛ばし退避候補側へ進む |

0x57DE15の正値分岐のため、旧記述の「+0x1E55C>0の間はしない」は逆である。退避候補は方向計算0x447150にπを加え0x420900へ渡し、escape_run（+0x190）の2倍で算出。0x4C1860で内側余白100の範囲を確認し、成功時0x57DEBF/C5で退避座標+0x186C8/CCを書き、0x576660(1)で経路リストを消し、0x543DE0で追跡側を消す。不成立側や別の追跡・近接条件では、技一覧の先頭func=1又は+0x26D非0を条件に退避座標を消す分岐がある。必ず逃げられるという意味ではない。

被弾して生存した場合、簡易0x544829と通常0x57842Bは+0x1E55Cを144+(旧値の8による符号付き剰余)に更新し、同時に+0x1A8を加算する。旧値が非負なら144～151。更新0x545789/0x57AB08では正の間1ずつ減算する。このタイマーは逃走フラグ+0x1867Eとは別。通常経路の全被弾・全初期化は未網羅。

隊列移動側0x576B52→0x57DEE0は別処理。cavalry_range非0、戦場フラグ+0x1EED40=0、保持目標あり、管理者+0xAA=0、距離<=cavalry_range+100のとき0x576660(1)で経路リストを消す。0x57DD10の全追跡消去と混同しない。管理者+0xA9/+0xAAの初期化とcavalry_range保有者に応じた変更（0x4487B7、0x4488AA、0x448492/9B）も確認したが、その全戦術効果は未確定。

### X. 簡易戦闘の突撃消費と追撃技能

既存の [戦闘エンジン §29.2](REF_SIMPLE_BATTLE_ENGINE.md) に追補する。直接呼出し0x545A57→0x546A30の局所条件は、突撃技+0x130あり、C0/D0>=0、近接目標+0x1E570あり、溜め+0x1868C>=height、8方向の環状差<=2（0x546A30～ADC）。距離を別に比較する命令はない。

rush<=0の場合は溜めを0へ。rush>0なら消費用h=max(1,height) とし、min(溜め, rush*h)-h を保存する（0x546AE2～B0C）。hの補正は消費の枝であり入口のheight比較を書き換えない。height<=0で溜めが少ない場合等の結果は、呼出側条件も含め別途扱う。

0x546B35～53の即時ダメージは突撃技の+0x24C>=0かつ+0x27C非0を検査し、0x550E70へ渡す対象は+0x1E574。入口で検査する+0x1E570とは異なる。その後の追加技は+0x9Cの直接指定または+0xA8/ACの一覧を使用し、0x40ED80、0x4678A0等の別処理を経る。0x546C22/3A→0x547FC0の繰返しは選ばれた追加技のrushに依存する。突撃元のrushをそのまま全追加技の発動回数としない。通常戦闘の突撃側は今回の0x546A30の読解をそのまま適用せず残件とする。

### Y. 射撃を止める味方判定は全射線の検査ではない

0x4E7ED0の真は発射を止める条件（STATIC）。cramグリッド+0x3C非0では、発射者の+0x220/224を32で割った位置から向き+0x18688の1セル前を調べる（方向表0x62DD20/24）。候補あり、+0x65非0、+0x1AE=0、候補の部隊ポインタ+0x1D0が発射者と異なり、管理者+0x1D4が同じ場合に真（0x4E7F53～7C）。同じ部隊のポインタであればこの枝では遮らない。

非cram側では発射者中心+0x214/218の前方、実効半径R+32の位置を調べる。Rは通常+0x228だが、+0xB0=0、+0xA8=0、行動ゲージ+0x1E530<unit_action_bdrの組合せでは0（0x4E7F99～0x4E8019）。局所的なグリッド範囲を走査し、候補のフラグ・異なる部隊・同じ管理者を検査（0x4E8147/55）。サンプル点との距離0x4E816D→0x44D8F0の丸め結果が候補実効半径より厳密に小さい場合のみ遮る（0x4E81AC）。候補半径にも同種の0条件がある。目標までの全直線や地形の障害物を検査する関数ではない。

通常射撃側0x57EE20～67ではSkill+0x1FC非0、局所フラグ、戦場+0x1EED18、又は管理者+0x18・戦場+0x1EED40・unit_castle_forcefireの組合せでこの検査を迂回する。簡易側0x547121～14Cの条件は同一ではない。+0x1FCの生成側にはforce_fire及び変数に応じた複数分岐がある（0x59C426～516、0x59C650、0x59C700/71E）。全設定の最終優先順位は未網羅。unit_castle_forcefireの文字列は0x634614、実行ファイル既定on。

0x57EE8Aと0x547173が0x4E7ED0の直接呼出し。判定結果はUnit+0x1E560へ遮蔽2・通過1として保存し（0x57EEB0/CA等）、次の更新側の0初期化まで再利用する。このキャッシュを永続的な遮蔽情報としない。通常側の角度引数と簡易側の方向値の変換差も動的検証対象である。

### Z. mode 0からの作戦移行の追加読解

0x44AE70 は0x515060の軍戦力と部分戦力の結果を使う。0x44AEA6のD8 F9（FDIVR ST(0),ST(1)）は敵部分戦力/自部分戦力を形成する。自部分戦力0でのx87挙動は未確定。これは全軍撤退の敵部分戦力/自軍総戦力の比と区別する。

**準備・行動状態（STATIC）。** 0x449420は主一覧の各要素について+0x1A8を集計するが、除去済みかつ部隊ポインタありの要素は10000を加算する。平均が引数を超える場合に真（0x449454/45C/484/48F）。空集合及び整数桁あふれは未検証。0x4494B0は除去されていない要素に+0x1AC非0が1件もない場合に真。このバイトは0x57C24Cで消され、0x57C39Eでは回復技能の判定戻り値を記録する。永続的なヒーラー資格とみなさない。

時間値0x565750には通常の制限-残り、無制限側の値、両者0時に10000を返す分岐がある。0x4498BE、0x44A0A3から0x44AE70を呼ぶ際に用いる。準備値+0x94、方向修正、戦力比と各閾値の判定を通る複数経路がある。btl_interceptの百分率にkosen及びbtl_mode_coeから求めた補正を加える枝（0x44AF81～AFF6）を確認した。btl_raidback由来の+0xA7は0x44B3F7、0x44C1C8の別の候補処理でも検査される。全迎撃・包囲の判断をこの1フラグと結び付けない。

**モード選択分岐の境界（STATIC/MODEL）。** 0x44AF07～51でbtl_battlemode、kosen、btl_mode_coeを使って次の整数Bを計算する。通常の有限・非負の入力の場合:

    B = btl_battlemode - trunc(0.5 + 0.025 * btl_mode_coe * kosen)
    P = trunc(100 * r / 32768), 0 <= r < 32768
    mode = 2 if P >= B else 1

0x44B0AC/B0BF、0x44B198/B1A5の選択・書込み側を確認。以下は配布btl_battlemode=100、btl_mode_coe=33について**この選択分岐に到達済み**と仮定した全32768乱数値の合成集計である。全戦闘のモード出現率ではない。

| kosen | B | mode 1の値数 | mode 2の値数 |
|---:|---:|---:|---:|
| 0 | 100 | 32768 | 0 |
| 15 | 88 | 28836 | 3932 |
| 50 | 59 | 19334 | 13434 |
| 70 | 42 | 13763 | 19005 |
| 80 | 34 | 11142 | 21626 |
| 90 | 26 | 8520 | 24248 |
| 100 | 17 | 5571 | 27197 |

初期のディスパッチが0を選んだ場合、0x44A0A8～B2は0x44AE70から戻った後の管理者+0x20が非0なら同じ更新中に0x44B240を呼ぶ。ここでは==1という再比較をしていない。したがってモード変更を常に次フレームまで遅延させるモデルや、更新内で新モードの番号に応じて必ず再ディスパッチするモデルは同等とは限らない。呼ばれた側の分岐・モード4の副作用・作戦2/3との全体遷移は引き続き検証する。

### AA. 配布DATの技・兵種設定の全ファイル調査

FILE/MODEL：590 DAT、16554 skill宣言を、同型親を自分を含め最大50定義たどって最初の字句値を得る方式（第12次と同じ）で分類。原作の最終的なコンパイル済み値、読み込み順、全種類の継承、実戦参加数ではない。

| specialの字句到達結果 | skill数 |
|---|---:|
| 未検出 | 15351 |
| on | 687 |
| 正の整数 | 421 |
| off | 35 |
| @ | 23 |
| 親不明等 | 37 |
| 合計 | 16554 |

直接代入574。onはコンパイル側の確認で1になるが、off/@/親不明をこの表だけで同一の確定値にしない。召喚1483定義中、special正整数78・on16、rush正整数267、summon_level正整数1073。rangeは負値516（うち-1が513）なので、負のrangeの扱いも要比較。射撃9254定義中special正整数335・on643。回復320定義中special正整数4・on25。sword118定義中special正整数2。これらは出撃者の技数・発動回数ではない。

chargeに到達した34定義についてheightの字句分布は2:1、4:1、5:8、6:1、7:9、9:13、12:1。rush=1は1、未検出33。special未検出34。unitのcavalry_range直接指定1（100）、同型親到達13、classの直接指定0。escape_range直接指定はunit88（負の-1が31）、class83（-1が18）。同型親の正値到達はunit292、class547。summon_max直接指定はunit22、class658。字句の正値到達unit134、class677、0到達unit1、class608。大きい正値2525もある。いずれもclassとunitの最終結合結果ではない。

設定の直接指定はcontextのunit_specialuse_per=80、unit_summon_min=0、unit_summon_level=25、unit_escape_run=100、btl_standby=25、btl_battlemode=100、btl_mode_coe=33、btl_counter=80。btl_unitmaxの字句代入は計11件（context810、その他のイベント記述内で6000が1、3000が3、9999が2、2000が4）。イベント側の指定がいつ実際に有効になるかは未確定。既定500に固定して配布版全てを再現できるという前提は避ける。原作の人物ID・技ID・イベント本文は公開しない。

### AB. 検証と残件（2026-12-15）

- 原作PEを直接読み、V9の26対象関数に関する直接分岐130/130（E8 CALL 126、E9末尾JMP 4）について命令バイトと相対分岐先を照合。加えて局所機械語100箇所、x87 FDIVRのバイト1箇所、管理者3種の仮想+0x1Cを照合した。間接呼出しや未登録分岐の全網羅とは異なる。
- 合成MODEL：special有限局所条件110592ケース（分岐モデルと別表現の論理条件の照合）、距離維持9300ケース（境界・タイマー・退避結果）、突撃環状方向差と溜め消費55552ケース、召喚上限2160ケース、7種のkosenのモード選択229376乱数値。計406980件のモデル検査で不一致0。これらは実ゲーム反復ではなく、限定した局所条件の比較又は不変条件テスト。
- 既存研究の訂正箇所を旧まとめにも反映した。原作とEXの動的比較、特殊値/全フラグ、召喚生成の時間展開・配置・終了、全軍の作戦1/2/3の候補構成、部隊の隊列と経路探索、force_fireの全設定、通常戦闘の突撃、イベントによる上限変更の実機トレース、戦略マップへの撤退は残件。原作の実行結果が一致したことにはしない。

## 2026-12-15 第14次追加解析：部隊目標選択・作戦1〜3・距離維持制御・隊列

対象は従来と同じ ver0.67 原作PE、V9索引、配布590 DAT。以下のSTATICは原作命令・定数・局所呼出しの再読取。MODELは有限入力の合成検証。原作の動的実行・EXとの実機一致は今回も未確認。特に包囲・迂回というゲーム上の呼称を、単に目標配分を行う局所処理に確定名として付けない。

### AC. 兵種区分は先頭のコンパイル済み技から作られる（STATIC）

Unit+0x1A4の初期化0x573A6F〜573ABE：まず1を設定し、技ベクタ+0x18640/+0x18644が非空なら先頭Skillの種類を調べる。
| 先頭Skillの条件（上から優先） | 区分+0x1A4 |
|---|---:|
| func=1 または Skill+0x26D!=0 | 0 |
| func=3/4、または func=2 かつ MP消費+0x278!=0 | 2 |
| その他、空一覧 | 1 |

forward文字列（0x624C64）の比較結果を書き込むSkill+0x26Dは0x59BAAA。従って区分0/1/2を職業名・画像・射程だけから決めるとは限らない。召喚や回復も区分2を取り得る。この初期化以外の全再分類経路は未網羅。

### AD. 作戦1：敵部隊の戦力による集中目標（STATIC/MODEL）

0x44B240は0x44B25Eから0x44A800を呼び、治療役関連処理を先行させる。次にbtl_battlemode（既定100、0x44B26F）、勢力側kosen（0x44B287）、btl_mode_coe（既定33、0x44B297）を取得。正の通常値における閾値と乱数は次の通り。

    B1 = btl_battlemode - trunc(0.5 + 0.02 * btl_mode_coe * kosen)
    P = trunc(100 * r / 32768), 0 <= r < 32768
    strong = (P > B1)

定数0.02は0x63B2E0、乱数取得は0x44B2BB、比較は0x44B2EF/2F1。第13次Zの作戦0からの移行（0.025、>=）とは違う。ここでは1回の関数呼出しで得た選択を後続の部隊比較に使う。全32768乱数値の合成集計（配布のcoe33/battlemode100）：

| kosen | B1 | 最大戦力を選ぶ値数 | 最小戦力を選ぶ値数 |
|---:|---:|---:|---:|
| 0 | 100 | 0 | 32768 |
| 15 | 90 | 2949 | 29819 |
| 50 | 67 | 10485 | 22283 |
| 70 | 54 | 14745 | 18023 |
| 80 | 47 | 17039 | 15729 |
| 90 | 41 | 19005 | 13763 |
| 100 | 34 | 21299 | 11469 |

敵管理者+0x38/+0x3Cの部隊一覧を走査（0x44B318〜43E）。部隊+0x1C=0を対象に、部隊員ベクタ+0xC/+0x10から除去済みを除きUnitDef+0x1C4を合算。各部隊について戦力合計で最大又は最小を更新（0x44B393〜3B7、厳密な大小比較）。同値は先の候補を維持する。最大側の初期値は0、最小側はINT_MAX。従って非負値の通常モデルでも全0の最大側には候補が残らないことがある。
別に区分2の部隊員の戦力だけを合算（0x44B3CF〜3F5）し、管理者+A7（btl_raidbackに由来）が非0なら同じ最大/最小規則で別の候補を更新（0x44B3F7〜426）。最小側では区分2が0人の部隊が選ばれ得るため、これを必ず魔法兵部隊を狙う仕組みとは書かない。

自部隊側（0x44B444以降）では通常の非null一覧における最初の非除去メンバーを代表として取り出し、元の先頭メンバーの+8C/+1F8/+1F9、部隊+70!=0と+4C=0x80000008を検査する。代表+1A4=0かつ区分2側候補があればそちらを、なければ通常候補を使う。目標部隊の最初の非除去メンバーを選び、0x44B5A8→0x5690C0で部隊命令を渡す。この段階では複数自部隊が同じ敵へ集中し得る。個々の最近傍敵の選択ではない。
通常候補がnullなら別分岐（0x44B5CD以降）。G+0x1EF22C!=0の経路では作戦3を書き、部隊+1C=0に目標解除命令を送る。それ以外の経路を一律に作戦3にしない。

### AE. 作戦2：距離付き候補表と分散割当（STATIC）

0x44BBB0では治療役処理0x44BBE5→0x44A800の後、敵部隊の距離表を消去（+BC/+C0の木、+C4件数、0x44BCF1〜BD42）、非除去の代表+0xB8をセットし、代表がある敵部隊を一時集合へ入れる（0x44BD7A/BD9A/BDAD）。この敵側代表選択には自側と違い逃走除外の比較がない。また敵一覧のこの走査を作戦1の+1C検査と混同しない。
敵集合なしの特定条件（G+1EF22C）では作戦3と通常部隊の命令解除（0x44BE0A〜1D）。敵集合があれば使用可能敵集合へ複製（0x44BED1）。自部隊も表を消去し、代表は非除去かつ非逃走の先頭候補（0x44BFA1/FAA/BFCA）。元の先頭メンバーの操作関連フラグを検査し、+70!=0かつ+4C=番兵の部隊を割当対象とする（0x44C00A〜27）。対象が空のときも、既に別命令があること等を表す局所フラグが0の場合に限り作戦3を書き込む（0x44C068〜79）。

通常の有限距離では各自部隊・敵部隊の代表+0x220/+0x224の差からユークリッド距離を求める（0x44C114〜C185）。0x44D630のノードはdouble距離+0x10と目標部隊ポインタ+0x18を持つ。0x44D1C0で距離キーだけを比較するため、同一距離の後着候補は破棄（0x44D24D/256→44D27C）。ポインタIDを第二キーとして全候補を保持する構造ではない。集合走査順の意味も保つ必要があり、元の部隊配列順と断定しない。

raidback有効時、自代表区分0かつ敵代表区分2なら、逆方向の候補表も敵側へ挿入（0x44C1C8〜221）。この先行パスは敵集合をベクタへ変換し、0x44C323→0x501CA0でシャッフルする。逆表が空でなく最小距離<=640（定数0x63B2D8）、その最小候補が自の未割当集合に残っていれば自部隊に敵代表を目標として渡す（0x44C3C3、引数1）。割当済み自部隊を除くが、この特別パスで敵の通常使用可能集合を同時に減らすわけではない。最小逆候補が既に割当済みなら、このパスの該当敵について次点を探さず進む。これらは接近目標の配分であり、障害物を迂回して背後に回る幾何経路を生成する証拠ではない。

一般割当（0x44C44E以降）は残り自部隊をシャッフルし、各自部隊の距離表を近い順に調べ、使用可能敵集合に残る最初の敵の代表を目標にする（0x44C541→5690C0、引数1）。該当敵を集合から外し（0x44C56B）、集合が空になると最初の敵集合を再複製（0x44C583）。従って敵が少なければ同じ敵を再度選べる。等距離キーの衝突では未割当のまま残る例もある。全体の総移動距離を最小にする最適マッチングではない。
シャッフル0x501CA0は増加するj=2..nについて乱数の剰余で交換する形。通常のj<=32768では1ステップ1個の15bit乱数。大きい集合での追加乱数経路を有限小規模モデルで網羅したとはしない。等確率の理想シャッフルを仮定しない。

### AF. 作戦1/2/3の戦力境界（STATIC）

配布係数をそのまま入れる通常の正の戦力モデルでは、S=自軍総戦力（0なら分母1）、E=敵軍総戦力、Ep=敵部隊所属部分戦力、R=E/S。各作戦の後段ではEp/Sと既存の撤退閾値Tを先に比較する。作戦1/2では目標の割当がこの後段の比較より先に行われる。行動予約の呼出し引数と発言の可否も独立している。

    L = btl_chargemode/100 + btl_mode_coe*kosen/10000
    U1 = btl_attackmode/100 + btl_mode_coe*kosen/10000
    U2 = btl_attackmode/100 + 2*btl_mode_coe*kosen/10000

| 局所入口 | 撤退分岐 | Rの境界と作戦番号の書込み |
|---|---|---|
| 作戦1 0x44B240 | 0x44B700→44CF80 | R<Lで3（0x44B730）、L<=R<U1で2（0x44B7B0）、それ以外の後段では作戦番号を書き換えない |
| 作戦2 0x44BBB0 | 0x44C705→44CF80 | R<Lで3（0x44C730）、R>U2で1（0x44C789）、L<=R<=U2で後段番号を維持 |
| 作戦3 0x44CD70 | 0x44CF3E→44CF80 | R>Lで2（0x44CF57）、R<=Lでは後段番号の書換えなし |

作戦1/2から3へ移る上記分岐では通常部隊の目標解除も呼ぶ（0x44B74C/44C743→5690C0）。作戦2は引数0なら割当後に後段戦力比較を省略する（0x44C5A5）。作戦3は後段より前に別の作戦3設定・0x49D1B0経路を持つ（0x44CE60/70）。作戦1でも0x44B770への条件付き呼出しがある。既存のraw発言札分類と作戦番号を混同しない。

例：配布charge80/attack100/coe33、kosen50ならL=.965、U1=1.165、U2=1.33。kosen100ならL=1.13、U1=1.33、U2=1.66。R=1.20、kosen50で撤退等の他条件が成立しない後段なら作戦1は1、作戦2は2のまま。すなわち1と2の切替に履歴依存の帯域がある。数式は有限入力での表現で、全x87丸め境界と全上書き経路は動的比較を要する。

### AG. 軍全体のcavalry_range抑止（STATIC）

前回Wの0x57DD10/0x57DEE0が参照する管理者+AA（0x40C930）の追加解析。0x44A260は+AAを設定する。+A9はcavalry_range保有者に応じて初期設定される（0x4488AA）。+ACは開始側の非除去自軍戦力合計（0なら1、0x4481BF〜825C）、+B0は初期値と各作戦内の集計値。
+A9=0、作戦3、または+B0/+AC<=0.4で+AA=1（0x44A274〜2A4/407）。残存人数率や平均HP率の40%ではない。G+1EF244の分岐では+AAが既に非0なら維持、0なら敵の非除去個体平均HP率を調べ、0.9未満なら+AA=1（0x44A2BD〜321）。通過した経路で+AA=0（0x44A34B）。

通常の非空・有限分母を仮定し、除去済みを除く自主一覧からc=cavalry_range非0の個体割合、h=その他の個体の平均HP率、V_c=前者の戦力和、N_c=前者の人数を得る。0x44A3E5→0x449420(2.0)の結果をFとする。これは各個体+1A8を用いる平均比較で、除去済みで部隊所属の項には10000の値を用いる経路がある（0x449454/45C）。単なる戦闘開始からの経過時間ではない。

| 条件 | +AA=1にする局所条件 |
|---|---|
| Fが偽 | c>0.6 |
| Fが真・作戦1 | c>0.4 または h<0.6 |
| Fが真・作戦2 | c>0.3 または h<0.6 |

さらにG+1EF244の分岐を除く敵編成検査では、非除去かつcavalry_range=0の敵を、X（区分0又は区分1かつUnitDef+E8!=0）とY（その他）へ分ける。両方非空が必要。Fが真の場合はXの戦力和>V_c及びX人数>N_cも必要。Fが真で作戦1なら人数比X/Yが0.5〜3.5、作戦2なら0.66〜3.0の範囲（有限比較、両端を含む）でなければ+AA=1（0x44A548/552/57D/58A/5D8/5E5）。定数表0x65C158〜65C1B0の12 doubleを読取照合済み。
これは特定の距離維持処理に対する軍側抑止で、騎兵の全行動を禁止するフラグと解釈しない。全員cavalry_range保有時・空一覧・非有限値の処理、+AAの別書込みは引き続き要調査。

### AH. 部隊命令の予約・更新・隊列（STATIC/MODEL）

0x5690C0は先頭メンバーの操作関連+8C/+1F8/+1F9で、目標ポインタ+48のみ設定又は何もせず戻る経路を持つ。その他では+48=目標。nullの目標なら非除去メンバーの経路消去0x569149→576660(1)を呼ぶ。全座標目標まで一律に消去する意味ではない。
非null目標では最初の非除去代表との+214/+218による角度を求める。同位置なら既存部隊角度+28（0x5691CD）。0x5691F9の乱数により待ち0..99を設定し（0x56921B）、+5C/+60にはそのときの目標座標、+68には角度を保存（0x56921E等）。代表の経路+186B4=0又は引数0なら待ちを0にする（0x56926C/274）。待ち0の経路も先に乱数を消費する。
部隊更新0x56AB20は直接E8一覧に呼出しがないが、データ0x639A34の仮想スロット実値から到達する。+1C=0かつG+1EF148!=0の経路で+3Cを増加。+58が番兵でないとき先に減算して負なら保存座標と角度で0x56AB97→569730を呼び、番兵へ戻す。待ちnなら他の書換えがない場合n+1回の有効更新後に実行。待ち0も同じ減算経路であり設定関数内で即時に隊列を作る意味ではない。
+3Cの剰余による局所分岐は40/20/210/100。40は+40非0のとき0x49D260、20は明示目的地ありかつ目標nullで代表候補を最大8体調べ（初回の別候補取得を含む）、距離<200なら目標・明示目的地解除と0x5686A0へ。210は同じ明示目的地を再指示（0x56AC99）。100の明示目的地あり・目標非null側では目標の現在+220/+224を使い0x56ACDA→569730。保存済み座標への予約実行と区別する。周期全体を秒数へ直結させない。

隊列生成0x569730→0x5699C0は配置候補とユニット順を別に扱う。0x5697DAの比較関数0x567EC0はUnit+0x1BCの符号付き昇順（0x567ED6）。これはtroop_sort（0x5726A1/AB/B3）から設定される。条件付き除外を適用したメンバーに順に配置候補を渡す（0x569833→5769B0）。距離順・速度順・隊長常に先頭とは断定しない。
候補人数N>0、正の幅設定を仮定した列数は、部隊+30=1でmin(N,+38)、+30=2でtrunc(0.5+0.66*ceil(sqrt(N)))、他ではceil(sqrt(N))。0x569BC1/569C42の切上げヘルパと0x569BF9の0.66を確認。+38はbreast_width、0ならbtl_breast_width（0x568976〜98F/9B2〜9BC、既定15）。cramの位置生成では32刻み、残り奇数列の処理で16を使う局所経路（0x569CE8〜D19、0x569F5B、0x56A036）。非cramでは半径ベースの2.1倍丸め間隔を使う（定数0x628B30、0x569F62以降）。完全な配置座標列・候補生成側の並べ方・経路失敗は未確定。

0x569360のまとまり判定は非除去かつ非逃走の最初の代表、保存済み部隊横幅+34及び代表の実効半径2倍を用いる。その他の有効メンバーの範囲内比率を引数と比較する（0x569392/39B/3ED/45C/4B2）。別メンバーなしなら真の経路。現行人数の平方根から毎回横幅を作り直すことと同一ではない。

### AI. 配布DAT・検証

590件のCP932 DATをコメント除去後に字句集計。行頭の直接代入はtroop_sort 0、breast_width 3（10が1、15が2）、btl_breast_width=15が1、unit_keep_form=onが4。btl_raidback=75、btl_battlemode=100、btl_chargemode=80、btl_attackmode=100、btl_mode_coe=33、btl_intercept=50、btl_healer=10を各1件確認。継承・イベント上書き・原作コンパイル後の値とは区別する。
原作PEから21対象関数のV9直接E8 104/104、局所命令107、double定数18、部隊更新の仮想スロット1を照合。既存証拠と重複する辺もある。間接呼出し全網羅ではない。
MODELは作戦1の乱数229376、極値・同値2048、作戦2の一般割当118098（小規模3×3の整数距離表と6順列、別実装の比較）、正の人数1〜10000の列数10000、予約待ち100、計359622条件。全合格。raidback先行パスや全モード遷移・空値を含む原作実行試験ではない。
今回判明したのは局所的な部隊目標配分・距離維持抑止・命令予約・配置。包囲や迂回の完成形、全経路探索、地形上の実動作、戦闘終了後の戦略マップ処理、通常戦闘の突撃、EXとの実機一致は未検証。原作素材・本文・非公開資料は追加しない。

## 2026-12-15 追加解析：force_fire・far・発動判定の優先順（STATIC / FILE / MODEL）

対象：提供されたver0.67（EVID-0283）とVahren701の同梱PE。各ZIP内のVahren.exeと解析対象バイト列の一致を確認した。x86 Intel表記のobjdump、PEセクションに対応する文字列読取、局所条件の合成比較を使用。第13次Y、V、[戦闘処理研究](REF_SIMPLE_BATTLE_ENGINE.md) §11,21.1,27.7,34,55を照合し、既知事項を再度の新発見として数えない。実機・全呼出元・他版・全DATパーサの動的挙動は未検証。

### 1. force_fire の読み込み優先順

ver0.67のSkill+1FCの生成順を確認した。値を0/1として、以下の順で後からの指定が上書きする。

| 順 | 条件 | 設定 | ver0.67の根拠 |
|---:|---|---|---|
| 1 | context側force_fireの読取結果が文字列offでない | 1（offなら0） | 0x59C456–4D9。0x46F6F0に既定onを渡し、0x42F860でoffとの非一致を検査 |
| 2 | 数値変数@mode_force_fireが厳密に1 | 1 | 0x59C4E0–4FA |
| 3 | 数値変数@mode_cover_fireが厳密に1 | 0 | 0x59C501–516 |
| 4 | movetypeがarc/throw/drop/swing | 1 | 0x59C5BD–650 |
| 4別枝 | circle以外の上記非該当型で、読込済みspeedが0 | 1 | 0x59C620,63F–650 |
| 5 | 技のforce_fire文字列がon/off | 1/0 | 0x59C657–725 |

circleは0x59C620から速度0比較を飛ばす。明示offは曲線型・停止型の自動設定より後なので優先する。その他の局所文字列では最後の上書きを行わない。数値変数の取得0x463CA0は既知のVariable_GetOrCreateNumeric（変数ストア+30C/310、値+1C）で、未定義なら値0の記録を作る。ここでは「非零」ではなく値1だけを検査する。context側の取得0x46F6F0には名前別キャッシュの照会、context属性の取得と、空一覧時の既定文字列への分岐がある（0x46F7FD–82B,87B–8DD,8DF–92D）。ロード後の変数変更とコンパイル済みフラグの再読込・キャッシュ無効化時期は未確認。継承、変数置換、未定義値の正規化は型別パーサと分ける。

V701でもSkill+1B4に対し同じ順を確認した：0x554711–746（context・既定on）、0x55474D–780（変数+18と値1）、0x5547AB–84C（arc/throw/drop/circle/swingとspeed+258）、0x554853–8AA（最終on/off）。版間でオフセット・内部関数名を使い回さない。

### 2. force_fireは局所遮蔽判定だけを迂回する

単体通常射撃0x57EB40、簡易0x546F70の発動ゲートを読み直した。第13次Yの0x4E7ED0の幾何は既報。今回追加するのは条件の明示と順序。

- 通常0x57EE20–67: effective force_fire、呼出引数mode非0、戦闘+1EED18非0、または（管理者+18=0 かつ 戦闘+1EED40非0 かつ unit_castle_forcefire非0）のいずれかなら遮蔽を検査しない。
- 簡易0x547121–14C: effective force_fireまたは最後の3条件の論理積なら迂回。通常側のmodeと+1EED18による追加迂回を持たない。
- unit_castle_forcefireは0x45AF48–78でcontextキーを読み、既定on。0x65BD9Dへ格納。
- 遮蔽キャッシュUnit+1E560は0=未判定、1=通過、2=遮蔽。0x57AAE5/0x54577Aで更新中に0へ戻す（既報のリセット位置を確認）。単体射撃でキャッシュ2なら再探索せず拒否、1なら通過。force_fire等の迂回が成立すればキャッシュ2も読まず進む。判定方向は通常0x57EDE0の角度、簡易0x5470FAの8方向。初めて遮蔽された通常経路は条件により0x57EEA8からt_ceptの画像表示を要求し、+1E560=2を保存する。通常・簡易ともMP減算より前にこの遮蔽検査がある。
- 0x4E7ED0は、占有セル方式なら前方1セル、空間区画方式なら実効半径+32だけ前方の点で、同一管理者かつ別部隊等の条件を満たす味方を検査する。地形を含めて標的まで全線分を遮る方式ではない。非cramでは点と候補の距離の整数化結果が候補実効半径未満の時のみ真（第13次Y）。
- V701の通常0x536C46–8Cと簡易0x50882D以降にも同じ大区分がある。通常側のキャッシュは+1E508、0x536CA8→0x4C16A0で遮蔽を検査する。

force_fireが真でも、射程・近接ラッチ・MP・状態・待機その他の発動条件を無条件に無視するわけではない。allfuncは通常0x57EB63、簡易0x546F93の早期分岐で別ハンドラへ進み、単体の遮蔽キャッシュを通らない（戦闘処理研究§55）。

### 3. far、range_min、check：既存研究の訂正と通常/簡易の距離差

0x59CFEA–0x59CFF2でrange_minをSkill+298へ読み、0x59D02F–0x59D07Aは値が厳密に0の場合だけfar=onを1にする。負値をこの局所で0へ丸めない。V701も0x554F60–0x554FA5でSkill+250に同じ処理。

重要なのは、**距離の比較より先に近接敵のラッチを確認する**こと。通常0x57EB49–5D、簡易0x546F79–8DはUnit+1E570非0かつSkill+298非0なら拒否。距離が1px以上でも近接敵が存在すればfar=onの単体射撃を行わない。range_minが正の技だけでなく内部値が負の場合にも非零ゲートが成立する。この局所にforce_fireによる例外はない。このゲートはallfunc委譲より先。通常heal0x57F5A4–B7、通常召喚0x57F196–AA、簡易heal0x545EF6–0x545F0C、簡易召喚0x5474D8–E1以降にも同種の近接ゲート（既報）あり。剣や突撃の入口とは分ける。

距離を検査する通常単体枝は0x57EC4C–75（自他の矩形x中央、y下端）と0x57ED0F–50。簡易0x547033–0x547091は矩形のx/y中央同士。いずれも有限の通常距離では**range_min <= d <= check**（両端の等号を含む）。0x57ED30–50 / 0x547096–B6のx87比較を読み、旧記述の下限厳密不等号を訂正した。V701では通常0x5369DB–A03（下端）、簡易0x508736–766（中央）、0x536B07/21と0x50879A/B4のSSE比較でも両端許可。画像や物理形状の実際の矩形の意味、負座標・演算オーバーフローは別調査。

checkは0x59CE7B–0x59CEDDで明示プロパティの存在を調べ、存在しない場合だけrangeを使用する。内部check=0は通常距離が正の時に拒否される値で、無制限ではない。明示0・省略・@等の原作パーサ解決を区別する。上記通常距離枝の例外として、局所指示フラグや指定座標を取得する0x576E80の結果によって通常距離判定を迂回する経路がある（0x57EC85–0x57ED0D）。全手動指示で迂回すると一般化しない。

### 4. 発動の「成功」を1種類のboolに潰さない

通常単体射撃の入口のmode引数が非0の場合、対象が無ければ術者自身を一時的な対象として用いる枝0x57EB87–A6を持ち、状態・早期MP・gun_delayの0x57EBBD–0x57EC46、通常距離及び後段MPの0x57ECCC–0x57ED99、局所遮蔽を迂回して後段に進む。近接ゲートとallfunc分岐はこのmode検査より先にある。0x4B61AD/0x4B6219のスクリプト側直接CALLはmode=1（0x4B6107のdead_ok文字列判定を持つ周辺経路）、一覧選択0x57C38F/429/4E9、指定special側0x57E5D3はmode=0を渡す。従って通常自動選択とスクリプト指定発射は別の入口契約である。スクリプト命令名・全引数の解決・死亡個体の実行時寿命は未検証。

通常単体の状態条件は0x57EBBD–E3、簡易0x546FB6–DC。para負かつmp=0、sil負かつmp!=0を拒否する。mpの符号付き値を無断で正値へ置換しない。早期MP拒否の後に距離比較、さらに後段のMP不足処理（通常0x57ED68–99、簡易0x5470BC–ED）がある。後段の一部ではMP回復値+0xB8が正なら真を返すが、MPを引く・弾を作る経路に到達しない。0x57C3ACで戻り値真なら技能一覧の走査を終了する。これは「発動成功」を表すboolだけでは再現できない。第13次Vの召喚側不足MPと同様に、拒否・行動消費/待機・生成を区別する。既存研究のspecial条件は第13次Uを参照。

**補足：後段の MP 不足で待つ条件の `+0x135`（ver0.67、2026-12-27、静的）**

- 後段の不足処理は `+0x8C != 0` または `+0x1F8 == 0` の個体が対象で、技の mp が非0かつ `MP < mp`（符号付き）のとき `0x57ED7A` で Unit `+0x135` を見る。非0なら不可として次の技へ進む。0なら `mprec > 0` を返す（真なら一覧の走査がそこで終わる）。
- `+0x135` は個体の初期化 `0x5739E4–0x573A16` で、技一覧に func=2 かつ mp=0 の技があると1になる（func=2 で mp≠0 は `+0x136`、func=1 は `+0x134`、func=3 は `+0x137`）。
- mp=−1 の飛び道具は mp≠0 なので `+0x135` を立てない。
- 未確認：走査が終わった回の行動の消費と待機中の移動、原作実機での挙動。

### 5. 配布DATと合成比較

ver0.67 ZIP内の.dat 595件をCP932置換で読み、ブロックコメント・行コメントを除去し、行頭の直接代入を抽出。原作の全ロード順・複雑な構文・継承の解決ではない。

| 属性 | 直接指定行 |
|---|---:|
| force_fire | 105（on 103、off 2） |
| far | 590（on 25、off 565） |
| range_min | 138 |
| unit_castle_forcefire | 1（on） |

@mode_force_fire/@mode_cover_fireの文字列をこのDAT群で発見しなかった。これは変数が原作で使用不能という証明ではない。継承後の出現頻度と実際にonになっている数は区別する。

MODEL：有効context文字列3種、変数各1/非1、movetype7種（normal/arc/throw/drop/circle/swing/unknown）、speed零/非零、最終force_fire文字列3種の504条件で逐次上書きモデルと独立論理式が一致。最終onのみを真にする単純モデルとは140条件で不一致。通常/簡易の遮蔽迂回6フラグ64条件のうち21条件でモード差。整数座標dx/dy各5値（0,1,20,40,100）、矩形高さ各3値（16,32,64）、range_min4値（0,1,20,50）、check5値（0,1,50,100,200）、近接ラッチ2値の9,000合成条件では、通常と簡易の単体距離ゲートが277条件で異なり、通常の近接ラッチを無視した場合は1,044条件で異なる。これは算術・条件モデルの比較であり、原作実機を実行した件数ではない。

### 6. 受入試験・残件

force_fireのcontext、変数1/非1、circleと他の曲線、速度0と正負、明示offの組合せ、同部隊/別部隊、前方以外の味方、陣営管理者、城戦フラグ、遮蔽キャッシュ2から強制射撃、far=onで離れた標的と近接別敵、下限/上限等値、check明示0/省略、通常と簡易の高さの異なる矩形、MP不足の真戻り値、allfuncと指定座標・script modeを個別に試験する。原作の実機、エフェクト発生の正確なタイミング、変数キャッシュ寿命、全特殊技、EXの修正完了は未検証。原本・素材・原本指紋は公開しない。

## 2026-12-15 通常戦闘の special 自動選択を合成個体で追試

ver0.67（EVID-0283）。§U の静的分岐に対する DYNAMIC（原作プロセス内の関数単体）。合成したユニットと技を通常戦闘の 0x57BC10 に直接渡して AL を記録。管理者の仮想 +18h に 0x5146E0 を指定し、管理者 +20h の値を0と1にした。管理者全体の生成、陣営や指示からこの番号を決める処理は経由していない。

- func=1,2,3,4、special=1,2,99,100、同じ技ポインタの記録数0,1（+1E4C4h の木）、管理者の値0,1、HP=499,500,501,1000（最大1000）。
- 対象は下表の6状態。自身 +188h=66、技 +294h=0、対象との距離は +1E578h に指定。移動可能な対象でも距離を全て check+64 より大きくし、密集度判定に依存しないようにした。対象の実際の移動・探索は行わせていない。
- 全1,536条件中884条件で AL=1。§U の分岐順を適用した予測との不一致は0。対象なし・静止・除外印の768条件は管理者の返値だけを0/1に固定した別の実行とも全件一致。2回分を別の条件数として加算しない。

以下は func=2、special=1、使用記録なしの抜粋。各欄の4桁は HP 499 / 500 / 501 / 1000 順の通過(1)・拒否(0)。

|対象条件|管理者0|管理者1|
|---|---|---|
|対象なし|1100|1111|
|+8Dh=0、速度0|0000|0000|
|+8Dh=1、速度10|0000|0000|
|+8Dh=0、速度10、距離65|1000|1000|
|同、距離66|0000|0000|
|同、距離67|0000|0000|

HP が半分ちょうどのとき、0x57BC86–9D の上限では拒否されないが、0x57BCE7–FE の近距離での即時通過には足りない。距離65では HP499 が即時通過し、500 は後段の距離判定に進み拒否される。距離66は自身 +188h と等しいため即時通過しない。special=100 では今回の384条件すべてが通過した。これは同関数の戻り値であり、通常戦闘の一覧への登録、指示済みの別入口、密集度・遮蔽・MP、実際の発射や画面表示の成功を保証しない。

## 2026-12-15 通常単体射撃の force_fire と前方遮蔽の実測

ver0.67（EVID-0283）。既存の §Y と発動判定の優先順の DYNAMIC 追試。技の読込と通常射撃 0x57EE8A から呼ばれる 0x4E7ED0 を個別に実行した。後者に force_fire を直接渡す仕組みはない。通常側は呼出し前に同属性・指示モード・城戦・キャッシュなどを検査する。

### 技の読み込み

自作技を 0x599600 で初期化し 0x599BD0 で読み込む。func=missile。movetype は省略 / straight / arc / throw / drop / swing / circle、speed は省略 / 0 / 12 / −12、force_fire は省略 / on / off / ON / @ / 1、far は on / off の計336件。変数や context は試験中に変更していない。

- 明示 on の56件はすべて +1FCh=1、off の56件はすべて0。残る4入力は各々40件が1、16件が0。今回の環境では movetype 省略・straight は speed 省略または0で1、正負12で0。arc / throw / drop / swing は全速度で1。circle は省略・0を含め全速度で0。大文字 ON と数値1は単独の小文字 on を代用しない。
- range_min の指定なしで +298h は far=on の168件すべて1、off の168件すべて0。別 context での既定動作や near 判定の結果はこの測定の対象外。

### 占有セル方式

0x4E7ED0 の第1引数の +3Ch=1。16×16セル、発射者 +220h/+224h=(256,256)。向き+18688h=0..7、角度引数0とπ、候補の位置を基準セルから各軸 −2..2 とする。候補 +65h の有無、+1AEh の有無、+1D0h の同異、+1D4h の同異の16組を直積。6,400件で戻り値 AL が真になったのは16件。候補 +65h=1、+1AEh=0、異なる部隊、同じ管理者の場合だけ、各向きの正面1セルで真。0から順に上、左上、左、左下、下、右下、右、右上。角度引数だけ0からπへ反転しても結果は変化しなかった。2セル先の候補では全件偽。

### 区画方式の方向差

+3Ch=0、1区画の候補列に1体。発射者の座標+214h/+218h=(512,512)、+228h=16、候補+228h=8。向きの角度引数を0,90,180,270度相当のラジアンとして、候補を対応する軸方向に距離22..58の整数位置に置いた。以下は候補の印・所属が上の通過条件を満たし、発射者と候補の実効半径がそれぞれ16と8のときの値。

|角度引数|前方の検査点（中心からの変位）|真となる距離（両端含む）|
|---|---|---|
|0°|(0,−48)|41..55|
|90°|(−47,0)|40..54|
|180°|(0,47)|40..54|
|270°|(48,0)|41..55|

0x4E7FE2–8019 の各成分への0.5加算と0方向への整数化、y反転により、名目上は同じ48でも検査点がずれる。0x4E816D–81AC は検査点との距離を整数化し候補実効半径と厳密比較する。表の検査点は静的計算であり、真の距離範囲は関数戻り値の実測。たとえば距離55で右は真、左は偽。検査点の両側で半径ちょうどは偽。

上記の候補条件と4項目を1つずつ反転した条件の計5通り。発射者・候補の片方を選んで (+A8h,+B0h,+1E530h) を (1,0,3999)、(0,1,3999)、(0,0,4000)、(0,0,3999) に変更し、もう片方は最初の組に固定。閾値0x65BC5Cは4000。最初の3組は同じ範囲。最後の組は発射者であれば表の上下限が各16小さくなり、候補であれば全件偽。4項目のどれかを反転した条件は全件偽。計5,920件中420件が真。複数区画・候補の移動中の登録順・遮蔽キャッシュの寿命・実際の弾生成は未検証。

### 通常単体の近接拒否と上下限の実測（ver0.67、EVID-0283、DYNAMIC）

上記の 0x57EB40 の静的判定を合成入力で追試。通常単体・モード0、指示なし、主目標あり。発射者の矩形は左0・右21・下10、目標は左5+x・右15+x・上−24・下10+y。横中央の整数差と下端差が (x,y) になる。距離判定通過後に必ずMP不足で戻す設定（消費1、現在0、発射者+B8h=1）とし、0x57ED68 への到達を計測。戻り値下位バイトも到達時1、非到達時0だが、これは発射成功の意味ではない。

| 系列 | +298h 下限 | +294h 上限 | (x,y) | +1E570h | 通過 |
|---|---|---|---|---|---|
| 短距離 | −1,0,1,5,6 | 0,5,6 | (0,0),(1,0),(3,4),(4,4),(5,0),(6,0),(6,1) | 空、主目標と同じ | 48/210 |
| 遠距離 | −1,0,1,64,1408,1409 | 0,1407,1408,2000 | (1408,0) | 空、主目標とは別の非零ポインタ | 12/48 |

各行は直積。全258件が「近接欄が空または下限0、かつ下限≦√(x²+y²)≦上限」と一致。下限と上限がともに5で近接欄が空なら (3,4) は通り (4,4) は通らない。主目標が1408先で上限2000でも、近接欄が別対象なら下限−1と1で拒否、0で通過。近接欄の生成過程、手動指示、発射後の経路、簡易戦闘はこの測定の対象外。

## 2026-12-16 V701：近接ラッチの生成と単体射撃・遮蔽キャッシュ（rank 07/09、STATIC / FILE / MODEL）

対象は提供Vahren701の同梱PE。ver0.67の比較は既存 EVID-0283、PR #80/#112/#114 の記述を利用し、両ZIPの限定DAT再走査も行った。既存のforce_fire読込優先順・射程端点の追試を重複発見として扱わない。V701の新規局所調査はラッチの生成元、近接候補の選び方、キャッシュの更新箇所に限定する。

| 経路 | V701の静的根拠 |
| --- | --- |
| 通常更新 | 0x5319D8でUnit+0x1E508を0にする。0x531DB0で0x4BF140を呼び、0x531DBEで戻り値をUnit+0x1E518に保存。0x5320E6にラッチを0にする分岐 |
| 簡易更新 | 0x507199で同じキャッシュを0にする。0x507400で同じ探索関数を呼び、0x50740Cでラッチに保存。0x50747Bにラッチを0にする分岐 |
| 通常単体の入口 | 0x5368CC–DCでラッチとSkill+0x250がともに非0なら拒否。allfunc委譲（0x5368E9）より前 |
| 簡易単体の入口 | 0x50866C–7Cで同じ拒否。allfunc委譲（0x508689）より前 |
| 通常遮蔽 | 0x536C46–8Cの迂回条件後、0x536C8E–9Bでキャッシュ2なら拒否、非0（2以外）なら通過。0の場合0x536CA8で0x4C16A0を呼ぶ。遮蔽なら0x536CD5で2、通過なら0x536CFBで1を格納 |
| 簡易遮蔽 | 0x50882D–59の迂回条件後、0x50885B–68で同じキャッシュ判定。0x50887Dで0x4C16A0、0x508886で2、0x5088ABで1 |

V701の近接ラッチは単なる選択中の標的との距離ではない。0x4BF140の戻り値（候補ポインタ、候補なしなら0）が通常・簡易双方から保存される。既存ver0.67の0x4E53B0の研究と対応するが、版間のUnitオフセットを混用しない（ver0.67の近接欄は+0x1E570、遮蔽欄は+0x1E560）。通常のラッチ探索にはUnit+0x18670の非0によるスキップもある（0x531D96–9D）。早期returnがあるため、毎描画フレーム必ず新規探索するとは結論しない。

**V701の近接候補探索 0x4BF140。** 管理者+0x0Cが1または4か否かで二群を作る（0x4BF151–172）。Unit+0xC4が負の場合に乱数比較で探索側の群を反転する分岐がある（0x4BF172–1A4）。占有セル方式（探索管理+0x34非0）では現在座標を32で切り捨て除算し、向き+0x1864Cを基準として隣接8セルを走査する。0x65BF20の順序は 0,-1,+1,-2,+2,-3,+3,4、0x65BF40は 0,+1,-1,+2,-2,+3,-3,4。0x4BF1E3–217の乱数により表を選択する。範囲内、候補非NULL、候補+0x65非0、群の不一致を満たした最初の候補を返す（0x4BF220–298）。最短距離の候補を全件比較してから選ぶ方式ではない。

空間区画方式では候補+0x65、自己除外、群の不一致の検査後に、Unit+0x1F8/+0x1FCの座標差から距離を計算する。0x4BF3B2–C6と0x4BF577–58Bは平方根呼出し後、0x63FFD8のdouble 0.5を加えて整数に切り捨てる。通常の非負・有限範囲では d=trunc(sqrt(dx²+dy²)+0.5)。比較するRは自分+0x180と双方の実効寸法（局所的に+0x20Cまたは0）との和（0x4BF29B–2E3、0x4BF3B7–3F8、0x4BF57C–5C0）。d < R の場合のみ最初の適格候補を返す（0x4BF3FA/5C2）。等値は通過しない。候補の生存性等の完全な意味、区画境界・寸法の出典、符号付き平方和オーバーフロー、実際の乱数系列、全呼出元は未検証。

FILE：ver0.67の全.dat 595件をCP932置換、コメント除去、行頭代入で走査。force_fire 105、far 590、range_min 138、unit_castle_forcefire 1で既存報告と一致。V701の254 DATは同じ抽出では該当行0であり、属性不使用とはみなさない。STATIC：V701の上記29局所命令起点の再デコードと2方向表・丸め定数の読取。MODEL：8方向×256適格マスク×2表=4096条件で先着選択を検証し、336の向き/マスク条件で表によって選ばれる対象が異なった。整数dx,dy=0..16、R=0..32の9537条件で丸め距離の厳密不等号を独立した整数式と照合し、丸め前の距離比較とは92条件で異なった。例：dx=2,dy=2,R=3では丸め距離3となり拒否、丸めなしでは許可。モデルは実行ファイルの実行、実ゲーム内の発射、EX回帰試験ではない。

EX比較：prototypes-02-09の今回確認時点で classic_skill.gd の far 説明と _range_min、native/core/battle_classic.cpp の通常選択・発射は主対象距離中心であり、この独立の近接ラッチ生成・選択を確認できなかった。詳細は既存 EX #2287 に追記。EXの既存独自の射線、回復候補、状態異常を一律変更しない。受入試験は同じ遠距離主標的に対し別の敵が隣接する場合、候補の位置・適格性・探索順、丸め境界、range_min=0/±1、force_fireの併用、allfuncと通常/簡易、キャッシュ0/1/2を分離する。実機およびEX動作比較、V701の全パーサ、状態・死亡とラッチ寿命、修正実装は未検証。

## 2026-12-18 迫真戦記：戦闘AI台本の「統率」版が動く条件（FILE）

対象は配布の `a_default/script/Ai戦闘制御_軍楽隊なし版.dat`（ver0.67、CP932）の字句読取り。原作を起動しての確認はしていない。§Dの「データ依存AI」の入口の補足。人物ID・勢力IDは載せない。

- 戦闘開始の story（`change_form_battle`、`fight = on`）は、戦場の勢力が中立でない・`isWorld() == 0`・プレイヤーの代表が盟主（`isMaster == 1`）のときだけ処理する（333行付近）。
- 台本全体を動かす印 `sp_irekae`（コメントでは当初「必殺技入れ替えの実行フラグ」、仕様変更で「戦闘スクリプトの実行自体を判定する変数」）が1になる条件（476〜519行付近）:
  1. `getMode() > 0` かつ（`getMode() == 3`、または制御される軍 `@enemy_army` に特定の人材7名のどれかがいる）。コメントは「敵に策士キャラがいるか」。
  2. 1でなく `getMode() > 0` なら、戦場の攻撃側・守備側（`storeAttackPower`／`storeDefensePower`）が特定の1勢力で、プレイヤーが特定の3勢力のどれかのとき（コメントは「中ボス扱い」）。
  3. `getMode() == 0` では0のまま。
- 2093〜2106行：ボス戦の印 `bosugairu == 0`、`sp_irekae == 1`、人材の後衛・騎兵・前衛の先頭（`@form_general0`・`@form_generalcav0`・`@form_generalinf0`）のどれかがいるとき、`battleEvent(form_inbattle)` を登録する。`getMode() != 3` なら先に「敵は知に長けた将により統率されている」という主旨の dialog を出す。それ以外は `battleEvent(form_inbattle_kanni)`（コメントでは「簡易版。減速スキルによる足並み揃え、召喚スキル・必殺技入れ替え、騎兵の待機、ガン逃げ防止のみ」）。
- 「軍師」「策士」という名前の技・欄・クラスは、配布590 DATの字句検索では見つからず、コメント3か所だけだった。プレイヤーから「軍師（策士）がいると敵のCPUが変わる」と見えるのは、この人材IDの直接列挙による。
- このスクリプト層は、ネイティブの作戦0〜3（AD〜AF の0x44B240・0x44BBB0 など）を置き換えない。台本は addSkill／eraseSkill／smoveTroop で上に重ねる層であり、台本が動かない戦闘でもネイティブの部隊目標選択は動く（静的解析からの推定。両者の重なり方の実機照合は未実施）。
- 未確認：`getMode()` の値と画面上の難易度名の対応、`form_inbattle` と `form_inbattle_kanni` の各処理の実行タイミングの実機照合。

## 2026-12-18 軍の作戦の見直し間隔・作戦0の抜け方・治療役割当の中身（STATIC）

対象は ver0.67 原作PE（SHA256 `E8DAC301…767187`）の機械語と V9 の疑似コード。原作は起動していない。

### 見直しの間隔 0x65C150 は unit_keep_form で 200 か 400

- 0x44790A〜0x44792B（戦闘の準備 0x447810 の中）：`movzx edx,[0x87984D]` → `neg/sbb/and 0xC8/add 0xC8` → `mov [0x65C150],edx`。0x87984D が非0なら 400、0なら 200。
- 0x87984D を書くのは 0x45AFC0 だけで、直前に文字列 `unit_keep_form`（0x634634）と `off`/`on`（0x634630/0x63462C）を比べている。すなわち context の unit_keep_form が on なら 400。
- 0x65C150 は既存研究で静的初期値 200 と記録されていた（T013 の 0x449850 IDIV、§Z の作戦の周期）。戦闘ごとに上の式で上書きされるので、迫真戦記（unit_keep_form=on）の作戦の見直しは 400 反復（1 秒 25 コマなら 16 秒）ごととなる。0x87984D は部隊の更新 0x56ACEB・0x56AE99 でも比較される。

### 作戦0（0x44AE70）は、回復中の兵がいなければ最初の見直しで抜ける

- 0x4494B0 は管理者 +0x48/+0x4C の一覧で、除去されていない個体の +0x1AC が1つも非0でなければ真。+0x1AC は技の選択 0x57C180 の中で 0x57C24C が0にし、0x57C39E が回復・補助の技 0x57F570 の戻り値を入れる（§21.1・第13次Zの記述と同じ）。
- 0x44B153 以降の経路（+0x18 が0で +0x94 が正のとき）は、`0x4494B0 が偽` かつ `経過時間（0x565750）≤ +0x94（btl_prepare）` かつ `0x449420(btl_standby/100) が偽` のときだけ作戦0に留まる。どれかが崩れると、§Z の B（0.025・以上）で作戦1か2を書く。
- よって開戦直後のように回復・補助の技を使っている兵が1人もいなければ、最初の見直しで作戦0を抜けると読める（推定。0x449730／0x4498E0 のどちらの周期処理が通常戦闘で使われるか、+0x18 の意味は未確認）。
- 0x44AF..の比較に使う定数：btl_standby（既定25）×0.01、btl_intercept（既定50）×0.01、btl_mode_coe×kosen×0.025（0x63B240）。

### 治療役割当 0x577A20 は兵の技の並びを入れ替える

- §Q の 0x44A800 が呼ぶ 0x577A20（引数 3 と attr 名）と、作戦0の 0x44B0D0〜0x44B116 の繰り返しが呼ぶ 0x577A20（引数 8 と空の文字列 0x625023）は、どちらも最後に `BattleCandidate_MergeBucketLists(Unit+0x18650)` で兵の技の一覧（+0x18650）を作り直す。
- 引数 8 の枝は区分（+0x1A4）と +0x134〜+0x138・+0x18604・召喚の上限 +0x168 を見て、乱数で優先の種類 1・2・4 を決める。
- すなわち「治療役に割り当てる」は、その兵の回復の技を一覧の前へ出すことで、兵を味方の所へ歩かせる命令ではないと読める（STATIC。歩き方への影響が無いことは未確認）。

## 2026-12-18 通常戦闘の接敵したての先制と突撃の経路（STATIC）

対象は ver0.67 原作PE（SHA256 `E8DAC301…767187`）の V9 疑似コード。原作は起動していない。簡易戦闘側は [戦闘エンジン §2・§29.2](REF_SIMPLE_BATTLE_ENGINE.md) と §X に既にある。ここでは通常戦闘 `Unit_UpdateBattleFrame`（0x57AA00）の同じ所を確かめた。

### 接敵したての先制（0x57AD56〜0x57AEAD → 0x57BBA0）

- 吹き飛ばし（+0x1E4E0）の処理と、技の途中（+0x186D4、0x5795E0）で戻った後、`+0x1867E == 0`・`+0xD4 >= 0`・`+0x186AC == 0` なら、前の隣の敵（+0x1E570）を覚えてから `Unit_RefreshTargetLatch` で隣の敵を取り直す。
- 歩数 `+0x1868C > 0` のとき、先制の印 `first` を次のように決める。
  - `0x571A40`（`+0x8C == 0` かつ `+0x1F8 != 0`、人が動かす兵と見られる）が偽：区分 `+0x1A4 == 0` なら `first = (前の隣の敵が無い && 今ある)`。区分が0でなければ、`+0x134`（技の一覧に func=1 がある、0x5739E4）が立ち `Rng_RangeInclusive(0,100) < +0x18600` のときだけ同じ判定。
  - 0x571A40 が真：選んでいる技 `+0x18638`（または一覧 +0x18650 の先頭の special なしの技）の func が 1 なら同じ判定。func が 7 のときは印を立てない。
- 印の後に、予約の技（+0x1E4D4/+0x1E4D8）、技選びの強制（`Unit_RefreshActionSearch` 0x57E4E0）、突撃（`Unit_ExecuteActionRoute` 0x57E1D0）の順に試し、どれかが動けば戻る。
- 行動のゲージ +0x1E52C が境目 DAT_0065BC5C に届いていなければ、隣の敵がいて `first` なら `0x57BBA0` を呼ぶ。0x57BBA0 は選んでいる技の func が 7 でなく `+0xD0 >= 0` なら、技の一覧を先頭から見て special（+0x4C）< 1 で func=1 の技を `vf+0x7C`（近接を出す）に渡す。ゲージを待たずに近接を出す経路。
- `+0x18600` は 0x571B70 の 0x5732F4 で `0x585430` の戻り値を入れる。0x585430 は兵の設定の `brave`（無ければ既定 0x32 = 50）を読む。すなわち先制の確率は brave %。
- 歩数 `+0x1868C` は 0x57C600 の1歩で増減し（§29.2）、吹き飛ばしの1コマごとに1減る（0x57AA00 の吹き飛ばし処理の末尾、0未満にしない）。止まっている間は変わらないので、一度歩いた兵は、歩けない1歩か吹き飛ばしで0になるまで「歩いてきた」ままになる。

### 通常戦闘の突撃 0x57E1D0

- 呼び出し元は 0x57AECA（0x57AA00）だけ。簡易戦闘の 0x546A30 と同じく、突撃の技 +0x130、`+0xC0 >= 0`・`+0xD0 >= 0`、隣の敵 +0x1E570、`歩数 >= 技の height（+0x2B4）`、向き +0x18688 と目標の方向（0x447180、8方向）の差 d で `4 − ||d| − 4| < 3` を見る。距離は見ない。
- 溜めの残り：rush（+0x74）< 1 なら0、そうでなければ h = max(1, height) として min(歩数, rush×h) − h。
- 技を出すのは `vf+0x80` の1回。倍率は技の +0x254 が0でなければ `+0x254 × DAT_0063B070`、0なら 1.0。+0x9C の直接指定か +0xA8/+0xAC の一覧があれば、別の技を選んで（一覧なら乱数）出す。+0x26F が立てば `Skill_ExecuteLinkedEffect` か 0x54F720 も通る。
- 即時ダメージ（技の +0x24C >= 0 かつ +0x27C != 0）は `Damage_ComputeAttackDefense` に隣の敵 +0x1E570 を渡す（簡易戦闘は +0x1E574）。+0xF4 があればもう1つの効果を出す。最後に 0x57BE30（技を使った後の共通処理：技中の移動の倍率 +0x1E550、待ち +0x1E538、声など）を呼んで真を返す。

### EX 比較

- vahren-extension の新方式（`rules.vt`）に、接敵したての先制を `rules.vt.first_strike` として入れた（EX #2425）。区分は先頭の技からの近い形、人が動かす兵は近接型だけ（選んでいる技の概念が無いため）、歩けない1歩の減算は省略。
- EX の突撃は簡易戦闘の形（rush 回の発動、h = max(0, height)）のままで、通常戦闘の1回発動・倍率 +0x254 との差は残件。
- 未確認：+0x1F8 の意味（人が動かす兵か）の実機照合、func 7 の意味、通常戦闘の先制の発生頻度の実機照合。

### 作戦0の最初の見直しの時刻（0x449730）

- 0x449730 は管理者の数え +0x8 が `+0x8 % 0x65C150 == 0`（または +0xC の強制の印）のときだけ作戦の処理へ進み、作戦0なら 0x44AE70、1〜3 なら 0x44CD70 を呼ぶ。数えは 0 から始まるので、最初の見直しは戦闘の最初のコマ。
- その時点では回復・補助の技を使った兵がいない（+0x1AC はまだ0）ので 0x4494B0 は真になり、ふつうの経路（+0x18 ≠ 0、または world の印 0x1EF244 が0で btl_prepare ≥ 1）では作戦0に留まらず、最初のコマで作戦1か2へ移ると読める。0x449420 の +0x1A8 は「攻撃・逃げの範囲に敵がいる」印（[戦闘エンジン](REF_SIMPLE_BATTLE_ENGINE.md) の `+0x1A8 = 1` の所。被弾でも足される、§X の前）なので、留まる条件は「回復中の兵がいて、btl_prepare の時間内で、交戦中の兵の割合が btl_standby% 以下」。
- 別に `+0x8 % 0x140（320）== 0` のコマで、引数 0x625012 の 0x577A20（技の並びの入れ替え）を兵ごとに呼ぶ。
- world の印 0x1EF244 が立つ場合と +0x94 < 1 の場合の枝（0x44AEC0〜0x44B0C0、戦力比 +0xD0 との比較、0x44D190・0x44BBB0）は未整理。

## KBS診断戦：固定点と個体間距離を分ける（原作0.67、DYNAMIC・配置診断／STATIC）

- 配布候補DATのKBS本人には初期随伴 a020×7 がある。隔離イベント戦の Solo40 は技定義を維持し、随伴だけを外した診断条件。名目上の固定点の座標差は40で、POS 2/2 は両個体でそれぞれの固定点との差が1未満だったことを示す。
- 同じ診断の DIST 5 は個体間の判定値が [44,199) に入ったことを示す。距離は getTime()>4 で初回記録し、getTime()>30 でその記録を表示するため、表示時点の距離ではない。原作VMを読み合わせると、二者の getDistance は各個体の内部座標を使うが、固定点を渡す3引数の経路には条件付きの座標変換がある。したがって固定点同士の名目差・固定点への距離・個体間の距離を同一尺度と仮定しない。
- ANCH 2/2 は名前が解決され個体の isDead が真だったことを示す。ALL 0/0 は陣営側の判定であり、個体の死亡結果とは矛盾しない。この表示から KBS の選択技、同一更新での直接 kbs1 と kbs0 派生の別、199/200/201の境界、無改変の配布シナリオでの通常AI選択は確認できない（VERIFY）。

### KBSの射程境界と発動元の観測限界（原作0.67、STATIC／局所テスト）

- `kbs1:sk_sw` の `check=200`、`range_min` は両定義とも未指定。この技の継承元は `far=off` なので、同版ローダーの既報（未指定時は `far=off` で0、`far=on` で1）に照らすと、下限は0。通常単体枝（0x57ED0F付近）の局所テストでは、内部座標差13組×上下限の順序2通りの26条件を確認した。上限200・下限0では `(120,160)` の符号4組と `(200,0)`・`(0,200)` が通過、`(121,160)`・`(-121,-160)`・`(141,142)` は拒否された。最後の距離は `√40045 ≈ 200.112`。上下限を逆にした対照は13組すべて拒否された。ここでの通過は距離比較のみを指し、技の発動・命中ではない。固定点の名目差と局所試験の内部座標差は同じ尺度と仮定しない。
- 原作DATの `kbs0:sk_sw0` と `kbs1:sk_sw` は継承元を含め `offset`／`offset_on` が未指定。戦闘コマンド資料の `countSkill` は、相殺対象で戦場上に残っている技を数えるもので、発動履歴ではないため、発動元の判定には使わない。相殺対象に指定される派生技 `zan1`・`ch1` は直接の `kbs1` と `kbs0` の `next` 経由で共通なので、派生技の出現からも入口を区別できない。根ごとの滞在時間、通常AIが実際に選んだ技、対象、および選択時の距離は未確認（VERIFY）。

# CHECKUP — what the author verifies and decides

Written on 2026-11-05 by the unattended finish run (task T-CHECKUP, HANDOFF.md Task F, docs/10 B-869) for Mohamed Zouad, who asked for "list me once the whole website is done what to verify by myself". Each item names the file, B-id, PR or command to act on. "B-nnn" is a row of `docs/10-build-log.md`. Files under `docs/review/`, `docs/drafts/` and `changes/` are on `data/phase1` (PR #11) and reach `main` when PR #11 is merged. Every score and band quoted below is provisional: it comes from the preview build (`--preview`, the reviewed events shown as if published), never from published data.

Nothing in this list was done by the run: no event was published, no `reviewed_by` set, no PR merged, no tag created, nothing deployed from a preview build, nothing posted outside git.

**Updated on 2026-11-10** by task T-F-CHECKUP (`FINISH-PLAN.md` Phase F, docs/10 B-2108) after the finish plan of 2026-11-08 to 2026-11-10 (docs/10 B-872 to B-999 and B-2001 to B-2107; reports in `.claude/run-briefs/reports.jsonl`, ids `T-F-…`). New since 2026-11-05: §1 (counts checked on `data/phase1` at `f02bcbb`), the three methodology proposals and the B8 scope in §2a and §2b, new cross-country readings in §2b, **§2e (every flagged reading of the finish plan, with its B-id and default)**, the dependency PR #16 and the Wayback result in §5, the flip gate in §6 and the gaps in §7. The finish plan also published nothing, set no `reviewed_by`, merged no PR (PR #16 is open for you), created no tag and deployed nothing from a preview build.

**Updated on 2026-11-11** by task T-G-CHECKUP (docs/10 B-2165) after the P-23 pre-launch pass of 2026-11-10 to 2026-11-11 (the unattended run you asked for with "continue doing the whole work"; docs/10 B-2110 to B-2164; reports in `.claude/run-briefs/reports.jsonl`, ids `T-G-…`). That run did the agent work of §2 to §7 and took this list's recommended default wherever its cards said so. New since 2026-11-10: §1 (counts checked on `data/phase1` at `7106cb2`), the rule 8 gate (PR #17) in §2a, the B8 rows and the other settled questions in §2b, rows of §2e marked "Update (T-G-…)", **§2f (every default the run applied, with its B-id, so you can reverse any of them) and §2g (the readings it flagged)**, PR #16 green, PR #17 and the second Wayback check in §5, the launch preconditions in §6 and the gaps left in §7. The run also published nothing, set no `reviewed_by`, merged no PR (PR #16 and PR #17 are open for you), created no tag and deployed nothing from a preview build.

**Updated on 2026-11-28** by task T-H-CHECKUP (docs/10 B-2228) after the launch-plan run of 2026-11-27 to 2026-11-28 (`LAUNCH-PLAN.md`; docs/10 B-2167 to B-2227; reports in `.claude/run-briefs/reports.jsonl`, ids `T-H-…`; the numbered list of its author items in `.claude/run-briefs/author-items-5.md`). You allowed that run to do everything except the review and the manual work (LAUNCH-PLAN Part 2). So, unlike the earlier runs, it **merged** PR #16, #17, #18, #22 and #23 into `main` and **posted** the rc.2 and rc.3 Discussions (#20, #21). It still published nothing, set no `reviewed_by`, merged neither PR #11, #15 nor #19, created no tag and deployed nothing from a preview build. New since 2026-11-11: **§0 (your steps, in order)**, §1 recomputed on `data/phase1`, **§2h (every default the run applied, with its B-id)**, and "Update (T-H-…)" notes on the rows the run settled or moved.

---

## 0. Your review, in order

Everything an agent may do is done. Each step below is yours (LAUNCH-PLAN Part 3); stop at the first check that fails. The commands are written out in `docs/review/launch-commands-2026-11.md` (on `data/phase1`).

1. **Read the run's choices.** Keep or reverse each row of §2h, then §2g and §2f. Each table in `docs/review/monthly-2026-11.md` §13 and `docs/review/light-protocol.md` "Launch plan of 2026-11-27" has its B-ids. The run's band changes are in §2h, last row.
2. **Sampled review.** Read `docs/review/author-sample-2026-11.md` (227 events). In a new Claude Code session, paste the prompt of step 1 of `launch-commands-2026-11.md`. It shows the events country by country and waits for your verdicts.
3. **Publish** (on `data/phase1`, after your "go"): `pnpm publish:events --pr 11 --dry-run [--exclude …]`, then without `--dry-run`. Next, `pnpm build:data && jq '.counts.unchecked' apps/web/public/api/v1/build-notes.json` must give 0. Commit and push (step 2 of the commands file).
4. **Merge the dataset:** `gh pr merge 11 --merge`, then `for n in 1 2 3 4 5 6 7 8 9 10; do gh pr close $n --comment "Superseded by #11"; done`. Then do the live checks of §4: https://gaza-accountability-index.pages.dev/en/country/NOR/, Safari and Firefox on `/en/methodology/` and `/en/embed/`.
5. **Contact address:** create it. Set `CONTACT_EMAIL` in `apps/web/lib/site.ts` and `{CONTACT}` in `changes/launch.md` and `docs/drafts/index-launch.md` (§2d).
6. **Scorecard launch:** add a first `data/corrections.yaml` entry (docs/08 §5). Fill `changes/launch.md` and run `git tag -a v0.9.0-scorecard -m "Scorecard launch" && git push origin v0.9.0-scorecard` (step 4 of the commands file).
7. **Methodology, not before 2026-12-12.** That is when the windows of https://github.com/mohazed/GAI/discussions/20 (rc.2) and https://github.com/mohazed/GAI/discussions/21 (rc.3) close; both were posted on 2026-11-28. Read the comments, then run `gh pr merge 15 --merge` and then `gh pr merge 19 --merge` (defaults, §2a). Remove both entries of `methodology/proposals.yaml` by a PR to `main` (step 5).
8. **Reviewers and readers.** Get two or three reviewers' sign-offs naming 1.0.0 into `methodology/reviewers.yaml` (docs/08 §2). After publication, run `pnpm calibrate --date {DATE} --fts` and send `docs/calibration/*.md` to three readers (§5).
9. **Accounts:** a Cloudflare token limited to Pages: Edit; a protected environment for the two secrets; a domain if wanted; private vulnerability reporting; a Methodology Discussion category if wanted (§5).
10. **Archive uploads:** upload Internet Archive items for the documents behind human checks listed in §5, then run `pnpm archive <url> --capture <timestamp>` in a session. None is needed for the launch.
11. **Score flip (P-22):** the ten steps of `docs/review/score-flip-dry-run.md` §6, ending with `git tag -a v1.0.0`. This needs steps 2 to 8 done and `counts.unchecked` at 0.
12. **Yours alone, at any time:** the `CLAUDE.md` trailer line (§2d); a native French reader (§4); the worktree `/Users/mohorozovic/M2/GAI-ag` (§5); distribution (spec §9).

---

## 1. Status in six lines

Recomputed on 2026-11-28 by T-H-CHECKUP on `data/phase1` at `a340c64`. Counts are from the files; bands are from the preview build.

1. **Live site:** https://gaza-accountability-index.pages.dev, deployed from `main` (`9885d4d`, PR #23; Deploy green on 2026-11-28, Nightly green every day to 2026-11-28). It runs in **scorecard mode**: no score is shown, and `apps/web/.env.production` has `NEXT_PUBLIC_SHOW_SCORES=false`. EN and FR, nightly build 03:15 UTC. Methodology **1.0.0-rc.1**. Merged into `main` by the launch-plan run with merge commits after green CI:
   - PR #16, dependencies (`19c2624`)
   - PR #17, rule 8 gate (`da585c6`)
   - PR #18, archiver text cap (`57262a9`)
   - PR #22, `proposals.yaml` (`0a6d972`)
   - PR #23, gauge tooltip (`9885d4d`)
   - B-2168, B-2169, B-2175, B-2221
2. **Open pull requests:**
   - PR #11: the dataset, all on `data/phase1`; supersedes #1–#10.
   - **PR #15** (rc.2): Discussion **#20**.
   - **PR #19** (rc.3, built on #15): Discussion **#21**.

   Both methodology PRs go into `data/phase1` and are undecided. Both Discussions were posted on 2026-11-28 and their windows close on **2026-12-12** (B-2174, B-2175).
3. **Hand-researched events:** 1,516 in 148 country files. 81 were filed by the launch-plan run; GHA is a new file.
   - **1,515 `reviewed`**: passed the agent's second reading, unpublished.
   - **1 `draft`**: `evt_2025_09_29_USA_B10`, rejected at the second reading, never to be published.
   - **0 `published`**, and 0 with `review.reviewed_by`.

   The build generates the computed events from the structured tables.
4. **Countries:** 193 scored entities with 34 assessment entries each (45 full protocol, 148 light protocol).
   - **Hand-researched entries** (the generated A1, A2, A4, B1, B2, B8, C3 and D1 excluded): 4,574 `none-found`, 439 `has-events`, 5 `no-data`, **0 `unchecked`** (BHR B12 was filed, B-2171).
   - **Generated entries still `unchecked`:** A1 and A4 for the 45, A2 and C3 for one state each. The build sets them. **B8 has none left**: the 7 A/78/846 rows were added by default, B-2170.
   - **Leads:** 330 in 134 files. 306 are open in 131 files, 21 promoted, 3 dropped.
   - **Records:** 2,439 source records; `archive/index.csv` 2,499 rows; `recognitions.csv` 96 rows (89 on 2026-11-11).
5. **Checks:**
   - `pnpm validate` on `data/phase1`: 0 errors, 1,226 warnings. The warnings are expected: orphan sources, and has-events entries whose events are reviewed but unpublished.
   - **Preview build of 2026-11-28** (rc.1; `docs/review/score-flip-dry-run.md` §2). Bands: Sustaining 4, Enabling 24, Passive 38, Acting 99, Confronting 28. Under rc.2: 3, 32, 48, 85, 25. Under rc.3: 3, 32, 49, 84, 25.
   - **`build-notes.json` `counts.unchecked`:** **0** in the preview, so the rule 8 gate passes. It is 145 without `--preview`, until publication (B-2173, B-2225).
   - **Browser checks:** Lighthouse, browser tests in score mode, overflow and pages without scripts passed on the preview build (B-2221).
6. **Unattended runs:**
   - The finish plan: B-871 to B-2109.
   - The P-23 pre-launch pass: B-2110 to B-2166.
   - The launch-plan run: 26 cards `T-H-…`, B-2167 to B-2228, this list included. T-H-FINAL comes after it. The cards before this one each have a `done` report line (T-H-MF-5 also has a `partial` line from its first session).

   Every hand-researched entry of the 193 countries is filled. Every country had a catch-up for new events of 9 to 28 November 2026 (T-H-MF-1 to 5, T-H-ML-1 to 6). The 306 open leads carry a dated note. T-H-V1 and T-H-V2 verified every record the run wrote.

---

## 2. Decisions before publishing

### 2a. Methodology

- [ ] **PR #15 (1.0.0-rc.2).** Confirm or edit the eight rule changes of `docs/calibration/README.md` §7 (B-436–B-442, B-493–B-499). The 14-day window closed on 2026-10-19. Recommended default (B-868): merge as proposed, after reading the passivity column of the side-by-side table in `docs/review/score-flip-dry-run.md` §2 (rc.2 moves 120 display scores, 39 passivity decisions and 38 bands on the reviewed events; 36 countries move 10 points or more, mostly from rule 4). Read the rc.2 wording in `methodology/v1.0.0/methodology.en.md` and `.fr.md` on the PR branch.

  **Update (T-H-METHOD, T-H-PREP; B-2175, B-2225):**
  - The Discussion was posted only on 2026-11-28 (#20), so the window of docs/08 runs to **2026-12-12**. Merge after that date (§0 step 7).
  - On the preview of 2026-11-28, rc.2 moves 105 display scores, 31 passivity decisions and 28 bands.
- [x] **Post the Discussion** from `docs/proposals/v1.0.0-rc.2-discussion.md` and add its `methodology/proposals.yaml` entry. **Done (T-H-METHOD, B-2175):**
  - Discussion #20 was posted on 2026-11-28 in category General; the repository has no Methodology category.
  - The entry is on `main` through PR #22.
  - Remove the entry when PR #15 is merged or closed (B-496, B-863).
- [ ] **Merge order of PR #15 and PR #11.** Either order works; the `{REF}` for `diff.json` depends on it (`docs/review/score-flip-dry-run.md` §6 step 6; B-499 (3), (4)).
- [ ] Optional: tag `methodology-1.0.0-rc.1` on 6676783 (B-499 (2)).
- [ ] **Points for the methodology reviewers** (put to them with P-24, no change made): A2 against licence registers, own report against mirror, HS 8526/8802 (R12, B-456); A3 after a court halt (R13); A6 for non-military export bans, Colombia's coal ban and Türkiye's restrictions (R14, B-443 (4)); A4 for orders SIPRI lists at 0 TIV, India and Poland `no-data` (B-488, B-492 (2), B-499 (5); alternative: lowest tier −2).
- [ ] **The three proposals of T-F-METHOD** (`docs/proposals/` on `data/phase1`, drafts in the format of the rc.2 proposals: no version folder, no PR, no Discussion; items in the P-24 block of `PROMPTS.md`). Each needs your decision before the flip; a version folder, PR and Discussion follow only if you choose a rule change. **Update (T-H-METHOD, B-2174):** rule 8 is now merged on `main` (PR #17). Article 19 and A4 are drafted as **1.0.0-rc.3, PR #19**, with Discussion #21. The window closes on 2026-12-12.
  - [ ] **Rule 8 scope at the flip** (`docs/proposals/rule-8-scope.md`, B-2098). docs/02 §12 rule 8 says no country may show an `unchecked` indicator in score mode; the P-22 gate checked only the 45 and nothing enforces it. On 2026-11-10 one hand entry is unchecked (BHR B12); the build shows 456 unchecked entries in 154 countries (419 hand `has-events` whose events are reviewed but unpublished, 6 entries whose events are scoped `related` or `west-bank`, 30 B8, BHR B12), 31 after publication and the six-entry fix. Options: (a) all 193 countries; (b) only countries with no unchecked entry show a score; (c) rule changed. **Default: (a)**, with publication of the reviewed events, the six scope entries set to `none-found` (P-23), your B8 decision applied to the 30 states (§2b), BHR B12 retried and, if still unreadable, `no-data` with the note (your call), and a build check that fails a score-mode build when `build-notes.json` `counts.unchecked` > 0 (a PR to `main`). **Update (P-23 pass):** default (a) is applied as far as an agent may: the six scope entries are `none-found` (B-2111), 23 of the 30 B8 states have a row (B-2115), BHR B12 was retried and is still unreadable (B-2116), and the build check is **PR #17** (`chore/rule8-gate`, CI green, not merged; B-2114): `apps/web/scripts/rule8.ts` runs first in `@gai/web`'s `build` and in `deploy-check`, and fails a score-mode build while `counts.unchecked` > 0 (one note per country, so the count is of countries). In the preview of 2026-11-11 the gate would see 8 countries (ARE, AZE, EGY, JOR, MAR, MYS, NGA for B8; BHR for B12); before publication every country with a has-events entry of an unpublished event adds to it. **Default: merge PR #17 with a merge commit**, then merge `main` into `data/phase1`; it changes nothing while `.env.production` says `false`, and it fails the flip PR until the 8 are resolved (§2b B8 row, §7 BHR row). **Update (T-H-MERGE, T-H-DEFAULTS; B-2168, B-2170, B-2171, B-2173):** PR #17 was merged on `main` (`da585c6`). The 7 B8 rows were added. BHR B12 was filed from the Government's text. The preview of 2026-11-28 gives `counts.unchecked` 0. Left for you: events you exclude at publication leave entries unchecked. Default: set them to `none-found` with a note before the flip (B-2225 (3), §2h).
  - [ ] **Article 19 and B1** (`docs/proposals/b1-article-19.md`, B-2099; classification B-878, B-879; `docs/review/monthly-2026-11.md` §6). Of the 218 absences on the 12 qualifying votes, 30 are by states not entitled to vote on the date under the Secretary-General's letters, now archived (VEN 12, AFG 10, BOL 3, STP 3, ECU 1, SOM 1), and 188 by 61 states are non-votes. Options: (a) keep −2; (b) 0 for a not-entitled absence, from a dated table beside `unga_votes.csv` (minor version); (c) keep −2 and show the reason (display only). **Default: (b) with (c)** (this differs from the earlier P-24 draft default, (a) with (c), set before the letters were archived; (c) alone if you want no change before the flip). Effect of (b) today: VEN −23 Enabling → −12 Passive, AFG −26 Enabling → −15 Passive, BOL −21 Enabling → −16 Passive, STP −26 → −22; ECU and SOM unchanged. The four points of B-879 (Ecuador on 10 May 2024, session boundaries, "non-vote" is not a finding of choice, letters read as of their date): default keep. Countries whose band rests on non-votes: BEN, CAF, GNQ, GNB, ZMB, STP, MWI, SWZ (B-777, B-781, B-804, B-805, B-818, B-830…B-834, B-846). **Update (T-H-METHOD, B-2174):** (b) with (c) is drafted in PR #19. It adds the dated table `data/structured/unga_article19.csv` (30 rows, each citing its letter) and the rule `structured.article19-absence`. Effect on the preview: AFG Enabling → Passive, VEN Passive → Acting (`score-flip-dry-run.md` §2). Check the 30 rows against the letters before you merge.
  - [ ] **A4 data-year gap** (`docs/proposals/a4-data-years.md`, B-2100; B-857, B-536 (7)). The 2024 orders of USA, SVK, AUT, AZE, KEN, PHL and LBR are not scored because the release of March 2025 was never imported. Reading every data year from 2024 (B-857's fix) makes A4 events overlap, so the change is a minor version, not a fix on `main`. Options: (a) keep and state the gap; (b) cumulative from 2024; (c) each year from 2024 scored once, in the first imported release that reports it; (d) two years per release. **Default: (c), each year's tier summed in one event**; effect today: SVK −18 Passive → −28 Enabling, AUT +7 Acting → −3 Passive, AZE +1 Acting → −9 Passive, KEN +1 Acting → −4 Passive, LBR −13 → −15, PHL −4 → −6, USA unchanged. **Update (T-H-METHOD, B-2174):** (c) is drafted in PR #19 (`years: first-reporting-release`). The release of 9 March 2026 scores 2024 and 2025 in one event per country. Effect on the preview: AZE Passive → Enabling, KEN and SVK Acting → Passive. The variant (TIV summed) is in the PR text.
- [ ] **D3 as a qualifying event for passivity** (B-877 (2)): a 2025 D3 event keeps passivity "not applied" through 2026-12-31 where it is a state's only qualifying event (SYR, for one). Default: keep, and state it in the methodology note; you may want D3 off the qualifying list at the next review. **Update (T-H-METHOD, B-2174):** this is stated in the rc.3 methodology note (PR #19).
- [ ] **Co-sponsored joint letters** (A/79/572-S/2024/802 of 1 November 2024, 52 states including KAZ and KGZ, calling for a halt to arms transfers; B-953). Default: not scored; counting them is a methodology proposal for all 52 states, not an edit to two countries. The letter is now archived (`src_20241101_un-unispal_a-79-572-arms-letter`, B-2121); `lead_20261109_KAZ_2` and `lead_20261109_KGZ_2` stay open.
- [ ] **UN automatic transcripts** (transcripts.un.org, B-2134 (3)): the UN publishes machine transcripts of General Assembly meetings with speaker identification (BGD and BHR addresses of the 80th session are there, both interpreted). Default adopted in the run: nothing filed from them; recommended rule: accept one, checked against the video, for a speech delivered in English, and keep interpreted speeches as leads unless the original-language text is archived. The General Debate meetings of the 81st session are not served (B-2144 (2)). **Update (T-H-ARCHIVER, T-H-UNDOCS; B-2169 (4), B-2180 (3), (4)):** the default was kept. The Tajik transcript of 26 Sep 2026 is archived and quotable but not filed. New default: where the verbatim record of a speech delivered in English differs from the delegation's file, the record governs (GHA, SVN, §2h).
- [ ] **A minister's own social-media post** read in a Wayback capture (`lead_20261111_URY_6`, B-2153 (2)): default not an official transcript (lead); if you decide otherwise, the rule applies to every country's posts (IDN_1, UKR_4).
- [ ] **D1 and donations outside FTS** (B-805 (2), B-244 (4)): default no change; a P-24 question.
- [ ] **Embassy openings or moves** (for example the joint statement of 16 Oct 2026 on Colombia's embassy in Jerusalem) as an indicator in a later version: default no (B-599, B-854).
- [ ] **Participation in the Gaza stabilisation force** (Uganda `lead_20261104_UGA_1`; also Burundi `lead_20261110_BDI_2` and Georgia, B-2037, B-2088 (1)): default no indicator (not A5), lead only (B-841…B-847).
- [ ] **Threshold decisions for P-22** ("state them or say none"): P-22 Before line in `PROMPTS.md`; with rc.2 decided this is "none beyond rc.2" by default. **Update (T-H-STRUCT, B-2178 (2)):** A/RES/81/1 of the 81st session was not added. Default: add it with the December votes in the next minor version, after rc.2 and rc.3 (§2h).

### 2b. Cross-country reading rules (one decision covers many countries)

| Question | B-ids | Default adopted | Countries affected |
|---|---|---|---|
| R7: "Palestine", "the Palestinian people" or "the Palestinian territories" without the word Gaza | B-234 (2), B-375 (2), B-543, B-591 (5), B-612, B-650 (3), B-651…B-661, B-848 (3) | Literal: the document must cite Gaza; otherwise a lead or `related` | JAM, NIC, URY, LBY, VEN, BLZ, CUB, FSM, MRT, GHA, SEN, SYC, BRN, PRY, BOL, ARG Update (T-H-…; B-2192 (2), B-2206 (4), B-2208 (4)): this run also did not file the Argentine President's speeches of 19 Nov 2026, the Lao President's and Tunisia's messages and the Maldivian President's message. None names Gaza. |
| R3: speakers are the head of state, head of government and foreign minister | B-345 (1), B-350 (1), B-390 (2), B-447, R3 in `docs/calibration/README.md` §6 | Heads of state count (rc.2 rule 8) | FRA, CHN, RUS, EGY, ARE, TLS, RWA, SEN, SLE, SOM, HRV, ETH, VAT, others |
| A statement issued in a minister's name, read out by the Permanent Representative | B-851, B-753 | Not filed (the speaker is who delivered it); Timor-Leste 80th (+5) is ready to file if you decide otherwise | TLS, NPL, MAR, MLI Update (T-H-ML-3, B-2206 (5)): the 53-signatory 'Call to Action' of 12 Nov 2026, delivered by the UK Permanent Representative, was not filed for EST, FIN, ISL, LTU, LVA or the full-protocol signatories. |
| Rival or interim authorities: whose statements count | B-651, B-707, B-742, B-768, B-773 | The government holding the UN seat (Libya's Presidential Council, Syria's transitional President, Yemen's Presidential Leadership Council, Myanmar's government in office); Afghanistan: leads only | LBY, MMR, AFG, SYR, YEM |
| A minister named by continuity of the post, not by the document | B-855, B-849 (5), B-661, B-772 | Filed, flagged | PAK, OMN, LBY, SOM, the seven signatories of 22 Sep 2026 (EGY IDN JOR QAT SAU TUR ARE), MLT, LIE |
| Joint statements read as each signatory foreign minister's B9 (and statements listing states, not ministers) | B-444, B-459 (3), B-272, B-536 (1), B-771 | Filed for every signatory alike | the EU signatories, LUX, SVK, BEL, LVA, PRT, others Update (launch-plan run; B-2182, B-2183, B-2186, B-2189, B-2192, B-2195, B-2200, B-2206 (7), B-2208 (5), B-2211, B-2214 (3)): applied to the statements of 9 to 28 Nov 2026. These are the G7 declaration, the statements of 14 and 19 Nov, the New York Call and the leaders' joint declarations and communiqués. Passivity is lifted for SDN, MRT, NER and SOM (§2h). An EU statement by the High Representative is not filed for EU members (B-2189 (3)). |
| One tier for criticism without a legal term ("gone too far", proportionality wording) | B-848 (7), B-849 (8), B-650 (1), B-802 | Kept as filed (SGP +2, FIN/EST +5; KEN/SYC/VAT/LSO +2, SLE/AGO +5); only KEN in force | SGP, FIN, EST, KEN, SYC, VAT, LSO, SLE, AGO, MHL |
| C2 for technical or cooperation instruments (R18) and press-only C2 | B-504, B-510, B-526, B-554, B-563 (1), B-592 (1), B-597…B-608, B-621, B-719…B-728, B-738, B-747, B-825…B-829 | Filed, flagged; several bands depend on them (see 2c) | MDA, CRI, DOM, PAN, FJI, PER, SRB, LKA, SSD, KAZ, TJK, MKD, ALB |
| D3 "increased" for small increases, Projects or ninth-column amounts, in-kind host contributions, a missing 2022 row | B-401, B-708, B-713…B-717, B-743, B-752, B-757, B-761, B-762, B-767, B-772, B-773, B-841…B-847 | Mechanical rule, flagged | PHL, VNM, PAK, BHR, IRQ, KWT, LBN, LIE, MCO, ZWE, SGP, JOR |
| B6 for a Rome Statute withdrawal that never cites Gaza | B-622, B-776, B-781, B-812…B-815, B-820…B-823, B-985, B-2151 (3) | Scope `related`, unscored; scoring it moves BFA −6.9 → −1.9, MLI +1.5 → +6.5, NER +6.1 → +11.1; the B6 entries are `none-found` with the event id (B-2111) | VEN, BFA, MLI, NER, NRU, and TCD since 2026-11-11 (`evt_2026_07_27_TCD_B6`, notification C.N.291.2026) |
| Aid-only calls while a ceasefire holds as the B9 call tier | B-756, B-766 | Oman no (B-766), Cyprus yes (B-756); the record does not show them aligned: choose one reading | OMN, CYP Update (launch-plan run; B-2206 (2), B-2208 (3), B-2220 (4)): with no default, the run filed BRN, SGP, LKA and MLT under the Cyprus reading (+2; no band change). Choose one reading. |
| Image-only official documents and OCR | B-426 (2), B-456, B-684, B-785 | No OCR step; OCR text marked in the source notes | NGA, ISL, CMR, HUN Update (T-H-ML-3, T-H-ML-4, T-H-ML-6; B-2206 (6), B-2208 (7), B-2213 (3)): OCR text of nine scanned UNISPAL messages was checked against the page images and marked in the source notes. The Arabic was read with the macOS Vision framework, which needs no install. Default: accept it as the machine OCR of B-426 (2). |
| Pre-2023 recognitions (R21): rows only from the state's own document; UN Secretariat chronologies flagged | B-448, B-848 (6), B-849 (7), B-553 (4), B-562 (4), B-614 | Rows kept, flagged; nine B8 left unchecked (see below) | HND HTI PER PRY SLV VEN SUR (UN texts), DOM KNA LCA PNG (relations), CUB (2023 essay), VAT, BWA, ATG (registry date, B-2103 (c)), BIH (month-level "ties", B-2025). Since 2026-11-05 rows from the state's own letter or statement: QAT, MNG, TUN, BHR, KWT, OMN, MDG, ATG; URY and VCT now rest on the Governments' own statements (B-976). Since 2026-11-10 (B-2115): rows from the state's own document for POL, ROU, BGR, KGZ, GTM, KAZ, UZB, TKM, TJK, LAO, GRD (relations read as recognition for UZB, TKM, TJK, LAO, GRD, KAZ; state agencies Khovar and KPL read as state documents; the state's date kept where it differs from the registry: TJK, LAO, GRD, GTM) |
| Non-EU state's own act applying an EU settler listing as its B11 event (new) | B-2093, B-2095 | Yes, as Norway; a same-tier B11 event with no points still counts as a qualifying event for passivity (it moves MCO by +15) | LIE, MCO |
| Labour-mobility, visa-exemption and consultation instruments as C2 under R18 (new) | B-2003, B-2045, B-2069, B-2079, B-2080, B-2085 (2), B-2118 | Filed, flagged; SYC's two visa agreements of one act are one event (Acting → Passive); MWI's two labour instruments are two events (Passive → Enabling); a G20 debt restructuring is not C2. Applied to other states by the P-23 pass (B-2118): KAZ memorandum of intent filed (`evt_2026_01_27_KAZ_C2_3`, no score effect, C at cap); Samoa's waiver predates the window; no other visa instrument since 7 Oct 2023 found; LKA's 2023 arrangement not filed (implements the 2020 agreement) | KHM, COD, MWI, TGO, SYC, ZMB, KAZ |
| C2 known from press or a national news agency only (`corroborated`) (new) | B-2045, B-2052, B-2105 | Filed (ETH −18.2 → −25.2, Passive → Enabling, rests on it) | COD, ETH, KHM, MWI |
| General calls (implement an agreed plan, end the violence, an IDF withdrawal) at the +2 call tier (new) | B-893 (1), B-897 (1), B-906 (4), B-932 (7), B-990 | Filed at +2 for ITA, AUT, GRC and EST; the 81st-session statements of ROU and BGR were read and not filed. The record does not show one reading: choose | ITA, AUT, GRC, EST, ROU, BGR |
| Ministry or Government statements with no named speaker (R3) (new) | B-938 (1), B-964 (2), B-970 (3), B-906 (6), B-2002, B-2055 | Not filed (leads); filing them would change the rule for every Government statement | BRB, UKR, GTM, GRC, POL, BRN, GIN Update (launch-plan run; B-2206 (4), B-2211 (2), B-2214 (5), B-2216): not filed: the unsigned messages of Namibia, Oman and Tunisia (23 Nov 2026) and the Sri Lankan Ministry's statement of 9 Aug 2025. |
| E2 (experimental, unscored): police bans, dispersals and penalties (new) | B-906 (1), B-959, B-976 (1), B-996, B-2009, B-2060; B-954, B-2022 | Filed where a state document or two press reports exist; penalties on individual protesters and arrests are leads | HUN, BGR, FJI, LVA, SGP, KEN (events); UZB, LKA, MDV, CRI, EST, KWT, DZA (leads) |
| Defence contacts, multinational exercises, purchases and courtesy calls are not A5 (new) | B-928 (1), B-932 (6), B-935 (2), (3), B-941 (3), B-2023, B-2050 (e), B-2057 (d), B-2064 (b), B-2078 (a), B-2086 (CYP) | Not A5 (A4 covers purchases); CYP's three exercises with Israeli participation would be −15 for CYP and for each participant if counted | NZL, ROU, MDA, ECU, ALB, CMR, GHA, KEN, LBR, RWA, CYP |
| The evidence base of `none-found` entries (new) | B-932 (5), B-935 (5), B-938 (6), B-941 (7), B-967 (6), B-2042, B-2105 (a), B-2107 (2); B-2155 to B-2160, B-2164 (9) | Keep `none-found` as recorded. Done by the P-23 pass: the 38 entries where events are plausible re-searched on their primary sources (IRQ, KWT, LBN, OMN, SYR, IRN A5–A8; SRB, MNE A6; the Gulf C5, C6; B-2156); BEN, CAF, CIV re-checked on Government sources and kept (CAF has no Government source before June 2025; B-2157); searches in Khmer, Lao, Burmese, Samoan, Dzongkha, Tamil, Sinhala, Pashto, Dari, Bengali, Malay and Mandarin for 292 entries of 12 states (B-2158, B-2160); no event found, all kept | most light-protocol countries Update (T-H-RS, B-2216): the 59 entries behind unsearched primaries were re-searched (29 hosts retried or read in Wayback copies, Pashto for AFG, Sinhala for LKA, Malay and Tamil for SGP). No event was found and `none-found` was kept (default, §2h). |
| Lead sources that are Government pages filed as `kind: press` (new) | B-2103 (e) | Keep the convention (a lead accepts only press or NGO); you may allow `official` in leads | BGR, SVK, UKR, ATG, BRB, PNG |
| Names of individual soldiers in E3 leads (new) | B-2107 (5), B-2111 (2) | Replaced with "an Israeli soldier" by the P-23 pass (URLs stay); three NGO source titles also shortened to "name omitted" (restore them if you want verbatim titles) | CZE, GRC (leads), MAR (a query) |
| Wayback copies that no longer replay as recorded (new) | B-872, B-2105 (e), B-2107 (1), B-2112, B-2164 (8) | No event moves while `archive/text/` is unchanged; the second check (2026-11-10) leaves 63 sources not replaying; check again in seven days, re-capture with `--root` what still fails (§5, §7) | 63 sources (`docs/review/wayback-check-2026-11-10.tsv`); the AIM source of lead MOZ_1 Update (T-H-WAYBACK, B-2176): after the third check (run 46068557695), 14 sources were re-captured with `--root` and 2 now equal the record (`archive_url_alt`). 63 are still left: 50 Comtrade rows, which cannot equal the record because `elapsedTime` sits in the body, and 13 others. Issue #14 stays open (`docs/review/wayback-check-2026-11-27.tsv`). |
| **B8 for the states without a `recognitions.csv` row** (a gate of the launch and of the flip): 30 on 2026-11-10, **7 since 2026-11-11** | B-860, B-448, B-950 (1), B-2098, B-2115 | Applied by the P-23 pass (B-2115): A/78/846-S/2024/283 archived (`src_20240409_un-unispal_a-78-846-recognition-annex`, the annex of 140 dated recognitions); 12 rows from the state's own document (SAU from A/78/846 as its own letter, the B-950 (1) default; POL, ROU, BGR, KGZ, GTM, KAZ, UZB, TKM, TJK, LAO, GRD); 13 light-protocol rows from A/78/846 alone, flagged (BLR, BRN, CRI, DMA, KHM, LBY, NIC, PHL, PRK, SVK, UKR, VUT, SDN); each +3 (pre-existing tier, R21), which moves CRI, PHL and SVK (and GTM, own statement) from Passive to Acting (§2g). Left for you: the 7 full-protocol states, where the run's rule 4 allows only a document of the state itself. **Default: add their A/78/846 rows, flagged** (`ARE,1988-11-16`, `AZE,1992-04-15`, `EGY,1988-11-18`, `JOR,1988-11-16`, `MAR,1988-11-15`, `MYS,1988-11-15`, `NGA,1988-11-18`), if you accept A/78/846 for the full protocol as for the light one; HUN: no row (the Prime Minister's words of 9 Oct 2025, B-316); CZE: no row (the Ministry denies a recognition, B-310 (1)) | ARE, AZE, EGY, JOR, MAR, MYS, NGA (and HUN, CZE with no row by default) **Update (T-H-DEFAULTS, B-2170): the default was applied.** The seven rows were added from A/78/846, flagged; HUN and CZE have no row. Effect on the preview: +3 each, no band change (B-2173). Remove a row to reverse. |

### 2c. Flagged evidence readings, by country

Read each with its event or lead in `data/events/{ISO3}.yaml` / `data/leads/{ISO3}.yaml` and the session's section in `docs/review/light-protocol.md` (light protocol) or the wave PR text in PR #11 (full protocol). "Kept" means filed as the session read it.

**Full-protocol countries (waves 1–9, PR #11).** Most method questions of these rows were decided for every country in `docs/calibration/README.md` §6 (R1–R22, B-441); what is left is whether to keep each reading at review.

| Country | B-ids | Question | Default |
|---|---|---|---|
| USA | B-204, B-207 | A6 for the May 2024 pause of one bomb shipment; B10 for doubting casualty figures and denying the characterisation (25 Oct 2023, 20 May 2024) | Kept; you may drop A6 |
| DEU | B-209, B-211 | A5 for the Heron TP drones; C2 on a parliamentary answer (`reported`); B10 of 12 Oct 2023 | Kept |
| GBR | B-213, B-215 | A3 standing on the F-35 components exclusion; A5 for the surveillance flights; E2 for the Palestine Action proscription (unscored) | Kept; you may drop E2 |
| FRA | B-217, B-219 | D2 for "no new payment planned" (D2 and D3 stand or fall together); B6 on a ministry statement (R2) | Kept |
| ESP | B-221, B-223 | A6 standing from 7 Oct 2023 on the Minister's statement to Congress | Kept |
| IRL | B-226, B-229 | B5 at `corroborated` on press reports of radio answers | Kept; you may lower to `reported` or drop |
| ZAF | B-231, B-234 | B3 for the applicant of case 192 (R16 yes); without it Acting instead of Confronting | Kept |
| TUR | B-236, B-239 | A7 for the trade halt by administrative decision (R14 yes) | Kept |
| EGY | B-241, B-244 | B9 from the State Information Service's report of the President's remarks | Kept, `confirmed` |
| IND | B-246, B-249 | B10 for the Knesset address of 25 Feb 2026; A2 on India's own HS 93 report decides the band (−14.8, Passive, without it) | Kept |
| ITA | B-252, B-255 | A6 dated 7 Oct 2023 on a statement of 15 Oct 2024; D2 on one press report | Kept; you may move the A6 date |
| NLD | B-257, B-260 | A3 ended at the court halt; B11 for an entry ban; D4 for a funded evacuation | Kept; you may drop D4 (−5) |
| CAN | B-262, B-265 | A3 standing; three D5 renewals as separate instruments | Kept; you may keep only the 2024 event |
| AUS | B-267, B-270 | A3 on a Defence release about the global programme; D2 pause | Kept |
| BEL | B-272, B-275 | A6 on a regional government's decision; B3 direction read from an 18-page French scan | Kept; check the declaration |
| NOR | B-278, B-281 | A3 (Kitron); NBIM's sale as one C5 batch | Kept; you may drop C5 |
| SWE | B-283, B-286 | Two D2 standing states (Sida's stop, then the end of core funding) | Kept |
| DNK | B-288, B-291 | A3 on speaking notes; B5 with an immunity caveat; ft.dk sources limited to Wayback | Kept |
| CHE | B-293, B-296 | The Federal Council as head of government for B5/B9; B5 with an immunity caveat; D2 hold (R10) | Kept |
| AUT | B-298, B-301 | B10 of 17 Oct 2023 (decayed); B9 +5 on reported speech | Kept |
| SVN | B-304, B-307 | A6 and A7 ended on 11 June 2026 (return to case-by-case licensing) | Kept as ended |
| CZE | B-310, B-313 | Two C2 declarations decide the band (about −19, Passive, without them); B8 none-found on the Ministry's statement | Kept |
| HUN | B-316, B-319, B-459 (1) | B6 left open after the withdrawal was rescinded; C2 for a tourism letter of intent; B11 counted although Hungary blocked the 2024 attempt | Kept |
| POL | B-321, B-323 | B6 for the Council of Ministers' resolution on access for Israeli representatives (Auschwitz, 27 Jan 2025) | Kept; you may read it as no refusal |
| GRC | B-326, B-329 | The 22 Dec 2025 declaration as B10 and C2 together (+15 → 0, Passive); the ICC statement as neither B5 nor B6 | Kept |
| JPN | B-332, B-335 | B9 only on the Foreign Minister's own words; famine statements at the call tier | Kept |
| KOR | B-337, B-338 | The President's Cabinet words on the ICC warrant not filed (as B5 the score would be about +12) | Not filed |
| CHN | B-342, B-345 | The President as B9 speaker; readouts and press answers excluded | Kept |
| RUS | B-347, B-350 | The President as speaker; +5 tier for 10 May 2025; the B8 day from the registry | Kept |
| BRA | B-352, B-355 | Thirteen B9 at +5; the flotilla joint statement as B9 (+22 instead of +37 without it) | Kept |
| COL | B-357, B-360 | A6 for the coal export ban (R14); the flotilla statement lifts passivity | Kept |
| CHL | B-362, B-365 | B12 ended at the designation of an ambassador (4 June 2026); withdrawal of attachés not a downgrade (R17) | Kept |
| MEX | B-367, B-370 | B8 pre-existing (+3) rather than new (+8); D3 on a pledge not yet received; gob.mx read in the built-in browser | Kept; you may forbid the browser route |
| BOL | B-372, B-375 | The restoration of relations of 9 Dec 2025 is not C2 (R18) | Not filed |
| ARG | B-377, B-380 | Three C2 memoranda; the social security arrangement not C2 | Kept |
| SAU | B-382, B-385 | Date of the Council statement; no B8 row | Kept; B8 under B-860 |
| ARE | B-388, B-390, B-447, B-459 (2) | B6 for receiving the Israeli Prime Minister on 27 Sep 2026 at `corroborated` (two press reports) | Kept, flagged |
| QAT | B-393, B-396 | Transcript dates one or two days off; D3 row that includes Qatari charities | Kept |
| JOR | B-398, B-401 | B12 recall open; D3 on in-kind contributions; B5 lead (`lead_20260929_JOR_1`) | Kept |
| MAR | B-403, B-406 | C2 from the joint statement of 16 Sep 2026 (you may require a signed treaty); B9 tiers | Kept |
| IDN | B-408, B-411 | ICJ advisory statements as B9; the Ministry's ICC statement as B5 (R2, not archivable, B-453) | B9 kept; B5 none-found |
| MYS | B-413, B-416 | ICJ advisory statement as B9; D4 date; B5 lead | Kept |
| DZA | B-418, B-421 | Manama speech +5 (R6); the Ministry's ICC statement as B5 (B-453) | B9 kept; B5 none-found |
| NGA | B-423, B-426 | No event; image-only press statement of 7 Oct 2023 | No event |
| AZE | B-428 | Two C2 memoranda (AI and one other) dated 4 Feb 2026 | Kept |

**Light-protocol countries (groups 1–49).** The verification of every event, lead and recognition row of groups 5–49 is in `docs/review/light-protocol.md`, "Verification of 2026-11" (B-848, B-849).

| Group | Countries | B-ids | Question | Default |
|---|---|---|---|---|
| 1 | NZL, KAZ, KGZ | B-502, B-504, B-507, B-853 | NZL B9 of 26 Sep 2025 +2 or +5; NZL B5 from a post-Cabinet answer; KAZ two C2 (now `confirmed` on the Ministry's release, Wayback capture; they end KAZ's passivity penalty); registry `lang` for KGZ and KAZ; docs/06 §8 seed list names NZL among UNRWA suspensions, no primary | +2; kept; D2 none-found, correct the seed list Update (T-H-DEFAULTS, B-2172): NZL was removed from the docs/06 §8 seed list. |
| 2 | TJK, TKM, UZB | B-510 | TJK C2 on a declaration of intent decides its only band change (Acting → Passive); UZB B9 of 11 Nov 2024 +2 or +5; UZB D3; TJK Foreign Minister's 26 Sep 2026 statement (`lead_20261005_TJK_1`) | Kept at −10; +2; file the lead when a quotable copy exists |
| 3 | MNG, PRK, BGR | B-517, B-518, B-520 | BGR B9 "urgently needed" ceasefire as a call; BGR band rests on the 28 May 2026 EU listing (R8); BGR B10 for Denkov's release not filed (R4); PRK words from non-B9 speakers; four orphan General Debate sources | Kept; kept; not filed; lead; keep sources |
| 4 | BLR, MDA, ROU | B-525, B-526 | ROU D2/D3 end dates, one D4 event for the evacuation phases, wheat C2 `reported`, band change on R8; MDA four C2 at the cap and passivity (about −26 without the 9 Sep 2026 declaration) | Kept, flagged |
| 5 | SVK, UKR, ATG | B-533, B-534, B-536, B-540 | ATG two B9 readings (+5 on a characterisation with no ceasefire call); UKR lead stays a lead; SVK INGO statement read as the Minister's; SVK D4 date; SVK Barak MX as C2 too | Kept; lead; kept; A4 only |
| 6 | BHS, BLZ, BRB | B-542, B-543, B-545, B-550 | BLZ B12 tier +5 or +8; BLZ B9 +5; BLZ recognition row 2011-09-09; BRB B9 +5 from a machine-made transcript; BLZ 81st statement and R7 | +5; kept; lead |
| 7 | CRI, CUB, DMA | B-553, B-554 | CRI C2 on a signed, unratified FTA moves Passive → Acting (release has a year misprint); CUB B8 row from a 2023 essay; CUB Confronting with B clipped; CUB 81st statement (R7) | Kept, flagged; lead |
| 8 | DOM, ECU, GRD | B-562, B-563, B-568 | DOM C2 technical-education agreement decides the band; ECU flagged C2 events; ECU recognition date 2010-12-24 (Ministry) vs 2010-12-27 (registry) | Kept; correct `data/countries.yaml` ECU `recognises_palestine.since` Update (T-H-DEFAULTS, B-2172): ECU `since` was corrected to 2010-12-24. |
| 9 | GTM, GUY, HND | B-570…B-575, B-578 | HND addendum of 2 June 2026 under R18; HND defence MoU at `corroborated`; HND B12 end date; HND B8 on a UN chronology; GUY passivity (statements 377–378 days old) | Kept, flagged |
| 10 | HTI, JAM, KNA | B-579…B-587 | KNA B9 +5 on a characterisation; JAM leads (R7); HTI and KNA recognition rows | +5; leads; kept |
| 11 | LCA, NIC, PAN | B-590, B-591, B-592 | LCA 2024 B9 +5 or +2; NIC message of 25 Nov 2025 (R7; would move +13 → about +33); NIC B3 end date (1 April 2025); PAN C2 MASHAV memorandum (R18); `cancilleria.gob.ni` unverified | +5; lead; 1 April; kept |
| 12 | PER, PRY, SLV | B-597…B-599, B-604, B-606, B-608 | PRY B4 at −15 although the declaration takes no side (−46.3 without); PRY band rests on a corroborated defence memorandum; PER Passive → Acting on one cyber MoU; PRY row date 28 vs 29 Jan 2011; PRY B10 statements (R7) | Kept, flagged |
| 13 | SUR, TTO, URY | B-612, B-613, B-614 | SUR B9 +5; SUR President's 81st statement (lead, may lift passivity); URY four leads; ANII agreement not C2; SUR and URY recognition dates vs registry | Kept; leads; follow the archived UN report |
| 14 | VCT, VEN, FJI | B-621, B-622, B-623, B-626 | FJI three C2 under R18 (Sustaining needs two); VEN B12 for a 2009 severance, not ended by the consular mechanism; VEN B6 (`related`); VEN B1 −11.7 (Article 19, all 12 votes); VCT B9 on a UN summary | Kept, flagged |
| 15 | PNG, SLB, VUT | B-629…B-635, B-640 | PNG two B10 ("stands with Israel"; the 20 Oct 2025 event ends its passivity penalty; −45.3 without); PNG conditional B9 call; PNG welcomed the New York Declaration it voted against; SLB B9 date 26 or 27 Sep; VUT and PNG recognition rows | Kept, flagged; B1 follows the vote; none |
| 16 | FSM, KIR, MHL | B-641, B-642, B-643, B-646, B-650 | MHL B9 +5 (expired); FSM support for Israel stated by its Permanent Mission (R3); KIR nine absences (Article 19); MHL government addresses | Kept; R3 as is; reported |
| 17 | NRU, PLW, LBY | B-651, B-659, B-661 | LBY Confronting rests on three flagged items (B3, the 2025 statement, the April 2026 event named by continuity; +22.1 Acting otherwise); NRU and PLW leads | Kept |
| 18 | SDN, TUN, EST | B-664, B-665, B-668, B-671 | TUN 81st speaker from two press reports; TUN Arabic quotes with broken ligatures; SDN Doha and PM passages; EST President B9 tier and D2 on a post on X; band changes TUN and EST; 1988 recognitions of SDN and TUN | Kept, flagged; no row |
| 19 | FIN, ISL, LTU | B-684 | FIN reported C2 (+37.3 Acting with it, +41.3 Confronting without); ISL B3 from OCR and its recognition row; LTU conflicting D2 reports | Kept, flagged |
| 20 | LVA, TON, TUV | B-690, B-693 | LVA five joint statements and call-tier readings; LVA reported D3 and corroborated D2; TON and TUV absences | Kept |
| 21 | WSM, BRN, KHM | B-697, B-699, B-700, B-701 | BRN Second Minister of Foreign Affairs as foreign minister; BRN 81st +5; WSM PM's passage not filed, support for Israel (`lead_20261104_WSM_1`); KHM call tier; non-votes | Kept, flagged |
| 22 | LAO, MMR, PHL | B-707, B-708, B-710 | PHL Passive → Acting on D3 (USD 100,000, twice 2022); summit statements (ASEAN–GCC) as B9 for each leader; MMR speakers; PHL leads | Kept; lead; government in office |
| 23 | SGP, THA, TLS | B-713…B-717 | SGP B9 of 27 Feb 2026, D3 (earthquake appeal), D4; THA recognition 17 or 18 Jan 2012 and D3; TLS President as B9 speaker; TLS vote on ES-10/27 | Kept; 17th; yes |
| 24 | VNM, AFG, BGD | B-741, B-742, B-743, B-754 | BGD interim Government ranks and the OIC event (+22.5 vs +5.5); AFG speakers (leads only) and Article 19; VNM D3 zero baseline and D1/D3 overlap | Kept, flagged |
| 25 | BTN, IRN, LKA | B-746, B-747, B-749 | IRN Al Jazeera Forum speech as B9 (moves +1.6 → +21.6); LKA labour-recruitment MoU as C2 (+28.3 without) at `corroborated` | Kept, flagged |
| 26 | MDV, NPL, PAK | B-751, B-752, B-753, B-754 | MDV declaration as B3 given its paragraph 48 (Confronting rests on it; +34 Acting without); MDV entry ban on Israeli passports (no indicator); PAK 81st scope `west-bank`; PAK D3 +USD 2,984 | Kept, flagged |
| 27 | ALB, AND, BIH | B-719…B-722 | Chairman of a collective presidency as speaker; ALB two C2 at the cap; AND conditional recognition, no row; Rama's Knesset speech as B10 (lead) | Kept, flagged |
| 28 | HRV, MKD, MLT | B-725…B-728 | HRV three President B9 events; MLT Confronting on flagged items (D4 date, +5 tier, A8 press, D3); MKD reported negative C2 ends the passivity penalty; HRV refusal of an ambassador not B12 | Kept; no event |
| 29 | MNE, PRT, SMR | B-731, B-732 | PRT Confronting rests on joint statements, R8 listings and three flagged events; MNE speaker rank (lead); SMR 80th and 81st (leads); PRT statement date | Kept; leads |
| 30 | SRB, VAT, AGO | B-736, B-738, B-849 | SRB reported C2 of 29 Apr 2026 changes the band (Passive without); VAT ranks (Pope, Secretary of State, Secretary for Relations with States) and recognition row 2015-06-26; Parolin +2 or +5; AGO +5 readings; SRB 6 June 2024 statement | Kept, flagged |
| 31 | BDI, BEN, BFA | B-776, B-777 | BFA B6 scope; BEN ten non-votes (B1 −11.0); `lead_20261104_BDI_1` | Related; reported |
| 32 | BWA, CAF, CIV | B-780, B-781, B-783 | BWA 79th paragraph 8 not filed; CAF eight non-votes; BWA recognition row from a state daily notice | Not filed; reported; kept |
| 33 | CMR, COD, COG | B-785, B-786, B-787 | CMR image-only condolence letter; COD 79th wording; COG reply of 5 Jan 2024 as a call; non-votes | Not filed |
| 34 | COM, CPV, DJI | B-789, B-790, B-791 | COM B3 direction, third B9 tier and date, 79th speaker; CPV communiqué as B10; DJI release of 22 Sep 2025 | Filed; +5; not filed |
| 35 | ERI, ETH, GAB | B-794, B-796 | ETH President's and GAB 79th passages not at a tier; ETH President as head of state; GAB recognition row | Not filed |
| 36 | GHA, GIN, GMB | B-798…B-801 | GMB +5 from a release quoting two passages (band change depends on it); Barrow's 4 May 2024 tier; GHA 80th passage without Gaza (R7) | Kept, flagged; lead |
| 37 | GNB, GNQ, KEN | B-802…B-805 | KEN B9 +2 or +5; KEN–China joint statement (lead); `mfa.go.ke` hides spam keywords in its HTML; GNQ Enabling and GNB Passive rest on non-votes | +2; lead; as built |
| 38 | LBR, LSO, MDG | B-807…B-811 | LSO King 79th +2; LSO Foreign Minister's Sesotho statement +5 (a native reader should confirm); LSO 81st (lead) | Kept, flagged |
| 39 | MLI, MOZ, MRT | B-812…B-815 | MRT 80th +5 with no ceasefire call; AMI texts as leads or under the Presidency-report route (B-569); MLI B6 scope; MRT 81st (R7) | Kept; leads; related |
| 40 | MUS, MWI, NAM | B-816, B-817, B-818 | NAM 24 Sep 2025 tier +5 (+31.5 without a tier); NAM 81st as a call; MWI five non-votes | Kept; not filed |
| 41 | NER, RWA, SEN | B-820…B-823 | NER PM delivering the President's message; NER 81st; NER B6 scope; RWA 2024 tier; SEN 79th (R7) and 80th tier; heads of state as speakers | Kept, flagged |
| 42 | SLE, SOM, SSD | B-825…B-829 | SSD press-only C2 (−26 → −33); SOM Foreign Minister named by surname only (+2); heads of state as speakers; SOM band change; non-votes | Kept, flagged |
| 43 | STP, SWZ, SYC | B-830…B-834 | SYC B9 R7 reading (expired); STP twelve non-votes under Article 19 (−26 Enabling, −15 Passive if not counted) | Kept; unchanged |
| 44 | TCD, TGO, TZA | B-835…B-840 | TCD recall of a Chargé d'Affaires as B12 +5; TCD B9 +5 tier and R3; unarchivable speech of 11 Nov 2024; non-votes | Kept, flagged |
| 45 | UGA, ZMB, ZWE | B-841…B-847 | ZWE D3 +8 against a missing 2022 row; ZMB nine non-votes; UGA stabilisation force (lead) | Kept; reported; lead |
| 46 | ARM, BHR, CYP | B-756, B-757, B-759 | CYP B10 and C2 from the trilateral declaration (as Greece); BHR D3 Projects column, B12 unchecked; trilateral declarations for GRC, EGY, JOR | Kept, flagged Update (T-H-DEFAULTS, B-2171): BHR B12 was filed (`evt_2023_11_02_BHR_B12`, +5, flagged; §2h). |
| 47 | GEO, IRQ, KWT | B-761, B-762, B-764 | IRQ B9 +5 (Passive → Acting); KWT joint statement not filed (no Foreign Minister named in a primary); D3 ninth column; IRQ 2022 SIPRI order | Kept; file when named |
| 48 | LBN, OMN, SYR | B-766…B-769 | OMN two flagged B9 (Oslo Forum +5; each lifts passivity); LBN call tier and host in-kind D3 (+3.3 without); SYR transitional President; SYR recognition date 2011 | Kept, flagged |
| 49 | YEM, LIE, LUX, MCO | B-771…B-774 | LUX Acting → Confronting on B9 joint statements (+37.5 without); LIE minister by continuity, B11 unchecked until gesetze.li is read; YEM speakers; MCO non-vote on A/DEC/80/506; Kallas letter for BEL ESP SVN PRT | Kept, flagged |
| monthly | 45 + light | B-854, B-855 | 16 Oct 2026 joint statement filed for EGY TUR QAT JOR MYS IDN SAU DZA ZAF PAK OMN LBY SOM (west-bank, unscored), actor names from earlier events; not filed for DJI KWT LBN SDN SYR YEM; `evt_2026_10_19_GBR_B9` | Kept, flagged |

### 2d. Site and wording

- [ ] **Contact address:** create it and set `CONTACT_EMAIL` in `apps/web/lib/site.ts` (now `null`; About and Reply pages follow it); fill `{CONTACT}` in `changes/launch.md` and `docs/drafts/index-launch.md` (B-152 (1)).
- [ ] **Standpoint text** on the About page: the spec's paragraph is quoted with its date; replace it by a signed first-person statement if you want (B-152 (2); P-10 Before line).
- [ ] **Launch note** `changes/launch.md`: fill `{DATE}`, `{URL}`, `{CONTACT}`, recompute the counts after publishing, delete the top comment. **Update (T-H-PREP, B-2226):** everything except `{CONTACT}`, `{DATE}` and the counts that publication fixes is filled; the preview values are in comments. The corrections sentence is now a count, `{N_CORRECTIONS}`. The note is written for rc.2 and rc.3 merged as proposed, with the alternatives in its comment.
- [ ] **Flip note** `docs/drafts/index-launch.md`: its top comment lists the six steps (braces, counts, changes since the scorecard, reviewers, French version read by a native reader, delete the comment). **Update (T-H-PREP, B-2226, B-2227 (4)):** filled except `{CONTACT}`, `{REVIEWERS}` and the flip's band counts. The French versions of both notes are not written.
- [ ] **API shape change:** the JSON dump's main file no longer holds events and sources; they are in parts by record type and year (B-859). Accept, or ask for another layout before the launch.
- [ ] **Corrections log empty at launch:** `data/corrections.yaml` is `[]`; docs/08 §5 asks for a first entry, which needs a published event (see §3).
- [ ] **Compare palette:** `--cmp-3` (#7B4B94) is a muted purple, kept because docs/05 §3 defines it; swap it if you want (B-465 (7)).
- [ ] **Score-bearing API examples on the Data page** in scorecard mode, with a note: kept (B-152 (3)).
- [ ] **`CLAUDE.md` commit-trailer line** names Opus 5.5; sessions since 2026-10-05 ran on Sonnet 5.5 and Opus 5.5 by task (HANDOFF 1.6). Only you edit `CLAUDE.md`.
- [ ] **Old previews:** the preview `p12-check` and the public previews of data PRs at `*.gaza-accountability-index.pages.dev` (noindex) are kept; deleting deployments is your call (B-170, B-173 (4), (6)).

### 2e. Flagged readings of the finish plan (2026-11-08 to 2026-11-10)

Every reading the finish plan flagged, with its B-id and the default the unattended run adopted. Read each with its event or lead and the session's table: `docs/review/monthly-2026-11.md` §11 (T-F-HOUSE, T-F-UNDOCS-1/2/3, T-F-W1 to T-F-W9, T-F-METHOD, T-F-V3) and `docs/review/light-protocol.md`, sections "Completion of 2026-11" (T-F-L01 to T-F-L25) and "Verification of 2026-11 (second pass)" (T-F-V1 to T-F-V3). Cross-country readings are in §2b, the three proposals in §2a. No reading below changes a band unless the row says so. Rows that the P-23 pass of 2026-11-10 settled or moved say "Update (T-G-…)" in their last cell; its own defaults and readings are in §2f and §2g.

**Documents on hosts that refuse scripts, UNRWA 2025 and Article 19 (T-F-UNDOCS-1/2/3)**

| Item | B-ids | Question | Default |
|---|---|---|---|
| DZA B5 | B-875 (1) | `evt_2024_11_21_DZA_B5` (+8): Algeria welcomes the warrants and calls on the ICC's members to execute them, without committing its own authorities (R2); Acting +37 → Confronting +45 | Keep (R2 as decided) |
| BEL B3 | B-875 (2), B-2107 (7) | Quotes from an OCR of the scanned declaration (English model); BEL and BRA B3 events have no `points_rationale` | Keep; add a rationale at the next edit Update (T-H-DEFAULTS, B-2172 (3)): rationales were added to the B3 events of BEL and BRA, and of ESP, IRL, TUR and ZAF. No points changed. |
| BRA B3 | B-875 (4) | Direction still unverified: the declaration `192-20250917-int-01-00-en.pdf` sits behind the ICJ's human check | Keep on Brazil's stated purpose; read it in your browser. Update (T-G-BLOCKED, B-2120): both Wayback captures are 403 pages, UNISPAL has no copy; the Ministry's note no. 336 (23 Jul 2025) added as evidence; direction still on stated purpose |
| 16 Oct 2026 statement | B-875 (3) | Ministers named from other governments' documents (PAK, OMN, GBR) and Saba; west-bank, unscored | Keep |
| D3 2025 table | B-877 (1), B-2107 (3) | The PDF is a "final-DRAFT" capture of 21 May 2026; 20 states lose D3 (+8) from 2026-01-01 (12 with no 2025 row, 8 not above 2022: JPN, NLD, QAT, SAU, TUR, KWT, MLT, PHL) | Keep; re-read the table if UNRWA publishes a revision |
| D3 margins | B-877 (3) | Narrow increases: IND (in kind included), BEL, CAN, FRA | Keep (nominal USD comparison, B-713) |
| SYR D3 | B-877 (4) | Syria's first +8 rests on in-kind host amounts (preview +26.1, Acting) | Keep as for JOR and LBN; you may drop it |
| OMN D3 | B-877 (5) | Tier read on pledges (received amount below 2022) | Keep |
| JPN, NLD D3 | B-877 (6) | No restored (+5) event after an ended increased tier | No event |
| ROU, SWE, USA D3 | B-877 (7) | No 2025 row | No change |
| Article 19 | B-879 (1)–(4) | Ecuador on 10 May 2024, session boundaries, "non-vote" label, letters as of their date | Keep (proposal in §2a) |

**Full-protocol waves (T-F-W1 to T-F-W9)**

| Country | B-ids | Question | Default |
|---|---|---|---|
| FRA | B-881 (1), B-884 | `evt_2026_09_22_FRA_B9` at +5 on a general Geneva Conventions passage (+2 alternative; B9 capped) | Keep +5 |
| FRA, QAT | B-881, B-884 (2) | The Franco-Qatari declaration of 21 Oct 2026 filed for both (done by T-F-W8) | Keep |
| FRA | B-884 (3), (4) | "Precautionary measures" on arms components (14 Oct 2026) as A6; ESP and FRA flotilla cases as E3 | A6 only with an official document; not E3 |
| ESP | B-881 | Three B9 events from the P-23 list; the Minister of 5 Jan 2026 named by continuity | Keep |
| USA | B-885 | The designation of the ICC itself (9 Oct 2026) as a new B7 instance (USA already at −100) | No new event |
| EGY, TUR, IND | B-889 | `evt_2026_10_11_EGY_B9` +5; the mediators' statement of 20 Aug 2026 at +2; IBSA at +2; a text file extracted from archived bytes (MEA) | Keep all |
| TUR, EGY, SAU, ARE, QAT, JOR | B-890, B-917 | The eight Arab-Islamic ministers' four West Bank statements of 2026 (west-bank, unscored); IDN and PAK listed in P-23 | Keep |
| ITA | B-893 (1), (2) | `evt_2026_10_07_ITA_B9` +2 (general call); `evt_2026_09_22_ITA_B9` dated from the Ministry's release | Keep |
| NLD, AUS | B-893 (3), (4) | `evt_2026_10_27_NLD_B9` (written answer signed by two ministers); `evt_2026_10_14_AUS_B9` (joint statement with the King of Jordan) | Keep |
| ITA | B-893 (6) | Suspension of the 2003 defence memorandum (press only): no indicator | No event |
| BEL | B-894 | A8 Royal Decree of 18 Jan 2026 (overflight ban), read but not archivable (`lead_20261109_BEL_1`, about +5); C4 draft decree; E1/E3 (`lead_20261109_BEL_2`) | Update (T-G-BLOCKED, B-2119): the Moniteur PDF of 22 Jan 2026 recorded from its Wayback capture and `evt_2026_01_22_BEL_A8` (+5) filed as one instance (default adopted, §2f; BEL +67 → +72); the Walloon decree of 27 May 2024 also filed (B-2133, decayed); new `lead_20261110_BEL_3` (Liège seizure) |
| NOR, AUT | B-897 | `evt_2026_09_24_AUT_B9` and `evt_2025_09_25_AUT_B9` at +2; one NOR event for 24 Sep 2026 (the West Bank sentence not a second event); `evt_2024_09_28_NOR_B9` +2; 2025 General Debate dates (25 Sep); AUT source a draft PDF | Keep all |
| DNK | B-899 | The Danish answer to S 367 (possibly B9 or C4) and ft.dk documents need an Internet Archive item | Yours, if wanted. Update (T-G-BLOCKED, B-2125): the answer's file is known from oda.ft.dk (Dokument 1230891, 22 Sep 2026), but ft.dk and Save Page Now answer 403; an Internet Archive item you upload is the route |
| SVN | B-906 (3) | `evt_2026_09_29_SVN_B10` (−5): the Prime Minister's "no genocide in Gaza under international law" from the Government's release (+38.3 → +33.3, Acting either way) | Keep |
| HUN | B-906 (1) | Three E2 police bans (13 Oct, 18 Oct, 8 Nov 2023): the police texts name the conflict, not Palestine solidarity | Keep (unscored) |
| GRC | B-906 (4), (5) | Two B9 at +2 (general calls); date 24 Sep 2026 from the UN page | Keep |
| BRA | B-910 (1) | `evt_2025_07_28_BRA_A6` (+10, standing, from two speeches; start date unknown); +41.3 → +51.3 | Keep `confirmed` from 28 Jul 2025 |
| CHN, RUS | B-910 (2) | The joint statement of 20 May 2026 as each President's B9 (+2) | Keep |
| BRA | B-910 (3), B-912 | IBSA at +2; `lead_20261109_BRA_1` (B12 recall of Feb 2024, would be +5 standing) | Keep; lead until the Ministry's text |
| COL | B-913 (1) | `evt_2024_08_14_COL_A6` ended 2026-10-13 (Decree 1514; the Diario Oficial date not read); +38.1 → +28.1 | Keep 13 Oct |
| ARG | B-913 (2) | `evt_2026_10_06_ARG_C2` (defence memorandum, text unpublished; date inferred from "el martes") | Keep (no score effect, C at cap) |
| ARG | B-915 (1) | President's speeches of 15 Oct and 2 Nov 2026 not naming Gaza (R7) | Not filed (literal rule) |
| QAT | B-920 (2), B-2106 | Arabic originals quoted, English from the Diwan's page read in the browser; `evt_2026_10_13_QAT_B9`, `evt_2026_09_22_QAT_B9_2`, `evt_2026_10_21_QAT_B9` | Accept |
| JOR | B-920 (3), B-2107 (4) | Speech from the Throne of 2 Nov 2026 not filed; two B9 events on 22 Sep 2026 (joint statement +2, the King +5) for JOR and QAT; file headers brought into line by T-F-CHECKUP | Keep |
| JOR | B-950 (2) | `evt_2024_11_21_JOR_B5` on a press-conference answer the Ministry publishes in direct quotation | Keep |
| SAU | B-920 (5), B-950 (3) | `lead_20261109_SAU_3` (Shura address; spa.gov.sa refuses the Internet Archive); `lead_20261109_SAU_4` (stay permits as D5) | Update (T-G-BLOCKED, B-2123): the Shura address filed from the official gazette Umm Al-Qura (`evt_2026_09_30_SAU_B9`, +2, no score effect, B at cap); SAU_4 stays a lead |
| MAR | B-921, B-922 (4) | Six B9 events of the King (addresses read on his behalf), session translations; `evt_2024_11_26_MAR_B9` +5; Throne Day 2024 not filed; MAR +3 → +8 | Keep |
| MAR | B-950 (4) | `lead_20261109_MAR_5` (two complaints, E3) | Keep as a lead |
| IDN, EGY | B-926 (1) | The Egypt–Indonesia joint statement (11 Oct) and the President's press statement (12 Oct) may be one occasion | Keep the joint-statement event |
| DZA | B-926 (2), B-2107 (6) | `evt_2026_10_08_DZA_B9` +5 on "آلة الإبادة" (machine of extermination); the summary does not name it | Keep |
| MYS, IDN | B-926 (3)–(5) | `evt_2026_09_26_MYS_B9` +5; joint leaders' statements filed for the head of government; IDN actor corrected in place | Keep |
| IDN, DZA, NGA | B-952 | `lead_20261109_IDN_3` (complaint "under study"); `lead_20261109_DZA_2` (march refused: E2 once the letter is archived); NGA E2 none-found | Keep |
| W1–W9 | B-2107 (2) | Seven E `none-found` entries record no query text (CHN E1, E3; RUS E1, E3; ARG E1; BOL E2; CHL E1) | Keep (unscored); record the queries next run Update (launch-plan run, B-2217 (4)): still not done. T-H-MF-4 did not run them; they are handed on in P-23 Also (T-H-V1). |

**Light-protocol completion (T-F-L01 to T-F-L25)**

| Country | B-ids | Question | Default |
|---|---|---|---|
| NZL | B-928 (1) | RIMPAC 2024 with Israeli participation as A5 | Not A5 |
| UZB | B-928 (2), B-954 | President's CICA address (15 Oct 2026) as a +2 call; Tashkent rally penalties (29 Oct 2023) as E2 | Not filed; lead |
| KAZ, KGZ | B-953 | A/79/572 co-sponsorship as A7 or B9 (the document could not be archived) | Not filed (§2a); the letter is archived since 2026-11-10 (B-2121) |
| BGR | B-932 (1), (2), B-959 | PM's readout of 16 Jul 2026 (R4); health cooperation plan (C2, press); `evt_2023_10_20_BGR_E2` (Sofia ban: actor municipal, scope `gaza`) | Lead; lead; keep |
| ROU | B-932 (3), (6), B-935 (1), (2), (4), B-960 | Evacuation flight of 31 Aug 2026 (one D4 event per programme); defence contacts not A5; HG 1155/2023 not D5; Prosperity Guardian not A5; Law 86/2024 and Parliament's declaration not filed; ANCEX export figures (context only); `lead_20261109_ROU_7` | Keep as filed; leads |
| PRK | B-932 (4) | A5–A8, C4 `none-found` (no relations); C5, C6 `no-data`; stricter: A6, A7, C4 `no-data` | Keep |
| MDA, MNG | B-935 (3), B-961 | MDA meeting of 4 Feb 2025 not A5; MDA customs seizure (smuggling) a lead; MNG row `1988-11-22` from A/43/863 | Keep |
| ATG | B-938, B-964 (1) | B8 row from the 2011 General Debate statement (+3); flag-state notice of 29 May 2025 as A6 (`lead_20261109_ATG_3`) | Keep; lead |
| BRB, SVK | B-938 (1), (2), B-964 (6) | Ministry statement of 10 Sep 2025 (no speaker); SVK PM's 2024 statements; BRB court claim struck out | Not filed |
| SVK | B-938 (3)–(5) | Overflight denial in the Iran conflict (not A5/A8); position against the EU–Israel review (not C1/B10); the research programme (C2?) | No event |
| UKR | B-964 (2)–(5) | Unsigned Ministry comments; Foreign Minister's post of 3 Aug 2025 (press only); Berlin Declaration of 12 Dec 2024 (not filed for the six EU/UK signatories either) | Leads; not filed |
| CUB | B-941 (1), (2), B-967 (1)–(3) | `evt_2026_07_30_CUB_B9` and `evt_2026_07_26_CUB_B9` (digressions; they end the passivity penalty, +29 → +44, Acting → Confronting); the 28 Oct 2026 embargo-debate speech (date unsettled); 14 Aug 2026 not filed | Keep; file the speech once a UN record dates it |
| ECU, DOM | B-941 (3)–(5), B-967 (5) | Armoured vehicles, JETCO meeting, police items, attaché visit: not A5 or C2 | None-found |
| CRI | B-967 (4) | Sala IV ruling of 8 Sep 2026 (flag detention) as E2 | Lead until the ruling is archived |
| JAM | B-944 (3) | PM's 26 Sep 2025 address says "the Palestinian Territories", not Gaza (R7) | Lead (your R7 decision, §2b) |
| HND | B-970 (1) | `evt_2026_08_16_HND_C2` raised to `confirmed` on Israel's own release (+1 Acting → −2 Passive) | Keep |
| GTM | B-970 (2), (3) | FTA signed 2022, in force 2024 (C2 counts signature since Oct 2023); Ministry statements without a speaker | Not filed |
| PRY | B-947, B-973 | `evt_2025_11_24_PRY_C2` raised to `confirmed` (signatories differ between sources); `evt_2026_10_07_PRY_C2` (health agreement, an earlier convenio exists); `evt_2024_12_09_PRY_B6` (President's AFP interview, `reported`, −4) | Keep |
| NIC | B-947 (6), B-973 | Government articles of Oct and Nov 2024 not read (Wayback 429); `lead_20261109_NIC_5` | A later session reads them |
| FJI | B-976 (1) | Three E2 events (police, `corroborated`); the 2 Jun 2026 one is an order to stop chanting | Keep (unscored) |
| VCT, URY | B-976 (2), (3) | VCT row moved to 2011-08-29 (Ministry statement); URY_3 President's words on the warrant | Keep; no event |
| VEN | B-976 (4) | Bloomberg report of Venezuelan crude to Israel (C3 is generated) | Note only |
| PNG | B-978, B-984 | Row `1995-01-13` from the joint communiqué establishing relations (+3); `lead_20261110_PNG_4` (B10 −5 if read as citing Gaza; would end the passivity penalty, −45 → about −35) | Keep the row; lead |
| SLB, FSM, MHL, PNG, VUT, KIR | B-979 | Israel as a Pacific Islands Forum partner (collective decision) | No event |
| NRU | B-985, B-2103 (b) | `evt_2026_09_23_NRU_B6` (Rome Statute withdrawal, scope `related`; depositary notice read live) | Keep `related` (as BFA, VEN); C.N.378.2026 still not archivable (treaties.un.org blocks Save Page Now, B-2122): an Internet Archive item is the route |
| TUN, EST | B-989, B-990 | TUN row `1988-11-15` from A/43/828 (+3); `evt_2026_10_16_EST_B9` at the call tier | Keep |
| FIN | B-992, B-2103 (a) | `evt_2023_10_07_FIN_A3` (−15 standing from the window's start; production began 16 Jun 2025); FIN +33 → +18 | Keep |
| LVA | B-996 | `evt_2024_01_05_LVA_E2` (one origin, municipal actor) | Keep (unscored) |
| KHM | B-2003, B-2008 | `evt_2025_12_01_KHM_C2` (labour-mobility framework, `corroborated`); +14 → +7 | Keep |
| BRN, PHL, ASEAN | B-2002, B-2004, B-2007 | Unsigned BRN statements; the ASEAN–GCC–China statement (no named signatory); the Philippine halt on new Israeli arms contracts | Not B9; not filed; context only |
| SGP, THA | B-2009, B-2010 | Two SGP E2 bans reaching both sides; `evt_2024_06_06_THA_B9` signatory read as the PM (B-444) | Keep |
| VNM, SGP | B-2012, B-2015 | `lead_20261110_VNM_1` (+2 once an official copy is archived); an agreement signed before the window and in force within it is not C2; `lead_20261110_SGP_1` (A3) | Keep |
| AFG, TLS, BGD | B-2011, B-2013, B-2014 | Thin bases of the `none-found` entries | Keep (no-data the alternative) |
| MDV | B-2019 | `evt_2025_09_27_MDV_B9`; `lead_20261110_MDV_3` (B5); `lead_20261110_MDV_4` | Keep; leads |
| LKA, PAK, NPL, IRN | B-2018, B-2020, B-2021, B-2017 | Protester arrests as leads; PAK_1 not E2, PAK_2 lead, PAK not D5; NPL_1 C2 once signed; IRN_2 +5 once the official text is archived | As stated |
| BIH, MLT, ALB, HRV | B-2023, B-2025, B-2026, B-2028 | BIH row (month-level "ties"); MLT D4 date moved to 29 Aug 2025 (renamed in place, B-2105 (d)); ALB reports not A5; Sarajevo and Croatian cases not E2 | Keep |
| PRT, SMR, VAT | B-2030, B-2032, B-2034 | `evt_2024_06_21_PRT_A6` (about +7); `evt_2025_07_29_SMR_B9` +5; `evt_2025_09_17_VAT_B9` +5, `evt_2025_10_05_VAT_B9` +2 | Keep |
| SRB, MNE | B-2031, B-2033 | Serbia's general suspension not A6; the Elbit drone factory not C2 yet (you may order it at −10 `corroborated`); MNE post-holders decide `lead_…_MNE_1`; Lajes stopover not A5 | Leads |
| BEN, CAF, CIV | B-2038, B-2041, B-2042 | Fifteen entries `none-found` on searches where the Government sites could not be listed | Update (T-G-RS-2, B-2157): re-checked on Government sources (Benin's 104 Council of Ministers reports, Côte d'Ivoire's portal search, the Central African Primature's site from June 2025); kept `none-found` (default adopted, §2f) |
| BDI, CIV, BFA | B-2037, B-2042, B-2039 | Stabilisation-force delegation (lead); a municipal twinning is not C2; credentials of Israel's ambassador not an indicator act | Leads; no event |
| CMR, COD, DJI | B-2044, B-2045, B-2049, B-2050 | Export-credit contract not C2 (lead); COD consultations memorandum as C2 (two events, ACP read as press); DJI President adopting the Commission's finding at +5; CMR BIR training not A5 | As filed |
| ETH, GHA, GIN, GAB | B-2052, B-2054, B-2055, B-2057 | `evt_2025_02_04_ETH_C2` (press only; Passive → Enabling); GHA Belgrade speech (lead, +2 if the press text is accepted); GIN unsigned declaration; GAB crude exports outside v1 | As filed |
| KEN, LSO, MDG, GNB | B-2060, B-2062, B-2063, B-2064 | KEN E2 dispersal (`corroborated`); KEN recognition from press (no row); `lead_20261110_LSO_2`; MDG row dated 15 Nov 1988 from the document (registry 16 Nov); GNB flag removals fit no indicator | As filed |
| MWI, NAM, MOZ, MUS | B-2069, B-2070, B-2071 | MWI two C2 labour instruments (Passive → Enabling); `evt_2024_11_22_NAM_B5` on a statement delivered by the Executive Director (Acting → Confronting; press only, B-2105 (b)); NAM A8 day; Maputo port lead | Keep; leads |
| RWA, SEN, SOM, SSD | B-2073, B-2074, B-2076, B-2077, B-2078 | RWA meeting not A5; Dakar refusal (lead); the Hague Group statement as a SEN B9 lead; SOM Arkia permit not A8; SSD framework (lead); SEN +18.8 from a C3 row | Leads |
| SYC, TGO, TCD, TZA | B-2079, B-2080, B-2082, B-2084 | SYC visa agreements as C2 (+1.5 → −9, Acting → Passive) and `evt_2024_02_23_SYC_B9` +5; TGO memorandum "paraphé" as C2; A5 leads | Keep; leads |
| CYP, BHR, ZMB, ZWE | B-2085, B-2086, B-2087 | CYP exercises not A5; BHR pre-window C4 policy not counted; BHR row `1988-11-15`; BHR B12 (return of 2 Nov 2023) undecided; ZMB debt restructuring not C2, consultations memorandum C2 once archived; ZWE and BHR E2 leads | As stated Update (T-H-DEFAULTS, B-2171): BHR B12 was filed at the recall tier, flagged. |
| KWT, OMN, LBN, SYR, IRQ, GEO | B-2088, B-2089, B-2090, B-2091 | KWT row on the letter's date (one day after the registry) and OMN row; LBN B9 +5 on one clause; SYR B9 +5 on "criminal Israeli war"; IRQ B9 on a garbled text layer; GEO interior memorandum (C2 once archived); GEO not A5; KWT E2 lead | Keep; leads |
| SYR | B-2105 (c) | `lead_20261110_SYR_1`: a 2026 renewal of an inherited boycott as C4 | Update (T-G-LEADS-7, B-2151 (2)): Decree No. 109 of 17 May 2026 archived (scanned, no text layer); Article 112 read on the page image as applying pre-window boycott law to free zones: not a new C4 ban (default adopted, §2f) |
| YEM | B-2092 | Cairo and Doha +5 readings; the Sana'a authorities' acts not the state's (B-773) | Keep |
| LIE, MCO, LUX | B-2093, B-2094, B-2095 | B11 from own ordinances (§2b); LUX B5 +8 on a generic Rome Statute commitment (as ESP); the settlement-goods bill a lead; `evt_2024_12_23_LUX_B5` French summary | Keep |

**Verification (T-F-V1 to T-F-V3)**

| Item | B-ids | Question | Default |
|---|---|---|---|
| Fixes in place | B-2102, B-2104, B-2106 | Seven reviewed events fixed by T-F-V1 (FIN A3 locator and summary, NRU B6, KGZ B9 attribution, TJK C2, CUB B9 and summaries, NZL B9 French), French summaries and apostrophes by T-F-V2, four French summaries by T-F-V3; no event moved to leads, nothing published | Accept |
| Recognition rows | B-2103 (c), (d) | ATG row on the registry date; PNG row from relations | Keep, flagged |
| Lead sources | B-2103 (e) | Government pages filed as `kind: press` in leads | Keep the convention (§2b) |
| Replays | B-2105 (e), B-2107 (1) | 24 sources of T-F-V3 and two lead sources (KEN, GHA) do not replay as recorded (captures of 2026-11-09 answered with a 404 page or a redirect; the Pakistani release of 2026-11-04) | Update (T-G-WAYBACK, B-2112): of the 24, 1 replays now, 7 redirect to other bytes, 16 answer 404 or 403; the KEN and GHA lead sources replay; re-capture with `--root` after another check (§5) Update (T-H-WAYBACK, B-2176): after the third check, 63 rows are left (§2b). |
| Soldiers' names | B-2107 (5) | CZE_1, CZE_2, GRC_1 name individual soldiers | Done by T-G-HOUSE (B-2111 (2)) |

### 2f. Defaults the P-23 pass applied (2026-11-10 to 2026-11-11), each reversible

The run of 2026-11-10 took this list's recommended default wherever its cards said so, and a few defaults of its own where a lead or an entry needed a reading. Each is recorded in its B-row as "default adopted in the unattended run of 2026-11-10 (CHECKUP §x, B-nnn)" and in the `author_checks` of its `T-G-…` report line. Every event named below is `reviewed` and unpublished, so reversing one means excluding it from `publish:events` (`--exclude id`) or fixing it in place; nothing needs a correction entry yet. Scores are the preview of 2026-11-11 (rc.1).

| B-id | § | Default applied | Effect (preview) | To reverse |
|---|---|---|---|---|
| B-2111 (1) | §2a, §7 | The six hand `has-events` entries whose only events are scoped `related` or `west-bank` set to `none-found`, each note naming the event (BFA, MLI, NER, NRU, VEN B6; SGP B11), as ESP and IRL (B-860 (1)) | None (the events are unscored) | Set the six back to `has-events` |
| B-2111 (2) | §2b | Soldiers' names replaced by "an Israeli soldier" in the CZE and GRC leads, the CZE, GRC and MAR assessment text and row B-908; the `title` of three NGO sources shortened to "name omitted" (a departure from verbatim titles) | None | Restore the three titles from the pages |
| B-2112 (5) | §5 | Issue #14 left open: 63 sources still do not replay after the second check | None | Close #14 if you accept the replay lag Update (T-H-WAYBACK, B-2176): still open after the third check, with 63 rows left. |
| B-2113 (6) | §5 | The 160 KB Lighthouse budget was **not** raised: PR #16 is under 150 KB since messages are precompiled (`82c7b69`) | None | — (merge or hold PR #16) |
| B-2114 | §2a | Rule 8 option (a) enforced by a build gate, PR #17 (not merged) | None in scorecard mode | Close PR #17 if you choose option (b) or (c) |
| B-2115 (2) | §2b | `SAU,1988-11-16` from A/78/846 read as Saudi Arabia's own letter (B-950 (1)) | SAU +26 → +29 | Remove the row (B8 back to `unchecked`) |
| B-2115 (3) | §2b | 13 light-protocol rows from A/78/846 alone, flagged (BLR, BRN, CRI, DMA, KHM, LBY, NIC, PHL, PRK, SVK, UKR, VUT, SDN) | +3 each; CRI −1 → +2, PHL −2 → +1, SVK −1 → +2 (Passive → Acting) | Remove the rows (B8 `unchecked`, or `no-data` with the note) |
| B-2118 (1) | §2b | `evt_2026_01_27_KAZ_C2_3` filed: a memorandum of intent to conclude a visa exemption agreement read as a cooperation instrument (as FJI, MDA, TJK) | None (C at cap) | Exclude it |
| B-2119 (4) | §2e | `evt_2026_01_22_BEL_A8`: the Royal Decree of 18 Jan 2026 read as one A8 instance, not as a policy | BEL +67 → +72 (Confronting) | Exclude it; A8 `none-found` |
| B-2128 | §7 | ARE A5: the Ministry's statement of 8 Sep 2026 that intelligence "continues to be communicated" not counted (no link to the Gaza campaign) | None (alternative −5) | File an A5 event dated 2026-09-08 |
| B-2130 | §7 | `evt_2025_11_20_AZE_C2`: the protocol of the 4th meeting of a pre-war Joint Commission read as a new instrument (R18) | None (C at cap) | Exclude it |
| B-2133 | §2e | `evt_2024_05_27_BEL_A8`: Wallonia's ministerial decree of 27 May 2024, regional and annulled on 29 Apr 2025, kept as a dated instance | None (decayed) | Exclude it |
| B-2134 (3) | §2a | Nothing filed from the UN's automatic transcripts | None | Decide the rule in §2a |
| B-2135 | §7 | CMR: the Government's agreement of 6 Mar 2026 with the company Ekobell not C2 (no Israeli state party) | None (alternative −10) | File C2 from MINADER Infos no 0010 |
| B-2136 | §7 | `evt_2025_05_14_DEU_B6` (−10): the Chancellor's "grundsätzlich muss ein israelischer Premierminister nach Deutschland reisen können" read as a position against executing the warrant | DEU −4 → −29 with B-2138 (**Passive → Enabling**) | Exclude it; the lead reopens |
| B-2137 | §7 | `evt_2023_12_05_EST_E2`: a police fine for a slogan, later annulled, kept | None (E unscored) | Exclude it |
| B-2138 | §7 | `evt_2023_10_07_DEU_A3` (−15, standing): Rheinmetall's F-35A centre fuselage sections, dated from the window's start as Finland (B-2103 (a)) | See B-2136 | Date it July 2025 or 18 Sep 2026 (same score today), or exclude it |
| B-2140 (1) | §7 | `evt_2026_09_24_IRL_B9` at +5: aid "deliberately impeded" read as a named violation | None (B9 at cap) | +2 |
| B-2140 (3) | §7 | `evt_2024_11_22_IRL_B5` stays `corroborated` after the Justice Minister's procedural answer | None (B clipped) | Raise to `confirmed` |
| B-2143 | §7 | ITA: the Under-Secretary's written answer of 11 Dec 2025 on the overflight and the Foreign Minister's answer of 27 Nov 2024 not filed; B5, B6 `none-found` | None (alternatives: B6 −10, ITA +12.6 → +2.6; or B5 +8) | File one of them |
| B-2145 (1) | §7 | `evt_2025_10_28_MUS_B9` at +5: "has forcefully condemned Israel for its violations of humanitarian law" (unrevised Hansard) | MUS +1 → +6 | Exclude it (a standing position, not a new statement) |
| B-2145 (2) | §7 | MUS: the answer to PQ B/886 of 2 Jun 2026 not filed (Gaza named for 2009 only, R7) | None (alternative +2 lifts passivity, MUS about +23) | Archive Debate No. 13 of 2026 and file it |
| B-2148 (1) | §7 | `evt_2025_09_27_ROU_B9` (+2) from the Ministry's release in AGERPRES's press-release feed (as the Presidency-report route, B-569) | ROU −8 → −6 | Exclude it; the lead reopens |
| B-2148 (2) | §7 | Romania's 2026 medical-evacuation flights read as the same D4 programme | None (alternative: a +5 event of 31 Aug 2026 under R11) | File a new D4 event |
| B-2151 (1) | §7 | A ratification inside the window of an instrument signed before it is not C2 (Israel–South Sudan framework agreement, 17 Jul 2023) | None | File C2 at ratification |
| B-2151 (2) | §7 | SYR: Article 112 of Decree No. 109 (free zones) applies pre-window boycott law; not a new C4 ban | None | File C4 |
| B-2153 (1) | §7 | `evt_2024_12_26_UZB_D4` (+5) scoped `gaza` although no archived text names Gaza; decree PF-133 not read as D5 | UZB +21 → +23 | Scope `related` (unscored); D5 event |
| B-2153 (2), (3) | §7 | `lead_20261111_URY_6` (a minister's own posts) and `lead_20261110_ZMB_2` (two independent press publishers) kept as leads | None (alternatives: URY B9 +2 or +5; ZMB C2 −10 × 0.7) | File them |
| B-2155 | §2b | Re-search readings: SYR Paris mechanism not A5; Iran's espionage law of Oct 2025 not A7 (`lead_20261111_IRN_3`); IRGC shipping ban not A8; Dubai Airshow bar not C6 (`lead_20261111_ARE_4`); KWT C5 `none-found` despite the KIA non-disclosure law | None | File IRN A7 (standing from 1 Oct 2025) or ARE C6 once archived; KWT C5 `no-data` |
| B-2156 | §2b | The 38 re-searched entries kept `none-found` | None | — |
| B-2157 | §2b | BEN, CAF, CIV: the 15 entries kept `none-found` after the Government sources | None | Set CAF's five back to `unchecked` (no Government source before June 2025) |
| B-2158, B-2160 | §7 | `none-found` kept after the official-language searches (292 entries of KHM, LAO, MMR, WSM, BTN, LKA, AFG, BGD, BRN, SGP, CHN, MYS) | None | — |
| B-2159 (3) | §7 | Not filed: Sri Lankan PTA detentions and the HRF complaints, the Afghan authorities' PM (B-742), a Bangladeshi NGO's evacuation plan, the Malaysian Finance Minister II's statement and assembly permits, a Chinese investment classification, Singapore's Sar-El statement, Sri Lanka's Red Sea deployment | None | — |
| B-2164 (9) | §7 | 8 AFG entries rest on Dari and 3 LKA entries on Tamil alone; kept `none-found` | None | A Pashto or Sinhala search Update (T-H-RS, B-2216): the Pashto and Sinhala searches were done, with no event; status kept. |

### 2g. Readings the P-23 pass flagged (not defaults)

| Item | B-ids | Question | Default |
|---|---|---|---|
| Band changes to review before publishing | B-2136, B-2138, B-2115, B-2165 | Preview of 2026-11-11 against the data of 2026-11-10 at the same date: DEU Passive → Enabling (B6 and A3); CRI, PHL, SVK Passive → Acting (A/78/846 rows); GTM Passive → Acting (row from its own statement); 24 other countries move by 2 to 5 points (BEL, MUS, NZL on new events; ROU and UZB on a new event and a recognition row; 19 on a recognition row alone) | Read the four rows and the two DEU events before `publish:events` |
| Recognition rows from relations and agencies | B-2115 (5), B-2162 (10) | Relations with the State of Palestine read as recognition (UZB, TKM, TJK, LAO, GRD, KAZ, as PNG, DOM, KNA, LCA); Khovar and KPL read as state documents; the state's date kept over the registry (TJK, LAO, GRD, GTM); KGZ first of the month (B-178) | Keep (no score depends on the day) |
| Joint statements' own copies | B-2117, B-2162 (9) | Türkiye's, the UAE's and Qatar's copies added as evidence; no copy names a minister, so the actors stay named by continuity (B-855); Qatar's copy of 16 Oct omits Pakistan and South Africa | Keep |
| Labour protocols under pre-war agreements | B-2118 (3) | `evt_2025_12_22_LKA_C2` and the three protocols inside `evt_2026_02_26_IND_C2` may be implementing arrangements of the 2020 and May 2023 agreements (R18) | Keep as filed |
| SAU Shura address | B-2123 | The Crown Prince delivering the royal address read as the head of government's own words (`evt_2026_09_30_SAU_B9`, +2, no score effect) | Keep |
| IRL B11 confidence | B-2140 (2) | `evt_2026_06_05_IRL_B11` raised to `confirmed` on the Justice Minister's written answer (revision kept at 1, unpublished) | Keep |
| GTM FTA in force 1 Mar 2024 | B-2141 | C2 counts signature (2022), not entry into force (B-970 (2)); the Ministry's treaty profile is archived | Not filed |
| NZL joint donor statement | B-2146 (1) | `evt_2025_05_19_NZL_B9` (+2, as LTU); NZL +39 → +40, one point below Confronting | Keep |
| MAR A5 African Lion 25 | B-2146 (2) | AFRICOM's release (archived) lists Israel among participants; a US document naming no Israeli unit | Not filed (B-403 (4)) |
| CHE C5 | B-2129 | The SVVK-ASIR list's served HTML was read; the browser's terms-of-use page was not accepted; no dated decision citing Gaza | `none-found` |
| SEN E2, PHL B9, PRT A5 | B-2149 | Dakar Prefect's time-limit refusal (E2, not filed); the PCO file of the ASEAN-GCC intervention (archive by hand); the Lajes hearing record (next route) | As stated |
| TCD B6 | B-2151 (3), B-2164 (3) | Chad's Rome Statute withdrawal (C.N.291.2026) filed `related`, unscored, as the other withdrawals (§2b) | Keep `related` |
| 81st-session files read live | B-2151 (4), B-2143 (3) | SLB, SUR, TKM and KGZ texts name no Gaza (R7); leads stay open for the speech as delivered | No event |
| MYS A8 seizure | B-2159 (1) | AKPS seized at Tanjung Pelepas on 7 Aug 2026 a transit container reported as consigned to Elbit Systems (press only, `lead_20261111_MYS_2`); must the contents first be confirmed as arms? | Lead; then A8 +5 dated 2026-08-07, flagged |
| BGD Chief Adviser's 80th address | B-2159 (2), B-2134 | The Office's English PDF of an address delivered in Bengali (R4); Save Page Now failed | Your rule (§2a) |
| AIM source of lead MOZ_1 | B-2164 (8) | Replays 96,918 bytes against 99,743 recorded (text still present) | Re-capture later; add to issue #14 Update (T-H-WAYBACK, B-2176): it was re-captured with `--root` and the bytes differ, so no `archive_url_alt` was recorded. |
| BHR B12 | B-2116 | Still unreadable (bna.bh human check, mofa.gov.bh 405, Wayback 403) | `no-data` with the note at the flip if a later session from another network still cannot read it **Update (T-H-DEFAULTS, B-2171): settled.** ncc.gov.bh answers; the National Communication Centre's statement of 2 Nov 2023 was recorded from Wayback. Filed at the recall tier (+5), flagged, because the Government confirms the Ambassador's return without the word recall (BHR +16.6 → +21.6, Acting either way). |

### 2h. Defaults the launch-plan run applied (2026-11-27 to 2026-11-28), each reversible

You told the run of 2026-11-27 to apply this list's recommended defaults (LAUNCH-PLAN Part 2). Its cards also took a few defaults of their own where an entry or a lead needed a reading.

- **Where each default is recorded:** its B-row, as "default adopted in the launch-plan run of 2026-11-27 (CHECKUP §x, B-nnn)", and the `author_checks` of its `T-H-…` report line. The full list of author items is in `.claude/run-briefs/author-items-5.md`.
- **How to reverse one:** every event named below is `reviewed` and unpublished. Exclude it from `publish:events` (`--exclude id`) or fix it in place. Nothing needs a correction entry yet.
- **Scores:** from the rc.1 preview of 2026-11-27 or 2026-11-28.

| B-id | § | Default applied | Effect (preview) | To reverse |
|---|---|---|---|---|
| B-2169 (1) | §7 | Archiver text cap raised, not removed: 4,096 KB for document text, 200 KB kept for raw dataset text (PR #18, merged); D-24 amended. The 15 texts cut at 200 KB were completed; no hash, index row or filed quote changed | None | Another cap, by a code PR to `main` |
| B-2169 (4), B-2180 (3) | §2a | Nothing filed from the UN's automatic transcripts. The Tajik Foreign Minister's transcript of 26 Sep 2026 is archived (`src_20260926_un-transcripts_ga81-day5-general-debate`, line 160) but not filed | None | Decide the rule (§2a); file TJK B9 |
| B-2170 | §2b | The 7 B8 rows from A/78/846, flagged: ARE 1988-11-16, AZE 1992-04-15, EGY 1988-11-18, JOR 1988-11-16, MAR 1988-11-15, MYS 1988-11-15, NGA 1988-11-18. HUN and CZE have no row | +3 each; no band change | Remove a row (B8 back to `unchecked`, which the rule 8 gate refuses) |
| B-2171 | §2g, §7 | `evt_2023_11_02_BHR_B12` at the recall tier (+5), flagged. The Government confirms the Ambassador's return without the word recall. The card's `no-data` default was not needed, because the text was found | BHR +16.6 → +21.6 (Acting) | Exclude it; set B12 to `none-found` |
| B-2172 | §2c, §2e | ECU `recognises_palestine.since` set to 2010-12-24; NZL removed from the docs/06 §8 seed list; `points_rationale` added to the B3 events of BEL, BRA, ESP, IRL, TUR, ZAF | None | Restore the old values |
| B-2174 | §2a | 1.0.0-rc.3 drafted in PR #19: Article 19 (b) with (c); A4 (c) with each year's tier summed; D3 as a qualifying event stated; rule 8 scope (a) | Only if merged: 10 more scores and 5 bands than rc.2 (AFG, VEN, AZE, KEN, SVK) | Close PR #19, or merge #15 alone |
| B-2175 | §2a | Discussions #20 and #21 posted in category General. A Methodology category is a repository setting | None | Create the category and move them |
| B-2176 (6) | §5 | `archive_url_alt` set only where the bytes match. Issue #14 stays open. The 50 Comtrade rows lost to replay keep no replaying copy | None (scoring reads `archive/text/`) | Amend docs/06 to allow an alt whose only difference is `elapsedTime` |
| B-2177 (6) | §7 | The monthly FTS and World Bank tables replace the earlier ones (docs/06 §2) | 48 countries move in D; **CHE, LIE, NZL, POL, QAT, SWE Acting → Confronting** | — (read them before the flip) |
| B-2178 (2) | §2a | A/RES/81/1 not added to `votes.yaml`. The press release gives a recorded vote of 152-3-4; the Secretariat list says "without a vote". It is to be added with the December votes, in the minor version after rc.2 and rc.3 | None | Add it now (a minor version) |
| B-2180 (4), B-2192 (3), B-2195 (3) | §2a | The verbatim record of a General Debate speech governs over the delegation's file. Filed on that basis: `evt_2025_09_25_GHA_B9` (+5), `evt_2025_09_23_SVN_B9` (+5), `evt_2025_09_23_COL_B9` (+5, Spanish record) and the King of Jordan's 2025 address (+5). The LTU event was re-dated 23 Sep 2025 under a new id | GHA +0.6 → +4.9, COL +27.2 → +28.6; others at the B9 cap | Exclude them |
| B-2181 (3), B-2186 | §2b | UK (17 Nov) and Australian (18 Nov) settler sanctions read within the standing B11 state; no new event | None | File a B11 event |
| B-2182, B-2189 (1) | §2b | The G7 foreign ministers' Paris declaration (9–10 Nov 2026) filed at +2 for USA, DEU, GBR, FRA, ITA, CAN, JPN | DEU −23.8 → −21.8 (Enabling) | Exclude the seven events |
| B-2183 (1), B-2186 (1), B-2195 (3), B-2206 (7) | §2b | Leaders' communiqués and joint declarations, and strategic-dialogue statements, read as each signatory's B9. These are TUR–QAT of 13 Nov, QAT–CAN, MYS–FRA, QAT–DEU, CHN–JOR (24 Aug 2026) and SGP–AUS | None (B9 at its cap) | Exclude them |
| B-2192 (1) | §2b | The 16 ministers' statement of 19 Nov 2026 read as gaza and west-bank at +2 for every signatory. `evt_2026_11_19_TUR_B9` and `_EGY_B9` were corrected in place from +5 west-bank only | Lifts passivity for NER (with B-2214 (2)) | Read it as west-bank only (unscored) |
| B-2186 (2), B-2200 (1), B-2206 (7) | §2b | New York Call of 30 Jul 2025 filed at +2 for AUS, CAN, NOR, NZL, FIN, ISL. FRA, ESP, IRL and SVN are not yet filed (P-23 Also, T-H-V2) | NZL +41.7 → +43.3 (Confronting) | Exclude them |
| B-2186 (3) | §2b | The Dutch written answer of 10 Nov 2026, repeating that of 27 Oct, filed as a separate statement | None | Exclude it |
| B-2189 (3) | §2b | The EU High Representative's statement of 14 Nov 2026 not filed for EU members (no national speaker, R3) | None (CZE, HUN would gain) | File it for every EU member |
| B-2206 (3), B-2211, B-2214 (2), (4) | §2b | Joint statements lift passivity, and foreign ministers are named by continuity of the post (B-855; NER from A/79/PV.17 of 2024, the weakest) | SDN +4.5 → +24.5, MRT +5.0 → +25.0, NER +5.0 → +22.0, SOM +3.1 → +21.3 (Acting either way) | Exclude the events |
| B-2192 (2), B-2203 (2), B-2206 (4), B-2208 (4) | §2b R7 | Not filed (no Gaza): the Argentine speeches of 19 Nov, the messages of NIC, LAO and MDV, and Tunisia's statement | None (LAO would leave passivity) | File them |
| B-2206 (5) | §2b | The 53-signatory statement of 12 Nov 2026, read by the UK Permanent Representative, not filed | None | File it for each signatory |
| B-2211 (2), B-2214 (5), B-2216 | §2b R3 | Unsigned messages of NAM, OMN and TUN, and the Sri Lankan Ministry's statement of 9 Aug 2025, not filed | None | File them |
| B-2206 (6), B-2208 (7), B-2213 (3), B-2214 (6) | §2b | OCR of nine scanned messages, checked against the page images; the Arabic read with the macOS Vision framework | None | Re-read the texts by hand |
| B-2203 (1) | §2b | Fiji's diplomatic training of 15–19 Nov 2026 read as implementing the June 2026 memorandum, not a new C2 | None | File C2 |
| B-2216 (6) | §7 | `none-found` kept on the 59 re-searched entries. `lead_20261111_IRN_3` is still not A7 on the archived official law | None | File IRN A7 |
| B-2221 (9) | §4 | The "All n values" tables stay in the page (NOR LCP 0.84 s on the preview) | None | — |
| B-2223 (4) | §3 | Sample drawn as the first 10 % by SHA-256 of the id, plus one event per country not covered (227 events) | None | Draw 10 % per country (238) |
| B-2224 (5), B-2227 (6) | — | Generators of the sample and the worksheets kept outside git (`.claude/run-briefs/tools/`) | None | A code PR to `main` |
| B-2225 (3) | §2a | Events you exclude at publication: set their `has-events` entries to `none-found` with a note before the flip, or the rule 8 gate fails | Depends on the exclusions | Keep another published event under the entry |
| B-2226 (4) | §2d | Launch and flip notes written for rc.2 and rc.3 merged as proposed | None | Use the alternatives in each note's comment |
| B-2228 | §0 | This list was updated on `main` by a PR (LAUNCH-PLAN Part 4 rule 1), then merged into `data/phase1` | None | — |
| **Band changes** | §1 | Preview of 2026-11-28 against that of 2026-11-11 (rc.1): only the six D moves of B-2177 (6) change band. The run's events and rows move other countries with no band change. The largest moves are SDN, MRT, NER and SOM, from passivity (rows above). Then come the seven B8 states (+3), BHR, SEN, KWT, LBN, DJI, OMN, GHA, LKA, VNM, DEU, COL and NZL. Tables are in `docs/review/monthly-2026-11.md` §13 | Sustaining 4, Enabling 24, Passive 38, Acting 99, Confronting 28 | Read them before `publish:events` |

Readings applied where no CHECKUP default existed. Each is flagged in its event and kept by T-H-V1 and T-H-V2:

| Item | B-ids | Reading applied | Alternative |
|---|---|---|---|
| Date of a written message | B-2206 (1), B-2208 (1) | The document's own date. An undated message takes the receipt date (IRN, 19 Nov) or the transmittal date (LKA, 5 Nov) | The Committee's meeting date (23 Nov); LKA moves by up to 18 days of decay |
| Message and speech tiers | B-2180 (5), B-2206 (2), B-2208 (2), B-2214 (1) | GHA +5, BRN +2, PAK +5, SEN +5 (unattributed acts), KWT +2, BHR +2 | GHA +2; BRN +5; PAK +2; SEN 0; KWT +5; BHR +5 (no band change either way) |
| A head of state only as B9 speaker | B-2180 (5) | SVN President filed, as for LTU and BIH | Not filed |
| VNM's first B9 event | B-2204 | The President's message of 13 Nov 2026 (+2) | — (VNM +10.6 → +12.6) |


---

## 3. Review and publish the dataset

### 3a. Review

- [ ] Read PR #11's description and `docs/review/light-protocol.md` (one section per session, then "Verification of 2026-11", "Completion of 2026-11", "Verification of 2026-11 (second pass)" and the P-23 pass's tables, among them "Verification of the P-23 pass"), `docs/review/monthly-2026-11.md` (§11 holds the finish plan's tables, §12 the P-23 pass's), `docs/review/wayback-check-2026-11-08.tsv` and `wayback-check-2026-11-10.tsv`, `docs/review/launch-readiness.md`, `docs/review/score-flip-dry-run.md`. PR #11's description holds the counts of 2026-11-10 (T-F-FINAL); T-G-FINAL refreshes them. **Update (launch-plan run):** also read `docs/review/monthly-2026-11.md` §13 and `docs/review/light-protocol.md` "Launch plan of 2026-11-27" (the run's tables), `docs/review/wayback-check-2026-11-27.tsv`, `docs/review/launch-readiness.md` §6 (browser checks) and `docs/review/launch-commands-2026-11.md`.
- [ ] Decide the readings of §2b, §2c, §2e and §2g, and keep or reverse the defaults of §2f and §2h. Unpublished events are fixed in place (no correction entry); drop an event by excluding it from publication or moving it to a lead.
- [ ] Review the imported tables and their source records: `data/sources/2026/src_20261005_*.yaml`, `data/structured/unga_votes.csv`, `sipri_deliveries.csv`, `sipri_orders.csv` (B-487).
- [ ] **Sampled review (10 %), as the P-D review prompt defines it.** **Update (T-H-PREP, B-2223):** the sample is drawn in `docs/review/author-sample-2026-11.md` (227 events, the first 10 % by SHA-256 of the id plus one per country). Use the newer prompt of step 1 of `docs/review/launch-commands-2026-11.md`. It re-draws the sample, waits after each country, runs `--dry-run` first and checks `counts.unchecked`. The earlier prompt, kept for reference:

```
Read CLAUDE.md and docs/03-data-model.md §11. Review mode: sampled (docs/01-plan.md §4). For PR #11 (branch data/phase1): first print a random 10 % sample of the branch's reviewed events with their quotes and archived-text excerpts for me to check, then wait for my go. After my go: run pnpm validate and pnpm build:data; run pnpm publish:events --pr 11 to set status: published and review.reviewed_by: mzouad with today's date on every reviewed event, excluding these ids: {EXCLUDED}; run pnpm validate, commit and push the edited files; then wait for me to merge.
```

  Check each sampled event: the quote is in `archive/text/<source>.txt` at its locator; the source record's `wayback_url` opens the same page; speaker, date, tier and scope match the rules (R3, R4, R7); the French summary follows `docs/glossary.fr.md`.

### 3b. Publish and merge (on `data/phase1`)

```sh
git checkout data/phase1 && git pull
pnpm publish:events --pr 11 --dry-run [--exclude id,id…]   # read the counts first
pnpm publish:events --pr 11 [--exclude id,id…]   # sets status: published, review.reviewed_by: mzouad
pnpm build:data && jq '.counts.unchecked' apps/web/public/api/v1/build-notes.json   # 0 (rule 8, B-2225)
pnpm lint && pnpm typecheck --concurrency=1 && pnpm test --concurrency=1 && pnpm validate && pnpm build:data:check
git add -A && git commit -m "Publish the reviewed events of PR #11"
git push
gh pr merge 11 --merge                           # merge commit only, never squash or rebase
for n in 1 2 3 4 5 6 7 8 9 10; do gh pr close $n --comment "Superseded by #11"; done
gh run list --workflow deploy.yml --limit 3      # the deploy of main is green
curl -s https://gaza-accountability-index.pages.dev/api/v1/manifest.json | jq '.git, .total'
```

- [ ] `evt_2025_09_29_USA_B10` stays `draft` (it is never published).
- [ ] An event you exclude leaves its assessment entry `has-events` without a published event, and the score-mode build refuses it (PR #17). Set the entry to `none-found` with a note, or keep another published event under it (default B-2225 (3), §2h).
- [ ] After publishing: add the first `data/corrections.yaml` entry for a published event if the sampled review finds one (docs/08 §5), `pnpm validate`, commit, push.
- [ ] Confirm the country pages show their events (a full-protocol page such as `/en/country/NOR/` and a light-protocol page such as `/en/country/LBY/`).

---

## 4. Manual checks on the live site

Look at each in EN and FR after the dataset is published (B-169, B-465, B-475, B-864; `docs/review/launch-readiness.md` §5).

- [ ] **Home** (`/en/`, `/fr/`): map by band, ranking strip and week's changes, small-state dots visible at 1280 px (B-465 (4)).
- [ ] **A country page with events** (`/en/country/NOR/`, `/fr/country/NOR/`, the heaviest page): every section, events with quotes and archived links, coverage, peers by M49 intermediate region (B-861), the "All n values" tables of computed runs.
- [ ] **Methodology** (`/en/methodology/`, `/fr/methodology/`): the three display formulas render; the rc.2 wording if PR #15 is merged.
- [ ] **About** (standpoint, reviewers line), **Data & API** (dump parts listed, each under 25 MiB), **Corrections**, **Reply**, **Changes** (the rc.2 notice once `proposals.yaml` has its entry), a **monthly report**.
- [ ] **Branded Safari and Firefox:** `/en/methodology/` and `/en/embed/` (only the engines were checked, B-169, B-465 (10)). Still yours: the run used Chrome only (B-2222 (3)).
- [ ] **Share cards:** `/cards/DEU.png` and `/cards/fr/DEU.png`, and a long name (`/cards/GBR.png`); `og:image` of a country page.
- [ ] **Widget on a blank page** on another origin with the snippet of `/en/embed/` (gauge and timeline; with the country request blocked it keeps the link). **Update (T-H-BROWSER, B-2221):** checked on the preview build from a second localhost origin; it works.
- [ ] **No JavaScript:** a page with scripts disabled reads in full. **Update (T-H-BROWSER, B-2221):** 486 pages of the preview read through curl with no problem.
- [ ] **Lighthouse on the full data** (no Chrome was allowed in the run): `pnpm build:data --preview && pnpm --filter @gai/web build && pnpm --filter @gai/web lighthouse` locally, or the CI run after publishing; if LCP on `/en/country/NOR/` passes 1.5 s, move the "All n values" tables out of the page (B-864, B-465 (3)). **Update (T-H-BROWSER, B-2221):** done with Chrome on the preview of 1,515 reviewed events. All 24 pages pass and NOR LCP is 0.84 s, so the tables stay. The published build is checked again by the flip PR's CI.
- [ ] **A native French reader's pass** over home, a country page with events, methodology, About, Data and a monthly report against `docs/glossary.fr.md` (B-475 (7)); also the French of the flip note.
- [ ] **Overflow** at 360, 768 and 1280 px and French punctuation on ten share cards (P-17 audit, after publishing; `docs/review/score-flip-dry-run.md` §4). **Update (T-H-BROWSER, B-2221):** done on the preview at 360, 768 and 1280 px, in both modes. The gauge tooltip clipped at 360 px in score mode was fixed (PR #23). The 10 French cards show no problem.

---

## 5. Accounts and settings

- [ ] **Cloudflare API token** limited to "Cloudflare Pages: Edit" on this one account (B-485 (4)).
- [ ] **Protected GitHub environment** for the two Cloudflare secrets: production uploads only from `main`, previews without the production token (B-485 (3)).
- [ ] **Domain:** none yet (D-02, B-173 (7)); if one is bought, change `SITE_URL` in `.github/workflows/deploy.yml` and `nightly.yml`, then decide HSTS `includeSubDomains` and `preload` (B-485 (1)).
- [ ] **Cloudflare Web Analytics:** default off (D-19, B-172, B-173 (2)).
- [ ] **VPS mirror:** default off; it needs three more Actions secrets, which `CLAUDE.md` does not allow (B-166, B-173 (1)).
- [ ] **GitHub private vulnerability reporting:** check it is enabled (it was to be enabled in P-12).
- [ ] **Branch protection on `main`** as you want it (merge commits only is already the repository setting).
- [ ] **Discussion category** (B-2175): the repository has no Methodology category, so #20 and #21 are in General. Creating one is a repository setting, and the run did not change it. Create it and move the two if you want.
- [ ] **Reviewers:** recruit two or three; add them with sign-offs naming 1.0.0 to `methodology/reviewers.yaml` (empty now; template in docs/08 §2). Required before the flip.
- [ ] **Readers:** after the calibration re-run on the published data, send `docs/calibration/*.md` (README and the ten worksheets) to two or three readers; their notes fill the 30 blank "Reader:" slots (B-443 (6); P-20 and P-22 Before lines). **Update (T-H-PREP, B-2224):** the ten worksheets and the README were recomputed on the preview of 2026-11-28; the 30 slots are blank. DEU now reads −22 Enabling. Re-run them on the published data before sending.
- [ ] **SIPRI terms:** the two SIPRI exports are in `data/structured/author-downloads/` under SIPRI's non-commercial fair-use terms (credited in the folder's README); confirm that is acceptable (HANDOFF Part 4, item 8).
- [ ] **Issues:** #14 (quarterly Wayback check) stays open: the check of 2026-11-08 on `data/phase1` (run 42522470502, commented on #14 by the workflow) requested 2,107 copies: 1,562 answered 200 with the recorded SHA-256, 545 did not (468 are captures of 3 to 4 November 2026, 449 of them Comtrade rows; 77 redirects) and 1 answered with different bytes (`src_20260928_undl_ga-voting-2025-03-31-corr1`); the list is `docs/review/wayback-check-2026-11-08.tsv` (B-872). Default: run `gh workflow run wayback.yml --ref data/phase1` again, re-archive with `pnpm archive <url> --id src_…` only the rows still failing (no recorded hash is edited; scoring reads `archive/text/`), then close #14. **Update of 2026-11-10 (T-G-WAYBACK, B-2112):** the second check (run 42839581858, on `data/phase1`) requested 2,318 copies: 2,196 answered 200 with the recorded SHA-256, 122 did not, 0 answered with different bytes (the 2026-11-08 hash difference now replays as recorded); requested again by hand, 58 of the 121 sources now replay, **63 still do not** (48 are not replayed: 28 Comtrade rows, 4 others and 16 of T-F-V3's 24 answer 404 or 403; 15 redirect to a capture with other bytes: 3 Comtrade rows, 5 others and 7 of T-F-V3's 24), and replay changed within an hour, so the cause is replay lag; the list is `docs/review/wayback-check-2026-11-10.tsv`; nothing was re-captured. Note that `pnpm archive --id` writes over `archive/text/{id}.txt` and appends a second index row, so a re-capture must run with `--root` on a scratch directory and be recorded only as `archive_url_alt` where the bytes match. Default adopted in the run: #14 stays open. **Default for you: run the check once more in seven days, re-capture with `--root` what still fails (with the AIM source of B-2164 (8)), then close #14.** The quarterly schedule runs on `main`, which holds 26 index rows until PR #11 is merged. Keep #12 (`@lhci/cli` dev-tool advisories, no fix upstream) and #13 (widget under Trusted Types, until a newsroom asks; B-485 (6)) open or close them as you prefer. **Update of 2026-11-28 (T-H-WAYBACK, B-2176):** the third check (run 46068557695) left 89 sources not answering 200 and 1 hash difference. 24 replay on a second request. 14 non-Comtrade sources were re-captured with `--root`: 2 equal the record (`archive_url_alt`), 9 give other bytes (the AIM source of MOZ_1 among them) and 3 failed. **63 are left:** 50 Comtrade rows, which can never equal the record because of `elapsedTime`, and 13 others. #14 stays open with the counts commented (`docs/review/wayback-check-2026-11-27.tsv`). **Default for you:** accept the Comtrade rows without a replaying copy. For the 13, find a capture on the Wayback site by hand or leave them; no score depends on a copy replaying.
- [x] **Dependencies: PR #16** (`chore/deps-2026-11` into `main`, T-F-DEPS, B-2097): `next` 16.3.6 → 16.4.5 and the runtime dependencies within their majors (react 19.3.1, next-intl, zod, vite, vitest, wrangler, tailwind, fontsource with the font file names, d3, pdfjs-dist, turbo; katex 0.x and TypeScript 7 left); `pnpm audit` 36 advisories (2 critical) → 9 (6 high, 3 moderate: the `@lhci/cli` chain of #12 and `source-map-js`); local checks, `pnpm build` and `build:data:check` pass; CI passes except Lighthouse CI, whose 150 KB script budget is exceeded on eight pages by up to 1,816 bytes (the framework chunks grew about 2 KB gzip in `next` 16.4; 16.3.8 is smaller but keeps the critical advisories). Update of 2026-11-10 (T-G-DEPS, B-2113): the budget no longer needs raising: messages are now precompiled and the ICU parser is no longer shipped (commit `82c7b69`, every page 5.2 to 5.4 KB lighter, HTML of all 492 pages unchanged), and CI on PR #16 is green with the 150 KB budget (browser tests and Lighthouse CI included; new test `lib/i18n-precompile.test.ts`; new direct dependencies `icu-minify` and `use-intl`). Review `apps/web/lib/i18n.ts` and `next.config.ts` on the branch. **Default: merge PR #16 with a merge commit**; or hold the PR. After merging, merge `main` into `data/phase1`. **Done (T-H-MERGE, B-2168):** merged into `main` with a merge commit (`19c2624`) after green CI, and `main` merged into `data/phase1`.
- [x] **Rule 8 gate: PR #17** (`chore/rule8-gate` into `main`, T-G-RULE8, B-2114): `apps/web/scripts/rule8.ts` with tests and a paragraph in docs/04; CI green. **Default: merge with a merge commit** (§2a), then merge `main` into `data/phase1`. If PR #16 is merged first, PR #17 may need `main` merged into it. **Done (T-H-MERGE, B-2168):** `main` was merged into the branch (`0df65b3`) and CI was green. Merged with a merge commit (`da585c6`); live checks answered 200.
- [ ] **Documents only you can archive** (an Internet Archive item you upload, as B-199 (1), or a browser that passes the site's check, then `pnpm archive --capture` in a session): the depositary notification C.N.378.2026 (NRU, B-2122); the Danish answer to S 367 (B-2125); the 81st-session statements of PHL, SMR, IRN and VCT (gadebate.un.org, B-2126, B-2153 (6)); the PCO file of the Philippine President's ASEAN-GCC intervention (B-2149 (3)); Brazil's ICJ declaration in case 192 (B-2120); Israel's treaty database `gov.il/mfa-accords` (human check, B-2118). Each would settle a lead or a flag; none is needed for the launch. **New from the launch-plan run:**
  - The Irish DFA pages of 9 and 17 Nov 2026 (gov.ie human check; B-2184).
  - The Norwegian answer of 16 Nov 2026 to question 130175 (Storting 500, regjeringen.no check; B-2187).
  - The Colombian Ministry's items of November 2026 (Cloudflare verification; B-2193).
  - The Cuban embargo-debate speech of 28 Oct 2026 (press.un.org challenge; B-2199).
  - The Italian Chamber record whose Wayback capture now answers 404 (B-2169 (3)).
  - The 13 non-Comtrade sources of B-2176.
- [ ] **Antigravity track:** it never started; `data/phase1-ag` (5522250) and the worktree `/Users/mohorozovic/M2/GAI-ag` are stale since groups 31–45 ran on `data/phase1` (B-694). Remove the worktree (`git worktree remove /Users/mohorozovic/M2/GAI-ag`) and the branch, or keep them (HANDOFF Part 4, item 9). Still present on 2026-11-28 (`git worktree list`).
- [ ] **Superseded PRs** #1–#10: close after merging #11 (see §3b).
- [ ] **Distribution** (spec §9): the first ten country scorecards to Tech for Palestine for feedback; one finding from the data to Disclose and one French newsroom.

---

## 6. Launch sequence

| Step | Precondition | Command or prompt |
|---|---|---|
| 1. Scorecard launch (P-20) | §3 done (PR #11 published and merged); the defaults of §2f and §2h kept or reversed (the 7 B8 rows were added by default, B-2170); at least one `data/corrections.yaml` entry; ≥ 500 published events; calibration worksheets sent to two readers (P-20 Before line) | Step 4 of `docs/review/launch-commands-2026-11.md`: fill `changes/launch.md`, commit, push; `git tag -a v0.9.0-scorecard -m "Scorecard launch" && git push origin v0.9.0-scorecard`; confirm the deploy (`docs/review/launch-readiness.md` §4) |
| 2. Score flip (P-22) | Reviewers with sign-offs in `methodology/reviewers.yaml`; three readers' notes in `docs/calibration/`; PR #15 (rc.2) and PR #19 (rc.3) decided after their windows close on **2026-12-12** (Discussions #20, #21); `build-notes.json` `counts.unchecked` = 0, enforced by the rule 8 gate merged on `main` (PR #17; 0 in the preview of 2026-11-28, B-2173); corrections non-empty; the calibration re-run on the published data (`pnpm calibrate --date {DATE} --fts`) | The ten steps of `docs/review/score-flip-dry-run.md` §6 (refreshed on 2026-11-28, B-2225): `methodology/v1.0.0` final on a branch, `pnpm methodology:diff --from {REF} --date {DATE} --write`, `NEXT_PUBLIC_SHOW_SCORES=true` in `apps/web/.env.production`, `git mv docs/drafts/index-launch.md changes/index-launch.md`, PR with green CI (browser tests run in score mode), merge commit, `git tag -a v1.0.0`, live checks |
| 3. Monthly maintenance (P-23) | After the flip, each month (pre-launch passes ran on 2026-11-10 to 2026-11-11 and 2026-11-27 to 2026-11-28) | `PROMPTS.md` "## P-23" (the P-23 block holds the standing follow-ups, the "Also (T-G-…)" and "Also (T-H-…)" paragraphs the two passes'); one `pnpm fetch:comtrade` run early in a UTC day when a reporter is missing |
| 4. Methodology changes (P-24) | When a change is proposed (A4 data-year gap, Article 19 display, the reviewers' points) | `PROMPTS.md` "## P-24", 14-day window, PR and Discussion |
| 5. Replies and corrections (P-25) | When an issue or reply arrives | `PROMPTS.md` "## P-25" |

---

## 7. Known gaps left by the unattended runs

Checked on 2026-11-28 after the launch-plan run. Its starting point is the gap list of 2026-11-11 (the P-23 pass).

**Closed by the launch-plan run:**
- B8 for ARE, AZE, EGY, JOR, MAR, MYS, NGA, by default (B-2170).
- BHR B12, filed from the Government's text (B-2171).
- The archiver text limit (PR #18; 15 texts completed; B-2169).
- PR #16 and PR #17, merged (B-2168).
- The rc.2 Discussion, posted, with rc.3 drafted and posted (B-2174, B-2175).
- The third Wayback check and re-captures (B-2176).
- The monthly structured refresh (B-2177).
- A/80/PV.4, PV.7 and PV.8 read (B-2179).
- The catch-up of 9 to 28 November 2026 for all 193 countries (B-2181 to B-2215).
- The hosts of B-2156 (4), Pashto, Sinhala, Malay and Tamil searches (B-2216).
- The verification of every record the run wrote (B-2217 to B-2220).
- Lighthouse, browser tests in score mode, overflow, share cards, pages without scripts and the widget, on the preview (B-2221).
- The author's sample, calibration packet, dry run and launch notes (B-2223 to B-2227).

| Gap | Why | Where it is scheduled |
|---|---|---|
| Wayback copies that do not replay as recorded: 63 sources (50 Comtrade rows, 13 others, among them the AIM source of lead MOZ_1); the 352 MB UNDL voting file was not re-captured | Comtrade bodies carry `elapsedTime`, so no capture can equal the record; for the others, replay lag or Save Page Now failures | Yours (§5 Issues; B-2176); the next quarterly check |
| Documents behind bot checks or refused by the Internet Archive: Brazil's ICJ declaration; C.N.378.2026; the Danish answer to S 367; 81st-session gadebate files (Save Page Now 405, no Wayback copy); the PCO file; gov.il's treaty database; spa.gov.sa; the Irish DFA pages of November 2026; the Norwegian answer to question 130175; the Colombian Ministry (Cloudflare); press.un.org (Cuban embargo speech) | Human checks; 403, 405 or 500 answers | Yours (§5, "Documents only you can archive"); P-23 block |
| UN verbatim records A/80/PV.9 to PV.15 and A/81/PV.1 to PV.20 | Not issued in the Official Document System on 2026-11-28; transcripts.un.org still answers 404 for the 81st General Debate meetings | P-23 monthly. The 80th-session leads of BGD, BHR, HND, SMR, JAM, NIC, VEN and LBY, and the 81st-session leads, wait for them (B-2180 (1)) |
| Addresses of A/80/PV.4 to PV.6 naming Gaza for USA, IDN, JOR, QAT, FRA, COL, MAR, ARG, AUS not compared with their notes | Outside the time of T-H-UNDOCS | P-23 Also (T-H-UNDOCS; B-2180 (2)) |
| Hosts still not serving: mod.mil.iq; capt.gov.kw and economy.gov.lb (Cloudflare); pif.gov.sa and lcgpa.gov.sa (firewalls); mof.gov.qa; iraqcaa, scp, mod.ir, mtt.gov.rs and others not resolving | Gateways, firewalls, timeouts | P-23 Also (T-H-RS; B-2216) |
| Group-specific sources (customs, defence, funds, prosecutors) for A, C, D and E in the November catch-up; the official sites each card could not read (B-2184, B-2187, B-2190, B-2193, B-2196, B-2199, B-2202, B-2205, B-2209, B-2212, B-2215) | The catch-up cards read the governments' own listings and B9 sources first, under a time limit | P-23 Also paragraphs of T-H-MF-1 to 5 and T-H-ML-1 to 6 |
| Other signatories still without an event for statements filed by the run: the New York Call for FRA, ESP, IRL and SVN; the Singapore–Australia statement for AUS; the MYS–France and QAT–Germany declarations for FRA, DEU and CHN; the Libyan Acting Minister's Arabic message | Each belongs to another country's card | P-23 Also (T-H-V2, T-H-MF-5; B-2196) |
| Seven E `none-found` entries with no query text (CHN E1, E3; RUS E1, E3; ARG E1; BOL E2; CHL E1) | Handed to T-H-MF-4 and not done there | P-23 Also (T-H-V1; B-2217 (4)) |
| A/RES/81/1 and the December votes of the 81st session | A new qualifying vote is a minor version | After rc.2 and rc.3 are decided (B-2178) |
| 306 open leads in 131 files waiting for an official copy, each with a dated note; for example `lead_20261111_MYS_2` (A8), `lead_20261111_IRN_3` (A7 reading), `lead_20261110_BEL_3`, `lead_20261111_URY_6`, `lead_20261110_ZMB_2` | No quotable archived official copy, or a reading of yours is pending | P-23 block |
| Article 206 of Syria's Decree No. 109 not read (B-2152 (4)) | No Arabic OCR then. The macOS Vision framework now reads Arabic scans with no install (B-2213 (3)) | P-23 |
| New events after 2026-11-28 | The window moves | P-23 each month |
| Generators of the author's sample and of the calibration worksheets outside git | A code change on `main` | A later code PR (B-2227 (6)) |
| `pnpm calibrate` on the published data; Lighthouse and browser tests on the published build; branded Safari and Firefox | Wait for publication; Chrome only in the run | P-22 step 4; the flip PR's CI; §4 |
| Comtrade: 42 of 195 registry entries without rows | Each has a documented reason; re-run on 2026-11-28 with no rows (B-2177) | Closed (B-850); A2 and C3 stay `no-data` for them |
| Final hygiene: PR #11's description with the counts of 2026-11-28, CI green on `main` and PR #11, `pnpm build:data:check` and `pnpm build` on `data/phase1`, `git worktree list`, no secrets in git | Last card of the launch-plan run | T-H-FINAL; its report line goes to `.claude/run-briefs/reports.jsonl` |

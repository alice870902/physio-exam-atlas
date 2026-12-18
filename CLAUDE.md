# Physio Exam Atlas — project guide for Claude Code

Static site that turns Physiotutors' physical-examination videos into one course-style
single-page library (all regions, chapters 00–05, sidebar filters, accuracy table), with Traditional Chinese (台灣用語) notes and English
medical terms kept alongside. Live at https://alice870902.github.io/physio-exam-atlas/
(GitHub Pages, branch `main`, root). Owner: Wulin, rehabilitation medicine R1.

## Status

| Region | State | Notes |
|---|---|---|
| basics | **live** (17 entries, 5 categories) | 2026-12-17: 4 text-only wiki pages (no video; Physiotutors' new 'Outcome Measures'/'Performance Testing' format) added to `functional` as groupC/zh_3: Borg RPE, 4-Stage Balance Test, VAS, LEFS. First region on the page (added 2026-10-17 as groupA/zh_1; 2026-10-18 added the 6 'Clinimetrics' pages as groupB/zh_2 in a `functional` category: TUG, FES-I, Harvard step, Astrand bike, Karvonen formula, Holten diagram; only TUG has Sn/Sp). 5 'Basic Assessment' leftovers (Beighton, MRC, gait cycle, posture observation, planes & axes) + 1 'Stroke Motor Impairment Evaluation' (trunk control test) + 1 page with no subheading (muscle cramps explained). The 3 'Basic Assessment' elbow ROM/isometric pages went to elbow/assess instead. Source quirks (Beighton page has no body text, no video and two unrelated statistics references; trunk control test has a plain youtu.be link, not an embed, so 0 videos; muscle-cramps cites Wagnet/Shang/Marban that are absent from its reference list) are flagged in notes |
| cervical | **live** (27 entries, 7 categories) | after basics (was first until 2026-10-17 batch 2, which added `upper-limb-nerve-sliders-tensioners` to radic and a new `ex` category with `tight-upper-traps`; groupD/zh_4); 16 'Cervical Spine Assessment' + 1 'Cervical Spine' (referred pain) + 6 'Spine Assessment' upper-cervical ligament/VBI pages + 1 'Neurological Assessment' (Lhermitte) = 24 new pages, plus a deliberate parallel copy of `upper-limb-tension-test-1` (lives in wrist/ultt; groupC/zh_3). Added 2026-10-17 as groupA/groupB/groupC + zh_1/zh_2/zh_3. Headache (7) and Dizziness (14) pages are NOT here: owner decided 2026-10-17 they become their own regions later. Source quirks (upper-cervical-flexion page header reads 'Valgus Stress Test for MCL Injuries'; lateral-shear page cites only the BPPV guideline and mixes alar/transverse ligament; Spurling A specificity 83% vs 86% on two pages; neck tornado 2019 vs 2017; Domenech 2015 vs 2011; shoulder-abduction cites Rubinstein 2006 but lists Wainner) are flagged in record notes |
| thoracic | **live** (11 videos, 4 categories) | after cervical (added 2026-10-17 as groupA/zh_1): 8 'Thoracic Spine Assessment' + 1 'Thoracic Spine' (referred pain) + 2 'Thoracic Spine Treatment'. The 5 TOS pages (`thoracic-outlet-syndrome-explained`, `neurological-thoracic-outlet-syndrome`, `morley-test`, `wrights-test`, `roos-test`) are deliberately also in shoulder/tos (shoulder groupG/zh_6, copies of the thoracic records). Source quirks (TOS classification table and entrapment intervals are images; 'pancast' tumour; Sikandar sentence attributes autonomic phenomena to somatic pain; strengthening page lead-in copied from the mobility page; Heiderscheidt/Lindren spellings) are flagged in notes |
| headache | **live** (7 videos, 3 categories) | after thoracic; all 7 'Headache' wiki pages (ICHD-3 criteria pages for tension-type, migraine, cluster, cervicogenic, medication overuse; cervicogenic mechanism; Watson headache test). Owner decided 2026-10-17: own region, not merged into cervical. Only the Watson test is a physical test; the others are criteria/explanation pages (accuracy n/a). Source quirks (TTH page lists medication overuse among primary headaches; CGH-explained body heading copied from the referred-pain post; subtype table is an image) are flagged in notes |
| dizziness | **live** (14 videos, 5 categories) | after headache; 9 'Dizziness Assessment' + 2 'Dizziness & Vertigo' (Dix-Hallpike, supine head roll) + 3 'Dizziness & Vertigo Treatment' (Epley, Semont, BBQ roll; treatment pages, accuracy n/a). Owner decided 2026-10-17: own region. Source quirks (Semont page says 'Epley can lead to nausea'; BBQ page's background says posterior canal 85-95%; Treleaven 2019 vs 2020; head impulse page gives no positive criterion) are flagged in notes |
| shoulder | **live** (100 entries, 11 categories) | redirect page; all 81 'Shoulder Assessment' wiki pages are in (18 backfilled 2026-10-17 as groupE/zh_4); 2026-10-17 batch 2 added a `length` category (pectoralis-minor from 'Chest Assessment', biceps/triceps length tests from 'Shoulder & Elbow Assessment'; groupF/zh_5) and the 5 TOS parallel copies in `tos` (groupG/zh_6). `pectoralis-major-length-test` moved from `scap` into `length` on 2026-10-18 (owner decision; category renamed 肌肉長度與柔軟度 Muscle Length & Flexibility). 2026-10-19: every shoulder card got a 解剖 row linking to the owner's private anatomy atlas (`anatomy.json`, 100 slugs → 268 structure links; see Data pipeline step 6). 2026-12-17: removed plain related-video links that had been stored as videos (empty-can-test and shoulder-impingement-explained dropped `z9a3RWzGX0o`; shoulder-assessment dropped `cP4LLJie9kw`, `n9HQIw1LHDY`, `xvst7l2ykMQ` and now shows 原頁沒有嵌入影片) |
| elbow | **live** (32 videos, 7 categories) | redirect page; all 28 'Elbow Assessment' wiki pages are in (added 2026-10-17 as groupA/zh_1); 2026-10-17 batch 2 added the 3 'Basic Assessment' elbow AROM/PROM/isometric pages to `assess` and a new `ex` category with `tennis-elbow-exercises` (groupB/zh_2). `biceps-squeeze-test` and `biceps-crease-interval` are deliberately in both shoulder (biceps) and elbow (biceps); `shoulder-internal-rotation-test` (cubital tunnel) lives in elbow only. Source quirks (PL rotatory drawer and tabletop relocation share a YouTube ID; varus test cites a BPPV guideline; PEPPER/SALT report PPV/NPV only; Ludington is a proximal test filed under elbow) are flagged in record notes |
| wrist | **live** (32 videos, 8 categories) | redirect page; 20 'Wrist & Hand Assessment' + 7 'Hand/Wrist Assessment' + 1 'Wrist & Hand' (ULTT4) + 3 'Basic Assessment' wrist/hand ROM-strength pages + `upper-limb-tension-test-1` (source files it under Cervical Spine Assessment; owner decided 2026-10-17 to keep all four ULTTs together here and parallel them into cervical later). Added 2026-10-17 as groupA/groupB + zh_1/zh_2. Source quirks (all four ULTT pages share YouTube ID rir6x6Iiqc4; ULTT3 page quotes Wainner figures under the name ULTT1; DRUJ page's accuracy sentence names the LT ballottement test; Eichhoff page repeats Finkelstein staging text; Sela cited as 2017 but listed as 2019; Allen test comma decimals) are flagged in record notes |
| hip | **live** (63 videos, 9 categories) | 2026-10-26 anatomy row on every card (63 slugs, 149 links). 2026-12-17 `patricks-test` updated after Physiotutors rewrote the page on 2026-12-07 (now three accuracy rows: hip OA / intra-articular / SIJ; old inter-rater kappa 0.47 dropped from the page). Redirect page; all 43 'Hip Assessment' wiki pages are in (19 backfilled 2026-10-17 as groupE/zh_4); 2026-10-17 batch 2 added a `groin` category with the 2 'Groin Assessment' core-muscle-injury tests (groupF/zh_5); source quirks (Pace page duplicates FAIR procedure, resisted-external-derotation page duplicates Puranen-Orava, compression/sacral-thrust and Kendall/Phelps share YouTube IDs) are flagged in record notes |
| knee | **live** (61 videos, 12 categories) | redirect page; 50 'Knee Assessment' wiki pages + screening/RTP/rehab pages; source quirks (duck-walk, decline-step-down, Renne pages duplicate other pages' procedures; varus page titled 'Valgus') flagged in record notes |
| ankle | **live** (37 videos, 9 categories) | redirect page; all 25 'Ankle & Foot Assessment' + 6 'Ankle/Foot Assessment' + 2 'Ankle & Foot Treatment' + 1 'Ankle & Foot Exercises' wiki pages are in (added 2026-10-17 as groupA/groupB + zh_1/zh_2); 2026-10-17 batch 2 added an `achrehab` category with the 3 'Tendon Rehab' Achilles rupture phase pages (groupC/zh_3). Source quirks (heel thrust and forced dorsiflexion share YouTube ID IbRCCIDa5-8; fibular translation cites Beumer 2011 in text but lists 2002; syndesmosis incidence quoted as 1% / ~25% / 1-24% on different pages; cuboid syndrome page is a treatment technique filed under assessment; hop test states no positive criterion; Tinel ankle describes only one of two sites; heel thrust reference list empty) are flagged in record notes |
| lumbar | **live** (36 videos, 8 categories) | redirect page; 24 'Lumbar Spine Assessment' pages + referred pain, fracture red flags, Babinski, 4 SIJ pages not in hip, CPRs, direction-specific exercises; `myotomes-lower-limb` is deliberately in both knee and lumbar; SIJ provocation tests stay in hip |
| screen | **live** (32 entries, 9 categories) | 2026-12-17: `hoovers-sign` (text-only, 'Neurological Assessment'; functional vs organic leg weakness) in a new `fnd` category after `umn`, theme `neuro` (groupC/zh_3). Cross-region 'Screening' region placed after lumbar; 26 new wiki pages (12 cranial nerves, Hoffmann + inverted supinator, Canadian C-spine, NEXUS, elbow extension, Caradeniz wrist, patellar-pubic percussion, fulcrum, 5 ankle/foot fracture rules, tuning fork) + 5 deliberate parallel copies of pages that also live in knee (`ottawa-knee-rules`, `pittsburgh-decision-rule`) and lumbar (`closed-fist-percussion-test`, `supine-sign`, `babinski-sign`). Added 2026-10-17 as groupA (new) / groupB (copies) + zh_1 / zh_2. Source quirks (CN III/IV/VI share one video, CN IX/X share one video, Ottawa ankle page joins tenderness AND inability to walk with 'and', 'low sensitivity' wording on Ottawa ankle/midfoot pages, Caradeniz vs Karadeniz spelling, Kerr 2010 not in optic references) are flagged in record notes |

## Repo layout

```
index.html                 built single-page site — DO NOT edit by hand, rebuild from src/
<region>/index.html        built redirect stubs → ../#region-<id> (or ../#test-<slug> if a hash is present)
src/site_template.html     single-page template; build replaces __DATA__, __N_TESTS__, __N_REGIONS__, __N_TOPICS__, __N_ACC__, __N_VIDEO__ (tests with ≥1 embedded video; the page says 「N 個理學檢查，其中 M 個附示範影片」, never 「N 支影片」, because text-only pages exist)
src/build_site.py          python3 src/build_site.py   (no args) → writes index.html + 13 redirect pages
src/data/<region>/
  categories.json          [{id, zh, en, slugs:[...]}]  ← defines order & grouping
  group*.json              English source records fetched from physiotutors (any number of files)
  zh_*.json                Traditional Chinese notes (any number of files)
  slugs.json               (hip only) discovery list of candidate slugs
  anatomy.json             (shoulder, knee, hip) slug → anatomy-atlas structure ids + zh/en names; GENERATED by
                           src/make_anatomy_json.py, do not hand-edit (build validates every slug and structure id)
src/data/recent_evidence.json  「近年研究」層（2026-12-17 膝部試點；2026-12-18 肩部 56 個、髖部 32 個有敏感度數字的測試）：slug → rows of
                           2015+ meta-analyses {pmid, cite, journal, doi, n, scope, sn/sn_ci/sp/sp_ci/lrp/lrp_ci/lrn/lrn_ci,
                           note, flags, level}, plus an optional per-test `checked` (overrides the file-level date) and a
                           test-level `note` (shown under the table). Keyed by slug, so a slug shared with another region
                           (e.g. roos-test, biceps-squeeze-test) shows the same card there. One region per owner review.
                           GENERATED from the owner's private iCloud project folder (make_site_json.py; search, verbatim
                           check and abstracts stay there). Numbers + PMIDs + short notes only — never abstract text.
                           A slug with empty rows + note = searched, nothing found. Build fails on unknown slug, a row
                           with no number, or a row without a numeric PMID.
src/data/<region>/complaints.json  主訴入口（2026-12-17 膝部試點；2026-12-18 肩部 7 個、髖部 8 個）：{checked, skipped, complaints:[{id, zh, cats, slugs,
                           basis:[{slug, zh}], papers:[{pmid, cite, journal, design, zh, flags[, read]}], note}]}. GENERATED by the
                           owner's private make_complaints.py, which checks every zh line against an English source sentence
                           (kept private) before writing; `read` = 摘要 or 摘要＋全文 (missing = 摘要, as for knee/shoulder). Tests under a complaint = every test in `cats` + `slugs`; build
                           fails on an unknown category/slug, a complaint with no basis, or a paper without a numeric PMID.
src/make_anatomy_json.py   python3 src/make_anatomy_json.py <region> → writes src/data/<region>/anatomy.json from the
                           private anatomy-atlas repo's coverage_<region>.tsv + structures.json (names and ids only)
.nojekyll                  keep; GitHub Pages must not run Jekyll
```

Rebuild everything: `python3 src/build_site.py` (prints stats; fails loudly if a slug is missing
from zh/group or a category has no theme). Adding a region = add its data folder, append it to
`REGIONS` and map its category ids in `THEMES` inside build_site.py, update the hard-coded region
lists in site_template.html (hero lead, chapter cards, 02 intro, 目錄 drawer), rebuild, commit, push.
The old per-region `build.py` / `template.html` were removed in the 2026-10-17 redesign.

## Data pipeline (what was done for shoulder; repeat per region)

1. **Discover slugs.** Physiotutors has a WordPress REST API that is the reliable source:
   `https://www.physiotutors.com/wp-json/wp/v2/wiki?search=<term>&per_page=20`
   Response bodies are large (Yoast + ACF); fetch tools truncate after ~5 items, so page
   with `&per_page=5&page=N` (out-of-range page returns HTTP 400 = end).
   `https://www.physiotutors.com/wiki-sitemap.xml` is also useful for a full slug sweep.
   Do not scrape the YouTube channel directly: it was blocked from this environment and
   the wiki is better structured (one page = one test = one video).
2. **Fetch each record.** `…/wp-json/wp/v2/wiki?slug=<slug>` → take `id`, `title`, `link`,
   every YouTube ID in the `acf` embeds, and write an English summary in your own words:
   `{slug,id,title,link,youtube_ids:[],purpose,structure,procedure,positive,
     accuracy:{sensitivity,specificity,lr_plus,lr_minus,source},notes,status}`
   Put "not reported"/"n/a" where the page has nothing. If LR is derived from Sn/Sp rather
   than stated, mark it "(derived)". Flag source typos (e.g. shoulder Neer specificity "6%").
3. **Categorize.** Write `categories.json`. Order = learning order (overview/ROM first,
   then pathology groups, exercises last). Every slug must appear exactly once.
4. **Translate.** Produce `zh_*.json` records:
   `{slug,title_zh,purpose_zh,structure_zh,procedure_zh,positive_zh,notes_zh,tags}`
   Rules the owner asked for:
   - `title_zh` = `中文名稱 + 空格 + 英文原名` (e.g. `空罐測試 Empty Can Test`). build_site.py
     splits on the trailing Latin run to get `name_zh` and `title_en`, so the English part
     must come last and contain only `[A-Za-z0-9 '’()|/-]`.
   - Every medical term bilingual on first mention: 棘上肌 (supraspinatus), 盂唇 (labrum),
     肩峰下疼痛症候群 (subacromial pain syndrome, SAPS). Test names referenced in notes too.
   - Eponyms with no established Chinese name: keep as `Hawkins-Kennedy 測試`, `O'Brien 測試`.
   - procedure_zh 2–4 concrete sentences; notes_zh = clinical pearls, cluster use,
     reliability caveats. Faithful to source, no invented findings.
   - tags: 2–4 short bilingual tags, e.g. `"棘上肌 supraspinatus"`, `"SAPS"`, `"cluster"`.
5. **Build, check, commit, push.** `git push origin main` deploys automatically.
6. **Anatomy links (optional, per region).** Each card can carry a 解剖 row that links every
   structure the test loads to the owner's private anatomy atlas
   (`https://anatomy-atlas.alice870902.workers.dev/#s-<structure-id>`, password-protected). The
   mapping lives in `src/data/<region>/anatomy.json` and is **generated, never hand-written**:
   - In the private repo `/Users/yitzu_wu/dev/anatomy-atlas`, make `data/coverage_<region>.tsv`
     (columns `slug`, `構造編號` comma-separated, `Atlas 目標構造欄位` for reference) and make sure
     every id exists in `data/structures.json`.
   - Run `python3 src/make_anatomy_json.py <region>` here. It refuses to write if a slug is not in
     this region's `categories.json` or an id is not in structures.json, and it copies only
     `id`/`zh`/`en` — ⛔ nothing else from anatomy-atlas (its `data/excerpts`, `data/entries`,
     `data/figures`, `dist` hold copyrighted textbook text and crops and must never enter this
     public repo).
   - `python3 src/build_site.py` re-validates the file, expands each pair into a full URL on the
     test record (`anat: [{id,url,zh,en}]`), and aborts unless the number of
     `…workers.dev/#s-` links in index.html equals the number of (slug, structure) pairs. Cards
     without a mapping (every region except shoulder, knee and hip) render no 解剖 row at all.
   - Done for shoulder 2026-10-19 (100 slugs, 39 structures used, 268 links), knee 2026-10-25 (58 slugs, 143
     links), hip 2026-10-26 (63 slugs, 149 links). Ankle (37 slugs, 78 links) was generated 2026-11-05 but
     is parked in `git stash` (2026-12-17): the owner decided on 2026-11-09 that the anatomy atlas stops
     growing as a website and ankle will not be published there, so ankle links would point nowhere.

Shoulder was done with ~4 parallel fetch workers (≈20 slugs each) and 3 translate
workers (≈25 slugs each); each worker writes its own groupX.json / zh_N.json.

## Page behaviour (site_template.html)

Layout mirrors a course-library site: sticky header (chapter links, Aa font-size 100/120/135%
stored in localStorage `pa-font`), hero with region buttons + a sample card (`SAMPLE_SLUG`),
stats row, chapter cards, 使用須知, then chapters:
- 01 依主題: 8 cross-region themes (`THEMES` in build_site.py; the 8th, 頭痛、眩暈與前庭, holds every headache/dizziness category) → list → detail.
- 02 依部位: regions → categories → list → detail. Hash routing: `#region-<id>`,
  `#test-<slug>` or `#test-<region>/<slug>` (slug alone picks the first region that has it).
- 03 全部影片庫: full-text search (zh/en titles, purpose, structure, notes, tags) + region/theme selects.
- 04 診斷準確度總表: sortable table (numeric sort on first number in the Sn/Sp/LR string,
  "not reported" always last), region filter, "只看有數字的", search; names link to `#test-…`.
  Two extra columns (knee + shoulder + hip so far; header note says so): 信度 = `accuracy.reliability` and 近年研究 = number of distinct
  PMIDs in recent_evidence.json ("查無" = searched, none; "—" = not searched).
- 05 專業來源; floating 目錄 drawer (Esc closes).
Detail = chips, 中文名 / English name, 原始來源 link, YouTube `youtube-nocookie.com/embed/<id>`
iframes (lazy), four 逐段筆記 cards (目的與檢測結構 / 操作步驟 / 陽性判讀 / 診斷準確度) + 臨床重點與備註;
sentences containing ⚠ render as orange warning boxes; 中文/EN toggle swaps the body text.
Regions with complaints.json show a 依主訴找測試 button row above the test list (02 依部位): a button lists the
complaint's tests plus its 原頁依據 (Chinese restatement, links open that test without leaving the complaint) and
論文依據 (PMID links); pressing it again, a side-list button, or a `#test-…` link leaves complaint mode. Deep link:
`#cc-<region>/<id>`. Owner decisions 2026-12-17: only complaints with a source go in (卡住、鎖住 skipped: no page or
2015+ SR/MA maps it); papers here may be SRs without pooling, labelled 「系統性回顧、無合併數字」 (the 近年研究 table
itself stays meta-analysis only).
Tests in recent_evidence.json get a 近年研究 card after 診斷準確度: every paper side by side (owner rule
2026-12-17: never pick one, never average), flags 原頁已引用 / PubMed 未標 SR/MA / 回顧的回顧, reading level
摘要/全文, plus a 驗後機率計算 (pretest % left empty on purpose — owner decides; LR choices are only
paper-reported LRs, never derived by us). `accuracy.reliability` (optional, English, verbatim numbers from
the source page) shows as 「信度：…」 under the accuracy source line.
No progress tracking (owner decided 2026-10-17). Light/dark via `prefers-color-scheme`;
Google Fonts Noto Serif TC + Noto Sans TC; no framework; one self-contained HTML.

## Conventions and gotchas

- Videos are only embedded, never downloaded; keep the copyright footer line.
- The build asserts every placeholder (`__DATA__`, `__N_*__`) exists in site_template.html.
- Region names: zh/en pairs used so far — 基礎評估 Basic Assessment, 頸椎 Cervical spine, 胸椎 Thoracic spine, 頭痛 Headache, 眩暈 Dizziness & Vertigo, 肩部 Shoulder, 肘部 Elbow, 腕手 Wrist & Hand, 髖部 Hip, 膝部 Knee, 踝足 Ankle & Foot, 腰椎 Lumbar spine, 篩檢 Screening (cross-region).
- Counts on the page are all computed by build_site.py; nothing is hand-written.
- Commit messages: short imperative English summary; the owner writes in Traditional Chinese
  in conversation.

## Suggested next steps

All body regions plus basics, thoracic, headache, dizziness and the cross-region screening section (basics, cervical, thoracic, headache, dizziness, shoulder, elbow, wrist, hip, knee, ankle, lumbar, screen) are live as of 2026-10-18; 455 of the wiki's 468 pages are in (2026-12-17). Since 2026-11 Physiotutors
adds text-only pages (no video) and rewrites old pages in a new format ('In short' / accuracy table /
'What this means in practice'); re-check by fetching every page with `_fields=slug,modified,acf` and
comparing `youtube_ids` and every Sn/Sp/LR number in both directions (a 2026-11-19/20 bulk re-save
touched 419 pages but only shortened titles). Slug discovery tip
for any new region: fetch all wiki entries with `?per_page=20&page=N&_fields=id,slug,title,link,acf`
and group by the `page-header-detail-page` section's `subheading`. Only count `[embed]`
shortcodes (and `youtube.com/embed/` iframes) as videos; plain YouTube links in the text are
related-video or reference links. As of 2026-12-17 every record's `youtube_ids` equals the source page's
embeds (469/469 checked); 8 records have no video (Beighton, trunk control test, Borg RPE, 4-Stage Balance,
VAS, LEFS, Hoover's sign, shoulder-assessment).

1. 468 頁已收 455（2026-12-17），剩 11 頁統計方法學與範本頁（Stats & Methodology: wiki-template, p-value, alpha-level, effect-size, confidence-interval, statistical-power, p-hacking, multiple-comparison-problem-statistics, type-1-error-rate-control, null-hypothesis, type-2-errors），裁決不收（owner decision 2026-10-18). The 2 'Statistics & EBP' pages (kappa-value, reliability-validity-explained) are linked from chapter 05 專業來源 instead of being records.
2. Possible features the owner mentioned: an "其他" bucket for channel videos with no wiki
   page; timestamped segments within a video (needs transcripts — deferred 2026-10-17).

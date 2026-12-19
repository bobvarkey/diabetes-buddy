# X Neurology Scrape — 2026-12-18

**Run:** 2026-12-18 06:00 IST (cron)
**Query intended:** `neurology OR #neurotwitter OR #NeuroX` — Top tab, `since:today`
**Collection method:** Google News RSS index of `site:x.com` + broad neurology query (RSS fallback — browser path unavailable)

## Method / source caveat (read first)

- **Browser scraping did not run.** Chrome/CDP unavailable and the browser-use backend
  refused browser creation with `HTTP 402 Payment Required` on `POST /browsers`.
  Per the fallback skill, one attempt only — no retries.
- **Data source:** `news.google.com/rss/search?q=site:x.com …` (100 items) plus a broad
  neurology RSS query (100 items) for corroboration and context.
- **What RSS gives:** post *text*, the reported *source label* (`X`), and a publish
  timestamp. All `src=` values are literally `X`.
- **What RSS does NOT give:** native `x.com/<user>/status/<id>` URLs, author handles,
  and **engagement counts (likes/reposts)**. Therefore the requested ">100 likes" flag
  **cannot be computed from this source**. Flags below are based on clinical
  significance and independent corroboration instead. Unsourced handles are not guessed.
- Links are Google News article wrappers (they open the item but do not resolve to the
  native post without JS).

## Top 10 posts (recency-ordered, on-domain only)

| # | Posted (UTC) | Lag | Post (trimmed) | Link |
|---|---|---|---|---|
| 1 | 2026-12-17 19:55 | 4.6h | NBC News story on Northwestern Medicine patient **Monica O'Callaghan's ALS journey** — when ALS left her unable to speak, **Senda Ajroud-Driss, MD** (dir., Lois Insolia ALS Clinic) helped her reclaim her voice | [link](https://news.google.com/rss/articles/CBMibEFVX3lxTFBWMkVGa3pBalRGSFFuTUI3cjgxMDdfZHVzMXZUVHJ3amVGd2dkN0ZNNldxZ09sYnZoMy1YV3BXT0lVSURmNUJEajhjRi12ajNwNmRUc3MyNzJEQ3V1TEhpNmdCWVk3MWJ6cVdNWA?oc=5) |
| 2 | 2026-12-17 16:59 | 7.6h | **Cleveland Clinic's new 1-million-sq-ft Neurological Institute** — digitization, distance health, discovery to reshape care/research/education | [link](https://news.google.com/rss/articles/CBMiZkFVX3lxTE9PSktqalFsOEFfcVhQVnJMQWFuXzZ2WXg4ZlRRVnExT0g5dXN6bDg3TFFSdWxVN21CMlBseEdRLXhaM3FadnBKV200YkJxblhnVGRFM2RURG9DRTNzR3g3b1RtcEpPUQ?oc=5) |
| 3 | 2026-12-17 12:00 | 12.6h | **TIA ED care 2013→2021**: shift toward discharge + more intensive ED-based evaluation, with substantial ↑ **CTA**, ↑ **MRI**, ↑ cost per discharged encounter | [link](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBvU0VOM3hkOHQ1TE5YaC1QM3ZOdzlJcEtWTWZBY1ZqSVZOUl9LR0xqT1dHb3luNnJnTjdqdllpbmJPdUtvaDByU3FyTXB6S0FIaE1iUUdTTDJXdkR1cFBZ?oc=5) |
| 4 | 2026-12-16 23:59 | 24.6h | New study in **@GreenJournal (Neurology)**: growing **burden of multiple sclerosis across the United States** (#AANScience) | [link](https://news.google.com/rss/articles/CBMiakFVX3lxTE54QTVGcGFfbjRMcVlqX0pNVGRFVWNrU0Nxbm0zODlfYnUxcy1HSy0xdEFpRC1EenZjYnpBbHVzUzJrcVNCQ1hfREZuX0hld3l6QUJwcHVnZVlKQ0Zsd1p4QVdvelEwLURtVkE?oc=5) |
| 5 | 2026-12-16 16:00 | 32.5h | **Poor cardiovascular health ≈2× risk of stroke, dementia, or late-life depression** vs optimal CVH (2024 study, recirculated under #BrainHealth) | [link](https://news.google.com/rss/articles/CBMiY0FVX3lxTE82NjdaSm4xdHFFY0NOLS1PLW1HcVJIREk4RkljVmFyaGpzNHh2SDVyUWU0TGdUWDBPbkN0WVYxM0VRU0JVSG9jVkthR3FfREhmY3VFR0hCSWJIT2djZ1FYZGhTRQ?oc=5) |
| 6 | 2026-12-16 12:00 | 36.6h | **Neurology Podcast** — Drs. Katie Grouse & **Ronak K. Kapadia** discuss his article **"Infectious Encephalitis"**, December #NeuroinfectiousDisease issue (@AANmember) | [link](https://news.google.com/rss/articles/CBMiY0FVX3lxTE9vLS1xelNZQUlUYXRlS3NWdG1Cc0VxcTRXVlBRWG56M3VDc0hkTlRFY2E4SEV5QWR6YTY3c2JtcDRWN3NxVmFfc3JTbzZ5eWNEbHdpOHh0dmtuTU8wRENMNmNMQQ?oc=5) |
| 7 | 2026-12-16 00:31 | 48.0h | Neurology Podcast — Drs. Alison Christy & **Merry Huang** on her personal experience of **cardiac arrest and #PostpartumDepression** | [link](https://news.google.com/rss/articles/CBMibkFVX3lxTE9Lc0tsUFdkQlpUWkhoRjNBOHdCZ25LYWJtd24zOWRUbDM0SUVEMHIybU5ObTVFeGgyV0hhbTZlNm9tbk9oQjhLcXNmVUtQckhEWF9iR0ZYeGp1ZE1GMXRBNVdPVFlmYnQtWnEzdDFn?oc=5) |
| 8 | 2026-12-15 16:00 | 56.5h | **Lewy body dementia vs Alzheimer's** — overview of LBD, Parkinson's, biomarkers, treatment & research — **Dr. Kathleen Poston**, Stanford movement disorders (@pddoc) | [link](https://news.google.com/rss/articles/CBMiZkFVX3lxTE9XMkNiUkNFZUM4cXlXZmV6djBBNF8xV2Q5ajhwc0FHc2dOOFdOZkx1ZXliWEZ6NzNJLThXd2lZM1FQSWxvRnBUM0M0RjV2Y214SktUVXBmN1VKSmxMT2I5STJBYXR2Zw?oc=5) |
| 9 | 2026-12-15 12:09 | 60.4h | **⭐ FLAGGED** — uniQure: publication in **The Lancet Neurology** of **36-month results, Phase I/II AMT-130**, investigational **gene therapy for Huntington's disease** | [link](https://news.google.com/rss/articles/CBMiYEFVX3lxTFBBQ2FBMGZIb0dYd3Y1bGJZM25ZZzJpWTRFOU5tU2dsbjV6VnNCMVAyZFYxSDZCdENicGFIbW5FZzRnXy1sLUFTTjZ3RmhhTUZ1T2FJbmRtLV8tWnoxeW5DNw?oc=5) |
| 10 | 2026-12-14 18:00 | 78.6h | **Tuan Vu, MD** (USF) on the significance of the approval of **Livsayis (cemdisiran)** in **myasthenia gravis** — mechanism of action, patient-care impact | [link](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9ObzNsdXZkVVp2V3RfVkdxTU94alJ5a1lKY1BYbXE2MW92MjdKTVVZU1JZSDFJa0xPQWU4cTBZdlh0Rlc1TlVTeWRYVUlGMVFZZ2JZVEVOUmgtV2VnRkdj?oc=5) |

## Flags

**⭐ #9 AMT-130 (Huntington's, gene therapy) — the one substantive breaking item.**
- Corroborated independently (grafa.com, 54.9h): *"uniQure reports 75% slower Huntington's disease progression"* on the 36-month Phase I/II data.
- Context from corroboration pass: BLA/MAA submitted under accelerated approval; **FDA decision date May 2027** (Reuters, HDBuzz). Earlier ~80-day-old coverage includes *"uniQure stock crashes as Huntington's gene therapy data weaken"* (Fierce Biotech) — the readout has been contested, so treat "75% slower progression" as company-framed until the peer-reviewed detail is read.

**Not flagged:** #10 Livsayis/cemdisiran — corroboration shows the FDA approval itself is ~4 weeks old (NeurologyLive, Fierce Pharma, MDA ~688–712h); the post is commentary, not news.

**>100 likes:** not computable — RSS exposes no engagement metrics (see caveat). No post is claimed to exceed that threshold.

## Also notable (below the top-10 cut)

- **Brain Health Trials Navigator** (AAN @BrainHealth_AAN) — tool helping patients/families find neuro clinical trials (57.1h).
- **PPMS trial endpoint critique** — MRI brain-volume primary endpoints show poor association with clinical outcomes in primary progressive MS (84.0h). Methodologically pointed; worth a look.
- **Cryptogenic stroke/TIA meta-analysis** — MACE risk persists beyond the acute period and rises over time → argues for long-term CV secondary prevention (80.1h).
- **Mobile stroke units in neurology residency training** (73.8h).
- **SMA types II/III** — geniohyoid muscle ultrasound vs dysphagia severity, cross-sectional study (79.5h). Practical dysphagia biomarker in a population that's hard to assess.

## Volume / filter accounting (verified counts)

- Items retrieved: 100 (X index) + 100 (broad) + 2 targeted corroboration queries (200 items total parsed).
- After dedupe, **96h window: 25 on-domain items kept, 2 excluded by the domain filter**.
- Of the 25, **16 are substantive** clinical/research/patient-story posts; the other 9 were excluded from ranking as:
  3 job ads (OSU Wexner neurohospitalist, RosmanSearch headache/Boise, RosmanSearch subspecialty/Lowell),
  1 reader survey (NeurologyLive 2026 survey), 1 subscription promo (Continuum December issue),
  1 faculty welcome (Northwestern — Anjana Nair, MD), 2 "Key Point" teasers from the Infectious Encephalitis
  article (same source as #6), 1 behind-the-scenes sleep-clinic video (Northwestern).
- Excluded by the domain filter: one off-domain item swept in by a name collision (reality-TV cast bio) and one
  ambiguous "cross-specialty case conference" study whose post text named no neurological condition.
- Freshness: newest indexed X item was **4.6h old** at run time; no staleness problem.

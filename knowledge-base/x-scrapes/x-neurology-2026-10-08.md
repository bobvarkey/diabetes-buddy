# X/Twitter Neurology Scrape — 2026-10-08

## Method note

- Browser approach FAILED this run: `browser_exec` profile `openclaw` daemon died twice on the x.com search URL (Runtime.evaluate timeouts — no Chrome running at 06:08 IST); CDP probe on 127.0.0.1:18800 dead; no `xurl` binary/creds on this machine.
- Fallback per `x-google-news-fallback` skill: Google News RSS, 2 queries (`site:x.com` posts + broad news), parsed from XML.
- ⚠ **X-post index staleness:** newest `site:x.com` wrapper in Google's index is **2026-10-05 19:21:32+00+00** (~2.2d old). **Today's fresh X posts are NOT retrievable without authenticated access** (no xurl token, X login-walled). The 'Top X posts' below are the freshest available wrappers, NOT since-today.
- ⚠ **No engagement data** (likes/reposts/views absent from RSS wrappers) → **'>'100-likes flag impossible this run**; flagged on keyword + recency instead. Handles are often absent; shown where the wrapper title carries one.

Generated: 2026-10-08 06:25 IST · Feeds: 121 KB + 120 KB · X wrappers parsed: 100

## Top 10 X posts (freshest available — ~2.2d stale)

| # | X post (title) | Handle | Date | Hit keywords | URL |
|---|---|---|---|---|---|
| 1 ⭐ | Congratulations to this year’s #NobelPrize in Physiology or Medicine laureates! Their outstanding work is advancing unde | — | Mon, 05 Oct 2026 | brain | https://news.google.com/rss/articles/CBMiX0FVX3lxTE9fYkpsVEdQWDFackFjRWtlaTFicWt1bTJrRmpEaXVvTDRINFB5NVJoUXZ0RXY3eFFxUkJaNk8yeUFBTnR5Xy1EQ1hseWNTOFhld1lTMG5BUkZWWVVzR2Zz?oc=5 |
| 2 | Early Clinical Features of Late-Onset Profound Biotinidase Deficiency in 2 Adult Siblings https://t.co/0Sh6ErgLF6 - X | — | Mon, 05 Oct 2026 | — | https://news.google.com/rss/articles/CBMibkFVX3lxTE04MGtuT1FJTzRyaUdYaElvXzMzSXZ1UjQ5c19wdEpHQzdNbVFlR2pILTNXQVFidTI0b0VlWUVSdkprSkh0Y05POEY3MHRzeVZtOW9obGlvY1MtbnFPN0lZU1RnaEdTeGZPa3RxZDRB?oc=5 |
| 3 ⭐ | Welcome Forus to the AAN’s Practice Success Network! Forus streamlines medication access, at no cost to providers, helpi | — | Mon, 05 Oct 2026 | neuro | https://news.google.com/rss/articles/CBMiakFVX3lxTE9jOTVPaTVicVVCUThDd2dYY1VJaDJrNHczVVVnbkM3RmZvZ1h2S3ZtVU1BS19CRWQxLTZvbGlLTl85azgxMXJZbThYUnhhdGt5NWdzUnd4RzR5U1dpd3lxTjhETWk1UFNpTEE?oc=5 |
| 4 ⭐ | This study developed interim outcome measures for multi-arm, multistage clinical trials in multiple sclerosis. Read more | — | Mon, 05 Oct 2026 | trial, MS | https://news.google.com/rss/articles/CBMibkFVX3lxTFBJY0F2dDNUMGQ1bjJnblZiTWs0QUNURnYzc19KRGlkakhyTzVuZzNYcXFtZFZxV1JFaHNVWTZOcXlaMWl4ODFsMDE5NXlPV3dfbWk4SFczZmNIY2hJWUhrU1ppNUdvQUdtTklqSV9R?oc=5 |
| 5 | This study aimed to describe short-term and long-term risks of mortality and major nonfatal outcomes in patients with PO | — | Mon, 05 Oct 2026 | — | https://news.google.com/rss/articles/CBMiY0FVX3lxTE5ucEx5UkhSMEJFOU5nTmQzOTJwczZIV3lRVXJoTXhvWHAzMFAxeFVJZHVvUGI2R3BtVTR0VENyWlVhWUdhbUZvWGIzaG15RFBrWnhvSklpR1NreU5vc242dmhHSQ?oc=5 |
| 6 ⭐ | Brain and Brainstem Silence, But Body Moves: Complex Motor Movements After Brain Death https://t.co/ucUMxWWZEx - X | — | Sun, 04 Oct 2026 | brain | https://news.google.com/rss/articles/CBMibkFVX3lxTE9UNVQ4UDZWX1licWIwVXdpQkxiMVlQb2gxdjZocTRna3A5dDB4bGRDeldLV2xGUUw2b3FJRnZ1Zk1kMjlpa0JHZ29MVU82ZTdKRncyRkVVNVB1RkF1MlpaN3FzVFBKTWhGazNrZjhn?oc=5 |
| 7 | Key Point 2 from the first Editor's Pick "Amyloid Neuropathies" by Marcus V. Pinto, MD, MS, from the October #Peripheral | — | Sun, 04 Oct 2026 | neuro, MS | https://news.google.com/rss/articles/CBMibkFVX3lxTFBqMWtqVGVpTUpJeW5qUXdHeVlqVVdfaXVNRVJvaXd0bkd2SWhfbzZxTzRJd1YtRURqMklZZ2g3YVdGX19RTjRQc0hwUDZTczNwWmFVOVpVX3ZHa1RPYjk4cWxZYV9GTldqd0pad1FB?oc=5 |
| 8 | Clinical Reasoning: An Immunocompetent Young Adult With Acute Vision Loss https://t.co/QpGRmgKUSx - X | — | Sun, 04 Oct 2026 | — | https://news.google.com/rss/articles/CBMidEFVX3lxTFBOTmdxQV9FZm1HSllMNmtSUTM0ZFBTZzFoSDFsY3ZnbExxejZBR0M1anJCTVI4N0NBSm1UWTRWdlZlTmVzdGNyTjNLWU5PMFBPNUZ5VXlGcURpRUhXSE1pWmlLSDBDSkhRRU9Yc1dYbmhESEhV?oc=5 |
| 9 | This study aimed to determine the prevalence and distribution of vestibulo-ocular reflex abnormalities across subtypes o | — | Sun, 04 Oct 2026 | — | https://news.google.com/rss/articles/CBMibkFVX3lxTE5Xd3VqTGNYUTZSOU5PYVNiaEQ2UVdPdWFxQkk5WnFqNTJkelNsNXpkaWE2eGFKSGxTSGRxZTRaVDRvd2IzY1dCYUJaeno0dkZIOGpibXFTLTFMS0dHLUFIdTlHcnRfSTh1bGdlOHpB?oc=5 |
| 10 | Featured Job Post: Neurologist positions available with Mercy Hospital nationwide. https://t.co/4SY6qcDEPs - X | — | Sun, 04 Oct 2026 | neuro | https://news.google.com/rss/articles/CBMiakFVX3lxTFB3SG1YWEpFdFEzNWtENGxXUnpFM0FVMldJUzk5RVRlQmlSWWhSRjlDR2xHNUtrLXNCMVVydVdmNG4wZFhGLUU4YlZXNVhxX2U5NHEtc0F1MnoyZGVFS0stUWl1Z2NLV2Q2emc?oc=5 |

## Flagged posts (keyword-flagged; NOT engagement-based)

_(4 flagged — matches ⭐ rows above)_

- ⭐ **Congratulations to this year’s #NobelPrize in Physiology or Medicine laureates! Their outstanding work is advancing understanding of the brain. We’re ** — hits: brain — Mon, 05 Oct 2026
  https://news.google.com/rss/articles/CBMiX0FVX3lxTE9fYkpsVEdQWDFackFjRWtlaTFicWt1bTJrRmpEaXVvTDRINFB5NVJoUXZ0RXY3eFFxUkJaNk8yeUFBTnR5Xy1EQ1hseWNTOFhld1lTMG5BUkZWWVVzR2Zz?oc=5
- ⭐ **Welcome Forus to the AAN’s Practice Success Network! Forus streamlines medication access, at no cost to providers, helping neurology practices reduce ** — hits: neuro — Mon, 05 Oct 2026
  https://news.google.com/rss/articles/CBMiakFVX3lxTE9jOTVPaTVicVVCUThDd2dYY1VJaDJrNHczVVVnbkM3RmZvZ1h2S3ZtVU1BS19CRWQxLTZvbGlLTl85azgxMXJZbThYUnhhdGt5NWdzUnd4RzR5U1dpd3lxTjhETWk1UFNpTEE?oc=5
- ⭐ **This study developed interim outcome measures for multi-arm, multistage clinical trials in multiple sclerosis. Read more: https://t.co/LpBSb5VmG8 - X** — hits: trial, MS — Mon, 05 Oct 2026
  https://news.google.com/rss/articles/CBMibkFVX3lxTFBJY0F2dDNUMGQ1bjJnblZiTWs0QUNURnYzc19KRGlkakhyTzVuZzNYcXFtZFZxV1JFaHNVWTZOcXlaMWl4ODFsMDE5NXlPV3dfbWk4SFczZmNIY2hJWUhrU1ppNUdvQUdtTklqSV9R?oc=5
- ⭐ **Brain and Brainstem Silence, But Body Moves: Complex Motor Movements After Brain Death https://t.co/ucUMxWWZEx - X** — hits: brain — Sun, 04 Oct 2026
  https://news.google.com/rss/articles/CBMibkFVX3lxTE9UNVQ4UDZWX1licWIwVXdpQkxiMVlQb2gxdjZocTRna3A5dDB4bGRDeldLV2xGUUw2b3FJRnZ1Zk1kMjlpa0JHZ29MVU82ZTdKRncyRkVVNVB1RkF1MlpaN3FzVFBKTWhGazNrZjhn?oc=5

## Recent general neurology news (broad query, ~24-48h fresh)

| # | Title | Source | Date | URL |
|---|---|---|---|---|
| 1 | LVADs Linked to Concerning Neurologic Events, Strokes Aside - MedPage Today | MedPage Today | Wed, 07 Oct 2026 | https://news.google.com/rss/articles/CBMiX0FVX3lxTFBwTGl3aTcyMFRtdFJTb2NrRFhsbzl6b3JvUTVZS0JtWTd4ZkpCMzdqWHJYd091V216Wmw1cWRpZmZ6b2d0YURvOEhtaFhhVm1qM1hRQkEtZHJNRHV3ZHpr?oc=5 |
| 2 | Medically Speaking program highlights neurological care network for Lakelands - Index-Journal | Index-Journal | Wed, 07 Oct 2026 | https://news.google.com/rss/articles/CBMi-gFBVV95cUxON0VCZHpWMlNacU84X2FwSm1IZmYtbVhEUUlCLXdrbUJtT2hDZnFSdElvNWc3RzVBUEprTTlaeUNDTThaRnZRdHZxbWpaZmdvQlZ6Q3Q5TlRqOUkwX28xUUZrNkxvY2ZYVDZNSUNXMFRwZU1vY01pbVkyYk1IN2VCLW4zSWNUMmFjUC1GRmtKRlhXa0FNZ056NmY5LU1aTS1fRUNfN2ZRelEybHpuM2VUeHVoWmhZbnpaY2dCaTQ3QTdJUWFWcjFNeTFTeXRscGpFclljMWRtRE9xV3BXU00yV1VPNFUxOHJlRGVjUU9lZDRLb21kS3IzSU93?oc=5 |
| 3 | Central Nervous System (CNS) Therapeutic Market To 2035: Aging Demographics and Precision Neurology Drive Expansion - Ne | IndexBox | Wed, 07 Oct 2026 | https://news.google.com/rss/articles/CBMi7AFBVV95cUxON0N1bmhRaE1xMGsza09GQm9BMllab1F4ZmFxNVpkTktiR0t5T3VWMVMxLUdRa0JwbUMwM1pYZU1HRXBSM2pRZ01pOWdDVHMtTGZqaV9wdlFKVUlnNlZuZ0pocHk5SGctcGR0T0E0NG9Eb2JlMDV5bk5pZng2X2djNnZKLVpKRW9VSDJrV2I4aTRJdkhpNHd5b2c5SERpU2Rjc1V2dUNlckNQTGo5UmM3ZGJnTmt3ZzlaWmlPUG5RLWFXWElLV2xWS2h4X29aRGFMVVVHb3lpdy1JZGpQc1E3SXY0d1YxaU5hcXgxSQ?oc=5 |
| 4 | China Clears Quanterix and Innovita SIMOA Instruments and Blood-Based Neurology Tests - Clinical Lab Products | Clinical Lab Products | Wed, 07 Oct 2026 | https://news.google.com/rss/articles/CBMitgFBVV95cUxQVzBwNTFDNjBUSmFKSzJ0MDdtdlpxMHRZUWNaTXZFbmVCVkNCNTFTaXpyMF8wcHk4dHJOalVHRnphekFmVVRuYUhYc2pFRGhtUUpWUnpjb1BPQWxwRzhuTmtCTGkyeEdBcTRBRUNybXRQMk9SOTBPaG02VFJNeXMxOW96OE9welZZNTRuSlBENVpuMDJ1VFlxQVdoZUFYeGRLTnF0YWJWanZDcmxfWGtZMTV4RzFaUQ?oc=5 |
| 5 | Researchers probe the oxytocin system for clues to functional neurological disorder - PsyPost | PsyPost | Wed, 07 Oct 2026 | https://news.google.com/rss/articles/CBMiqAFBVV95cUxONXJ3emZwTUw0WUVId3BrZ1AxVzNHaDRSb0xfMGZFWFdmRldPd1ItVldJb1hLWE1vb2kydnE2V3BBUzF6cG1zem9JQmVBRkt6YV9kRTJWelBHQ0xBVnVhYmNvZFo5RDhPdTB3TFZsYVFfdGF6d2twZzJOMXNMdGxOekEtdmZqYkVkdVVQMFNJUnhteFgzaFg3bHotNElhVVJMVXV0ZlNTN3I?oc=5 |
| 6 | Quanterix partner receives China approval for neurology tests By Investing.com - Investing.com Canada | Investing.com Canada | Wed, 07 Oct 2026 | https://news.google.com/rss/articles/CBMivwFBVV95cUxNa0lGc1hJOEE2SDF1WTVqcjMwd2dYU0tsVmM1WlFFallXMmI1aE9xTHJ3cmExWVZhSE1LUnVselBBR1djZ21LaW5JN2xhLTBwYTlTNEZvV1NxQ2wzcjM0X00tVkNuNllPMk95Z3B5aF94VUFOMnlKc3A1OXVzSlhDajRHYm5OV3FBSWxfTXJKTVplUXVSckdoNmQ0VTdOSzI4YU1GRDJid09YRk1XR2dhM0dqdWdVNThUZF92ZEdfUQ?oc=5 |
| 7 | Quanterix (QTRX) Expands SIMOA Neurology Biomarker Testing Acces - GuruFocus | GuruFocus | Wed, 07 Oct 2026 | https://news.google.com/rss/articles/CBMi0gFBVV95cUxQQTlDY2kwOGZQNWNvbVJiaXl5dEZxd0NtcXM1cTdUcjNvQTJGSkFPak9RLWxqT0QtdkJyZnJvSnpJUmlZTkkyejdicS12ODRHVTJGMTJkaXB5Mkw1YzNpNWdMWlB3RUx6M1l2TnFVMjg3bGluWUktV1g2cFBxZ3ZYMktsWUphNVhvcGhXUF9iNkJyVnotbzFjdm42Ny1oQTA2TTR5eDcwV1I5cERQanFnaTJqdi1zNTZ3NHBIYkdsR2p3WWlUc0ZfWDB1bnloSFZjOFE?oc=5 |
| 8 | Seizure Rates Rise After Mechanical Thrombectomy for Stroke - Neurology Advisor | Neurology Advisor | Wed, 07 Oct 2026 | https://news.google.com/rss/articles/CBMimAFBVV95cUxOLVh5UkRVcVgyRUNkWmpaWVQzc29kZDBTVUdhN1FoUERqRDJTMmVEaEEwcDhIam9PN3htTXhNU2NLbnBtVXpEcjllNmtjU21TRHVERERIM2tYTXJOU3l0R3R1YXZtQ19XVGZKc3lkY2pmbEJWVmtmamNIbUNyNWlhazlNV0VlaDE4ZmpqU1VxSkloYmZQU0NZLQ?oc=5 |
| 9 | MenACYW-TT Exhibits Favorable Safety Profile in Young Children - Neurology Advisor | Neurology Advisor | Wed, 07 Oct 2026 | https://news.google.com/rss/articles/CBMikwFBVV95cUxPRmtaYmpTcEFKM3hFLXBPTEtLV18yLVg0Q1JuOEM2T21TTGZCS1pWSGxvNl9IdnhRUVZpSUVXeEd6RkFwUkJJLUpEYXVzMVdvMnFiSUxXWlF6VDAxT1VLMllLWlNGYS1WTjN0S29qLUdST2x3WHpDdW5fblF1dFRxS1FJOS1ORi15V185UlJabGtaYWM?oc=5 |
| 10 | Hematogenous Pneumococcal Meningitis Linked to Increased Mortality Risk - Neurology Advisor | Neurology Advisor | Wed, 07 Oct 2026 | https://news.google.com/rss/articles/CBMikgFBVV95cUxNTHFQMTYxbl9tTURqd3JHRkNhTk80MFg5ang3Z0hId1ZEclVlOXlsUktvTXJETEdCNHBoRFJaSnlreEQyUEtyTHRYeDVVT2NJTE5NS0tMd1ZPM1hZUkl0UUFnTFNLS0xCZ2U3UURGa3R4dUJRN1NCdnFkc0lBWG1JR283elRNRzAtQ0U3OG80VzBxdw?oc=5 |

## Verification notes
- 'Top 10' selection = sort by RSS pubDate desc, deduped by normalized title, capped at 10; NOT ranked by engagement (unavailable).
- Newest X wrapper 2026-10-05 19:21:32+00 (~2.2d old); broad-query newest 2026-10-07 21:41:12+00 — broad feed IS current; only the site:x.com index lags.
- Wrapper URLs are Google-News redirects that open the original x.com post in a browser; no direct status URL recoverable (2026 format).
- Keyword hits case-insensitive except AI/MS/FDA/SAH/ICH/LVO (kept case-sensitive to avoid substring false positives).
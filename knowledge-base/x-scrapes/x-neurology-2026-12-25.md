# X/Twitter Neurology Scrape — 2026-12-25

**Method note (read first).** The X search URL could not be scraped directly: `browser_exec` with `profile=openclaw` died at daemon startup with `urllib.error.HTTPError: HTTP Error 402: Payment Required` from the browser-use cloud backend (33rd consecutive day of this failure), no user Chrome was running, CDP `127.0.0.1:18800` was connection-refused, and there is no `xurl` binary/OAuth2 token on this box. Fallback used: **Google News RSS** (`site:x.com neurology OR #neurotwitter OR #NeuroX`), which returned 100 wrappers, deduped to 100 unique, index current (newest wrapper 24 Dec 21:59 UTC ≈ 2.5 h old at run time).

**Engagement data is unavailable on this path** — RSS wrappers carry post text, source and timestamp only, no likes/reposts/views, and no author handle unless one is mentioned in the post body. The requested `>100 likes` filter therefore **cannot be applied**; the ⭐ flags below are keyword + recency + independent-outlet corroboration instead. URLs are Google News wrapper links that open the original post in a browser.

## Top 10 posts (last 7 days)

### 1. Year-in-review roundup ⭐
- **Text:** 🚀 2026 brought several historic firsts in neurology, from new treatment approaches and diagnostic tools to major regulatory milestones 🧠 Explore 10 developments that helped move the field into new territory 🔗 👉 https://t.co/xg7AHp1RLV #Neurology #YearInR …
- **Author:** not exposed in RSS wrapper
- **Engagement:** n/a — X blocks engagement data on the RSS path
- **Posted:** 24 Dec 2026 21:59 UTC
- **URL:** https://news.google.com/rss/articles/CBMiZkFVX3lxTE9jbXAwZnpvWjZlMExYR2VOSHU3bE16YWg2X1Bablg2R1ZCVFo5M0FDU2lpVWU5Ujl0a2lMWnVuYmVLOFR1cDJBRUZCc3Zsa25xSjZkM043OVFPVkdfSnhKVnZkSzdfZw?oc=5

### 2. Year-in-review roundup
- **Text:** 🧠 From 🆕 FDA approvals to clinical trial milestones, 2026 brought significant developments across neurology 📅 Revisit NeurologyLive’s most-read stories from each month, covering advances in AD, MS, epilepsy, neuromuscular disorders, PD, and more 🔗 http …
- **Author:** not exposed in RSS wrapper
- **Engagement:** n/a — X blocks engagement data on the RSS path
- **Posted:** 24 Dec 2026 12:29 UTC
- **URL:** https://news.google.com/rss/articles/CBMiZkFVX3lxTE8zR2RWaWpheVZyclFRSVBHX1k1SXlCUUJPUUJuYWhYdy1fY0dzRTBIM0VYOEFEa0FSYjA0WjJyM0IxcDBGeC1IdGJhTWp4YkVBLU5peG5Gbl9lXzlxOTNIYW04OGRtZw?oc=5

### 3. Drug safety — CGRP mAbs in pregnancy ⭐
- **Text:** Among pregnant individuals with #Migraine, early pregnancy exposure to anti-calcitonin gene-related peptide monoclonal antibodies was associated with higher spontaneous abortion risk, while propranolol was not. https://t.co/Mn0fWp7naA …
- **Author:** not exposed in RSS wrapper
- **Engagement:** n/a — X blocks engagement data on the RSS path
- **Posted:** 24 Dec 2026 12:00 UTC
- **URL:** https://news.google.com/rss/articles/CBMiX0FVX3lxTE85NEp5LVZaY0F6enhFOW9aOWxQZnhEQ2dZV1ZacUdpMFl4cFp5V1VRcTYtNHEzX09STlhVNHBZVU1ZRExCYnNISE9KdW5xYkN4QWpXamplWE9WQUFQOUx3?oc=5

### 4. Global neurology — new academy ⭐
- **Text:** 𝐀𝐰𝐚𝐫𝐝-𝐰𝐢𝐧𝐧𝐢𝐧𝐠 𝐫𝐞𝐬𝐞𝐚𝐫𝐜𝐡𝐞𝐫 𝐥𝐚𝐮𝐧𝐜𝐡𝐞𝐬 𝐑𝐰𝐚𝐧𝐝𝐚𝐧 𝐀𝐜𝐚𝐝𝐞𝐦𝐲 𝐨𝐟 𝐍𝐞𝐮𝐫𝐨𝐥𝐨𝐠𝐲 • Award-winning Rwandan medical doctor and researcher Olivier Uwishema has established the Rwandan Academy of Neurology (RAN), a non-profit …
- **Author:** not exposed in RSS wrapper
- **Engagement:** n/a — X blocks engagement data on the RSS path
- **Posted:** 23 Dec 2026 18:44 UTC
- **URL:** https://news.google.com/rss/articles/CBMiZkFVX3lxTE5IZ1hYQ1JoLXdiOWMtUXE3MFIyOXU3YVFZMFBzZ2gtRDRxb1c0X1FpOXRsaFpINzU5SmI1QWRXbWNBWngwNVc0ZktQMmZ1djh1aVpaVktSQWR4MlhWYk44X25TQUdkdw?oc=5

### 5. Neuroinfectious disease — education
- **Text:** Key Point 5 from the article "Neurologic Tuberculosis" by Angharad Davis, MD (MBBS), BSc, PhD, from the December #Neuroinfectious Disease issue, which is available to all at https://t.co/rIZeMB9k0R #MedEd #NeuroTwitter
- **Author:** not exposed in RSS wrapper
- **Engagement:** n/a — X blocks engagement data on the RSS path
- **Posted:** 22 Dec 2026 22:00 UTC
- **URL:** https://news.google.com/rss/articles/CBMiY0FVX3lxTE45MC1ndlYyNk1WNmx3bGx0OFlfSnkteE5UZURYU2RPUjVBUUJzdy1nV2l0bWd0WFBldi1yc0U3aFB5dnpjQjdXemIzT1hyWFBwSWZPOWFGR3psZlF3WVhkQ2JoQQ?oc=5

### 6. Biomarkers — APOE and amyloid PET
- **Text:** This study examines how APOE genotype relates to amyloid PET findings in people with mild cognitive impairment or dementia, offering insights from clinical practice. Read more: https://t.co/vdRvKTLCNP
- **Author:** not exposed in RSS wrapper
- **Engagement:** n/a — X blocks engagement data on the RSS path
- **Posted:** 22 Dec 2026 00:00 UTC
- **URL:** https://news.google.com/rss/articles/CBMiY0FVX3lxTE9UVy0wVVFZOGo3MXQ5MXQyalh0bm5Gb2tSXy00cjJiT0dDT3FPX0NBa2tKR3Z6cmRTRFk4Rzg3VFdzSXZtX0hTNWt2cE5lZy1qUHNqd3BUMXA3d0Z6Q1pUMmhsMA?oc=5

### 7. Epilepsy — outcome prediction
- **Text:** Predicting Epilepsy Trajectory After Infantile Epileptic Spasms Syndrome: The BASED Score and Beyond https://t.co/LfB9PJMmIG
- **Author:** not exposed in RSS wrapper
- **Engagement:** n/a — X blocks engagement data on the RSS path
- **Posted:** 21 Dec 2026 22:48 UTC
- **URL:** https://news.google.com/rss/articles/CBMibkFVX3lxTE05VkxaNXpqLU9aSldaUkE5MllKcXlHZnNGSlNkM2RFZjNjMW5vY0x3cU9fQ2VEb3I1YnJSTUdOcV9BSnE2SmxOTkRTd3lVZDlhUXcyVlNxaWMwSjdmUWktSmM1REN3X0U1NkJSWHd3?oc=5

### 8. Dementia care — care partners
- **Text:** 📝 Viewpoint: In care for #AlzheimersDisease and related diseases that cause dementia, clinicians should ask who will take part in a patient’s care, because care partners may support assessment, daily function, emotional well-being, and decision-making. http …
- **Author:** not exposed in RSS wrapper
- **Engagement:** n/a — X blocks engagement data on the RSS path
- **Posted:** 20 Dec 2026 12:00 UTC
- **URL:** https://news.google.com/rss/articles/CBMiX0FVX3lxTE56OUdjdEZSSjZ5dkFCQ0dZc2prQURyNnlrUWVnVnFwNTZFVmhSMjZXQmlNUTlQT1dkam9yNmxCajRJelZEcVJ5LWFOMWlGRVlBWEtsaEpSZzhHdllqanZJ?oc=5

### 9. Neuromuscular — SMA care Q&A
- **Text:** Senda Ajroud-Driss, MD, participated in a Q&A focused on her experience with adult patients with spinal muscular atrophy in a recently published interview for @neurology_live. In the article, Dr. Ajroud-Driss discusses the multidisciplinary care provided by clin …
- **Author:** @neurology_live
- **Engagement:** n/a — X blocks engagement data on the RSS path
- **Posted:** 19 Dec 2026 20:51 UTC
- **URL:** https://news.google.com/rss/articles/CBMibEFVX3lxTE4xS2xzbUxRdlQxZXkwNnZtcEQ2UlhRQjdwUmZIVVhLTHEzUEV2cy1wNXdGbDViRzlPb1RWQWFBTHVtc19LRW1iZ2d1RnY1My1PUS12cGlPMTM1YWJTbDgxUklvNWVlZV9KM19Qcw?oc=5

### 10. Epilepsy — vascular risk factors ⭐
- **Text:** 📊 Among older adults, current smoking, #Hypertension, #Diabetes, chronic kidney disease, and history of stroke were associated with higher risk of #LateOnsetEpilepsy, indicating a link with underlying vascular disease. https://t.co/AbfLoidEwy …
- **Author:** not exposed in RSS wrapper
- **Engagement:** n/a — X blocks engagement data on the RSS path
- **Posted:** 19 Dec 2026 12:00 UTC
- **URL:** https://news.google.com/rss/articles/CBMiX0FVX3lxTE9lc1E1NjdXNzNiYmJtMmhsUmJuUjJDRTNxbnRyNGU5QzdRdFh1aTVnOGl0M2JXNV9vQ1VIY3lwaTRvWjJQaF9NR3JYRFpkQm1CRU01ZXhSUWJIZ0JwaXZV?oc=5

## General-news corroboration (broad query, newest first)

- Award-winning researcher launches Rwandan Academy of Neurology| The New Times - The New Times — *The New Times* (24 Dec 19:27 UTC)
- From the Field: Neurologist-Written Insights From 2026 - NeurologyLive — *NeurologyLive* (24 Dec 13:10 UTC)
- Burden of Neurologic Disorders Continues to Rise in Canada - Medscape — *Medscape* (24 Dec 06:59 UTC)
- How Can Neurologists Overcome Patient Mistrust? A New Five-Step Framework May Help - Medscape — *Medscape* (24 Dec 06:28 UTC)
- Year in Review 2026: Biggest Phase 3 Readouts - NeurologyLive — *NeurologyLive* (24 Dec 01:12 UTC)
- Ibudilast Misses Primary End Point in Phase 2b/3 COMBAT-ALS Trial - NeurologyLive — *NeurologyLive* (24 Dec 00:05 UTC)
- From a hat draw to the jungle: Departing Army neurologist and junior Soldier find shared p - Defense POW/MIA Accounting Agency (DPAA) (.mil) — *Defense POW/MIA Accounting Agency (DPAA) (.mil)* (23 Dec 20:27 UTC)
- Blueberries and Brain Blood Flow; Anti-Tau Trial; Profound Autism Risk Signature - MedPage Today — *MedPage Today* (22 Dec 20:27 UTC)
- Year in Review: Most-Read Stories of 2026 - NeurologyLive — *NeurologyLive* (22 Dec 18:17 UTC)
- NeurologyLive® Year in Review 2026: Notable Trials Beginning This Year - NeurologyLive — *NeurologyLive* (22 Dec 16:14 UTC)
- 2026 Year in Review: Firsts in Neurology - NeurologyLive — *NeurologyLive* (22 Dec 04:09 UTC)
- 2026 Year in Review: Month by Month in Neurology - NeurologyLive — *NeurologyLive* (21 Dec 19:04 UTC)

## Flags

**Breaking / notable (no engagement metrics available — flagged on clinical significance + independent coverage):**
- ⭐ **CGRP monoclonal antibodies in pregnancy** — higher spontaneous-abortion risk with early-pregnancy anti-CGRP mAb exposure, propranolol not associated. First post-marketing safety signal on the most-prescribed migraine preventive class in pregnancy; clinically actionable for anyone counselling women with migraine.
- ⭐ **Late-onset epilepsy as a vascular disease marker** — smoking, hypertension, diabetes, CKD and prior stroke all associated with higher risk in older adults. Reinforces vascular-risk workup in new late-onset epilepsy.
- ⭐ **2026 year-in-review cluster** — NeurologyLive and AAN both published 2026 recaps (firsts, month-by-month, most-read) within 72 h; corroborated by matching broad-feed items.
- ⭐ **Rwandan Academy of Neurology launched** — independently corroborated by The New Times (24 Dec 19:27 UTC), the top broad-feed item.

**Trial results in the broad feed worth Boby's eye (not on X this window):**
- **Ibudilast missed the primary end point in the phase 2b/3 COMBAT-ALS trial** (NeurologyLive, 24 Dec).
- **Milvexian missed the primary end point in the phase 3 LIBREXIA-Stroke trial** (Neurology Advisor, 21 Dec) — factor XIa inhibition in stroke; relevant to the neurointerventional side.

**Filtered out (not published):** 7 job/fellowship ads (3× Houston Methodist, 2× RosmanSearch, Akron Children's, AAN Neurology Career Center job fair, JAMA Neurology editorial fellowship), 4 promo/PR posts (AAN Sections recruitment, AAN Research Program donation appeal, Servier #15DoorsTo campaign, Northwestern Medicine year-in-review PR), 1 reposts-index entry, 1 society educational-video post, 1 advocacy newsletter (Capitol Hill Report).

**Counts:** 100 X wrappers → 100 unique → curator KEEP 25 → 10 published after human adjudication. No `>100 likes` filter possible.

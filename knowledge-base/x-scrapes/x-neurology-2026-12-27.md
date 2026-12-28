# X / Twitter — Neurology scrape, 2026-12-27

**Run:** Sunday 2026-12-27 06:00 IST · query `neurology OR #neurotwitter OR #NeuroX` (top) · 7-day window

## Method note

- `browser_exec` (profile=openclaw) failed at daemon start: browser-use cloud backend returned **HTTP 402 Payment Required** — no browser session, so x.com search could not be loaded directly.
- No local Chrome running, CDP `127.0.0.1:18800` connection-refused, `xurl` not installed → no authenticated X API path.
- Fallback: Google News RSS (`site:x.com neurology`, then broad `neurology OR #neurotwitter OR #NeuroX`). First `site:x.com` call 429'd; retried after 90 s → http=200.
- X wrapper index freshness: newest wrapper **26 Dec 2026 16:28 UTC** (≈8.1 h lag). Broad news feed newest **26 Dec 21:25 UTC** (≈3.2 h lag).
- 100 X wrappers parsed → 97 unique after dedupe → 28 inside the 7-day window → 10 published after dropping job ads, promo-only posts and off-topic chatter.
- ⚠ **Author handles and engagement data (likes/reposts/views) are not exposed in RSS wrappers** — the `>100 likes` filter cannot be applied on this path, and most authors show as "not exposed". Flags below use clinical weight + recency + broad-feed corroboration instead.

## Top posts

### 1. Epilepsia Cursiva: Running Seizures Heralding Glioblastoma Recurrence https://t.co/yOTHmIjo7k
- **Author:** not exposed in RSS wrapper
- **Text:** Epilepsia Cursiva: Running Seizures Heralding Glioblastoma Recurrence https://t.co/yOTHmIjo7k
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMibkFVX3lxTE02TlZncVhBM3dIOF9HS3NZLUxJUWxTd0xnbHBXTlVST1NyaExGeFR0MjhmcUlmNzRaUmtfOHV1SVliMzk1cXNBWTNObzl1bnhCRVk4cUwxbjJEd0c2TjFEd04xVVJ5b3ktd3VSeTBn?oc=5
- **Posted:** 26 Dec 2026 16:28 UTC · **Topic:** Neuro-oncology / epilepsy

### 2. Meta-analysis: Global #Dementia incidence was estimated at 9.7 per 1000 person-years, with higher incidence in women and in low- and middle-income countries vs high-income countries. https://t.co/mGMoNfm1dv ⭐
- **Author:** not exposed in RSS wrapper
- **Text:** Meta-analysis: Global #Dementia incidence was estimated at 9.7 per 1000 person-years, with higher incidence in women and in low- and middle-income countries vs high-income countries. https://t.co/mGMoNfm1dv
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiX0FVX3lxTFB5bi1pYmlER0dNNE9zRVVmTTY0di1UTjNBelVDaFVTTEhBS1RXTWQwRENYVXMtX0wtT0JsMW5obkZVUmxlX2w5dE11NUVaaEJlQk8wQnUzX0RHTWZHazNn?oc=5
- **Posted:** 25 Dec 2026 12:00 UTC · **Topic:** Neuro-epidemiology

### 3. 🚀 2026 brought several historic firsts in neurology, from new treatment approaches and diagnostic tools to major regulatory milestones 🧠 Explore 10 developments that helped move the field into new territory 🔗 👉 https://t.co/xg7AHp1RLV #Neurology #YearInReview …
- **Author:** not exposed in RSS wrapper
- **Text:** 🚀 2026 brought several historic firsts in neurology, from new treatment approaches and diagnostic tools to major regulatory milestones 🧠 Explore 10 developments that helped move the field into new territory 🔗 👉 https://t.co/xg7AHp1RLV #Neurology #YearInReview …
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiZkFVX3lxTE9jbXAwZnpvWjZlMExYR2VOSHU3bE16YWg2X1Bablg2R1ZCVFo5M0FDU2lpVWU5Ujl0a2lMWnVuYmVLOFR1cDJBRUZCc3Zsa25xSjZkM043OVFPVkdfSnhKVnZkSzdfZw?oc=5
- **Posted:** 24 Dec 2026 21:59 UTC · **Topic:** Year in review

### 4. Neurology Podcast: Drs. Stacey Clardy and Justin Abbatemarco reflect on key advances in neurology in 2026, including advances in CAR T-cell therapy, #GeneTherapy, new insights into #headache management, and more. Listen now: https://t.co/nytdiewTRl
- **Author:** not exposed in RSS wrapper
- **Text:** Neurology Podcast: Drs. Stacey Clardy and Justin Abbatemarco reflect on key advances in neurology in 2026, including advances in CAR T-cell therapy, #GeneTherapy, new insights into #headache management, and more. Listen now: https://t.co/nytdiewTRl
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMibkFVX3lxTE5kLXBYSVNLQzlIMHVQd1pMXy1rQ25SeXVPZDNubXlZOXZNTXVoa2FQd0UtOHNyQ1NkeVFCQUJlSUljUHN4Z0lvTUZnZklsNUF6NGNvRlZrVTRLRk9JN0ZJMXNkNTBOZmtGY3ZsSDhn?oc=5
- **Posted:** 24 Dec 2026 20:10 UTC · **Topic:** Year in review / podcast

### 5. Among pregnant individuals with #Migraine, early pregnancy exposure to anti-calcitonin gene-related peptide monoclonal antibodies was associated with higher spontaneous abortion risk, while propranolol was not. https://t.co/Mn0fWp7naA ⭐
- **Author:** not exposed in RSS wrapper
- **Text:** Among pregnant individuals with #Migraine, early pregnancy exposure to anti-calcitonin gene-related peptide monoclonal antibodies was associated with higher spontaneous abortion risk, while propranolol was not. https://t.co/Mn0fWp7naA
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiX0FVX3lxTE85NEp5LVZaY0F6enhFOW9aOWxQZnhEQ2dZV1ZacUdpMFl4cFp5V1VRcTYtNHEzX09STlhVNHBZVU1ZRExCYnNISE9KdW5xYkN4QWpXamplWE9WQUFQOUx3?oc=5
- **Posted:** 24 Dec 2026 12:00 UTC · **Topic:** Headache / drug safety

### 6. New study published in @GreenJournal: Higher levels of inflammation marker associated with faster cognitive decline: https://t.co/KRZHwaL1Fc
- **Author:** @GreenJournal
- **Text:** New study published in @GreenJournal: Higher levels of inflammation marker associated with faster cognitive decline: https://t.co/KRZHwaL1Fc
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiX0FVX3lxTFBiWXVNd2JLMW1nMVJRT1F3c0hDY1NQd0FwVlo0dUVQRE9RV09SaTdOdXIyY1VvS0VxaWVPNF8tUTFZRjd2M2NCNTlkZmlBaDl1aGVmY241TFctcFVKRHBr?oc=5
- **Posted:** 24 Dec 2026 00:00 UTC · **Topic:** Cognitive / biomarker

### 7. Key Point 1 from the article "Infectious Myelopathies" by Tracey A. Cho, MD, FAAN, from the December #Neuroinfectious Disease issue, which is available to all at https://t.co/HXaPHXBrQZ #MedEd #NeuroTwitter
- **Author:** not exposed in RSS wrapper
- **Text:** Key Point 1 from the article "Infectious Myelopathies" by Tracey A. Cho, MD, FAAN, from the December #Neuroinfectious Disease issue, which is available to all at https://t.co/HXaPHXBrQZ #MedEd #NeuroTwitter
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMibkFVX3lxTE5XTFVzdjgtX3ExU040RlpzbDNyOXd6Smg3NVpnMkRYT3dPQjJtd1JLUlBGYnR1b0lXMjg2eWU1MWxPcGZyTnJ2UzBsWDZuSXdBazVJeWZPRFNMeWU4TzBQTmFYWjdzRXhoZGZ5cmd3?oc=5
- **Posted:** 23 Dec 2026 22:00 UTC · **Topic:** Neuro-infectious

### 8. This study examines how APOE genotype relates to amyloid PET findings in people with mild cognitive impairment or dementia, offering insights from clinical practice. Read more: https://t.co/vdRvKTLCNP
- **Author:** not exposed in RSS wrapper
- **Text:** This study examines how APOE genotype relates to amyloid PET findings in people with mild cognitive impairment or dementia, offering insights from clinical practice. Read more: https://t.co/vdRvKTLCNP
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiY0FVX3lxTE9UVy0wVVFZOGo3MXQ5MXQyalh0bm5Gb2tSXy00cjJiT0dDT3FPX0NBa2tKR3Z6cmRTRFk4Rzg3VFdzSXZtX0hTNWt2cE5lZy1qUHNqd3BUMXA3d0Z6Q1pUMmhsMA?oc=5
- **Posted:** 22 Dec 2026 00:00 UTC · **Topic:** Cognitive / imaging

### 9. Read the latest Capitol Hill Report: Congress delivers major wins for neurology https://t.co/cVKxmwUWB9
- **Author:** not exposed in RSS wrapper
- **Text:** Read the latest Capitol Hill Report: Congress delivers major wins for neurology https://t.co/cVKxmwUWB9
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiX0FVX3lxTE5xdXNsem1yb2ZXdjY0TWg5WUdCS0pHY3luSW9UWGlGOGJkUDU3Vjd5eWpxVzlYMTFCajhLV25CWjNRMlg0aDduMGFrMHFSUEVDdkpPVkpQOEZUZ0xhcFBr?oc=5
- **Posted:** 22 Dec 2026 00:00 UTC · **Topic:** Policy

### 10. 📊 In magnetic resonance imaging–verified #Radiculopathy, sensory disturbances were broader and more overlapping than classic dermatomal maps depict, supporting updated probabilistic maps for clinical interpretation. https://t.co/h8EBxogCpr
- **Author:** not exposed in RSS wrapper
- **Text:** 📊 In magnetic resonance imaging–verified #Radiculopathy, sensory disturbances were broader and more overlapping than classic dermatomal maps depict, supporting updated probabilistic maps for clinical interpretation. https://t.co/h8EBxogCpr
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiX0FVX3lxTE1WNjc3OW4yd3Z6clZ4ZHJnRnFQUUl6aHcxUzFBOXdWVHM3X1JuZVVYSDR2UlU3YXpKbFJrTDhlaVZZVnNFX1l1WnZHUDFScng2REh6MXE4SFdnWThfWDJ3?oc=5
- **Posted:** 21 Dec 2026 16:30 UTC · **Topic:** Neuromuscular / imaging

## Flags

- ⭐ **anti-calcitonin gene-related peptide monoclonal antibodies** — Highest clinical-impact item in the window: CGRP monoclonal antibody exposure in early pregnancy linked to higher spontaneous-abortion risk (propranolol not). Drug-safety signal for a widely used migraine class.
- ⭐ **Global #Dementia incidence was estimated at 9.7 per 1000** — Fresh global dementia incidence meta-analysis (9.7/1000 person-years; higher in women and LMICs) — useful epidemiology for the dementia work.
- **No >100-like flags possible:** engagement metrics are absent from the RSS path. Nothing in this window reads as breaking news — it is the year-in-review / holiday lull; the freshest item is ≈8 h old and is a journal case report, not a news event.

## Corroborating general news (broad feed)

- 26 Dec 21:25 · **Parade Magazine** — A Yale Neurologist Says Women Over 50 Should Eat More of This to Lower Dementia Risk (Hint: It’s Not Blueberries) - Parade Magazine
- 26 Dec 17:10 · **NeurologyLive** — 2026 Year in Review: Neurology News Network Wrapped - NeurologyLive
- 25 Dec 19:40 · **NeurologyLive** — NeurologyLive® Year in Review 2026: Pediatric Neurology - NeurologyLive
- 25 Dec 01:38 · **Johns Hopkins Medicine** — 2026 in Review: Johns Hopkins Medicine Neurology and Neurosurgery - Johns Hopkins Medicine
- 24 Dec 23:31 · **NeurologyLive** — Aging With MS: Mood Is Asked About, Rarely Measured - NeurologyLive
- 24 Dec 17:38 · **News-Medical** — Blood inflammation marker linked to faster memory decline in seniors - News-Medical
- 24 Dec 13:10 · **NeurologyLive** — From the Field: Neurologist-Written Insights From 2026 - NeurologyLive
- 24 Dec 06:59 · **Medscape** — Burden of Neurologic Disorders Continues to Rise in Canada - Medscape

## Dropped (not published)

- Job/fellowship ads: Akron Children's Epileptologist, RosmanSearch General Neurologist, Houston Methodist ×2, AAN Neurology Career Center Job Fair, JAMA Neurology editorial fellowship.
- Promo/PR only: AAN Sections signup, AAN Research donation appeal, Texas Neurology holiday greeting, Servier #15DoorsTo promo, Northwestern year-in-review PR, Alzheimer's agitation sponsored video series.
- Off-topic/chatter: `Francesca Puledda` (wrapper with no post text), @RAGASUDHIN reply about CMC Vellore service bonds, neuroscience biotech market map (finance, not clinical).
- Duplicates: 2 extra wrappers of the Epilepsia Cursiva post and 1 of the Capitol Hill Report were collapsed.

_Generated by Hermes cron (X neuro scrape) via Google News RSS fallback._
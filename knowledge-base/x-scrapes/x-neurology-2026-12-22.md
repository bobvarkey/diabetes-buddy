# X/Twitter Neurology Scrape — 2026-12-22

**Method note (read first):** X/Twitter search was **not** directly accessible this run. The `browser_exec` session `openclaw` failed at daemon startup with `urllib.error.HTTPError: HTTP Error 402: Payment Required` (browser-use cloud backend out of credits — the recurring failure on this box). No `xurl` binary exists on PATH, and no local Chrome with CDP remote debugging was running on 127.0.0.1:18800. Fallback used: **Google News RSS** (`site:x.com neurology OR #neurotwitter OR #NeuroX`).

**Consequence:** RSS wrappers carry post text, wrapper URL and timestamp only. **Author handles and engagement metrics (likes / reposts / views) are not available on this path**, so the requested ">100 likes" flag **cannot be computed** — flags below use on-domain keyword + recency + independent-outlet corroboration instead. Wrapper URLs open the original post in a browser.

- X wrapper index freshness: newest wrapper 6.0 h old at run time (index **current**).
- 99 unique X wrappers total; 29 within 8 days; window widened from 2 → 7 days because the 2-day window held only 4 wrappers (2 of them job ads).
- 11 on-domain posts published after human adjudication (job ads, a 75-years-of-Neurology promo, trial-recruitment ads and a sleep-clinic promo video were filtered out).

## Top 11 neurology posts on X

1. 🧠 Biomarker — _22 Dec 2026 00:00 UTC_
   - Text: This study examines how APOE genotype relates to amyloid PET findings in people with mild cognitive impairment or dementia, offering insights from clinical practice. Read more: https://t.co/vdRvKTLCNP
   - Author: not exposed in RSS wrapper
   - Engagement: n/a — X blocks engagement data on the unauthenticated RSS path
   - URL: https://news.google.com/rss/articles/CBMiY0FVX3lxTE9UVy0wVVFZOGo3MXQ5MXQyalh0bm5Gb2tSXy00cjJiT0dDT3FPX0NBa2tKR3Z6cmRTRFk4Rzg3VFdzSXZtX0hTNWt2cE5lZy1qUHNqd3BUMXA3d0Z6Q1pUMmhsMA?oc=5

2. 🧠 Viewpoint — _20 Dec 2026 12:00 UTC_
   - Text: 📝 Viewpoint: In care for #AlzheimersDisease and related diseases that cause dementia, clinicians should ask who will take part in a patient’s care, because care partners may support assessment, daily function, emotional well-being, and decision-making. htt …
   - Author: not exposed in RSS wrapper
   - Engagement: n/a — X blocks engagement data on the unauthenticated RSS path
   - URL: https://news.google.com/rss/articles/CBMiX0FVX3lxTE56OUdjdEZSSjZ5dkFCQ0dZc2prQURyNnlrUWVnVnFwNTZFVmhSMjZXQmlNUTlQT1dkam9yNmxCajRJelZEcVJ5LWFOMWlGRVlBWEtsaEpSZzhHdllqanZJ?oc=5

3. 💪 Neuromuscular — _19 Dec 2026 20:51 UTC_
   - Text: Senda Ajroud-Driss, MD, participated in a Q&A focused on her experience with adult patients with spinal muscular atrophy in a recently published interview for @neurology_live. In the article, Dr. Ajroud-Driss discusses the multidisciplinary care provided by cli …
   - Author: none stated — post mentions @neurology_live
   - Engagement: n/a — X blocks engagement data on the unauthenticated RSS path
   - URL: https://news.google.com/rss/articles/CBMibEFVX3lxTE4xS2xzbUxRdlQxZXkwNnZtcEQ2UlhRQjdwUmZIVVhLTHEzUEV2cy1wNXdGbDViRzlPb1RWQWFBTHVtc19LRW1iZ2d1RnY1My1PUS12cGlPMTM1YWJTbDgxUklvNWVlZV9KM19Qcw?oc=5

4. ⚡ Epilepsy — _19 Dec 2026 12:00 UTC_
   - Text: 📊 Among older adults, current smoking, #Hypertension, #Diabetes, chronic kidney disease, and history of stroke were associated with higher risk of #LateOnsetEpilepsy, indicating a link with underlying vascular disease. https://t.co/AbfLoidEwy
   - Author: not exposed in RSS wrapper
   - Engagement: n/a — X blocks engagement data on the unauthenticated RSS path
   - URL: https://news.google.com/rss/articles/CBMiX0FVX3lxTE9lc1E1NjdXNzNiYmJtMmhsUmJuUjJDRTNxbnRyNGU5QzdRdFh1aTVnOGl0M2JXNV9vQ1VIY3lwaTRvWjJQaF9NR3JYRFpkQm1CRU01ZXhSUWJIZ0JwaXZV?oc=5

5. ⚡ Epilepsy — _18 Dec 2026 00:30 UTC_
   - Text: In this episode of the Neurology Podcast: Dr. Katie Krulisky and Dr. Erin Conrad discuss the relationship between interictal spike rates and seizure frequency in outpatient #epilepsy patients. Listen now: https://t.co/HxxRyniS3o #NeuroX
   - Author: not exposed in RSS wrapper
   - Engagement: n/a — X blocks engagement data on the unauthenticated RSS path
   - URL: https://news.google.com/rss/articles/CBMiY0FVX3lxTE5nbk9wX3k1Nm5QVV8zUFBkNGRMVWlaTDAtSmlqdlF3aUV2Ty1jUldWTmlxZDdfeXVuUmZsWkEwVU1tYmhpczJOdHRMeFFnZllDVl9zMVh6U2E4NGlnNVdrVVY5SQ?oc=5

6. 💪 Neuromuscular — _17 Dec 2026 22:00 UTC_
   - Text: This review published in the November 11 issue provides an overview of current approaches to DMD and NBS. In an evolving model of care, the challenges and potential factors that may strengthen the practice of family-centered care are also considered. htt …
   - Author: not exposed in RSS wrapper
   - Engagement: n/a — X blocks engagement data on the unauthenticated RSS path
   - URL: https://news.google.com/rss/articles/CBMiY0FVX3lxTE5RMUdTYlgzYnE2eDFWWUJ2UlU5RFpCR1U3Tk9mOGVoeFVVWjVLNzJtSHFPYzZ6UEN6NGtRZFMzMW9WWkJWQVpHeTJoaXBQRWlPeEN1cml0U29Xc2ZXZzdQdUNfQQ?oc=5

7. 🧠 Cognition — _17 Dec 2026 18:11 UTC_
   - Text: New in Neurology Journal @GreenJournal ➡️ @ucsandiego researchers find that subtle differences in executive function and memory, even when someone appears to be cognitively healthy, may indicate who is more likely to develop dementia. 🧠 Read mor …
   - Author: none stated — post mentions @GreenJournal
   - Engagement: n/a — X blocks engagement data on the unauthenticated RSS path
   - URL: https://news.google.com/rss/articles/CBMiZEFVX3lxTE0xc1ZhT0Nla2NBeElqdkhyTUpOZUVQc1k1cXNZSXVNQWRCMUpnU2xXQTd3VV9oM2VnMWFPeEtqZzJOallRSmtBck45ZGYxTXowYVBTYVdkaUh2alpwQ1JaeEpONUs?oc=5

8. 🚨 Stroke care — _17 Dec 2026 12:00 UTC_
   - Text: 📊 From 2013 to 2021, ED care for #TransientIschemicAttack shifted toward discharge and more intensive ED-based evaluation, with substantial increases in #ComputedTomographyAngiography, #MagneticResonanceImaging, and cost per discharged enco …
   - Author: not exposed in RSS wrapper
   - Engagement: n/a — X blocks engagement data on the unauthenticated RSS path
   - URL: https://news.google.com/rss/articles/CBMiX0FVX3lxTFBvU0VOM3hkOHQ1TE5YaC1QM3ZOdzlJcEtWTWZBY1ZqSVZOUl9LR0xqT1dHb3luNnJnTjdqdllpbmJPdUtvaDByU3FyTXB6S0FIaE1iUUdTTDJXdkR1cFBZ?oc=5

9. 🦠 Neuroinfectious — _16 Dec 2026 12:00 UTC_
   - Text: Listen to Drs. Katie Grouse and Ronak K. Kapadia, discuss his article "Infectious Encephalitis" in December #NeuroinfectiousDisease issue. Full episode on all podcast platforms or at https://t.co/Lpergi8eFY @AANmember #NeuroTwitter #NeuroX
   - Author: none stated — post mentions @AANmember
   - Engagement: n/a — X blocks engagement data on the unauthenticated RSS path
   - URL: https://news.google.com/rss/articles/CBMiY0FVX3lxTE9vLS1xelNZQUlUYXRlS3NWdG1Cc0VxcTRXVlBRWG56M3VDc0hkTlRFY2E4SEV5QWR6YTY3c2JtcDRWN3NxVmFfc3JTbzZ5eWNEbHdpOHh0dmtuTU8wRENMNmNMQQ?oc=5

10. 🩺 Clinical pearl — _16 Dec 2026 01:45 UTC_
   - Text: Neurology rules: Headache- take a history CT normal- will MRI change management ? EEG normal- take a history.
   - Author: not exposed in RSS wrapper
   - Engagement: n/a — X blocks engagement data on the unauthenticated RSS path
   - URL: https://news.google.com/rss/articles/CBMiYkFVX3lxTE5FLVMzd09qQTJIQ2hCc3lqdnRMdE1meU92ZkIyYl9MeGFyV1ZYXzhxRFFpTGZXaGpIWDFKdEtsSlI5RnJXbklWUDVodDNOd09ubDA0TnFDOTVPT0JFY1ZEcW1n?oc=5

11. 🧠 Dementia — _15 Dec 2026 16:00 UTC_
   - Text: What is Lewy body dementia, and how does it differ from Alzheimer’s? Join Dr. Kathleen Poston, Stanford Medicine movement disorders expert, for an overview of LBD, Parkinson’s disease, biomarkers, treatment & research. @pddoc 🎧 Listen: https://t.co/jlcS4
   - Author: none stated — post mentions @pddoc
   - Engagement: n/a — X blocks engagement data on the unauthenticated RSS path
   - URL: https://news.google.com/rss/articles/CBMiZkFVX3lxTE9XMkNiUkNFZUM4cXlXZmV6djBBNF8xV2Q5ajhwc0FHc2dOOFdOZkx1ZXliWEZ6NzNJLThXd2lZM1FQSWxvRnBUM0M0RjV2Y214SktUVXBmN1VKSmxMT2I5STJBYXR2Zw?oc=5

## Flags

- **No post crosses a >100-like threshold by measurement — that metric does not exist in this data path.** Do not read the list above as ranked by popularity; it is ranked by recency.
- ⭐ **Notable / high clinical signal (keyword + recency):**
  - 🧠 Biomarker — This study examines how APOE genotype relates to amyloid PET findings in people with mild cognitive impairment or dementia, offering insights from cli
  - ⚡ Epilepsy — 📊 Among older adults, current smoking, #Hypertension, #Diabetes, chronic kidney disease, and history of stroke were associated with higher risk of #La
  - 🧠 Cognition — New in Neurology Journal @GreenJournal ➡️ @ucsandiego researchers find that subtle differences in executive function and memory, even when someone app
  - 🚨 Stroke care — 📊 From 2013 to 2021, ED care for #TransientIschemicAttack shifted toward discharge and more intensive ED-based evaluation, with substantial increases 
  - 🦠 Neuroinfectious — Listen to Drs. Katie Grouse and Ronak K. Kapadia, discuss his article "Infectious Encephalitis" in December #NeuroinfectiousDisease issue. Full episod
- No clearly breaking (same-day, multi-outlet) neurology event surfaced in the X wrapper stream this run. The newest item is a journal study summary on APOE and amyloid PET, not a breaking news event.

## Corroborating general neurology news (broad query, last 48 h)

- _21 Dec 19:04 UTC_ **NeurologyLive** — 2026 Year in Review: Month by Month in Neurology
  https://news.google.com/rss/articles/CBMifkFVX3lxTE91MDBiM2NtOFVRVnFIMHh4MlhvZEk2bmQ0NXBqRV81dTFjLXlUNW9tdmNtTzI0ZFBZSFQxUy1pYzhIZ1dQejg4MWw4aFVVZTM3Y0JvZzNrazBQX2FoR0tBLUg1czcyZFhFb2tHcTUzd1JPOXZJdlNwYm96ZGdrQQ?oc=5
- _21 Dec 18:37 UTC_ **St. Landry Now Online Newspaper** — OGHS Announces Neurologist
  https://news.google.com/rss/articles/CBMieEFVX3lxTFByY3Fma2MwNDZObnlIbE52OTNLOUhVN2VtaHpqNHAxVWxtMm1udmxiNTRfeXJSS2RIMXI1cmkxa0xFVUJaQlZBa3JPU2xfSTRTY1dWaTBxbFh1S05oZktzbFM2dU56RUx1eHNHaWlreGpSZDI3ZjhieQ?oc=5
- _21 Dec 18:04 UTC_ **TAPinto** — St. Luke’s Launches Autoimmune Neurology Program to Diagnose and Treat Complex Neurological Disorders
  https://news.google.com/rss/articles/CBMijgJBVV95cUxPMmxmdktWN1o2VU5DZU5ZV1hQaUNHUHNZRXpELW9zWVZOU2s2TUtzU2l3cFppNVJ1Z0tPRFFDekNoRFNmWXRxSndDQ2xTQk5CV3AwekFLRThuZ0UzNXZIbC1QUGFoZXUtS3dyRzZWY3dkS0swUFhJT09TYzB0OFFzUWc5N25OTkh5d1hPd05rWlZSYmtWX3p0N1VuQmE0b2RfcEd2a3UtaWZaSVBmaVVsU3BCb2xucW9sUldBQjBXSFlWME1kd05WZ09LaFQxQ3hlLVNjNWh4Qmdvck5CVmtnQzk1dzhPWjNTbXpnY0pOeXpzYzVFN0E4UHppOWh1Q0lXN21MMWNhOUhCZlVoN3c?oc=5
- _21 Dec 16:22 UTC_ **NeurologyLive** — Year in Review 2026: Most Impactful FDA Decisions
  https://news.google.com/rss/articles/CBMiiwFBVV95cUxPVnVfX0V4cjNOUFZEd2I4eFdlT3pZQUpfVjVoS1BsYzVPOFhJU3lDdGdFNHBIVk85UU9FV3NoMV95OVNJU2ZVRk1telFYSHBweFRzOE55ZkVON1hGSU9Ga3ladEk2R3pERE1fOENyQmMxT21oZ2laY0xCNzJublZJWllKRFdLeThjMlhR?oc=5
- _21 Dec 16:14 UTC_ **NeurologyLive** — 2026 Year in Review: Firsts in Neurology
  https://news.google.com/rss/articles/CBMif0FVX3lxTE5HT3dVZzZEa1hGVy1YTW9yeGV3N1ZGMkNzbFh3X251Q0VpR3d0LXpidUkyanJ4RlcyRDNodjZmSllEOEFWY3hfQ24wdDJrUUVvNGdpalpRcHAtTWh2ZERiMUZuRXlZQXQxbEpoSDBxV3ZvT21aNDVZSTZNZVR3dWM?oc=5
- _21 Dec 13:14 UTC_ **NeurologyLive** — Hallucination Risk with Continuous Subcutaneous Infusion Therapy
  https://news.google.com/rss/articles/CBMioAFBVV95cUxNUGR1TjByZnlsQk9DMUlLcFFVbnJsSzVRbzRPSTN5N0pXd3dVelRTUlRkajB3cnNJZFJ0MWdQTHV3LUVoR1haeEtaSDBjTkxvWVAyRzBDQ1hzWllOWnZ2ajJZVWhjenJBbkFzTHVwM1I2c2doOGs0T1FNZVFmNEVaR3k4SjVWTjNLYnRiTEpIcldZaXpXRGlVMFFEOFBtVWsx?oc=5
- _21 Dec 05:00 UTC_ **Neurology Advisor** — Updates in Alzheimer Disease Research From the 2026 CTAD Conference
  https://news.google.com/rss/articles/CBMikAFBVV95cUxOa3NUeWRNX0FlVThQY3psamJ4aHB3UzVEVVZyRFlsa25HclMzaFpvRm5fRk5IWEJqQ0NtaXhSd0FqVzZfVGYzQm9PZ2FoaXpEVEpRaWg0amRvbjU2YkFLQUt4NE1BZWQ0Z0NuOTYyRkYtd3ZfOW91eUQ3TjRzVHNhYm9vYmNOV3UzYVJsTjFIWjA?oc=5
- _21 Dec 05:00 UTC_ **Neurology Advisor** — Kindosys Approved as First Treatment for Primary PDCD
  https://news.google.com/rss/articles/CBMinAFBVV95cUxPeWhmU2hmNDZWZG1fSXRSZE9XVE5VRW1xZDlybERLNWZhamFJdXNXeTRpNW1mSFRVVHFnanltMlNxRHNMOElQLUd0Nk1UQlp1WDNyemEwNFFJYXZVbzJyS0lDNl9XV0I3Z2VxSUZUeUJyY2ZzY2ExalNqeEUxeVdZZzdsLUc1UEc1dnRxQm9Ca1JFZXpweVp3R2tNV3A?oc=5
- _21 Dec 05:00 UTC_ **Neurology Advisor** — Mivocabtagene Autoleucel Gets FDA Priority Review for Stiff Person Syndrome
  https://news.google.com/rss/articles/CBMiswFBVV95cUxQdGNBWWtWcVktdGNYdGJfMElRbjl0ZFBWY203SnBEdGhyc0tLYkk5ZWFlSV9xYXZNNUN0WEpPdC1heTdUWTRsSXRBRm13VmdWRlFUQTZOSjRGdVowcXZBcDc2clNQWURES1hUQkRwQkliVDJJT0dCYWQzSko4NFFCaHFOdXZFTHdUVjZmUVhMdFFMWURsd3ZpR2xsMmFDYkI5UkVET1YwSmh0cjVCNlU3Zm9tdw?oc=5
- _21 Dec 05:00 UTC_ **Neurology Advisor** — Milvexian Misses Primary Endpoint in Phase 3 LIBREXIA Stroke Trial
  https://news.google.com/rss/articles/CBMimgFBVV95cUxOWGZicm9MZGpKdldVRUNtbGEwclFlbmR5cXo0ZTlzSUZ3SThqTE1GeU9kRjdSSmxmblRPeTlNRUFyWExHdWd5NEpKeUYyTWFLbTY3NWh5c0g0aHJucmtBdm94ckx4dnppUU5PSzRRczF4ZXo3R2ZEbDczcjNHTS1UeWRHMHF6c0RzZ2lGS0szYnhqd1RYRXAwQWhR?oc=5
- _21 Dec 05:00 UTC_ **Neurology Advisor** — FDA Expands Pombiliti + Opfolda to Adolescents With Late-Onset Pompe Disease
  https://news.google.com/rss/articles/CBMiqAFBVV95cUxQRGhSakRjc3pBNzkzS0FDRExBZFc3QTNtcFMzRF96aTFpLVJxM2dOZVNFd3pCRkR5ZkZuNzdyamlOOVNoYmNnd2Q0QlVDSlk3bExObjN0ZW9lWFd4Nl80S3M3cm5LdG0zd0VkMF9pVnlOTGlxMkZGSi0zc1dhTk5Kb1NRVllOdkhNQU05M1JYczBxWURUT2pmWWZGVS13UWJrbHd1OG4xVng?oc=5
- _21 Dec 05:00 UTC_ **Neurology Advisor** — Concussions May Be Underdiagnosed in the ED in Very Young Children
  https://news.google.com/rss/articles/CBMiqAFBVV95cUxNdFhVcmM5a2FkSDRXZnV3MHZGVm1TVGRsS3prMkR5YVJVN0FfYVBwdzBzODd0S014RFltTUd0UkpsOGhJVG1mRTF3alhKR2RBSVBrQTM0b1pzdVNzbHd1R05Rc1AweEI0RXZLWUR4WWlnaVJIQjhGc0t3TDdDSVhGUEw1TlFkRDNPRzN1cGI3Y2tXQXVzMlJDbmxUdnl3VGpGa0kweWZCdV8?oc=5

_Generated 2026-12-22 06:00 IST by Hermes cron (x-google-news-fallback workflow)._

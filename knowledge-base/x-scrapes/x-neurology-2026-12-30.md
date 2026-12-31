# X / Twitter Neurology Scrape — 2026-12-30 (06:00 IST)

## Method note

- ⚠ **X was not directly scrapable this run.** `browser_exec` (session `openclaw`) died in daemon startup with `urllib.error.HTTPError: HTTP Error 402: Payment Required` from the browser-use cloud backend (34th consecutive day). No local Chrome running (`pgrep -x Chrome` empty), CDP `127.0.0.1:18800` connection-refused, no `xurl` OAuth2 token on this machine.
- Fallback: **Google News RSS** — `site:x.com neurology OR #neurotwitter OR #NeuroX` (http 200, 120 KB, 100 wrappers, 97 unique after dedupe) plus a spaced broad `neurology` query (http 200, 119 KB) for corroboration.
- Index freshness: newest X wrapper **29 Dec 17:02 UTC ≈ 7.5 h before this run** — index current. 2-day window held 20 unique wrappers; no 7-day widening needed.
- **Engagement metrics (likes/reposts/views) do not exist in RSS wrappers**, so the requested `>100 likes` filter cannot be applied. Flags below use keyword salience + recency + **independent-outlet corroboration** in the broad feed instead. Author handles are also absent from 2026 wrappers except where a handle appears in the post body.

## Top 10 neurology posts — last 48 h (29–28 Dec)

### 1. A simple blood test is changing the way we diagnose Alzheimer’s disease. When I started my career as a neurologist, I could only dream of a blood test that could reliably detect Alzheimer’s pathology in the brain. A new study by Schindler and colleagues … ⭐
- **Author:** not exposed in RSS wrapper
- **Text:** A simple blood test is changing the way we diagnose Alzheimer’s disease. When I started my career as a neurologist, I could only dream of a blood test that could reliably detect Alzheimer’s pathology in the brain. A new study by Schindler and colleagues …
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiYkFVX3lxTE53M29jdHVGb2d3RjlKZDhfcy1iem5PeW11YnJ2eGpWbkt2MG92amNDNTdUcm5KVllFQUo0VWRaOXd1bGk4bG1Pd3BxV3VoQ0xINDlJQ0U1YlJSc2pwYWZqRXR3?oc=5
- **Posted:** 29 Dec 2026 14:54 UTC
- **Flag basis:** Corroborated by MedPage Today (29 Dec): 'Alzheimer's Blood Test Accuracy'

### 2. 📊 New-onset #Myopathy after #GLP1 receptor agonist exposure was rare, but fatty acid oxidation disorders, especially sertraline-associated multiple acyl-CoA dehydrogenase deficiency-like disorder, were the most common subtype. … ⭐
- **Author:** not exposed in RSS wrapper
- **Text:** 📊 New-onset #Myopathy after #GLP1 receptor agonist exposure was rare, but fatty acid oxidation disorders, especially sertraline-associated multiple acyl-CoA dehydrogenase deficiency-like disorder, were the most common subtype. …
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiX0FVX3lxTE5sT192Tk51U0RpRXRhalpYenpPNGtWYVFveHplV09IR1VaTDh3TjFxNE9PY2plSW5kalpsNm1wcHg3cWZpVFZyblNVczBnQ3NyeVBrbzlUNDVISmhySnow?oc=5
- **Posted:** 29 Dec 2026 14:00 UTC
- **Flag basis:** Corroborated by MedPage Today (28 Dec): 'GLP-1 Drugs Linked to New-Onset Muscle Disease'

### 3. 🔬 Among patients with unexplained spastic paraplegia and central nervous system white matter hyperintensities, #PLAAT4 variants defined a distinct autosomal dominant leukodystrophy, with arachidonic acid lipids correlating with disability. …
- **Author:** not exposed in RSS wrapper
- **Text:** 🔬 Among patients with unexplained spastic paraplegia and central nervous system white matter hyperintensities, #PLAAT4 variants defined a distinct autosomal dominant leukodystrophy, with arachidonic acid lipids correlating with disability. …
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMihAFBVV95cUxPUkdDNnFkTjBKZE5ZVmRYdFdJbDhTdkJ1SUE0RXIzZ1pqZ2JCU3pJVzdjaTEwZk5JeWdJM0tuNS1rQ1RpTlg3WEgtQXMwZUNqQXVaSXdzZEE0RF9EdFI2cThBak1Yc3hGU19DanctdlFoUUtyeXp1bzJCY25JUTRJelVyOHM?oc=5
- **Posted:** 29 Dec 2026 12:00 UTC

### 4. 📉 Several high profile neurology trials missed their primary end points in 2026, including 4 Alzheimer disease programs, 2 phase 3 trials in relapsing MS, and pivotal studies in myotonic dystrophy and Becker muscular dystrophy. Revisit the trial setbacks our … ⭐
- **Author:** not exposed in RSS wrapper
- **Text:** 📉 Several high profile neurology trials missed their primary end points in 2026, including 4 Alzheimer disease programs, 2 phase 3 trials in relapsing MS, and pivotal studies in myotonic dystrophy and Becker muscular dystrophy. Revisit the trial setbacks our …
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMicEFVX3lxTE5SRHpNc21WcGtsYks3ZGFMbVFtbW52OHV3UVU2eTFUdHdTSkd1enlMM0tud3R4eC1EWUZkaEkwRGE1V2lsa1FFMjdUTzl4MUhwY2gtR2lySFh0OUQwbUN0ZThHTTRjSUt4MlZWMEowMmg?oc=5
- **Posted:** 28 Dec 2026 22:30 UTC
- **Flag basis:** Corroborated by NeurologyLive (28 Dec): 'Year in Review 2026: Trials That Fell Short'

### 5. Key Point 1 from the article "Fungal Central Nervous System Infections" by Daniel J. Minter, MD and Michael J. Bradshaw, MD, FAAN, from the December #Neuroinfectious Disease issue, which is available to all at https://t.co/qNJxWF9fX1 #MedEd #NeuroTwitt …
- **Author:** not exposed in RSS wrapper
- **Text:** Key Point 1 from the article "Fungal Central Nervous System Infections" by Daniel J. Minter, MD and Michael J. Bradshaw, MD, FAAN, from the December #Neuroinfectious Disease issue, which is available to all at https://t.co/qNJxWF9fX1 #MedEd #NeuroTwitt …
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMibkFVX3lxTE5NN1kwRV84OS03bDllNG1WSkJxWi1sUFR5dTRaNDR5M2RnOFdFWm5EUFBSbHo0TDFmNS1NNncyWEFqdWVMSThlVmlYWmVtZ2hJRnNNS0x2RDNIRjdVSFNFTHF5Y2N6eWprNzI0Y2h3?oc=5
- **Posted:** 28 Dec 2026 22:00 UTC

### 6. An early Alzheimer’s disease diagnosis can expand treatment options for eligible patients. @UCLAEastonAD neurologist Dr. Alejandra Sanchez Lopez explains how blood-based biomarkers can help clinicians identify the cause of cognitive impairment and …
- **Author:** @UCLAEastonAD
- **Text:** An early Alzheimer’s disease diagnosis can expand treatment options for eligible patients. @UCLAEastonAD neurologist Dr. Alejandra Sanchez Lopez explains how blood-based biomarkers can help clinicians identify the cause of cognitive impairment and …
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiZEFVX3lxTE5HVHhkQlJBSkxCVmlMVUpxMVRGalFtYlJhcWladVBOX1djRUJ4cVVwTG9sNDd6TnRWemRJbUNkSzRSU0dMenhNb0M3TkRaN21UcGRBNkFWaE1RMUFpZVVmNVJGWkI?oc=5
- **Posted:** 28 Dec 2026 19:00 UTC

### 7. Measuring Between-Attack Burden in Migraine Prevention 📊 Most migraine outcome scales capture disability during attacks, leaving the burden between episodes undermeasured. In a growing migraine research field, this post hoc analysis of 462 …
- **Author:** not exposed in RSS wrapper
- **Text:** Measuring Between-Attack Burden in Migraine Prevention 📊 Most migraine outcome scales capture disability during attacks, leaving the burden between episodes undermeasured. In a growing migraine research field, this post hoc analysis of 462 …
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiYkFVX3lxTFA1MVprTFIyWm5pLU9MN1BaU1ZBY0YyM2piS01mc0ZPR212RUUwendQdmpXdDNERWZSNkpYUTBKTFkyMWp5Y2FwNzVVaGNwTzRsVlh6MW0yR0ZsRUtGcWUtYU5n?oc=5
- **Posted:** 28 Dec 2026 15:00 UTC

### 8. 📢Autonomic Disorders: Advancing the Field Together with the first British Autonomic Society Meeting Autonomic disorders disrupt blood pressure, heart rate, and thermoregulation, yet often face delayed diagnosis because of varied presentations and limited …
- **Author:** not exposed in RSS wrapper
- **Text:** 📢Autonomic Disorders: Advancing the Field Together with the first British Autonomic Society Meeting Autonomic disorders disrupt blood pressure, heart rate, and thermoregulation, yet often face delayed diagnosis because of varied presentations and limited …
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiYkFVX3lxTE1DNmM0OGw4aDQzUTRIMUEtbE5oQ2lZVGQzWlhfWndVTTl6Y3JVaWw1RUFkTzVuU3BHTERiRkJfZjdjeDFlR21Ua2cwVDVQZTVGRldqV1hNQjM3LWpsOTJMWXJ3?oc=5
- **Posted:** 28 Dec 2026 14:00 UTC

### 9. 📢Collateral vessels in acute ischemic stroke - pathophysiology, imaging assessment and relevance for clinical outcome Collateral vessels serve as the brain's backup circulation during acute ischemic stroke, shaping how much tissue remains salvageable …
- **Author:** not exposed in RSS wrapper
- **Text:** 📢Collateral vessels in acute ischemic stroke - pathophysiology, imaging assessment and relevance for clinical outcome Collateral vessels serve as the brain's backup circulation during acute ischemic stroke, shaping how much tissue remains salvageable …
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiYkFVX3lxTE1rd2hmV1V4bXM1UDFZTHNpd2xFOVdkWkxYakZMV3piZXMtbFlKU3Ayd2tCMVZxNm1QYmllOEVweFdoZTZZdk1CLXJ2cm1IRVQycHNFS0tMR3k1NXJPRFhULXFB?oc=5
- **Posted:** 28 Dec 2026 13:22 UTC

### 10. 📢New Frontiers in Pediatric Movement Disorders: Volume II Movement abnormalities in infants, children, and adolescents stem from diverse genetic, neurodevelopmental, metabolic, and acquired causes that complicate early diagnosis. Building on the first …
- **Author:** not exposed in RSS wrapper
- **Text:** 📢New Frontiers in Pediatric Movement Disorders: Volume II Movement abnormalities in infants, children, and adolescents stem from diverse genetic, neurodevelopmental, metabolic, and acquired causes that complicate early diagnosis. Building on the first …
- **Engagement:** n/a — X blocks engagement data on this path
- **URL:** https://news.google.com/rss/articles/CBMiYkFVX3lxTFBZM0tKN1JOR3QwZ1FEU2ZWek8wNjJWam9sOUhVNnA4U2xoRXVlWmRpV0dKOEhXM3dDMVNuSlQ2ZGRxN2ZqVTdycnIybGtWVFRudWd2SGg5MS1yWVBJT1g5UUl3?oc=5
- **Posted:** 28 Dec 2026 11:00 UTC

## Flags

- ⭐ **A simple blood test is changing the way we diagnose Alzheimer’s disease. When I started my career as a neurolo** — Corroborated by MedPage Today (29 Dec): 'Alzheimer's Blood Test Accuracy'
- ⭐ **📊 New-onset #Myopathy after #GLP1 receptor agonist exposure was rare, but fatty acid oxidation disorders, espe** — Corroborated by MedPage Today (28 Dec): 'GLP-1 Drugs Linked to New-Onset Muscle Disease'
- ⭐ **📉 Several high profile neurology trials missed their primary end points in 2026, including 4 Alzheimer disease** — Corroborated by NeurologyLive (28 Dec): 'Year in Review 2026: Trials That Fell Short'

## Filtered out (not clinical news)

- Job/fellowship ads and residency/hospital promo (Meet Your Future Center sessions ×2, Practice Success Network, Mayo Clinic Labs, BioPharma Diagnostics, Michigan Neurology MRI, Northwestern holiday greeting, Mayo #ScholarlySunday congrats, bare 'read the related article' link).

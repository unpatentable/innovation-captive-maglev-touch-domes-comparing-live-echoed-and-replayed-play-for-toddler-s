# Captive Maglev Touch Domes Comparing Live, Echoed and Replayed Play for Toddler Social Screening

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Psychological Assessment](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=psychological-assessment)

---

### Why We Invented This Technology
Roughly 1 million children born each year are likely to be autistic (my estimate: about 130 million births at the WHO's roughly 1 in 127 prevalence), and most live where few or no specialists can assess them. Families can wait months or years while a toddler who cannot ask for food, show pain or follow speech misses early communication support; even in the US, diagnosis typically comes around age four. The best free option, a parent questionnaire such as M-CHAT, flags many children who are not autistic and misses others, while specialist observation needs costly kits and trained staff. The objective alternative, measuring where a child looks during social videos, is sold as EarliPoint, a prescription-only device cleared by the FDA for at-risk children aged 16 to 95 months as an aid to diagnosis, with company-reported adoption in 30 US states. Its developers disclose intellectual property interests, and trade coverage from March 2026 describes it as the only FDA-cleared eye-tracking autism tool. My search did not establish patent numbers, the price per test or the share of delay caused by patents; specialist shortages and regulation also matter. If nothing changes, children keep losing early years of support, and families keep paying in lost work, travel and private assessment fees. An open method would not replace clinicians, but could help them see the right children sooner.

### The Innovation
## Abstract
A toddler plays with two silent, magnetically levitated domes that cannot be removed from their base. When touched, each dome answers from one of three hidden sources: a caregiver's live hand on a linked third dome, a machine echo at a fixed delay, or replayed caregiver gestures unrelated to the child's touch. All three share the same movements and stiffness, so only the timing relationship differs. Levitation current and position reveal touch force without friction, cameras or gaze tracking. Three pairwise choices separate "prefers a responsive person" from "detects any responsiveness" and "is not engaging", and check each other for consistency. The aim is wordless, offline referral evidence from a kit costing about $200 (estimate), pending clinical validation.

## Background & Prior Work
Field workers mostly use questionnaires such as M-CHAT-R/F, which depend on language and parental recall. The leading objective incumbent is EarliPoint, a prescription gaze test. [Its pivotal trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC12731361/) reported 71% sensitivity and 80.7% specificity across all 475 children. **This design targets roughly 200 times lower cost per session and works offline without a clinic; its accuracy is unproven.**

*Basis: one clinic charges [$599 per evaluation](https://www.trifectamedicalgroup.com/autism-evaluations), including clinical service. This design is estimated at $3.00: $200 kit ÷ 500 sessions ($0.40), 30 worker-minutes at an assumed $4/hour ($2.00), and cleaning and repair ($0.60). $599 ÷ $3 ≈ 200.*

Haptic perceptual crossing has been [studied in autistic adults](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5836005/), and [paired maglev teleoperation](https://patents.google.com/patent/US8497767) is known. Neither provides a toddler choice test with matched live, echo and replay sources.

## Competitive Landscape & Strategic Edge
EarliPoint measures where children look. SenseToKnow and START (both recalled) use tablets, with camera-based measures among their tasks. A [published application](https://patents.justia.com/patent/20190298245) uses finger pressure during touchscreen drawing, and a [robot patent](https://patentimages.storage.googleapis.com/e1/6d/9c/e73277a9a2bcd7/US10176725.pdf) covers remotely observed autism interaction. These approaches mainly observe responses to content. The blind spot is reciprocity: whether a child seeks a partner who answers *them*. Testing this requires a responsive partner and a control that differs only in responsiveness. Geared toys undermine that control because motor noise and friction can reveal the source and hide light touches. Contactless levitation removes both problems, and commodity levitation modules already contain the magnets, coils and Hall sensors required.

## Core Concept
**Apparatus.** The child unit has two domes with centres 30 cm apart, and the caregiver unit has one, joined by a 2 m cable. Each dome uses a commodity repulsive levitation module: a base ring magnet, four lateral coils and Hall sensors. A 0.30 kg float hovers about 12 mm high. The float magnet is sealed in a welded polycarbonate cap 110 mm wide. A bolted retaining ring limits lateral travel to ±5 mm and prevents removal. Matching concentric-ring gratings (2 mm pitch) on float and base turn millimetre shifts into visible moving fringes, even if the float spins. Permanent magnets carry the weight, while a microcontroller running at 1 kHz stabilises lateral motion.

**Levitation as force sensor.** Lateral motion on each axis follows m·a = kₙ·x + kᵢ·i + F, where kₙ is the destabilising magnetic stiffness, kᵢ the coil constant and F the child's push. Therefore F = m·a − kₙ·x − kᵢ·i. Representative design values are vertical stiffness 190 N/m, kₙ ≈ 95 N/m, kᵢ ≈ 1 N/A and a coil limit of 1 N. Coil field is subtracted from the Hall reading before calculating x. With a 10 Hz filter, expected force resolution is 20–30 mN (estimate). For field calibration, the unit is placed on a 5° wedge, which applies a known lateral load of m·g·sin5° = 0.26 N in each direction. Pushes above 1 N rest harmlessly against the padded ring and are logged as "saturated", not assigned a force.

**One control law, three sources.** Each dome first cancels kₙ·x, then applies F_cmd = K(r − x) − B·v, with K = 100 N/m and B = 4–8 N·s/m. Feedforward is added for commanded motion. Only the origin of reference r changes:
- **Live (L):** r is the caregiver dome's position. The caregiver feels the opposite coupling force, forming a bilateral teleoperation link.
- **Echo (E):** each child push releases a recorded caregiver gesture, scaled to push impulse, after a fixed delay equal to this pair's median live response time. This is perfectly predictable contingency.
- **Replay (R):** recorded caregiver gestures play at the live response rate, but at random times independent of touch.

Gestures are limited to ±3 mm and 2.5 Hz. An untouched dome does not reveal its source: every 4 s, both untouched domes make the same recorded "invitation" movement. A live link fades in over 0.2 s when touch begins. The caregiver's inactivity therefore cannot make the live dome look dull, and contingency can be discovered only by touching.

**Session.** For two minutes, the child sees the caregiver's hand move a live dome. This establishes that a person can be "inside" the toy and records at least 15 gestures of 0.5–2.5 s plus response latencies. The caregiver then sits behind the child with the hand in an opaque box, and is told only to answer any push playfully and that quiet periods are normal. Twelve 45 s blocks follow, separated by 10 s with both domes still. The pairs L–E, L–R and E–R each appear four times, with sides counterbalanced and order randomised. Neither adult is told the assignment. Total play time is about 13 minutes. The caregiver should answer at least 40% of live pushes within 2 s; otherwise the health worker takes over that role and the session restarts.

**Scoring.** Touch begins when |F| exceeds 0.05 N for 150 ms, or when the float is displaced against its ring or pressed down. It ends after 1 s without contact. For each block, preference is D_AB = ln[(T_A + 1)/(T_B + 1)], where T is touch time in seconds. Least squares fits utilities u_L, u_E and u_R to all blocks:
- **Social specificity:** S = u_L − u_E.
- **Contingency sensitivity:** C = (u_L + u_E)/2 − u_R.
- **Consistency audit:** Q = mean D_LE − (mean D_LR − mean D_ER), which should be near zero.

With block standard deviation σ, the standard error of S is σ/√6, because the indirect comparison through replay adds information to the direct L–E comparison. If σ = 0.8 (an assumption), this is 0.33, so a one-sided 90% call needs about a 1.5:1 touch-time ratio. The standard error of Q is 0.87σ.

**Output rules.** Fewer than six valid blocks, any pair with fewer than two, total touch below 60 s, or |Q| above three standard errors gives **"no result, repeat"**, never "low risk". Reliable C > 0 with S < 0 gives **"responds to contingency, favours machine over person: prioritise specialist referral"**. C not reliably positive gives **"check hearing, vision, movement and general development"**. Reliable C > 0 with S > 0 gives **"no urgent flag from this measure"**. All other patterns are **"uncertain: repeat or refer on clinical concern"**. Parental concern or regression always triggers referral, whatever the score. These thresholds are starting values that must be fixed before validation.

## Physics & Logical Feasibility
Earnshaw's theorem prevents fully passive stability. Here levitation is vertically stable but laterally unstable, with lateral destabilising stiffness half the vertical stiffness (190/2 = 95 N/m). The unstable rate is √(95/0.30) ≈ 18 rad/s, or 2.8 Hz, well within a 1 kHz controller's reach. A 3 mm, 2.5 Hz gesture needs 0.22 N for acceleration plus 0.29 N against magnetic instability. That totals 0.51 N, about half the coil limit. Recovery from the 5 mm stop needs 0.48 N.

At an estimated 5 W per dome, three domes use about 6 Wh in 25 minutes, so a 60 Wh battery supports roughly nine sessions. Wired delay is about 1 ms, and the specified damping far exceeds the sampled-spring passivity requirement K·Δt/2 = 0.05 N·s/m. The critical assumption is behavioural: toddlers must express social preference through touch.

## Implementation Readiness & Key Constraints
All components exist. Analogue levitation boards need replacement firmware-controlled drivers, and each purchased module's stiffness and coil constants must be measured. A plausible sequence is:
1. **Bench work (6–9 months):** force calibration, pull and drop testing, and confirmation that adults cannot identify sources without touching.
2. **Feasibility (about 9 months, 60 children):** completion rates, repeatability and block variance.
3. **Blinded validation (18–24 months, about 500 children, several languages):** comparison with expert diagnosis using locked thresholds.

With 200 autistic participants and 80% sensitivity, the 95% interval would be about ±5.5 percentage points. Recruitment and specialist assessment will dominate the schedule. Estimated development cost is $10–20 million, far below the ceiling. Steel tables and nearby loose magnets must be avoided.

## Utility & Purpose
The kit is intended for toddlers aged about 16–36 months in homes, vaccination clinics and childcare centres where no specialist is available. It gives community workers a structured second line of evidence when a questionnaire is positive, unclear or unsuitable for the family's language. Children do not follow spoken instructions, sit still for calibration, wear equipment or appear on video. The worker receives a plain referral category with a validity check. Separating reduced social preference from poor engagement could also direct some children first to hearing, vision or motor assessment. It supports referral and must not be used to diagnose autism or deny services.

## Potential Applications & Impact
Developmental researchers could use the platform to vary response delay, reliability and reciprocity while keeping movement constant. The same hardware could track change during caregiver-mediated support, or study social contingency in deafblind and minimally verbal children, each requiring separate validation. An optional remote version could let a trained partner play over a mobile connection. It would need passivity control and a matched delay in the echo condition.

The wider contribution is a low-cost instrument for measuring *interaction*, not only reaction. Open designs and a shared, de-identified force-trace format could support independent replication across cultures. Long term, consistency-audited behavioural tests could encourage screening tools that explicitly report an invalid session instead of silently producing a score.

## Market/Adoption Feasibility (If Applicable)
The estimated parts cost is $75 for three levitation modules, $30 for electronics and display, $50 for housings, $25 for the battery and $20 for cable and case, totalling $200. Certified manufacture and distribution could raise this substantially. Even at $30 per session, ten times the estimate, cost would remain about one-twentieth of the $599 clinic charge. Local technicians can replace boards and batteries, but sealed floats should be exchanged, never opened. Likely purchasers are health ministries, non-profits and early-intervention programmes. The main barriers are validation, medical-device approval, worker training and specialist capacity after referral. Deployment should therefore include funded referral pathways.

## Risk & Counterarguments
The strongest objection is construct validity: preference for responsive touch may not track social attention or autism. Motor differences, tactile sensitivity, novelty, fatigue and caregiver style could also affect choices. Matched sources, side balancing and repeat rules reduce these risks but do not eliminate them. Some autistic children will prefer the live dome, so "no urgent flag" must never mean "no autism". Strong magnets are dangerous if swallowed, making welded enclosures, captive floats, abuse testing and pre-use inspection essential. Children or adults with pacemakers, programmable shunts, cochlear implants or other magnet-sensitive implants must be excluded. Consent, data minimisation and respectful, non-deficit language are also required.

## Open Questions & Future Research Directions
Key questions include whether preference reverses reliably at the individual level, how it changes with age, and whether 13 minutes is tolerable. Studies should compare caregivers with unfamiliar partners, test several echo delays, and measure repeatability one week apart. Autistic adults and families should help define acceptable messages and use. An optional probe could silently change live to replay for 8 s and measure whether the child tries to restore the exchange, stopping at any distress. Researchers should also test whether combining the score with a questionnaire improves referral decisions beyond either alone, and whether adaptive block selection shortens sessions without weakening the consistency audit.

## Novelty Threshold Justification
**Medium Novelty.** Live–replay methods, perceptual crossing, touch-force autism measures and maglev teleoperation each exist. The closest behavioural art found is [haptic perceptual crossing in autistic adults](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5836005/), [gaze crossing with replay controls](https://doi.org/10.1098/rstb.2024.0376), and [work on time contingency and interaction choice in autism](https://pmc.ncbi.nlm.nih.gov/articles/PMC12540730). The claimed advance is their specific reconfiguration: simultaneous captive maglev choices, one impedance law with interchangeable live, echo and replay references, touch-gated source disclosure, and direct-versus-indirect preference auditing that can invalidate a session. The searches did not reveal this combination, but they were limited and reviewed as excerpts, so they do not constitute a freedom-to-operate opinion.

## References & Prior Art Checks
- Found by search: sources linked above, plus [double-video infant contingency research](https://www.researchgate.net/publication/256991268_Infants'_sensitivity_to_social_contingency_A_double_video_study_of_face-to-face_communication_between_2-_and_4-month-olds_and_their_mothers).
- Recalled: Klin et al., *Nature*, 2009 (two-year-olds with autism and non-social contingency); Auvray, Lenay and Stewart, 2009 (perceptual crossing); M-CHAT-R/F; SenseToKnow; START.

**Prior art searched:**
1. "live versus replay social contingency detection haptic device autism toddlers perceptual crossing caregiver non-contingent recording": used PMC5836005, PMC12540730, gaze crossing and double video.
2. "patent autism screening toy measuring child touch force contingent response remote caregiver paired haptic magnetic levitation": used US20190298245, US10176725 and US8497767.
3. "EarliPoint Evaluation autism eye-tracking device price per test cost sensitivity specificity 16-30 months": used PMC12731361 and Trifecta.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/captive-maglev-touch-domes-comparing-live-echoed-and-replayed-play-for-toddler-social-screening)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-captive-maglev-touch-domes-comparing-live-echoed-and-replayed-play-for-toddler-social-screening)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-captive-maglev-touch-domes-comparing-live-echoed-and-replayed-play-for-toddler-social-screening)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Captive-Maglev-Touch-Domes-Comparing-Live-Echoed-and-Replayed-Play-for-Toddler-Social-Screening.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Captive-Maglev-Touch-Domes-Comparing-Live-Echoed-and-Replayed-Play-for.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Captive-Maglev-Touch-Domes-Comparing-Live-Echoed-and-Replayed-Play-f.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/aQL6FdTZb_AmFNfEsRS9Tbhcb1-OaqGcjsIFqeRpa8k)
- [View Implementation Guide on Arweave](https://arweave.net/jmnIyecdi4bv8C23HhVzM2ue2Ur7wG2-HDLyfBWe0jM)

**Suggested Citation:**
> Unpatentable.org (2026). *Captive Maglev Touch Domes Comparing Live, Echoed and Replayed Play for Toddler Social Screening.* Defensive Publication Series.
> https://unpatentable.org/innovation/captive-maglev-touch-domes-comparing-live-echoed-and-replayed-play-for-toddler-social-screening

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Psychological Assessment",
  "published": "2026-12-30",
  "arweave_main_tx": "aQL6FdTZb_AmFNfEsRS9Tbhcb1-OaqGcjsIFqeRpa8k",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "jmnIyecdi4bv8C23HhVzM2ue2Ur7wG2-HDLyfBWe0jM",
  "value_unlocked": "$2B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0

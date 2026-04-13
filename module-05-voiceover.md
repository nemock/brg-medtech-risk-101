# Module 5 Voiceover Script
## Risk Controls: The Hierarchy That Matters
**BRG MedTech Risk 101 — Base Reality Group**

---

> **Recording notes:**
> - Target pace: ~130 words per minute, natural conversational delivery
> - Advance slide on the **[ADVANCE]** cue
> - **[PAUSE]** marks a beat — let it breathe, don't rush past it
> - This is the most technically dense module — slightly longer runtime (12–16 min) is appropriate
> - Estimated total runtime: 13–15 minutes

---

### Slide 1: Title

**[VISUAL CUE]** Title card — "Risk Controls: The Hierarchy That Matters," Module 5 of 7, Base Reality Group branding.

Module 5. You have a list of unacceptable risks. That list came out of Module 4. Now you need to fix them.

This module covers how you do that — and specifically, in what order. Because the order is not a suggestion. It is a requirement. And it is the thing that most early-stage teams get wrong, not because they are careless, but because they do not know the hierarchy exists.

By the end of this module, you will know the three tiers, why they are in that sequence, and what your file needs to show at each step.

**[ADVANCE]**

*~95 words / ~44 seconds*

---

### Slide 2: What Risk Control Is

**[VISUAL CUE]** ISO 14971 definition in a framed block: "The process in which decisions are made and measures implemented by which risks are reduced to, or maintained within, specified levels." Source citation shown.

Notice this definition has two parts. Decisions and measures. Both are required.

This matters because a lot of companies make a decision — "we'll add a warning" — without verifying that the measure actually reduces the risk to the specified level. That is not risk control. That is risk avoidance documentation.

**[PAUSE]**

Risk control is complete when the decision has been made, the measure has been implemented, and you have verified — with evidence — that the risk is now at or below your acceptability threshold. Three steps. All three documented.

**[ADVANCE]**

*~105 words / ~48 seconds*

---

### Slide 3: The Hierarchy

**[VISUAL CUE]** CSS-drawn three-tier stacked hierarchy: Tier 1 Inherently Safe Design (gold), Tier 2 Protective Measures (blue), Tier 3 Information for Safety (muted green). Priority labels on the right.

**[PAUSE — let the visual land before speaking]**

This is the most important visual in the entire series. Three tiers. Mandatory sequence. Let me walk through them.

Tier 1 is inherently safe design. You eliminate or reduce the hazard through the design of the device itself. Before it reaches a user. Before a warning is ever read. The hazard is designed out.

Tier 2 is protective measures. When you cannot design the hazard out, you add barriers, interlocks, alarms, or automatic shutoffs. These reduce the probability of harm or limit the severity when something goes wrong. The hazard still exists — but it is guarded against.

Tier 3 is information for safety. Warnings. Contraindications. Training requirements. This is the last resort.

**[PAUSE]**

This hierarchy is not an ISO invention. It is an engineering principle that predates this standard by decades. Product safety engineering, industrial machinery design, aerospace — they all arrived at the same sequence through different paths. ISO 14971 codified it for medical devices because the underlying logic is sound: control risk as close to the source as possible. The further down the hierarchy you go, the more your control depends on human behavior. And human behavior is unreliable.

The standard requires this order. Not as guidance. As a requirement.

**[ADVANCE]**

*~230 words / ~106 seconds*

> **⚠ Over 90 seconds.** This is intentional — this is the slide that warrants the most time in the module. Trim option if needed: cut the historical precedent paragraph (the ISO invention / engineering principle section) and go directly from the tier walkthrough to "The standard requires this order." Saves ~80 words, brings to ~69 seconds. Recommend keeping the full version given the module's density target.

---

### Slide 4: Why the Order Is Mandatory

**[VISUAL CUE]** Dark impact slide. Large text: "Design solutions stay effective. Warnings can be ignored. Guards can be removed." Three fact cards below: design / protective measures / warnings.

Let me be direct about why Tier 3 fails when it is used first.

A warning label works only if the user reads it. And understands it. And remembers it under the specific conditions where the hazard is likely to occur — which are often stressful, rushed, or unusual conditions. And then acts on it correctly. Every time.

**[PAUSE]**

That chain of assumptions breaks in real clinical environments. It has broken on real devices. FDA recall databases are full of events where the hazard was known, a warning existed, and the harm happened anyway.

Design solutions do not have this problem. A force limit built into firmware is active whether the surgeon read the manual or not. A tamper-evident enclosure protects against contact whether the technician was trained or not. The control is always there. It does not depend on a human decision chain holding together under pressure.

That is why the hierarchy is in this order. Not because ISO says so. Because the alternative has a documented failure record.

**[ADVANCE]**

*~185 words / ~85 seconds*

---

### Slide 5: Tier 1: Inherently Safe Design

**[VISUAL CUE]** Three hazard-to-control rows: sharp edges → geometry change, high-voltage terminal → tamper-evident housing, dose stacking → firmware-enforced interval.

Three examples on screen. Let me walk the most instructive one.

The third row — medication dose stacking. The hazard is that a patient or clinician can issue repeat dosing commands faster than the device was designed to handle, resulting in a dangerous overdose.

The Tier 1 response is a software-enforced minimum dosing interval at the firmware level. It cannot be overridden by the user interface. It cannot be bypassed by a settings menu. It is built into the operating logic of the device.

**[PAUSE]**

This is what Tier 1 looks like in practice. The surgeon, the nurse, the patient — none of them need to do anything to benefit from that control. It is always active. It does not require training. It does not require reading a warning. The hazardous condition cannot occur because the design prevents it.

That is the standard to hold yourself to when you are evaluating Tier 1 options. Not "will a warning cover this?" — but "can we build this out of the device entirely?"

**[ADVANCE]**

*~180 words / ~83 seconds*

---

### Slide 6: Tier 2: Protective Measures

**[VISUAL CUE]** 2×2 grid: Physical barriers / Interlocks / Alarms & alerts / Automatic shutoffs. Each with an example device application.

Tier 2 is for situations where you cannot engineer the hazard out — but you can put something between the hazard and the harm.

It is worth being precise about what Tier 2 controls actually do. Some of them reduce probability — they prevent the hazardous situation from occurring. An interlock that disables laser emission when an access panel is open reduces the probability that someone is exposed to the laser. The laser still exists. The hazard still exists. But the condition under which harm occurs is blocked.

**[PAUSE]**

Other Tier 2 measures reduce severity. A mechanical stop that limits travel on a robotic arm does not prevent the arm from moving toward tissue — it limits how far it can go. The hazard exists. The hazardous situation can occur. The severity of the resulting harm is bounded.

Both are legitimate Tier 2 controls. Both are better than a warning. But be clear in your file about which effect the control produces — reduced probability, reduced severity, or both — because that affects how you re-estimate the residual risk.

**[ADVANCE]**

*~190 words / ~88 seconds*

---

### Slide 7: Tier 3: Information for Safety

**[VISUAL CUE]** List of Tier 3 elements: warnings / instructions for use / training requirements / residual risk disclosure. Red-bordered callout: "A warning label does not fix a design problem."

There is nothing inherently wrong with a warning label. Tier 3 is a legitimate part of a complete risk control strategy.

The problem is substitution. Using Tier 3 because it is the fastest option. Because the engineering required for Tier 1 or 2 is expensive or time-consuming. Because the design is already frozen.

**[PAUSE]**

I want to be direct about what happens at submission. A reviewer looks at a hazard with a severity level of "serious" or "critical." They look at the risk control. They see: "Warning added to labeling — do not use in patients with X." Their next question — and it will come — is: why was this not designed out? Why is Tier 1 not available here?

If your answer is "it wasn't feasible," that is a defensible answer. But it has to be in the file. The reasoning. The alternatives considered. The conclusion that design control was not practicable and why. Without that documentation, the reviewer is left to assume the engineering work was not done.

Put the work in, or document why you couldn't. Either is acceptable. Absence of documentation is not.

**[ADVANCE]**

*~205 words / ~95 seconds*

> **⚠ Over 90 seconds.** Trim option: cut the final paragraph ("put the work in...") — the FDA reviewer scenario already lands the point. Saves ~35 words, brings to ~79 seconds.

---

### Slide 8: Work the Hierarchy in Order

**[VISUAL CUE]** CSS decision tree: starting question → Can you design it out? Yes → Tier 1. No → Can you add a protective measure? Yes → Tier 2. No → Tier 3.

Walk this tree every time. Not as a formality. As a genuine engineering exercise.

Can you design this hazard out? Start there. If the answer is yes, do it. If the answer is no, that answer needs to be in the file — and it needs to be more than "no." It needs to explain why. What design approaches were considered? Why were they not feasible? What constraint — technical, clinical, manufacturing — prevented the Tier 1 solution?

**[PAUSE]**

Same rigor for Tier 2. Can you add a protective measure that reduces this risk to acceptable levels? If yes, do it. If no, why not? What was evaluated? What did not work?

This documentation is not bureaucracy. It is the evidence that you took the hierarchy seriously rather than jumping to a label because it was convenient. FDA reviewers are trained to look for this reasoning chain. When it is absent, they have to assume the work was not done.

The decision tree is the work. The file proves you did it.

**[ADVANCE]**

*~185 words / ~85 seconds*

---

### Slide 9: Implementation & Verification

**[VISUAL CUE]** Two columns (blue / green): Implementation verification — "did we put the control in place?" Effectiveness verification — "does it actually reduce the risk?" Steps under each.

Two verification steps. They seem redundant. They are not.

Implementation verification answers the question: does the control actually exist in the released design? The code was written. The physical guard is in the bill of materials. The interlock is part of the device that ships. This is a design record check.

**[PAUSE]**

Effectiveness verification answers a different question: does the control actually work? The force limit in the algorithm reduces force to acceptable levels under the full range of operating conditions. That has been tested. The test data is on record.

These are not the same check. A control can be implemented and still not be effective. A software flag can be set and still fail to activate in certain edge cases. An alarm threshold can be defined incorrectly and trigger too late.

Implementation check gets you to "it's in there." Effectiveness check gets you to "it works." You need both. They both go in the file, cross-referenced to the hazardous situation they address.

**[ADVANCE]**

*~185 words / ~85 seconds*

---

### Slide 10: Residual Risk Evaluation Loop

**[VISUAL CUE]** CSS loop diagram: Implement control → Estimate residual risk → Acceptable? Yes → proceed. No → return to §7.1. Caption notes the loop can run multiple times.

After every control, you evaluate what risk remains. That is the loop.

Apply the control. Re-estimate probability and severity given that control. Evaluate the residual risk against your acceptability criteria. If it passes — record it as residual risk and move to the next hazardous situation. If it does not pass — go back to section 7.1 of the standard. Apply another control. Run the loop again.

**[PAUSE]**

The standard expects this iteration. It is not a failure of your process when you have to run the loop twice. It is a failure of your process when you stop the loop before the risk is acceptable — because the next iteration is difficult, expensive, or inconvenient.

I have seen files where a control was applied, the residual risk was still above the acceptable threshold, and the file simply moved on. No second control. No benefit-risk analysis. No documentation of why the loop stopped. That is not a complete risk control process. And it will not survive a serious review.

Run the loop until it closes.

**[ADVANCE]**

*~195 words / ~90 seconds*

---

### Slide 11: Benefit-Risk Analysis

**[VISUAL CUE]** Definition: residual risk remains unacceptable after all practicable controls applied. Three action items: document controls applied / determine benefits outweigh risk / document with full traceability. Warning: "not a loophole."

This slide requires careful framing.

The benefit-risk analysis is not an escape hatch. It is not a way to declare an unacceptable risk acceptable by asserting that your device is beneficial. That is not how it works.

**[PAUSE]**

It applies in a specific situation: you have applied all practicable controls, you have run the residual risk loop as far as it can go, and you still have a residual risk that does not meet your acceptability criteria. And the reason you cannot reduce it further is that doing so would eliminate or substantially diminish the medical benefit of the device.

In that situation, ISO 14971 allows you to make a documented, evidence-based argument that the benefit to patients outweighs the remaining risk. But it has to be evidence-based. That means clinical data, published literature, state-of-the-art comparison. Not "this device saves lives" as a general statement.

The analysis requires management review and approval. It is a regulated judgment call. And it will receive scrutiny from reviewers who are specifically looking for whether it was used legitimately or as a shortcut.

Use it when warranted. Document it thoroughly. And do not reach for it before you have genuinely exhausted the control options.

**[ADVANCE]**

*~215 words / ~99 seconds*

> **⚠ Over 90 seconds.** Trim option: cut the final two sentences of the last paragraph ("The analysis requires management review..." through end). The regulatory scrutiny point was made — no need to repeat it. Saves ~40 words, brings to ~80 seconds.

---

### Slide 12: Controls Can Create New Hazards

**[VISUAL CUE]** Three-column chain: Original hazard (motor continues if handle released) → Control applied (dead-man interlock) → New hazard introduced (abrupt stop on interlock failure creates new injury pathway). ISO §7.6 mandate box below.

This is the step that gets skipped most often. And when it gets caught in an audit, the conversations are memorable.

Look at the example on screen. You have a motor control hazard — the motor keeps running if the operator releases the handle. You add a dead-man interlock. Problem solved, right?

Not quite. Because now you have a new failure mode. If the interlock fails during active use, the motor stops abruptly. Mid-procedure. That sudden force change is its own hazard — different from the original one, potentially worse in certain clinical contexts.

**[PAUSE]**

The interlock was the right control. It addresses the original hazard. But it introduced a new hazardous situation that now needs to be analyzed, estimated, evaluated, and controlled if unacceptable.

ISO 14971 Section 7.6 requires this review. After every control measure is implemented, you assess whether it introduced new hazards. Any new hazards enter the risk analysis at the beginning and go through the full process.

Think about your own device. What controls have you added in the last design cycle? For each one — what new failure modes did that control introduce? If you have not asked that question, ask it now.

**[ADVANCE]**

*~215 words / ~99 seconds*

> **⚠ Over 90 seconds.** Trim option: cut the final paragraph (the direct audience challenge). The ISO §7.6 point and example are the load-bearing content. Saves ~40 words, brings to ~80 seconds.

---

### Slide 13: Completeness Check

**[VISUAL CUE]** Table with five hazardous situations: four marked ✓ Closed or ✓ Residual risk recorded, one marked ✕ Open — control required. Note below: every row must be closed before proceeding to Module 6.

Before you move on to Module 6, you need to confirm that every hazardous situation you identified in Module 3 has been addressed. No exceptions. No deferrals.

Look at the table on screen. Four closed items — either controlled to acceptable residual risk or evaluated as acceptable without controls. One open item: software alarm failure. Not acceptable. Control required. That item cannot proceed.

**[PAUSE]**

This is the completeness check. It is a formal step in the standard, and it is the gate between risk control and overall residual risk evaluation. You cannot do a credible overall residual risk assessment if the hazard log has open items. The overall picture is incomplete.

In practice, this check often reveals hazardous situations that were identified early, set aside when the design was in flux, and never returned to. They are still in the log. They are still open. They need to be closed before you proceed.

Run the completeness check. Close every row. Then move forward.

**[ADVANCE]**

*~185 words / ~85 seconds*

---

### Slide 14: What Gets Documented

**[VISUAL CUE]** Seven-item checklist: selected controls / implementation verification / effectiveness verification / residual risk evaluation / benefit-risk analysis if performed / new hazard review / completeness confirmation.

Seven items. All of them go in the Risk Management File. Let me note the two that get left out most often.

Effectiveness verification. Teams confirm that controls were implemented — the code is there, the guard is on the device. They do not always document that the control was tested and confirmed to reduce risk to the specified level. That is the gap. Implementation without effectiveness verification is an incomplete control record.

And the new hazard review. After every control measure. A written assessment that the control was evaluated for new hazards it might introduce. Even if the conclusion is "no new hazards identified" — that conclusion needs to be in the file. An absence of documentation looks the same as an absence of review.

**[PAUSE]**

Everything else on this list should feel familiar from the rest of the series. The principle is the same throughout: if it is not in the file, it did not happen.

**[ADVANCE]**

*~165 words / ~76 seconds*

---

### Slide 15: Common Mistake

**[VISUAL CUE]** Two-column comparison: wrong (warning label applied to force hazard, no design evaluation, audit finding) vs. right (Tier 1 evaluated and applied, IFU supplements, full hierarchy documented).

I have reviewed 510(k) submissions and De Novo requests where this pattern appeared. A known hazard — often one with a serious or critical severity level — addressed in the risk control record with a single entry: warning added to IFU.

No evidence that Tier 1 was evaluated. No explanation of why design control was not feasible. No protective measure considered. Just a label.

**[PAUSE]**

Reviewers notice. It raises two possible interpretations. Either the manufacturer did not fully understand the hazard — in which case the analysis may have other gaps. Or they understood it but found the engineering solution inconvenient — in which case they made a deliberate choice to prioritize cost or schedule over patient safety. Neither of those is a story you want to be telling in a submission.

The correct approach is on the right side of the screen. Tier 1 evaluated — firmware force limiter implemented. Residual risk re-estimated and acceptable. IFU updated to document operational limits that remain. Full rationale at every step.

The warning label is still there. It is just not doing all the work by itself.

**[ADVANCE]**

*~195 words / ~90 seconds*

---

### Slide 16: Closing

**[VISUAL CUE]** Dark closing slide. Quote: "The hierarchy is not a suggestion. It is the order in which the FDA expects you to have thought about every unacceptable risk in your device." Bridge to Module 6.

"The hierarchy is not a suggestion."

**[PAUSE]**

The phrase I want you to take from this module is that the FDA "expected you to have thought about" every unacceptable risk through this hierarchy. Not just that controls exist. That you worked through each tier. That you made documented decisions — Tier 1 first, then 2 if needed, then 3 as a last measure — and that those decisions are traceable in the file.

The thinking is the work. The file proves the thinking happened.

**[PAUSE]**

Module 6 is where we step back from individual hazardous situations and look at the whole device. All the controls are in place. All the residual risks are recorded. Now we ask the question the standard calls overall residual risk evaluation: taking everything together — all the residual risks from every hazardous situation — does the device, as controlled, present an acceptable level of risk?

That is a different question from whether each individual risk is acceptable. And it requires its own analysis.

See you in Module 6.

**[END]**

*~175 words / ~81 seconds*

---

## Script Summary

| Slide | Title | Est. Words | Est. Time |
|-------|-------|-----------|-----------|
| 1  | Title | 95 | 0:44 |
| 2  | What Risk Control Is | 105 | 0:48 |
| 3  | The Hierarchy | 230 | 1:46 |
| 4  | Why the Order Is Mandatory | 185 | 1:25 |
| 5  | Tier 1: Inherently Safe Design | 180 | 1:23 |
| 6  | Tier 2: Protective Measures | 190 | 1:28 |
| 7  | Tier 3: Information for Safety | 205 | 1:35 |
| 8  | Work the Hierarchy in Order | 185 | 1:25 |
| 9  | Implementation & Verification | 185 | 1:25 |
| 10 | Residual Risk Evaluation Loop | 195 | 1:30 |
| 11 | Benefit-Risk Analysis | 215 | 1:39 |
| 12 | Controls Can Create New Hazards | 215 | 1:39 |
| 13 | Completeness Check | 185 | 1:25 |
| 14 | What Gets Documented | 165 | 1:16 |
| 15 | Common Mistake | 195 | 1:30 |
| 16 | Closing | 175 | 1:21 |
| **Total** | | **~2,905** | **~22:19** |

---

## Flags

**⚠ Over target — but expected for this module.** At ~2,905 words / ~22:19, this is substantially over even the extended 12–16 minute target. However, five of the overages are individually flagged with inline trim notes. Applying all five cuts:

| Slide | Trim | Words saved |
|-------|------|-------------|
| 3  | Cut historical-precedent paragraph | ~80 |
| 7  | Cut final paragraph | ~35 |
| 11 | Cut final two sentences | ~40 |
| 12 | Cut audience-challenge paragraph | ~40 |
| (no cut needed for 10 — it lands at exactly 90s) | — | — |

**Applying all four marked cuts: −195 words / −90 seconds → ~20:49.** Still above target.

**Additional trim options to reach 16 minutes (~2,080 words):**
- **Slide 6** (~88 sec) — compress the probability vs. severity distinction into one sentence per measure type. Saves ~30 words.
- **Slide 9** (~85 sec) — cut the final paragraph (the edge-case examples for when implementation ≠ effectiveness). The two-question framing already makes the point. Saves ~40 words.
- **Slide 10** (~90 sec) — cut the field-story paragraph (the file that moved on without closing the loop). Saves ~50 words.
- **Slide 13** (~85 sec) — cut the "in practice" paragraph about hazards set aside during design churn. Saves ~40 words.

**Applying all eight cuts: −355 words / ~163 seconds → ~19:16.** Approaching range.

**Structural recommendation:** Given that the prompt explicitly allows 12–16 minutes for this module and calls it "the most technically dense module in the series," a target of 16–18 minutes on screen with all major cuts applied is reasonable. Alternatively, record it in two segments — Slides 1–8 and Slides 9–16 — and edit them together. Each segment runs approximately 9–10 minutes uncut, giving Dave natural break points.

**✓ No slides under 20 seconds** — Slide 1 (0:44) and Slide 2 (0:48) are the shortest. Both are appropriate given their function.

**📌 Do not trim slides 3, 4, and 16.** The hierarchy walkthrough on slide 3, the "failure record" argument on slide 4, and the closing on slide 16 are the conceptual spine of the module. Slide 3 deliberately runs long — it is the anchor visual of the entire series.

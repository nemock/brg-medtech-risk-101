# Module 3 Voiceover Script
## Risk Analysis: Finding What Can Go Wrong
**BRG MedTech Risk 101 — Base Reality Group**

---

> **Recording notes:**
> - Target pace: ~130 words per minute, natural conversational delivery
> - Advance slide on the **[ADVANCE]** cue
> - **[PAUSE]** marks a beat — let it breathe, don't rush past it
> - Estimated total runtime: 11–13 minutes

---

### Slide 1: Title

**[VISUAL CUE]** Title card — "Risk Analysis: Finding What Can Go Wrong," Module 3 of 7, Base Reality Group branding.

Module 3. This is where the work actually starts.

You have a plan. You have your file structure. Management has signed off on the acceptability criteria. Now you have to find everything that can go wrong with your device.

That's what risk analysis is. Not a guess. Not a gut check. A structured process that produces a specific, documented output.

By the end of this module, you'll know the four steps — intended use, safety characteristics, hazard identification, and risk estimation — and exactly what each one requires you to produce.

**[ADVANCE]**

*~95 words / ~44 seconds*

---

### Slide 2: What Risk Analysis Is

**[VISUAL CUE]** ISO 14971 definition displayed in a framed block: "The systematic use of available information to identify hazards and estimate risk." Source citation shown.

Let me read you this definition and then pull it apart.

"The systematic use of available information to identify hazards and estimate risk."

The word doing the most work there is *systematic*. Not intuitive. Not experience-based. Not "we talked about it in the design review." Systematic — meaning a defined process, applied consistently, that produces documented outputs you can defend.

**[PAUSE]**

"Available information" is also important. The standard doesn't require data that doesn't exist. It requires you to use what does exist — published literature, field data from similar devices, your own testing, expert opinion if that's all you have.

Risk analysis isn't a creative exercise. It's a structured discovery process. The structure is the point. Without it, you'll miss things. And what you miss in analysis you can't control in evaluation.

**[ADVANCE]**

*~155 words / ~71 seconds*

---

### Slide 3: The Four Steps

**[VISUAL CUE]** CSS-drawn horizontal flow: Step 01 Intended Use → Step 02 Safety Characteristics → Step 03 Hazard Identification → Step 04 Risk Estimation. Each step connected with arrows.

Four steps. And the sequence matters.

Step 1 is intended use — documenting exactly what your device is for, who uses it, how it's used, and critically, how it might be misused.

Step 2 is safety characteristics — what qualities of the device itself could affect safety? This is where you systematically interrogate your own design.

Step 3 is hazard identification — the actual work of finding every potential source of harm, categorized and documented.

And Step 4 is risk estimation — attaching probability and severity values to each hazardous situation you found.

**[PAUSE]**

These steps are sequential. Each one depends on what came before it. I'll say it plainly: if you start Step 3 before Step 1 is complete, your hazard identification will have gaps. Guaranteed. The two most common categories people miss — use errors and reasonably foreseeable misuse — both require Step 1 to be done first.

**[ADVANCE]**

*~170 words / ~78 seconds*

---

### Slide 4: Step 1: Intended Use

**[VISUAL CUE]** Five-item list: Medical indication / Patient population / User profile / Use environment / Operating principle.

Most founders I talk to believe they know their intended use. They can describe their device in one sentence. They've been pitching it for two years.

What they usually haven't done is written it down formally. And when you force that writing, something happens: the vagueness becomes visible.

**[PAUSE]**

"Intended for use in minimally invasive surgery" — that's a pitch line. It's not an intended use statement. Who is the patient? What's the age range? What comorbidities are contraindications? Who is the user — a fellow, an attending, a scrub tech? Is it used in a major academic medical center or a community OR with limited equipment?

Every one of those questions changes your hazard landscape. The FDA expects precision here. The intended use statement is the foundation every other piece of analysis rests on.

If it's vague, everything downstream is also vague — and vague doesn't survive a submission review.

**[ADVANCE]**

*~160 words / ~74 seconds*

---

### Slide 5: Reasonably Foreseeable Misuse

**[VISUAL CUE]** Definition block: "use not intended by the manufacturer but predictable from human behavior." Example: surgical stapler used outside validated tissue thickness range.

This slide is the one that surprises founders most.

You designed your device for trained surgeons following a specific protocol. I understand that. But the standard requires you to think beyond that.

What happens when a first-year resident uses it instead of the attending? What happens when someone skips a step in the setup sequence because they're in a hurry? What happens when the device gets used on a patient population you didn't design for?

**[PAUSE]**

These aren't hypotheticals. They are foreseeable behaviors — and the standard uses that word deliberately. Foreseeable. If it can be predicted from normal human behavior, even if it goes against the instructions, you are expected to have identified it.

The surgical stapler example on screen is real. Staplers are used outside their validated tissue thickness range. Every surgeon knows it happens. That use is not recommended — but it is foreseeable, and it must appear in your risk analysis.

"We didn't intend that use" is not a defense. It's a gap in your file.

**[ADVANCE]**

*~185 words / ~85 seconds*

---

### Slide 6: Step 2: Safety Characteristics

**[VISUAL CUE]** Two-column grid: qualitative characteristics (left) and quantitative characteristics (right). Examples under each.

Step 2 is where the engineering and the risk analysis connect.

Before you can identify specific hazards, you need to systematically ask: what is it about this device — its design, its materials, its outputs — that could affect safety? That's what safety characteristics are.

Let me give you a concrete example. If you're building a surgical robot, one of your safety characteristics is its force output. There's a maximum force the end effector can apply to tissue. That number matters. If it's exceeded — by a software error, by a calibration failure, by an unexpected patient movement — there's a harm pathway. Defining that limit isn't optional. It's where you start identifying what could go wrong.

Same logic for a drug delivery device. Flow rate is a safety characteristic. The range of acceptable doses is a safety characteristic. A sensor that measures concentration is a safety characteristic.

**[PAUSE]**

ISO 14971 Annex A provides a prompt list for this step. Use it. It's not exhaustive, but it will surface characteristics you wouldn't have thought to name on your own.

**[ADVANCE]**

*~185 words / ~85 seconds*

---

### Slide 7: Step 3: Hazard Identification

**[VISUAL CUE]** Three columns drawn in CSS: Energy Hazards (Annex C.2) / Biological & Chemical Hazards (Annex C.3) / Performance-Related Hazards (Annex C.4/C.5). Examples under each column.

The standard gives you a structure for hazard identification in Annex C. Three categories. Let me walk through one example from each.

Energy hazards. Think about a high-voltage electrode cable on an electrosurgical device. Under normal conditions, the insulation contains the current. If that insulation fails during an active procedure — that's your energy hazard pathway. Electrical burn. Cardiac event. The hazard is the energy stored in the system.

Biological and chemical hazards. Consider a device with inadequate reprocessing instructions. The instructions say "wipe with 70% isopropyl alcohol" but don't address the tissue channels inside the device. Residual biological material becomes a contamination hazard. That's Annex C.3 territory.

Performance-related hazards. A diagnostic device that produces an incorrect measurement output. A blood glucose monitor that reads 20% low. The patient adjusts their insulin accordingly. The harm isn't from energy or biology — it's from a performance failure that flows through a clinical decision.

**[PAUSE]**

Use all three columns. Every device has hazards in every category. If one of your columns is empty, that's a flag — not a sign you have a uniquely safe device.

**[ADVANCE]**

*~200 words / ~92 seconds*

> **⚠ Just over 90 seconds.** Trim option: cut the last paragraph (the "empty column" flag) and deliver it verbally as an aside. Saves ~30 words.

---

### Slide 8: Hazard vs Hazardous Situation

**[VISUAL CUE]** Four-node CSS flow: Hazard → Sequence of Events → Hazardous Situation → Harm. Each node has a label, definition, and device example.

Spend some time on this slide. This distinction breaks more first-time risk files than anything else.

A hazard is a potential source of harm. It's a property or condition. The hazard exists whether or not anyone is ever hurt by it.

A hazardous situation is what you get when someone is actually exposed to that hazard through a foreseeable sequence of events.

**[PAUSE]**

Here's the chain. Say your device has a loose electrode cover — that's the hazard. Now there's a sequence of events: a nurse doesn't notice the loose cover during setup, the patient is brought in, the device is activated. The hazardous situation is the patient in proximity to a live terminal during active use. The harm, if the sequence completes, is an electrical burn.

Risk estimation happens at the hazardous situation level. Not at the hazard level. That's where most people get it wrong — they estimate how likely it is that the cover comes loose, not how likely it is that the full sequence plays out with a patient exposed.

If you catch yourself estimating probability for the hazard itself, back up. You need the hazardous situation first.

**[ADVANCE]**

*~200 words / ~92 seconds*

> **⚠ Just over 90 seconds.** Trim option: remove the last paragraph and let the chain diagram speak. Saves ~35 words.

---

### Slide 9: Normal AND Fault Conditions

**[VISUAL CUE]** Two columns: Normal operation (blue) and Fault conditions (amber). Four examples under each.

A complete hazard analysis covers both columns. Let me be clear about what I mean by that.

Normal operation hazards are the ones people think about — the hazards present when the device is working exactly as designed. Thermal output from an ablation device during normal delivery. Electrical fields from routine operation. These are expected. You design around them.

Fault condition hazards are the ones people miss. What happens when the software crashes mid-procedure? When the sensor fails and reports a value that's wrong? When the mechanical component fails under load?

**[PAUSE]**

Here's what I see in practice. A team does a thorough normal operation analysis. They identify the hazards, document the hazardous situations, run the estimation. Solid work.

Then I look at fault conditions. Half the column is empty. The assumption, usually unstated, is that fault conditions are unlikely enough that they don't need the same rigor.

That is not how ISO 14971 works. Fault conditions require the same systematic treatment. Low probability doesn't mean you skip the analysis — it means the probability estimate goes in the risk matrix.

**[ADVANCE]**

*~185 words / ~85 seconds*

---

### Slide 10: Step 4: Risk Estimation

**[VISUAL CUE]** CSS-drawn 5×5 risk matrix. Probability levels on Y-axis (Frequent to Improbable), Severity levels on X-axis (Negligible to Catastrophic). Color zones: green low through red critical.

Risk estimation is where you take everything you found in hazard identification and assign values to it.

The matrix on screen is a 5×5 grid. Probability on one axis — from Frequent down to Improbable. Severity on the other axis — from Negligible out to Catastrophic. Where they intersect gives you your risk level.

Walk the extremes first. Top right corner: frequent probability, catastrophic severity. That's critical risk. That requires controls, and it requires aggressive ones. Bottom left: improbable probability, negligible severity. That's low risk — likely acceptable without intervention.

**[PAUSE]**

Now look at the diagonals. High probability, minor severity — that's medium risk. Something happens a lot, but each occurrence is small. Low probability, critical severity — that's still high risk. Rare but devastating. The matrix is doing the work of making sure you don't dismiss rare catastrophic outcomes because they're rare.

Two things to remember about the matrix. First: your specific probability and severity levels must be defined in your Risk Management Plan — before you run the analysis. Second: the matrix is a communication tool. It lets your team, your management, and your regulator read your risk levels at a glance. That visual clarity is part of its value.

**[ADVANCE]**

*~210 words / ~97 seconds*

> **⚠ Over 90 seconds.** Trim option: cut the last paragraph (matrix as communication tool) and let the visual carry it. Saves ~50 words, brings to ~73 seconds.

---

### Slide 11: Probability Sources

**[VISUAL CUE]** Five items with blue-border treatment: Published standards / Field data from similar devices / Usability studies / Clinical evidence / Expert opinion (documented).

Where does your probability data come from?

This is a question I get constantly, especially from early-stage teams. You have a novel device. You have no post-market data. You're not sure what literature applies. So how do you estimate probability?

The standard gives you a list of accepted sources. Let me walk through them.

Published standards and scientific literature — component failure rates, material degradation data, clinical complication rates. If there's published data on a material similar to yours, that's a legitimate input.

Field data from similar devices — MDR database, competitor device recalls, complaint data from a predicate device. This is often underused. The FDA's MAUDE database is publicly available and full of real-world failure data.

Usability and human factors studies — if you've run formative evaluations, the observed use error rates are data. Document them.

**[PAUSE]**

And expert opinion — which is listed last for a reason. It's legitimate when nothing else exists. But it has to be documented: who is the expert, what is their basis, and what is the specific estimate they provided. Undocumented expert opinion is not a data source. It's a gap.

**[ADVANCE]**

*~195 words / ~90 seconds*

---

### Slide 12: Severity Scale

**[VISUAL CUE]** Five-level severity scale with color gradient: Negligible (green) → Minor → Serious → Critical → Catastrophic (red). Each level has a definition and example.

Severity is the other half of the estimation.

Five levels. Let me name them and give you the anchor points.

Negligible — no injury, no medical intervention. Mild skin irritation that resolves. This is the floor.

Minor — reversible injury that doesn't require professional medical attention. A small laceration. Short-term pain.

Serious — significant injury that requires professional medical intervention. An infection requiring antibiotics. A wound that reopens and needs surgical closure.

Critical — permanent or severe injury. Long-term impairment of function. Nerve damage. Organ injury.

Catastrophic — death or life-threatening injury. Cardiac arrest. Fatal hemorrhage. This is the ceiling.

**[PAUSE]**

A few things to note. First: your definitions of these levels get documented in the Risk Management Plan before the analysis begins. Second: they must be specific to your device and patient population. A "serious" injury for a pediatric device may have different parameters than for an adult implant. Third: consistency matters — the same team member who grades the first hazard should be grading the last one, using the same definitions throughout.

**[ADVANCE]**

*~185 words / ~85 seconds*

---

### Slide 13: When You Cannot Estimate Probability

**[VISUAL CUE]** Situation box (amber): "No credible data exists to estimate probability." Three action steps below: document anyway / carry forward to evaluation / apply controls regardless.

This is a slide that removes a common excuse — and I say that with some empathy, because I understand why the excuse forms.

You've identified a hazardous situation. You've looked for data. There's nothing directly applicable. The device is novel. The failure mode is rare. You genuinely cannot put a number on the probability.

So what do you do?

**[PAUSE]**

You document the hazardous situation anyway. You note in the file that probability cannot be estimated from available data, and you record what you looked for. Then you carry that situation forward to risk evaluation — treating it with the same rigor as everything else. And you apply controls.

The standard does not allow "unknown probability" to be a reason for not controlling a hazard. Think about it from first principles: if you don't know how likely something is, you don't know it's unlikely. The conservative position is to treat it as requiring control.

This is not a dead end. The process continues. What changes is how you document the estimation step — but nothing else stops.

**[ADVANCE]**

*~185 words / ~85 seconds*

---

### Slide 14: What Gets Documented

**[VISUAL CUE]** Eight-item checklist grid: device ID / analyst ID / scope and date / intended use / safety characteristics / hazards / hazardous situations / risk estimates with data sources.

Let's talk outputs. What does a completed risk analysis actually produce?

The file needs to contain device identification — what version of the device was analyzed, including hardware and software revision.

Analyst identification — who did the analysis, and documentation of their competence in the three areas from Module 2: device knowledge, clinical context, and risk methodology.

Scope and date — what's covered by this analysis, and when it was done. If the design changes, this date matters.

The complete intended use and foreseeable misuse documentation from Step 1. The safety characteristics from Step 2.

And then the core outputs: every hazard identified, every hazardous situation with the sequence of events, and for each hazardous situation, the probability and severity estimates with their documented data sources.

**[PAUSE]**

That last point is worth emphasizing. Every estimate needs a source. If you wrote "low probability" because it seemed right, that's not traceable. If you wrote "low probability based on published failure rate data for [specific component]," that's traceable. One holds up in an audit. The other doesn't.

**[ADVANCE]**

*~190 words / ~88 seconds*

---

### Slide 15: Common Mistake

**[VISUAL CUE]** Two-column comparison: wrong sequence (left, red) showing hazard identification before intended use, with gap markers. Right sequence (green) showing the correct order.

I want to close with something I have seen repeatedly in the field.

Teams start identifying hazards before they've completed their intended use documentation. Sometimes it's because they're eager to make progress. Sometimes it's because they think they know their device well enough. Sometimes it's just how the project unfolded — the design review scheduled for Tuesday, the risk analysis kicked off Thursday, no one asked whether Step 1 was actually done.

**[PAUSE]**

Here's what happens. The hazard identification proceeds. The hazard log gets populated. It looks complete. But because the intended use was vague or absent, the analysis never fully considered how the device would behave in the hands of a first-time user in a community hospital without a trained support rep present. The use-error hazard category is thin or missing. Foreseeable misuse scenarios didn't get surfaced.

You don't know you have a gap, because you don't know what you didn't consider.

I have seen this produce audit findings at submission. I have seen it produce recalls. Do the steps in sequence. Intended use first. Every time.

**[ADVANCE]**

*~195 words / ~90 seconds*

---

### Slide 16: Closing

**[VISUAL CUE]** Dark closing slide. Quote: "You cannot control a risk you have not found. Risk analysis is how you find all of them." Bridge to Module 4 shown below.

You cannot control a risk you have not found.

**[PAUSE]**

That's what this whole module has been about. Risk analysis is the discovery phase. It's the systematic work of finding every hazard, tracing every pathway from hazard to harm, and putting probability and severity values on every hazardous situation.

When you do it right — following the four steps in sequence, using the hazard category framework, populating both normal and fault conditions — you end up with a complete picture of what your device can do to a patient or user.

**[PAUSE]**

Module 4 is where we take that picture and decide what to do about it.

Risk evaluation. Which of these risks are acceptable as they stand? Which ones require controls? What criteria do you apply? That's what's next.

You've done the discovery. Now we evaluate what you found.

**[END]**

*~140 words / ~65 seconds*

---

## Script Summary

| Slide | Title | Est. Words | Est. Time |
|-------|-------|-----------|-----------|
| 1  | Title | 95 | 0:44 |
| 2  | What Risk Analysis Is | 155 | 1:11 |
| 3  | The Four Steps | 170 | 1:18 |
| 4  | Step 1: Intended Use | 160 | 1:14 |
| 5  | Reasonably Foreseeable Misuse | 185 | 1:25 |
| 6  | Step 2: Safety Characteristics | 185 | 1:25 |
| 7  | Step 3: Hazard Identification | 200 | 1:32 |
| 8  | Hazard vs Hazardous Situation | 200 | 1:32 |
| 9  | Normal AND Fault Conditions | 185 | 1:25 |
| 10 | Step 4: Risk Estimation | 210 | 1:37 |
| 11 | Probability Sources | 195 | 1:30 |
| 12 | Severity Scale | 185 | 1:25 |
| 13 | When P Cannot Be Estimated | 185 | 1:25 |
| 14 | What Gets Documented | 190 | 1:28 |
| 15 | Common Mistake | 195 | 1:30 |
| 16 | Closing | 140 | 1:05 |
| **Total** | | **~2,835** | **~21:46** |

---

## Flags

**⚠ Significantly over target — this module runs long.** At ~2,835 words / ~21:46 at 130 wpm, the full script is well over the 10–14 minute target. The module is substantively heavier than Modules 1 and 2 (16 slides vs. 14, and the content is more technical). Trim paths, in priority order:

**Slides flagged individually at >90 seconds:**
- **Slide 7** (~92 sec) — cut the "empty column = flag" closing paragraph. Saves ~30 words.
- **Slide 8** (~92 sec) — cut the closing reminder paragraph; the chain diagram carries it. Saves ~35 words.
- **Slide 10** (~97 sec) — cut the "matrix as communication tool" paragraph. Saves ~50 words.

**Applying those three cuts: −115 words / −53 seconds → ~20:53.** Still over target. Additional options:

- **Slide 11** (Probability sources, ~90 sec) — compress the MAUDE database aside into one sentence. Saves ~20 words.
- **Slide 14** (Documentation, ~88 sec) — cut the final paragraph ("every estimate needs a source" example) and trust the audience to draw the inference. Saves ~40 words.
- **Slide 3** (Four steps, ~78 sec) — the closing "guaranteed gaps" warning is strong but could be trimmed to one sentence. Saves ~20 words.

**Applying all six cuts: −195 words / −90 seconds → ~19:16.** Still above 14 minutes.

**Structural recommendation:** This module likely warrants a 16–18 minute runtime given its technical depth. Alternatively, split the script into two takes — a "core" pass (Slides 1–10) and a "deep dive" pass (Slides 11–16) — and edit them together, which gives Dave natural break points and keeps each recording session under 10 minutes.

**✓ No slides under 20 seconds** — Slide 1 at ~44 seconds is the shortest, appropriate for a module intro.

**📌 Slides 8 and 15 are the intellectual anchors** — the hazard/hazardous situation distinction and the wrong-sequence field story. Do not trim these. They're where founders shift from understanding the theory to understanding what actually goes wrong in practice.

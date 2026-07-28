# Wave 1 Consolidation — Checkpoint

Status: **Wave 1 complete, Wave 2 blocked pending human decisions in §8.**

Seven lanes scoped independently: L1 neurocognition, L2 attention over time, L3 clarity vs. fatigue, L4 mood and affect, L5 abstraction, L6 physiology, L7 discovery. This document resolves what the lanes could not resolve alone and is **binding on Wave 2**.

---

## 1. The convergent finding, and it is a problem

Five lanes independently concluded, without coordination, that **there is probably no primary literature that varies sustained *reading* duration and measures outcomes within a session.**

| Lane | What it expects to find |
|---|---|
| L1 | No within-subject neural data on continuous reading past ~40–60 min. Neuroimaging runs are 5–20 min by design |
| L2 | Reading-attention sessions cluster at 10–25 min. Evidence thins exactly where the question lives (45–120 min) |
| L3 | No parametric variation of reading duration against fatigue or clarity, most likely at all |
| L4 | Duration is a between-study accident, never a manipulated variable. One fixed excerpt, one pre/post measurement |
| L5 | Situation-model literature is built on passages of a few hundred words |

L6 is the exception and expects real numbers — from optometry, ergonomics and occupational health, where near-work duration is a genuine independent variable.

**This is not a reason to stop. It is the project's most important result so far**, and it reframes the deliverable: not "here is the curve" but "here is what happens, here is what the evidence can and cannot establish about when, and here is why the question has never been asked properly." That reframing is a decision for the human — see §8, decision E.

Corollary already established: **the "30 minutes" has a documented precedent.** L2 found that the widely believed "10–15 minute lecture attention span" was traced by Wilson & Korn to no primary source at all. The project should expect its own founding number to have the same provenance, and L2 owns tracing it.

---

## 2. Unified evidence-provenance convention — BINDING

Five lanes proposed tagging schemes. They conflict. This is the single scheme. It replaces all lane-local proposals.

### 2.1 Design tag — mandatory on every extracted finding

What kind of claim the study can support. From L5.

| Tag | Meaning |
|---|---|
| `[W]` | **Within-session.** Time on task, session length, or position in text was measured or manipulated |
| `[M]` | **Condition contrast, single session.** Screen vs. paper, interrupted vs. continuous, easy vs. hard. Causal about *condition*, silent about duration |
| `[T]` | **Training or longitudinal.** Causal about practice, silent about session length |
| `[B]` | **Between-person or correlational.** Print exposure, reading habits, trait measures |

**Licensing rule:** only `[W]` may support a claim about what happens *during* a long reading session. `[B]` may appear only inside sentences that name themselves as between-person correlations. `[M]` feels like `[W]` and is not — this is the most likely route by which a false duration claim enters the project.

**Named trap, flagged by L8:** *spaced vs. massed practice is `[M]`, not `[W]`.* "Two 20-minute sessions beat one 40-minute session" sounds like a finding about how long to read and licenses nothing whatsoever about what minute 35 of a single session is doing. Every lane that touches study scheduling must apply this.

### 2.2 Proximity tag — mandatory on every extracted finding

How close the paradigm is to actually reading. From L2.

| Tag | Paradigm |
|---|---|
| `R1` | Continuous self-paced prose reading. The only tier that speaks about reading directly |
| `R2` | Reading-adjacent verbal comprehension at comparable duration — chiefly lectures. The highest-value non-reading evidence available |
| `R3` | Effortful non-linguistic cognitive tasks — n-back, switching, arithmetic |
| `R4` | Vigilance and detection paradigms — Mackworth, CPT, SART, gradCPT, PVT, driving simulators |

**Licensing rule:** any Wave 3 claim resting on `R3`/`R4` must be phrased as extrapolation with its transfer assumption named explicitly. L7 filed a category-error warning that the vigilance decrement may be the *wrong analogue* for reading altogether — reading is self-paced, intrinsically rewarding, and strategy-rich, violating nearly every fixed parameter of a vigilance task. L2 owns adjudicating this.

### 2.3 Timescale tag — mandatory on every duration claim

The project's single most dangerous failure mode is conflating timescales and thereby manufacturing a threshold. Synthesised from L1's five-timescale analysis, L2's ladder and L7's warning.

| Tag | Scale | Typical phenomena |
|---|---|---|
| `T-MS` | Sub-second | Prediction, N400, lexical access, validation stages |
| `T-SEC` | Tens of seconds | Event integration, temporal receptive windows, attentional-state alternation |
| `T-MIN` | Minutes | Warm-up, ISC stabilisation, vigilance decrement onset |
| `T-TENS` | Tens of minutes | Mind-wandering rate, compensation, ocular fatigue, the project's core interest |
| `T-HR` | Hours | Effort revaluation, quitting, accumulated near-work dose |
| `T-DAY` | Days to years | Consolidation, refractive progression, habit-level effects |

**Licensing rule:** evidence at one scale never supports a claim at another. `T-MS` findings about within-sentence processing are mechanistic bridges, not duration evidence. **No timescale predicts a boundary at 30 minutes** — which disposes of the founding number cleanly.

### 2.4 Medium tag — mandatory where the finding is medium-sensitive

Required for L1, L5, L6, and anywhere a screen-vs-paper difference could be doing the work. Condensed from L6's finer eleven-value scheme, which L6 may retain internally.

`PAPER` · `E-INK` · `SCREEN` (LCD/LED/OLED) · `CRT-LEGACY` (pre-1995, flagged non-transferable forward) · `MIXED` · `UNSPECIFIED-NEAR-WORK` · `NOT-READING`

Plus a transferability judgement: `DIRECT` · `PLAUSIBLE` · `MECHANISM-ONLY` · `NOT-TRANSFERABLE`.

**Licensing rule:** no claim about paper reading may rest solely on `NOT-TRANSFERABLE` or `NOT-READING` sources. `MECHANISM-ONLY` supports mechanism-level inference only.

### 2.5 Control rung — mandatory on outcome and intervention claims

Required for L3, L4, and any claim that reading *caused* an outcome. Condensed from L4's eight-rung ladder.

| Rung | Comparator |
|---|---|
| 0 | None, or waitlist |
| 1 | Passive rest, unmatched |
| 2 | Matched-duration quiet rest |
| 3 | **Same text as audio** — isolates reading from narrative content |
| 4 | Matched non-narrative text of equal length and difficulty — isolates narrativity |
| 5 | Equally absorbing non-reading activity |

L4's stated prior, to be tested: almost nothing reaches rung 3+, and the confound the corpus has *never* controlled is the inseparable bundle of **solitude, stillness and screen-abstinence**. Reading is normally done alone, sitting still, away from screens — and no study has separated those from reading itself.

### 2.6 Verification status

As already defined in the spec: `VERIFIED` · `UNVERIFIED` · `DISPUTED`. A source is `VERIFIED` only if it exists, its DOI or URL resolves, **and** the claim attached to it matches what it says. Unchanged and non-negotiable.

---

## 3. Verification watchlist — check before citing

Claims that will surface early in any Wave 2 search and are contested, unsourced, or outright folklore. Multiple lanes flagged several of these independently. **None may enter Wave 3 as established without passing verification, and each must be reported with its provenance chain.**

### Expected to fail
- **"Six minutes of reading reduces stress by 68%"** — Lewis / Mindlab International, c. 2009, commissioned in connection with a confectionery brand's book award. Flagged by L4, L6 and L7. Will be the first hit on any reading-and-stress search. No locatable peer-reviewed source; even if the number is real, the design as described cannot isolate reading. Includes its companion ranking (reading beats music, walking, a hot drink, video games)
- **"Eight-second attention span / worse than a goldfish"** — no traceable source. Routinely confused with Gloria Mark's genuine screen-attention measurements
- **"10–15 minute lecture attention span"** — traced by Wilson & Korn to no primary source. The direct precedent for this project's own "30 minutes"
- **Pomodoro's 25 minutes** and the **30-minute figure itself** — trace to primary source or establish that none exists. L2 owns this
- **"We remember 10% of what we read"** and the **learning pyramid / cone of learning** generally — fabricated, no primary data, and *directly about reading retention*, so it will be the first hit on any reading-and-memory search. The memory analogue of the 68% stress claim. L8 owns this
- **Popular Ebbinghaus forgetting-curve percentages** applied to prose — the curve is real, the percentages quoted for reading are not derived from prose retention
- **Hypnopaedia / learning during sleep** — must be kept strictly distinct from genuine targeted memory reactivation, which is a real effect

### Contested or failed replication
- **Ego depletion** as the mechanism of mental fatigue — multi-lab registered replication nulls plus publication-bias corrections. **Direct warning to L3**, which would otherwise build its explanatory frame on sand. Live alternatives: opportunity cost (Kurzban), compensatory control (Hockey), expected value of control (Shenhav), motivational fatigue (Müller & Apps)
- **Fiction → theory of mind** — Kidd & Castano 2013 *Science* vs. Panero et al. 2016 replication failure. **Must be located as a pair, never singly.** L5 owns the claim; L4 inherits the methodological lesson about single-session affective outcomes
- **Blue-light-filtering lenses** — clean negative Cochrane verdict. Must be kept distinct from the genuine evening-light/melatonin effect
- **PFC glutamate accumulation** as fatigue mechanism (Blain/Wiehler) — small N, attach published critiques
- **Berns et al. 2013**, novel reading changes connectivity — directly on-topic and therefore tempting; small sample, check replication
- **Satish / Allen indoor CO₂ and cognition** — contested
- **Meares-Irlen syndrome and coloured overlays** — persistent practitioner claim, weak trials
- **"Google effects on memory"** — reported not to replicate
- **The disfluency effect** (harder-to-read fonts aid retention) — repeated replication failures. Critical: **L8's central "desirable difficulty" argument must not rest on this**, or the lane's main claim sits on sand
- **Walker, *Why We Sleep*** — documented factual-error critique. Use Rasch & Born or Diekelmann & Born for sleep-consolidation claims instead
- **The doorway effect** — replication status unchecked
- **Longhand vs. laptop note-taking** — widely cited, replication contested
- **Flashbulb-memory accuracy** — the vividness/accuracy dissociation is the finding, not the accuracy
- **The testing effect's transfer to complex learning** — a live debate rather than a debunking. Report as contested, not settled
- **"The ancients could not read silently"** — popular Saenger reading contradicted by classical-philology pushback (Gavrilov). Locate as a pair

### Real papers, misused downstream
- **Reading and longevity** (Bavishi/Slade/Levy 2016) — genuine observational study, routinely converted into per-day prescriptions. Severe reverse-causation problem
- **Cognitive reserve** generally — same shape
- **20-20-20 rule** (Anshel) — determine whether any empirical basis exists or whether it is a consensus artefact. Same for Japanese one-hour continuous-work guidance, EU 90/270/EEC, HSE break guidance, and the "two or more continuous hours" criterion in computer-vision-syndrome definitions
- **Hansraj "text neck"** cervical-load figure — viral, likely `DISPUTED`
- **Liu Ziming's** screen-reading-as-browsing claim — believed to rest on self-report survey data
- **Stavanger Declaration / E-READ** — a consensus statement, frequently cited *as* evidence
- **Annisette & Lafreniere shallowing hypothesis** — between-person design, cited as if causal

### Trade books — cite as claims, source separately
**Wolf** (*Proust and the Squid* 2007, *Reader, Come Home* 2018), **Carr** (*The Shallows*), **Baron** (*Words Onscreen*, *How We Read Now* — the more careful version), **Hayles** (hyper- vs. close reading; conceptual). These will dominate any search and are essayistic, not evidential.

**Housekeeping:** the spec's example cite key `wolf-2018-proust` wrongly merges *Proust and the Squid* (2007) with *Reader, Come Home* (2018). Use `wolf-2007-proust` and `wolf-2018-reader` as separate keys.

---

## 4. Ownership resolutions — BINDING

Lanes discovered they would double-own or jointly miss several constructs. Resolved:

| Construct | Resolution |
|---|---|
| **Pupillometry** | L2 owns pupil-as-effort. L6 owns pupil-as-sleepiness. Both cite the other |
| **Fixation duration over time** | Genuine collision: L5 reads it as situation-model efficiency, L6 as ocular fatigue. **Every eye-tracking duration curve is jointly an attention curve and a visual-fatigue curve.** L6 owns the physiological confound; L5 and L2 must condition on it explicitly. Without this the mini-papers will contradict each other |
| **Mind-wandering** | L2 owns the rate. L5 owns the *selectivity* — which comprehension processes it damages. Must be joined, or the project reports a decrement with no statement of its cost |
| **Depletion literature** | L3 sources it once, for the whole project. L5 and L2 consume L3's audit rather than re-reviewing |
| **Absorption** | L4 owns it as affective experience. L5 owns it as a predictor of inference performance. If L9 is approved (§8) it takes absorption-as-state and both defer |
| **Attention Restoration Theory** | Direct contradiction: ART treats reading as a *consumer* of directed attention, flatly against "reading is restorative." L3 owns fatigue, L4 owns the restoration claim, and they must resolve it jointly rather than each asserting its side |
| **LC-NE / adaptive gain** | Cross-cutting mechanism, currently ownerless and the most plausible single account unifying L1 network reconfiguration, L2 vigilance, L3 clarity and L6 pupillometry. **L1 owns it as a mechanism note; L2, L3, L6 consume** |
| **Respiration in HRV** | Unreported confound in cognitive-load HRV findings. L6 owns |
| **Genre** | Triple-owned or triple-missed (L1 DMN, L4 transportation, L5 inference). **L5 is primary owner**; L1 and L4 report genre-conditional effects to L5 |
| **Interruption** | Second genuine collision, structurally identical to the ART contradiction: L2 reads interruption as a *cost* (re-engagement, lost place), L8 as a possible *retention benefit* (retrieval opportunity, desirable difficulty). **L2 and L8 must issue one joint statement** or their mini-papers will contradict each other |
| **Evening reading** | L6 owns the physiology — light, melatonin, sleep latency. L8 owns the memory and sleep-architecture consequences. One agreed statement, two halves, neither asserting the other's |
| **Gist vs. detail** | L5 owns macrostructure built *during* reading; L8 owns what survives after, including sleep's preferential consolidation of gist. The boundary is the moment the reader stops |
| **Retrospective duration judgement** | §5 lists time-perception distortion as the most interesting unowned thread. **L8 owns its memory-based account** — segmentation research explains *why* an absorbed hour feels short. Gives L2's caveat a mechanism |

---

## 5. Cross-cutting variables with no lane

Surfaced by multiple lanes, owned by none. Wave 2 must not let these fall through.

- **Text difficulty** — L5 argues it is plausibly the *real* independent variable, with duration a weak proxy. Treated as a required conditioning variable on every finding, not a lane
- **Individual differences** — trait absorption, openness, baseline depression, aphantasia, expertise, age, presbyopia, uncorrected refractive error, ADHD. Flagged by L1, L4, L6 and L7; may dominate main effects. Required conditioning variable
- **Time-perception distortion** — absorbed reading compresses felt duration, bored reading dilates it. L2 calls this the most interesting unowned thread in the project, and it partially dissolves the founding question: the user's felt "30 minutes" may not have been 30 minutes
- **Voluntary stopping** — "when does a reader put the book down, and why" is arguably the truest operationalisation of how long one can read, and nothing measures it
- **Reading aloud** — recited text paces breathing near baroreflex resonance (the rosary/mantra literature). A concrete stress mechanism absent from all popular discussion, which assumes silent reading. Silent-vs-aloud may be a larger moderator than fiction-vs-non-fiction
- **Audiobooks / listening** — the same-content different-modality control that would isolate what is specific to *reading* rather than to sustained narrative comprehension
- **Ambient environment** — indoor CO₂ accumulation, temperature and lighting drift over exactly the interval a duration study attributes to time on task. "The room got foggy, not the reader"
- **Second-language reading** — a natural model of permanent elevated load, with a clean prediction (higher load → earlier fatigue), plus a generalisability caveat better stated early than discovered late
- **Survivorship bias** — two-hour readers are selected for small decrements, so naturalistic estimates are biased upward
- **Rereading** — no suspense, no new information, yet strongly mood-repairing and closer to what deep-reading advocates actually describe. Refutes any account resting on narrative novelty

**Partially claimed after L8's approval.** L8 takes the *memory limb only* of four of the above, and the original owner keeps the rest: **rereading** (L8 as memory manipulation, L4 keeps mood repair), **audiobooks** (L8 takes the retention comparison), **reading aloud** (L8 takes the production effect, L6 keeps the respiratory mechanism), **reading-induced drowsiness** (L8 takes the memory consequence, L6 keeps the physiology).

**Still ownerless, and escalated by L8:**

- **Note-taking, annotation, highlighting** — the commonest real-world during-reading behaviour, owned by nobody. A project on sustained reading that never mentions a pencil has a visible hole
- **Retrieval by other means after reading** — talking, writing or teaching about what was read. The retrieval literature suggests these dominate everything measurable during reading, and no lane would ever think to look
- **Chapter length and text architecture as a designed variable** — serialisation vs. binge-reading, with a real historical corpus available
- **Cognitive offloading**, steelmanned rather than dismissed

---

## 6. Where the long-duration evidence actually lives

L7's highest-value structural finding: sustained reading *is* measured over hours — outside the reading literature entirely. Wave 2 should search these deliberately, since no reading-vocabulary query will reach them.

- Low-vision **reading-endurance** psychophysics
- **Radiologist** accuracy and accommodation across a shift
- **Translation** keystroke logs; **proofreading** studies
- Exam and **standardised-test** performance across a day
- **Lecture** mind-wandering with distributed probes (~50 min) — the best R2 analogue available
- **Myopia epidemiology** reporting continuous reading bouts and reading distance — the most likely place a genuine ~30-minute continuous-reading figure exists, and the closest empirical engagement with the founding number
- **Primary reading epilepsy** — a real reflex epilepsy triggered by prolonged reading, with latency-to-onset as a literal duration measure. An existence proof that sustained reading has duration-dependent neurophysiological consequences, unreachable from any of the six original framings

**Large-N dwell-time telemetry** — e-reader logs, platform reading reports, web dwell time — is admitted under §8 decision D for descriptive duration statistics only.

### 6.1 Reassignment after L10's rejection — BINDING

L10 would have owned this list. It was rejected, so these are assigned to existing lanes as **mandatory** search obligations. Decision E makes this the project's only route to real duration data, so a lane that skips its assignment removes evidence the project cannot recover elsewhere.

| Source literature | Owner | Why it is real reading-duration evidence, not extrapolation |
|---|---|---|
| Low-vision **reading-endurance** psychophysics | **L6** with L2 | Measures sustained reading to failure. Genuinely `R1` |
| **Myopia epidemiology** — continuous reading bouts, reading distance, diopter-hours | **L6** | The field has its own duration × distance dose metric. Most likely place a real ~30-minute continuous-reading figure exists |
| **Radiologist** accuracy and accommodation across a shift | **L6** | Hours-long visual near-work with hard outcomes |
| **Primary reading epilepsy** — latency to onset | **L1** | Literal duration measure. Existence proof that sustained reading has duration-dependent neurophysiological consequences |
| **Lecture** mind-wandering with distributed probes (~50 min) | **L2** | The best `R2` analogue available, and the only long-session probe data |
| **Translation** keystroke logs; **proofreading** studies | **L2** with L5 | Sustained text processing over hours with continuous behavioural traces |
| Exam and **standardised-test** performance across a day | **L2** | Sustained reading-heavy performance, long duration, real outcomes |
| **Cramming and study-block length** vs. exam outcomes; **lecture retention by position**; **binge vs. serialised** long-form narrative consumption | **L8** | Real sustained reading at real durations with hard retention outcomes. Unreachable by reading vocabulary |

**L2 additionally owns the register:** a single inventory of what these literatures yielded, recorded in its source notes, including which came back empty. L2 owns the duration question, so it must be able to state where the evidence ran out — and per §8 decision E, a documented absence is a result, not a failure.

---

## 7. Positive gradient — the counterweight

Every lane was primed to look for decline. L7 and L5 both surfaced the opposite, and it is now a required part of the analysis: later pages may be **cheaper** than earlier ones. Syntactic and stylistic adaptation to a specific author, an accruing situation model, and absorption build-up all predict improving efficiency with time on task.

Combined with fatigue, this predicts an **inverted U in reading efficiency**, not monotonic decline — and the peak's location is set by text difficulty and reader skill rather than by clock time. L2 must fit both components; its seven-shape curve taxonomy (monotonic, negatively accelerated, warm-up/plateau/decline, step, oscillatory, flat, mixture) is adopted as the classification applied to every duration finding in the project.

L5's stronger point deserves separate statement: some higher-order processes may *require* sustained reading to exist at all, since a situation model is cumulative by construction. Macrostructure, thematic abstraction and argument arcs are only available to a reader who has stayed in the text long enough for them to form. L5 flags honestly that this is close to a definitional argument rather than an empirical one.

---

## 8. Decisions taken — BINDING

Resolved by the human at the Wave 1 checkpoint, 2026-07-28.

### A. New lanes — only L8 approved

**L8 — Memory, consolidation and the post-reading window: APPROVED.** Proposed independently by L1 and L7. Every other lane stops its clock when the book closes; L8 owns retention, interference, sleep-dependent consolidation, and the counterintuitive possibility that a long fluent read is a *poor* learning event. It also absorbs sleep and circadian effects, previously ownerless. Needs its own Wave 1 brief before Wave 2 — see §9.

**L9 — Absorption and phenomenology: REJECTED.** Consequence: absorption stays split per §4 — L4 owns it as affective experience, L5 as a predictor of inference performance. Neither may claim it as a state of consciousness in its own right.

**L10 — Long-duration evidence base: REJECTED.** Consequence: the outside literatures in §6 are now ownerless, and §6 becomes *more* important rather than less, because decision E forbids extrapolation. See the reassignment in §6.1.

### B. Scope — lifespan and cognitive reserve: OUT

Confirmed as excluded. It is correlational, carries severe reverse causation, and answers a between-person question rather than this project's within-session one.

### C. Scope — reading that harms: OUT

News, feeds and doomscrolling stay out of scope. L4's argument that it is the sharpest test of whether "reading" is the right unit of analysis is recorded here and belongs in `open-questions.md` as a limitation, not pursued as a lane.

### D. Grey literature: descriptive only, never causal

E-reader telemetry, reading-app statistics and publishing-industry reports are **admitted for describing how long people actually read** — real session lengths, distributions, completion behaviour. They are the only large-scale naturalistic duration data in existence.

They may **never** support a causal claim, and may never be cited for an effect of reading on anything. Every use states its provenance inline. Survivorship bias (§5) applies to all of it: long readers are selected for small decrements.

### E. Deliverable — only what is demonstrated

**No predicted curve. Anywhere.** The mini-papers report what the evidence establishes about mechanism, and where the question turns to *when*, they state plainly that the science has not measured it and that the question was never properly asked.

This is the strictest of the three options and it tightens §2's licensing rules further:

- `R3`/`R4` evidence (non-linguistic tasks, vigilance paradigms) may be used to describe **mechanism only**. It may not be used to estimate any timing, threshold or curve shape for reading — not even labelled as inference.
- L2's seven-shape curve taxonomy stays, but as a **classification applied to findings that exist**, never as a template to be filled in by inference.
- A documented absence is a legitimate and expected result. Wave 3 mini-papers are not required to produce a temporal answer, and an agent that manufactures one has failed the task.
- `research/synthesis/cross-cutting.md` reports what the duration evidence collectively does and does not establish. It does not build a curve.

The project's honest headline may well be *"here is what reading does, and here is why nobody knows when"*. That is an acceptable outcome.

---

## 9. Wave 2 preconditions

- [x] Decisions A–E resolved and recorded (§8)
- [x] `templates/source-note.md` extended with the §2 tag fields
- [x] Outside-literature list reassigned after L10's rejection (§6.1)
- [x] L8 Wave 1 brief written — `l8-memory-consolidation.md`
- [ ] Verification watchlist (§3) issued to every Wave 2 agent as a standing instruction — *done at Wave 2 launch*
- [ ] Ownership resolutions (§4) issued to affected lanes — *done at Wave 2 launch*

**Wave 2 is unblocked.** Eight lanes scoped: L1–L8. L7 has completed its purpose and does not run again — its discovery output is distributed across §3–§6 and into L8.

### What Wave 2 inherits, in one paragraph

Search eight lanes for real sources; tag every finding with design, proximity and timescale; verify every key citation three ways; check §3 before citing anything that sounds quotable; and where the evidence does not answer *when*, record the absence rather than filling it. The project's spine is a duration question that the literature may simply never have asked, and decision E makes reporting that a success condition rather than a failure.

---
title: "Exercise: Build and Test a CDSS Yourself"
summary: "Self-paced Python exercise for the lecture on clinical decision support & AI: implement a rule with tests, train a model, choose a threshold, discover leakage and test the system in a second hospital – right in the browser or locally in Jupyter."
duration_minutes: 90
level: "Exercise · Python"
audiences: [med, cs, clin, tech]
order: 8
builds_on: [cdss-ai]
course: his
lecture: 6
kind: exercise
author: "Markus Wolfien"
objectives:
  - "Implement a qSOFA-like rule as a function and check it with reference, boundary and regression tests"
  - "Train a logistic regression and assess it with the AUC"
  - "Choose and justify a threshold under a realistic alert limit"
  - "Recognise a leakage variable"
  - "Validate a model externally and distinguish discrimination from calibration"
  - "Explain how missing values can reflect documentation behaviour"
  - "Describe the CDSS chain and the intended purpose for your own system"
readings: [collins2024, finlayson2021, agniel2018]
related_topics: [cdss, data-quality]
source: "Exercise for lecture 6 “Clinical Decision Support & AI – from Rules to Learning Systems”, Health Information Systems (winter term 2026/27), Markus Wolfien, IMB & ZMI"
---

> **What this is about:** in the module [[cdss-ai]] you met the CDSS chain: **DATA → TRIGGER → LOGIC → OUTPUT → ACTION → FEEDBACK**. Now you build its middle part yourself – a **rule**, a **model**, a **threshold** – and check whether the whole thing still works in a second hospital.

**Note:** the notebook is in English; only the column names of the data set are German – part 1 of the notebook explains them in a glossary (e.g. `verschlechterung_6h` = deterioration within 6 h).

## How to start

<div class="launch">
<a class="primary" href="../../../lab/lab/index.html?path=cdss-ai-exercise/Exercise_VL6_CDSS_Tasks.ipynb">▶ Open the notebook in your browser</a>
<a href="../notebook.zip" download>⬇ Download notebook and data (ZIP)</a>
</div>

**In the browser (recommended):** the notebook runs entirely in your browser (JupyterLite with Pyodide) – no installation, no account, no server; the data never leave your device.

- On first start, the browser loads Python and the libraries; depending on your connection this takes **about a minute**. The first code cell also takes a little longer.
- Use a **normal browser window** (Chrome, Edge, Firefox, Safari) – in private mode, especially in Firefox, the notebook cannot find the CSV files.
- Your changes are saved **only in this browser**. Save your notebook now and then via *File → Download*.

**Locally:** unzip the file and open `Exercise_VL6_CDSS_Tasks.ipynb` in Jupyter (e.g. JupyterLab or VS Code). You need Python ≥ 3.10 with `numpy`, `pandas`, `scikit-learn` and `matplotlib` (plus `scipy` for the bonus in part 6). The CSV files must be in the same folder as the notebook.

> ⚠️ The data set is **fully synthetic** (hospital A: 2,000, hospital B: 1,500 patients). The outcome `verschlechterung_6h` (deterioration within 6 h) is defined for teaching – **not a sepsis diagnosis**. What you build is a **teaching prototype** with no medical intended purpose.

## Outline

| Part | Topic | Link to the lecture | Time |
|---|---|---|---:|
| 0 | Setup | | 5 min |
| 1 | Getting to know the data | DATA | 10 min |
| 2 | A rule as a function – with tests | “A rule can be wrong too” | 15 min |
| 3 | Training a model | rule vs. learned function | 10 min |
| 4 | Choosing the threshold | “The threshold changes the system” | 15 min |
| 5 | A suspiciously good variable | sources of error | 8 min |
| 6 | External validation: hospital B | discrimination vs. calibration, monitoring | 15 min |
| 7 | What does a missing value mean? | sources of error | 7 min |
| 8 | From model to CDSS | synthesis, regulation | 5 min |
| | **Total** | | **90 min** |

You work on the programming tasks (marked `TODO`) in the notebook; one to three lines are usually enough. As long as a task is open, the cell tells you what is missing. You will find the **questions** below in the notebook too – note your answers there or here; here they stay saved in your browser and can be downloaded at the end, e.g. for the discussion.

## Questions for each part

```reflect
question: "**Part 1b:** go through the columns. Which information would **actually be available** at the time of prediction – and which are you unsure about?"
intro: "Solution note:"
answers:
  - "Vital signs, lab values, age and mentation are available at the time of prediction."
  - "`antibiotikum_gegeben` is suspicious: an antibiotic is often given only *after* a deterioration has been recognised. In the data set it is documented in the 6-h window **after** the time of prediction."
  - "`laktat` is available but not always measured – that will matter too (part 7)."
```

```reflect
question: "**Part 2c:** a colleague suggests changing the respiratory rate threshold to `> 22`. Which test fails – and what do you learn from it?"
intro: "Solution note:"
answers:
  - "The boundary test `atemfrequenz=22, rr_systolisch=100` fails. That is exactly what regression tests are for: a seemingly small change alters the behaviour at the threshold – and without a test nobody would notice."
  - "Whether `> 22` or `>= 22` is right is decided not by the code but by the source of knowledge (guideline, score definition). Hence: version the rule **and** its source."
```

```reflect
question: "**Part 2d:** the rule's specificity is high, its sensitivity low. Does that fit the statement that qSOFA is not recommended as a single screening tool?"
intro: "Solution note:"
answers:
  - "Yes. The rule rarely fires (specificity 0.96, few false alarms) but misses most deteriorations (sensitivity 0.22)."
  - "qSOFA was developed to predict poor outcomes in suspected infection, not as a screening tool – a score can only be interpreted sensibly for the outcome it was built for."
```

```reflect
question: "**Part 3:** the AUC tells you how well the model *ranks* patients with and without the event. Can you trigger an alert with an AUC alone? What is still missing?"
intro: "Solution note:"
answers:
  - "No. For an alert we need a **decision threshold** – only the threshold turns a probability into a yes/no decision."
  - "The AUC (here 0.80) is averaged over all possible thresholds and says nothing about which threshold makes sense in the workflow."
```

```reflect
question: "**Part 4b:** the ward says: “We no longer take more than 15 alerts per 100 patients seriously.” Which threshold do you choose? What are the sensitivity and PPV then? And who should actually make this decision?"
intro: "Solution note:"
answers:
  - "With the limit of 15 alerts/100 you end up at a threshold of about **0.4**: 12 alerts per 100 patients, sensitivity 0.34, PPV 0.49 (at 0.3 it would already be almost 19 alerts/100)."
  - "Sensitivity drops considerably – some deteriorations are missed."
  - "This is not a purely mathematical decision: it weighs alert burden against missed cases and therefore belongs to clinical leadership, nursing, quality management and informatics together."
```

```reflect
question: "**Part 5b:** with `antibiotikum_gegeben` (antibiotic given) the model becomes much “better”. Would you roll it out like this? **When was this information available?**"
intro: "Solution note:"
answers:
  - "No. `antibiotikum_gegeben` is documented in the 6-h window *after* the time of prediction – often precisely *because* the deterioration was recognised. The model uses information from the future: **data leakage** (AUC 0.94 instead of 0.80)."
  - "In real operation this information is missing at the time of prediction, so the measured performance is unrealistic."
  - "Check question for every variable: *at what point in time is it available in the system?*"
```

```reflect
question: "**Part 6:** the AUC is almost the same in hospital B. What does it mean for the physician in hospital B when the system shows “risk 40 %”?"
intro: "Solution note:"
answers:
  - "The calibration curve for hospital B lies clearly below the diagonal: the model systematically **overestimates** the risks (19.7 % predicted vs 8.6 % observed on average) because it learned the higher event rate of hospital A."
  - "In hospital B, “40 %” actually means a clearly lower risk. The ranking of patients is still right (AUC stable at 0.80), the number itself is not – **discrimination ≠ calibration**."
  - "In addition, the PPV falls (0.49 → 0.28) because the prevalence is lower."
```

```reflect
question: "**Part 7b:** what sign does the coefficient of `laktat_fehlt` (lactate missing) have – and what has the model actually learned from it? Would this knowledge transfer to hospital A?"
intro: "Solution note:"
answers:
  - "The coefficient is negative (about −0.5): in hospital B, “lactate missing” means “probably less ill”, because lactate is only measured there on suspicion. So the model learns the **behaviour of the hospital**, not physiology."
  - "In hospital A lactate is almost always measured – there the missing value carries hardly any information, and the learned pattern would not transfer."
  - "Real EHR studies show exactly this: *whether* and *when* a lab test is ordered can be more predictive than its result [@agniel2018]."
```

```reflect
question: "**Part 8:** fill in the CDSS chain for your system, in keywords: **DATA** (which data, how current?), **TRIGGER** (when does it run?), **LOGIC** (rule, model or both? which threshold?), **OUTPUT** (info, warning, hard stop? to whom?), **ACTION** (what exactly should the person do?), **FEEDBACK** (which metrics do you monitor after go-live?)."
rows: 7
intro: "Sample solution:"
answers:
  - "**DATA:** vital signs from the PDMS or the chart, lab values from the LIS; only values available at that moment (no antibiotic!)"
  - "**TRIGGER:** event-driven on a new vital sign or lab result; additionally when the patient's record is opened (`patient-view`)"
  - "**LOGIC:** hybrid: a hard rule for clear-cut constellations + a model with a locally set threshold; recalibrated locally"
  - "**OUTPUT:** a warning (no hard stop) to the responsible team, with a reason (which values are abnormal)"
  - "**ACTION:** clinical re-evaluation within a defined time, documentation of the assessment"
  - "**FEEDBACK:** alerts/day, override rate, sensitivity/PPV over time, calibration, data drift, outcomes"
```

```reflect
question: "**Final question:** your notebook is a teaching prototype. What would have to change for it to become a medical device – and what role does the **intended purpose** play?"
intro: "Solution note:"
answers:
  - "What matters is the **intended purpose**. In this exercise the notebook serves teaching and research only and has no medical intended purpose."
  - "As soon as software is intended by its manufacturer to provide information for diagnostic or therapeutic decisions, its regulatory status has to be clarified – **before** it is used clinically."
  - "Then the MDR applies (typically rule 11, at least class IIa) – with quality management, clinical evaluation, risk management and post-market surveillance or, for in-house manufacture, the requirements of Art. 5(5) MDR."
  - "For AI-based medical devices, the obligations of the AI Act are added."
```

## Sample solution

<details class="solution-release">
<summary>Show the sample solution for the notebook</summary>
<p class="callout">Work on the tasks <strong>yourself first</strong> – even if you do not finish. Comparing with your own solution is where you learn most.</p>
<p>The solution notebook contains the complete code for all <code>TODO</code> tasks (including the bonus) and the solution notes for the questions. In the browser it opens in its own folder <code>cdss-ai-exercise-solution</code>, separate from your task notebook – your own work stays unchanged.</p>
<div class="launch">
<a class="primary" href="../../../lab/lab/index.html?path=cdss-ai-exercise-solution/Exercise_VL6_CDSS_Solution.ipynb">▶ Open the solution in your browser</a>
<a href="../solution.zip" download>⬇ Download solution and data (ZIP)</a>
</div>
</details>

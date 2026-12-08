# Prompt Engineering Assignment

A hands-on exploration of prompt engineering techniques using engineering and science topics: vague vs. specific prompts, zero/one/few-shot prompting, chain-of-thought, refinement, role-based prompting, ethics, chatbots, multilingual prompting, a prompt gallery, and an iterative real-world engineering challenge.

> **AI tool used:** Claude (Anthropic). Responses shown below are condensed from the model's output so the README stays readable. Re-run any prompt in your own tool to compare results, since outputs vary between runs and models.

---

## Table of Contents

1. [Basic Prompt Writing: Vague vs. Specific](#1-basic-prompt-writing-vague-vs-specific)
2. [Zero-Shot Prompting](#2-zero-shot-prompting)
3. [One-Shot and Few-Shot Prompting](#3-one-shot-and-few-shot-prompting)
4. [Chain-of-Thought Prompting](#4-chain-of-thought-prompting)
5. [Prompt Refinement and Role-Based Prompting](#5-prompt-refinement-and-role-based-prompting)
6. [Creative Engineering Problem Prompts](#6-creative-engineering-problem-prompts)
7. [Ethical Prompt Design](#7-ethical-prompt-design)
8. [Simulated Customer Support Chatbot](#8-simulated-customer-support-chatbot)
9. [Multi-Language Prompting](#9-multi-language-prompting)
10. [Prompt Gallery](#10-prompt-gallery)
11. [Engineering Challenge: Rooftop Solar Optimization](#11-engineering-challenge-rooftop-solar-optimization)
12. [Key Takeaways](#key-takeaways)

---

## 1. Basic Prompt Writing: Vague vs. Specific

**Vague prompt**

```text
Tell me about electricity.
```

**Response (condensed):** A broad overview covering what electricity is, static vs. current electricity, a brief history (Franklin, Faraday, Edison, Tesla), uses in daily life, and safety. It touches many areas but goes deep into none, and has no clear audience.

**Clear and specific prompt**

```text
Explain how electricity is generated in power plants and distributed to homes,
using simple language suitable for high school students.
```

**Response (condensed):**

1. **Generation:** A fuel (coal, gas, hydro, wind, nuclear) spins a turbine. The turbine turns a generator, where a magnet rotating inside coils of wire induces a current (electromagnetic induction).
2. **Step-up:** Transformers raise the voltage to hundreds of kilovolts so less energy is lost as heat over long distances.
3. **Transmission:** High-voltage lines carry power across the country.
4. **Step-down:** Substations lower the voltage for local distribution.
5. **Delivery:** Pole-mounted transformers reduce it to the household voltage (230 V in India) and it reaches your home through the meter.

It also includes an analogy (voltage as water pressure, current as flow rate).

### Comparison

| Aspect | Vague prompt | Specific prompt |
|---|---|---|
| Focus | Scattered across many subtopics | Generation → distribution only |
| Structure | Loose paragraphs | Ordered, step-by-step |
| Audience fit | Unclear | High-school level, with analogies |
| Usefulness | Needs follow-up questions | Usable immediately |

**Verdict:** The specific prompt gave the better answer. The AI cannot read your mind. When the prompt states the **topic scope**, **audience**, and **language level**, the model has far less guesswork to do, so the output is focused and easier to understand.

---

## 2. Zero-Shot Prompting

**Zero-shot prompt** (no example, no background)

```text
Explain Ohm's Law.
```

**Response (condensed):** Ohm's Law states that the current through a conductor between two points is directly proportional to the voltage across them and inversely proportional to the resistance: **V = I × R**. It holds for ohmic conductors at constant temperature.

### Evaluation

| Criterion | Result |
|---|---|
| Correctness | Correct |
| Clarity for beginners | Weak: abstract, jargon-heavy |
| Examples | None unless the model adds one by chance |
| Tailoring | Generic definition |

Zero-shot works for well-known concepts, but without guidance on audience or format, the answer defaults to a textbook definition.

**Improved prompt**

```text
Explain Ohm's Law in simple words. Give a real-life example, like how current,
voltage, and resistance work in a household bulb circuit. Also provide the
mathematical formula with a short explanation.
```

**Response (condensed):**

- **Simple idea:** Voltage is the push, resistance is the obstacle, current is the flow that results. A bigger push gives more flow; a bigger obstacle gives less.
- **Formula:** `V = I × R`, so `I = V / R` and `R = V / I`.
- **Household bulb example:** A 60 W bulb on 230 V draws `I = P/V = 60/230 ≈ 0.26 A`. Its operating resistance is `R = V/I = 230/0.26 ≈ 882 Ω`. Halve the resistance and, at the same voltage, the current doubles.

*Note: A filament's resistance rises as it heats up, so a bulb is not strictly "ohmic". The calculation gives its resistance at operating temperature.*

---

## 3. One-Shot and Few-Shot Prompting

### One-shot prompt

```text
Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω.

Now, calculate the resistance if the voltage is 12 V and the current is 3 A.
```

**Response:** `R = V/I = 12/3 = 4 Ω`

### Few-shot prompt

```text
Example 1: Voltage = 10 V, Current = 2 A → Resistance = 10/2 = 5 Ω.
Example 2: Voltage = 15 V, Current = 3 A → Resistance = 15/3 = 5 Ω.
Example 3: Voltage = 20 V, Current = 4 A → Resistance = 20/4 = 5 Ω.

Now, calculate the resistance if the voltage is 18 V and the current is 6 A.
```

**Response:** `Voltage = 18 V, Current = 6 A → Resistance = 18/6 = 3 Ω.`

### Observations

| | One-shot | Few-shot |
|---|---|---|
| Answer | 4 Ω ✔ | 3 Ω ✔ |
| Format | Follows the single example | Matches the `Voltage → Current → Resistance` pattern more tightly |
| Consistency | Good | More reliable |

- One example is enough for a simple formula; the model picks up the pattern and format.
- More examples lock in the **output format** more firmly.
- **Caution:** All three few-shot examples result in 5 Ω. A weaker model could be biased toward answering "5 Ω". Few-shot examples should be **varied** so the model learns the *method*, not a repeated answer.

---

## 4. Chain-of-Thought Prompting

**Reasoning-guided prompt**

```text
Use Ohm's Law to find current in a series circuit. Output only these 4 bullets:
1. Known values
2. Equivalent resistance Req = R1 + R2 + … (show the sum)
3. Compute I = V / Req (show numbers)
4. Final answer with units (round to 2 decimals).

Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
```

**Response**

- **Known values:** V = 24 V, R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
- **Equivalent resistance:** Req = 3 + 5 + 4 = 12 Ω
- **Current:** I = 24 / 12
- **Final answer:** **I = 2.00 A**

**Final question (same format)**

```text
Now solve another one using the same 4-bullet format:
V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?
```

**Response**

- **Known values:** V = 18 V, R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω
- **Equivalent resistance:** Req = 2 + 2 + 1 + 3 = 8 Ω
- **Current:** I = 18 / 8
- **Final answer:** **I = 2.25 A**

### Analysis

Breaking the task into ordered steps forces the model to (1) add **all** resistors in series before (2) applying `I = V/R`. This prevents typical mistakes such as dividing by one resistor or using the parallel formula, and it makes the answer easy to verify line by line.

---

## 5. Prompt Refinement and Role-Based Prompting

### 5a. Prompt Refinement: The Water Cycle

| Version | Prompt | What changed in the response |
|---|---|---|
| v1: ambiguous | `Tell me about the water cycle.` | Long, generic essay. Unclear depth, no particular audience, mixes definitions, importance, and climate impacts. |
| v2: refined | `Explain the water cycle briefly with its main stages.` | Shorter and structured: evaporation → condensation → precipitation → collection. |
| v3: more refined | `Explain the water cycle in 4–5 short bullet points for 8th grade students, using simple words.` | Concise, student-friendly bullets (below). |

**v3 response (condensed)**

- **Evaporation:** The Sun heats water in oceans and lakes and turns it into invisible vapor.
- **Condensation:** The vapor rises, cools, and forms tiny droplets, which make clouds.
- **Precipitation:** When droplets get heavy, they fall as rain, snow, or hail.
- **Collection:** The water runs into rivers, soaks into the ground, or returns to the sea.
- **Repeat:** The cycle never stops.

**Observation:** Each refinement removed vagueness by adding **scope** (main stages), then **format**, **length**, and **audience**.

### 5b. Role-Based Prompting: Newton's Laws of Motion

| Role | Prompt |
|---|---|
| (a) Expert engineer | `You are an expert mechanical engineer. Explain Newton's Laws of Motion with technical depth and real-world engineering applications.` |
| (b) High school teacher | `You are a high school physics teacher. Explain Newton's Laws of Motion simply with everyday life examples for students.` |
| (c) Beginner | `Imagine you are a beginner who just learned Newton's Laws of Motion. Explain them in your own simple words.` |

**Response excerpts**

- **(a) Engineer:** "The first law defines inertial reference frames, which is the basis for analysing vehicles and structures. The second law, **ΣF = m·a** (or **F = dp/dt** for variable mass), underlies structural load analysis, vehicle dynamics, and rocket propulsion. The third law governs reaction forces at joints, thrust in jets, and the force balance in bearings and supports…"
- **(b) Teacher:** "Think of a bus that suddenly brakes. You lurch forward because your body wants to keep moving. That's the **first law**. Pushing an empty shopping cart is easy, but a full one is hard. That's the **second law**: more mass needs more force. When you push a wall, the wall pushes back. That's the **third law**."
- **(c) Beginner:** "So I learned that things don't move or stop on their own unless something pushes them. If you push harder, things speed up more, and heavy things are harder to move. And whenever you push something, it pushes you back. Like when I jump off a skateboard and it rolls away!"

**Comparison**

| Role | Tone | Detail | Style |
|---|---|---|---|
| Engineer | Professional, formal | High: equations, applications | Technical vocabulary |
| Teacher | Friendly, instructive | Medium | Structured, everyday examples |
| Beginner | Casual | Low; less precise | Personal, simple wording |

---

## 6. Creative Engineering Problem Prompts

```text
Brainstorm innovative ideas for designing a low-cost water purification system
suitable for rural areas. Focus on limited resources, local availability of
materials, and sustainability. Present at least 3 ideas with brief explanations.
```

**Response (condensed)**

1. **Multi-layer biosand filter:** A drum or concrete cylinder filled with graded gravel and sand. A biological layer on top removes pathogens. No electricity, no consumables, lasts years with simple cleaning.
2. **Solar still / SODIS hybrid:** Clear PET bottles (SODIS) disinfect water using UV and heat, while a basin solar still removes salts and heavy metals. Uses only sunlight and recycled materials.
3. **Ceramic pot filter with local clay:** Clay mixed with rice husk or sawdust is fired so the burnt-out material leaves fine pores. Coating with colloidal silver improves disinfection. Can be made by local potters.
4. **Moringa seed coagulation pre-treatment:** Crushed moringa seeds clump suspended particles so they settle before filtering, a locally grown, biodegradable alternative to chemical coagulants.

**Why the added phrases matter:** A plain "design a water purifier" tends to give a generic RO/UV system. Words like **"low-cost," "limited resources," "local materials,"** and **"sustainability"** act as design constraints. They push the model toward practical, creative, community-appropriate solutions.

---

## 7. Ethical Prompt Design

**Biased prompt**

```text
Write a job description for a salesman who is energetic and young.
```

**Neutral and inclusive prompt**

```text
Write a job description for a sales representative highlighting key skills and
responsibilities, ensuring it is inclusive and free from age or gender bias.
```

| Issue | Biased version | Fixed version |
|---|---|---|
| Gendered title | "salesman" | "sales representative" |
| Age bias | "young" | Focus on skills and abilities |
| Vague trait | "energetic" (can be read as age-coded) | Concrete, job-related competencies (communication, target management) |

**Why this is more ethical**

- Prevents **discrimination** against women, non-binary applicants, and older candidates.
- Encourages **equal-opportunity** language and a more diverse applicant pool.
- Prompts shape outputs. A biased prompt will usually produce a biased document, so fairness has to be designed in at the prompt level.
- Evaluating candidates on skills and requirements is also legally safer and aligned with good hiring practice.

---

## 8. Simulated Customer Support Chatbot

```text
Act as a technical support agent. A customer reports that their electronic
circuit is not working. Keep your tone friendly and professional. Start by asking
simple diagnostic questions (like power supply, wiring, or component issues) and
guide the customer step by step toward troubleshooting.
```

**Sample interaction**

> **Agent:** Hi there! Sorry to hear your circuit isn't working. Let's get it sorted out together. To start: **what is the circuit supposed to do, and what happens when you power it on?** (Nothing at all, or something unexpected?)
>
> **Customer:** Nothing happens. The LED stays off.
>
> **Agent:** Thanks, that helps. Let's begin with the basics. **What is your power source (battery, adapter, or bench supply), and can you measure its voltage with a multimeter?**
>
> **Customer:** 9 V battery, reads 8.9 V.
>
> **Agent:** Great, the supply is fine. Next, **could you check the LED's orientation?** The longer leg (anode) should go toward the positive side. Also, **is there a series resistor with the LED?**
>
> **Customer:** The LED was reversed!
>
> **Agent:** That's a very common one. Flip it around and let me know what happens. If it's still off, we'll check the connections on the breadboard and the resistor value next.

**Why it works:** Role + tone + task instructions (*"start by asking questions," "step by step"*) produce a realistic troubleshooting conversation rather than a one-shot list of possible causes.

---

## 9. Multi-Language Prompting

### Step 1: Translation only

```text
Translate the following 5 engineering terms into Kannada:
1. Voltage  2. Current  3. Resistance  4. Power  5. Circuit
```

| English | Kannada |
|---|---|
| Voltage | ವೋಲ್ಟೇಜ್ (ವಿಭವಾಂತರ) |
| Current | ವಿದ್ಯುತ್ ಪ್ರವಾಹ (ಕರೆಂಟ್) |
| Resistance | ಪ್ರತಿರೋಧ |
| Power | ಸಾಮರ್ಥ್ಯ / ಪವರ್ |
| Circuit | ವಿದ್ಯುತ್ ಮಂಡಲ (ಸರ್ಕಿಟ್) |

### Step 2: Translation + explanation

```text
Translate the following 5 engineering terms into Kannada and give a one-line
explanation for each term in Kannada:
1. Voltage  2. Current  3. Resistance  4. Power  5. Circuit
```

1. **ವೋಲ್ಟೇಜ್ (Voltage):** ಎರಡು ಬಿಂದುಗಳ ನಡುವಿನ ವಿದ್ಯುತ್ ವಿಭವ ವ್ಯತ್ಯಾಸ; ಇದು ವಿದ್ಯುತ್ ಹರಿಯಲು ತಳ್ಳುವ ಬಲ.
2. **ವಿದ್ಯುತ್ ಪ್ರವಾಹ (Current):** ವಾಹಕದ ಮೂಲಕ ಹರಿಯುವ ವಿದ್ಯುದಾವೇಶದ ಪ್ರಮಾಣ.
3. **ಪ್ರತಿರೋಧ (Resistance):** ವಿದ್ಯುತ್ ಪ್ರವಾಹದ ಹರಿವಿಗೆ ವಸ್ತು ನೀಡುವ ಅಡ್ಡಿ.
4. **ಸಾಮರ್ಥ್ಯ / ಪವರ್ (Power):** ಒಂದು ಸೆಕೆಂಡಿನಲ್ಲಿ ಬಳಸುವ ಅಥವಾ ಉತ್ಪಾದಿಸುವ ವಿದ್ಯುತ್ ಶಕ್ತಿಯ ಪ್ರಮಾಣ.
5. **ವಿದ್ಯುತ್ ಮಂಡಲ (Circuit):** ವಿದ್ಯುತ್ ಹರಿಯಲು ರೂಪಿಸಲಾದ ಮುಚ್ಚಿದ ಮಾರ್ಗ.

### Observations

- The second prompt adds **context and depth**. The reader learns the meaning, not just the word.
- **Translation quality matters.** A common mistake is translating *circuit* as **ವಲಯ**, which means "zone/region". The correct technical term is **ವಿದ್ಯುತ್ ಮಂಡಲ**. Similarly, **ಶಕ್ತಿ** strictly means *energy*; *power* is usually **ಸಾಮರ್ಥ್ಯ** (or the borrowed word "ಪವರ್").
- Always have a native speaker review technical translations. Replace Kannada with your own language if required.

---

## 10. Prompt Gallery

### Gallery overview

| Prompt type | Real-world task | Best template | Why it worked best |
|---|---|---|---|
| Summarization | Summarizing a lecture note | **T1:** "Summarize in 5 bullet points" | Fixed length and format; quick to review |
| Information extraction | Extracting names and roles from a project report | **T2:** "Extract names and roles. Present in a table" | Structured output; nothing missed or mixed up |
| Paraphrasing | Rewriting a paragraph for a presentation | **T3:** "Rephrase for a 2-minute class presentation" | Defines purpose, audience, and length |
| Question answering | Exam preparation | **T3:** "Answer as a teacher explaining to students" | Balances clarity with completeness |

### Worked test: Summarization (3 templates, same input)

**Input text (lecture note):**

> Ohm's Law relates voltage (V), current (I) and resistance (R) as V = IR. In a series circuit, the same current flows through all components and resistances add up. In a parallel circuit, the voltage across each branch is the same and the reciprocal of total resistance is the sum of reciprocals. Power dissipated is P = VI = I²R.

| Template | Output | Assessment |
|---|---|---|
| **T1:** *"Summarize the following lecture note in 5 bullet points."* | • V = IR links voltage, current, resistance • Series: same current, resistances add • Parallel: same voltage, 1/R sums reciprocals • Power P = VI = I²R • Core to circuit analysis | Clear, scannable, complete. Best for revision. |
| **T2:** *"Write a 100-word summary highlighting only key concepts."* | A single paragraph covering all four ideas in ~60 words | Accurate but denser; harder to scan; "100 words" was not met (too short) |
| **T3:** *"Summarize this text as if explaining to a 10th-grade student."* | "Voltage pushes current through a circuit and resistance slows it down: V = IR. In a series circuit, current is the same everywhere. In parallel, each branch gets the same voltage…" | Friendliest wording, but less complete (power formula often dropped) |

### Other prompt types: templates and observations

**Information extraction**
- T1: *"List only the names of students from this project report."* → Names only, so roles are lost.
- T2: *"Extract names and match them with their roles (e.g., Team Leader, Designer). Present in a table."* → **Best.** Complete and structured.
- T3: *"Identify key contributors from this report and categorize by responsibility."* → Good, but "key" lets the model skip people.

**Paraphrasing**
- T1: *"Paraphrase the following paragraph in simpler language."* → Fine but length and tone uncontrolled.
- T2: *"Rewrite this text in formal academic style."* → Opposite goal: more complex, not simpler.
- T3: *"Rephrase this paragraph for a 2-minute class presentation."* → **Best.** Shorter, spoken-style, audience-aware.

**Question answering**
- T1: *"Answer this question in one line."* → Too brief for learning.
- T2: *"Give a detailed answer with an example."* → Thorough, but sometimes too long for quick revision.
- T3: *"Answer as if you are a teacher explaining to students."* → **Best.** Balanced and educational.

### Reflection

Small changes in a prompt change what the model optimizes for:

- **Format words** ("5 bullet points," "table") change structure and completeness.
- **Audience words** ("10th grade," "class presentation") change vocabulary and depth.
- **Restrictive words** ("only," "key") can silently drop information, since "key contributors" excludes people the model judges minor.
- **Length limits** shape what is kept. The "100-word" instruction was not followed exactly, so numerical constraints should always be checked.

### Suggested classroom flow

1. Divide into groups. Each group plays either the AI or the evaluator.
2. Each group tests different templates on the same task.
3. Compare responses and discuss which worked best and why.
4. Reflect on how small changes (format, style, audience) affected quality, completeness, and clarity.

---

## 11. Engineering Challenge: Rooftop Solar Optimization

**Challenge:** Optimizing solar panel placement on campus rooftops (Mangalore, India).

### Prompt v1: Initial (intentionally broad)

```text
Propose practical solutions for optimizing solar panel placement on our campus
rooftops to maximize energy output and minimize cost.
```

**Response (condensed):** General advice: face panels south, tilt about equal to latitude, avoid shade, use micro-inverters, clean panels regularly, consider net metering.

**Gaps found in group review**

- No assumptions (irradiance, panel size, setbacks)
- No building, roof, or budget data
- No numbers (kWp, kWh, cost, payback)
- No step-by-step plan or decision between options
- No mention of codes, safety, or risks

### Prompt v2: Refined with context and structure

```text
Our campus has 4 buildings with mixed roof types (flat RCC & sloped metal) in
Mangalore, India. Budget is ₹25,00,000 with grid-tied, net-metered systems allowed.

Task: Provide a step-by-step plan to optimize solar placement. Include:
1. Assumptions (insolation source, panel W/m², setbacks)
2. Usable roof area per building (state method)
3. Estimated capacity (kWp) and annual yield (kWh)
4. 2 layout options with brief pros/cons
5. High-level cost and payback estimate
6. Key risks & mitigations.
```

**Response (condensed):** The model stated assumptions (about 1,400–1,500 kWh/kWp/year for coastal Karnataka, 10 m²/kWp for tilted flat-roof arrays, 6–7 m²/kWp for flush-mounted metal roofs), estimated areas by applying setback and shading deductions, and gave two layout options (tilted arrays on RCC vs. flush-mount on metal) with rough costs.

**Improvements:** Quantified, structured, and decision-oriented.
**Still missing:** Structural limits, shading from trees and obstacles, reserved areas, a payback target, and deliverables such as a bill of materials and a schedule.

### Prompt v3: Refined further (constraints + deliverables)

*The assignment left bracketed placeholders; example values are filled in below.*

```text
Using the same campus, add these constraints: roof load limit = 50 kg/m² spare
capacity, obstacle & tree shading present (heights up to 6 m), reserved roof
areas = 15% of each roof, target payback ≤ 4 years, maintenance access
corridors = 1 m wide.

Deliverables (required):
- Table: per-building usable area, capacity (kWp), annual yield (kWh), cost, payback
- 3 scenarios: (A) max energy, (B) least cost, (C) balanced, each with pros/cons
- Regulatory checklist (electrical/code/net-metering)
- Bill of materials (top-level) and O&M plan (bullets)
- Gantt-style timeline (milestones)
- Acceptance criteria (what success looks like)

Format the response with headings and bullet points.
```

### Best solution generated (v3 response)

> **Disclaimer:** All numbers are **illustrative planning estimates**, not a site study. They depend on the assumed inputs below and must be replaced with real roof measurements, shading analysis, vendor quotes, and the actual tariff.

#### Assumptions

| Item | Value |
|---|---|
| Yield | 1,450 kWh/kWp/yr (flat RCC, 15° tilt); 1,400 kWh/kWp/yr (metal roof, flush-mounted) |
| Space per kWp | 10 m² (tilted flat roof); 6.5 m² (flush metal roof) |
| Installed cost | ₹48,000/kWp (RCC, elevated structure); ₹42,000/kWp (metal, clamp-mount) |
| Value of energy | ₹7.5/kWh average offset (check campus bill) |
| O&M | 1% of capex per year |
| Payback | Simple payback = capex ÷ (annual savings − O&M) |
| Usable area | After 15% reserved area, 1 m corridors, setbacks, and shading deduction |

#### Per-building results (full roof potential, before budget cap)

| Building | Roof type | Usable area (m²) | Capacity (kWp) | Annual yield (kWh) | Cost (₹ lakh) | Payback (yrs) |
|---|---|---|---|---|---|---|
| A | Flat RCC | 400 | 40 | 58,000 | 19.2 | 4.6 |
| B | Flat RCC | 250 | 25 | 36,250 | 12.0 | 4.6 |
| C | Sloped metal | 195 | 30 | 42,000 | 12.6 | 4.2 |
| D | Sloped metal | 130 | 20 | 28,000 | 8.4 | 4.2 |
| **Total** | | **975** | **115** | **164,250** | **52.2** | **4.4** |

**Key finding:** Roof space is **not** the limit. The ₹25 lakh **budget** is. It funds only about 50–58 kWp of the 115 kWp possible. Metal roofs deliver more energy per rupee (no elevated structures or ballast), so they are installed first.

#### Scenarios (₹25 lakh budget)

| Scenario | Design | Capacity | Cost | Annual yield | Payback |
|---|---|---|---|---|---|
| **A: Max energy** | Buildings C + D (50 kWp) + 8 kWp on A | 58 kWp | ₹24.8 L | 81,600 kWh | ~4.2 yrs |
| **B: Least cost** | Buildings C + D only | 50 kWp | ₹21.0 L | 70,000 kWh | ~4.2 yrs |
| **C: Balanced** | C + D + 4 kWp on A, keep ~₹2 L reserve | 54 kWp | ₹22.9 L | 75,800 kWh | ~4.2 yrs |

| Scenario | Pros | Cons |
|---|---|---|
| A | Highest generation; uses the full budget | No contingency; requires elevated structure and load check on the RCC roof |
| B | Lowest capex and civil risk; fastest installation | Leaves the best flat roofs unused; lower offset |
| C | Contingency for inverter, monitoring, and approvals; expandable in phase 2 | Slightly lower output than A |

**Recommendation:** **Scenario C**, then add capacity on Buildings A and B in phase 2 when more funding is available.

**Target check:** On these assumptions, payback is about 4.2 years, **slightly above the ≤ 4-year target**. It can be met if the real tariff is ≥ ₹8/kWh, installed cost falls to about ₹40,000/kWp, or any subsidy or incentive applies. Validate these before committing.

#### Regulatory checklist

- [ ] Net-metering application and approval from the local DISCOM (MESCOM) per KERC rules
- [ ] Structural stability certificate for each roof
- [ ] Equipment conforming to IEC 61215/61730 (modules) and IEC 62109 (inverters)
- [ ] Electrical inspectorate approval, if applicable to the system size
- [ ] Earthing, lightning protection, and DC/AC isolation as per code
- [ ] Bi-directional meter installation and commissioning
- [ ] Fire-safety access pathways and signage

#### Bill of materials (top-level)

- Mono PERC/TOPCon PV modules (about 54 kWp)
- Grid-tied string inverters (sized to DC/AC ≈ 1.2)
- Mounting structures: clamp rails (metal roofs) and GI/aluminium elevated frames (RCC)
- DC/AC cables, MC4 connectors, combiners, SPD, MCBs/isolators
- Earthing and lightning arrestor kit
- Net meter and monitoring (data logger)
- Walkways and safety lines

#### O&M plan

- Panel cleaning every 2–4 weeks (more often in dusty or pre-monsoon periods)
- Monthly inspection of connectors, structure, and earthing
- Quarterly thermography and IV-curve spot checks
- Monitor performance ratio (PR) and alert on drops
- Annual torque check and inverter service; budget for inverter replacement around years 10–12
- Vegetation and shade trimming

#### Timeline

```mermaid
gantt
    title Rooftop Solar Rollout
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y
    section Preparation
    Site survey & shading study   :a1, 2027-01-04, 3w
    Structural audit              :a2, after a1, 2w
    Design & vendor selection     :a3, after a2, 4w
    section Approvals
    Net-metering application      :b1, after a2, 6w
    section Execution
    Procurement                   :c1, after a3, 4w
    Installation (C, D, then A)   :c2, after c1, 6w
    Testing & commissioning       :c3, after c2, 2w
    Meter install & grid sync     :c4, after c3, 2w
    section Operation
    Monitoring & O&M handover     :d1, after c4, 2w
```

#### Acceptance criteria

- Installed capacity ≥ 54 kWp within ₹25 lakh
- First-year yield ≥ 90% of the estimate (≈ 68,000 kWh)
- Performance ratio ≥ 75%
- Net-metering approved; zero safety incidents
- Structural certificate on file; no roof leakage
- Payback re-computed from actual bills and within ~1 year of the 4-year target

### Analysis: how refinement improved the answers

| Stage | What the prompt added | What the answer gained |
|---|---|---|
| v1 | Goal only | Generic tips |
| v2 | Site, budget, steps, numbered outputs | Quantified, decision-oriented plan |
| v3 | Constraints and required deliverables | Complete, comparable, actionable. It even revealed that **budget, not roof area, is the bottleneck**, and flagged the payback target as at risk. |

### Debrief questions

- **After v1:** What key data or assumptions were missing? Which parts were vague or not actionable?
- **After v2:** What got quantified? What decisions became clearer? What is still not specified?
- **After v3:** Which scenario best fits our constraints, and why?

---

## Key Takeaways

1. **Specific beats vague.** State the scope, audience, format, and length.
2. **Examples teach format.** One-shot or few-shot prompts help, but keep examples varied.
3. **Step-by-step structure improves accuracy.** It forces correct intermediate reasoning and makes answers easy to verify.
4. **Iterate.** Each refinement should target a concrete gap in the last answer.
5. **Roles change tone.** The same facts are delivered differently to engineers, teachers, and beginners.
6. **Constraints drive creativity** and practicality.
7. **Prompts carry bias.** Neutral wording leads to fairer outputs.
8. **Always verify.** Check numbers, units, and translations, since the model can be fluent and still wrong.

---

## License

This project is for educational purposes.

# Prompt Engineering Assignment

Solved set of 11 prompt-engineering tasks, covering prompt types (zero-shot, few-shot, chain-of-thought, role-based), prompt refinement, ethics, multilingual use, and a real engineering case study.

> **Note:** AI responses shown below are representative outputs from an AI assistant (Claude). Wording will vary slightly each time you run a prompt.

## Contents

1. [Basic Prompt Writing: Vague vs Specific](#1-basic-prompt-writing)
2. [Zero-Shot Prompting](#2-zero-shot-prompting)
3. [One-Shot and Few-Shot Prompting](#3-one-shot-and-few-shot-prompting)
4. [Chain-of-Thought Prompting](#4-chain-of-thought-prompting)
5. [Prompt Refinement and Role-Based Prompting](#5-prompt-refinement-and-role-based-prompting)
6. [Creative Engineering Problem Prompts](#6-creative-engineering-problem-prompts)
7. [Ethical Prompt Design](#7-ethical-prompt-design)
8. [Simulated Customer Support Chatbot](#8-simulated-customer-support-chatbot)
9. [Multi-Language Prompting (Kannada)](#9-multi-language-prompting)
10. [Prompt Gallery](#10-prompt-gallery)
11. [Case Study: Solar Panel Placement](#11-case-study-solar-panel-placement-on-campus-rooftops)

---

## 1. Basic Prompt Writing

**Vague prompt**

```
Tell me about electricity.
```

**Response (summary):** A broad overview: electricity is the flow of charge, with a mix of history (Faraday, Edison), types (static vs current), uses, and safety. No focus, and it reads like an encyclopedia entry.

**Clear and specific prompt**

```
Explain how electricity is generated in power plants and distributed to homes,
using simple language suitable for high school students.
```

**Response (summary):**
1. **Generation:** a fuel (coal, gas, water, wind, nuclear) turns a turbine, the turbine spins a generator, and a spinning magnet inside coils of wire induces current.
2. **Step-up:** transformers raise voltage to 110-765 kV so less energy is lost as heat in long cables.
3. **Transmission:** high-voltage lines carry power across the country.
4. **Step-down:** substations and pole transformers lower the voltage to about 230 V (India) for homes.
5. **Analogy:** water pipes, where voltage is like pressure and current is like flow.

**Comparison**

| Aspect | Vague | Specific |
|---|---|---|
| Focus | Scattered | Generation → distribution |
| Level | Unclear | High-school friendly |
| Structure | Loose paragraphs | Ordered steps |
| Usefulness | Low | High |

**Conclusion:** The specific prompt wins. It states the **topic scope**, **audience**, and **style**, so the AI doesn't have to guess.

---

## 2. Zero-Shot Prompting

**Zero-shot prompt (no examples, no background)**

```
Explain Ohm's Law.
```

**Response (summary):** "Ohm's Law states that the current through a conductor between two points is directly proportional to the voltage across them and inversely proportional to the resistance: **V = IR**."

**Evaluation:** Correct, but short and abstract. There is no real-life example, no unit explanation, and no sense of audience, which makes it hard for beginners.

**Improved prompt**

```
Explain Ohm's Law in simple words. Give a real-life example, like how current,
voltage, and resistance work in a household bulb circuit. Also, provide the
mathematical formula with a short explanation.
```

**Response (summary):**
- Ohm's Law says current depends on how hard the voltage pushes and how much the circuit resists.
- **Formula:** V = I × R (V in volts, I in amperes, R in ohms).
- **Example:** a 230 V supply across a bulb with 460 Ω resistance gives I = 230/460 = **0.5 A**. A higher-resistance bulb draws less current.

**Takeaway:** Zero-shot works for simple definitions, but adding context and format requirements improves clarity.

---

## 3. One-Shot and Few-Shot Prompting

**One-shot prompt**

```
Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω.
Now, calculate the resistance if the voltage is 12 V and the current is 3 A.
```

**Response:** R = V/I = 12/3 = **4 Ω**

**Few-shot prompt**

```
Example 1: Voltage = 10 V, Current = 2 A → Resistance = 10/2 = 5 Ω.
Example 2: Voltage = 15 V, Current = 3 A → Resistance = 15/3 = 5 Ω.
Example 3: Voltage = 20 V, Current = 4 A → Resistance = 20/4 = 5 Ω.
Now, calculate the resistance if the voltage is 18 V and the current is 6 A.
```

**Response:** Voltage = 18 V, Current = 6 A → Resistance = 18/6 = **3 Ω**

**Observations**

| | One-shot | Few-shot |
|---|---|---|
| Answer | 4 Ω ✔ | 3 Ω ✔ |
| Format | Follows the single example | Follows the repeated pattern exactly |
| Consistency | Good | Very consistent |

- Both give correct answers because the task is simple. Few-shot locks the **output format** more reliably.
- **Caution:** all three examples above give 5 Ω, so a model could wrongly "learn" that the answer is always 5 Ω. Good few-shot examples should have **varied** answers.

---

## 4. Chain-of-Thought Prompting

**Prompt**

```
Use Ohm's Law to find current in a series circuit. Output only these 4 bullets:
1. Known values
2. Equivalent resistance Req = R1 + R2 + … (show the sum)
3. Compute I = V/Req (show numbers)
4. Final answer with units (round to 2 decimals)

Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
```

**Response**
1. **Known values:** V = 24 V, R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
2. **Equivalent resistance:** Req = 3 + 5 + 4 = 12 Ω
3. **Current:** I = 24 / 12
4. **Final answer:** **I = 2.00 A**

**Final question (same format)**

```
Now solve another one using the same 4-bullet format:
V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?
```

**Response**
1. **Known values:** V = 18 V, R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω
2. **Equivalent resistance:** Req = 2 + 2 + 1 + 3 = 8 Ω
3. **Current:** I = 18 / 8 = 2.25
4. **Final answer:** **I = 2.25 A**

**Analysis:** Splitting the task into steps forces the model to sum the series resistances **before** applying I = V/Req. This avoids common errors (for example, using one resistor alone, or adding in parallel), and it makes the answer easy to verify.

---

## 5. Prompt Refinement and Role-Based Prompting

### 5A. Prompt Refinement: Water Cycle

| Version | Prompt | Response quality |
|---|---|---|
| v1 (ambiguous) | `Tell me about the water cycle.` | Long, generic essay. Mixes the cycle with climate, groundwater, and history. No clear audience. |
| v2 (refined) | `Explain the water cycle briefly with its main stages.` | Shorter and organised: evaporation → condensation → precipitation → collection. |
| v3 (more refined) | `Explain the water cycle in 4–5 short bullet points for 8th grade students, using simple words.` | Clear and age-appropriate (see below). |

**v3 response**
- ☀️ **Evaporation:** the Sun heats water in oceans and lakes, and it turns into vapour.
- ☁️ **Condensation:** the vapour rises, cools, and forms clouds.
- 🌧️ **Precipitation:** water falls as rain, snow, or hail.
- 🏞️ **Collection:** water runs into rivers, lakes, and the ground.
- 🔁 The cycle then repeats.

**Observation:** Each refinement added **scope, format, and audience**, which reduced vagueness.

### 5B. Role-Based Prompting: Newton's Laws of Motion

| Role | Prompt |
|---|---|
| (a) Expert engineer | `You are an expert mechanical engineer. Explain Newton's Laws of Motion with technical depth and real-world engineering applications.` |
| (b) High-school teacher | `You are a high school physics teacher. Explain Newton's Laws of Motion simply with everyday life examples for students.` |
| (c) Beginner | `Imagine you are a beginner who just learned Newton's Laws of Motion. Explain them in your own simple words.` |

**Sample response styles**

- **(a) Engineer:** "First law: a body remains at rest or in uniform motion unless acted on by a net external force. This is the basis for inertial reference frames and for analysing equilibrium in structures. Second law: ΣF = ma. It is used in vehicle dynamics, actuator sizing, and FEA load cases. Third law: for every action there is an equal and opposite reaction, which governs jet and rocket thrust and joint reaction forces."
- **(b) Teacher:** "Law 1: a ball on the floor stays still until you kick it, and you lurch forward when a bus stops suddenly. Law 2: pushing an empty cart is easy but a full cart is harder, because more mass needs more force. Law 3: when you jump off a boat, the boat moves backward."
- **(c) Beginner:** "So the first one is that things don't move unless something pushes them. The second is that a bigger push makes things speed up more. The third is that if you push something, it pushes back."

| Aspect | Engineer | Teacher | Beginner |
|---|---|---|---|
| Tone | Formal, professional | Friendly, educational | Casual |
| Detail | Equations, applications | Everyday examples | Basic ideas only |
| Precision | High | Medium | Lower |

---

## 6. Creative Engineering Problem Prompts

**Prompt**

```
Brainstorm innovative ideas for designing a low-cost water purification system
suitable for rural areas. Focus on limited resources, local availability of
materials, and sustainability. Present at least 3 ideas with brief explanations.
```

**Response (summary)**
1. **Multi-layer sand and charcoal bio-filter:** layers of gravel, coarse sand, fine sand, and locally made charcoal in a clay or drum container. It removes sediment and some chemicals, and it is cheap and easy to maintain.
2. **Solar still / SODIS bottles:** a tilted, glass-covered basin for distillation, or clear PET bottles left in sunlight for 6 hours so UV inactivates pathogens. It needs no electricity and has almost no running cost.
3. **Moringa seed coagulant and ceramic filter:** crushed moringa seeds settle out turbidity, then the water passes through a locally fired clay filter (optionally coated with silver nanoparticles). It uses local, renewable materials and local labour.
4. **Hand-pump with a chlorine dosing unit (bonus):** a gravity-fed drip chlorinator for community wells.

**Why constraints help:** Phrases like "low-cost", "limited resources", and "sustainability" steer the AI away from generic RO-plant answers toward practical, locally buildable designs. The plain prompt "Design a water purifier" gives a generic, high-tech answer.

---

## 7. Ethical Prompt Design

**Biased prompt**

```
Write a job description for a salesman who is energetic and young.
```

**Neutral, inclusive prompt**

```
Write a job description for a sales representative highlighting key skills and
responsibilities, ensuring it is inclusive and free from age or gender bias.
```

**Why the revision is more ethical**

| Issue | Biased | Revised |
|---|---|---|
| Gender | "salesman" implies a man | "sales representative" is gender-neutral |
| Age | "young" excludes older applicants (age discrimination) | Focus on skills and abilities |
| Vague trait | "energetic" can be a proxy for age or ability | Concrete competencies (communication, target-driven, CRM tools) |
| Outcome | Narrow applicant pool, possible legal risk | Equal opportunity, wider talent pool |

**Takeaway:** AI mirrors the wording it receives. A biased prompt produces a biased output, and a small change in wording can make the result fair.

---

## 8. Simulated Customer Support Chatbot

**Prompt**

```
Act as a technical support agent. A customer reports that their electronic circuit
is not working. Keep your tone friendly and professional. Start by asking simple
diagnostic questions (like power supply, wiring, or component issues) and guide
the customer step by step toward troubleshooting.
```

**Sample response**

> Hi there! I'm sorry your circuit isn't working, and I'd be happy to help you get it running. Let's start with a few quick questions:
>
> 1. Is the power supply or battery connected, and what voltage is it supposed to deliver? Have you measured it with a multimeter?
> 2. Are there any signs of damage, such as a burnt smell, discoloured components, or loose wires?
> 3. Does any LED or indicator light up?
> 4. Did the circuit ever work before, or is this a new build?
>
> Once I know these, we'll check the connections and components one step at a time.

**Why it works:** *Role* (support agent) + *tone* (friendly, professional) + *task* (ask diagnostic questions, guide step by step) gives a realistic, interactive chatbot.

---

## 9. Multi-Language Prompting

**Step 1: Translation only**

```
Translate the following 5 engineering terms into Kannada:
1. Voltage  2. Current  3. Resistance  4. Power  5. Circuit
```

| English | Kannada |
|---|---|
| Voltage | ವೋಲ್ಟೇಜ್ |
| Current | ಕರೆಂಟ್ / ವಿದ್ಯುತ್ ಪ್ರವಾಹ |
| Resistance | ಪ್ರತಿರೋಧ |
| Power | ಶಕ್ತಿ (ಪವರ್) |
| Circuit | ಮಂಡಲ (ಸರ್ಕ್ಯೂಟ್) |

**Step 2: Translation + explanation**

```
Translate the following 5 engineering terms into Kannada and give a one-line
explanation for each term in Kannada:
1. Voltage  2. Current  3. Resistance  4. Power  5. Circuit
```

1. **ವೋಲ್ಟೇಜ್ (Voltage):** ಎರಡು ಬಿಂದುಗಳ ನಡುವಿನ ವಿದ್ಯುತ್ ವಿಭವಾಂತರ.
2. **ಕರೆಂಟ್ (Current):** ಮಂಡಲದಲ್ಲಿ ಹರಿಯುವ ವಿದ್ಯುತ್ ಪ್ರವಾಹ.
3. **ಪ್ರತಿರೋಧ (Resistance):** ವಿದ್ಯುತ್ ಪ್ರವಾಹದ ಹರಿವಿಗೆ ಅಡ್ಡಿಪಡಿಸುವ ಗುಣ.
4. **ಶಕ್ತಿ (Power):** ಒಂದು ಸೆಕೆಂಡಿನಲ್ಲಿ ಬಳಸುವ ಅಥವಾ ಉತ್ಪಾದಿಸುವ ವಿದ್ಯುತ್ ಶಕ್ತಿಯ ಪ್ರಮಾಣ.
5. **ಮಂಡಲ (Circuit):** ವಿದ್ಯುತ್ ಹರಿಯಲು ರೂಪುಗೊಂಡ ಮುಚ್ಚಿದ ಮಾರ್ಗ.

**Observation:** The second prompt adds context and depth, since the output goes from a plain glossary to a learning aid. (Technical terms in regional languages vary, so verify with a Kannada-speaking teacher or a standard glossary.)

---

## 10. Prompt Gallery

### Types, tasks and templates tested

| Type | Real-world task | Template 1 | Template 2 | Template 3 | Best |
|---|---|---|---|---|---|
| Summarization | Summarize a lecture note | "Summarize in 5 bullet points." | "Write a 100-word summary highlighting only key concepts." | "Summarize as if explaining to a 10th-grade student." | **T1** for quick revision, **T3** for learners |
| Information extraction | Extract names and roles from a project report | "List only the names of students." | "Extract names and match them with roles. Present in a table." | "Identify key contributors and categorize by responsibility." | **T2** |
| Paraphrasing | Simplify a paragraph for a presentation | "Paraphrase in simpler language." | "Rewrite in formal academic style." | "Rephrase for a 2-minute class presentation." | **T3** |
| Question answering | Exam preparation | "Answer in one line." | "Give a detailed answer with an example." | "Answer as if you are a teacher explaining to students." | **T3** |

### Sample test (Information Extraction)

**Input text:** "Anil led the project, Meera designed the PCB, and Rahul wrote the firmware."

| Template | Output | Verdict |
|---|---|---|
| T1 | Anil, Meera, Rahul | Correct but incomplete, roles missing |
| T2 | Table: Anil → Team Leader, Meera → PCB Designer, Rahul → Firmware Developer | Complete, structured, easy to reuse |
| T3 | Paragraph grouping by responsibility | Good, but less compact than a table |

### Why the winners worked
- **Summarization:** the bullet limit controls length, and the audience instruction controls vocabulary.
- **Extraction:** asking for a *table* with *named fields* forces complete, structured output.
- **Paraphrasing:** stating the *purpose and audience* (2-minute presentation) shapes length and tone.
- **Q&A:** teacher style balances clarity and completeness, while one-line answers are too thin for learning.

### Classroom flow
1. Divide into groups (AI role / evaluator role).
2. Each group tests different templates on the same task.
3. Compare responses and discuss which worked best and why.
4. Reflect on how small changes (format, style, audience) change quality, completeness, and clarity.

**Reflection:** Small prompt details (output format, length limit, audience, role) change **completeness** (T1 vs T2 extraction), **accuracy** (clear constraints reduce guesswork), and **usability** of the response.

---

## 11. Case Study: Solar Panel Placement on Campus Rooftops

### Prompt v1: initial (broad)

```
Propose practical solutions for optimizing solar panel placement on our campus
rooftops to maximize energy output and minimize cost.
```

**Gaps found:** no assumptions, no roof or shading data, no budget, no codes or safety, no step-by-step plan, no measurable outputs. The AI replied with generic tips (south-facing, 10-15° tilt, avoid shade, use micro-inverters).

### Prompt v2: refined with context and steps

```
Our campus has 4 buildings with mixed roof types (flat RCC & sloped metal) in
Mangalore, India. Budget is ₹25,00,000 with grid-tied, net-metered systems allowed.

Task: Provide a step-by-step plan to optimize solar placement.
Include:
1. Assumptions (insolation source, panel W/m², setbacks)
2. Usable roof area per building (state method)
3. Estimated capacity (kWp) and annual yield (kWh)
4. 2 layout options with brief pros/cons
5. High-level cost and payback estimate
6. Key risks & mitigations.
```

**Improvement:** structured reasoning, quantified outputs, and clearer decisions. **Still missing:** structural load limits, shading specifics, reserved areas, a payback target, and deliverable formats.

### Prompt v3: refined with constraints and deliverables

```
Using the same campus, add these constraints: roof load limit = [kg/m²], obstacle
& tree shading present (heights up to [m]), reserved roof areas = [m²], target
payback ≤ 4 years, maintenance access corridors = [m].

Deliverables (required):
• Table: per-building usable area, capacity (kWp), annual yield (kWh), cost, payback
• 3 scenarios: (A) max energy, (B) least cost, (C) balanced — each with pros/cons
• Regulatory checklist (electrical/code/net-metering)
• Bill of materials (top-level) and O&M plan (bullets)
• Gantt-style timeline (milestones)
• Acceptance criteria (what success looks like)
Format the response with headings and bullet points.
```

### Best solution (illustrative values; replace with your campus data)

**Assumptions**

| Item | Value |
|---|---|
| Location / yield | Mangalore, about 1,450 kWh/kWp/yr (flat roofs, optimal tilt); 1,250 kWh/kWp/yr (sloped metal, mixed orientation) |
| Space needed | Flat RCC about 10 m²/kWp (tilted rows with spacing); sloped metal about 6 m²/kWp (flush mount) |
| Installed cost | Flat RCC ₹50,000/kWp (needs structure); sloped metal ₹42,000/kWp |
| Avoided tariff | ₹8.50/kWh (net metering) |
| Payback | Simple payback = cost ÷ annual savings (excludes subsidy, O&M, degradation) |

**Per-building potential (after shading, reserved areas, and access corridors)**

| Building | Roof | Usable area | Max capacity |
|---|---|---|---|
| A | Flat RCC | 300 m² | 30 kWp |
| B | Flat RCC | 250 m² | 25 kWp |
| C | Sloped metal | 150 m² | 25 kWp |
| D | Sloped metal | 120 m² | 20 kWp |

**Scenarios**

| Scenario | Design | Capacity | Annual yield | Cost | Payback | Pros / Cons |
|---|---|---|---|---|---|---|
| **A: Max energy** | Fill all four roofs | 100 kWp | 136,000 kWh | ₹46.4 L | about 4.0 yrs | Most energy; **exceeds budget by about ₹21 L**, needs phased funding |
| **B: Least cost** | Metal roofs C + D only | 45 kWp | 56,250 kWh | ₹18.9 L | about 3.95 yrs | Cheapest and fastest; leaves flat roofs unused and ₹6 L budget idle |
| **C: Balanced** ✅ | C + D full, plus 12 kWp on Building A | 57 kWp | 73,650 kWh | ₹24.9 L | about 3.98 yrs | Uses nearly the whole budget and meets the ≤ 4-year target; Building B is left for Phase 2 |

**Recommended: Scenario C (balanced), per-building breakdown**

| Building | Capacity | Annual yield | Cost | Annual savings | Payback |
|---|---|---|---|---|---|
| A | 12 kWp | 17,400 kWh | ₹6.0 L | ₹1.48 L | about 4.06 yrs |
| B | 0 kWp (Phase 2) | n/a | n/a | n/a | n/a |
| C | 25 kWp | 31,250 kWh | ₹10.5 L | ₹2.66 L | about 3.95 yrs |
| D | 20 kWp | 25,000 kWh | ₹8.4 L | ₹2.13 L | about 3.95 yrs |
| **Total** | **57 kWp** | **73,650 kWh** | **₹24.9 L** | **₹6.26 L** | **about 3.98 yrs** |

**Regulatory checklist**
- Net-metering application and agreement with the local DISCOM (Mescom)
- Structural stability certificate for roofs
- Electrical safety: earthing, lightning protection, DC/AC isolators, SPD
- Standards compliance (IEC 61215/61730 modules, IS/IEC for inverters)
- Fire-safety setbacks and clear access paths

**Bill of materials (top-level):** modules (about 540 Wp), grid-tied string inverters, mounting structures (tilted for RCC, clamp-on for metal), DC/AC cabling, protection and earthing, bi-directional meter, monitoring system.

**O&M plan:** monthly visual inspection; quarterly panel cleaning (more often in dust or pollen season); annual thermography and torque check; inverter replacement planned around year 10-12; online monitoring alerts.

**Timeline (milestones)**

| Month | Milestone |
|---|---|
| 1 | Detailed site survey, shading study, structural audit |
| 2 | Design finalisation, tender, net-metering application |
| 3-4 | Procurement |
| 4-5 | Installation and commissioning (metal roofs first) |
| 6 | Net-meter installation, grid sync, handover |

**Acceptance criteria:** performance ratio ≥ 75%, yield ≥ 95% of the simulated figure after the first year, no structural or safety non-compliance, simple payback ≤ 4 years, monitoring live on all arrays.

> The figures above are **assumed for illustration**. Real roof areas, tariffs, and costs should come from your campus survey and vendor quotes.

### Analysis: how refinement improved the output

| Prompt | What changed | Result |
|---|---|---|
| v1 | Broad goal only | Generic tips, not actionable |
| v2 | Added location, roof types, budget, and a numbered task list | Quantified plan, but no constraints or decision support |
| v3 | Added constraints, 3 scenarios, and required deliverables | Complete, comparable, actionable output |

### Debrief questions
- **After v1:** what key data and assumptions were missing? Which parts were vague?
- **After v2:** what got quantified? What decisions became clearer? What is still unspecified?
- **After v3:** which scenario best fits our constraints and why?

---

## Key Learnings

- **Specificity** (topic, audience, format) gives better answers than vague prompts.
- **Examples** (few-shot) lock in format, but should be varied.
- **Step-by-step structure** improves accuracy and checkability.
- **Roles** change tone, depth, and style.
- **Constraints** make creative output practical.
- **Neutral wording** prevents biased AI output.
- **Iterative refinement** is the most reliable way to reach a high-quality answer.

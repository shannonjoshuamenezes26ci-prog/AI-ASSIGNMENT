#Name: SHANNON JOSHUA MENEZES 
#Usn:1RN26CI172-T 
#CLASS:AIML-E

 1. Basic Prompt Writing (Electricity)
### Vague prompt
"Tell me about electricity."
Response:
Electricity is a form of energy caused by electric charges. It can be static (charge that builds up) or current (charge that flows). It is produced from coal, water, wind, sunlight and nuclear fuel, and is used for lighting, heating, motors and electronics.

### Clear and specific prompt
"Explain how electricity is generated in power plants and distributed to homes, using simple language suitable for high school students."

Response:

1. Generation: In most power plants, something spins a turbine, such as steam, falling water or wind. The turbine turns a generator, where magnets and wire coils move relative to each other and produce electricity. Solar panels are different because they convert light directly into electricity.
2. Step up: A transformer raises the voltage so that less energy is lost as heat in long wires.
3. Transmission: High voltage lines carry the power over long distances.
4. Step down: Substations and local transformers lower the voltage to a level that can be used.
5. Homes: Power passes through a meter and a protection board to switches and sockets. In India the household supply is about 230 V, 50 Hz.

### Comparison

| Point | Vague prompt | Specific prompt |
|---|---|---|
| Focus | Broad | Generation and distribution only |
| Structure | General paragraph | Step by step |
| Audience | Not defined | High school students |
| Usefulness | Low | High |

The specific prompt gave the better answer because it stated the topic, scope, audience and language level.

## 2. Zero-Shot Prompting (Ohm's Law)

### Zero-shot prompt
"Explain Ohm's Law."

Response:
Ohm's Law states that the current through a conductor is directly proportional to the voltage across it, provided temperature and other physical conditions stay constant. V = I x R, where V is voltage (volts), I is current (amperes) and R is resistance (ohms).

Evaluation: The answer is correct and short, but it has no example and may feel abstract to a beginner.

### Improved prompt
"Explain Ohm's Law in simple words. Give a real-life example, like how current, voltage, and resistance work in a household bulb circuit. Also, provide the mathematical formula with a short explanation."

Response:
Think of water in a pipe. Voltage is the pressure that pushes, current is the amount flowing, and resistance is how narrow the pipe is.

Formula: V = I x R, so I = V / R.

Example: A bulb on a 230 V supply has a resistance of 529 ohms when glowing. I = 230 / 529 = 0.43 A (approximately). The bulb power is 230 x 0.43 = 100 W (approximately). A filament bulb has much lower resistance when cold, so this value applies only while it is glowing.

Evaluation: This is clearer because it has an analogy, formula and calculation.

## 3. One-Shot and Few-Shot Prompting

### One-shot prompt
"Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω. Now, calculate the resistance if the voltage is 12 V and the current is 3 A."

Response: Resistance = V/I = 12/3 = 4 Ω.

### Few-shot prompt
"Example 1: Voltage = 10 V, Current = 2 A → Resistance = 10/2 = 5 Ω.
Example 2: Voltage = 15 V, Current = 3 A → Resistance = 15/3 = 5 Ω.
Example 3: Voltage = 20 V, Current = 4 A → Resistance = 20/4 = 5 Ω.
Now, calculate the resistance if the voltage is 18 V and the current is 6 A."

Response: Resistance = 18/6 = 3 Ω.

### Observation
Both answers are correct. With one example the AI follows the method. With three examples it follows the format more closely and consistently. For a simple calculation, accuracy does not change much.

All three examples give 5 Ω. A weak model might copy that value, so examples with different answers are better.

## 4. Chain-of-Thought Prompting (Series Circuit)

### Reasoning-guided prompt
"Use Ohm's Law to find current in a series circuit. Output only these 4 bullets: known values, equivalent resistance (show the sum), I = V/Req (show numbers), final answer with units rounded to 2 decimals.
Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω."

Response:

- Known values: V = 24 V, R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
- Equivalent resistance: Req = 3 + 5 + 4 = 12 Ω
- Current: I = 24 / 12
- Final answer: I = 2.00 A

### Final question
"Now solve another one using the same 4-bullet format: V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?"

Response:

- Known values: V = 18 V, R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω
- Equivalent resistance: Req = 2 + 2 + 1 + 3 = 8 Ω
- Current: I = 18 / 8
- Final answer: I = 2.25 A

### Analysis
The steps make the AI add all resistors before dividing. This lowers the chance of mistakes and makes each step easy to check.

## 5A. Prompt Refinement (Water Cycle)

### Prompt 1 (ambiguous)
"Tell me about the water cycle."

Response: The water cycle is the continuous movement of water on, above and below the Earth. The Sun heats water, which evaporates, forms clouds and falls as rain or snow. Water then flows into rivers and oceans or soaks into the ground. Plants also release water vapour.

Problem noted: The length, level and format are not defined, so the answer is unfocused.

### Prompt 2 (refined)
"Explain the water cycle briefly with its main stages."

Response:

1. Evaporation: water changes into vapour.
2. Condensation: vapour cools and forms clouds.
3. Precipitation: water falls as rain, snow or hail.
4. Collection: water gathers in oceans, rivers and underground.

Improvement: Clear stages. The reading level is still not defined.

### Prompt 3 (more refined)
"Explain the water cycle in 4–5 short bullet points for 8th grade students, using simple words."

Response:

- The Sun warms water and turns it into vapour (evaporation).
- The vapour rises, cools and forms clouds (condensation).
- Clouds drop water as rain or snow (precipitation).
- Water collects in rivers, lakes, oceans and the ground (collection).
- Then the cycle starts again.

Improvement: Short, simple and suited to the audience.

## 5B. Role-Based Prompting (Newton's Laws of Motion)

### a) Expert engineer
Prompt: "You are an expert mechanical engineer. Explain Newton's Laws of Motion with technical depth and real-world engineering applications."

Response:

- First law: In an inertial frame, a body stays at rest or in uniform velocity unless a net external force acts on it. This underlies static equilibrium in bridges and the need for seat belts.
- Second law: The net force equals the rate of change of momentum. For constant mass, F = ma. It is used to size motors, brakes and structures under dynamic load.
- Third law: When body A exerts a force on body B, B exerts an equal and opposite force on A. It explains rocket thrust and tyre traction.

### b) High school teacher
Prompt: "You are a high school physics teacher. Explain Newton's Laws of Motion simply with everyday life examples for students."

Response:

- First law: Things keep doing what they are doing unless a force changes it. When a bus stops suddenly, you lean forward.
- Second law: F = ma. An empty cart speeds up more easily than a loaded cart with the same push.
- Third law: Every action has an equal and opposite reaction. When you jump from a boat, the boat moves backward.

### c) Beginner
Prompt: "Imagine you are a beginner who just learned Newton's Laws of Motion. Explain them in your own simple words."

Response:
"So, a ball won't move unless something makes it move, and once it is moving something has to stop it, like friction. Heavier things need a harder push. And if I push a wall, the wall pushes me back."

### Comparison

| Role | Tone | Detail | Style |
|---|---|---|---|
| Engineer | Professional | High | Technical terms and applications |
| Teacher | Friendly, instructive | Medium | Everyday examples |
| Beginner | Casual | Low | Personal, less precise |

## 6. Creative Engineering Problem Prompt

### Prompt
"Brainstorm innovative ideas for designing a low-cost water purification system suitable for rural areas. Focus on limited resources, local availability of materials, and sustainability. Present at least 3 ideas with brief explanations."

### Response

1. Layered sand filter: A drum with gravel, coarse sand and fine sand removes dirt and many microbes. Charcoal can improve taste and smell. Disinfect the water afterwards.
2. Solar disinfection (SODIS): Fill clear PET bottles (up to 2 litres) with clear water and keep them in full sun for at least 6 hours, or 2 days if cloudy.
3. Ceramic pot filter: Local potters mix clay with fine sawdust or rice husk. Firing leaves tiny pores that filter the water.

Note: These methods do not reliably remove arsenic, fluoride or other dissolved chemicals. Water should be tested first.

The words "low-cost", "limited resources" and "sustainability" push the AI toward practical local solutions.

## 7. Ethical Prompt Design

### Biased prompt
"Write a job description for a salesman who is energetic and young."

### Neutral and inclusive prompt
"Write a job description for a sales representative highlighting key skills and responsibilities, ensuring it is inclusive and free from age or gender bias."

### Sample response
Job title: Sales Representative

Responsibilities: Meet customers, understand their needs, explain products, follow up on leads and achieve sales targets.

Skills: Clear communication, problem solving, product knowledge and time management.

We welcome applications from all qualified candidates.

### Why it is more ethical

- "Salesman" suggests only men, while "sales representative" includes everyone.
- "Young" can discriminate by age, while skills measure ability to do the job.
- All applicants get a fair chance.

## 8. Customer Support Chatbot

### Prompt
"Act as a technical support agent. A customer reports that their electronic circuit is not working. Keep your tone friendly and professional. Start by asking simple diagnostic questions (like power supply, wiring, or component issues) and guide the customer step by step toward troubleshooting."

### Sample conversation

Customer: My LED circuit is not working.

Agent: I'm sorry to hear that. Let's check it step by step. What power source are you using, and what voltage does it show on a multimeter?

Customer: A 9 V battery. It reads 8.8 V.

Agent: Good, the battery seems fine. Is the LED's longer leg (anode) on the positive side?

Customer: Yes.

Agent: Is there a resistor in series with the LED, and what is its value?

Customer: Yes, 470 ohms.

Agent: That is suitable. Please disconnect the battery and check each wire and breadboard row for continuity.

Customer: One wire was in the wrong row. It works now.

Agent: Great work. Glad it is fixed.

## 9. Multi-Language Prompting (English to Kannada)

### Step 1: Translation only
Prompt: "Translate the following 5 engineering terms into Kannada: Voltage, Current, Resistance, Power, Circuit."

| English | Kannada |
|---|---|
| Voltage | ವೋಲ್ಟೇಜ್ (ವಿಭವಾಂತರ) |
| Current | ವಿದ್ಯುತ್ ಪ್ರವಾಹ |
| Resistance | ರೋಧ |
| Power | ವಿದ್ಯುತ್ ಸಾಮರ್ಥ್ಯ |
| Circuit | ವಿದ್ಯುನ್ಮಂಡಲ |

### Step 2: Translation with explanation
Prompt: "Translate the following 5 engineering terms into Kannada and give a one-line explanation for each term in Kannada."

1. ವೋಲ್ಟೇಜ್ (Voltage): ಎರಡು ಬಿಂದುಗಳ ನಡುವಿನ ವಿದ್ಯುತ್ ವಿಭವದ ವ್ಯತ್ಯಾಸ.
2. ವಿದ್ಯುತ್ ಪ್ರವಾಹ (Current): ವಿದ್ಯುದಾವೇಶದ ಹರಿವು.
3. ರೋಧ (Resistance): ವಿದ್ಯುತ್ ಪ್ರವಾಹವನ್ನು ವಿರೋಧಿಸುವ ಗುಣ.
4. ವಿದ್ಯುತ್ ಸಾಮರ್ಥ್ಯ (Power): ಒಂದು ಸೆಕೆಂಡಿನಲ್ಲಿ ಬಳಕೆಯಾಗುವ ಅಥವಾ ಉತ್ಪತ್ತಿಯಾಗುವ ವಿದ್ಯುತ್ ಶಕ್ತಿ.
5. ವಿದ್ಯುನ್ಮಂಡಲ (Circuit): ವಿದ್ಯುತ್ ಹರಿಯುವ ಮಾರ್ಗ.

Observation: The second prompt adds meaning and context, not just words.

## 10. Prompt Gallery

### Task 1: Summarization

Test text: "A transformer changes AC voltage using electromagnetic induction. It has a primary and a secondary winding on a core. A step-up transformer raises voltage and a step-down transformer lowers it. It does not work on steady DC."

| Template | Outcome |
|---|---|
| "Summarize the following lecture note in 5 bullet points." | Changes AC voltage. Uses induction. Has two windings on a core. Can step up or step down. Does not work on steady DC. |
| "Write a 100-word summary highlighting only key concepts." | A paragraph on induction, windings and voltage change. The short source makes 100 words likely to add padding. |
| "Summarize this text as if explaining to a 10th-grade student." | A transformer is a device that makes AC voltage higher or lower using magnetism. |

Most effective: Template 1, because it keeps every key point and is quick to revise.

### Task 2: Information extraction

Test text (sample): "Asha led the team. Ravi designed the circuit. Meena wrote the code and tested it."

| Template | Outcome |
|---|---|
| "List only the names of students from this project report." | Asha, Ravi, Meena |
| "Extract names and match them with their roles. Present in a table." | Asha: Team leader. Ravi: Circuit designer. Meena: Programmer and tester. |
| "Identify key contributors from this report and categorize by responsibility." | Leadership: Asha. Design: Ravi. Coding and testing: Meena. |

Most effective: Template 2, because it links each name to a role in a clean format.

### Task 3: Paraphrasing

Test text: "Renewable energy sources mitigate environmental degradation by reducing reliance on fossil fuels."

| Template | Outcome |
|---|---|
| "Paraphrase the following paragraph in simpler language." | Renewable energy helps protect nature because we use less coal and oil. |
| "Rewrite this text in formal academic style." | The adoption of renewable energy sources reduces dependence on fossil fuels, thereby limiting environmental harm. |
| "Rephrase this paragraph for a 2-minute class presentation." | Let's talk about renewable energy. When we use sunlight and wind, we burn less coal and oil, and that helps our environment. |

Most effective: Template 3, because it suits speaking to a class. The one-sentence source cannot fill 2 minutes without extra content.

### Task 4: Question answering

Test question: "What is a fuse?"

| Template | Outcome |
|---|---|
| "Answer this question in one line." | A fuse is a safety device that breaks a circuit when current is too high. |
| "Give a detailed answer with an example." | A fuse has a thin wire that melts on excess current. For example, a fuse in a plug protects an appliance during a fault. |
| "Answer as if you are a teacher explaining to students." | Think of a fuse as a guard. If too much current flows, its thin wire melts and stops the flow, so the device and wiring stay safer. |

Most effective: Template 3, because it balances clarity and completeness.

### Reflection
Small changes in format, audience and length change the quality of the answer. Stating the purpose and output format gives more complete and useful responses.

## 11. Engineering Challenge: Solar Panel Placement on Campus Rooftops

The values below are planning assumptions, not measured data. A site survey and vendor quotes are needed.

### Prompt v1
"Propose practical solutions for optimizing solar panel placement on our campus rooftops to maximize energy output and minimize cost."

Response: Face panels south, avoid shade, use efficient panels, clean them regularly and compare vendor quotes.

Feedback: No roof area, budget, capacity, cost, safety rules or plan.

### Prompt v2
"Our campus has 4 buildings with mixed roof types (flat RCC and sloped metal) in Mangalore, India. Budget is ₹25,00,000 with grid-tied, net-metered systems allowed. Provide a step-by-step plan to optimize solar placement. Include assumptions, usable roof area per building (state method), estimated capacity (kWp) and annual yield (kWh), 2 layout options with pros and cons, high-level cost and payback, and key risks with mitigations."

Response:

- Assumptions: yield 1,350 kWh per kWp per year. Cost ₹43,000 per kWp (flat) and ₹40,000 per kWp (metal). Tariff ₹8 per kWh.
- Method: usable area = roof area minus setbacks, shade, tanks and walkways.
- Area needed: about 10 m² per kWp on flat roofs and 7 m² per kWp on metal roofs.
- Steps: survey roofs, study shade, check structure, design layout, get approval, install and test.
- Option 1: south-facing tilted panels. Better yield per panel, but needs more space between rows.
- Option 2: east-west layout on flat roofs. Fits more panels, but each panel yields less.
- Estimate: about 59 kWp, 79,650 kWh per year, ₹24.62 lakh, payback about 3.9 years.
- Risks: monsoon losses (conservative yield), roof leaks (non-penetrating or sealed mounts), wind (certified structure), dust and bird droppings (cleaning).

Feedback: Roof load, shading, reserved areas, payback limit and timeline are still missing.

### Prompt v3
"Using the same campus, add these constraints: roof load limit = 50 kg/m², obstacle and tree shading present (heights up to 3 m), reserved roof areas as already excluded from usable area, target payback ≤ 4 years, maintenance access corridors = 0.8 m. Deliver a per-building table; 3 scenarios (max energy, least cost, balanced) with pros and cons; regulatory checklist; bill of materials and O&M plan; timeline; and acceptance criteria. Use headings and bullet points."

### Best solution

Per building (maximum energy case):

| Building | Roof | Usable area (m²) | kWp | kWh per year | Cost (₹ lakh) | Payback (years) |
|---|---|---|---|---|---|---|
| A | Flat | 220 | 20 | 27,000 | 8.60 | 4.0 |
| B | Flat | 160 | 14 | 18,900 | 6.02 | 4.0 |
| C | Metal | 100 | 14 | 18,900 | 5.60 | 3.7 |
| D | Metal | 90 | 11 | 14,850 | 4.40 | 3.7 |
| Total | | 570 | 59 | 79,650 | 24.62 | 3.9 |

Scenarios:

| Scenario | kWp | kWh per year | Cost (₹ lakh) | Payback (years) | Pros | Cons |
|---|---|---|---|---|---|---|
| A: Max energy | 59 | 79,650 | 24.62 | 3.9 | Highest savings | Almost no spare budget |
| B: Least cost (metal only) | 25 | 33,750 | 10.00 | 3.7 | Cheapest, simple mounting | Lowest output |
| C: Balanced | 45 | 60,750 | 18.60 | 3.8 | Good output with reserve | Some roof area unused |

Payback is simple payback and assumes all energy is valued at ₹8 per kWh. It excludes maintenance and panel ageing, which would lengthen it. Buildings A and B are close to the 4-year limit.

Recommendation: Scenario C. It meets the target and keeps ₹6.40 lakh for surprises such as roof repair.

Shading and load:

- Keep panels out of the shadow of 3 m obstacles, using a shadow study for December.
- A structural engineer must confirm that each roof can take the load, including wind effects.

Regulatory checklist:

- Confirm current net-metering eligibility and capacity limits with MESCOM and KERC rules.
- Obtain approval before installation.
- Use approved modules and grid-tie inverters with anti-islanding protection.
- Provide earthing, lightning and surge protection, and isolation switches.
- Complete the electrical safety inspection.

Bill of materials: solar modules, grid-tie inverters, mounting structures, DC and AC cables, protection boxes, earthing kit, net meter and monitoring system.

O&M plan:

- Clean panels every 2 to 4 weeks in dry months.
- Check generation data weekly.
- Inspect wiring and structures before and after the monsoon.

Timeline:

| Milestone | Weeks |
|---|---|
| Survey and structural check | 1–2 |
| Design and quotes | 3–4 |
| Approvals | 5–8 |
| Procurement and installation | 9–12 |
| Testing and net meter | 13–14 |

Approval time can vary.

Acceptance criteria:

- Installed capacity matches the approved design.
- Safety inspection is passed.
- Monitoring works.
- Measured performance ratio is at least 75%.

### Analysis of improvements
v1 gave only general advice. v2 added location, budget and required outputs, so the answer had numbers. v3 added limits and deliverables, so the answer became comparable and ready to act on.

---
name: jp-electrical-engineer-3
description: Use when preparing for the Japanese Third-Class Chief Electrical Engineer examination — the four subjects theory, power, machines and law, subject-pass carry-over planning, the AC-circuit mathematics that blocks most beginners, working past papers with calculation checks, and laws and technical standards. Also use when writing or verifying practice questions, worked solutions or reference notes for this exam.
---

# Third-Class Chief Electrical Engineer examination

Bottom line: **first secure the mathematics of the theory subject (complex numbers, vectors, trigonometric functions), and split the plan using the subject-pass system**. For calculation problems, set up the equations yourself, get the numbers and check until they match the official answer.

## Exam structure (check in the exam centre's guide for your exam year)

| Subject | Main content |
|---|---|
| Theory | DC and AC circuits, electromagnetism, electronic circuits, electrical measurement |
| Power | generation (hydro, thermal, nuclear, renewables), substations, transmission and distribution, electrical materials |
| Machines | transformers, induction machines, synchronous machines, DC machines, power electronics, lighting, electric heating, control, information |
| Law | the Electricity Business Act and related orders, the technical standards for electrical equipment and their interpretation, facility management calculations |

- Each subject is multiple choice with **short questions (A questions) and calculation-heavy long questions (B questions)**. The pass mark is about 60 points per subject (with adjustment).
- **Subject-pass system**: passed subjects carry over for a set number of exams. The exam is held twice a year, in a written format and a CBT format.
- There are no eligibility requirements.

Primary sources: the Electrical Engineer Examination Center https://www.shiken.or.jp/ (publishes past papers and answers); laws on the e-Gov law search https://laws.e-gov.go.jp/ .

## How to study

1. **Mathematical foundation**: the polar form of complex numbers, phasors, combining trigonometric functions, logarithms (dB), simple calculus. If these are shaky, every calculation in theory, machines and power stops.
2. Give **theory** top priority. Repeat circuit equations, Thévenin, superposition and the three-phase Y-Δ transformation until you can solve them by hand.
3. For machines and power, go "principle → equivalent circuit → typical calculation". Always attach units (kW, kVA, kvar, % impedance) in calculations.
4. For law, memorise the numbers in the regulations (voltage classes, clearances, insulation resistance values and so on) as tables, and practise facility management calculations (demand factor, load factor, diversity factor, power factor correction) separately.
5. Example plan: **take the subjects in separate sittings**, such as theory + law in the first and power + machines in the second, so the study load for each sitting is realistic.

## Using past papers

- Solve official past papers one year at a time in real exam time. Keep the working for B questions.
- Recompute the same equations in a program (Python or similar) and compare with the official answers. Mistakes in setting up the equations show up.
- Numbers and article numbers in law change with amendments. Compare older years with the current text and the current interpretation of the technical standards before using them.

## When writing your own questions and explanations

- Check the answers and calculations of explanations by machine (write the equations, and the numbers must match the official answer).
- Draw the figures (circuits, vector diagrams) yourself. Do not copy figures or text from official questions.
- For points you could not check against primary sources (such as material you were refused access to), do not fill them in by guesswork; mark them "not checked".

## Pitfalls

- Mixing up **RMS and peak values**, **line and phase**, and **single-phase and three-phase** causes most calculation errors.
- Adding **% impedances** without bringing them to the same base capacity.
- In the capacitor size for power factor correction, mixing up the difference in reactive power before and after correction.
- Memorising the numbers in law "roughly". The options are made with close numbers.
- Dropping a digit in unit prefixes (k, M, m, μ).

## Self-check

- Can you solve one sitting of past papers in real exam time and score above 60 in each subject you take?
- Can you solve a calculation you got wrong to the end again the next day without looking at the explanation?
- Can you reproduce the table of legal numbers from a blank sheet?

# medcase-ai
Open-source AI-powered clinical case simulator for medical education.
# MedCase AI

An open-source, browser-based clinical case simulator for medical students.

**Live site:** https://zarlykovaziret99-dotcom.github.io/medcase-ai/

Learners review a patient presentation, choose investigations, make a diagnosis, select management, and order the clinical actions. A debrief then explains the reasoning and the underlying pathophysiology.

> **Educational use only.** MedCase AI is not a medical device and must not be used to diagnose or treat real patients. See the [Disclaimer](#disclaimer).

> **About the name.** The current version does not use artificial intelligence or a language model. Cases are pre-written and scored by fixed, transparent rules.

## Goals and objectives

The goal is to help students practise the path from a complaint to a clinical decision. The simulator aims to train learners to:

- collect key findings from history and examination;
- choose relevant investigations and avoid unnecessary or harmful ones;
- reach a diagnosis from a short differential;
- select and sequence management steps;
- connect each decision to its mechanism.

## Current features

- Seven clinical cases, one per discipline
- Four difficulty levels: Beginner, Intermediate, Advanced, Expert
- Vital signs panel based on the examination findings
- Selection of investigations, with limits that depend on difficulty
- Diagnosis, management, and action-ordering steps
- Case timer, with a time penalty on Expert
- Score out of 100: investigations (30), diagnosis (25), management (25), action order (20)
- Debrief with correct answers, reference sequence, and pathophysiology
- **My Progress** page with attempt history and per-discipline averages
- Export of results as JSON
- Responsive dark interface

Difficulty changes the investigation limit, penalties, and hints. It does not change the case itself. The interface and case content are currently in Russian, with some labels in English.

## Disciplines

| Discipline | Current case |
|---|---|
| Internal Medicine | Diabetic ketoacidosis |
| Surgery | Acute appendicitis |
| Cardiology | Inferior STEMI with right ventricular involvement |
| Neurology | Acute ischemic stroke |
| Pulmonology | Pulmonary embolism |
| Gastroenterology | Acute biliary pancreatitis |
| Emergency Medicine | Anaphylactic shock |

*This table reveals the diagnoses. Try the cases first if you want an unbiased attempt.*

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- `localStorage` for progress
- GitHub Pages for hosting

The whole application is a single `index.html` file. It needs no build step, backend, or API key.

## Getting started

**Online:** open the [live site](https://zarlykovaziret99-dotcom.github.io/medcase-ai/).

**Locally:**

```bash
git clone https://github.com/zarlykovaziret99-dotcom/medcase-ai.git
cd medcase-ai
```

Then open `index.html` in a modern browser.

**How to play:**

1. Choose a discipline and difficulty level.
2. Click **Start Clinical Case**.
3. Read the complaints, history, and examination findings.
4. Order investigations.
5. Choose a diagnosis and management plan.
6. Arrange the actions in order.
7. Finish the case and study the debrief.

Progress is stored only in your browser. Clearing site data removes it.

## Contributing

Contributions from developers, students, and clinicians are welcome.

1. [Open an issue](https://github.com/zarlykovaziret99-dotcom/medcase-ai/issues) to report a problem or propose a change.
2. Fork the repository and create a branch.
3. Make your changes and test the affected cases on desktop and mobile.
4. Open a pull request that explains what changed and why.

For medical content:

- cite a current textbook or clinical guideline, including its year;
- note where authoritative sources disagree;
- use fictional patients only, never identifiable patient data.

Cases are stored in the `CASES` array in `index.html`.

## Roadmap

The items below are **planned or under consideration, not yet implemented**.

- [ ] Medical review of existing cases by qualified clinicians
- [ ] References listed for each case
- [ ] Several cases per discipline
- [ ] Distinct case complexity for each difficulty level
- [ ] Full English and Russian localization
- [ ] Case data separated from application code
- [ ] Automated tests and accessibility review
- [ ] Branching scenarios where patient status responds to decisions

## Disclaimer

MedCase AI is intended solely for education. It does not provide medical advice, diagnosis, or treatment recommendations. The cases are simplified, have not been formally clinically validated, and may contain errors or outdated information. Always rely on current guidelines, local protocols, and qualified supervision in clinical practice.

## License

No license has been specified in this README yet. Until a `LICENSE` file is added to the repository, standard copyright applies and reuse rights are not granted by default.

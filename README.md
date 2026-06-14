# NOUN Quiz Engine

A self-contained, browser-based quiz application for National Open University of Nigeria (NOUN) course revision. No installation, no backend, no internet connection required after download — just open the HTML file and study.

---

## How It Works

Each quiz is a single `.html` file. Open it in any modern browser and it runs entirely in the browser using vanilla JavaScript. You pick how many questions you want (between 70 and 200), the engine shuffles the question bank, and you work through them one at a time.

At the end you get a full score breakdown and a review panel showing every question you got wrong or skipped — with the correct answer highlighted and an explanation underneath.

---

## Features

- **Configurable length** — choose anywhere from 70 to 200 questions per session
- **Question shuffling** — questions and answer choices are randomised on every session so you can't memorise order
- **Side paginator** — numbered buttons show your progress at a glance; colours indicate correct (green), wrong (red), skipped (indigo), and unanswered (grey)
- **Jump navigation** — click any number in the paginator to jump directly to that question
- **Instant feedback** — after selecting an answer, the correct option is highlighted and an explanation appears immediately
- **Score tracker** — live score counter in the header updates as you answer
- **Results dashboard** — final screen shows total score, correct count, wrong count, and skipped count
- **Failed questions review** — expandable panel after submission listing every wrong/skipped question with the correct answer and full explanation
- **Calculation questions** — physics and numerical questions include full working in the explanations

---

## Files

```
/
├── README.md
├── .html     # Elementary Mechanics, Heat & Properties of Matter
└── (more courses coming)
```

---

## Adding a New Course

Each course is a standalone HTML file. To create a new one:

1. Copy an existing quiz file and rename it for the new course (e.g. `MTH101_Quiz_Engine.html`)
2. Update the page title, header text, and description at the top of the file to reflect the new course
3. Replace the `baseMasterQuestionBank` array with questions for the new course

### Question format

Each entry in the question bank uses this structure:

```javascript
{
    q: "Question text here?",
    c: ["Option A", "Option B", "Option C", "Option D"],
    a: 1,           // index of the correct answer in the c array (0-based)
    e: "Explanation of why the correct answer is right, with working if it's a calculation."
}
```

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `q` | string | The question text |
| `c` | array | Exactly 4 answer choices |
| `a` | number | Index (0–3) of the correct choice in `c` |
| `e` | string | Explanation shown after answering; include full working for calculations |

### Tips for writing questions

- Aim for at least 75–80 unique questions per file so the engine can fill a 70-question session without obvious repeats
- Mix question types: definitions, conceptual understanding, and calculations
- For calculations, show the formula and full working in the explanation field so students can learn the method
- Source questions directly from the course PDF — tutor-marked assignments and self-assessment exercises are good starting points
- Keep answer choices plausible; avoid obviously wrong distractors

---

## Courses Included

| File | Course Code | Title |
|------|-------------|-------|
| `PHY101_Quiz_Engine.html` | PHY 101 | Elementary Mechanics, Heat & Properties of Matter |

---

## Browser Compatibility

Works in any modern browser: Chrome, Firefox, Edge, Safari. No plugins or extensions needed. Internet connection is only required on first load to fetch the Tailwind CSS stylesheet and the Plus Jakarta Sans font from Google Fonts.

To use fully offline, download the Tailwind CDN script locally and update the `<script src>` tag in the HTML file to point to your local copy.

---

## Project Context

Built as a revision tool for NOUN distance learning students. Questions are sourced from official NOUN course materials and structured to reflect the types of questions that appear in tutor-marked assignments and end-of-semester examinations.
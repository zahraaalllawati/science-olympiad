# Science 7 exam practice

Practice questions for a Grade 7 school science exam, written from the Student Book lessons below.

| Subject | Lessons | Pages |
|---|---|---|
| Biology | 1.1 Observing cells · 1.2 Plant and animal cells · 1.3 Specialized cells · 1.4 Diffusion in cells · 1.5 Unicellular organisms | 22–31 |
| Chemistry | 1.2 States of matter · 1.3 Density · 1.4 Melting and freezing · 1.5 Boiling · 1.6 More changes of state | 92–101 |
| Physics | 1.1 Introduction to forces · 1.2 Squashing and stretching · 1.3 Drag forces and friction · 1.4 Forces at a distance · 1.5 Balanced and unbalanced | 152–161 |

There are 560 questions worth 686 marks: 379 multiple choice, 88 typed short answers and calculations, and 93 written answers with mark schemes. The questions were written for this page. They are not copied from the book or from a real exam paper.

## How to use it

Open `index.html` in a browser. No install and no account are needed.

1. Choose **Practice** (the answer and an explanation after each question) or **Exam** (no answers until the end).
2. Choose the question types and how many questions.
3. Start a **random mix** (everything, or one subject) or **one lesson**.

Multiple-choice, missing-word and number answers are marked automatically. Longer written answers show a mark scheme: tick each point you made, one mark per tick. Progress is saved in the browser, and **Practise my mistakes** brings back the questions that were answered wrongly.

## Files

| File | What it holds |
|---|---|
| `index.html` | The page: layout, styles, diagrams and the quiz logic |
| `questions-biology.js` | Biology questions, one per line |
| `questions-chemistry.js` | Chemistry questions, one per line |
| `questions-physics.js` | Physics questions, one per line |

## Adding or changing a question

Each question is one line in a `questions-*.js` file, under its lesson (`topic("b1")` and so on):

```js
mc("Question?", ["Correct answer", "Wrong", "Wrong", "Wrong"], "Explanation.");   // options are shuffled on screen
fill("Complete the sentence: ... ______ ...", ["accepted", "answers"], "Explanation.");
num("Calculate ...", 450, "N", "Working and explanation.");
sa("Explain ...", 2, ["First marking point", "Second marking point"]);
```

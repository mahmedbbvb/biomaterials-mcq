# biomaterials-mcq

Revision quiz for **Dental Biomaterials I (PDD131)** at King Salman International University.

97 multiple-choice questions across eight topics, taken from the final-revision MCQ bank:

| Topic | Questions |
| --- | --- |
| 1 — Mechanical properties | 14 |
| 2 — Metals and metallurgy | 32 |
| 3 — Adhesion and bonding | 10 |
| 4 — Tarnish and corrosion | 10 |
| 5 — Physical properties | 7 |
| 6 — Optical properties | 6 |
| 7 — Polymers | 12 |
| 8 — Caries classes | 6 |

- Home screen listing the eight topics with how many questions each has, how far you have got, and a start / resume button.
- One question per screen: the question, then its options in the original order and lettering, then the English = Arabic vocabulary line from the PDF.
- A right answer turns green; a wrong one turns red and the correct answer is shown.
- Next / previous buttons and a visible count of where you are.
- Progress, answers and colours are saved in `localStorage` per topic, so a reload or a return to the page lands on the same question with the same colours.
- Mistakes section: every question answered wrong, with the question, the option chosen, the right answer and the vocabulary line, plus a jump back to it. Per topic and one list across all eight.
- Clear-data button with a confirmation step.
- Arabic interface labels, English question and option text. Phone first, RTL, no build step.

Static site: `index.html`, `styles.css`, `app.js`, `data.js` and one image.

## Sources

Built from `Dental-Biomaterials-PDD131-MCQ-Bank.pdf` (26 pages, final revision by Assoc. Prof. Dr. Enas Mahmoud and Assoc. Prof. Dr. Reem Ashraf, 14/12/2026).

Every question, its four options and the correct answer were extracted from the PDF text layer and then checked twice: the answer letter printed in each question's right margin, and the full answer key at the end of the file. All 97 agree on both.

Questions marked with a star in the PDF are the ones whose slide prints the question but no answer; the PDF notes that the answer used for those is the standard one for that topic. The app flags them ("من غير إجابة في السلايد") and repeats that note on the question.

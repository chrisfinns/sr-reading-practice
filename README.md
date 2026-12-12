# sr-reading-practice

An adaptive reading practice test in the style of Star Reading, for young ESL learners.
Live at https://sr-reading-practice.vercel.app

- `index.html` — the whole app (no build step)
- `questions.json` — 500 questions, levels 1.0–6.0
- `vocab.json` — vocabulary list used for the printable word list

How the level works: after every answer the level is re-estimated from all answers so far
(3-parameter IRT, Bayesian posterior mean), and the next question is picked near that estimate.
Teaching mode pitches questions about half a level below the estimate; test-day mode about 0.2 below.

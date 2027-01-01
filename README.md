# Galti: a mistake tracker for JAM Maths

**Students check a wrong answer once and move on. Galti brings each mistake back until they get it right.**

![Galti on a laptop, with example mistakes](screenshot.png)

**Try it:** https://tehriavipul-alt.github.io/galti-mistake-tracker/

## What it does
- **Add a mistake in under a minute:** topic, what went wrong, and what to do next time.
- **Revise on the right day:** each one returns after 1, 3, 7 and 14 days, and always before the exam.
- **See weak topics:** which ones cost the most, and why.
- **Keep it private:** everything stays in the student's own browser.

## Product decisions
| Choice | Why |
| --- | --- |
| No login | The first mistake should take a minute, not a sign-up |
| Five fixed reasons | Quick to tap, and they show a pattern that free text wouldn't |
| "Not yet" goes back to day 1 | Seeing a solution isn't the same as knowing it |
| Weekly count is copied by hand | It shows use without tracking anyone |

Read the [product requirements](docs/PRD.md) and the [research](docs/research.md).

## Why build another mistake tracker?
I compared five existing ones. None mentions JAM Maths topics or planning around the exam date. Galti has the JAM Maths syllabus built in, and brings every mistake back before exam day.

## Status
The first version works. It is based on desk research and hasn't been tested with students yet.

## How it's built
One HTML file with plain JavaScript. To run it, open `index.html`.

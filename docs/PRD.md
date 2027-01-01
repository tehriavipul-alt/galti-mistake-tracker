# PRD: Galti, a mistake tracker for JAM Maths

**Status:** first version built and working. It is based on desk research and has not been tested with students.

## Problem
Students preparing for IIT-JAM Maths solve hundreds of questions. When they get one wrong, they check the solution and move on. The same mistake can come back in the exam.

## User
A final-year B.Sc. student preparing for JAM Maths, mostly alone, who practises past papers and mock tests and uses a phone every day.

## Evidence so far
From [desk research](research.md), not interviews:
- Coaching guides for JAM and GATE widely recommend a mistake log with reasons.
- Learning research rates practice testing and spaced practice highly.
- Five similar apps exist. None mentions JAM Maths topics or the exam date.

## Assumptions, not yet tested
| We assume | We'd be wrong if |
| --- | --- |
| Students repeat the same kinds of mistakes | Old mistakes rarely show up again in new tests |
| Typing a short question is acceptable | People stop after adding one or two |
| Ready-made JAM topics matter | Students are happy with a general app |
| Students come back when a mistake is due | Fewer than 40% return in week 2 |

## First version
1. Add a mistake with topic, reason and a short note.
2. Bring it back after 1, 3, 7 and 14 days. "Not yet" starts it again from day 1.
3. Show weak topics, and why marks are lost.
4. Keep every revision before the exam date.
5. Copy a weekly count, without any questions in it.

## Left out on purpose
| Idea | Why not now |
| --- | --- |
| Login and cloud saving | Slows the first use. Test the idea first |
| Photos of questions | More to build. Short text may be enough |
| Solutions or an AI tutor | Students already have these. The gap is going back |
| Notifications | Need an app or a server. Worth adding if people forget to return |

## Success
**Main number:** share of students who use Galti on 2 or more days in their second week. **Target: 40%.**

Also watch the mistakes added per student, and the share of revisions marked right. **Must not get worse:** time to add a mistake, which should stay under a minute.

## Risks
- Data is saved in one browser, so clearing it loses everything. The Backup page lowers this risk but doesn't remove it.
- General apps could add JAM topics. Galti has to stay simpler and more exact for this exam.
- After the exam, this group stops. GATE or CUET-PG students could be next.

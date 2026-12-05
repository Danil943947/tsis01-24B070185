# AI-assisted review
Retrospective review of supplied source and screenshots against the requirements. Decisions below are proposed for the student's confirmation; they are not fabricated historical approvals.

| ID | Suggestion | Decision | Reason | Evidence |
|---|---|---|---|---|
| R-01 | Retain semantic section markers | accepted | Automated checker requires them | src/index.html |
| R-02 | Retain textContent for translations | accepted | Avoids injecting HTML from dictionaries | src/script.js |
| R-03 | Retain visible focus and reduced-motion CSS | accepted | Keyboard access and motion preferences | src/style.css |
| R-04 | Treat screenshots as proof of complete testing | corrected | They prove visible rendering only; run separate local checks | docs/tests.csv |
| R-05 | Add login or a database | rejected | Not required and increases risk | docs/03_design.md |

The review is AI-generated; the student must verify these decisions before submission.

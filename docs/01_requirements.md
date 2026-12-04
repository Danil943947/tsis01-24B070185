# Requirements baseline

Status: proposed baseline for student and teacher review; no implementation or approval claimed.

## Target audience
Recruiters, classmates, teachers and visitors interested in the student's background and software development work.

## User goals
Find education, learning experience, projects, activities, future plans and a safe contact method. Read the same essential content in Kazakh, Russian or English on desktop or mobile.

## Scope
An original, single-page personal portfolio with eight named sections, accessible navigation and language selection. Use semantic HTML, CSS and JavaScript. Publish the static release on InfinityFree over HTTPS. Maintain a public GitHub repository and traceable engineering evidence. The detailed requirements, eight user stories and acceptance criteria are in `requirements.csv`.

## Constraints
- Three complete language versions: kk, ru, en; UTF-8; correct HTML lang and meaningful title.
- Required data-testid markers: lang-kk, lang-ru, lang-en (and menu if the language controls are inside a mobile menu).
- Required data-section markers: intro, education, subjects, activities, projects, plans, contact, privacy.
- No horizontal scrolling at 375 px; all images have alt text; keyboard-accessible controls.
- Free InfinityFree hosting; no paid services; HTTPS only.
- Individual work, original content, truthful evidence, no private data or secrets in repository history.

## Risks
| Risk | Response |
|---|---|
| Missing personal information | Confirm facts with the student before publication; do not invent details. |
| Incomplete translation | Review all three versions and verify language switching and metadata. |
| Hosting or HTTPS issue | Check public deployment early; record actual limitations. |
| Broken responsive layout | Test 375 px and desktop widths. |
| AI-generated errors | Inspect output, perform tests and keep review evidence. |
| Deadline or supervision availability | Prioritize required features and record only actual checkpoints. |

## Exclusions
Authentication, database, backend contact forms, analytics, custom domains, paid frameworks, and private photo galleries are outside scope. Contact will use an approved professional link. Optional animations are not required.

## Backlog and iterations
| Iteration | Priority | Work items | Exit criteria |
|---|---|---|---|
| 1 | High | FR-01–FR-07, NFR-03, NFR-05, NFR-06: requirements, privacy, design, first usable prototype | Eight sections in source; facts confirmed; first prompt and output saved. |
| 2 | High | FR-08, NFR-01, NFR-02, NFR-04, NFR-07: translations, responsive design, testing, AI review, deployment | All AC mapped to tests; at least 12 executed tests; hosted site verified; actual launch evidence recorded. |

Record actual iteration changes and supervision feedback in `08_checkpoints.md`.

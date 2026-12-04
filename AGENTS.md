# Agent instructions

## Scope
Build an original, static three-language personal portfolio from the agreed requirements and design. Do not invent personal facts, completed tests, teacher approvals or AI exchanges.

## Commands
After implementation: `python3 -m http.server 8000 --directory src` for local development. Document actual testing commands in docs/04_testing.md.

## Conventions
UTF-8; semantic HTML; separate CSS and JavaScript; meaningful commits; stable requirement, story, acceptance and test IDs. Keep template paths and CSV/JSON keys unchanged. No unnecessary dependencies.

## Acceptance criteria
Follow docs/requirements.csv and the course Submission Guide. Required data-section values: intro, education, subjects, activities, projects, plans, contact, privacy. Language controls use data-testid lang-kk, lang-ru, lang-en; update html lang and metadata. No horizontal overflow at 375 px; accessible keyboard controls; all images have alt text. Verify all three languages and HTTPS deployment.

Public repository: no secrets or private data. All public hosting URLs and assets use HTTPS.

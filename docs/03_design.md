# Software design
The website is a static single page. index.html defines eight semantic sections; style.css controls visual hierarchy, grid and responsive layout; script.js holds three translation dictionaries and setLanguage updates text, accessible labels, title, description and HTML lang. Navigation uses fragment anchors. No database, backend or visitor storage is used. English is the initial language on reload.

## Decisions and trade-offs
1. Plain HTML/CSS/JS instead of a framework: smaller download and easy deployment; repeated markup and translation keys require manual maintenance.
2. Client-side dictionaries instead of separate pages: shared layout and immediate switching; JavaScript is required for non-English translations and language preference resets on reload.
3. No authentication or contact form: reduces privacy and security exposure; contact is through GitHub rather than an internal form.

## Models
Editable Mermaid files in diagrams describe the navigation, language-switch sequence and component relationships. Wireframes document the final layout retrospectively; no teacher design approval is claimed.

---
id: 4
date: 2026-12-04
tool: ChatGPT
model: not recorded for historical turn
stage: debugging
---
## Prompt summary
Explain how to organize source files and upload them to the GitHub repository.
## Exact prompt
how ?
## Complete response
Visible final answer transcribed from conversation; formatting and interactive controls rendered as plain text, attachments referenced rather than embedded.

На MacBook это делается через Finder:
1. Открой папку, в которой находятся распакованные файлы сайта.
2. Нажми Command + Shift + N — создастся новая папка.
3. Назови её src.
4. Перетащи в неё файлы index.html, style.css и script.js.
Должно получиться так:
src
  index.html
  style.css
  script.js
Затем открой GitHub, нажми Add file → Upload files и перетащи туда папку src целиком, а не отдельные файлы.
## Output used
Fixed upload path guidance
## Problems found
This is repository troubleshooting, not a runtime bug.
## Changes made
See referenced output and repository history; student evaluation pending.
## Verification sources
Conversation, source files, docs/evidence/ and docs/tests.csv.

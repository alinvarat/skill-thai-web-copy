# thai-web-copy

An agent skill for Thai text on websites, demos and sales pages.

- **Copy rules:** every line says a fact or an action a customer can picture, in words Thai owners and guests say out loud, without translated-English structures or vague praise.
- **Line-break fix:** browsers break Thai between dictionary words, so phrases split mid-line. `scripts/thai-linebreak.js` joins the words of each phrase with a word joiner (U+2060) and frees a phrase only when the block would overflow or leave a line too short.
- **Checker:** `node scripts/thai-breaks.mjs <baseUrl> <pages> [width]` lists breaks inside short Thai phrases (needs Chrome and puppeteer-core). `--seg "<text>"` shows how the browser splits a word.

Install: copy this folder into your agent's skills directory (for example `~/.claude/skills/thai-web-copy`).

License: MIT.

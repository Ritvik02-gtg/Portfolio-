# Pixel world portfolio

A one-page portfolio drawn as a living pixel-art world. Everything runs from `index.html`, with no build step and no installs.

Keep `ieee-logo.png`, `karate-logo.png`, `youth-parliament-logo.png` and `cert-pcb-design-altium.jpg` in the same folder as `index.html`, because the quest log shows them.

## See it

Double-click `index.html` to open it in your browser. Refresh after every change you make.

## Add your own stuff

Open `index.html` in VS Code or Notepad, press **Ctrl+End**, and scroll up to the line:

```
// ===== edit everything in this block to make the site yours =====
```

Everything you change is inside that block.

### Three rules
1. Keep text inside quotes: `'like this'`.
2. If the text has an apostrophe (i'm, don't), use double quotes instead: `"i'm building a drone"`.
3. Put a comma between items, like the examples already there.

### What each part does
| Part | What it is |
|---|---|
| `me` | Your name, full name, the little line in the top bar (`tag`), email, LinkedIn and GitHub links, and the one line in the dialog box. The name is the big title at the top; the full name shows on the info sheet, the LinkedIn card and the copyright line at the bottom. The LinkedIn link, the email and the GitHub link power the three cards in the say hi section (clicking the Gmail card opens the mail app and copies the address). Set any of them to '' to hide its card. Use `\u00b7` for the little dot separator. |
| `hobbies` | The labels that pop up when someone clicks a figure in the field. Set one to `null` to remove that figure. |
| `stats` | Numbers that count up. Use `null` to show `???`. A row with `anim: 'conquer'` shows the little climbing animation instead of a number. |
| `items` | Your projects. Copy a whole `{ ... },` line to add another. `sprite` can be `phone`, `palm`, `drop`, `cane`, `chip`, `ring`, `window` or `bolt`. `gem` can be `emerald`, `sapphire`, `gold` or `ruby`. `role`, `year` and `result` can be text, or `null` to show `???`. |
| `quests` | Clubs, teams and other work. `status` can be `'done'`, `'active'`, `'in progress'` or `'planned'`. `img: 'file.png'` shows a logo or screenshot (put the file next to `index.html`); leave it out to get a little pixel landscape instead. |
| `extras` | The "apart from academics" list under the quest log (heading set by `extrasTitle`). Same fields as `quests`; `status` can also be `'certified'` or `'awarded'`, and `year` can be left as `''`. |
| `certs` | Your certificates, shown when someone opens the certifications tab in the quest log. Put each image (jpg or png) next to `index.html` and add a line with `title`, `issuer`, `date` and `img`. Clicking a certificate opens it full size. |
| `sheet` | Your academics (school, what you studied, dates; newest first), pronouns (small grey text under your name) and your two-line bio. |
| `now` | Your upcoming projects. `done: true` ticks one off. |
| `gear` | The tools you use, in groups. |
| `socials` | Extra buttons under the contact cards, like a resume. For a resume, put `resume.pdf` next to `index.html` and use `url: 'resume.pdf'`. |

Example project line:

```js
{ sprite: 'ring', gem: 'sapphire', kind: 'wearable', name: 'gesture ring', text: 'a ring that turns hand movements into controls.', role: 'solo build', year: '2026', result: null, links: [{ label: 'source', url: 'https://github.com/you/ring' }] },
```

### If something breaks
If the lists below the top scene disappear, there's a typo, usually a missing comma or quote. Press **F12** and open **Console**: it shows the line number.

## Put it online (free, GitHub Pages)

1. On GitHub, create a new public repository named exactly `yourusername.github.io`.
2. Upload `index.html` and all the images (`ieee-logo.png`, `karate-logo.png`, `youth-parliament-logo.png`, `cert-pcb-design-altium.jpg` and any other certificates), plus `resume.pdf` if you have one.
3. Wait a minute or two, then open `https://yourusername.github.io`. If it isn't live, check Settings, then Pages.

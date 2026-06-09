# chnu-bachelor-thesis — Claude Code Skill

A [Claude Code](https://claude.com/claude-code) skill that encodes the **Chernivtsi
National University (ЧНУ)** methodical guidelines for a first-level **bachelor's
qualification work** (дипломна / кваліфікаційна робота бакалавра), specialties
**152 Метрологія та інформаційно-вимірювальна техніка** and
**172 Телекомунікації та радіотехніка**.

It is built on the controlling state standards:

- **ДСТУ 3008:2015** — structure and formatting of scientific/technical reports
- **ДСТУ 8302:2015** — bibliographic references

Compliance with these standards is **graded**, so the skill treats them as the final
authority whenever they conflict with generic formatting habits.

> The skill is **guidance-only**. It produces the correct Ukrainian text and markup
> and tells you the exact rule behind it — *you* apply it in your Word document.
> It will **not** open or edit `Дипломна.docx`.

## What it helps with

- **Structuring** the work — титульний аркуш, анотація, зміст, вступ,
  теоретична/експериментальна частини, висновки, додатки, and the required
  volume budgets (теоретична ≤ 30 %, експериментальна ≤ 50 %).
- **Formatting text** — поля, шрифт 14, інтервал 1,5, нумерація сторінок,
  заголовки, числа, одиниці СІ, формули, таблиці, рисунки.
- **Citations & bibliography** — in-text `[28, с.45]` style and the
  список використаної літератури per ДСТУ 8302:2015.
- **Defense prep** — plagiarism check, доповідь, рецензія, критерії оцінювання (ECTS).
- **Templates** — ready-to-fill placeholders for the title page, завдання, анотація,
  зміст, and список умовних позначень.

The thesis text is in **Ukrainian** — terms, labels, and examples (`Рис.`,
`Таблиця 2.1`, `[28, с.45]`) are kept in Ukrainian. Only Claude's explanations to you
are in English.

## Installing

The same skill works in three places. Skills **do not sync across surfaces** — install it
separately for each one you use (a claude.ai upload is not visible in Word or the API, and
vice versa).

### Claude Code (CLI / IDE)

Place this folder where Claude Code discovers skills, then restart Claude Code:

- **Personal** (all your projects): `~/.claude/skills/chnu-bachelor-thesis/`
- **Project** (this repo only): `<project>/.claude/skills/chnu-bachelor-thesis/`

```bash
# personal install (macOS/Linux)
git clone <repo-url> ~/.claude/skills/chnu-bachelor-thesis
```

```powershell
# personal install (Windows PowerShell)
git clone <repo-url> "$env:USERPROFILE\.claude\skills\chnu-bachelor-thesis"
```

The directory must contain `SKILL.md` at its root. Confirm Claude Code sees it by running
`/skills` (or checking that `chnu-bachelor-thesis` is listed).

### Browser (claude.ai)

Available on Free, Pro, Max, Team, and Enterprise plans with code execution enabled.

1. **Settings → Capabilities** — turn on **Code execution and file creation**.
   (Team/Enterprise: an org owner must first enable Skills in **Organization settings → Skills**.)
2. **Customize → Skills**.
3. Click **+ → Create skill → Upload a skill** and choose the ZIP
   (see [Packaging as a ZIP](#packaging-as-a-zip) below).
4. Toggle the skill **on**. From then on Claude applies it automatically whenever a chat
   matches its description — no need to invoke it by name.

### Microsoft Word (Claude for Word)

Available on Pro, Max, Team, and Enterprise plans.

1. Install the **Claude by Anthropic for Word** add-in from the Microsoft Marketplace
   ("Get it now"), then open Word, activate the add-in, and sign in with your Claude account.
   (Org admins can deploy it via **Microsoft 365 Admin Center → Settings → Integrated apps**.)
2. In the Claude sidebar, click the **+** button → **Skills → Upload Skills** and select the
   skill as a `.zip`, `.skill`, or `SKILL.md` file.
3. Ask in plain language (see examples below). Claude applies the skill's ДСТУ rules to
   draft, format, and redline your thesis **as tracked changes** you review before accepting,
   directly in the open `.docx`.

> Note: the Word add-in edits the document in place, so here the skill's rules guide live
> edits/redlines rather than text you copy over by hand.

### Packaging as a ZIP

For the browser and Word uploads, zip the skill **folder** (not just its files), and make the
folder name match the skill name — `chnu-bachelor-thesis` — so `SKILL.md` sits at
`chnu-bachelor-thesis/SKILL.md` inside the archive:

```powershell
# Windows PowerShell — run from the parent of the skill folder
Compress-Archive -Path .\chnu-bachelor-thesis\* -DestinationPath .\chnu-bachelor-thesis.zip
```

```bash
# macOS/Linux — run from the parent of the skill folder
zip -r chnu-bachelor-thesis.zip chnu-bachelor-thesis
```

(If your local folder is named `chnu-bachelor-skills`, rename it to `chnu-bachelor-thesis`
before zipping, or zip its contents into a `chnu-bachelor-thesis/` folder.)

## Using it

The skill activates automatically when your request matches its description — you do
not need to invoke it by name. Just ask, ideally in Ukrainian, e.g.:

- «Як оформити титульний аркуш дипломної роботи?»
- «Перевір структуру моєї роботи за вимогами ЧНУ.»
- «Оформи цю таблицю / рисунок / формулу за ДСТУ 3008.»
- «Склади список використаної літератури за ДСТУ 8302 для цих джерел: …»
- «Напиши анотацію (50–80 слів) і ключові слова.»
- «Підготуй доповідь на захист і поясни критерії оцінювання.»

Typical trigger phrases: *оформлення дипломної, як оформити, вимоги ЧНУ,
список літератури, анотація, оформити таблицю/рисунок/формулу, bachelor thesis
formatting.*

A good order to work in (matches the skill's workflow):

1. **Set page layout first** — margins, font 14, spacing 1,5 — so everything inherits
   correct formatting.
2. **Build the component order** of the work.
3. **Write and format each element** using the matching reference.
4. **Cite sources and assemble the bibliography.**
5. **Self-check** against the compliance checklist.
6. **Prepare the defense.**

## Repository layout

```
chnu-bachelor-thesis/
├── SKILL.md                          # entry point: quick rules, workflow, reference map
├── references/                       # detailed rules — read the one matching the task
│   ├── structure.md                  # required parts, order, volume %, анотація/вступ/висновки
│   ├── page-and-headings.md          # margins, font, spacing, page numbers, headings, lists
│   ├── numbers-units-signs.md        # numbers, dates, signs, abbreviations, SI units
│   ├── formulas-tables-figures.md    # formulas, tables, illustrations (worked examples)
│   ├── citations-and-bibliography.md # in-text citations + ДСТУ 8302:2015 entry catalog
│   ├── defense-review-grading.md     # integrity, plagiarism, рецензія, захист, ECTS grading
│   └── compliance-checklist.md       # consolidated pre-submission checklist
└── assets/                           # copy-into-Word templates (`____` marks a blank)
    ├── title-page.md                 # title page (Додаток А/Б)
    ├── task-form.md                  # завдання + календарний план (Додаток В)
    ├── annotation.md                 # анотація + Annotation + ключові слова (Додаток Г)
    ├── contents.md                   # ЗМІСТ skeleton (Додаток Д)
    └── abbreviations.md              # список умовних позначень (Додаток Е)
```

## Quick reference (high-frequency rules)

- **Page layout:** margins — right **1,5 см**, left **3 см**, top & bottom **2 см**;
  font **14**, line spacing **1,5**, no extra space before/after paragraphs;
  justified or left alignment. Page number not printed on the title page.
- **Numbers/signs:** digits next to units (`200 В`); no sentence starts with a digit;
  group thousands with a space (`4 376`); leading negative spelled **«мінус»**;
  never `№` before a table/figure number (`табл. 2.1`).
- **Figures:** only **«Рисунок» / «Рис.»**; caption **below**, centered;
  every figure referenced in the text.
- **Tables:** `Таблиця 2.1` (right-aligned), тематичний заголовок beneath; пороздільна numbering.
- **Citations:** numeric, square brackets — `[28]`, `[28, с.45]`, `[4; 21; 28]`,
  ranges `[6; 24-28; 32]`; bibliography numbered in first-citation order.

See `SKILL.md` and the `references/` files for the authoritative, complete rules.

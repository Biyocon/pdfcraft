# The contract between Iqra's chat and PdfCraft

For developers. The agent doesn't need this file to answer a user.

**Source:** the user's description of Iqra at `main`, commit `f0d2047` (2026-12-23), which was read from the code and not run. Iqra's code was not available here. Since then the build from this fork (0.23.1, `edc23bd`) has been merged in Iqra. Pictures and the logo came with Iqra's PR 244; those parts are read in Iqra's code at `main`, commit `b531e2a` (2026-12-24), and not run. The general path from chat to program is described in Iqra's own note on GridCraft and is not repeated here. "Seen in the code" means PdfCraft at `edc23bd`.

## Who does what

| Part | Does | Doesn't |
|---|---|---|
| Model | Answers from the text and pictures it gets; calls `foreslaa_i_pdf` and `foreslaa_logo` | Reach any PdfCraft command |
| Convex | Checks the call, stores proposals, approvals and versions | Change the page itself |
| Iqra in the user's browser | Picks the pages, shows how a logo will look, puts the approved highlights and logos in the file with `pdf-lib`, opens the new version | |
| PdfCraft | Shows the file, turns pages, opens and closes | Make the highlight or the logo |

## The tool `foreslaa_i_pdf`

```json
{
  "type": "object",
  "required": ["forslag"],
  "properties": {
    "forslag": {
      "type": "array", "maxItems": 40,
      "items": {
        "type": "object",
        "required": ["side", "citat"],
        "properties": {
          "side": { "type": "integer", "minimum": 1 },
          "citat": { "type": "string", "maxLength": 1000 },
          "kommentar": { "type": "string", "maxLength": 4000 },
          "begrundelse": { "type": "string" }
        }
      }
    }
  }
}
```

- The quote must stand on the page. Line breaks, capitals, quotation marks and hyphens may differ.
- One wrong proposal stops the whole call.
- If the quote stands more than once, the first place is highlighted.
- The skill asks for 3 to 25 words. The tool doesn't enforce it.

## The tool `foreslaa_logo`

The model only has it when the conversation has at least one picture.

```json
{
  "type": "object",
  "required": ["billede"],
  "properties": {
    "billede": { "type": "integer" },
    "placering": { "type": "string", "enum": ["venstre", "midt", "hoejre"] },
    "bredde_mm": { "type": "number" },
    "sider": { "type": "string", "enum": ["alle", "foerste"] },
    "begrundelse": { "type": "string" }
  }
}
```

- Without the optional fields: right, 40 mm, all pages. The width must be from 5 to 150 mm.
- `billede` is counted from 1 among the pictures the model got with this question, so the same picture can have another number later.
- The logo is drawn on top of the page, 28 points (about 1 cm) from the edges. The proportions are kept, and it is made smaller if the page is too narrow. Nothing on the page moves.
- The card shows the page with the logo and warns when it covers text. The user can change side, width and pages. What the user chose is stored with the approval.

## Pictures attached in the chat

- PNG and JPG. A message takes at most three files, pictures included. The browser makes a picture smaller (at most 1,568 pixels on the longest side), and the server checks the bytes again.
- The model gets the three newest pictures in the conversation, in a message with `billede`, `navn` and `sendtMedSpoergsmaalet`. A see-through picture is shown on white.
- A model that can't read pictures gets the same message without them, and with `bemaerk` saying so. It can still propose a logo.

## What the model gets

- Text from the pages around the one in front, at most 45,000 characters. If there are more pages, both the agent and the user are told.
- Pictures the user has attached in the chat, as above.
- Not included: pictures inside the PDF, contents of form fields, existing comments and the user's selection. Pages without text are reported as such.
- "side 3" in an answer becomes a button that turns to the page.

## Course of a proposal

1. The model proposes. Convex checks and stores it. The file is unchanged.
2. The user approves. Iqra puts in all the approved highlights and logos or none. A highlight has the agent's name as author.
3. The new version and the approval are stored together in Convex.
4. PdfCraft closes the old version and opens the new one on the same page.

| Situation | What happens |
|---|---|
| Password, digital signature, or the text is no longer on the page | Refused. Nothing is changed |
| Unsaved changes in PdfCraft | The highlight is stored, the old version stays open, and the user is asked to open the file again |
| Undo in PdfCraft | Doesn't remove the highlight or the logo, because the file was opened again. The user can restore the earlier version in the tab Log; it becomes the newest version |

## How the skill gets to the model

Iqra keeps a fixed copy of `SKILL.md` with its hash. A change here has no effect in Iqra before that copy is made again. This file is not copied, so what the model must know has to be in `SKILL.md`.

## Calls Iqra makes in PdfCraft

A fixed list: `docInspect({})`, `view.first_page`, `view.last_page`, `view.next_page`, `view.previous_page`, `view.next_tab` and `file.close`. The new version is opened with the message `pdfcraft:open {name, bytes}`. The six commands are seen in the code (`crates/ui-egui/src/commands.rs`). `docInspect` returns the state of the program (`ui.state`, `apps/pdfcraft-web/src/api.rs`).

## Requires an extension of Iqra (Kræver udvidelse af Iqra)

PdfCraft has its own commands for marking up: `comment.highlight` (Highlight text) and `comment.note` (Add a sticky note). The agent can't use them today.

**Tested** in the browser build at `edc23bd` (Chromium), not in Iqra: with text selected first (`ui.set` with `select-text`), `comment.highlight` highlighted that text, and one undo removed it. With a selection outside the text it still answered `ran`, but made nothing. `comment.note` only chose the tool.

Seen in the code: both choose a tool, as a click on the toolbar does, and take neither a quote nor a page (`crates/ui-egui/src/commands.rs:827`). They can't replace `foreslaa_i_pdf` as they are.

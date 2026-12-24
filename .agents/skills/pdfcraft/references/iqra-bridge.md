# The contract between Iqra's chat and PdfCraft

For developers. The agent doesn't need this file to answer a user.

**Source:** the user's description of Iqra at `main`, commit `f0d2047` (2026-12-23), which was read from the code and not run. Iqra's code was not available here. Since then the build from this fork (0.23.1, `edc23bd`) has been merged in Iqra. The general path from chat to program is described in Iqra's own note on GridCraft and is not repeated here. "Seen in the code" means PdfCraft at `edc23bd`.

## Who does what

| Part | Does | Doesn't |
|---|---|---|
| Model | Answers from the text it gets; calls `foreslaa_i_pdf` | Reach any PdfCraft command |
| Convex | Checks the call, stores proposals, approvals and versions | Change the page itself |
| Iqra in the user's browser | Picks the pages, puts the approved highlights in the file with `pdf-lib`, opens the new version | |
| PdfCraft | Shows the file, turns pages, opens and closes | Make the highlight |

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

## What the model gets

- Text from the pages around the one in front, at most 45,000 characters. If there are more pages, both the agent and the user are told.
- Not included: pictures, contents of form fields, existing comments and the user's selection. Pages without text are reported as such.
- "side 3" in an answer becomes a button that turns to the page.

## Course of a proposal

1. The model proposes. Convex checks and stores it. The file is unchanged.
2. The user approves. Iqra puts in all the highlights or none, with the agent's name as author.
3. The new version and the approval are stored together in Convex.
4. PdfCraft closes the old version and opens the new one on the same page.

| Situation | What happens |
|---|---|
| Password, digital signature, or the text is no longer on the page | Refused. Nothing is changed |
| Unsaved changes in PdfCraft | The highlight is stored, the old version stays open, and the user is asked to open the file again |
| Undo in PdfCraft | Doesn't remove the highlight, because the file was opened again. The earlier version is in Filer |

## Calls Iqra makes in PdfCraft

A fixed list: `docInspect({})`, `view.first_page`, `view.last_page`, `view.next_page`, `view.previous_page`, `view.next_tab` and `file.close`. The new version is opened with the message `pdfcraft:open {name, bytes}`. The six commands are seen in the code (`crates/ui-egui/src/commands.rs`). `docInspect` returns the state of the program (`ui.state`, `apps/pdfcraft-web/src/api.rs`).

## Requires an extension of Iqra (Kræver udvidelse af Iqra)

PdfCraft has its own commands for marking up: `comment.highlight` (Highlight text) and `comment.note` (Add a sticky note). The agent can't use them today.

**Tested** in the browser build at `edc23bd` (Chromium), not in Iqra: with text selected first (`ui.set` with `select-text`), `comment.highlight` highlighted that text, and one undo removed it. With a selection outside the text it still answered `ran`, but made nothing. `comment.note` only chose the tool.

Seen in the code: both choose a tool, as a click on the toolbar does, and take neither a quote nor a page (`crates/ui-egui/src/commands.rs:827`). They can't replace `foreslaa_i_pdf` as they are.

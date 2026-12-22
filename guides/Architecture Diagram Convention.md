# Architecture Diagram Convention

Every security review that is saved to this repo ships one architecture diagram in three forms:
an editable `.drawio`, a `.drawio.png` rendered at 2× for GitHub, and an ASCII version inside the
review markdown. The convention is the one the review pipeline already asks the model for
(`.github/scripts/sdd_reviewer.py` and `pr_reviewer.py`, section "Architecture Diagrams"), so a
diagram drawn by hand in a skill run and one produced by the GitHub Actions run look the same.

Used by [`/sdd-review`](../.claude/commands/sdd-review.md).

## What the diagram must show

1. **Trust zones as groups.** One dashed, thick-bordered group per trust boundary, titled
   `Zone N · <name>`: for example customer or untrusted input, your platform or account,
   external services and production data. Everything sits inside a zone.
2. **Components, data flows, security controls, external integrations**, each as its own box.
3. **A label on every connection** naming the protocol or mechanism: `HTTPS + HMAC`,
   `OAuth bearer (30-min token)`, `IAM task role + KMS`, `SDK service token → MCP`,
   `fine-grained PAT`, `bot token chat:write`, `stdout → log pipeline → SIEM`.
4. **Findings and conditions pinned to the component they apply to** (`F1`, `C3`), with a legend
   box listing each condition with its owner.
5. A title line with the system, the revision reviewed and the verdict, and a one-line key.

## Colours

| Meaning | Fill | Stroke |
| --- | --- | --- |
| Critical trust boundary, data at the highest sensitivity, a blocking finding | `#f8cecc` | `#b85450` |
| High-risk data flow, data at risk, telemetry that carries it | `#ffe6cc` | `#d79b00` |
| Standard component | `#dae8fc` | `#6c8ebf` |
| Security control that holds | `#d5e8d4` | `#82b366` |
| Dormant or planned (also dashed border) | `#f5f5f5` | `#999999` |

Red is for boundaries and blockers, not for everything that is bad. Orange marks where sensitive
data moves. Green is only for a control verified in code or live state.

## Files and where they go

| File | Purpose |
| --- | --- |
| `reviews/<slug>/<review-name>.drawio` | Editable source of truth |
| `reviews/<slug>/<review-name>.drawio.png` | Rendered at 2× (`-s 2`) so GitHub shows it inline |
| A `## Diagram` section in the review markdown | Embeds the PNG, links the `.drawio`, and carries the ASCII version (120 columns at most) for terminals and PR comments |

Lucidchart deployment is opt-in: add a row to `.github/lucidchart-mappings.txt` only when the
team wants the diagram in Lucid.

## How to build it

- Generate the XML from a throwaway script (`/tmp/gen_<slug>.py`) rather than by hand; keep the
  committed `.drawio` as the editable artifact and do not commit the script.
- Labels are HTML (`html=1`): use `<br>` for line breaks, never `\n`. Avoid `<x>` placeholders in
  labels, they render as empty tags; write `‹x›` or `(x)`.
- Keep a corridor of empty space between a zone and the zone its edges go to, route edges as
  orthogonal lanes through it, and pin each label to its first horizontal segment
  (edge geometry `x="-0.7"`, `y="-9"`, `relative="1"`). A label centred on a vertical lane lands on
  a box.
- Export and look before shipping:

  ```bash
  drawio -x -f png -s 2 -p 1 -o <name>.drawio.png <name>.drawio
  sips -c <h> <w> --cropOffset <y> <x> <name>.drawio.png --out /tmp/crop.png   # then view the crop
  ```

  The page index is 1-based. Check every region at 2×: overflowing text, titles wrapping onto the
  box below, and labels over boxes are invisible at 1×. Fix and re-export until the crops are clean.
- When the GitHub Actions review run already produced `sdd_review_architecture.drawio` or
  `pr_review_architecture.drawio`, start from that artifact (`gh run download <run-id> -n
  <artifact-name>`), bring it to this convention, and export it the same way.

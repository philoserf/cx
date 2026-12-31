# Print text alone

`cx` prints a table for a list, a card for one person and a line for a change. Claude Code could read all three. We had no other use for a second format. `--json` was for input.

Superseded by [ADR 0006](0006-render-plain-records.md).

## Considered Options

- **Print JSON by default.** The first proposal gave scripts structured data and left people to ask for text on every call.

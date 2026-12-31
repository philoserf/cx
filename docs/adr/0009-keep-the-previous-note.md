# Print the old note before replacing it

`cx` writes the old note to stderr before a different one takes its place. There is no undo. This leaves me the text in terminal scrollback and leaves stdout alone for whoever is reading the result. It also puts the old note in any log that captures stderr.

When all I want is to add a line, `--note-append` keeps the old text on the card. Giving both note flags is an error.

## Considered Options

- **Set it like any other string.** The original setter needed no extra read and left no copy of what it erased.
- **Let append win.** That kept the old note but quietly threw away the text given with `--note`.

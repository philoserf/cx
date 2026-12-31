# Render text and JSON from the same record

`cx` reads a person into a plain record once. The text formatter takes that record and `--format json` prints it as it stands. This replaces [ADR 0002](0002-print-text.md). Text is still the default.

The card formatter used to ask Contacts for each value as it printed it. Now I can test the layout without opening Contacts, and the test script can take an ID from JSON without depending on the wording of a confirmation. The price is that the shape of the record is now part of the interface.

## Considered Options

- **Keep text alone.** A change to one line of output was enough to leave the test script without the ID of the person it had just created.

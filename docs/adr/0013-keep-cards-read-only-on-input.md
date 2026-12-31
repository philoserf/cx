# Keep the card separate from the write format

`cx get --format json` describes the card. `--json` takes a flat set of changes. Give it the card back and it refuses it, even if only one field was edited.

The first design promised writes for addresses, social profiles and instant messages. They never worked. A street, city and postal code don't fit the label and value we take for an email. A social profile has several parts too, and `cx` has no constructor for an instant message. All three stay visible on the card.

## Considered Options

- **Ignore what we can't write.** An address used to disappear from a request without a word.
- **Take the whole card back.** Convenient for editing a dump, but it needs rules for the read-only fields and a way to write the more complicated collections.

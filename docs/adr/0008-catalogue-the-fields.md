# Describe each field once

`SCALARS` and `MULTI` give the fields in card order. The parser, help, writers and renderers consult the same rows. A repeatable field used to take edits in four places, any one of which was easy to miss.

A row has to say just what it knows. A constructor tells us we can write a collection. It says nothing about searching it. We can write a URL and don't search it. We search the full name and can't set it.

## Considered Options

- **Keep a list for each use.** Each list is short, but accepting a flag says nothing about whether its value ever reaches the card.
- **Use the JSON key to tell which collections we can write.** Only email and phone had that key. It left even URLs out of a JSON write.

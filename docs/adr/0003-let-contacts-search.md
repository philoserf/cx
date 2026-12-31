# Let Contacts find the matches

`cx search` asks Contacts for people whose first name, last name, full name or organization contains the query. I expected that to be quicker and simpler than reading the book. Searching the note could wait.

Each match still had to be read to make its row. Even after `list` could fetch a whole column at once, fetching 256 names that way from a `whose()` result took 13 seconds, worse than the loop.

Superseded by [ADR 0012](0012-search-in-javascript.md).

## Considered Options

- **Read the book and look here.** That would reach the note at the cost of reading everybody even for a miss.

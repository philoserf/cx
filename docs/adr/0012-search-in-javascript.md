# Search the book in JavaScript

`cx search` fetches the searchable columns and looks through them here. This replaces [ADR 0003](0003-let-contacts-search.md). Contacts can test a note but refuses a `whose()` test on the values in `emails`. It will happily give us everybody's email addresses in one call.

We look at the note, full name, first and last names, organization and every email and phone value. Labels stay out. Looking for `work` shouldn't find everybody with a work number. Case still doesn't count and accents still do.

A broad search fell from 55 seconds to about one on a book of 340 people. A narrow hit got a little slower. Even a miss now costs the whole read.

## Considered Options

- **Widen the old query.** Adds notes but still misses phones and emails, and leaves a separate read for each hit.
- **Try names first.** Quick for a few hits, but finding somebody by name would hide somebody else who matched by email.

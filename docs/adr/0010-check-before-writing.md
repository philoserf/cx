# Check the whole change before writing

`cx` checks the input before opening Contacts and resolves a requested group before adding the person. Once the person is in the book the writers have no more input to reject. Each change ends with a checked save.

A rejected create once left half a contact behind. We tried pushing a person without saving. Another process found the person, and quitting Contacts made the person disappear. Saving puts the change on disk. It doesn't make the preceding work atomic.

The checks have a limit. `--nte` used to report a successful update and now fails. Dates have to be real dates, but `work:))))` still passes for an email.

## Considered Options

- **Check each field as it is written.** Keeps the check beside the setter, too late to leave the person alone if the last field is bad.
- **Ignore unfamiliar input.** Tolerates extra keys, but a misspelling can look exactly like a successful write.

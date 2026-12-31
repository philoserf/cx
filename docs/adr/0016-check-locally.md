# Run the full check on the Mac

`task check` runs lint, then the selftest, then the integration suite locally. The selftest needs only the interpreter. To find out whether a note survives a write and a read, the suite needs Contacts, permission to drive it and a real address book.

The hosted check went away. A pull request no longer tells me even whether lint passed, so I have to run the gate here.

## Considered Options

- **Keep the Linux check.** It ran lint on every push and pull request but couldn't exercise Contacts.

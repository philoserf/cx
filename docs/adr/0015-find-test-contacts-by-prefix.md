# Find test contacts by the run's prefix

The tests and benchmarks give their contacts a prefix containing the process ID. On exit they search for it and delete by full ID. The final underscore keeps run 1045 from cleaning up after run 10450.

A failed cleanup can outlive the process. The integration suite also looks for names left by dead runs before it starts. That check is narrower than the search on exit, which now finds the prefix even in a real person's note. Such a match would delete that person too.

## Considered Options

- **Keep a list of IDs.** Precise once the ID is on the list. When the script failed reading a confirmation, it exited before it could register the new contact.
- **Clean up only our own run.** Leaves other runs alone, including the ones that died and will never come back.

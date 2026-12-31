# Confirm deletion with a second call

`cx delete` shows the person and exits 5. For a group it shows the name and member count. Run the command with `--force` to delete. The preview goes to stdout, so a script can read it and tell from the exit code what to do next.

JXA has no terminal prompt here. There is no memory of the first call either. A script can give `--force` on the first try and takes responsibility for the choice.

## Considered Options

- **Ask before deleting.** One invocation for a person at a terminal, but it needs a way to read the reply and a separate provision for scripts.

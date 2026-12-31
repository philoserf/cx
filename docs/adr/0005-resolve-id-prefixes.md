# Resolve contact IDs by prefix

`cx` shows eight characters of the contact ID and accepts the full ID wherever the short one works. Both go through the same case-insensitive prefix query. If two people match, `cx` lists the candidates and exits 4. Even `--force` leaves that choice to the caller.

Eight characters are easy to type. A script already has the whole ID in JSON and can spare itself the collision.

## Considered Options

- **Read each ID in turn.** The first implementation spent about ten seconds resolving a short ID before it could even change a note.
- **Cache the IDs.** Saves repeated scans but gives `cx` a file to keep in step with Contacts. One `whose()` query did away with the scan.

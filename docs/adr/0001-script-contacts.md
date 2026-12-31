# Script Contacts with JavaScript

`cx` runs one file, `cx.js`, under `osascript`. I wanted to read and write the note. The Swift version used `CNContactStore`, where that takes an entitlement Apple has to approve. Scripting Contacts takes automation permission, which I can grant myself.

The shell script follows the install symlink to find `cx.js` beside it. There is nothing to build. JXA has no module loader, so the file has grown well past the five hundred lines I expected. Even `cx selftest` lives there.

## Considered Options

- **Keep Swift.** Fast on a large book, but it left out the field I needed.
- **Call AppleScript from the shell.** The same access, with quoting and JSON left to the shell.
- **Join several files at build time.** Shorter files to work in, with a build step to keep the installed command current.

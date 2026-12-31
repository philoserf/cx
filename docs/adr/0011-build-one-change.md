# Make one change from flags and JSON

`cx` turns flags and a flat JSON object into one change keyed by Contacts property. Each collection carries its own instructions. `--email` adds an address, `--replace email` empties the list first, and an `emails` array supplies the whole list. Give both the array and the flag and the new list contains both sets of addresses.

I can add one address without knowing the rest, or supply a complete list twice without doubling it. The writers needn't know how I asked. `cx selftest` can check the whole translation without writing a contact.

## Considered Options

- **Keep the input mode beside the fields.** The old update chose a writer by mode. With `--json` it lost the repeatable flags.
- **Allow only one form per call.** The original design avoided conflicts but ruled out adding a flag to a prepared payload.
- **Give both forms one rule.** Always appending duplicates a list on replay. Always replacing can erase the other addresses when I add one.

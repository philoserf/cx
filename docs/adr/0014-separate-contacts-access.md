# Keep Contacts objects out of the helpers

`cx.js` puts the functions that work on plain values together above the Contacts access section. On the way in they decide what to write. On the way out they can match a query or lay out a card without asking Contacts another question.

That is how far `cx selftest` can go without permission. I can check what `--replace email` means there. To see whether the old addresses really went away I still have to run the integration suite.

## Considered Options

- **Group functions by subject.** That put the code that split `work:someone@example.com` beside the writers that needed a live person. I had to read each function to find out which I could test on its own.

# lexiconidex-codes

The code host for the Lexiconidex app. It is a static site (GitHub Pages) that holds **hashes only**: each file `c/<sha256-of-code>.json` says what one redeemable code is worth. The codes themselves are not stored here, and must never be committed, pasted in an issue, or printed in a build log.

Codes are made with `tools/mint/mint-codes.py` in the app repository (see `docs/CODES.md` there), then committed and pushed here. GitHub Pages serves them within a minute or two. Deleting a file revokes its code.

A file looks like `{"count":1,"item":"pack.booster.archaic","v":1}` (optionally `"expires":"YYYY-MM-DD"`).

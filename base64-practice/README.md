# Base64 encoding and decoding

The Mfano print room uses Base64 for slips and dispatch tags sent between
its terminals. Both exercises use the Linux `base64` command from GNU
coreutils and the local `labctl` scorer. Run the commands from the checkout root.

## B64-01 · Decode the pickup slip

Find the pickup code in [the saved slip](evidence/pickup-slip.b64).
Base64 can wrap across several lines. Decode the entire file.

```bash
base64 --decode base64-practice/evidence/pickup-slip.b64
```

Put the pickup code inside `MFANO{...}` and run `./labctl submit B64-01`.

## B64-02 · Encode the dispatch tag

The [dispatch log](evidence/dispatch-log.csv) stores encoded tags in its first
column. Encode the characters on the single line in
[`dispatch-tag.txt`](evidence/dispatch-tag.txt). Keep the exact
capitalization, space and slash. The line ending separates the tag from the
rest of the file. Use `printf '%s'` to send just the tag characters to
`base64`. Here is the command shape with an example tag.

```bash
printf '%s' 'Example tag' | base64
```

Find the row whose first column exactly matches your output, including any
`=` padding. Put its receipt code inside `MFANO{...}` and run
`./labctl submit B64-02`.

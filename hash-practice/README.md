# Hash identification and cracking

The Mfano computer club left five synthetic password hashes in separate drawers.
Identify each hash format and recover the matching word from `rockyou.txt`
using John the Ripper. Work from the repository root.

Use **John the Ripper Jumbo** and an uncompressed copy of `rockyou.txt`. On Kali,
these come from the `john` and `wordlists` packages. If you have only
`rockyou.txt.gz`, run `gzip -dc /usr/share/wordlists/rockyou.txt.gz > "$HOME/rockyou.txt"`
to make an uncompressed copy, then use that path below. Once both tools are
available, solving and scoring work offline.

## Identify each format

| Challenge | Evidence |
| ---------- | -------- |
| HASH-01 | [Drawer A](evidence/drawer-a.txt) |
| HASH-02 | [Drawer B](evidence/drawer-b.txt) |
| HASH-03 | [Drawer C](evidence/drawer-c.txt) |
| HASH-04 | [Drawer D](evidence/drawer-d.txt) |
| HASH-05 | [Drawer E](evidence/drawer-e.txt) |

Count the characters in the plain hex strings. For the record with dollar
signs, look at the prefix and the fields. Hex length can narrow down a
format, since different algorithms can produce digests of the same size.
This exercise uses exactly these five formats, once each. A successful
match in John confirms which format to use for the flag.

| Hash format | Clue | John `--format` | Flag prefix |
| ----------- | ---- | --------------- | ----------- |
| Raw MD5 | 32 hex characters | `raw-md5` | `md5` |
| Raw SHA-1 | 40 hex characters | `raw-sha1` | `sha1` |
| Raw SHA-256 | 64 hex characters | `raw-sha256` | `sha256` |
| Raw SHA-512 | 128 hex characters | `raw-sha512` | `sha512` |
| SHA-512-crypt | `$6$` followed by a salt and checksum | `sha512crypt` | `sha512crypt` |

## Recover a word and submit

Set `format` to the John label you identified and `evidence` to the
matching path. If John reports an unknown format, check `john --list=formats`
and make sure you have Jumbo.

```bash
wordlist=/usr/share/wordlists/rockyou.txt
state="${XDG_STATE_HOME:-$HOME/.local/state}/mfano/hash-practice"
mkdir -p "$state"

format='format-from-the-table'
evidence=hash-practice/evidence/drawer-a.txt
john --wordlist="$wordlist" --format="$format" --pot="$state/john.pot" \
  --session="$state/${evidence##*/}" "$evidence"
john --show --format="$format" --pot="$state/john.pot" "$evidence"
```

Enter `MFANO{prefix_recoveredword}` using the flag prefix from the table,
one underscore, and the recovered word exactly as shown. Use the ID that
matches the drawer you solved.

```bash
./labctl submit HASH-01
./labctl solved --track HASH
```

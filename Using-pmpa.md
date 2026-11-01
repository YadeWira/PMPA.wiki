# Using pmpa

```
pmpa a [options] FILE...     compress:  song.mp3 -> song.pmpa
pmpa x [options] FILE...     extract:   song.pmpa -> song.mp3 (the original's extension)
pmpa list FILE...            what each .pmpa holds: original size, stored size, hash
```

| switch | what it does |
|---|---|
| `-o PATH` | output name with one input; a directory if it exists or ends in `/` |
| `--output-dir=DIR` | output directory, and nothing else |
| `-f`, `--force` | replace an existing output, only with something that verified |
| `-th N`, `--threads=N` | threads; by default the processors, up to 8. Several files at once; with more threads than files, compressing a file verifies on a second thread as it writes. The `.pmpa` is the same whatever the threads |
| `--max-output=SIZE` | `x`: refuse a declared original above SIZE (`256M` by default, `K`/`M`/`G`, `0` = no limit) |
| `--keep-corrupt` | `x`: an output that does not verify stays as `NAME.corrupt` |
| `-n`, `--dry-run` | do everything but write |
| `-q`, `--quiet` | only errors |
| `--` | everything after it is a file, even if it starts with a dash |

Exit status: 0 when every file went through, 1 when any failed (each with
its line on stderr), 2 for a usage error.

## Examples

```sh
pmpa a *.mp3 --output-dir=packed      # many at once, into a directory
pmpa x packed/*.pmpa -o restored/     # and back, with their own names
pmpa list packed/*.pmpa               # sizes and hashes
pmpa a -th 2 -f big.mp2               # one big file: verify while writing
```

- `pmpa a` refuses a file with no MPEG audio frame (`not MPEG audio PMPA
  takes (no MPEG audio frames)`): PMPA is not a general compressor.
- A file the codec does not make smaller is stored as it is, 37 bytes
  more than the original plus its extension; `a` and `list` say so.
- The output keeps the original's extension as it was written
  (`Song.MP3` comes back as `Song.MP3`); when there is none to keep, the
  first frame's layer decides: `.mp1`, `.mp2` or `.mp3`.
- An existing output is only replaced with `-f`, and only by something
  that verified; links with the output's name are not followed.

Every switch and the reasons behind it:
[doc/CLI.md](https://github.com/YadeWira/PMPA/blob/main/doc/CLI.md).

# Using pmpa

```
pmpa a [options] FILE...     compress:  song.mp3 -> song.pmpa, take.mp2 -> take.pmpa
pmpa x [options] FILE...     extract:   song.pmpa -> song.mp3 (the original's extension)
pmpa list FILE...            what each .pmpa holds: original size, stored size, hash
pmpa t FILE...               test each .pmpa: extract and verify in memory, write nothing
pmpa info FILE...            the structure of each file, and what PMPA does with it
pmpa report [FILE]           a bug report (no audio, no tag contents) and a link to open an issue
pmpa bench FILE...           how fast this machine runs a and x on them
pmpa selftest                the samples inside the binary, on every SIMD path here
pmpa --version               the build, the compilers, the system and the SIMD path
```

The commands, switches and exit codes are the family's (PJA's), since
0.3.0; before it `pmpa` had `a`, `x` and `list` alone.

## Examples

```sh
pmpa a song.mp3                       # song.pmpa next to it
pmpa a *.mp3 --output-dir=packed      # many files into a folder
pmpa x packed/*.pmpa -o restored/     # back, into another folder
pmpa list packed/*.pmpa               # sizes and hashes, without extracting
pmpa t packed/*.pmpa                  # check them without writing anything
pmpa a -th 2 music/*.mp3              # at most two threads
pmpa info song.mp3                    # its streams and tags, and what PMPA does with it
pmpa a --json *.mp3 > out.jsonl       # one JSON object a file, then a summary
```

On Windows `pmpa` expands `*` and `?` itself (neither `cmd` nor PowerShell
does it for a program): `pmpa a music\*.mp3` works there too.

## Switches

| switch | what it does |
|---|---|
| `-o PATH` | output name with one input; a directory if it exists or ends in `/` |
| `--output-dir=DIR` | output directory |
| `-f`, `--force` | replace an existing output (only with something that verified) |
| `-th N`, `--threads=N` | threads; by default the processors, up to 8 |
| `--no-verify` | `a`: skip decompressing the stream before writing (faster; the hash still catches a bug at `x`) |
| `--max-output=SIZE` | `x`: refuse an original declared above SIZE (`256M` by default; `0` = no limit) |
| `--keep-corrupt` | `x`: keep an output that does not verify as `NAME.corrupt` |
| `-n`, `--dry-run` | do everything but write |
| `--no-sync` | `a`, `x`: do not wait for each output to reach the disk before it takes its name (faster; a power cut may then leave an output empty or missing) |
| `--clean-temps` | `a`, `x`: delete the temporaries an interrupted run left (only PMPA's, older than an hour, whose process is gone) |
| `-q`, `--quiet` | only errors |
| `--stats` | `a`, `x`, `t`: where each file's time went, its threads and bands, and a line for the run |
| `--json` | `a`, `x`, `t`, `info`, `list`: one JSON object a line for each file, then a summary |
| `--cpu=PATH` | the SIMD path: `plain`, `sse41` or `avx2` (every one writes the same bytes; avx2 reaches the covers' model) |
| `--` | everything after it is a file, even if it starts with a dash |

Values go with `=` or a space: `-th 4` or `--threads=4`, never `-th4`.

## What to expect

- **An existing output is never replaced without `-f`**, and links with
  the output's name are not followed.
- **With several inputs, `-o` must be a directory**, so files cannot
  overwrite each other.
- **The original's extension comes back as it was** (`Song.MP3` stays
  `Song.MP3`); when there is none to keep, the first frame's layer decides:
  `.mp1`, `.mp2` or `.mp3`.
- **A `.pmpa` is never more than 52 bytes larger than its original**: a
  file PMPA cannot shrink is stored as it is, and `a` and `list` say so.
- **A file with no MPEG audio frame is refused** (`not MPEG audio PMPA
  takes (no MPEG audio frames)`): PMPA is not a general compressor. See
  [[What PMPA handles|What-PMPA-handles]].
- **A write is whole or not there**: each output is written to a temporary
  that takes its name only once complete and on the disk; Ctrl-C deletes
  the temporaries being written.

Exit status: 0 when every file went through, 1 when any failed (each with
its own line on stderr), 2 for a usage error, 3 for a bug in PMPA (it says
so, and how to report it: [[Reporting bugs|Reporting-bugs]]), and 130, 143,
129 or 141 when Ctrl-C or a signal ended it (the files being written are
deleted first).

The full manual, with the reasons behind each choice, is
[doc/CLI.md](https://github.com/YadeWira/PMPA/blob/main/doc/CLI.md).

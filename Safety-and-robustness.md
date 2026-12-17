# Safety and robustness

PMPA's first rule: the original comes back byte for byte, or nothing is
written. This page measures what that means against the tools PMPA
follows, [packMP3](https://github.com/YadeWira/packMP3) 3.0f and
[packMP2](https://github.com/YadeWira/packMP2) 0.8, with the method PJA
and PPA used for theirs ([PJA's page](https://github.com/YadeWira/PJA/wiki/Safety-and-robustness)).

Measured on 11/11/2026 with the build that became 0.3.0, on 20 files: 14
MP3 (MPEG-1, 2 and 2.5, CBR and VBR, with and without CRC, 10 with a JPEG
cover, ID3v2.2, 2.3 and 2.4) and 6 MP2 and MP1, 16.5 KB to 1.02 MB (9 of
the MP3s cut to their first 20 to 400 KB, the cover whole). packMP3 takes
18 of them (it refuses two, "inconsistent use of int stereo") and stores 4
as they are; packMP2 takes only the 6 MP2 and MP1 files. Every tool on one
thread, 60 s at most a run, 8 GB of memory at most.

| | PMPA | packMP3 | packMP2 |
|---|---|---|---|
| single-bit flips in the compressed file (200 a file): a wrong file given back without an error | **0** of 4,000 | 1,581 of 3,600 | 0 of 1,200 |
| stores a hash of the original | **yes** (BLAKE3-128) | no | no |
| checks its output before writing it, by default | **yes** | no (`-ver`, or more than one thread) | no (only `x --verify`) |
| fuzzed inputs taken that do not come back | **0** of 948 | 58 of 810 | 159 of 261 |
| disk full: a truncated file under the output's name | **no** (an old file is kept) | no (but with `-o` an old file is lost) | yes, `c` with exit 0 |
| writes through a symbolic link at the output's name | **no** | yes | yes |
| killed while writing: a partial file under the output's name | **no** | yes | yes |
| written promise that its files keep opening | **yes** ([STABILITY](https://github.com/YadeWira/PMPA/blob/main/doc/STABILITY.md)) | within one main version | none found |

## What each row is

- **Bit flips.** 200 (place, bit) pairs a file, drawn from a seed, each
  flipped in a fresh copy of the compressed file, which is then extracted.
  PMPA refused all 4,000 with exit 1 and wrote nothing: 3,987 as a damaged
  stream, 11 by the BLAKE3 check (flips near the end of a stream), 2 in the
  `.pmpa`'s extension field. packMP3 exited 0 in all 3,600: 982 times it
  printed no error and gave a wrong file (all 800 flips in the 4 files it
  stored, 182 in 11 coded MP3s), 599 times it printed an error but left an
  empty file, 2,013 times it printed an error and left nothing; 5 flips
  crashed it (SIGSEGV). packMP2 refused 1,199 (libzpaq could not decode
  them) and gave one back right.
- **Hash.** PMPA keeps the original's size and BLAKE3-128 and checks both
  before the output takes its name; packMP3's and packMP2's formats keep
  neither.
- **Fuzzing.** 1,000 mutated MPEG files (PJA's mutator, seeded),
  compressed, extracted and compared. PMPA took 948, all came back, and
  refused 52 that no longer held MPEG audio frames. packMP3 took 810 and
  lost 58, with exit 0 and "1 ok" both ways; packMP2 took 261 of its 313
  and lost 159. No tool crashed.
- **Disk full.** A tmpfs half the output's size (in a user namespace).
  PMPA: exit 1, "No space left on device", nothing left, an old file kept.
  packMP3: exit 0 with an error printed, the output deleted (and with `-o`
  the old file with it). packMP2: `c` exits 0 with no message and a
  truncated file; `p` exits 5 with a truncated `.mp2`.
- **Symbolic links.** PMPA refuses an existing name without `-f`, and with
  it replaces the link itself, never what it points to. packMP3 writes
  through a dangling link, and through any link with `-o`; packMP2 always
  writes through.
- **Killed.** 80 SIGKILLs a tool at 20, 50 and 90% of a run and as soon as
  an output appears. PMPA never left anything under the output's name (24
  times a hidden `.pmpa-tmp-PID-N`, which the next run in that folder
  names, and `--clean-temps` deletes). packMP3 left 32 partial and 48 empty
  files; packMP2 empty files (and, its last step alone, 3 partial).
- **Promise.** [doc/STABILITY.md](https://github.com/YadeWira/PMPA/blob/main/doc/STABILITY.md):
  what a published release wrote is read by every release after it.

packMP3 **exits 0 whatever happens** (its `main` ends in `return 0`): a
script cannot tell its failures from its successes.

## Found along the way

Choosing the MP2 files showed that the others lose data on undamaged
files. Every MPEG file of the two sets PMPA is measured on (80 files, 69 of
them Layer I or II), one round trip each, nothing damaged: PMPA gave back
all 80 byte for byte; packMP3 3.0f gave back 30 of them wrong with exit 0
and "1 ok" (29 Layer II files short of their last 66 to 672 bytes, one
Layer I file with other bytes); packMP2 0.8 gave back 36 of its 69 wrong,
every step exiting 0. The [[Benchmarks]] page was corrected for it.
Their later releases fixed it: on 17/12/2026 packMP3 3.0m and packMP2
0.8.5 gave back every file of these sets they took byte for byte.

## What PMPA does not do

- **Repair.** A damaged `.pmpa` is refused, not mended: keep backups, or
  use an archiver with recovery records. `--keep-corrupt` keeps what was
  decoded, under another name.
- **Authenticate.** BLAKE3-128 catches accidents, not someone who rewrites
  the file and its hash.

## How to run it again

Everything is deterministic (seeded flips and mutations) and kept outside
the repository, on the machine it was measured on
(`/mnt/IA_LAB/agentes/pmpa/safety/`: `harness.py`, `killtest.sh`,
`full.sh`, `symlink.sh`, `rep.py`, the raw results and `RESULTS.md`, which
has every count and command).

# Reporting bugs

PMPA checks everything it writes, so a bug usually shows as a refusal, a
file stored as it is that should have shrunk, a `.pmpa` that does not
extract, or a run that ends with **"This is a bug in PMPA"**. Any of those
is worth an issue. This page says how to make one that can be acted on,
and what it does and does not send.

## The short way

```sh
pmpa report song.mp3 -o report.txt
```

That writes a plain-text report and prints a link. Open the link: it is a
[new issue](https://github.com/YadeWira/PMPA/issues/new?template=bug_report.yml)
with the report already pasted in. Add the command you ran, what it printed
and what you expected, and submit. A report too long for a link keeps its
start and its end, with a line in place of the rest (`pmpa report` says so
before the link): paste the whole `report.txt` into the issue as well.

No file to blame? `pmpa report` alone gives the part about PMPA and the
machine.

## What a report contains

- **PMPA**: version, the commit it was built from, the build date, the
  FreePascal version, the C compiler, the target, the stream version it
  writes.
- **The machine**: the system and its version, the processor's name, the
  SIMD features (SSE4.1), the path PMPA's model runs (`plain`, `sse41`),
  whether the C loops run, the path the covers' JPEG model takes, how many
  processors, how many threads.
- **The command line**, with every path cut to the file's name.
- **The file**: its size and BLAKE3-128 hash, what PMPA does with it
  (`takes it: stream version 8, ...`, `takes it: stored as is ...`,
  `refuses it: ...`), and its structure: the streams (MPEG version, layer,
  sample rate, channel mode, frames, bit rates, CRCs), the length in
  seconds, each tag with its place and length, the JPEG pictures in ID3v2
  tags, the bytes that are neither; for a `.pmpa`, the container and the
  stream inside, with its bands.

## What it does not contain

- **No audio**: not a frame's contents.
- **No tag contents**: titles, artists, comments, lyrics and pictures are
  counted in bytes and nothing else (`ID3v2 24244 B, ID3v1 0 B, APE 0 B,
  Lyrics3 0 B; contents not shown`).
- **No folders**: your user name or directory layout never appears.

Read the report before sending it: it is plain text.

## Sharing the file

Most bugs need the file itself, but only you decide that:

```sh
pmpa report --with-file song.mp3 -o report.txt
```

puts a copy of the file beside the report as `pmpa-report-song.mp3`.
GitHub does not take audio files in an issue: zip it first. If the file is
private, say so in the issue: the structure in the report is often enough,
and a maintainer may ask for a file that shows the same problem.

## Before reporting

- `pmpa selftest` compresses and extracts the samples built into the binary
  on every SIMD path the machine has (`pmpa selftest --cpu=sse41`: that
  path alone). If it fails, that alone is the bug: report it with `pmpa
  report`.
- `pmpa --cpu=plain a song.mp3` takes the plain path. A problem that goes
  away with it, and not with `--cpu=sse41`, narrows things down a lot: say
  which.
- `pmpa info song.mp3` shows what the report will say about the file.
- `pmpa t *.pmpa` checks `.pmpa` files without writing anything.

## Exit codes

| code | meaning |
|---|---|
| 0 | everything went through |
| 1 | a file failed (not taken, damaged, unreadable, unwritable) |
| 2 | the command line was wrong |
| 3 | **a bug in PMPA**: please report it |

## Speed problems

`pmpa bench song.mp3` times compressing (with and without the
verification) and extracting, with where the time goes, and prints the
machine's details: paste it into the issue. `--stats` on `a`, `x` or `t`
gives the same breakdown for a real run.

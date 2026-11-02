# Benchmarks

PMPA against the lossless MPEG audio recompressors it follows, file by
file. Measured on 01/11/2026 ([how](#how-it-was-measured)), every file
compressed, extracted and compared with the original; a file a tool does
not take counts at its own size.

## Layer III (MP3)

The 11 Layer III files of a public corpus of sample files (24.2 MB), against
[packMP3](https://github.com/YadeWira/packMP3) 3.0f:

| | packMP3 3.0f | PMPA 0.2.0 |
|---|---|---|
| size | 84.36% (it stores one of the 11 as it is) | **84.12%** |

PMPA is smaller on the set, on 8 of the 11 files one by one, and takes
every file; packMP3 is smaller on 3 of them (by 0.4 to 3.7%), and much
faster (below).

## MP3 with a cover

55 MP3 files from archive.org whose ID3v2 tag holds a JPEG cover (an
original file of each of 300 items of its netlabels, open-source audio,
LibriVox and music collections, the first MB of each): packMP3
recompresses covers with packJPG, PMPA with PJA.

| | packMP3 3.0f (`a -p`, covers on) | PMPA 0.1.0 | PMPA 0.2.0 |
|---|---|---|---|
| size | 82.49% (fails on 4) | 84.51% | **79.60%** |
| on the 51 packMP3 takes | 81.37% | 84.48% | **79.38%** |

A cover weighs more in the first MB than in a whole file: in a 5 to 10 MB
MP3 the gain is smaller.

## Layer II (MP2)

53 Layer II streams from [samples.ffmpeg.org](https://samples.ffmpeg.org)
(42.9 MB), against [packMP2](https://github.com/YadeWira/packMP2) 0.8:

| | packMP2 0.8, zstd 9 | packMP2 0.8, zpaq 5 | PMPA 0.2.0 |
|---|---|---|---|
| size | 87.07% | 76.95% (one file not taken) | **72.17%** |

And the corpus's own 13 Layer II files (7.2 MB): PMPA 78.40%.

## Layer I (MP1)

The 3 Layer I streams of samples.ffmpeg.org (1.1 MB): PMPA 51.58%. There
is no other lossless MP1 recompressor to compare with that we know of.

## Speed

Two Xeon E5-2697A v4 (64 threads), with other work running.

| | |
|---|---|
| one 6.5 MB MP3 (4 bands): compress, 1 / 2 / 4 threads | 12.1 s / 6.6 s / 3.6 s |
| the same file: extract, 1 / 2 / 4 threads | 5.2 s / 3.0 s / 1.6 s |
| packMP3 3.0f, the same file, compress | 2.0 s |
| the corpus's 24 MPEG files (31.4 MB), 8 threads: compress / extract | 19.3 s / 5.6 s |

PMPA is slower than packMP3: its models mix several contexts for every
decision. Their hot loops are in C (clang 19), and since stream 7 a file
is coded in bands of 2 MiB, at once on several threads (the cut costs
0.05 points). On the 56 Layer I and II streams from samples.ffmpeg.org, 8
threads: compress 8.5 s, extract 4.5 s. The machine had other work
running: the times are rough.

## How it was measured

- **The sets.** The corpus: every file of a public corpus of sample files
  (`fileFormatSamples`, about 36,600 files) that `file` calls MPEG audio or
  that has an MPEG audio extension: 42 files, 24 with MPEG audio (11 Layer
  III, 13 Layer II); the other 18 (databases with an `.mp3` name, and the
  like) are refused by PMPA and left out. samples.ffmpeg.org: its MPEG-1
  and MPEG-2 programs, transport streams, VCD and SVCD captures and AVI
  files with MPEG audio, the audio taken out with `ffmpeg -c copy` (the
  encoders' own frames), and its three Layer I streams; a stream labelled
  MP2 that holds AC-3 left out, and of two copies of one stream, one.
- **Every file back.** Each tool's output was decompressed and compared
  byte for byte with the original. PMPA's numbers come from
  [`scripts/measure.sh`](https://github.com/YadeWira/PMPA/blob/main/scripts/measure.sh),
  which adds up the files' sizes (it once took them from `pmpa list`'s
  output, and an awk tripped on a name with a space; the figures published
  then were corrected).
- **The commands.** packMP3: `packMP3 a -p -nc` (`-nc`: cover art kept as
  it is, as PMPA keeps it). packMP2: `packmp2 u`, then `packmp2 c -O -l 9`
  (zstd) or `packmp2 c -O --zpaq 5`. PMPA: `pmpa a -th N`, `pmpa x -th N`.

Everything measured along the way, and what was tried and dropped, is in
[doc/CODEC.md](https://github.com/YadeWira/PMPA/blob/main/doc/CODEC.md).

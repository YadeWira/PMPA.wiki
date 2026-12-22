# Benchmarks

PMPA against the lossless MPEG audio recompressors it follows, file by
file. Measured on 01/11/2026 ([how](#how-it-was-measured)), every file
compressed, extracted and compared with the original; a file a tool does
not take counts at its own size.

## Speed, 0.9.3 (22/12/2026)

The same releases and sets as in the next section, all timed in one
session on two Xeon E5-2697A v4 with other work running. Wall time, the
best of three rounds; "8 at once" is `pmpa -th 8`, the others 8 processes.
Every file extracted was compared with its original (packMP2 refuses 2 of
the 53 Layer II files):

| Layer III set | packMP3 3.0m | balrogg 1.7.4 -20 | PMPA 0.9.3 |
|---|---|---|---|
| compress, 1 thread | **9.0 s** | 20.9 s | 48.1 s |
| extract, 1 thread | **10.0 s** | 21.2 s | 22.7 s |
| compress, 8 at once | **2.7 s** | 5.6 s | 7.9 s |
| extract, 8 at once | **2.8 s** | 5.8 s | 3.8 s |

| Layer II set | packMP3 3.0m | packMP2 0.8.5 (zpaq 5) | PMPA 0.9.3 |
|---|---|---|---|
| compress, 1 thread | **34.3 s** | 162.8 s | 58.2 s |
| extract, 1 thread | 38.2 s | 161.7 s | **29.5 s** |
| compress, 8 at once | **6.7 s** | 30.7 s | 7.8 s |
| extract, 8 at once | 7.2 s | 30.3 s | **4.0 s** |

The machine was a little busier than on 17/12: the other tools, the same
binaries, took up to about 12% longer. Compare within one table, not between
days.

## 0.8.0 against the latest releases (17/12/2026)

Each tool's latest release that day: [packMP3](https://github.com/YadeWira/packMP3)
3.0m (`a`, covers recompressed; it now takes Layer I and II too),
[packMP2](https://github.com/YadeWira/packMP2) 0.8.5 (`u`, then
`c --zpaq 5`; `-O` made no difference), [balrogg](https://github.com/iczelia/balrogg)
1.7.4 (`-20`). One file at a time, each in a folder of its own, extracted
and compared with the original; a file a tool does not take, or gives back
different, counts at its own size. PMPA's rows are 0.8.0's (stream version 11;
`scripts/measure.sh`); 0.7.0 made 81.11% and 76.63% on the first two sets,
and the same on Layer I and II.

| set | files | size | packMP3 3.0m | packMP2 0.8.5 | balrogg -20 | PMPA 0.8.0 |
|---|---|---|---|---|---|---|
| Layer III (MP3), the corpus's | 11 | 24.2 MB | 84.36% | (takes none) | 81.63% | **81.18%** |
| MP3 with a cover, archive.org | 55 | 56.9 MB | 82.49% (refuses 4) | (takes none) | 81.98% | **76.74%** |
| Layer II (MP2), samples.ffmpeg.org | 53 | 42.9 MB | 80.49% | 77.14% (refuses 2) | (takes none) | **72.16%** |
| Layer I (MP1), samples.ffmpeg.org | 3 | 1.1 MB | 62.58% | 59.02% | (takes none) | **51.58%** |
| Layer II and I, the corpus's `audio/mp2` and `audio/mp1` (FFS) | 120 | 52.4 MB | 85.56% (takes 118) | 82.12% (takes 115) | 99.97% (takes 2) | **76.03%** (takes 119) |

No tool gave back a file different from the one it took: unlike packMP2
0.8 (18 of the 53 Layer II files back byte for byte) and packMP3 3.0f (29
Layer II files short of their last bytes), see [[Safety and robustness]].
The 120th file of the last set is an HTML page, which PMPA refuses.

Speed the same day, two Xeon E5-2697A v4 with other work running ("8 at
once": `pmpa -th 8`, the others 8 processes; every file compared after).
In square brackets, 0.8.1 the next day, the same bytes as 0.8.0; on one
thread the difference is within the noise of a busy machine:

| | packMP3 3.0m | balrogg -20 | PMPA 0.8.0 (0.7.0) [0.8.1, 18/12] |
|---|---|---|---|
| Layer III set, compress, 1 thread | **8.9 s** | 18.7 s | 48.9 s (56.4 s) [51.1 s] |
| Layer III set, extract, 1 thread | **9.6 s** | 18.9 s | 23.7 s (26.1 s) [21.8 s] |
| Layer III set, compress, 8 at once | **2.6 s** | 5.5 s | 16.0 s (17.2 s) [7.8 s] |
| Layer III set, extract, 8 at once | **2.8 s** | 5.6 s | 6.8 s (7.2 s) [3.9 s] |

| | packMP3 3.0m | packMP2 0.8.5 | PMPA 0.7.0 and 0.8.0 (the same Layer II code) |
|---|---|---|---|
| Layer II set, compress, 1 thread | **32.2 s** | 153.0 s | 59.0 s |
| Layer II set, extract, 1 thread | 36.1 s | 157.3 s | **29.2 s** |
| Layer II set, compress, 8 at once | **6.8 s** | 29.4 s | 8.2 s |
| Layer II set, extract, 8 at once | 7.2 s | 30.3 s | **4.1 s** |

Where PMPA 0.7.0's time went (`perf`, the cover set, one thread): 91% the Layer
III model, 9% the covers' JPEGs through PJA; and about 45% of compressing
is the check that extracts every file before it is written (packMP3 does it
only with `-ver`). PMPA is not slower per MB on MP3 with covers than on
the Layer III set (2.1 s and 2.4 s a MB, one thread): the cover set is
2.3 times as large.

## 0.6.0 against balrogg (11/12/2026)

[balrogg](https://github.com/iczelia/balrogg) 1.7.4 recompresses MP3 (and
Vorbis, Opus, modules); it takes no Layer I or II. Stream version 10 (0.6.0)
was made after it: Layer III's values before their side information, a new
model in C ([doc/CODEC.md](https://github.com/YadeWira/PMPA/blob/main/doc/CODEC.md)).
One file at a time, one thread, every file extracted and compared:

| set | PMPA 0.5.2 | balrogg -8 | balrogg -20 | PMPA 0.6.0 |
|---|---|---|---|---|
| the 11 Layer III files below (24.2 MB) | 84.12% | 82.60% | 81.63% | **81.11%** |
| the 55 MP3 with a cover below (56.9 MB) | 79.60% | 83.17% | 81.98% | **76.63%** |
| the corpus's 24 MPEG audio files (31.4 MB) | 82.81% | (takes 12) | (takes 12) | **80.49%** |
| Layer II and I, samples.ffmpeg.org (56, 43.9 MB) | 71.66% | (takes none) | (takes none) | **71.66%** |

On the Layer III set PMPA 0.6.0 is smaller on 9 of the 11 files; balrogg on
the other two (a mono file with three sample rates, and an MPEG-2.5 one).
Speed, the Layer III set, two Xeon E5-2697A v4 with other work running:

| | balrogg -20 | PMPA 0.5.2 | PMPA 0.6.0 |
|---|---|---|---|
| compress, 1 thread | **20.6 s** | 45.0 s | 69.7 s |
| extract, 1 thread | **20.9 s** | 24.8 s | 32.5 s |
| compress, 8 at once | **5.5 s** | 9.8 s | 22.9 s |
| extract, 8 at once | 5.8 s | **4.1 s** | 5.9 s |

Where 0.6.0's gain came from: the values' model (84.12% -> 81.59%), and
three parts of a frame 0.5.2 coded poorly: LAME's filler (its name and one
byte again and again, from any bit: 26 KB -> 0.4 KB on one file),
`main_data_begin` (now from where the last main data ended), and the bytes
that are not MPEG audio (orders 0 to 4 in place of order 1).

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

| | packMP2 0.8, zpaq 5 | PMPA 0.2.0 |
|---|---|---|
| size, a file that does not come back counted at its own size | 95.39% | **72.17%** |
| files given back byte for byte | 18 of 53 | **53 of 53** |
| size of what it wrote, whether it comes back or not | 76.83% (one file refused) | |

Corrected on 11/11/2026: the first version of this page gave packMP2
76.95% (zpaq 5) and 87.07% (zstd 9) and said every file had been compared.
They had not: packMP2 0.8's `u` / `c -O --zpaq 5` / `d` / `p` gives back
only 18 of the 53 byte for byte (34 differ, most short of their last 66 to
672 bytes, every step exiting 0; one is refused), and its own `x --verify`
reports the mismatch. Measured again with the round trip checked
(`/mnt/IA_LAB/agentes/pmpa/pm2re/`); the zstd figure was not measured
again.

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

## Speed against packMP3 and packMP2 (11/11/2026)

The Layer III set (11 files, 24.2 MB) and the Layer II set (53 files, 42.9
MB) above, one file at a time on one thread, then 8 at once (`pmpa -th 8`;
packMP3 and packMP2 as 8 processes, `xargs -P 8`); PMPA's build of 0.3.0's
work (`074217f` and the new command), wall time, with other work running
on the machine:

| | packMP3 3.0f, Layer III | PMPA, Layer III | packMP2 0.8 (zpaq 5), Layer II | PMPA, Layer II |
|---|---|---|---|---|
| compress, 1 thread | **8.5 s** | 44.0 s | 156.7 s | **76.9 s** |
| decompress, 1 thread | **9.6 s** | 19.3 s | 157.0 s | **40.9 s** |
| compress, 8 at once | **2.5 s** | 8.3 s | 29.7 s | **10.0 s** |
| decompress, 8 at once | **2.8 s** | 3.6 s | 31.1 s | **5.1 s** |

packMP2 was timed as `packmp2 u` then `packmp2 c --zpaq 5` (without `-O`),
and back as `packmp2 d` then `packmp2 p`. In this run that chain gave 52
of the 53 files back, but only 18 of them byte for byte (the run of 8 at
once; 8 of the files checked again gave the same count on one thread and on
8): its times are those of the work, not of a lossless round trip (see the
Layer II section above).
PMPA's files all came back byte for byte. Script and raw times:
`/mnt/IA_LAB/agentes/pmpa/speed/` on the machine where it was measured.

## Against archivers (11/11/2026; PMPA 0.9.3's columns 22/12/2026, the best of three rounds)

PMPA is the command, one `.pmpa` a file, and the same `.pmpa` files then
put in one 7-Zip archive, against the
archivers alone: 7-Zip 25.01 `a -mx9 -mmt8`, zpaq-std 2.7.2 `a -m5 -t8`
and `-m1`, and `tar | zstd -19 -T8` (zstd 1.5.7). One archive per set;
every file extracted and compared with the original. Size, then the time
to write / extract:

| set | PMPA | PMPA, then 7-Zip | 7-Zip | zpaq-std -m5 | zpaq-std -m1 | tar + zstd -19 |
|---|---|---|---|---|---|---|
| corpus: every MPEG audio file (24, 31.4 MB) | **80.54%**, 9.6 / 4.8 s | 80.55%, 11.4 / 5.0 s | 95.72%, 2.9 / 0.9 s | 93.55%, 136.7 / 140.9 s | 97.90%, 0.6 / 0.4 s | 95.44%, 6.7 / 0.0 s |
| MP3 with a cover (55, 56.9 MB) | **76.74%**, 15.2 / 6.4 s | 76.75%, 17.8 / 6.8 s | 95.01%, 5.8 / 1.4 s | 93.30%, 255.6 / 270.6 s | 96.14%, 0.7 / 0.5 s | 94.70%, 8.5 / 0.1 s |
| MP2 and MP1 from samples.ffmpeg.org (56, 43.9 MB) | 71.66%, 8.1 / 3.9 s | **68.22%**, 10.2 / 3.9 s | 87.35%, 5.1 / 1.3 s | 83.60%, 188.8 / 191.4 s | 94.12%, 0.4 / 0.2 s | 89.58%, 8.3 / 0.1 s |

The archivers save 2 to 16% of MPEG audio, PMPA 19 to 28%. 7-Zip after
PMPA gains nothing on the MP3 sets and 3.4 points on the MP2 one.
zpaq-std's `-m5` comes closest, and is the slowest by far. With PMPA's
7-Zip codec ([[Library and 7-Zip|Library-and-7-Zip]]), `-m0=PMPA -m1=LZMA2
-mx9`: 80.48%, 76.61% and 69.19%. With the zpaq-std plugin,
since 0.9.2: [[The zpaq-std plugin|The-zpaq-std-plugin]].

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
- **The commands.** On 17/12/2026: packMP3 `a` (covers recompressed, as
  PMPA does through PJA); packMP2 `u` then `c --zpaq 5`; balrogg `-20 e`.
  Before: packMP3 `a -p -nc` (`-nc`: cover art kept as it is, as PMPA
  kept it before 0.2.0). packMP2: `packmp2 u`, then `packmp2 c -O -l 9`
  (zstd) or `packmp2 c -O --zpaq 5`. PMPA: `pmpa a -th N`, `pmpa x -th N`.

Everything measured along the way, and what was tried and dropped, is in
[doc/CODEC.md](https://github.com/YadeWira/PMPA/blob/main/doc/CODEC.md).

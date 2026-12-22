# Releases

What a published release wrote is read by every release after it. Since
0.9.0 the formats are frozen: a new kind of picture or segment comes as a
new stream version, which older releases refuse cleanly
([doc/STABILITY.md](https://github.com/YadeWira/PMPA/blob/main/doc/STABILITY.md)).

## [0.9.3](https://github.com/YadeWira/PMPA/releases/tag/v0.9.3) (22/12/2026)

- **The zpaq-std plugin recommends a method for what `pmpa1` leaves**: its
  card has `fallback_ma` (`bzip3:9` first) and `fallback_m`, which zpaq-std
  uses with `-rcmd`: for MPEG audio of 63 to 64 MB, files partly in the
  archive already, and groups with no gain. A 66.50 MB MP3 takes 64.65 MB
  with `-rcmd -m1`, against 66.54 MB with `-m1`.
- `pmpa1` is the same: its stream, what it takes and its ZPAQL decoder.
- `pmpa-v0.9.3-zpaqstd.tar.gz`: the sources of the plugin, as zpaq-std
  vendors them.
- The command, libpmpa and the 7-Zip plugin: the same formats and the same
  bytes as 0.9.2.

## [0.9.2](https://github.com/YadeWira/PMPA/releases/tag/v0.9.2) (21/12/2026)

- **A plugin for [zpaq-std](https://github.com/YadeWira/zpaq-std): the codec
  `pmpa1`** (packages `pmpa-0.9.2-zpaqstd-*`). The MP3, MP2 and MP1 files of
  a zpaq archive get PMPA's model, and every block carries its decoder in
  ZPAQL, so any zpaq extracts them without the plugin (zpaq 7.15 too).
  Whole archives, against zpaq-std's `-m5`: 16 MP3 (8.69 MB) 8.33 MB ->
  7.26 MB; 27 MP2 (4.83 MB) 4.41 MB -> 3.62 MB; a folder of 12 MP3 and 51
  texts and documents (8.23 MB) 4.00 MB -> 3.65 MB.
- Its limits: each file is coded alone, so a folder of nearly equal files
  is smaller without it; cover art is not recompressed (`pmpa` and libpmpa
  do); without the plugin a zpaq extracts at about 200 to 300 KB/s.
- **`pmpa1` is frozen from this release**: its stream, what it takes and its
  ZPAQL decoder never change; a better model will be a new name
  ([doc/ZPAQSTD.md](https://github.com/YadeWira/PMPA/blob/main/doc/ZPAQSTD.md)).
- `pmpa-v0.9.2-zpaqstd.tar.gz`: the sources of the plugin, as zpaq-std
  vendors them.
- The command, libpmpa and the 7-Zip plugin: the same formats and the same
  bytes as 0.9.1.

## [0.9.1](https://github.com/YadeWira/PMPA/releases/tag/v0.9.1) (21/12/2026)

- **7-Zip and the filter: a copied MP3 is found again.** In a solid block
  the files of a folder follow one another, often with no tag between
  them, and the filter took several as one run: a file copied twice was
  coded differently at each place, and LZMA2 no longer found the copy. A
  run now ends before a file's first frame (its Xing, Info or VBRI
  header). A set of 218 MP3 with 24 copies (133.9 MB, found by PJA's
  author on encode.su): LZMA2 alone 100.7 MB, 0.9.0 + LZMA2 109.1 MB,
  0.9.1 + LZMA2 84.6 MB. The sets without copies: the same, or 0.02%
  larger.
- **Layer I and II about 5% faster** both ways (one thread, the Layer II
  set: 189 G -> 179 G cycles to compress, 96 G -> 91 G to extract): the
  counters the next decisions read are asked of the memory ahead.
- The same formats: 0.9.0 reads what 0.9.1 writes, and the reverse. A
  `.pmpa` from the command is the very one 0.9.0 wrote.

## [0.9.0](https://github.com/YadeWira/PMPA/releases/tag/v0.9.0) (20/12/2026)

- **The formats are frozen**, as PJA's and PPA's from their 0.9.0: a
  `.pmpa`, a filter stream or a 7-Zip archive written by 0.9.0, or by any
  earlier release, is read by every later one, and none of them changes
  again. Before the freeze: 19,000 damaged streams (none crashed, hung or
  gave wrong bytes), the `.pmpa` of 0.2.0, 0.3.0, 0.4.0, 0.5.2, 0.7.0 and
  0.8.2 read back byte for byte, and the documents read against the code.
- **PNG covers recompressed** (stream version 12): the PNG pictures inside
  ID3v2 tags now go through [PPA](https://github.com/YadeWira/PPA) 0.9.1,
  as the JPEG ones go through PJA. The five MP3 with a PNG cover in the
  covers' set: 4.65 MB -> 3.84 MB (-17.5%); the PNGs alone 2.34 MB ->
  1.53 MB. JPEG covers, Layer I and II and the rest: the same sizes as
  0.8.2 (one bit more per picture, its kind).
- The JPEG covers now go through the PJA PPA brings (0.9.18; 0.9.9 before),
  which writes the same streams for them and reads every one earlier
  releases hold.
- A file with a PNG cover takes PPA's memory while it is compressed: about
  170 MB on one thread for a 1 MB cover (28 MB before). Time stays about
  the same.
- `pmpa info` lists the PNG pictures (`png_pictures`); `pmpa selftest`
  carries a PNG cover sample and the `.pmpa` 0.8.2 wrote.
- 0.9.0 reads every `.pmpa` earlier releases wrote; 0.8.2 and earlier
  refuse 0.9.0's cleanly ("made by a newer PMPA").

## [0.8.2](https://github.com/YadeWira/PMPA/releases/tag/v0.8.2) (18/12/2026)

- **MP3 about 5% faster on one thread, both ways** (user cycles on the
  largest file of the Layer III set: 36.6 G -> 34.6 G to compress, 17.4 G
  -> 16.5 G to extract). Stream version 11 no longer works out the
  contexts of the six counters it left out; the arithmetic coder runs
  inside the model; rebuilding an MP3 writes each pair of values at once.
- The same bytes: a `.pmpa` from 0.8.2 is identical to 0.8.0's and
  0.8.1's. Layer I and II, the library's API and the 7-Zip plugin's
  records do not change.
- [PEA](https://github.com/YadeWira/PEA), the family's recompressor of
  executables (UPX-packed or not), joins the family table.
- Making the stream lighter still was measured and left out: one set of
  mixer weights in place of three would save about 9% of the work for
  0.41 points on the Layer III set, too close to balrogg -20's 81.63%.

## [0.8.1](https://github.com/YadeWira/PMPA/releases/tag/v0.8.1) (18/12/2026)

- **MP3 on several threads about twice as fast.** Each thread's
  FreePascal heap kept only 4 empty blocks of memory and handed the rest
  back to the system, to map them again a moment later: compressing the
  largest file on 4 threads took 824,000 page faults, now 9,000. The
  Layer III set with `-th 8`: 16.7 s -> 7.8 s to compress, 6.9 s -> 3.9 s
  to extract; every MPEG file of the corpus with `-th 8`, 18.6 s -> 9.5 s.
- A few branches fewer in the Layer III model (about 2% fewer cycles on
  one thread).
- The same bytes: a `.pmpa` from 0.8.1 is identical to 0.8.0's (stream
  version 11), so either reads the other's files. Layer I and II, the
  library's API and the 7-Zip plugin's records do not change.
- Each GitHub release now carries its notes, taken from this page.

## [0.8.0](https://github.com/YadeWira/PMPA/releases/tag/v0.8.0) (17/12/2026)

- **MP3 about 12% faster, both ways.** A new stream version, 11: Layer
  III's values are modelled with 7 of version 10's 13 counters (the other
  six were worth 0.11 points together), and the mantissa of a value of 16
  and more by one counter, with no mixing. The mixer's dot product is also
  done in SSE2. The Layer III set on one thread: 57.5 s -> 48.9 s to
  compress, 28.0 s -> 23.7 s to extract.
- The price: 0.07 points on the Layer III set (81.11% -> 81.18%, still
  smaller than balrogg -20's 81.63%), 0.11 on MP3 with covers (76.63% -> 76.74%).
  Layer I and II do not change.
- `.pmpa` files from 0.8.0 are version 11: older releases refuse them
  cleanly (`FutureVersion`). 0.8.0 reads every `.pmpa` 0.1.0 to 0.7.0
  wrote, and reads version 10 as fast as 0.7.0.
- The same in 7-Zip: the plugin's records are unchanged, but what it
  writes inside them is version 11, so a `.7z` made with the 0.8.0 plugin
  needs it (or a later one) to extract; it opens every archive 0.5 to 0.7
  wrote.
- `pmpa info` on a file PMPA does not take answers with exit 0, as it
  already did; now [CLI.md](https://github.com/YadeWira/PMPA/blob/main/doc/CLI.md)
  says so, as the family's template asks.
- Details: [doc/CODEC.md, version 11](https://github.com/YadeWira/PMPA/blob/main/doc/CODEC.md).

## [0.7.0](https://github.com/YadeWira/PMPA/releases/tag/v0.7.0) (17/12/2026)

- **The 7-Zip filter passes the bytes it does not take on uncut.** Up to
  0.6.1 it cut them into records of 256 KiB with a short header between
  them, so chained with PJA after PMPA, the JPEGs of a PDF reached PJA cut
  in two and stayed as they were. Now a run of such bytes goes out in one
  record of up to 64 MiB (record `02`). PJA 0.9.17 does the same, so the
  order of the two plugins no longer matters: 13 MP3 and a PDF of 95 JPEG
  (79.5 MB, found by maadjordan on encode.su) make 53.50 MB either way,
  where it was 57.8 MB with PMPA first and 54.2 MB with PJA first.
- A 7-Zip archive with such a record does not open with the 0.6 plugin
  ("Unsupported Method", nothing wrong given back); 0.7.0 opens every
  archive 0.5 and 0.6 wrote. An archive with no run of other bytes longer
  than 256 KiB is the very one 0.6.1 writes.
- The price: up to 64 MiB more memory in the filter, compressing and
  extracting.
- `pmpa` and its `.pmpa` files are unchanged: stream version 10, the same
  bytes as 0.6.1.

## [0.6.1](https://github.com/YadeWira/PMPA/releases/tag/v0.6.1) (16/12/2026)

- **A damaged version 10 `.pmpa` is refused at once.** In 0.6.0 a damaged
  stream could decode Huffman table 32 (there are 32, 0 to 31), and the
  release build then read past its tables: one flipped bit in an 11 KB
  `.pmpa` took 76 s and 4.5 GB of memory before it was refused. It never
  gave a wrong file back. Only 0.6.0 has it; whoever extracts `.pmpa` files
  from others should update.
- About 4.5% faster on MP3: the Huffman bits are read and written several
  at a time (the Layer III set on one thread: 69.3 s -> 66.1 s to compress,
  31.9 s -> 30.5 s to extract).
- The formats are unchanged: stream version 10, the very `.pmpa` files 0.6.0
  writes.

## [0.6.0](https://github.com/YadeWira/PMPA/releases/tag/v0.6.0) (11/12/2026)

- **Stream version 10**: Layer III's values come before what the side
  information says about them (the extent of the values first, then each
  line; `big_values`, the quads, the regions and the tables after, almost
  free), by a new model in C with direct contexts. On the Layer III set
  84.12% -> **81.11%**, on 55 MP3 with covers 79.60% -> **76.63%**, on the
  corpus 82.81% -> **80.49%**; smaller than balrogg 1.7.4 `-20` (81.63% and
  81.98%), which came first to this idea ([[Benchmarks]]).
- LAME's filler (its name, then one byte again and again, from any bit),
  `main_data_begin` and the bytes that are not MPEG audio are modelled anew.
- Slower: the Layer III set on one thread compresses in 70 s and extracts in
  33 s (0.5.2: 45 s and 25 s). Layer I and II do not change.
- What 0.1.0 to 0.5.2 wrote (versions 7, 8 and 9) is read as before;
  `pmpa selftest` now also extracts a version 9 `.pmpa` 0.5.2 wrote.

## [0.5.2](https://github.com/YadeWira/PMPA/releases/tag/v0.5.2) (11/12/2026)

- An output that is its own input is refused, even with `-f`:
  `pmpa a -f x.mp3 -o x.mp3` replaced the MP3 with its `.pmpa`, exit 0. Now
  `is the input itself`, exit 1; on Unix also a name that leads to the
  input through a link. PJA found it in its own command; checked on Windows
  too, with the same name in other case.
- The family tables by the family's template: the eight siblings, then the
  cousins.
- The formats are unchanged: stream version 9.

## [0.5.1](https://github.com/YadeWira/PMPA/releases/tag/v0.5.1) (12/11/2026)

- The covers through PJA 0.9.9 (its BLAKE3 now B3's pBLAKE3, the same
  hash): the very `.pmpa` files 0.5.0 wrote, on the 55 real covers and the
  samples of `tests/`. Still stream version 9.
- The second decode a damaged declared size needs (0.3.1, for
  `x --keep-corrupt`) is now done for `x --keep-corrupt` alone: `t`,
  `info` and libpmpa refuse such a file at once, as before, and
  `pmpa_decompress` no longer takes memory for it (PJA found the cost).

## [0.5.0](https://github.com/YadeWira/PMPA/releases/tag/v0.5.0) (12/11/2026)

- **libpmpa**: a C library (`pmpa.h`: one file in memory to a `.pmpa` and
  back, and a filter over any stream) that is, in the same file, a **7-Zip
  and 7-Zip-zstd plugin**, method `PMPA` (`03 7F 20`, the family's
  experimental share): `7z a -m0=PMPA -m1=LZMA2 music.7z music/`. The
  filter takes the runs of MPEG audio frames in a solid block, with their
  tags; on the three benchmark sets 82.83%, 79.60% and 69.19%, where 7-Zip
  alone makes 95.72%, 95.01% and 87.35% ([[Library and 7-Zip|Library-and-7-Zip]]).
- Each release now has `pmpa-VERSION-lib-PLATFORM` beside the command.
  Checked on Windows XP (32-bit 7-Zip), 7 and 10 (32 and 64-bit 7-Zip).
- The formats are unchanged: stream version 9, as 0.4.0.

## [0.4.0](https://github.com/YadeWira/PMPA/releases/tag/v0.4.0) (12/11/2026)

- The album covers go through PJA 0.9.8 (was 0.6.3), vendored unmodified:
  its fixes since 0.6.3, and `--cpu` now reaches the covers' model too
  (`plain`, `sse41`, `avx2`; every path the same bytes).
- Stream version 9: version 8's layout, but PJA 0.9.8 may write a picture's
  stream 0.6.3 cannot read (a JPEG cut short: 25,939 -> 23,410 B on the test
  sample), so 0.3.x refuses a version 9 `.pmpa` cleanly as a later version.
  On the 55 real covers of the benchmark set the bytes are the same as
  0.3.x's (79.60%). Versions 7 and 8 (0.1.0 to 0.3.1) are read as before:
  `pmpa selftest` extracts a version 8 `.pmpa` 0.3.x wrote.

## [0.3.1](https://github.com/YadeWira/PMPA/releases/tag/v0.3.1) (12/11/2026)

- `x --keep-corrupt` now keeps an output whose size is not the one the
  `.pmpa` declares (a damaged descriptor), as `NAME.corrupt`, with what the
  stream gives within `--max-output`
  ([#1](https://github.com/YadeWira/PMPA/issues/1)). Without
  `--keep-corrupt` nothing changes: rc 1, nothing written.
- The formats are unchanged: the same `.pmpa` files as 0.3.0.

## [0.3.0](https://github.com/YadeWira/PMPA/releases/tag/v0.3.0) (11/11/2026)

- The family's command (PJA's): `t`, `info`, `report` (no audio, no tag
  contents, a link that opens the issue), `bench`, `selftest` (samples
  inside the binary, on every SIMD path), a detailed `--version`;
  `--stats`, `--json`, `--cpu`, `--no-verify`; exit code 3 for a bug.
- Durable writes: each output reaches the disk before it takes its name,
  its folder after; Ctrl-C and other signals delete what is being written;
  what a killed run leaves is named by the next one (`--clean-temps`); the
  writes go on a thread of their own (`--no-sync` to skip the flush).
- The covers' PJA updated to 0.6.3 (a damaged cover no longer takes
  minutes).
- The formats are unchanged (stream version 8): the same `.pmpa` files as
  0.2.0, which reads them, as 0.3.0 reads 0.1.0's and 0.2.0's.
- New pages: [[Safety and robustness|Safety-and-robustness]],
  [[Reporting bugs|Reporting-bugs]], [[FAQ]]; `doc/STABILITY.md`.
- packMP2's figures corrected: checked, it gives back only 18 of the 53
  Layer II streams byte for byte ([[Benchmarks]]).

## [0.2.0](https://github.com/YadeWira/PMPA/releases/tag/v0.2.0) (02/11/2026)

- Album covers: the JPEG pictures inside ID3v2 tags (APIC, v2.2's PIC,
  whatever their MIME type says, unsynchronised or not) recompressed by
  the vendored PJA 0.6.2, verified; everything else in the tag stays bytes.
  On 55 MP3 files from archive.org whose cover is a JPEG (their first MB):
  79.60%, where packMP3 3.0f (covers on) makes 82.49% and 0.1.0 84.51%.
- Stream version 8. A `.pmpa` of 0.1.0 still opens (until 1.0.0 that is
  not promised).
- PNG covers stay bytes until PPA has a release; BMP and other raster
  could go through PRA, GIF and WebP through PAIA (none was seen in 300
  real MP3 files).
- The same six platforms; Windows validated again on XP SP3, 7 and 10, the
  plain (no SSE4.1) paths too.

## [0.1.0](https://github.com/YadeWira/PMPA/releases/tag/v0.1.0) (01/11/2026)

The first release: lossless recompression of MPEG audio, Layer I, II and
III, MPEG-1, 2 and 2.5, and whatever surrounds the frames (tags, junk,
frames cut short), back byte for byte.

- Layer III: the side information, scalefactors and Huffman-coded values
  modelled, `part2_3_length` derived; 84.12% on a public corpus's MP3
  files, where packMP3 3.0f makes 84.36%.
- Layer I and II: the allocation, scale factors and samples modelled;
  72.17% on 53 real MP2 streams, where packMP2 0.8 makes 95.39% (it gives back only 18 of them byte for byte; corrected 11/11/2026: this said 76.95%, unchecked).
- Bands of 2 MiB coded and decoded on several threads; the models' hot
  loops in C, the same streams as the Pascal.
- Six platforms: Linux x86-64, x86 and arm64, macOS arm64, Windows x64 and
  x86 (from XP on).

Stream version 7. Until 1.0.0 the formats may change with no promise: a
`.pmpa` made by 0.1.0 may not open in a later release (the family's rule:
they freeze at 1.0.0).

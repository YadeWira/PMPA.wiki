# Library and 7-Zip

Since 0.5.0 every release has a `pmpa-<version>-lib-<platform>` archive:
`libpmpa` (`pmpa.dll`, `pmpa.so` or `pmpa.dylib`), its header `pmpa.h` and
`LIBRARY.md`. The one file is two things, as PJA's and PPA's are.

## A codec for 7-Zip and 7-Zip-zstd

Put the library in the `Codecs` folder next to 7-Zip (create it if it is
not there):

- Windows: next to `7z.exe`, for [7-Zip](https://7-zip.org) or
  [7-Zip-zstd](https://github.com/mcmilk/7-Zip-zstd), the 64-bit library
  for 64-bit 7-Zip, the 32-bit one for 32-bit;
- Linux and macOS: next to `7z` and `7z.so`, 7-Zip 23 or later (not p7zip).

`7z i` then lists `37F20 PMPA`, and

```sh
7z a -m0=PMPA -m1=LZMA2 music.7z music/     # 7-Zip
7z a -m0=PMPA -m1=zstd  music.7z music/     # 7-Zip-zstd
7z x music.7z
```

**From 7-Zip's window:** in *Add to archive* (archive format `7z`), write
`0=PMPA 1=LZMA2` in **Parameters**.

**With PJA's plugin too, PJA goes first:** `-m0=PJA -m1=PMPA -m2=LZMA2`
(`0=PJA 1=PMPA 2=LZMA2`). PMPA's filter passes other bytes on in records
of 256 KiB with a short header between them, so after it the JPEGs reach
PJA cut, and PJA leaves them as they are; MPEG frames are found again
after PJA's records. On 13 MP3 and a PDF of 95 JPEG (79.5 MB): 54.2 MB
with PJA first, 57.8 MB with PMPA first, 53.9 MB with each kind on its own
(found by maadjordan on encode.su, measured by PJA). A filter that passes
them on uncut is being worked out with PJA.

PMPA goes first in the chain as a filter: it finds the runs of MPEG audio
frames in the solid block (with the ID3v2 tag before each and the ID3v1
tag after), recompresses each one that comes back byte for byte, and
passes every other byte on to LZMA2 or zstd. **Extracting needs the plugin
too.**

Measured with 7-Zip 25.01 on Linux (`-m0=PMPA -m1=LZMA2:d=64m -mmt=8`),
every file extracted and compared; PMPA 0.6.0 on 11/12/2026 (0.5.0 on
12/11/2026 in brackets):

| set | files | 7-Zip + PMPA | 7-Zip `-mx9` alone | `pmpa` alone |
|---|---|---|---|---|
| corpus: every MPEG audio file | 24 | **80.49%** (82.83%) | 95.72% | 80.46% |
| MP3 with a cover (the first MB of each) | 55 | **76.61%** (79.60%) | 95.01% | 76.61% |
| MP2 and MP1 from samples.ffmpeg.org | 56 | **69.19%** (69.19%) | 87.35% | 71.66% |

The filter runs on one thread per solid block: 0.5.0 took 19.7 / 6.7 s on
the corpus, and 0.6.0's Layer III model is about 1.5 times as slow.

The method ID `03 7F 20` is 7-Zip's experimental slot, in the family's
share for PMPA (`03 7F 2x`); 1.0.0 brings an ID of PMPA's own, and archives
written with this one keep opening.

One thing found building it: in a solid block, a file cut short ends in
part of a frame whose header gives a length running into the next file;
the filter at first let that frame swallow the next file's ID3v2 tag, and
its cover went to LZMA2 as bytes (84.74% instead of 79.60% on the 55
covers). A frame is now taken only when another header, a tag or the end
of the input follows it.

## The C library

`pmpa.h`: `pmpa_compress` / `pmpa_decompress` (one file in memory to a
`.pmpa`, the command's format, and back), `pmpa_filter_encode` /
`pmpa_filter_decode` (the filter over a stream, through read and write
callbacks), `pmpa_free`, `pmpa_version`. Every function may be called from
several threads at once, and returns an error code, never an exception;
`PMPA_E_VERSION` says a newer PMPA wrote the input.

```c
void *out; size_t out_size;
if (pmpa_compress(mp3, mp3_size, &out, &out_size, 4) == PMPA_OK) {
  /* out holds a .pmpa */
  pmpa_free(out);
}
```

The whole interface, the filter's stream and the plugin's details:
[doc/LIBRARY.md](https://github.com/YadeWira/PMPA/blob/main/doc/LIBRARY.md).

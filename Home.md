# PMPA

**packMediaPlayer Algorithm.** PMPA recompresses **MPEG audio** (MP1, MP2
and MP3) without loss: an MP3 shrinks by about a sixth, an MP2 by about a
quarter, and `pmpa x` gives back the original **byte for byte**. It is
written in FreePascal, with its hot loop in C, some x86-64 assembly and no
libraries, and is
tested on Linux, macOS and Windows. PMPA is the successor of
[packMP3](https://github.com/YadeWira/packMP3) and
[packMP2](https://github.com/YadeWira/packMP2): written from scratch, with
a codec and format of its own; it does not read their files.

```sh
pmpa a song.mp3          # -> song.pmpa
pmpa x song.pmpa         # -> song.mp3, the same file byte for byte
```

Nothing is written under an output's name unless it verified: `a`
decompresses its own result and compares it with the input first, and `x`
checks the size and the BLAKE3 hash the `.pmpa` carries.

What a published release wrote is read by every later one; since 0.9.0
the formats are frozen
([doc/STABILITY.md](https://github.com/YadeWira/PMPA/blob/main/doc/STABILITY.md)).

## The family

PMPA belongs to a family of recompressors that share that rule: the original
comes back byte for byte, and nothing is written unless it verified.

| Sibling | Formats | Successor of |
|---|---|---|
| [PJA](https://github.com/YadeWira/PJA) | JPEG, JPEG-LS and JPEG 2000 | [packJPG](https://github.com/YadeWira/packJPG) |
| **PMPA** | MPEG audio (MP1, MP2, MP3) | [packMP3](https://github.com/YadeWira/packMP3), [packMP2](https://github.com/YadeWira/packMP2) |
| [PRA](https://github.com/YadeWira/PRA) | raster images (PNM, BMP, TIFF, PSD, HDR, ...) | [packPNM](https://github.com/packjpg/packPNM) |
| [PPA](https://github.com/YadeWira/PPA) | the PNG family (PNG, APNG, MNG, JNG) | [packPNG](https://github.com/YadeWira/packPNG) |
| [PAIA](https://github.com/YadeWira/PAIA) | animated images (GIF, WebP, FLI/FLC, ANI, ...) | (new) |
| [POA](https://github.com/YadeWira/POA) | Ogg (Vorbis, Opus, FLAC, Speex, Theora) | (new) |
| [PDA](https://github.com/YadeWira/PDA) | documents (PDF, Office, OpenDocument, EPUB, CHM, ...) | (new) |
| [PZA](https://github.com/YadeWira/PZA) | deflate streams: zip, gzip, zlib | packZIP |
| [PEA](https://github.com/YadeWira/PEA) | executables (PE, ELF, Mach-O), UPX-packed or not | (new) |

| Cousin | What it does | Why a cousin |
|---|---|---|
| [PLZO](https://github.com/YadeWira/plzo) | LZO: a compressor (LZO1X) and a recompressor of LZO streams (lzop, kernels and initramfs, squashfs, ...) | a clean-room LZO, byte for byte with LZO 2.10; not a pack* successor |

**Latest release: [0.9.2](https://github.com/YadeWira/PMPA/releases/tag/v0.9.2)**, for Linux
(x86-64, x86, arm64), macOS (Apple silicon) and Windows (x64, and x86 from
XP on): [[Installing]]. It is slower than packMP3 (see [[Benchmarks]]).

## Pages

- [[Installing]]: the release binaries for each platform, and checking them
- [[Using pmpa|Using-pmpa]]: commands, switches, examples
- [[What PMPA handles|What-PMPA-handles]]: which files, and what goes as bytes
- [[Benchmarks]]: size and speed against packMP3, packMP2 and archivers, and how it was measured
- [[Safety and robustness|Safety-and-robustness]]: damage, fuzzing, full disks, links and kills, against packMP3 and packMP2
- [[Reporting bugs|Reporting-bugs]]: `pmpa report`, and what it does not send
- [[Library and 7-Zip|Library-and-7-Zip]]: libpmpa and the 7-Zip plugin (since 0.5.0)
- [[The zpaq-std plugin|The-zpaq-std-plugin]]: the codec `pmpa1`
- [[Platforms]]: what is built and tested where
- [[Building]]: from source, and running the tests
- [[Source layout|Source-layout]] and [[FreePascal pitfalls|FreePascal-pitfalls]]: for contributors
- [[How it works|How-it-works]]: a short tour, with links to the full notes
- [[Releases]]: what each version changed
- [[FAQ]]

The repository's own documents go deeper:
[CLI.md](https://github.com/YadeWira/PMPA/blob/main/doc/CLI.md) (the
command), [CODEC.md](https://github.com/YadeWira/PMPA/blob/main/doc/CODEC.md)
(the codec, everything measured and tried),
[FORMAT.md](https://github.com/YadeWira/PMPA/blob/main/doc/FORMAT.md) (the
`.pmpa` file),
[STABILITY.md](https://github.com/YadeWira/PMPA/blob/main/doc/STABILITY.md)
(what does not change) and
[POLICY.md](https://github.com/YadeWira/PMPA/blob/main/doc/POLICY.md).

Its container, arithmetic coder, BLAKE3 and context-mixing pieces come
from [PJA](https://github.com/YadeWira/PJA).

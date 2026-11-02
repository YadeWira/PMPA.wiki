# Releases

Until 1.0.0 the formats (the `.pmpa` and its stream) may change from one
release to the next: keep the originals, or the release that made a
`.pmpa`. From 1.0.0 on, what is published is read for ever.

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
  72.17% on 53 real MP2 streams, where packMP2 0.8 makes 76.95% at best.
- Bands of 2 MiB coded and decoded on several threads; the models' hot
  loops in C, the same streams as the Pascal.
- Six platforms: Linux x86-64, x86 and arm64, macOS arm64, Windows x64 and
  x86 (from XP on).

Stream version 7. Until 1.0.0 the formats may change with no promise: a
`.pmpa` made by 0.1.0 may not open in a later release (the family's rule:
they freeze at 1.0.0).

# Releases

Until 1.0.0 the formats (the `.pmpa` and its stream) may change from one
release to the next: keep the originals, or the release that made a
`.pmpa`. From 1.0.0 on, what is published is read for ever.

## Next (on main, not released)

- Album covers: the JPEG pictures of ID3v2 tags recompressed by the
  vendored PJA 0.6.2 (stream version 8); PNG ones stay bytes until PPA has
  a release.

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

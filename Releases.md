# Releases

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

Stream version 7. (Versions 1 to 6 were never released; the decoder still
reads them, and the tests make sure it does.)

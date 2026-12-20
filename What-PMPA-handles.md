# What PMPA handles

PMPA takes any file with MPEG audio frames in it, and gives back every
byte of it, whatever is around the frames.

## The frames

- **Layer III** (MP3): MPEG-1, MPEG-2 and MPEG-2.5; every block type
  (long, short, mixed, start, stop); stereo, joint stereo, dual channel,
  mono; with or without CRC; CBR, VBR, ABR and free format;
  the bit reservoir across frames. A granule's Huffman-coded values are
  decoded and modelled; bits some encoders leave after the last value are
  kept as they are.
- **Layer II** (MP2): MPEG-1 with ISO's four allocation tables (three of
  them met in the test files: the fourth is for 32 kHz at 48 kbit/s a
  channel or less) and MPEG-2 at the lower sample rates; the joint stereo bound; with or without CRC; free
  format. A grouped code word above what its levels allow (some encoders
  write them) is kept as it is.
- **Layer I** (MP1): MPEG-1 and MPEG-2.

Measured on 01/11/2026: every Layer III granule of the test sets (208,426)
and every Layer I and II frame but one (99,598 of 99,599: the one left is
cut short in a transport stream) is read and written back bit for bit,
and every CRC matches.

## Around the frames

Kept, and coded as bytes:

- ID3v2 tags (anywhere, one or several), ID3v1, APE and Lyrics3 v2 at
  the end; since 0.2.0 the JPEG pictures inside ID3v2 tags (album covers)
  are recompressed by PJA, whatever their MIME type says and unsynchronised
  or not; since 0.9.0 the PNG ones too, by PPA; other pictures (GIF, BMP,
  WebP: none were found in real MP3s) stay bytes;
- padding, junk before, between and after the frames, a container's
  header, a frame the file cuts short;
- several streams one after the other (other sample rates, other layers).

A frame is only taken as one when it is part of a run of frames, so a sync
word inside other data stays bytes. A frame whose fields cannot be read
(they do not fit in it) is coded as bytes too; the file still comes back.

## Not taken

A file with no MPEG audio frame at all: `a` refuses it, and writes
nothing. MPEG audio inside another container (a video's soundtrack, a
`.wav` with MPEG audio) is taken when the frames can be found in it; the
rest of the container goes as bytes, without a model of its own.

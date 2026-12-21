# The zpaq-std plugin

Since 0.9.2 PMPA ships as a codec plugin for
[zpaq-std](https://github.com/YadeWira/zpaq-std), as
[PJA](https://github.com/YadeWira/PJA/wiki/The-zpaq-std-plugin), PPA and POA
do. Its codec, **`pmpa1`**, gives the MP3, MP2 and MP1 files inside a zpaq
archive PMPA's compression, and any zpaq can still extract them: each block
carries a ZPAQL decoder that rebuilds the original byte for byte, tags and
all.

## Use

Copy the library of the `pmpa-<version>-zpaqstd-<platform>` package
(`pmpa.so`, `pmpa.dll`, `pmpa32.dll` for a 32-bit zpaq-std on Windows,
`pmpa.dylib`) to the `codecs` folder next to zpaq-std's binary. Then:

```
zpaq-std a music.zpaq music/ -sae:pmpa:pmpa1    # normal
zpaq-std a music.zpaq music/ -sat:pmpa:pmpa1    # every block decoded twice before it is written
zpaq-std x music.zpaq                           # with or without the plugin
```

With `pmpa32.dll` write `pmpa32` for the first `pmpa` (`-sae:pmpa32:pmpa1`),
or rename the file to `pmpa.dll`.

Files are found by their content, not by their name; the ones it does not
take go as `-m` says.

## What it saves

Whole archives in bytes, zpaq-std 2.24.0:

| set | size | -m5 | pmpa1, -m5 |
|---|---|---|---|
| 16 MP3 | 8,686,919 | 8,332,999 | 7,262,612 |
| 27 MP2 | 4,833,409 | 4,408,955 | 3,616,501 |
| 12 MP3 among 51 texts and documents | 8,227,164 | 3,999,626 | 3,649,505 |

With the plugin, MP3 goes at about 2 to 3 MB/s both ways; without it a zpaq
extracts at about 200 to 300 KB/s. Each file is coded alone, so a folder of
nearly equal files is smaller without `pmpa1`, and cover art is not
recompressed (`pmpa` and libpmpa do that).

`pmpa1` is frozen: its stream and its decoder never change, and a better
model will have a new name. Details, limits and how to build it:
[doc/ZPAQSTD.md](https://github.com/YadeWira/PMPA/blob/main/doc/ZPAQSTD.md).

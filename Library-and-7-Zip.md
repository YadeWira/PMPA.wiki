# Library and 7-Zip

**Not there yet.** PMPA will ship `libpmpa`, as
[PJA](https://github.com/YadeWira/PJA/wiki/Library-and-7-Zip) and PPA do:
a C library (`pmpa.h`) that is, in the same file, a codec for
[7-Zip](https://7-zip.org) and
[7-Zip-zstd](https://github.com/mcmilk/7-Zip-zstd), so that

```sh
7z a -m0=PMPA -m1=LZMA2 music.7z music/
```

recompresses the MPEG audio of the solid block and passes every other byte
on.

Its methods will take 7-Zip's experimental IDs `03 7F 20` to `03 7F 2F`,
the family's share for PMPA, until PMPA has an ID of its own (that is what
1.0.0 brings); archives written with the experimental ones keep opening.

Until then: `pmpa a` the files, then archive the `.pmpa` files with any
archiver; [[Benchmarks]] measures it.

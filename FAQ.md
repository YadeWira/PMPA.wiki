# FAQ

**Is it really lossless?**
Yes, to the byte, not just the audio. `pmpa x` gives back the very file you
compressed, tags, pictures, junk and all. `pmpa a` checks it before
writing, and `pmpa x` checks the size and a BLAKE3 hash before writing.

**Can I open a `.pmpa` made on another computer?**
Yes. The streams are the same bytes on Linux, macOS and Windows, 32 or 64
bits, with or without assembly or the C loops, with any number of threads;
CI compares them on all six platforms.

**What if a file is not MPEG audio?**
`pmpa a` refuses a file with no MPEG audio frame, and says so: PMPA is not
a general compressor. Inside an MPEG audio file, whatever is not a frame or
a tag PMPA understands goes through as bytes. A file that would not get
smaller is stored as it is: a `.pmpa` is never more than 52 bytes larger
than its original.

**What about MP3s inside a video, or AAC?**
MPEG audio inside another container is taken when its frames can be found
in it, the rest of the container going as bytes; a container that cuts the
frames into small pieces leaves little for PMPA to model. AAC and other
codecs are not MPEG audio Layer I, II or III. See
[[What PMPA handles|What-PMPA-handles]].

**What happens with a damaged `.pmpa`?**
`pmpa x` refuses it and writes nothing. With `--keep-corrupt` it keeps what
it decoded as `NAME.corrupt`.

**How many threads does it use?**
All processors, up to 8, unless you pass `-th N`. Several files run at
once; a big file is also split into bands of 2 MiB, each on its own thread.

**Does it read packMP3's `.pm3` or packMP2's files?**
No. PMPA is their successor, but with a codec and format of its own; keep
packMP3 or packMP2 to extract old files. They are also the yardsticks PMPA
is measured against ([[Benchmarks]]).

**Will a `.pmpa` I make today open in later releases?**
Yes: what a published release wrote is read by every later one. The
formats are frozen since 0.9.0; an older release may still not read what a
newer one writes with a new stream version, and says so
([doc/STABILITY.md](https://github.com/YadeWira/PMPA/blob/main/doc/STABILITY.md)).

**Something went wrong. How do I report it?**
`pmpa report FILE -o report.txt` writes a report without audio or tag
contents and prints a link that opens the issue filled in
([[Reporting bugs|Reporting-bugs]]).

**Does it encrypt?**
No. Use a tool made for that.

**macOS says the program cannot be opened.**
The binaries are not signed: run `xattr -d com.apple.quarantine pmpa` once
([[Installing]]).

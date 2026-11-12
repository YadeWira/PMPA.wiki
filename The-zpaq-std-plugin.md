# The zpaq-std plugin

**Not there yet.** PMPA will ship as a codec plugin for
[zpaq-std](https://github.com/YadeWira/zpaq-std), as
[PJA](https://github.com/YadeWira/PJA/wiki/The-zpaq-std-plugin) and PPA
do, so that MP3, MP2 and MP1 files inside a zpaq archive get PMPA's
compression with `-sa`, and any zpaq can still extract them.

What it will be, by the family's rules:

- a `.so`/`.dll` for zpaq-std's `codecs/` folder, for the same six
  platforms as the command, its sources as zpaq-std vendors them
  (`VENDOR.md`);
- detection by content, not by name;
- each block carries a ZPAQL decoder (at most 64 KB of PCOMP) that rebuilds
  the original byte for byte, tags and all, so any zpaq extracts it;
- codec names with a version while the format changes (`pmpa1`, ...), never
  ending in z, o or 8; once published, a name keeps its stream and its
  ZPAQL decoder forever ([doc/STABILITY.md](https://github.com/YadeWira/PMPA/blob/main/doc/STABILITY.md)).

Until then, a zpaq archive of MP3s can be made smaller by compressing them
with `pmpa` first, at the cost of needing `pmpa` to get them back; see
[[Benchmarks]] for what that saves.

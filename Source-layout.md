# Source layout

| | |
|---|---|
| `pas/pmpampeg.pas` | the MPEG audio parser: frame headers, runs of frames, tags; a file cut into segments that tile it |
| `pas/pmpal3.pas` | Layer III: side information read and written bit for bit, CRC, the bit reservoir, scalefactor layouts, band tables |
| `pas/pmpahuff.pas`, `pas/pmpahuff.inc` | Layer III's Huffman-coded values decoded and coded again; the ISO tables |
| `pas/pmpal12.pas` | Layer I and II: a frame's fields read and written bit for bit; the allocation tables |
| `pas/pmpaarith.pas` | the binary arithmetic coder (from PJA) |
| `pas/pmpamodel.pas` | counters, the logistic mixer (SSE4.1 assembly, chosen at run time) and the APM (from PJA) |
| `pas/pmpacodec.pas` | the compressed stream, every version, verified when compressing (on a second thread when there is one) |
| `pas/pmpal3c.c`, `pas/pmpac.pas`, `pas/build_c.sh` | the models' hot loops in C, Layer III's values and Layer I and II's samples (the same streams as the Pascal), their Pascal side, and their build |
| `pas/pmpablake3.pas` | BLAKE3, checked against the official implementation (from PJA) |
| `pas/pmpaformat.pas`, `pas/pmpalimits.pas` | the `.pmpa` file: header, size, hash, extension |
| `pas/pmpapack.pas` | codec and format together, in the order that makes it safe |
| `pas/pmpafs.pas` | writing the output: no links followed, a temporary that takes its name once whole and on the disk, the signals that delete what is being written, the leftovers of a killed run (from PJA) |
| `pas/pmpacli.pas` | the `pmpa` command (from PJA): the files on the threads, the committer that writes beside the work |
| `pas/pmpathread.pas`, `pas/pmpastage.pas`, `pas/pmpacpu.pas` | threads joined without a nap, where a file's time goes (`--stats`), the processors (from PJA) |
| `pas/pmpainfo.pas`, `pas/pmpainfompeg.pas`, `pas/pmpainfopmpa.pas` | `info`, `report` and `--json`: a description as a tree, its providers for MPEG audio and for the `.pmpa` |
| `pas/pmpasysinfo.pas`, `pas/pmpareport.pas`, `pas/pmpabench.pas`, `pas/pmpaselftest.pas`, `pas/pmpaselftest.inc` | `--version` and `--cpu`, `report`, `bench`, `selftest` and its samples (from PJA) |
| `pas/pmpaid3.pas` | the JPEG and PNG pictures of ID3v2 tags, and how their bytes are in the file |
| `pas/lib/` | libpmpa (since 0.5.0): `pmpalib.pas` (the library and its exports), `pmpafilter.c` (the filter over a stream), `pmpa7z.c` (7-Zip's interfaces), `pmpa.h`, `test_lib.c`, `build.sh` |
| `vendor/ppa/` | PPA 0.9.1, unmodified (since 0.9.0): the covers' PNG codec, with the deflate libraries it brings and its PJA 0.9.18 (`vendor/ppa/vendor/pja`), the covers' JPEG codec (its JPEG 2000 units come along, unused) |
| `pas/tests/` | the tests (`cli.sh` the command from the outside), and tools: `gen_selftest` (writes `pmpaselftest.inc`), `scan_mpeg` (how a file is cut), `bitcosts` (where the stream's bits go, built with `-dPMPA_COSTS`) |
| `scripts/` | `mksamples.py` (the test samples), `measure.sh` (how the numbers are measured), `fpc-i386.sh` (the 32-bit compiler CI uses) |
| `doc/` | `CODEC.md` (how the codec works, what was measured and tried), `FORMAT.md`, `STABILITY.md`, `POLICY.md`, `CLI.md` |

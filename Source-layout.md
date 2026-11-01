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
| `pas/pmpafs.pas` | writing the output: no links followed, no half-written files, nothing unverified under its name |
| `pas/pmpacli.pas` | the `pmpa` command |
| `pas/tests/` | the tests, and tools: `scan_mpeg` (how a file is cut), `bitcosts` (where the stream's bits go, built with `-dPMPA_COSTS`) |
| `scripts/` | `mksamples.py` (the test samples), `measure.sh` (how the numbers are measured), `fpc-i386.sh` (the 32-bit compiler CI uses) |
| `doc/` | `CODEC.md` (how the codec works, what was measured and tried), `FORMAT.md`, `POLICY.md`, `CLI.md` |

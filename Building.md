# Building

It needs FreePascal 3.2 (and Python 3 for the tests' source guards).

```sh
git clone https://github.com/YadeWira/PMPA.git
cd PMPA
fpc -O3 -dPMPA_FAST -Fupas -Fipas -FUbuild -opmpa pas/pmpacli.pas   # the command
./run_tests.sh                                                       # every test
```

`-dPMPA_FAST` turns off range and overflow checks in the models and the
coder, where they cost most. A build without it is the checked reference;
the test suite demands that both write the same streams. On x86-64 the
mixer uses SSE4.1 assembly when the processor has it; `PMPA_NOASM=1` takes
the Pascal path, and the suite checks that both write the same streams.

## Tests

`./run_tests.sh` runs, layer by layer, each with its own minimum number of
cases (one that runs none is not green):

- BLAKE3 against the official vectors, and the arithmetic coder;
- the MPEG parser: every possible header, runs, tags, junk;
- Layer III: every frame's side information and every granule's values
  read and written back, the CRCs, the bit reservoir;
- Layer I and II: every frame's fields read and written back, the CRCs;
- the codec: every sample there and back, every earlier stream version
  still read, damaged streams, verifying on a second thread;
- the `.pmpa` file: every format error, in the writer and the reader;
- safe output writing, and the command from the outside (round trips,
  existing outputs, links, damage, threads: 20 runs with 8 threads).

The samples in `tests/` are all synthetic, made by
[`scripts/mksamples.py`](https://github.com/YadeWira/PMPA/blob/main/scripts/mksamples.py)
from generated tones and noise (lame, twolame, ffmpeg's encoders, and
Layer I written by the script), so their license is PMPA's.

CI runs it on every push on six platforms (Linux x86-64, x86 and arm64,
macOS arm64, Windows x64 and x86), and checks that every platform writes
the very same `.pmpa` files.

[[FreePascal pitfalls|FreePascal-pitfalls]] lists the traps found along the way.

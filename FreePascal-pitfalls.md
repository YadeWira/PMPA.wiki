# FreePascal pitfalls

Traps found while writing PMPA, on top of
[PJA's](https://github.com/YadeWira/PJA/wiki/FreePascal-pitfalls), which
all apply here too.

- **On i386, `Int64` cannot be a `for` variable**, and the error only shows
  when compiling for 32 bits: it broke CI's linux-x86 and windows-x86 jobs
  once. Loops over byte positions are `while` loops. Before pushing, the
  32-bit check runs locally (`scripts/fpc-i386.sh` installs the compiler).
- **Pascal is case-insensitive, and that bit four times:** a parameter
  `length` hid the function `Length`; a local array `slen` hid the constant
  `SLEN`; a parameter `f` clashed with a nested procedure `F`; a program
  named `costs` with a variable `Costs`. The compiler caught those by luck
  (the types did not match); `pas/collisions.py` stops the build on the
  ones it can see (it caught a field `version` against the format's
  `VERSION`, and a table `KINDS` against a field `kinds`).
- **Tables built on first use race between threads.** The Huffman decoding
  trees were built the first time a granule was decoded: two threads
  extracting at once raced on them, an access violation only now and then.
  Everything shared is built in the unit's `initialization`, before any
  thread; `pas/tests/cli.sh` runs `a` and `x` with 8 threads 20 times,
  which fails every time with the old code.
- **`TThread.WaitFor` waits in steps of 100 ms** in FreePascal 3.2 (PRA
  measured it): the verifier thread is a bare `BeginThread` /
  `WaitForThreadTerminate`.
- **A test program that starts threads needs `cthreads` in its `uses`**
  on Unix, or the thread does not start.
- **`Cardinal` arithmetic with `{$Q+}` raises on the wrap a hash or a
  random number generator wants**: multiply in `QWord` and mask.

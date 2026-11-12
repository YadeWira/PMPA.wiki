# Platforms

| OS | Architectures | State |
|---|---|---|
| Linux | x86-64 | built and tested in CI, the full suite included; developed here |
| Linux | AArch64 | built and tested in CI; streams byte-identical to x86-64 |
| Linux | x86 (32-bit) | built and tested in CI; streams byte-identical to x86-64 |
| macOS | arm64 (Apple silicon) | built and tested in CI; streams byte-identical to x86-64 |
| Windows (7 and later) | x86-64 | built and tested in CI; also validated in Windows 10 and Windows 7 VMs |
| Windows (XP and later) | x86 | built and tested in CI; also validated in Windows 10, Windows 7 and Windows XP SP3 VMs |

On every platform CI builds the command (its C part with that platform's
compiler: clang, or MinGW-w64 gcc on Windows x86), runs every layer's
tests, checks that the C and the Pascal write the same streams, runs `pmpa
selftest` (the samples inside the binary, on every SIMD path), takes every
sample of the repository through `pmpa a` and `pmpa x`, and compares the
SHA-256 of the `.pmpa` files across all six (`.github/test.sh`): a `.pmpa`
made on one decodes on any other. The x86-64 builds use the mixer's SSE4.1
assembly where the processor has it, the others its Pascal version, which
the suite holds to the same streams.

The 32-bit x86 builds use nothing newer than the i686 in their C (no SSE2):
the Windows x86 one runs on XP's machines. The Windows validation (before
0.1.0, on 01/11/2026): every sample compressed on Windows XP SP3, 7 and 10
gave the very `.pmpa` files Linux gives, each came back byte for byte, and a
4.3 MB file in bands on 4 threads too; the Windows x86 build imports nothing
XP's `kernel32.dll` does not have.

Every [release](https://github.com/YadeWira/PMPA/releases/latest) carries,
for each of the six, the command (`pmpa-VERSION-PLATFORM`), built and
checked by CI on that platform (`.github/workflows/release.yml`), with
`SHA256SUMS`.

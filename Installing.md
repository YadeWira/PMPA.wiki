# Installing

Every [release](https://github.com/YadeWira/PMPA/releases/latest) carries
the `pmpa` command for six platforms, each built and tested by CI on that
platform:

| platform | archive | notes |
|---|---|---|
| Linux x86-64 | `pmpa-VERSION-linux-x86_64.tar.gz` | glibc 2.34 or later |
| Linux x86 (32-bit) | `pmpa-VERSION-linux-x86.tar.gz` | glibc 2.34 or later |
| Linux arm64 | `pmpa-VERSION-linux-arm64.tar.gz` | glibc 2.34 or later |
| macOS arm64 (Apple silicon) | `pmpa-VERSION-macos-arm64.tar.gz` | not signed, see below |
| Windows x64 | `pmpa-VERSION-windows-x64.zip` | Windows 7 and later |
| Windows x86 (32-bit) | `pmpa-VERSION-windows-x86.zip` | Windows XP and later, any i686 processor |

Since 0.5.0 each platform also has `pmpa-VERSION-lib-PLATFORM`: libpmpa
(`pmpa.so`, `pmpa.dll`, `pmpa.dylib`), its header and `LIBRARY.md`, which
is also the 7-Zip plugin ([[Library and 7-Zip|Library-and-7-Zip]]).

Each archive holds `pmpa` (`pmpa.exe` on Windows), the README, the license,
NOTICE and the command's manual (`CLI.md`). Unpack it and put `pmpa`
somewhere on your `PATH`; there is nothing else to install. Then

```sh
pmpa selftest
```

compresses and extracts the samples built into the binary on every SIMD
path your processor has: it should end with `checks passed`. If not,
that is a bug: [[Reporting bugs|Reporting-bugs]].

## Checking the download

`SHA256SUMS`, in the same release, has the checksum of every file:

```sh
sha256sum -c --ignore-missing SHA256SUMS      # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS  # macOS
```

On Windows, `Get-FileHash pmpa-VERSION-windows-x64.zip` in PowerShell (or
`certutil -hashfile FILE SHA256` in `cmd`) and compare by eye.

## macOS

The binaries are not signed, so Gatekeeper stops the first run. After
unpacking:

```sh
xattr -d com.apple.quarantine pmpa
```

## Other platforms

Anything FreePascal 3.2 and a C compiler target should build; see
[[Building]]. The streams are the same bytes on every platform: a `.pmpa`
made on one opens on any other.

<p align="center"><img src=".github/header.svg" alt="blood-termstream: Strip ANSI escapes and keep a bounded scrollback, with no I/O" width="100%"></p>

# blood-termstream

[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-termstream.svg)](https://bloodpkg.org/pkg/msalexms/blood-termstream/)

[![CI](https://github.com/msalexms/blood-termstream/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-termstream/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-termstream?color=d3202f)](https://github.com/msalexms/blood-termstream/releases) ![Blood 0.0.23](https://img.shields.io/badge/Blood-0.0.23-d3202f) ![Platforms: Windows and Linux](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)

**Tools for the byte stream of a terminal, for Blood.**

For programs that run commands in a terminal and need to read what came out: plain text without escape sequences, a scrollback of fixed size that can be read in increments, and the texts that programs copy to the clipboard. Pure code: no dependencies and no I/O.

Requires Blood 0.0.23. With Blood 0.0.19, use [`v0.5.0`](https://github.com/msalexms/blood-termstream/tree/v0.5.0). Blood is pre-alpha, so expect this library to change with it.

## Features

- `strip_ansi` turns terminal output into plain text, also from unfinished or broken sequences.
- `OutputRing` keeps the last bytes of a stream and numbers them, so a reader can ask for what is new.
- Reads that are cut short do not split a UTF-8 character.
- `ClipboardReader` picks up OSC 52 copies from a stream that arrives in pieces.
- `EchoFilter` hides the wrapper of an automated command from what is painted.
- `whole_lines` says how much of a stream can be written to a file line by line.

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "termstream", source: .Git { url: "https://github.com/msalexms/blood-termstream", tag: "v0.5.1" } }
]
```

Then run `blood pkg lock`.

## Quick start

Strip colours from a line and keep a stream in a ring:

```blood
namespace app

pub fn main() -> u8 {
    provide { std.sys.Host } {
        // Colours and CRLF go away: "ok\n".
        say(termstream.strip_ansi(std.bytes.of_str("\x1b[32mok\x1b[0m\r\n")))

        let ring = termstream.OutputRing.new(1048576)
        let _ = ring.push(std.bytes.of_str("hello"))
        let slice = ring.read_since(0, 4096, true)
        say("${slice.text}, next read from ${slice.next_seq}\n")
    }
    0
}

fn say(text: str) needs { std.sys.Stdio } {
    let _ = try { std.sys.Stdio.write_out(std.bytes.of_str(text))?; true } catch { _ => false }
}
```

## Guide

**Reading incrementally.** `push` returns the sequence number after the new bytes. `read_since(seq, max_bytes, strip)` returns an `OutputSlice`: `text`, `raw_len`, `from_seq`, `next_seq` (pass it to the next read), `dropped` (older bytes were already gone) and `truncated` (there is more). The capacity is at least 1024 bytes.

**Clipboard.** Feed `ClipboardReader` the stream as it arrives; each call returns the texts that programs asked to copy. It accepts up to 8 MiB of base64 per copy.

**Echo filter.** `EchoFilter.new(command, token, now_ms)` expects the command's output between a line containing `__AMS_S_<token>__` and one starting `__AMS_E_<token>__:`. In place of the wrapper it paints the command as if typed. You pass the time in; if the start marker has not arrived after 3 s or 256 KiB, the held bytes are shown as they came.

## API

| Item | What it does |
| --- | --- |
| `strip_ansi(bytes)` | Removes CSI, OSC, DCS and control characters; turns CRLF into LF |
| `whole_lines(bytes)` | Length of the leading part that is whole lines |
| `OutputRing.new(capacity)` | A bounded ring of bytes |
| `push`, `read_since`, `tail_text`, `bytes_since` | Add bytes; read text or raw bytes back |
| `base_seq`, `current_seq` | Oldest byte kept, and bytes seen so far |
| `ClipboardReader.new()`, `feed` | The texts copied with OSC 52 |
| `EchoFilter.new`, `feed`, `pending` | Filter the wrapper; `feed` returns true when done |

## Platforms

Windows and Linux. The code makes no system calls; CI runs the tests on Linux.

## Standards

`ClipboardReader` follows xterm's OSC 52. It only copies: a program that asks for the contents of the
clipboard gets no answer, and invalid data is ignored instead of clearing it.

`strip_ansi` follows ECMA-48 for the shape of control sequences and
[xterm](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html) for unfinished ones. It removes
sequences without obeying them: text a program moved around with the cursor comes out in the order
it was sent. The one exception is moving to the first column of a row (CUP, HVP, CNL, CPL), which ends
the line, because ConPTY sends that where a program printed a newline.

## Limits

- It is not a terminal emulator: there is no screen or cursor.
- `EchoFilter` is for streams that arrive in order (SSH), not for ConPTY, which repaints with cursor moves.

## Development

```sh
blood test
```

## Related

- [blood-console](https://github.com/msalexms/blood-console): raw mode, size and keys of the terminal your program runs in.
- [blood-sessionwatch](https://github.com/msalexms/blood-sessionwatch): tell when a command in a session finished.
- [blood-ssh](https://github.com/msalexms/blood-ssh): an SSH 2 client, whose output is such a stream.

## Licence

MIT, see [LICENSE](LICENSE).

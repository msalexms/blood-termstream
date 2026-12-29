# Changelog

## 0.5.2

For Blood 0.0.26. It does the same as 0.5.1, which is the one for Blood 0.0.23.

## 0.5.1

For Blood 0.0.23. It does the same as 0.5.0, which is the one for Blood 0.0.19.

## 0.5.0

- `ClipboardReader`: what programs ask the terminal to copy with OSC 52.

## 0.4.0

- `strip_ansi` ends the line when the cursor goes to the first column of a row. ConPTY sends that
  instead of a newline, so on Windows the last line of a command came out stuck to the prompt.
- `whole_lines`: how much of a stream can be written down already, line by line.

## 0.3.0

Read against ECMA-48 and xterm's control sequences:

- CAN, SUB and ESC cut a sequence short, as in a terminal. Before, a title never closed hid the
  rest of the text.
- Sequences with several intermediate bytes, and 8-bit controls, leave nothing behind.
- Controls inside a sequence, such as a newline, still count.

## 0.2.0

- `OutputRing.bytes_since`: the raw bytes from an offset, for readers that decode the stream themselves.

## 0.1.0

First version, extracted from the Blood port of ams-term.

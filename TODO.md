# TODO

## Reopening: Rattish as a defined language (lexical grammar first)

> Noted 2026-10-04 from work on [gitrecon](https://github.com/Sarverott/gitrecon), where RAT
> scripts are already *written* (`gitrecon.text.rat`) but nothing can *read* them back.
> Decision there: the grammar of Rattish belongs to this project, not to gitrecon. gitrecon
> waits for it (not expected before gitrecon's foundations are done, around its v0.20.0).

### Why

The README's "basic assumptions" are already a complete lexical definition - they only exist
as prose and as separate implementations (`export/implementations`, `export/interpreters`).
One written grammar would be the single source every implementation, test and tool agrees with.

### The idea

- [ ] Write the lexical grammar of a RAT file as a file in this repository (e.g.
      `grammar/rattish.lark`, Lark syntax, or EBNF next to it). From the README:
  - a line = one **command char** + one **string argument** up to the end of the line;
  - command chars: single ASCII characters in `0x21-0x2F`, `0x3A-0x40`, `0x5B-0x5F`, `0x7B-0x7E`;
  - a line starting with anything else (space, letter, digit) is a **comment**;
  - the argument is everything after the first char - no quoting, no escapes (decide: is that
    still true? what about an argument that must contain an end of line?).
- [ ] A table of commands per namespace (BASIC, ...) as data - char, name, what the argument
      means, which mode it needs (`#strmode`, `#intmode`) - generated from, or checked
      against, `docs/command-list`.
- [ ] A second layer above the lexical one: which sequences of commands are meaningful
      (sections `@name`, variables `$name`, modes, calls `.name`, pipes `!name`).
- [ ] A conformance set: small `.rat` files with the expected token list and the expected
      behaviour, which every interpreter (C++, JS, Python, ...) must pass.
- [ ] A reference reader built only from the grammar (parse -> list of `(command, argument,
      line)`), to prove the grammar is enough.
- [ ] Decide the open points the grammar makes visible: encoding (ASCII only? UTF-8
      arguments?), line endings (LF / CRLF - `RUN.bat` exists), empty lines, a file without a
      final end of line, maximum line length on microcontrollers.

### Before that

- [ ] A working core: the project needs rebuilding properly first (the current state is
      poorly maintained and has no working core). The grammar is a good first stone for the
      rebuild - it is small, testable and decides the rest.

### Then, outside this repository

- gitrecon: read RAT scripts with this grammar (`resources/grammars/` there would only carry
  a copy or a reference), so glossary / sentence scripts can be read back and compared.

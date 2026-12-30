# Changelog

All notable changes to `Blood-Libs/ini` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Pure Blood (`v0.0.26`) INI, Git-config, systemd, and Java `.properties` library with `caps: []`, `deps: []`, `0 unsafe`, compatible with native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Dialects & Options (`options.blood`, `error.blood`):**
  - `ParseOption` presets: `default()`, `rust_ini()`, `git_config()`, `systemd()`.
  - Full `EscapePolicy` suite matching `zonyitoo/rust-ini` (`Nothing`, `Basics`, `BasicsUnicode`, `BasicsUnicodeExtended`, `Reserved`, `ReservedUnicode`, `ReservedUnicodeExtended`, `Everything`).
  - `LineSeparator` (`LF`, `CRLF`, `SystemDefault`, `CR`), `KvDelimiters` (`EqualsOnly`, `EqualsAndColon`, `ColonOnly`), `WriteOption` (`escape_policy`, `line_separator`, `kv_separator`, `sort_sections`, `sort_keys`, `indent_multiline_value`, `git_subsections`), and `PropertiesWriteOption`.
  - Structured `IniError { line, col, byte_offset, kind, detail }` with 1-based line/column, 0-based byte offset, and 16-variant `IniErrorKind`.
- **INI Parser, DOM & Serializer (`ini.blood`, `parser.blood`, `writer.blood`):**
  - General (root) section, named `[section]` blocks, duplicate sections (e.g. WireGuard `[Peer]`), multi-value duplicate keys (`get_from`, `get_from_or`, `get_all_from`, `get_last_from`, `set_to`, `append_to`, `delete_from`, `delete_section`, `sections`, `iter`), and insertion-order preservation.
  - Lazy HashDoS-safe `std.SecureMap` indexing inside `Properties` (zero hash allocations for small sections `<= 8` entries, O(1) SipHash lookup for large sections).
  - Full Git-config subsections (`[remote "origin"]`, `[branch "feat/a\"b\\c"]`, legacy `[remote.Upstream]`), case-insensitive section/key matching with case-sensitive subsections, and bare boolean keys.
  - Systemd multi-line `\` continuations with embedded comment skipping and raw quote/backslash preservation.
  - Single/double quotes, partial quoting, escapes (`\\`, `\"`, `\'`, `\0`, `\a`, `\b`, `\t`, `\r`, `\n`, `\v`, `\f`, `\xNNNN`, `\uXXXX` with UTF-16 surrogate pairs, `\u{...}`), indented multiline values, AWS CLI leading-whitespace key preservation, brackets-in-section-names, full-line and inline comments, and UTF-8 BOM stripping.
- **Format-Preserving CST (`document.blood`):**
  - `Document`, `CstNode`, `QuoteStyle`, `parse_document`, `parse_document_opt`, `format_document`, `format_document_into`.
  - Byte-for-byte lossless roundtrips and surgical `set` / `set_sub` / `append` / `remove` / `remove_section` / `add_comment` preserving comments, blank lines, indentation, delimiter spacing, quote styles, inline comments, BOM, and line endings.
- **Zero-Allocation Fast Paths (`fast.blood`):**
  - `validate_ini`, `validate_ini_opt`, `scan_stats`, `get_raw_key`, `get_raw_key_opt`, `get_raw_key_sub` verified under `@budget(max_heap_allocs: 0)`.
- **Java `.properties` Codec (`properties.blood`):**
  - `parse_properties`, `parse_properties_all`, `parse_properties_bytes`, `write_properties`, `write_properties_opt`, `write_properties_into` conforming to `java.util.Properties.load` / `store` (`=`, `:`, whitespace delimiters, `#` and `!` comments, odd/even trailing-backslash continuations stripping leading whitespace, `\t`/`\n`/`\r`/`\f`, `\uXXXX` with UTF-16 surrogate pairs).
- **Typed Accessors & JSON Bridge (`typed.blood`):**
  - `parse_ini_bool` (`true/false/yes/no/on/off/1/0`), `get_bool`, `get_i64`, `get_u64`, `get_f64` (plus `*_or` and `*_sub` variants) and `to_json` / `to_json_pretty` / `to_json_value`.
- **Test Suite:**
  - Conformance tests ported from `zonyitoo/rust-ini`, Git-config, systemd, Java `.properties`, format-preserving CST, `@budget(max_heap_allocs: 0)` fast paths, and `std.Tape` property-based fuzz & roundtrip tests.

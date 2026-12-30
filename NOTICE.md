# Notice and Attribution

`Blood-Libs/ini` is an independent pure-Blood implementation of an **INI parser/serializer, format-preserving CST editor, Git-config subsection handler, zero-allocation validator/extractor, and Java `.properties` codec**, inspired by and validated against the upstream Rust reference implementation:

- **Upstream repository:** `https://github.com/zonyitoo/rust-ini`
- **Exact commit SHA studied:** `a0aa25c2c4626611113c56d31e20874f6f854644`
- **Upstream license:** `MIT`
- **Upstream copyright & author:**
  ```text
  Copyright (c) 2014 Y. T. CHUNG
  ```

Additional dialect specifications referenced during implementation:
- `git-config(1)` — Git configuration file syntax (case-insensitive sections/keys, case-sensitive quoted subsections `[section "subsection"]`, legacy dot subsections, bare boolean keys).
- `systemd.syntax(7)` — systemd unit file continuation and comment rules.
- `java.util.Properties.load` / `store` — Java `.properties` delimiter, line continuation, and UTF-16 `\uXXXX` surrogate-pair escaping specification.

All `.blood` source code in this repository was written from scratch in pure Blood (`v0.0.26`) with `caps: []`, `deps: []`, and zero `unsafe`, and is distributed under the MIT License (see [`LICENSE`](./LICENSE)).

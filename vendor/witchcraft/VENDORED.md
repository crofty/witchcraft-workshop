# Vendored: lambdaisland/witchcraft

The Witchcraft Clojure library, copied into this repo so it can be changed in
step with the server version. `server/deps.edn` loads it via `:local/root`.

- Source: https://github.com/Connorppeach/witchcraft (a fork of https://github.com/lambdaisland/witchcraft)
- Commit: `b37643ff101485b289e76af0f8c25c6c46a8b501`
- Copied: 2026-12-26 (`src`, `resources`, `deps.edn`, `LICENSE.txt` only)
- License: MPL 2.0, see `LICENSE.txt`

## Local changes

- `deps.edn`: XSeries 9.8.0 -> 14.1.0. Older versions fail with "Failed to
  parse server version" on Paper 26.x.
- `src/lambdaisland/witchcraft.clj`: `pre-flattening?` returns `false` instead
  of calling `(XMaterial/supports 13)`, which XSeries removed in 13.7.

This is the library only. The plugin jar that boots Clojure and nREPL inside
Paper (`witchcraft-plugin-*-shaded.jar`) is built separately and is not here.

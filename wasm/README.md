# @jeiea/tree-sitter-powershell

WebAssembly build of [wharflab/tree-sitter-powershell](https://github.com/wharflab/tree-sitter-powershell)
for `web-tree-sitter`, built from
[jeiea/tree-sitter-powershell](https://github.com/jeiea/tree-sitter-powershell).

## Changes from wharflab

- Standalone `--`, `-`, and dash-prefixed arguments such as `-1foo` and `-.config` parse as
  command arguments.
- The `--%` scanner preserves following pipeline and line boundaries, including PowerShell marker
  whitespace. U+200B, U+2060, and U+FEFF are not marker delimiters.

## Publish

Run `npm publish` in this directory. `prepack` builds the wasm from the committed ABI 14 parser
with the tree-sitter CLI version pinned there and copies the license. Versions are
`<upstream version>-jeiea.<n>`.

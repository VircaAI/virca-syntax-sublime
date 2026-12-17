# VIRCA syntax for Sublime Text

Highlighting for ActionBook (`.book` (`.act`)), ActionFlow (`.flow`) and ActionPage (`.page` (`.actdoc`)).
Needs Sublime Text 4.

| File | Syntax | Scope |
|---|---|---|
| `.book`, `.act` | `ActionBook.sublime-syntax` | `source.actionbook` |
| `.flow` | `ActionFlow.sublime-syntax` | `source.actionflow` |
| `.page`, `.actdoc` | `ActionPage.sublime-syntax` | `text.html.markdown.actionpage` (`{% %}` / `{%= %}` embed `source.actionbook`) |

These are hand ports of the VS Code grammars in `../virca-syntax-vscode` (the single source) with the
same scopes; change both together. `Comments.tmPreferences` makes *Toggle Comment* use `//`.

## Install

Copy or link this folder into the Packages folder (*Preferences > Browse Packages...*) as `VIRCA`:

```sh
ln -s "$PWD" "$HOME/Library/Application Support/Sublime Text/Packages/VIRCA"   # macOS
ln -s "$PWD" ~/.config/sublime-text/Packages/VIRCA                             # Linux
```

## Test

`syntax_test_*` files are Sublime syntax tests. With the package installed as `VIRCA`, open one and run
*Tools > Build* (the "Syntax Tests" build system).

License: Apache-2.0 (`SPDX-License-Identifier: Apache-2.0`).

## License

Copyright (c) 2026 WhaTap Labs. The copyright is held by WhaTap Labs.
Licensed under the Apache License 2.0; see [LICENSE](LICENSE) and [NOTICE](NOTICE).

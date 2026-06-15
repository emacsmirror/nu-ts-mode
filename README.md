[![License: GPL v3](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
# Nushell major mode, powered by Tree-Sitter

Major mode with a poorly chosen name for editing [Nushell](https://www.nushell.sh/) scripts.

Captures for highlighting and indentation mostly based on those found in the official [tree-sitter-nu](https://github.com/nushell/tree-sitter-nu) repository. Currently it adds additional indentation for pipeline elements over what the official rules define.

Issues and PRs are welcome, especially for better highlight or indent rules.

## Features
- Syntax highlighting
- Indentation

## Installation

Install the `nu` Tree-Sitter grammar via `treesit-install-grammar`, or just use nix.

### Doom Emacs

In your `packages.el` add
``` emacs-lisp
(package! nu-ts-mode
  :recipe (:host github :repo "ItsOleks/nu-ts-mode"))
```

In your `config.el` add

``` emacs-lisp
(use-package! nu-ts-mode)
```

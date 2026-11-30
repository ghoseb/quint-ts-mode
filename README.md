# quint-ts-mode

Tree-sitter major mode, completion, CLI integration,
and REPL for [Quint](https://quint-lang.org/) specifications in Emacs.

## Features

- **Syntax highlighting** via the
  [tree-sitter-quint](https://github.com/LegacyCodeHQ/tree-sitter-quint) grammar
- **Indentation** including incomplete code while typing
- **Navigation & structure**: Imenu (modules, types, constants, assumptions,
  variables, values, functions, actions, temporal properties, invariants, runs),
  `defun` navigation, `outline-minor-mode`, and `treesit-fold` rules
- **Tree-sitter completion-at-point** (`quint-ts-mode-completion-at-point`)
  for locals, module definitions, sum type constructors, record fields, imports
  (same-buffer and `from "./file"`), built-ins (with signatures and docs from
  `builtin.qnt`), and keywords
- **Eglot integration**: registers `quint-language-server --stdio` for
  `quint-ts-mode` automatically
- **CLI & REPL (`quint-tools-mode`)**:
  - Transient menus (`C-c C-c`) for `parse`, `typecheck`, `run`, `test`,
    `verify`, `compile` (TLA+ / JSON), and `docs`
  - Clickable error locations and Apalache `_apalache-out` output links in
    compilation buffers, plus `s` to rerun with the reported `--seed`
  - Interactive `quint repl` (`C-c C-z`) with spec loading (`C-c C-l` /
    `C-M-x`), region sending (`C-c C-r`), and context-aware completion

## Requirements

- Emacs 29.1 or newer with built-in tree-sitter support
- A C compiler (`cc`/`gcc`/`clang`) to build the tree-sitter grammar
- Optional: [`quint`](https://quint.sh/docs/getting-started) and
  `quint-language-server` on `PATH` for CLI commands, REPL, built-in docs, and
  LSP support
- Optional: [treesit-fold](https://github.com/emacs-tree-sitter/treesit-fold)
  for code folding

## Installation

After installing the package via any method below,
complete the [first-time grammar setup](#installing-the-tree-sitter-grammar) once.

### `use-package` with `:vc` (Emacs 30+)

```elisp
(use-package quint-ts-mode
  :vc (:url "https://github.com/ghoseb/quint-ts-mode" :rev :newest)
  :mode "\\.qnt\\'"
  :hook (quint-ts-mode . quint-tools-mode))
```

### `package-vc-install` (Emacs 29+)

Run:

```elisp
M-x package-vc-install RET https://github.com/ghoseb/quint-ts-mode RET
```

Then configure in your init file:

```elisp
(add-hook 'quint-ts-mode-hook #'quint-tools-mode)
```

### `straight.el`

```elisp
(use-package quint-ts-mode
  :straight (:host github :repo "ghoseb/quint-ts-mode")
  :mode "\\.qnt\\'"
  :hook (quint-ts-mode . quint-tools-mode))
```

### `elpaca`

```elisp
(use-package quint-ts-mode
  :ensure (:host github :repo "ghoseb/quint-ts-mode")
  :mode "\\.qnt\\'"
  :hook (quint-ts-mode . quint-tools-mode))
```

### Doom Emacs

In `packages.el`:

```elisp
(package! quint-ts-mode
  :recipe (:host github :repo "ghoseb/quint-ts-mode"))
```

In `config.el`:

```elisp
(use-package! quint-ts-mode
  :mode "\\.qnt\\'"
  :hook (quint-ts-mode . quint-tools-mode))
```

### Manual

Clone the repository and add it to your `load-path`:

```elisp
(add-to-list 'load-path "/path/to/quint-ts-mode")
(require 'quint-ts-mode)
(require 'quint-tools)
(add-hook 'quint-ts-mode-hook #'quint-tools-mode)
```

## Installing the Tree-sitter Grammar

For first-time use, compile and install the `tree-sitter-quint` grammar once (this requires `git` and a C compiler such
as `cc`, `gcc`, or `clang`):

```text
M-x quint-ts-mode-install-grammar
```

Or:

```text
M-x treesit-install-language-grammar RET quint
```

`quint-ts-mode` registers the pinned `tree-sitter-quint` source in `treesit-language-source-alist` automatically,
so Emacs will clone and build the shared library into your `tree-sitter` directory (typically
`~/.emacs.d/tree-sitter/`).
If you already have a `.qnt` buffer open when you install the grammar,
run `M-x quint-ts-mode` (or reopen the file) to activate syntax highlighting, indentation, navigation,
and tree-sitter completion.

To install the grammar automatically on first use if it is missing, add this to your init file:

```elisp
(with-eval-after-load 'quint-ts-mode
  (unless (treesit-language-available-p 'quint)
    (quint-ts-mode-install-grammar)))
```

## Language Server (Eglot)

`quint-ts-mode` registers `(quint-ts-mode "quint-language-server" "--stdio")` with `eglot-server-programs`.
To start Eglot automatically in Quint buffers:

```elisp
(add-hook 'quint-ts-mode-hook #'eglot-ensure)
```

If you use [cape](https://github.com/minad/cape)
and want to combine Eglot's completion candidates with `quint-ts-mode-completion-at-point`:

```elisp
(defun my/quint-eglot-capf ()
  (when (eglot-managed-p)
    (setq-local completion-at-point-functions
                (cons (cape-capf-super #'eglot-completion-at-point
                                       #'quint-ts-mode-completion-at-point)
                      (seq-remove (lambda (f)
                                    (memq f '(eglot-completion-at-point
                                              quint-ts-mode-completion-at-point)))
                                  completion-at-point-functions)))))

(add-hook 'eglot-managed-mode-hook
          (lambda ()
            (when (derived-mode-p 'quint-ts-mode)
              (my/quint-eglot-capf))))
```

## Code Folding

`quint-ts-mode` automatically registers folding rules
when [treesit-fold](https://github.com/emacs-tree-sitter/treesit-fold) is installed (covering modules, definitions,
blocks, match/quantifier expressions, records, lists, and multi-line comments).
To enable folding in Quint buffers, install `treesit-fold` and add:

```elisp
(add-hook 'quint-ts-mode-hook #'treesit-fold-mode)
```

## Keybindings (`quint-tools-mode`)

| Key                 | Command                        | Description                            |
| ------------------- | ------------------------------ | -------------------------------------- |
| `C-c C-c`           | `quint-tools-menu`             | Open the transient command menu        |
| `C-c C-z`           | `quint-tools-repl`             | Start or switch to the Quint REPL      |
| `C-c C-l` / `C-M-x` | `quint-tools-repl-load`        | Load current spec and module into REPL |
| `C-c C-r`           | `quint-tools-repl-send-region` | Send active region to the Quint REPL   |

In `*Quint: ...*` compilation buffers:

| Key | Command                       | Description                              |
| --- | ----------------------------- | ---------------------------------------- |
| `s` | `quint-tools-rerun-with-seed` | Rerun command with the reported `--seed` |

## Customization

- `quint-ts-mode-indent-offset` (default `2`): spaces per indentation step.
- `quint-ts-mode-builtin-file` (default `nil`): path to `builtin.qnt`; when
  `nil`, discovered automatically next to `quint`.
- `quint-tools-program` (default `"quint"`): path or name of the `quint` CLI.
- `quint-tools-repl-arguments` (default `nil`): extra arguments passed to
  `quint repl` (e.g. `'("--backend=typescript")`).
- `quint-tools-apalache-directory` (default `temporary-file-directory`):
  working directory for Apalache `_apalache-out` output (`verify`, `compile` to TLA+).
  Set to `nil` to run in the spec's directory.
- `quint-tools-repl-buffer-name` (default `"*Quint REPL*"`): buffer name for
  the REPL.

## License

Copyright © 2026 Baishampayan Ghose <b.ghose@gnu.org>.

GNU GPL v3.
See [LICENSE](LICENSE).

---
title: Blood editor setup
date: 2026-12-27
status: draft
---

# Blood editor setup

## Compiler requirement

Neovim and VS Code/Cursor start the compiler's built-in language server with `blood lsp`. Install Blood and make sure `blood --version` works in a new terminal and in your editor's environment. This project requires Blood 0.0.25 or newer.

## VS Code and Cursor

Open this project folder. The workspace recommends the community extension `Blood Lang (LSP & Tools)` (`dudumiranda.blood-lang-vscode`), which connects the editor to `blood lsp`. Install the recommendation when prompted, then reload the window. The extension works in VS Code and Cursor.

Use **Terminal: Run Task** to run **Blood: check** or **Blood: test**. These tasks expect `blood` to be on the editor process's `PATH`.

## Neovim

Requires Neovim 0.11 or newer. Copy [`editors/neovim-blood.lua`](editors/neovim-blood.lua) into your `init.lua`. It starts `blood lsp` for `.blood` files and chooses the nearest `workspace.blood`, `package.blood`, or `.git` root.

The language server currently provides diagnostics, hover, go-to-definition, document and workspace symbols, and folding ranges. It does not provide completion, formatting, rename, or references yet.

## Zed

This project includes a Zed extension at `editors/zed` that adds syntax support and starts `blood lsp`. In Zed, run **zed: install dev extension** and select this project's `editors/zed` directory. If you already installed Blood's gallery extension, the dev extension will override it. Restart Zed after adding Blood's bin directory to PATH.

Zed compiles the extension when you install it. Install Rust if Zed asks for it; Zed can install the required WebAssembly target. If installation reports a grammar build problem, check **zed: open log** for the specific error.

## Tree-sitter highlighting in Neovim

For syntax highlighting and folds, use the Blood Neovim files and Tree-sitter parser instructions in the [official editor guide](https://github.com/anomalyco/blood/blob/dev/editors/nvim/README.md). The parser requires Neovim 0.11 or newer.

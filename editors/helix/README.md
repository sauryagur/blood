# Blood for Helix

Tree-sitter highlighting and the native `blood lsp` server for `.blood` files.

Use Blood v0.0.19 with its bundled standard library and Helix 25.07.1. Put `blood` and `hx` on `PATH`. The setup builds the official Tree-sitter grammar at `53868306130cb4039580b2d12bf9d57684f93ab8` and needs Git and a C toolchain. [Blood release](https://github.com/anomalyco/blood/releases/tag/v0.0.19) · [Helix release](https://github.com/helix-editor/helix/releases/tag/25.07.1) · [Grammar revision](https://github.com/anomalyco/tree-sitter-blood/tree/53868306130cb4039580b2d12bf9d57684f93ab8)

## Install

From `editors/helix` in this checkout on Linux or macOS, use the following for a fresh Helix configuration.

```sh
blood --version
hx --version
config_dir="${XDG_CONFIG_HOME:-$HOME/.config}/helix"
mkdir -p "$config_dir/runtime/queries/blood"
cp languages.toml "$config_dir/languages.toml"
hx --grammar fetch
cp "$config_dir/runtime/grammars/sources/blood/queries/highlights.scm" "$config_dir/runtime/queries/blood/"
hx --grammar build
hx --health blood
```

For an existing `languages.toml`, merge the Blood language, server, and grammar entries. The example's top-level `use-grammars` limits the fetch and build to Blood. Keep your existing grammar selection and include `blood` in it if needed. Helix should find the `blood` server, parser, and highlight queries in its health output. [Helix 25.07.1 language configuration](https://github.com/helix-editor/helix/blob/25.07.1/book/src/languages.md)

To try the whole setup in isolation, run the install block in a fresh shell after setting these variables. Run the demo in the same shell.

```sh
scratch=$(mktemp -d)
export XDG_CONFIG_HOME="$scratch/config"
export XDG_CACHE_HOME="$scratch/cache"
export XDG_DATA_HOME="$scratch/data"
export XDG_STATE_HOME="$scratch/state"
```

## Try it

Copy the fixtures outside the Blood checkout so Helix finds each fixture root independently.

```sh
demo_root=$(mktemp -d)
cp -R fixtures "$demo_root/"
git -C "$demo_root" init -q
cd "$demo_root"
(cd fixtures/package/src && hx -v --log "$PWD/helix-package.log" main.blood:14:5)
(cd fixtures/workspace/app/src && hx -v --log "$PWD/helix-workspace.log" main.blood:4:13)
```

In the package session, the cursor starts on the `read` call.

1. Run `:tree-sitter-highlight-name` to inspect the call's highlight scope. Press `Esc`, then `Space k` for the function signature. Press `Esc`, then `gd` to jump to the declaration on line 8.
2. Press `Space s` for the document symbols `Item`, `read`, and `main`. Close the picker, then press `Space S` and search for `read` to find `demo.read`.
3. Close the picker and run `:open broken.blood` in a fresh checkout. Run `:insert-output cat ../broken.blood.example` to put the intentionally broken fixture in the new buffer. Press `Space d` to see the empty picker. Close it and run `:w`. Press `Space d` again to see `type_mismatch` with ``expected `u8`, found `str```.

In the workspace session, `gd` on `answer` jumps to `library/src/answer.blood`. `Space S` with `answer` returns `library.answer`. Run `rg '"method":"initialize"' fixtures/package/src/helix-package.log fixtures/workspace/app/src/helix-workspace.log` from the checkout root to inspect `rootUri` and `workspaceFolders`. Both fields point to `fixtures/package` for the package and `fixtures/workspace` for the workspace, which also contains the app's `package.blood` in a subdirectory.

## Blood v0.0.19 limitations

- For a new file, the type diagnostic appeared after the first save in the package demo. [Blood #1425](https://github.com/anomalyco/blood/issues/1425)
- Go-to-definition resolved the call to `read`. It returned no location for the `Item` parameter type or for uses of the `item` parameter and `result` local. [Blood #1331](https://github.com/anomalyco/blood/issues/1331), [Blood #1332](https://github.com/anomalyco/blood/issues/1332)

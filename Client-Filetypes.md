Example filetype configurations can be built by the following commands:

```fish
fish-lsp startup-configuration --lua
# as lua object for native neovim configuration

fish-lsp startup-configuration --json
# for vim, coc.nvim, vscode, etc.
```
> Note: this relies on the [InitalizationParams](https://github.com/ndonfris/fish-lsp/blob/dfcf864591e0624b424b4cf40495b1b3435ef9d7/src/cli.ts#L19)

___

## Further Help

If you can't get the default configuration to work on [readme.md](https://github.com/ndonfris/fish-lsp/README.md), here is in depth json
configuration: 

```json
{
    "languageserver": {
        "fishlsp": {
            "command": "$HOME/path/to/fish-lang-server/out/cli.js",
            "filetypes": ["fish"],
            "arguments": ["start"],
            "revealOutputChannelOn": "info",
            "initializationOptions": {
                "workspaces": {
                    "paths": {
                        "defaults": [
                            "$HOME/.config/fish",
                            "/usr/share/fish"
                            ]
                        }
                    }
            }
        }
    }
}
```
> Notice: `fish-lsp start` vs `$fish_lsp_exe start`

Other things to try:
- make sure tree-sitter-fish.wasm
- make sure output is linked and decencies are installed
```bash
cd ~/path/to/fish-lsp
./setup.sh
```
- try using client that matches the above example 'coc.nvim'
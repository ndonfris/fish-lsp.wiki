## [Pre-Built](https://github.com/ndonfris/fish-lsp-language-clients/) minimal language clients
- [native neovim minimal example](https://github.com/ndonfris/fish-lsp-language-clients/tree/native-nvim)
- [coc.nvim complete example](https://github.com/ndonfris/fish-lsp-language-clients/tree/coc_example)
- [coc.nvim minimal example](https://github.com/ndonfris/fish-lsp-language-clients/tree/coc_minimal)


These configurations are meant to be used as quick guides, to showcase how a language client can
be implemented across various setups. In some cases, actual plugin's might need to be installed.
Here is a workflow I use for testing my own configuration.
1. 'coc_example' branch cloned to '~/.config/nvim-fish-lsp'
2. '~/.config/fish/config.'
```fish
alias nvimfish='NVIM_APPNAME=nvim-fish-lsp nvim'
alias nfl='nvimfish ~/.config/fish/config.fish'
```

3. use nfl to open nvim with the 
```txt
$ nfl
```
This guide is only meant to showcase another workaround to implementing the clients,
and predates the creation of the [fish-lsp-language-clients](https://github.com/ndonfris/fish-lsp-language-clients) sub-module.

Once dependencies and configuration is correct,
having multiple working clients allows you to maintain multiple versions of the language server.
In short, this is useful because the user/devs can always ensure a working __fallback__ version. If you extend the [language-client-examples](https://github.com/ndonfris/fish-lsp-language-clients/tree/native-nvim),
feel free to submit a __PR__.

___

### In-depth configuration
Example file-type configurations can be built by the following commands:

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
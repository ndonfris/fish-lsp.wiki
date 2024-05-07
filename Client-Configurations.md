## [Pre-Built](https://github.com/ndonfris/fish-lsp-language-clients/) minimal language clients

- [kickstart.nvim example](https://github.com/ndonfris/fish-lsp-language-clients/tree/kickstart)
- [native neovim minimal example](https://github.com/ndonfris/fish-lsp-language-clients/tree/native-nvim)
- [coc.nvim complete example](https://github.com/ndonfris/fish-lsp-language-clients/tree/coc_example)
- [coc.nvim minimal example](https://github.com/ndonfris/fish-lsp-language-clients/tree/coc_minimal)

These configurations are meant to be used as quick guides, to showcase how a language client can
be implemented across various setups. In some installation cases, actual plugin's might need to be installed.

## New Language Clients

Until clients have better installation support, the in general method to specify how a client connects to the server should follow these steps:

  1. Specify the __command__ for the server: `fish-lsp`
  1. Specify the __arguments__ for the server command: `start`
  1. Specify the __filetype__ for the client to use the server: `fish`

This usage is shown in each of the [pre-built language clients](https://github.com/ndonfris/fish-lsp-language-clients/) examples. 

> <details>
> <summary> <b>HERE</b> is a simplified `coc-settings.json` configuration showcasing
> how this concept is used.</summary>
>
> ```json
> {
>     "languageserver": {
> 
>         "fish-lsp": {
>             "command": "fish-lsp",
>             "arguments": "start",
>             "filetypes": "fish"
>         }
>     }
> 
> }
> ```
>
> </details>

## Testing Specific Client Workflow

Here is a workflow I use for testing my own configuration.
1. 'coc_example' branch cloned to '~/.config/nvim-fish-lsp'
2. append the following to '~/.config/fish/config.fish'
  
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


<!--- ### In-depth configuration

> [!WARNING]
> DEPRECATED
>
> Example file-type configurations can be built by the following commands:
>
> ```fish
> fish-lsp startup-configuration --lua
> # as lua object for native neovim configuration
>
> fish-lsp startup-configuration --json
> # for vim, coc.nvim, vscode, etc.
> ```
>
> Note: this relies on the [InitalizationParams](https://github.com/ndonfris/fish-lsp/blob/dfcf864591e0624b424b4cf40495b1b3435ef9d7/src/cli.ts#L19)
___
--->

## Further Help

If you can't get the default configuration to work on [README](https://github.com/ndonfris/fish-lsp/README.md), here is in depth json configuration: 

```json
{
    "languageserver": {
        "fishlsp": {
            "command": "$HOME/path/to/fish-lang-server/bin/fish-lsp",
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
> The command 'fish-lsp' and the variable '$fish_lsp_exe' should
> link to the executable file [bin/fish-lsp](https://github.com/ndonfris/fish-lsp/bin/fish-lsp) or [out/cli.js](https://github.com/ndonfris/fish-lsp/src/cli.ts)

Other things to try:
- make sure tree-sitter-fish.wasm is built
   - can be done by using tree-sitter-cli to run (tree-sitter build-wasm /path/to/tree-sitter-fish/
   - can be done by using the [scripts/build-fish-wasm.sh](https://github.com/ndonfris/fish-lsp/scripts/build-fish-wasm.sh) executable

- make sure output is linked and decencies are installed
```bash
cd ~/path/to/fish-lsp
./setup.sh
```
- try using client that matches the above example 'coc.nvim'

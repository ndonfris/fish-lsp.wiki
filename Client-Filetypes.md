Example filetype configurations can be built by the following commands:

```fish
fish-lsp startup-configuration --lua
# as lua object for native neovim configuration

fish-lsp startup-configuration --json
# for vim, coc.nvim, vscode, etc.
```
> Note: this relies on the [InitalizationParams](https://github.com/ndonfris/fish-lsp/blob/dfcf864591e0624b424b4cf40495b1b3435ef9d7/src/cli.ts#L19)
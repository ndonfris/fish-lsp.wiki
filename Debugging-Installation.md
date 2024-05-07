## If the `yarn complie` command throws an error:

- make sure tree-sitter-fish.wasm is built
  - can be done by using tree-sitter-cli to run (tree-sitter build-wasm /path/to/tree-sitter-fish/
  - can be done by using the [scripts/build-fish-wasm.sh](https://github.com/ndonfris/fish-lsp/scripts/build-fish-wasm.sh) executable
- make sure the tree-sitter-fish.wasm file is placed in the project root directory.

## command `fish-lsp` not found

- check if the executable was built

  ```bash
  ~/path/to/fish-lsp/bin/fish-lsp -h
  #~/path/to/fish-lsp/out/cli.js -h
  ```

  > built via: `yarn compile`

- the `cli.js` file is providing output, all you have to do is link it via yarn

  ```bash
  cd ~/path/to/fish-lsp
  yarn link 
  ```

  > you could also just alias the `out/cli.js` file as the command `fish-lsp`


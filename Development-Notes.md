## Various notes

> [!WARNING]
> Potentially out of date. Still probably useful.

- [fish-lsp/src/server.ts]( https://github.com/ndonfris/fish-lsp/src/server.ts ) is the main entry point for the language server.
- [test-data]( ./test-data/ ) contains the test data for the language server. Here is
  the quickest way to get a grasp of major features.

    ```fish
    npm run test analyze # to test: `./fish_data/analyze.test.ts`
    ```

- [DocumentSymbol]( https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_documentSymbol ) has been implemented
across various branches, I still have not figured out the best way to resolve a symbol
based on scope using this protocol.
- [SymbolInformation]( https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#symbolInformation ) has been implemented,
but was abandoned due to official documentation stating that it is deprecated. Having now
used the DocumentSymbol protocol, the tree structure that this protocol avoids makes it
significantly easier to implement across server handlers.

> NOTE: you can not use partial result: `DocumentSymbol[] | SymbolInformation[]. DocumentSymbol[]` and `SymbolInformation[]` can not be mixed. That means the first chunk defines the type of all the other chunks.

- [node-types.ts](https://github.com/ndonfris/fish-lsp/test-data/src/utils/node-types.ts) contains the node types for the fish language. A more verbose version of tokenization via [tree-sitter-fish](#tree-sitter-fish), would make [node-types.ts](./src/utils/node-types.ts) significantly more readable. It would
also greatly simplify the process of detecting what the type of a node is. __If you are interested in helping with this, please reach out__

<center>

| fish-shell                  | TreeSitter.SyntaxNode.type   |
|:---------------------------:|:---------------------------:|
|`set --local var "value"`    | var.type === 'word'         |
| `echo "$var"`               | var.type === 'variable'     |
> the above example is showing the `TreeSitter.SyntaxNode` containing character sequence: `var`

</center>

- [tree-sitter.ts]( ../master/src/utils/tree-sitter.ts ) contains the node flattening and searching utilities for the fish language.

## Debugging && Testing

- when testing a server handler on an actual fish file, the logger by default will print
output to `~/path/to/repo/logs.txt`. I typically run the following command in a separate
shell, to display the logs:  

    ```fish
    echo "" > logs.txt && tail -f logs.txt
    ```

- when testing specific files/implementation, writing tests inside the [./test-data/](https://github.com/ndonfris/fish-lsp/test-data/) directory are typically the most effective approach.
  - you can `console.log()` the [jest](https://github.com/jestjs/jest) test-suites, by calling the [helpers.ts](https://github.com/ndonfris/fish-lsp/test-data/helpers.ts) function:

    ```typescript
    import {setLogger} from './helpers'

    setLogger()
     
    describe("your feature to test", () => {
        it('test1', async () => {
            // ...test code...
            console.log('test1') // logs to normal console instead of jest console
        }
    })
    ```

## fish shell snippets:

```fish
# get all functions
function --all | string split ','
```

```fish
# get all events
functions --handlers | string match -vr '^Event \w+' | string split -n '\n'
```

```fish
# show all variables
set --show
# show all variable names
# set --names 
```


```fish
# get all abbreviations
abbr --show
```

```fish
# get documentation for a function
functions -D -v 'function_name'
# /home/ndonfris/.config/fish/functions/function_name.fish
# autoloaded
# 3
# scope-shadowing
```
![usage gif](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExaWkwcDY5aTg1OGltbDV6cGh4cGU4a204cGd1aHd6MmNpMWRrZ2d1biZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/PdSL9U8GXwV8xECE8k/giphy.gif)
> showing different hover documentation, goto definition, goto references and some other features.

[server.ts]( ./src/server.ts ) methods are bound as handlers to the client. Unchecked nested bullets are either: handlers which are currently __WIP__ or __features__ to further possibly extend a hanlder's functionality.

- [x] onComplete
  - [x] documentation to support chained short options (e.g. `ls -la`)
  - [x] get unique local symbols
  - [ ] get fallback to global symbols
  - [ ] implementation does not consider all possible cases. Currently has issues
      with completions being found on empty word.
- [x] onCompleteResolve
- [x] onHover
  - [x] support chained short options: `ls -la`
  - [x] support commands with subcommands: `git commit`
  - [x] support local symbols: `~/.config/fish/config.fish`, `~/.config/fish/functions/*.fish`
  - [x] support nearest reference: `set var "1"; set var "2";`
- [x] onDefinition
- [x] onReferences
  - [x] when searching for global references, remove new locally defined references
        from matches
- [x] onRename, __(does not work for renaming autoloaded files)__
  - [x] when searching for global references, remove new locally defined references
        from matches
- [x] onDocumentSymbol
- [x] onWorkspaceSymbol
- [x] onFold
- [x] onFormat
- [x] onFormatRange
- [ ] diagnostics
  - [ ] tons of possibility for future ideas here. Diagnostic Provider is implemented upstream.
- [ ] onCodeAction
- [ ] onOutgoingCallHierarchy
- [ ] onIncomingCallHierarchy
- [ ] onRefactor
- [ ] onInlayHints: _previous implementation too slow_
- [x] [documentation.ts]( ./src/documentation.ts )
- [x] [analyze.ts]( ./src/analyze.ts )
  - [ ] implement diagnostics
  - [x] `analyze()` cache a document and its relevant information for later use.
  - [x] `getCommandAtLine()` for `onComplete()/onHover()`
  - [x] `initiateBackgroundAnalysis()` non-blocking analysis over workspace paths, to
    analyze/cache all auto-loaded files.
- [x] [completion.ts]( ./src/completion.ts )
  - [ ] add __pipe__, __status__, __escape char__, and __wild card__  completions
  - [x] add completion short options, that are chained together via retrigger command.
  - [ ] add option for sorting by __short/long__ options first
  - [ ] add option for client _completion-menu_ `FishDocumentItem.detail` to be shown
  - [ ] add completion type resolver (strategy to construct `FishCompletionItem[]`)
- [x] [logger.ts]( ./src/logger.ts ) logging for a FishServer connection. Will log to
`./logs.txt` by default.
- [x] [cli.ts]( ./src/cli.ts ) __starts__ the language server. A client will attach to
this endpoint, and provide specific configuration options on startup.
  - [coc.nvim](#current-recommendations)
  - nvim native lsp: __TODO__
- [ ] [code-actions.ts]( ./src/code-actions.ts ) implement code actions
  - use `CodeActionContext.create()` to create contexts, potentially while also creating
      diagnostics at the same time.
  - Need to get range working for `CodeActions`. Otherwise, it will only work on the first line
      of the document.
- [ ] [code-lens.ts]( ./src/code-lens.ts ) implement code lens
- [ ] [calls.ts]( ./src/calls.ts ) implement `outgoingCalls` and `incomingCalls` provider
- [x] [translation]( ./src/utils/translation.ts ) convert data-types across various package api's.
- [x] [parser.ts]( ./src/parser.ts ) contains `initializeParser()` to use `.wasm` tree-sitter module [web-tree-sitter](https://github.com/tree-sitter/tree-sitter/tree/master/lib/binding_web).  
  - [ ] Convert from [web-tree-sitter](https://github.com/tree-sitter/tree-sitter/tree/master/lib/binding_web) to [tree-sitter-node](https://github.com/tree-sitter/node-tree-sitter). __NOTICE__: _Notice that executing .wasm files in node.js is considerably slower than running node.js bindings._
- [ ] [configManager.ts]( ./src/configManager.ts ) implement configuration manager. __Client Configuration Settings__ accessible during startup. @TODO needs refactor
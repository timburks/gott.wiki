## Project Status

gott is a work-in-progress. 
Please don't rely on it or use it as a reference of any kind.

## To Do

### command multipliers

Generally these work but are supported on an operation-by-operation basis.

### syntax coloring

There's a basic Go syntax coloring but it would be interesting to try parsing and highlighting based on the AST.

### missing vi commands
    s - substitute

### tab support

Currently all tabs are replaced with spaces. So don't try to edit Makefiles.

### shell command execution

    :!shell command 

### programming language-specific features
- gofmt
- goimports
- strip trailing spaces 

### modes
- Go
- Markdown
- Nu
- Swift
- Dart

### unit tests

- `go test` currently runs operation tests that omit the window and commander packages.
- Save arrays of `termbox.Event` in gobs and replay them to produce expected outputs.
- Make window state exportable.

### accessibility

- Add speech output for cursor commands. Moving the cursor should read something associated with the new position.

# GitHub Dimmed Custom

A modified version of GitHub Dark Dimmed with Java- and Go-focused preferences.

## What changed

- Less token highlighting (e.g., method calls, only one color for keywords, no coloring for types, etc)

### Java

- Yellow annotations, green javadoc
- No `var` highlight since Java extension infers its actual type instead of simply defaulting to `keyword` (sucks)

### Go

Mirrors the Java treatment as closely as the Go grammar allows:

- Functions, builtins (`len`, `make`, `append`), type names, builtin types (`int`, `string`, `error`, ...), package and import names, variables and parameters all use the same neutral foreground
- Struct fields are bold italic, matching Java fields
- Operators (`:=`, `<-`, `&&`, `...`) stay neutral instead of taking the keyword color
- Strings, raw strings (struct tags), runes and numeric literals share the Java literal color
- `nil` and `iota` follow Java's `null` color; `true`/`false` follow the boolean color
- Rules are applied through both TextMate scopes and `gopls` semantic tokens, so highlighting is identical whether or not the language server is running

Two things Java has that Go cannot get: doc comments are not colored separately (the Go grammar
emits no distinct scope for them, unlike `comment.block.javadoc.java`), and there is no annotation
equivalent to color.

## Preview

![Theme preview](./preview.png)

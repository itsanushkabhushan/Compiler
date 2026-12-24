# Seed Language Spec

Seed is a small, dynamically typed language with C-like syntax, implemented
twice in modern C++: a tree-walking interpreter and a bytecode VM.

- **Language name:** Seed
- **Repository:** seedlang
- **File extension:** `.sd`
- **Run a program:** `seed program.sd`

## Types

Seed is dynamically typed: a variable can hold a value of any type, and that
type can change when the variable is reassigned.

| Type   | Examples          | Notes                             |
|--------|-------------------|-----------------------------------|
| number | `3`, `2.5`, `-7`  | One number type (64-bit double)   |
| string | `"hello"`         | No escape sequences in v1.0       |
| bool   | `true`, `false`   |                                   |
| nil    | `nil`             | The absence of a value            |

### Truthiness
- **False:** `false`, `nil`, `0`
- **True:** everything else, including `-1`, `""` and every string

Both the tree-walker and the VM use one shared `isTruthy()` rule.

### Type errors
Operations on the wrong types are **runtime errors**, not conversions.
For example, `"a" + 1` and `"a" - 1` are errors.
`+` works on two numbers (addition) or two strings (concatenation).

## Syntax style
- Statements end with `;`
- Blocks use `{ }`
- Parentheses are required around `if` and `while` conditions
- `print` is a statement: `print 1 + 2;`
- Variables are declared with `let`, functions with `fn`
- Logical operators are the keywords `and` and `or`; "not" is written `!`

## Comments
- Line comments: `// ...`
- Block comments: `/* ... */`
- Block comments do **not** nest
- An unterminated `/*` is a lexer error

## Keywords

    let  fn  return  if  else  while  for  break  continue
    true  false  nil  print  and  or

## Operators

| Precedence  | Operators          | Associativity |
|-------------|--------------------|---------------|
| 1 (lowest)  | `=`                | right         |
| 2           | `or`               | left          |
| 3           | `and`              | left          |
| 4           | `==` `!=`          | left          |
| 5           | `<` `<=` `>` `>=`  | left          |
| 6           | `+` `-`            | left          |
| 7           | `*` `/` `%`        | left          |
| 8           | `!` `-` (unary)    | right         |
| 9 (highest) | `()` (call)        | left          |

`and` and `or` short-circuit.

## Features in v1.0
- Variables (`let`) and assignment
- Arithmetic: `+ - * / %`, unary `-`
- Comparison and equality
- Logical operators `and`, `or`, `!` (short-circuiting)
- `if` / `else`
- `while` and `for`
- `break` and `continue`
- Functions (`fn`), calls, `return`, recursion
- `print` statement
- Native function `clock()`
- Error messages that include the line number

### Functions and closures
Closures are not supported in v1.0. Functions can only be declared at the top
level, not inside other functions or blocks. A nested `fn` is a syntax error:
"Functions can only be declared at the top level."
Functions can still read and change global variables.

## Not in v1.0
- Closures and nested functions
- Classes and inheritance
- Arrays, lists, maps
- String indexing
- Escape sequences in strings (`\n`, `\t`)
- Imports / modules
- User input
- Separate integer and float types

## Example programs
Stored in `tests/` as `name.sd` + `name.expected`:
hello, arithmetic, loops, fib, syntax_error, runtime_error.

## Grammar

Notation: `→` means "is made of", `"x"` is that exact token, `|` means or,
`( ... )*` means zero or more, `( ... )?` means optional, `;` ends a rule.

### Program and declarations
    program     → topLevel* EOF ;
    topLevel    → fnDecl | declaration ;
    declaration → letDecl | statement ;
    letDecl     → "let" IDENTIFIER ( "=" expression )? ";" ;
    fnDecl      → IDENTIFIER ( "," IDENTIFIER )* ;

### Statements
    statement   → exprStmt | printStmt | block
                | ifStmt | whileStmt | forStmt
                | returnStmt | breakStmt | continueStmt ;
    exprStmt    → expression ";" ;
    printStmt   → "print" expression ";" ;
    block       → "{" declaration* "}" ;
    ifStmt      → "if" "(" expression ")" statement ( "else" statement )? ;
    whileStmt   → "while" "(" expression ")" statement ; 
    forStmt     → "for" "(" ( letDecl | exprStmt | ";" )
                   expression? ";"
                   expression? ")" statement ;
    returnStmt  → "return" expression? ";" ;
    breakStmt   → "break" ";" ;
    continueStmt→ "continue" ";" ;

### Expressions
    expression  → assignment ;
    assignment  → IDENTIFIER "=" assignment | logic_or ;
    logic_or    → logic_and ( "or" logic_and )* ;
    logic_and   → equality ( "and" equality )* ;
    equality    → comparison ( ( "!=" | "==" ) comparison )* ;
    comparison  → term ( ( ">" | ">=" | "<" | "<=" ) term )* ;
    term        → factor ( ( "-" | "+" ) factor )* ;
    factor      → unary ( ( "/" | "*" | "%" ) unary )* ;
    unary       → ( "!" | "-" ) unary | call ;
    call        → primary ( "(" arguments? ")" )* ;
    arguments   → expression ( "," expression )* ;
    primary     → NUMBER | STRING | "true" | "false" | "nil"
                | IDENTIFIER | "(" expression ")" ;
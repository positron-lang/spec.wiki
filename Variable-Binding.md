Variable Binding
---------------------

There are 2 kinds of bindings: immutable (`let`) and mutable (`var`). Users can explicitly specify types or let the compiler infers them. Note that just mutable variables could be defined without an initial value (it will be nil by default).

Variable binding is an expression which evaluates to its value.

* Grammar:

```antlr
expression : binding
           ; // and more...

binding : var_binding
        | let_binding
        ;

var_binding : 'var' ID type
            | 'var' ID type? '=' expression
            ;

let_binding : 'let' ID type? '=' expression
            ;

type : ':' ID
     ;
```

* Examples:

```scala
var ramanujan = 1729 // mutable objects
let theAnswer = 42   // immutable objects

var x0               // Error! No type declared!
var x1: Real         // Type Real, value `nil`
var x2 = 42          // Type deducted from expression (literal)
var x4 = 42 as Real  // Type deducted from expression (cast)

let y0               // Error! No type declared!
let x1: Real         // Error! No value declared!
let y2 = 42          // Type deducted from expression (literal)
let y4 = 42 as Real  // Type deducted from expression (cast)
```
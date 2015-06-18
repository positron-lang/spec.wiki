Variable Binding
----------------

There are 2 kinds of bindings: immutable (`let`) and mutable (`var`). Users can explicitly specify types or let the compiler infers them. Note that just mutable variables could be defined without an initial value (it will be some thrash value).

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
            | 'var' func_name func_type
            | 'var' func_name func_type? '=' expression
            ;

let_binding : 'let' ID type? '=' expression
            | 'let' func_name func_type? '=' expression
            ;

func_name : ID '(' func_name_params? ')'
          ;

func_name_params : (ID ',')* ID
                 ;

type : ':' ID
     ;

func_type : ':' '(' func_type_params? ')' -> '(' func_type_params? ')'
          ;

func_type_params : (type ',')* type
                 ;
```

* Examples:

```scala
var ramanujan = 1729                        // mutable objects
let theAnswer = 42                          // immutable objects

var x0                                      // Error! No type declared!
var x1: Real                                // Type Real, value is uninitialized
var x2 = 42                                 // Type deducted from expression (literal)
var x4 = 42 as Real                         // Type deducted from expression (cast)
var sum(lhs, rhs) = f                       // Function

let y0                                      // Error! No type declared!
let x1: Real                                // Error! No value declared!
let y2 = 42                                 // Type deducted from expression (literal)
let y4 = 42 as Real                         // Type deducted from expression (cast)
let sum(lhs, rhs) : (Int, Int) -> (Int) = f // Function
```
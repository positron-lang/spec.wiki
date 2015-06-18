Functions
---------

* Functions have named parameters and return values
* Functions doesn't have variadic parameters
* To return a value you have to set the function's return variable
* You can attribute a function to a variable. This variable should explicitly define the named parameters
* Functions with no return value return an empty tuple `()`.

Grammar:

```antlr
function : function_header function_body 'end'
         ;
function_header : 'def' ID '(' params? ')' '->' '(' returning_types? ')'
                ;

function_body : expression*
              ;

params : (ID ':' ID ',')* ID ':' ID
       ;

returning_types : (ID ':' ID ',')* ID ':' ID
                ;

function_call : ID '(' params? ')'
              | ID '(' expression ')'
              ;
```

Examples:

```scala
def sum(lhs: Integer, rhs: Integer) -> (result: Integer)
    result = lhs + rhs
end

let f(a, b) = sum
f(a: 1, b: 2) // => 3
```
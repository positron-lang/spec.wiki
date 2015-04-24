Cast
------

Users can cast expressions using `as`.

*  Grammar

```antlr
expression : cast
           ; // and more...

cast : expression 'as' ID
     ;
```

* Examples:

```scala
42 as Real // evaluates to 42.0
```
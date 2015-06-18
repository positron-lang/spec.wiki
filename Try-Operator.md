Try Operator
------------

The try operator safeguards against abnormal execution, which means saving programs that send messages to uninitialized variables.

*  Grammar

```antlr
try_op : expr '~>' expr?
       ;
```

* Examples:

```ruby
let next_value_of_x = x.next() ~> 0 # returns the next value of x or 0 if it fails
obj.do_something() ~>               # do_something() or, if it fails, do nothing.
```

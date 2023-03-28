# Declaring variables

All variables have to be declared before they can be used (for now), like so:

```cambridgeScript
DECLARE variable: DATATYPE
```

This declares the variable `variable` with the datatype `DATATYPE`.

```cambridgeScript
DECLARE total: INTEGER
DECLARE average: REAL
DECLARE name: STRING
```

Note that you cannot assign a value at declaration.

# Assignment

CambridgeScript uses the `<-` (**not** `=`) assignment operator to assign variables. This works like how you would expect it to in other languages:

```cambridgeScript
DECLARE x: INTEGER
DECLARE y: INTEGER

x <- 2
y <- x + 1  // Evalutates expression and assigns to y

OUTPUT x  // 2
OUTPUT y  // 3
```

# I/O

The `INPUT` and `OUTPUT` statements take input from stdin and output to stdout respectively:

```cambridgeScript
DECLARE x: INTEGER
INPUT x  // Automatically converted to the target type

OUTPUT x + 1  // `OUTPUT` Also supports expressions
```

There is currently no support for file I/O.

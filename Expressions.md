# Operators

- Basic arithmetic:
  - Addition (`+`)
    - Can be used as unary add as well
  - subtraction (`-`)
    - Can be used as unary subtract as well
  - multiplication (`*`)
  - division (`/`)
- Comparision operators: (note the unconventional equality and inequality operators)
  - Equality (`=`)
  - Inequality (`<>`)
  - Less than (`<`)
  - Less than or equal to (`<=`)
  - Greater than (`<`)
  - Greater than or equal to (`>=`)

## Operator precedence

Operators are resolved in order of precedence (highest is calculated first), and operators of the same precedence are calculated from left to right. The operator precedences are:

```
Highest precedence (calculated first)
  Parenthesized expressions     ( ... )
  Unary operators               +x -x
  Factors                       * /
  Terms                         + -
  Comparision                   = <> < <= > >=
Lowest precedence (calculated last)
```

The ability to execute functions, as well as library functions and the ability to declare functions, will be added eventually.


# Values

## Identifier

Just a variable name :shrug:

## Literals

- Integer literals (`123`)
  - Binary, octal and hexidecimal literals are not supported.
- Decimal literals (`1.5`)
- String literals (`"abc"`)
  - Double quotes are enforced (`'abc'` is **invalid**)
  - Supports `\"`, `\n` and `\\` escape sequences

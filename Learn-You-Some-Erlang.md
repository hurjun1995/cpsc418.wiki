# Starting Out (for real)
### List Comprehensions
- BIF = Built-in Functions (belongs to `erlang` module, which is automatically imported)
- Basic syntax: `NetList = [Expression || GeneratorExp1, GeneratorExp2, ..., GeneratorExpN, ConditionExp1, ... ConditionExpN]`
  - Generator expression: `Pattern <- List`
  - Generator expression coupled with pattern matching also act as a filter:
    - ex)
      ```text
      1> Weather = [{toronto, rain}, {vancouver, rain}, {london, fog}].
      2> RainPlaces = [X || {X, rain} <- Weather].
      [toronto, vancouver]
      ```
    - if an element of the list doesn't match the {X, rain} pattern, it's simply ignored in the list comprehension whereas the `=` operator would have thrown an exception. 
      - The arrow acts exactly like the `=` operator, with the exception that it doesn't throw exceptions.
# Modules
- Function form: `Name(Args) -> Body.` where `Name` has to be an atom and `Body` can be one or more Erlang expressions separated by commas.
  - No 'return' keyword. Instead, the resulting value of last logical expression of a function will automatically be returned.
- `-import` syntax: `-import(Module, [Function1/Arity, ..., FunctionN/Arity])`
  - But leaving the module name in front of function call is considered good practice.
- Macro syntax:
  - `-define(MACRO, some_value)` and is used as `?MACRO`
  - a function macro example: `-define(sub(X,Y), X-Y)` and used like `?sub(23,47)`
- Avoid circular dependency: `A` should not call a module `B` that also calls module `A`.
# Syntax in functions
- _function clauses_ are separated by semicolons(;) and together form a _function declaration_
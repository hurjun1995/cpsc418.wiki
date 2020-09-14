# Starting Out (for real)
### List Comprehensions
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
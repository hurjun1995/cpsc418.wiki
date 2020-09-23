# Starting Out (for real)
### List Comprehensions
- BIF = Built-in Functions (belongs to `erlang` module, which is automatically imported)
- Basic syntax: `NetList = [Expression || GeneratorExp1, GeneratorExp2, ..., GeneratorExpN, ConditionExp1, ... ConditionExpN]`
  - Generator expression: `Pattern <- List`
  - Generator expression coupled with pattern matching also act as a filter:
    - ex)
      ```erlang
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
  - allows us to call function without specifying the module name
  - **But** leaving the module name in front of function call is considered good practice.
- Macro syntax:
  - `-define(MACRO, some_value)` and is used as `?MACRO`
  - a function macro example: `-define(sub(X,Y), X-Y)` and used like `?sub(23,47)`
- Avoid circular dependency: `A` should not call a module `B` that also calls module `A`.
# Syntax in functions
- _function clauses_ are separated by semicolons(;) and together form a _function declaration_
### Pattern Matching
- `=` operator can be used in the function head, allowing us to match both the content inside tuples:
  ```erlang
  valid_time({Date = {Y,M,D}, Time = {H,Min,S}}) ->
    io:format("The Date tuple (~p) says today is: ~p/~p/~p,~n",[Date,Y,M,D]),
    io:format("The time tuple (~p) indicates: ~p:~p:~p.~n", [Time,H,Min,S]);
  valid_time(_) ->
    io:format("Stop feeding me wrong data!~n").
  ```
### Guards, Guards!
- In function clause 's head; eg) right_age(X) when X > 16 -> true;
- `,` acts like `and` and `;` acts like `orelse` except `,` and `;` don't throw exceptions.
### What the If!?
- if clause must return _some_ value (all erlang statements need to):
  - eg)
  ```erlang
  hello(N) ->
    if N =:= 2 -> might_succeed;
      true -> nevermind %%this is Erlang's if's 'else'
    end.
  ```
    - note if `if` statement isn't satisfied, `;` allows the next if condition to execute, which is just `true`
### In Case ... of
- Both pattern matching and guard can be used in `case ... of`
- eg)
```erlang
beach(Temperature) ->
  case Temperature of
    {celsius, N} when N >= 20, N =< 45 ->
      'favorable';
    {kelvin, N} when N >= 293, N =< 318 ->
      'scientifically favorable';
    {fahrenheit, N} when N >= 68, N =< 113 ->
      'favorable in the US';
    _ ->
      'avoid beach'
  end.
```
- above can also be written using guards and pattern matching in function head:
```erlang
beachf({celsius, N}) when N >= 20, N =< 45 ->
  'favorable';
...
beachf(_) ->
  'avoid beach'.
```
- Both are same under the hood (=same performance)
# Types (or lack thereof)
### Dynamite-strong Typing
- Erlang is dynamically typed language
- While most languages and type systems aim to make a program error-free, Erlang uses a strategy where it is assumed that errors will happen anyway and makes sure to cover these cases: Erlang's dynamic type system is not a barrier to reliability and safety of programs.
### Type conversions
- Conversion function syntax: `<type>_to_<type>`; e.g.) `list_to_integer("54") = 54`, `float_to_list(54.32) = "54.32`, `list_to_bitstring("hi there") = <<"hi there">>`, `atom_to_list(true) = "true"`
### To Guard a Data Type
- e.g.) is_atom/1, is_bitstring/1, is_integer/1, is_pid/1, etc.
- **Erlang is about programming for the right cases: you only program for what you know will happen and what you expect. Everything else should cause errors as soon as possible.**
### For Type Junkies
- **skipped!**'
# Recursion
### Hello recursion!
- In functional programming, loop is done by recursion.
- Recursion must have a stopping condition (= base case).
### Length
- List of length one is defined as `[X|[]]` and list of length two is defined as `[X|[Y|[]]]`
### Length of a Tail Recursion (Important!!!)
- Solves the long chain of recursive stack by eliminating the stacking of operation (by reducing them as they happen)
- e.g.)
```erlang
tail_fac(N) -> tail_fac(N,1).

tail_fac(0,Acc) -> Acc;
tail_fac(N,Acc) when N > 0 -> tail_fac(N-1,N*Acc).
```
  - this only takes two terms in memory (= constant space usage)
### More recursive functions
- proper tail loop looks similar to a while loop. e.g.)
```erlang
tail_duplicate(N,Term) ->
    tail_duplicate(N,Term,[]).
 
tail_duplicate(0,_,List) ->
    List;
tail_duplicate(N,Term,List) when N > 0 ->
    tail_duplicate(N-1, Term, [Term|List]).

vs.

function(N, Term) ->
    while N > 0 ->
        List = [Term|List],
        N = N-1
    end,
    List. 
```
- **USE** `list:reverse/1` to reverse the final result of list when using tail recursive calls! It's made to be used by tail recursive calls. Doing tail recursive and reversing the resulting list is comparatively lighter than the normal recursive which creates a heavy call stack. e.g.)
```erlang
zip_tail(L1, L2) -> list:reverse(zip_tail(L1, L2, [])).

zip_tail([],_,Acc) -> Acc.
zip_tail(_,[],Acc) -> Acc.
zip_tail([H1|T1],[H2|T2],Acc) ->
    zip_tail(T1,T2,[{H1, H2}|Acc]).
```
### SKIPPED FROM BESTEST QUICKSORT TO THE END!
# Higher Order Functions
### Let's get functional
- Higher Order Function: a function that can accept other functions transported around
- useful example: map
```erlang
map(_, []) -> [];
map(F, [H|T]) -> [F(H)|map(F,T)].
 
incr(X) -> X + 1.
decr(X) -> X - 1.

usage:
L = [1,2,3,4,5].
hhfuns:map(fun hhfuns:incr/1, L).
hhfuns:map(fun hhfuns:decr/1, L).
```
### Anonymous functions
- syntax:
```erlang
fun(Args1) ->
    Expression1, Exp2, ..., ExpN;
   (Args2) ->
    Expression1, Exp2, ..., ExpN;
   (Args3) ->
    Expression1, Exp2, ..., ExpN
end
```
- e.g.)
```erlang
hhfuns:map(fun(X) -> X + 1 end, L).
```
- closure e.g.)
```erlang
base(A) ->
    B = A + 1,
    F = fun() -> A * B end,
    F().
```
both A and B in F still refers to B and A in base().
- closure follows where the function is declared, NOT where the function is used.
- useful e.g.)
```erlang
17> Base = 2.
2
18> PowerOfTwo = fun(X) -> math:pow(Base,X) end.
#Fun<erl_eval.6.13229925>
17> hhfuns:map(PowerOfTwo, [1,2,3,4]).
[2.0,4.0,8.0,16.0]
```
- Shadowing: act of defining a new variable that has the same name as one that was in the parent scope. e.g.)
```erlang
base() ->
    A = 1,
    (fun(A) -> A = 2 end)(2).
```
- Anonymous function may have name. The name is only visible within the function's scope, and this allows us to write anonymous recursive function! e.g.)
```erlang
18> f(PrepareAlarm), f(AlarmReady).
ok
19> PrepareAlarm = fun(Room) ->
19>     io:format("Alarm set in ~s.~n",[Room]),
19>     fun Loop() ->
19>         io:format("Alarm tripped in ~s! Call Batman!~n",[Room]),
19>         timer:sleep(500),
19>         Loop()
19>     end
19> end.
#Fun<erl_eval.6.71889879>
20> AlarmReady = PrepareAlarm("bathroom").
Alarm set in bathroom.
#Fun<erl_eval.44.71889879>
21> AlarmReady().
Alarm tripped in bathroom! Call Batman!
Alarm tripped in bathroom! Call Batman!
Alarm tripped in bathroom! Call Batman!
...
```
### Maps, filters, folds, and more
- Fold works with List accumulator as well! e.g.)
```erlang
reverse(L) ->
    fold(fun(X,Acc) -> [X|Acc] end, [], L).
```
# Errors and Exceptions
- 4 kinds: compile-time, logical, run-time, and generated errors
- variables with underscore (e.g. `_MyVar`) are normal variables, except the compile won't complain if they're not used.
### Raising Exceptions
- In trying to monitor the execution of code and protect against logical errors, it's often a good idea to provoke run-time crashes so problems will be **spotted early!**
- 3 kinds of exceptions: errors, throws, and exits
#### Errors
- `erlang:error(Reason)` will end the execution in the current process and include a stack trace of the last functions called with their arguments when you catch it
- Errors are the means for a function to stop its execution when you can't expect the calling code to handle what just happened.
  - e.g. of when not to use errors) it might not always be able to find a specific key in a tree when doing lookup. Better to return a tuple like `{ok, Value}` instead of an atom like `undefined` rather than raising errors.
#### Exits
- Internal exits (exit/1) vs. External Exits(exit/2); will focus on internal exits for now.
- Both internal exits & errors have extrememly similar manner (=similar use cases), but the real difference is the intent.
- decide whether what you've got is 'simply' an error or a condition worthy of killing the current process.
- Errors will return a stack trace whereas exits will not.
#### Throws
- A throw is a class of exceptions used for cases that the programmer can be expected to handle.
- Unlike exits and errors, throw doesn't carry any 'crash that process!' intent, but rather control flow.
- can be used for non-local returns when in deep recursion: e.g.) a lookup function that can return a user-supplied default value if it can't find the element needed.
  - When the element can't be found, the value `default` is thrown as an exception, and the top-level function handles that and substitutes it with the user-supplied default value.
  - This keeps the programmer of the module from needing to pass the default value as a parameter of every function of the lookup algorithm, again focusing only on the successful cases.
- **Try to limit the use of your throws for non-local returns to a single module in order to make it easier to debug your code.**
### Dealing with Exceptions
- `catch` can catch `error`, `throw`, or `exit`. If no type is provided, `throw` is assumed.
- try...catch syntax:
```erlang
try 
    Expr 
of
    Pattern -> Expr1
catch
    Type:Exception -> Expr2
after % this always gets executed
    Expr3
end
```
- you can't get any return value out of the `after` construct.
  - is used to run code with side effects. e.g.) close a file you were reading whether exceptions are raised or not.
- can omit `of` clause if return value isn't needed
- protected part of an exception (i.e. try Expr) can't be tail recursive.
### Wait, there's more!
- `catch` keyword
- e.g.)
```erlang
catcher(X,Y) ->
    case catch X/Y of
        {'EXIT', {badarith,_}} -> "uh oh";
        N -> N
    end.

8> exceptions:catcher(6,3).
2.0
9> exceptions:catcher(6,0).
"uh oh"
```
### Try a try in a tree
- use of `throw` to skip unnecessary comparisons (thus improve performance) when looking up the value in a tree:
- without `throw`:
```erlang
%% looks for a given value 'Val' in the tree.
has_value(_, {node, 'nil'}) ->
    false;
has_value(Val, {node, {_, Val, _, _}}) ->
    true;
has_value(Val, {node, {_, _, Left, Right}}) ->
    case has_value(Val, Left) of
        true -> true;
        false -> has_value(Val, Right)
    end.
```
- with `throw`:
```erlang
has_value(Val, Tree) -> 
    try has_value1(Val, Tree) of
        false -> false
    catch
        true -> true
    end.

has_value1(_, {node, 'nil'}) ->
    false;
has_value1(Val, {node, {_, Val, _, _}}) ->
    throw(true);
has_value1(Val, {node, {_, _, Left, Right}}) ->
    has_value1(Val, Left),
    has_value1(Val, Right).
```
# A Short Visit to Common Data Structures
### Records
- syntactic sugar of nested tuples.
- e.g.)
```erlang
-module(records).
-compile(export_all).

-record(robot, {name,
                type=industrial,
                hobbies,
                details=[]}).

first_robot() ->
    #robot{name="Mechatron",
           type=handmade, 
           details=["Moved by a small man inside"]}.
% --------------------------------

1> c(records).
{ok,records}
2> records:first_robot().
{robot,"Mechatron",handmade,undefined,
       ["Moved by a small man inside"]}
3> rr(records). % lets you load record definitions from `Module`
[robot]
4> Mechatron = records:first_robot().         
#robot{name = "Mechatron",type = handmade,
       hobbies = undefined,
       details = ["Moved by a small man inside"]}
5> Mechatron#robot.type.
handmade
```
- if no default value and no user-provided value, set to `undefined`
- Records can be used in function heads to pattern match and also in guards. e.g.)
```erlang
-record(user, {id, name, group, age}).

%% use pattern matching to filter
admin_panel(#user{name=Name, group=admin}) ->
    Name ++ " is allowed!";
admin_panel(#user{name=Name}) ->
    Name ++ " is not allowed".

%% can extend user without problem
adult_section(U = #user{}) when U#user.age >= 18 ->
    %% Show stuff that can't be written in such a text
    allowed;
adult_section(_) ->
    %% redirect to sesame street site
    forbidden.
```
- we can only match on the age or the group it that's what's needed and forget about all the rest of the structure.
  - If we were to use a normal tuple, the function definition might need to look like `function({record, _, _, ICareAboutThis, _, _}) -> ...`. Then, whenever someone deciedes to add an element to the tuple, someone else would need to go around and update all functions where that tuple is used.
  - good for maintainability!
- Record definition can be defined in header(.hrl) file and be included in Modules.
  - but it's better to define records locally and write functions to access its feild and keep its details as private as possible! (prevent name clashes, avoid problems when upgrading code, etc.)


# The Hitchhiker's Guide to Concurrency
### Don't Panic
- Concurrency vs Parallelism:
  - Concurrency refers to the idea of having many actors running independently, but not necessarily all at the same time.
  - Parallelism is having actors running exactly at the same time.
### Concepts of Concurrency
- Initially made for telephone switch development
- 2 requirements requested for Erlang:
  - Scalabitliy
    - very lightweight processes (fast restart and shutdown) needed for each event (call, hanging up)
    - with the lightweight process, programs could spawn as many processes as they need instead of having process pools (a fixed amount of processes you split the work between)
    - Forbid processes from sharing memory. Instead, used message passing (slower but safer!)
  - Fault-tolerance
    - since bugs are _always_ there, it's better to "find  good ways to handle errors and problems rather than trying to prevent them all"
    - When error arises, the process should either 1)shutdown or 2)crash (terminating with an unexpected error) to avoid propagating errors and bad data to the rest of the system.
    - shutdown is safer than crash.
    - With lightweight process, no shared memory, and no locks, shutdown is easier (Just kill processes as fast as possible!)
    - To resolve hardware failure, just have multiple computers running the program at once (distributed system)!
    - asynchronous message passing allow multiple machines to talk, but messages are never guaranteed to be delivered! (use acknowledging message if you need confirmation)
### Note Entirely Unlike Linear Scaling
- Amdahl's Law: Whenever you add parallelism to a program, its speed-up is proportion to the portion of parallel code in the whole code base.
### So long and thanks for all the fish!
- No guarantee on order or execution in parallelism! e.g.)
```erlang
4> G = fun(X) -> timer:sleep(10), io:format("~p~n", [X]) end.
#Fun<erl_eval.6.13229925>
5> [spawn(fun() -> G(X) end) || X <- lists:seq(1,10)].
[<0.273.0>,<0.274.0>,<0.275.0>,<0.276.0>,<0.277.0>,
 <0.278.0>,<0.279.0>,<0.280.0>,<0.281.0>,<0.282.0>]
2   
1   
4   
3   
5   
8   
7   
6   
10  
9   
```
- This is due to the way Erlang VM uses many tricks to decide when to run a process or another one so that each gets a good share of time.
- `self() ! hello`: ! is called bang symbol.
- Since ! returns the sent message, the return value can be used to send the message twice like: `self() ! self() ! hello!`
- receive syntax:
```erlang
receive
    Pattern1 when Guard1 -> Expr1;
    Pattern2 when Guard2 -> Expr2;
    Pattern3 -> Expr3
end
```
- To have a spawned process run the function indefinitely, we can use recursive call:
```erlang
dolphin3() ->
    receive
        {From, do_a_flip} ->
            From ! "How about no?",
            dolphin3();
        {From, fish} ->
            From ! "So long and thanks for all the fish!";
        _ ->
            io:format("Heh, we're smarter than you humans.~n"),
            dolphin3()
    end.
```
# More On Multiprocessing
### State Your State
- Example that has "state"-like property which is done by recursive calls:
```erlang
dolphin3() ->
    receive
        {From, do_a_flip} ->
            From ! "How about no?",
            dolphin3();
        {From, fish} ->
            From ! "So long and thanks for all the fish!";
        _ ->
            io:format("Heh, we're smarter than you humans.~n"),
            dolphin3()
    end.
```
### We love messages, but we keep them secret
- Abstract out the message sending & receiving logics into a function:
```erlang
store(Pid, Food) ->
    Pid ! {self(), {store, Food}},
    receive
        {Pid, Msg} -> Msg
    end.

take(Pid, Food) ->
    Pid ! {self(), {take, Food}},
    receive
        {Pid, Msg} -> Msg
    end.
```
- This allows _message protocol_, how messages work, is hidden as a secret!
- We can also hide the part that spawning a process:
```erlang
% !MODULE is a macro returning the current module's name
start(FoodList) ->
    spawn(?MODULE, fridge2, [FoodList]).
```
- This will let us add more "starting fridge" logic in start function!

### Selective Receives
- When there is no way to match a given message, it is put in a _save queue_ and the next message is tried. If the second message matches, the first message is put back on top of the mailbox to be retried later.
- PROBLEM: While they're useful, if your process has a lot of messages you never care about, reading useful messages will actually take longer and longer (and the processes will grow in size too).
  - This is a frequent cause of performance problems!
- defensive approach:
```erlang
receive
    Pattern1 -> Expression1;
    Pattern2 -> Expression2;
    Pattern3 -> Expression3;
    ...
    PatternN -> ExpressionN;
    Unexpected ->
        io:format("unexpected message ~p~n", [Unexpected])
end.
```
  - this makes sure any message will match at least one clause. The Unexpected variable will match anything (like _), take the unexpected message out of the mailbox and show a warning.
- can also use min-heap or gb_trees module and dump every message into it with priority number as a key. Then you can search for the smallest or largeste element easily!
  - This approach is usually faster, but not always (imagine each incoming message has the highest priority). So **profille and measure before optimizing!**



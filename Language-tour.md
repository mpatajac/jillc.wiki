# Jill language tour

Welcome to the Jill language tour! Here you will find concepts and syntax of the Jill programming language needed to embark on your functional Nand2Tetris journey.

> [!IMPORTANT]
> This tour only covers the specifics of the Jill programming language - it assumes that you are familiar with programming basics, the *Jack* language from Nand2Tetris, and basic ideas of functional programming.

## Modules
Jill programs are organised into one or more *modules*. Modules correspond with the files (and directories) they are written in (e.g. file `Foo.jill` in the root `/src` directory defines a module called `Foo`).
They are analogous to classes in Jack (in terms of code scoping), except modules aren't explicitly declared.

> [!TIP]
> Unlike with Jack, you don't have to have all your files in the root directory of your project; instead, you can organize your code into subdirectories.
>
> For example, file `Option.jill` located in `/src/Utils/Data` would define a module called `Utils::Data::Option`.

Like with Jack, a module called `Main` (i.e. file `Main.jill` at the top of the `/src` directory) with a zero-argument function called `main` is expected, as it is used as a program entry-point.


## Expressions
Like most functional languages, Jill is *expression based*, meaning that every construction is an expression which results in a value.

There are four different kinds of expressions in Jill:
- literals
- variables
- function calls
- ? (we will discuss this one at a later point)

### Literals
Concrete, literal values. Jill currently supports 4 different kinds of literals:

#### Int
```jill
42
```
Due to the HACK platform limitations, only values in range `0..32767` are available.


#### Boolean
```jill
False
```
Note that, unlike in Jack, they start with a capital letter.


#### String
```jill
"Hello, there"
```


#### List
As is usual with functional programming languages, Jill represents a sequence using (singly-linked) lists.
```jill
[3, 8, 11, 5, 7]
```
> [!NOTE]
> List values are not limited to literals, but can instead be any valid expression.

### Variable
Name of a previously defined (and assigned) variable. Variable names follow typical conventions (can contain alphanumeric characters or an underscore, must not start with a digit).
```jill
counter
```


### Function call
Evaluate a (previously defined) function on desired data. Function arguments can be any valid Jill expression.

#### Module-local
To call a function defined in the same module (file), just use its name followed by a pair of brackets, (possibly) containing function arguments:
```jill
checkUsername(username)
```

#### From another module
To call a function from another module (be it user-defined, or from Jack/Jill standard library), prefix the function name with the module name (or path, in case of a nested module), separated by `::` (a pair of colons).
```jill
Output::printString("Player 1")
```

### No operators
You might have noticed that there was no mention of the usual arithmetic or logical operators. This was not a mistake, as *Jill does not have those operators*. Instead, everything is done using functions:

#### Logical (`Bool`)
```jill
Bool::and(
    Bool::not(isEmpty),
    Bool::eq(first, 3)
)
```

#### Arithmetic (`Int`)
```jill
Int::mult(
    factor,
    Int::sub(7, 5),
)
```

In fact, there isn't even a 'negation' sign:
```jill
Int::neg(7)
```

This was a deliberate choice, and one that follows one of the basic principles from Jack and the whole Nand2Tetris course: *willingness to sacrifice usage convenience to improve ease of implementation*.

Because of this choice, there was no need to:
- implement special parsing for the operator symbols and each argument format they require (but we would have to implement function calls either way)
- implement expresion grouping or deal with operator precedence (as order of evaluation is automatically dictated by function calls)

## Main constructs
Jill was designed with simplcity in mind, so unlike some (*\*cough\* Jack with three ways to create a variable \*cough\**), it only has three main constructs: **variables**, **functions** and **types**.

### Variable (`let`)
Bind a value to a name. Follows form `let <identifier> = <expression>`. The expression is evaluated during variable creation and the resulting value is stored and used at further variable references.

> [!NOTE]
> When variables are created at module-level, they are considered *global* (i.e. they are accessible within other parts of the module) and are stored in the `static` memory segment.
>
> Global variables are **not** accessible **outside** of their module (i.e. they are *private* within the module).

#### Examples
```jill
let leftKeyCode = 130.

let userInput = Keyboard::keyPressed()
```
> [!IMPORTANT]
> The term 'variable' is used only for its familiarity, as all variables are **immutable**, thus it would make more sense to call them "named constants" (or some variation thereof).

#### 'Discard' pattern
In some cases, the result of a function call is empty or might not be useful (e.g. function performs an action); we can 'discard' it by placing an underscore (`_`) in place of the variable name.
```jill
let _ = Screen::drawRectangle(x1, y1, x2, y2)
```

### Function (`fn`)
Functions are defined using the `fn` keyword, followed by the function name and a space-separated list of arguments.

Jill's functions work in a way similar to other functional languages - instead of writting the function body as a sequence of commands to perform, we write *an expression* which, when evaluated, will give us the result of our function:

```jill
fn isPositive x = Bool::gt(x, 0).

fn clamp x minValue maxValue =
    Int::min(
        Int::max(x, minValue),
        maxValue
    ).
```
> [!NOTE]
> Unlike variables, whose expression is evaluated *at creation*, function's expression is evaluated during *each function call* (as it might depend on function's arguments). 

#### With local variables
Since our return expression can get complex, it can be useful to extract parts of it in helper variables before the return expression:
```jill
fn isOdd x =
    let modTwo = Int::mod(x, 2),

    Bool::eq(modTwo, 1).
```
> [!NOTE]
> Variables defined inside a function body are *local* to that function, meaning they cannot be accessed outside that function.

#### With local functions
We can even start our function with helper functions (in cases when their functionality might not be very useful to anyone but our function):


```jill
fn isUsernameValid username =
    fn isLongEnough usernameLength = Bool::ge(usernameLength, 3).

    fn isNotTooLong usernameLength = Bool::le(usernameLength, 50).

    let usernameLength = String::length(username),

    Bool::and(
        isLongEnough(usernameLength),
        isNotTooLong(usernameLength),
    ).
```
This occurs as a common pattern when we might want to provide a nice interface for our functionality, but the actual implementation requires some additional details (e.g. tail-recursive implementations).

> [!NOTE]
> Like local variables, local functions are also **private** within the function they are implemented in (cannot be called from other module, or even another function in the same module).

> [!TIP]
> Nested functions are exactly the same as the top-level ones - they can have their own local variables and nested functions.

### Type (`type`)
In order to model composite data, you can create your own, custom data type using [Algebraic Data Types (ADTs)](https://en.wikipedia.org/wiki/Algebraic_data_type).

Create a new type using the `type` keyword, followed by the type's name and one (or more) *constructor*, representing each of the type's *variants* (i.e. kind/shape that a value of your type can take).

#### Struct/Record
One of the common patterns is similar to structs/records in other languages - a single variant (commonly named the same as the type) containing one or more *fields*, represented by their names:
```jill
type Point = Point(x, y).
```

To create a value for our type, simply *call the constructor function* with the data you want stored in its fields:
```jill
let origin = Point(0, 0).
```

Jill doesn't have any special syntax for working with fields; instead, for each field, two special functions are generated:
- ***an accessor***, used to retrieve the field's value; it is named exactly like the field
- ***an updater***, used to change one of the field's values to the one provided; it uses the field's name, prefixed with `update` and the first letter of the field being capitalized

> [!WARNING]
> Using an updater **does not change the existing object**. Instead, it creates and returns **a copy** identical to the original object, except for the provided value for the specified field.
>
> The prefix `update` (rather than the more common term `set`) was chosen to further emphasize this point.

To access these functions, prefix them with the **variant** (not type) name and separate with a **single colon** (`:`):
```jill
let yAxisValue = Point:y(origin).
let pointWithMovedX = Point:updateX(origin, 3).
```

#### Enumeration
Another common pattern is to create an *enumeration* - a set of possible values (*variants*) with no associated data:
```jill
type Direction = Up, Down, Left, Right.
```
> [!TIP]
> Variants with no associated data (*fields*) do not require parentheses in their definition.

Create a value of such type by calling the corresponding variant constructor (since this is still a function call, parentheses are required):
```jill
let theOnlyWay = Up().
```


#### Tagged union
Of course, you can use any combination of variants and fields that you need to model your data, e.g. a binary tree:
```jill
type BinaryTree = 
    Null, 
    Node(left, value, right).
```

... or even Jill's expressions:
```jill
type Expression =
    Literal(value),
    Variable(identifier),
    FunctionCall(functionName, arguments).
```


## Built-in functions
There are few special functions which differ from normal functions, mostly in one of two ways:
- their "arguments" are conditionally evaluated (enabling *control flow*)
- they don't have a fixed function *arity* (number of arguments)

Those functions are built into the compiler and available at any point in your code.


### Control flow

#### IfElse
`ifElse` takes three "arguments":
1. expression which is evaluated and whose "truthfulness" is checked (the *condition*)
2. expression to be evaluated and whose value is returned as the result **when the condition is truthful**
3. expression to be evaluated and whose value is returned as the result **when the condition is falsy**

> [!IMPORTANT]
> Only one of `2.` and `3.` is evaluated, depending on the condition (*emulating 'if' and 'else' blocks*)

```jill
fn abs x =
    ifElse(
        Bool::ge(x, 0),
        x,
        Int::neg(x)
    ).
```

#### If
`if` is a variation of `ifElse`, which takes, alongside the *condition*, only one expression, which is either evaluated or not evaluated, depending on the condition outcome.

```jill
fn playGame =
    . . .
    
    let playAgain = . . .

    if(playAgain, playGame()).
```
> [!TIP]
> `if` is helpful with *optional actions* - where there is an action (without a meaningful result) which you *might* or *might not* want to perform, depending on the situation your program is in.


#### Match
`match` enables us to determine the *variant* of a value and specify which expression to evaluate for each *case* (variant).

It takes the value whose variant we are trying to determine as the first argument, followed by a series of expressions to evaluate depending on the value's variant (in order that they were defined in):

```jill
fn move point direction =
    Direction:match(
        -- direction to match on
        direction,
        -- Up
        Point:updateY(point, 1),
        -- Down
        Point:updateY(point, Int::neg(1)),
        -- Left
        Point:updateX(point, Int::neg(1)),
        -- Right
        Point:updateX(point, 1),
    ).
```
> [!IMPORTANT]
> Unlike field accessors and updaters, which are *variant-associated* (they are prefixed by the name of the variant), `match` is ***type-associated*** (prefixed by the name of the entire type).
>
> Like with `ifElse`, only **one** of the listed expressions will get evaluated - the one that matches the value's variant.

Since each of the `match`'s expressions corresponds with one variant, we can safely perform any action related to that variant (e.g. access its fields):
```jill
fn countTreeNodes t =
    BinaryTree:match(
        t,
        0,
        Int::inc(
            Int::add(
                -- at this point, we know that `t` is a `Node`
                countTreeNodes(BinaryTree:left(t)),
                countTreeNodes(BinaryTree:right(t)),
            )
        )
    ).
```


### Utils


#### Do
Imagine you are making a guessing game and want to display to the user how many attempts it took them to make a correct guess:
```

It took you {totalAttempts} attempts to guess the number!

```

That would require 5 "print" actions:
1. empty (separator) line
2. first part of the string ("It took you ")
3. amount of attempts
4. second part of the string (" attempts to guess the number!")
5. line break

However, an expression can only contain *one* function call, meaning each of these would have to be a *separate expression* and their results *discarded*:
```jill
fn printAttemptCount totalAttempts =
    let _ = Output::println(),	
    let _ = Output::printString("It took you "),	
    let _ = Output::printInt(totalAttempts),	
    let _ = Output::printString(" attempts to guess the number!"),	

    Output::println().	
```

As this "series of actions" pattern occurs rather frequently, we have introduced a `do` built-in function as *syntax sugar* for that exact behaviour - perform a series of "actions" (functions), discarding the intermediate results, and return the result of the *last* function in the series:
```jill
fn printAttemptCount totalAttempts =
    do(
        Output::println(),
        Output::printString("It took you "),
        Output::printInt(totalAttempts),
        Output::printString(" attempts to guess the number!"),
        Output::println()
    ).
```


#### Free
Due to the limitations of its underlying platform, Jill has *manual* memory management, meaning that the programmer has to explicitly release all allocated memory using `Memory::deAlloc` function from the Jack standard library. However, to make memory management a bit easier (or at least more elegant), a `free` built-in function is provided, which takes *one **or more*** variables and applies the `deAlloc` function to all of them, enabling you to release them in "one go", rather then having to write the full function name several times (and probably wrapping them all in a `do` block):
```jill
fn playGame game =
    . . .

    do(
        . . .

        free(point, direction, game),

        . . .
    ).
```


#### Todo
Sometimes you know that you are going to need some function (or a general *code block*), but you might not know what *exactly* do you need ***right now*** - in that case, you can write a `todo` block as a *placeholder* for the eventual implementation, enabling you to compile and run your code (to e.g. test some other part of your functionality):
```jill
fn move ball =
    todo("Need to figure out the maths first").
```

> [!WARNING]
> Do note that, although your code *will compile*, when you run it, it will **crash** once it reaches the `todo` block.

> [!TIP]
> You can leave your `todo` block empty (i.e. `todo()`), or you can leave a note explaining the reasoning behind it (like in the example above).


## JillStd
Jill provides, alongside functions from the Jack OS API, an extended set of implemented functionality for various common data types.

> TODO: add link to JillStd docs/reference

We've already seen examples from the `Bool` and `Int` modules - here are a few examples from several other new modules:

### `List`
```jill
fn test l =
    Bool::eq(
        List::length(l),
        List::length(List::reverse(l))
    ).
```

### `Random`
```jill
fn main =
    let seed = . . .,
    
    let random = Random::Random(seed),

    let randomGrade = Random::fromRange(random, 1, 6),

    . . .
```

> [!IMPORTANT]
> `Int` module is a direct **replacement** for Jack's `Math` "module" (i.e. you ***should not*** use the `Math` module).
>
> All other Jack OS API "modules" are directly available by their original names.


## First-class functions
The tagline for Jill is "a ***functional*** programming language for Nand2Tetris". One of the fundamental concepts in functional programming is *first-class functions*, i.e. being able to treat functions as values - store them into variables, pass them to other functions as arguments, and return them from functions as a result.

### "Function reference"
Earlier on in this language tour, we mentioned a *misterious* fourth kind of expression in Jill. That expression kind is something we call ***function reference***, and it is a process of creating a [closure](https://en.wikipedia.org/wiki/Closure_(computer_programming)) from a function, which enables us to use it as a value in the aforementioned way.

To create a *function reference*, prefix the ***function name*** with an *ampersand* (`&`):
```jill
&Int::add
```

> [!NOTE]
> As we only want to *reference* the function (rather than *call* it), we **do not** put the parentheses (`()`) after the function name.

#### Passing to function as argument
Common use case for *functions-as-values* is to pass them on to *other functions* so they can use them in some way - in that case, we can directly pass the *function reference* as an argument:
```jill
fn isPositive num = Bool::ge(num, 0).

fn onlyPositives nums = List::filter(nums, &isPositive).
```

#### Storing to variable
Sometimes we want to apply *one* function out of *several possibilities*, but the choice might differ based on the situation we are in - we can handle that by *storing the "chosen" function in a variable* and then using that variable to apply whichever function we have chosen:
```jill
fn playTurn game isPlayersTurn =
    let turn = ifElse(isPlayersTurn, &Player::turn, &Ai::turn),
    let newGameState = turn(game),
    
    . . .
```

#### Captures (returning from function as result)
One property of *closures* is the ability to access data from its *surrounding*, rather then just ones being passed as argument. In Jill, we accomplish that using ***captures***.

Suppose you want to filter a list of numbers by some criteria, e.g. only keep those that are greater than user input. You might think to use the `Bool::gt` function; however, it is a two-argument function, and `List::filter` expects a function requiring only one argument - the list element.

How to resolve this situation? Break it into two steps - create one function, which will take only the benchmark value, and have it return a reference to its nested function, which will take the list element as an argument and **capture the benchmark from its parent function**:

```jill
fn isGreaterThan x =
    fn isGreaterThanX num [x] =	Bool::gt(num, x).

    &isGreaterThanX.
```

We capture values from the parent function's scope by listing them in square brackets (`[]`), placed *after* the function's direct arguments.

At that point, we have a *single argument function* which has access to *the benchmark value*, meaning we can pass it on to our filter:
```jill
fn main =
    . . .
    
    -- @type List(Int)
    let l = . . .,

    let input = Keyboard::readInt(),

    -- @type Fn(Int) -> Bool
    let isGreaterThanInput = isGreaterThan(input),
    let onlyGreaterThanInput = List::filter(l, &isGreaterThanInput),

    . . .
```



## Small example and general remarks
```jill
-- @type Point(Int, Int)
type Point = Point(x, y).

type Direction = Up, Down, Left, Right.


-- @type Point
let origin = Point(0, 0).


fn _printPoint point = do(
    Output::printString("("),
    Output::printInt(Point:x(point)),
    Output::printString(", "),
    Output::printInt(Point:y(point)),
    Output::printString(")"),
).

-- Apply a series of movements to a starting point.
-- @type Point, List(Direction) -> Point
fn travel point directions =
    -- Moves the provided point in the specified direction.
    -- @type Direction, Point -> Point
    fn move direction point =
        let oldX = Point:x(point),
        let oldY = Point:y(point),

        Direction:match(
            direction,
            -- Up
            Point:updateY(point, Int::inc(oldY)),
            -- Down
            Point:updateY(point, Int::dec(oldY)),
            -- Left
            Point:updateX(point, Int::dec(oldX)),
            -- Right
            Point:updateX(point, Int::inc(oldX)),
        ).
    
    List::fold(directions, point, &move).

fn main =
    let travelPath = [Up(), Left(), Left(), Up(), Right(), Down(), Up()],
    let travelDestination = travel(origin, travelPath),

    do(
        List::dispose(travelPath),
        _printPoint(travelDestination)
    ).
```

### General remarks
- comments start with `--` and span a single line
- there are no type annotations
    - you can, however, hint the type (most commonly in a `@type` comment)
- the order of declarations within a module is:
    1. `type`s
    2. `let`s
    3. `fn`s
- the order of items within a function is:
    1. local functions
    2. local variables
    3. return expression
- top level declarations all end with a period (`.`)
- type variants are separated with a comma (`,`)
- within a function
    - local functions end with a period (`.`)
    - local variables end with a comma (`,`)
- Jill is whitespace **insensitive** - blocks start with an equals sign (`=`) and end with a period (`.`)
- variable and function names typically use `camelCase`
- type names typically use `PascalCase`
- functions which are meant to be treated as "module-internal" (i.e. not supposed to be used from other modules) typically start with an underscore (`_`)

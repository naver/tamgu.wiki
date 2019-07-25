# Tamgu is a Functional Language

Tamgu is a real functional language. Unlike many languages that integrate functional features, Tamgu offers a real functional formalism that works in parallel with the rest of the code.

You can write your functions, data structures and call them from your Tamgu program.

## Taskell

Taskell is a relatively faithful transformation of Haskell to adapt it to Tamgu.

First of all, a Taskell expression is always enclosed with <...>. You can easily and usefully use these expressions to write lambdas.

For example, Taskell's "map" operator applies an operation to a vector.

```C++
vector v = <map (+1)[1..10]>;
```

The line above will stow in v the values: [2,3,4,5,6,7,8,9,10,11].

Most of Haskell's operators have been integrated: filter, take, takeWhile, takeWhile, fold etc.

### Iterate

You can also iterate on an external vector to perform your own operations:

```Haskell
vector v =[1..10];
vector vv = < x*2 | | x <- v>;
```

### Check Values

Your expression can also be used to filter out some values:

```Haskell
vector v =[1..10];
vector vv = < x*2 | | x <- v, odd(x)>;
```

In the above example, we only keep and compute odd values.

## Functions

A function is declared as follows:

```Haskell
<addstr(x,y) = x+y>
```

### Typing

To type the parameters, you must declare before declaring your function, a structure that describes what the function receives and what it returns:

```Haskell
<addstr:: string -> string -> string -> string>
<addstr(x,y) = x+y>
```

In the description above, we indicate that the function takes two strings as input and returns a string.

Let's take an example:

We will implement the function: joined which transforms a vector into a string.

```Haskell
<joined:: vector -> string>
<joined(v) = x | x <- v>
```

 
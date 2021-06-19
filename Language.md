The source language is composed of a subset of typed Python along with specification constructs based on the in the Dafny language.

Here is the complete grammar currently supported: https://github.com/arsalanc-v2/dafny-of-python/tree/master/Grammar.pdf

It is based on https://docs.python.org/3/reference/grammar.html

### Python subset
*dafny-of-python* implements support for functions, conditionals, lambda functions, while loops, ternary expressions, lists and tuples. Notably, language constructs such as classes, generator functions and comprehensions are supported by Dafny and can be included in the future.

The use of Dafny imposes a few restrictions on constructs that are otherwise supported in Python. The following are hence not supported by dafny-of-python.
- for loops
- continue statements
- non-call expressions as statements • tuples with a single element

### Typing Requirements
*dafny-of-python* requires program to be well-typed as enforced by the Mypy typechecker. This includes complete type annotations to be specified for functions, in accordance with PEP 484. As Dafny is a statically typed language, this information is directly used in the translation and is crucial for emitting valid Dafny programs.

This introduces the following differences from regular Python program:
- Variables can only have single type throughout the program, unless they are redeclared
- Lists are homogenous, supporting elements of only a single type. This does not include tuples, which can be
polymorphic.

### Specifications
*dafny-of-python* introduces specification constructs for programs to be verified. For simplicity, these do not deviate from their equivalents in Dafny. Additionally, in order to enable the Python programs to remain executable without modification, the specification constructs are supported via single line comments which immediately precede the language constructs for which they are used. An excellent tutorial covering these specification constructs is provided at [MSR Dafny Tutorial](https://rise4fun.com/Dafny/tutorial).

The following specification constructs are supported by *dafny-of-python*:
| Specification Construct | Construct(s) To Use With |                          Purpose                          |
|:-----------------------:|:----------------------:|:---------------------------------------------------------:|
|       precondition      |        function        |   conditions that must hold when the function is called   |
|      postcondition      |        function        | conditions that must hold after the function has executed |
|       reads clause      |  function, while loop  |              memory locations allowed to read             |
|     modifies clause     |  function, while loop  |             memory locations allowed to modify            |
|     decreases clause    |  function, while loop  |     expression which decreases, to ensure termination     |
|        invariant        |       while loop       |    condition that holds at every iteration of the loop    |


### Lists
Supporting lists has the following requirements:
- Mutability
- Methods, such as append and sort
- Primitive operations, such as `+` which is used to concatenate two lists

While Dafny supports arrays which are mutable, their operations do not correspond to lists in Python. As such, lists are supported via the following:
1. a list class specified in Dafny
2. rewriting lists to make use of the specified list class
Currently, lists are the only mutable data structure supported. Support for other data structures can be added in a similar manner. 

[Here is the complete list specification](https://github.com/arsalanc-v2/dafny-of-python/tree/master/src/libs/run/list.dfy)

#### List Class
The list class specifies a generic parameter for its elements and internally makes use of a sequence to store them. It supports all methods of Python’s list class except for `sort`. In the case of `sort`, since the elements are of a generic type, a general comparison function cannot be used. Where possible, preconditions are specified in order to restrict the possible uses. For instance, the `pop` method specifies that the length of the list should be greater than one so that a verification will be raised if it is not:
```Dafny
method pop() returns (popped: T)
  requires |lst| > 0
  modifies this
  ensures lst == old(lst)[0..|old(lst)| - 1] ensures popped == old(lst)[|old(lst)| - 1]
{
  popped := lst[|lst| - 1];
  lst := lst[0..|lst| - 1]; 
}
```

#### Rewriting Lists
In rewriting Python lists to correspond to the Dafny list class, the following operations are performed:
1. for every literal list such as `[1, 2, 3]`, an assignment statement is created whose right-hand expression is a call to the list constructor. The literal list is then replaced with the assignment’s identifier
2. subscripts are converted to their corresponding to method call in the list class `[0..3]` would be converted to `.range(0, 3)`
3. the Python built-in function `len` is converted to the `len` method of the list class. `len([1, 2, 3])` would be converted to `[1, 2, 3].len()`.

#### Primitive Operations
To extend primitive operation support for datastructures, type inference can be used to recognize recognize these operations involving datastructures and rewrite them accordingly. This remains to be implemented.

### Built-Ins
Together with the translated user program, a set of functions specified in Dafny is also appended before the Dafny verifier is executed. These functions correspond to built-in functions in Python and enables them to be incorporated as part of the verification process. Currently, `map` and `filter` are supported. 

[Here are the built-in specifications](https://github.com/arsalanc-v2/dafny-of-python/tree/master/src/libs/run/prelude.dfy)

### Reserved Keywords
- `res`: used as the name for the result parameter of every method


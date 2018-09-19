# Features & Syntax (0.5.1)

CCL is based on the C family of languages. As it is not intended to be a complete standalone language, it is lacking a few features that come built in to most modern programming languages.

## Operators
Most of the supported operators should be familiar, as they are the same as most popular languages 

### Unary

`-x` Negate

`!x` Not (Bool)

### Binary

`x + y` Addition

`x - y` Subtraction

`x * y` Multiplication

`x / y` Division

`x ** y` Exponent (x to the y power)

## Variables

### Types

CCL mostly behaves like a strongly typed language, there are a few cases that it does not. Variables that are primitive types are declared at "compile" time and cannot be dynamically created on the heap. Primitive types are strongly typed  _(technically, they are on the heap but not from the point-of-view of the interpreted CCL script)_

The supported primitive types are:
* bool
* int
* float
* string

You can also declare a variable without a predefined type as `var`

Var types are weakly typed and do not have to reference a primitive type. Under the hood, they are objects, and can point to any object type.

`var x = 1`

### Arrays

Arrays are declared by putting brackets after a variable declaration's type. The array bounds must be specified at "compile" time, and cannot be changed while the script is running. The array size must be defined by a numeric constant

`int[10] arr; \\ valid array declaration`

`string[100] arr2; \\ valid array declaration` 

`int arr[10]; \\ invalid array declaration` 

`int[] arr = new int[10]; \\ invalid array declaration`





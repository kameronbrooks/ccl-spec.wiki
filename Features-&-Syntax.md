# Features & Syntax (0.5.1)

CCL is based on the C family of languages. As it is not intended to be a complete standalone language, it is lacking a few features that come built in to most modern programming languages. 

It is object-oriented, but you cannot define or create new objects with CCL alone. 

You can pass methods in from the context, but you cannot create new functions with CCL. 


## Operators
Most of the supported operators should be familiar, as they are the same as most popular languages 

### Unary

`-x` Numeric Negate

`!x` Boolean Negate (Not)

_(implicit increment and decrement by 1, not supported)_
```c
++x // Not supported
x++ // Not supported
--x // Not supported
x-- // Not supported
```

### Arithmetic 

```x + y``` Addition

```x - y``` Subtraction

```x * y``` Multiplication

```x / y``` Division

```x ** y``` Exponent (x to the y power)

```x % y``` Modulo (the remainder of x / y)

### Logic

```x && y``` And

```x || y``` Or

### Comparison

```x == y``` Equals

```x != y``` Not Equals

```x > y``` Greater Than

```x < y``` Less Than

```x >= y``` Greater Than or Equal To

```x <= y``` Less Than or Equal To

### Assignment


```x = y``` Assign

```x += y``` Increment and Assign
_(x = x + y)_

```x -= y``` Decrement and Assign
_(x = x - y)_

```x *= y``` Multiply and Assign
_(x = x * y)_

```x /= y``` Divide and Assign
_(x = x / y)_

### Arrays

```x[y]``` Array Access

```x :: arr``` In-Set (return true if array contains element) _New*_

```x !:: arr``` Not-In-Set (return false if array contains element) _New*_

### Member Access

```y.x``` Member Access  

_(access the property or method 'x' on object 'y')_

```y?.x``` Null Conditional Member Access _Not Supported Yet_

_access the property or method 'x' on object 'y' if x exists and is not null. If conditions are not met, the statement is aborted without throwing an exception._

## Variables

### Types

CCL mostly behaves like a strongly typed language, there are a few cases that it does not. Variables that are primitive types are declared at "compile" time and cannot be dynamically created on the heap. Primitive types are strongly typed  _(technically, they are on the heap but not from the point-of-view of the interpreted CCL script)_

The supported primitive types are:
* bool
* int
* float
* string

You can also declare a variable without a predefined type as `var`

Var types are weakly typed and can reference primitive, object, and array types. Under the hood, they are objects, and can point to any object type.

`var x = 1`

### Casting
You can cast objects and primitives to other primitive types

```c
int x = (int)1.1;     //int
float y = (float)x;   //float
int w = (int)"123";   //int
bool z = (bool)1.1;   //bool
```

variables that do not have a type that can be determined at "compile" time, must be cast to appropriate types in order to work correctly. If `vec.x` is passed in via the context, its type cannot be known at "compile" time. Often, the reference type can be inferred by the context. For example:

```c
return 1 + vec.x;    // implicit cast, 1 is an int so it is assumed that vec.x is an int
```

But imagine this scenario, what type is the expression?

```c
return vec.x + vec.x;           // error: ambiguous, the type of vec.x is not known at "compile" time

return (int)vec.x + (int)vec.x; // ok! explicitly cast to int
```

Implicit casting will work, if the actual object that the reference points to matches the correct datatype. You cannot implicitly cast to a different type, that will result in a runtime invalid cast error.
For example, if `vec.x` is a float

```c
return "hello " + vec.x;         // invalid cast error, the compiler assumes that vec.x is a string

return "hello" + (string)vec.x; // Ok! explicit cast to type
```

### Literals

**Boolean**
Booleans are lower case, like C

```
true
false
````

**Numbers**
Integers and floats are supported. Doubles and longs are not supported_(yet..)_

If a number literal has a radix point than it is treated as a float, otherwise it is an int

```c
0   // int
0.0 // float
1   // int 
1.2 // float
```

**Strings**
Strings can be surrounded with double or single quotes
```javascript
"string"
'this is a string'
```

### Arrays

Arrays are declared by putting brackets after a variable declaration's type. The array bounds must be specified at "compile" time, and cannot be changed while the script is running. The array size must be defined by a numeric constant. Arrays cannot have elements of different types, all elements must be the same type. _Unless you use an object array_ `object[]`

**Valid Array Declaration**
```c
int[10] arr;
string[100] arr2;
int[4] arr3 = [0, 1, 2, 3];
```

**Invalid Array Declarations**
```c
int arr[10];
int[] arr = new int[10];
```
**Array Literals**
```javascript
[0, 1, 2, 3] // int array
[0.0, 1.1, 2.2, 3.3] // float array
["hello", "world"] // string array
```

_Side Note: Why did I choose to use `[]` instead of `{}` for array literals?_

_This is one thing that I like about javascript syntax, so I decided to incorporate that syntax into this language. And it is also easier, as curly braces have several uses already. I did not want to have the compiler have to figure out if it was supposed to be a new block scope or the beginning of an array literal..._

## Control Logic

Control logic is mostly the same as C

### If

```c#
// if
if(x == 1) {
   //...
}

// if else
if(x == 1) {
   //...
} else {
   //...
}

// if else if else
if(x == 1) {
   //...
} else if(x == 2) {
   //...
} else {
   //...
}
```

_An else statement can technically be followed by a different statement, which could lead to interesting things like:_

```c# 
if(arr == null) {
   print("arr is null");
} else for(int i = 0; i < arr.length; i += 1) {
   print("array element!");
}
```

### While

```c
while(true) {
    //...
}
```
### Do-While

Not yet supported

### For

```c
for(int i = 0; i < x; i += 1) {
   //...
}
```

### Foreach/For-In/For-of

Not supported


## Scope

CCL supports block scoping

```c
string s = "hello"
{
   string t = s + " world"; // t = "hello world"
}
print(t);                   // t is undefined in current scope
```

That means for loops, while loops, if statements, else statements, and elseif statements have their own scope. Variables declared inside of a block `{ }` are not available outside of the brackets.

```c
for(int i=0; i < 10; i += 1) {
   print(i);                // i is defined
}
print(i)                    // i is not defined in current scope
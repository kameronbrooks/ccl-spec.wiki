# Features & Syntax (1.0.0)

CCL is based on the C family of languages. As it is not intended to be a complete standalone language, it is lacking a few features that come built in to most modern programming languages. 

It is object-oriented, but you cannot define or create new objects with CCL alone. 

You can pass methods in from the context, but you cannot create new functions with CCL. 


## Operators
Most of the supported operators should be familiar, as they are the same as most popular languages 

### Unary

`-x` Numeric Negate

`!x` Boolean Negate (Not)

`x++` Post Increment

`x--` Post Decrement

_(pre increment operators not supported)_
```c
++x // Not supported
--x // Not supported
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

### Bitwise

```x & y``` Bitwise And

```x | y``` Bitwise Or

```x ^ y``` Bitwise XOr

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

```arr1 := arr2``` Array Copy (copies the contents of arr2 into arr1) _New*_ _Coming Soon_

### Member Access

```y.x``` Member Access  

_(access the property or method 'x' on object 'y')_

```y?.x``` Null Conditional Member Access _Not Supported Yet_

_access the property or method 'x' on object 'y' if x exists and is not null. If conditions are not met, the statement is aborted without throwing an exception._

## Variables

### Types

CCL mostly behaves like a strongly typed language, there are a few cases that it does not. Variables that are primitive types are declared at "compile" time and cannot be dynamically created on the heap. Primitive types are strongly typed  _(technically, they are on the heap but not from the point-of-view of the interpreted CCL script)_

The default supported primitive types are:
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

ints can also be represented in hex
```c
0x00 // int (0)
0x0F // int (15)
0xFF // int (255)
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

Arrays are reference types, so while it is true that you cannot change the size of an array at run-time, you can still assign an array variable to another array of a different size.

```javascript
int[10] arr;      // arr points to an array of int[10]

arr = [0,1,2,3];  // arr now points to a new array of int[4];
                  // The old array of int[10] is forgotten and will be cleaned up by the garbage collector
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

### Return 

return stops the execution of the script, and can be used to return a value to the calling application
```c#
return; // exits the script 
```

```c#
return 1; // exits the script and returns 1 to the calling application
```

### Require

```c#
require "MyContext";
```

Specifies the accepted type of context class. If there is a `require` statement in your script, you will only be able to pass in contexts that match the specified type. Otherwise you will get a run-time exception. If no require statement is specified, you can try to pass in any context object.

## Variable Scope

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
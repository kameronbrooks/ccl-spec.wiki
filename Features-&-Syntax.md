# Features & Syntax (0.5.1)

CCL is based on the C family of languages. As it is not intended to be a complete standalone language, it is lacking a few features that come built in to most modern programming languages.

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


### Member Access

```y.x``` Member Access  

_(access the property or method 'x' on object 'y')_

```y?.x``` Null Conditional Member Access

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

Arrays are declared by putting brackets after a variable declaration's type. The array bounds must be specified at "compile" time, and cannot be changed while the script is running. The array size must be defined by a numeric constant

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
[0,1,2,3] // int array
[0.0,1.1,2.2,3.3] // float array
["hello", "world"] // string array
```

## Control Logic

Control logic is mostly the same as C

### If

```c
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
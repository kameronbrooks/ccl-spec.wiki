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

- - -

### Arithmetic 

```x + y``` Addition

```x - y``` Subtraction

```x * y``` Multiplication

```x / y``` Division

```x ** y``` Exponent (x to the y power)

```x % y``` Modulo (the remainder of x / y)

- - -

### Logic

```x && y``` And

```x || y``` Or

- - -

### Bitwise

```x & y``` Bitwise And

```x | y``` Bitwise Or

```x ^ y``` Bitwise XOr

- - -

### Comparison

```x == y``` Equals

```x != y``` Not Equals

```x > y``` Greater Than

```x < y``` Less Than

```x >= y``` Greater Than or Equal To

```x <= y``` Less Than or Equal To

- - -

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

- - -

### Arrays

```x[y]``` Array Access

```x :: arr``` In-Set (return true if array contains element) _New*_

```x !:: arr``` Not-In-Set (return false if array contains element) _New*_

```x..y``` Interp (create an inclusive list of integers from x to y) _New*_

- - -

### Member Access

```y.x``` Member Access  

_(access the property or method 'x' on object 'y')_

```y?.x``` Null Conditional Member Access _Not Supported Yet_

_access the property or method 'x' on object 'y' if x exists and is not null. If conditions are not met, the statement is aborted without throwing an exception._

- - -

# Features & Syntax (1.0.0)

CCL is based on the C family of languages. As it is not intended to be a complete standalone language, it is lacking a few features that come built in to most modern programming languages. 

It is object-oriented, but you cannot define or create new objects with CCL alone. 

You can pass methods in from the context, but you cannot create new functions with CCL. 


[Operators](https://github.com/kameronbrooks/ccl-spec/wiki/Features---Operators)

[Variables & Types](https://github.com/kameronbrooks/ccl-spec/wiki/Features---Variables-&-Types)

[Control Statements](https://github.com/kameronbrooks/ccl-spec/wiki/Features---Control-Statements)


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
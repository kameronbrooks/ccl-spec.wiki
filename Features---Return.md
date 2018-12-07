### Return 

## Return Statements in the Global Scope

return stops the execution of the script, and can be used to return a value to the calling application
```c#
return; // exits the script 
```

```c#
return 1; // exits the script and returns 1 to the calling application
```

## Return Statements in a Function Definition

return stops the execution of a function, and returns the specified value to the caller

```c#
string func() {
   return "hello";
}

string val = func();  // set val to the value that is returned by func
```
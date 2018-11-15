## Variable Scope

CCL supports block scoping

```c
string s = "hello";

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
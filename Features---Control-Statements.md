## Control Statements

### If/Else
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

_An else statement can technically be followed by a different statement, which could allow interesting things like:_

```c# 
if(arr == null) {
   print("arr is null");
} else for(int i = 0; i < arr.length; i += 1) {
   print("array element!");
}
```

- - -

### While

```c
while(true) {
    //...
}
```

- - -

### Do-While

Not yet supported

- - -

### For

```c
for(int i = 0; i < x; i += 1) {
   //...
}
```

- - -

### Foreach/For-In/For-of

Not supported

- - -

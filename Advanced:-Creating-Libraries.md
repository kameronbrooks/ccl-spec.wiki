# Creating Libraries to Extend Functionality 

Libraries can be added to the CCL assembly that add new datatypes and functions. Creating a library can be a bit of work but can be really rewarding if you need custom data types in your CCL scripts. This would mean that your script has the ability to declare variables of custom datatypes and maintain compile-time type with custom objects. _What does that mean?_

## Why Would I Want to Make a Library?

Here is a quick example:

Vanilla (no custom types):

```c#
var matrix = GetMatrix4x4();     // Gets an object reference from a method on the context called GetMatrix4x4
float x = (float)matrix.a0 + (float)matrix.a0; // have to be cast to float, compiler does not know the type
```

Custom Matrix4x4 Type

```c#
Matrix4x4 matrix;                 // The matrix4x4 type is recognized as part of the language and the constructor is called
float x = matrix.a0 + matrix.a0;  // Does not need to be cast, compiler knows type at compile-time
```

In the first example above, you can create a object by using a method on the context and then store it in a `var` reference. This is alright, but at compile-time, the compiler has no idea what type of object is stored in the reference. That means that you have to cast references to the type that you think they are supposed to be. 

In the second example, the compiler knows how to directly work with the `Matrix4x4` type, including any custom operators that work on matrix types. All the datatypes of the Matrix4x4 class are known at compile-time, no casts are needed. So this is going to be faster performance-wise and easier to work with in your scripts.

## Example Library

For this example, lets say that I want to use the `IntVector2` class. An `IntVector2` is basically just 2 ints `x` and `y`

First, create the Library object

```c#
public class IntVector2Lib {

}
```

We are off to a good start.

Next, we need to a public sub-type to the `IntVector2Lib` class, this sub-type needs to inherit from the `TypeDef` class

```c#
public class IntVector2Lib {
   // ...
   
   // Custom Type Definition
   public class IntVector2TypeDef : TypeDef {

      // Return the system.type of the custom data type
      public override Type type
      {
         get
         {
             return typeof(IntVector2);
         }
      }

      // Return the name of the type
      public override string name
      {
          get
          {
              return "IntVector2";
          }
      }

      public override object Cast(object arg, CompilerData _internal)
      {
          // Create a function that lets you cast other types to this type
          //..
      }

      // specify a function that casts Func<IntVector2> to Func<object>
      public override Func<object> ToGenericFunction(object arg, CompilerData _internal)
      {
         if (arg.GetType() == typeof(Func<IntVector2>))
         {
            return () =>
            {
               return ((Func<IntVector2>)(arg))();
            };
         }
         return () =>
         {
            return arg;
         };

      }

      // Create the default constructor for the type
      public override Func<object> DefaultConstructor()
      {
         return () => { return new IntVector2(); };
      }     
   }

   //...

}
```


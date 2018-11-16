### Require

```c#
require "MyContext";
```

Specifies the accepted type of context class. If there is a `require` statement in your script, you will only be able to pass in contexts that match the specified type. Otherwise you will get a run-time exception. If no require statement is specified, you can try to pass in any context object.

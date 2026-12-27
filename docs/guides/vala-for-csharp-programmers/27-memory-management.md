# Memory Management

C#: Garbage collection

NeoVala: Automatic reference counting

This has both 
[advantages and disadvantages](https://en.wikipedia.org/wiki/Reference_counting#Advantages_and_disadvantages).
Reference counting is deterministic, but you can form reference cycles
in some cases. In these cases you must use 
[weak references](https://en.wikipedia.org/wiki/Weak_reference) in order to
break those cycles. The NeoVala keyword for this is `weak`.

See [NeoVala memory management](../memory-management).

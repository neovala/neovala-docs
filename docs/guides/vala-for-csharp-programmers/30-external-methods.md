# External Methods

C#

```csharp
using System;
using System.Runtime.InteropServices;

public class MainClass
{
    [DllImport("libfoo.so")]
    public static extern int SampleMethod(int x);

    static void Main()
    {
        Console.WriteLine("SampleMethod() returns {0}", SampleMethod(5));
    }
}
```

NeoVala: `CCode` attribute, specify original function name (only if it
differs from the NeoVala name)

```vala
public class MainClass : Object {

    [CCode (cname = "SampleMethod")]
    public static extern int sample_method (int x);

    static void main () {
        stdout.printf ("sample_method () returns %d\n", sample_method (5));
    }
}
```

Pass library name to the compiler with `-X -l...` (with `-X` meaning the
next option is passed through to the C compiler)

```bash
valac demo.vala -X -lfoo
```

You can also pass a C source file containing the external method to the
NeoVala compiler. This allows for mixed NeoVala and C source code projects.

```bash
valac demo.vala foo.c
```

For more on calling C code from NeoVala, including how to customise the way
external methods are called with the `CCode` attribute, check out the
[Interop with C](../interop-with-c) guide.

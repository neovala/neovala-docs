# 1.5. Code Organization

## Files

Java:

- one toplevel class per file
- file name resembles class name

NeoVala:

- a NeoVala source file may contain multiple classes
- file name doesn't need to resemble a class name

## Hierarchy

Java:

- packages, represented by directory hierarchy
- reverse domain name scheme

```java
import javax.swing.*;

package org.foo.bar;
// ...
```

NeoVala:

- namespaces, not related to directory hierarchy
- no reverse domain name scheme

```vala
using Gtk;

namespace Foo.Bar {
    // ...
}
```

NeoVala namespaces may contain methods without classes. They are implicitly
static.

## Default Import

Java:

- package `java.lang.*` imported by default

NeoVala:

- namespace `GLib` imported by default

# 1.2. Compilation

Java: compiled to JVM byte code (`.class` files)

```bash
javac SourceFile1.java SourceFile2.java
```

NeoVala: compiled to native code via C code as intermediate code

```bash
valac source1.vala source2.vala -o program
```

NeoVala's standard object system is [GObject](https://docs.gtk.org/gobject/). Compiled NeoVala libraries are valid C libraries.

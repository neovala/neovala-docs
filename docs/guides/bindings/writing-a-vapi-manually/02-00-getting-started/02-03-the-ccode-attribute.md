# 2.3. The CCode Attribute

NeoVala generates C code in a certain style, examples are NeoVala following
its own naming conventions and the ordering of automatically generated
parameters. The `CCode` attribute provides fine control of the C code
produced by NeoVala and will be used extensively when binding a C library
that uses its own conventions.

The `CCode` attribute will be used for:

-   including a C header file
-   converting from NeoVala naming conventions to a library's naming
    conventions
-   binding a library to NeoVala's assisted memory management
-   controlling the position of function call arguments, especially NeoVala
    generated arguments
-   overcoming various edge cases

These are introduced at the relevant points throughout the tutorial. For
a single reference see the 
[NeoVala Manual Attributes Section](https://gnome.pages.gitlab.gnome.org/vala/manual/attributes.html).

# Documentation
We use documentation comments for clarifying interfaces (so-called "Black Box").

Generated documentations are available on [GitHub Pages](https://ryonakano.github.io/konbucase/), which is updated per release of the app.
You can also generate documentation locally with the mentioned steps below.

You can refer to them to help your coding and you should edit them if you change the internal behavior
or the interface of methods.

## Generate Documentation From Source Code
Building the source code with the option `doc` to `true` will generate HTML documentation.

You'll need the following extra dependencies to generate documentation:

* gtk-doc-tools

Assuming that you've already built the project as written in the [README](../README.md#from-source-code-native):

```bash
meson configure builddir -Ddoc=true
meson compile -C builddir
meson install -C builddir
xdg-open /usr/share/gtk-doc/html/konbucase/index.html
```

## Edit Documentation Comments
You should edit documentation comments if you:

* change internal behavior of existing methods
* change interface (parameters, the return value, etc.) of existing methods
* add new methods, classes, structs, etc.

You should clarify the behavior, parameters, and the return value in case of methods. Here is an example:

```c
/**
 * my_object_equal:
 * @self: a `MyObject`
 * @other: (transfer none): another `MyObject`
 *
 * Checks if @self and @other contains the same values.
 *
 * Returns: `TRUE` if @self and @other contains the same values
 */
gboolean
my_object_equal (MyObject *self,
                 MyObject *other)
{
```

Refer to [Documentation of GTK-Doc](https://gitlab.gnome.org/GNOME/gtk-doc#documentation) for available markups.

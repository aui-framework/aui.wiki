In AUI, layout building consists of layout managers. Layout manager determines position and size of container's children
views. A container is a view that consists of other views, called children. In general layout manager does not allow
going beyond the border of the container. A container can be child of a container i.e., nesting is allowed.

# Common layouts

## Horizontal layout

![Horizontal layout](https://github.com/aui-framework/aui/raw/master/docs/imgs/horizontal.jpg)

Horizontal layout manager places views in a row, fitting their height to the container's height. Horizontal layout
expands last view in a row to match the right side of the container.

Example:

```c++
setContents(
    Horizontal {
        _new<AButton>("1"),
        _new<AButton>("2"),
        _new<AButton>("3"),
    }
);
```

Note: when compiling this example don't forget to include `AButton`: `#include <AUI/Views/AButton.h>`.
`aui.preview` ignores insufficient includes.

![Horizontal layout](https://github.com/aui-framework/aui/raw/master/docs/imgs/Screenshot_20210714_035347.png)

## Vertical layout

![Vertical layout](https://github.com/aui-framework/aui/raw/master/docs/imgs/vertical.jpg)

Vertical layout manager places views in a column, fitting their width to the container's width.

Example:

```c++
setContents(
    Vertical {
        _new<AButton>("1"),
        _new<AButton>("2"),
        _new<AButton>("3"),
    }
);
```

![Vertical layout](https://github.com/aui-framework/aui/raw/master/docs/imgs/Screenshot_20210714_040046.png)


## Stacked layout

We already have encountered the first use case of stacked layout - centering. The second purpose of stacked layout is stacking
views above/below each other. In this example we have some picture as a background and a letter as some content. We want
to display letter on the background.

![Vertical layout](https://github.com/aui-framework/aui/raw/master/docs/imgs/stacked2.jpg)

Also, using stacked layout we can display some overlay above application to display some dialog.


# Layout combination

Since container can be child of other container, we can create complex UIs using basic layout managers. Let's take a
look at the example:

```c++
setContents(
    Vertical {
        _new<AButton>("Up"),
        _new<AButton>("Left"),
        _new<AButton>("Right"),
        _new<AButton>("Down"),
    }
);
```

![example](https://github.com/aui-framework/aui/raw/master/docs/imgs/Screenshot_20210714_041617.png)

We want to place `Left` and `Right` buttons on single row. Using nesting, it's quite simple:


```c++
setContents(
    Vertical {
        _new<AButton>("Up"),
        Horizontal {
            _new<AButton>("Left"),
            _new<AButton>("Right"),
        },
        _new<AButton>("Down"),
    }
);
```

It produces the output we want:

![example](https://github.com/aui-framework/aui/raw/master/docs/imgs/Screenshot_20210714_041807.png)

## Expanding and `let` syntax

Continuing example above, let's add a new button with expanding between `Left` and `Right` buttons:

```c++
setContents(
    Vertical {
        _new<AButton>("Up"),
        Horizontal {
            _new<AButton>("Left"),
            _new<AButton>("Center"),
            _new<AButton>("Right"),
        },
        _new<AButton>("Down"),
    }
);
```

![example](https://github.com/aui-framework/aui/raw/master/docs/imgs/Screenshot_20210714_172559.png)

Expand our form using black angle icon in the bottom right corner.

![example](https://github.com/aui-framework/aui/raw/master/docs/imgs/Screenshot_20210714_172900.png)

Horizontal layout manager expanded the last button in a row. We can override this behaviour specifying the views we want
to expand. To do this, call the `AView::setExpanding(vec2)` function. We need to embed `Center` button to some variable in order to call its functions.

```c++
auto center = _new<AButton>("Center");
center->setExpanding(true);
setContents(
    Vertical {
        _new<AButton>("Up"),
        Horizontal {
            _new<AButton>("Left"),
            center,
            _new<AButton>("Right"),
        },
        _new<AButton>("Down"),
    }
);
```

It's much more convenient to use AUI's `let` syntax to call some methods on object without embedding them to variables. It's similar to Kotlin's `let` or `apply`. Inside `let` block you receive `it` variable which is object to the left of `let` keyword.

This line

```c++
_new<AButton>() let { it->setExpanding(true); };
```

is similar to

```c++
auto button = _new<AButton>();
button->setExpanding(true);
```

, but you can place `let` operator inside function call or UI building. Let's finalize our example:

```c++
setContents(
    Vertical {
        _new<AButton>("Up"),
        Horizontal {
            _new<AButton>("Left"),
            _new<AButton>("Center") let { it->setExpanding(true); },
            _new<AButton>("Right"),
        },
        _new<AButton>("Down"),
    }
);
```

This code is simpler but produces the same result.

Returning to expanding, we can specify expanding to the several or all views. In this case AUI resizes your views in fraction:

```c++
setContents(
    Vertical {
        _new<AButton>("Up"),
        Horizontal {
            // 1 equals true
            _new<AButton>("Left") let { it->setExpanding(1); },
            _new<AButton>("Center") let { it->setExpanding(1); },
            _new<AButton>("Right") let { it->setExpanding(1); },
        },
        _new<AButton>("Down"),
    }
);
```

![example](https://github.com/aui-framework/aui/raw/master/docs/imgs/Screenshot_20210714_175401.png)

All buttons shared the space. Since we set the same expanding, they took the same space.
Left - 1/3, Center - 1/3, Right - 1/3. '3' is the sum of all expanding in the row.

We can specify the bigger expanding for the `Center` button:

```c++
setContents(
    Vertical {
        _new<AButton>("Up"),
        Horizontal {
            _new<AButton>("Left") let { it->setExpanding(1); },
            _new<AButton>("Center") let { it->setExpanding(2); },
            _new<AButton>("Right") let { it->setExpanding(1); },
        },
        _new<AButton>("Down"),
    }
);
```

![example](https://github.com/aui-framework/aui/raw/master/docs/imgs/Screenshot_20210714_180105.png)

Left - 1/4, Center - 2/4, Right - 1/4. '4' is the sum of all expanding in the row.

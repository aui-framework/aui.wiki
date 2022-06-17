Language feature emulation is a set of functionality that introduces non-standard syntax which seems like the C++ features.

# Null safety

Provides nullsafe call support.

## without
```cpp
if (getAnimator()) getAnimator()->postRender(this);
```

## with

```cpp
nullsafe(getAnimator())->postRender(this);
```

which is shorter, avoids code duplication and calls `getAnimator()` only once because `nullsafe` expands to:

```cpp
if (auto& _tmp = (getAnimator())) _tmp->postRender(this);
```


Since `nullsafe` is a macro expanding to `if`, you can use `else` keyword:

```cpp
nullsafe(getWindow())->flagRedraw(); else ALogger::info("Window is null!");
```

and even combine multiple `nullsafe` statements:

```cpp
nullsafe(getWindow())->flagRedraw(); else nullsafe(AWindow::current())->flagRedraw();
```

# let

`let` allows to call methods of newly created objects right in place. For example:

```cpp
auto tf = _new<ATextField>();
tf->setText("Hello!");
```

can be simplified to:

```cpp
auto tf = _new<ATextField>() let { it->setText("Hello!"); };
```

It's especially useful when building user interfaces.

## without

```cpp
auto tf1 = _new<ATextField>();
tf1->setText("Hello!");
// confusing
auto tf2 = _new<ATextField>();
tf2->setText("World!");

setContents(Vertical {
    tf1,
    tf2,
});
```

## with
```cpp
setContents(Vertical {
    _new<ATextField>() let { it->setText("Hello!") },
    _new<ATextField>() let { it->setText("World!") },
});
```

# do_once

Guarantees that the following code block will be executed only once per application execution.

## without

```cpp
static bool done = false;
if (!done) {
    done = true;
    std::printf("Only once!");
}
```

## with

```cpp
do_once {
    std::printf("Only once!");
}
```

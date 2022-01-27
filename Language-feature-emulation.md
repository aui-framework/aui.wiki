Language feature emulation is a set of functionality that introduces non-standard syntax which seems like the C++ features.

# Null safety

The following code:
```cpp
if (getAnimator()) getAnimator()->postRender(this);
```

can be simplified to:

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

It's especially useful when building user interfaces. Without `let`:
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

with `let`:
```cpp
setContents(Vertical {
    _new<ATextField>() let { it->setText("Hello!") },
    _new<ATextField>() let { it->setText("World!") },
});
```


# Code style
AUI's code should be kept with the following code style:
- `No tabs`; only four spaces
- Row length: up to `120` characters
- Class names: `CamelCase`. Every framework public API class name starts with capital '`A`'. Use `GenericSpecific` pattern
  (`EventClose`, not `CloseEvent`, `PacketConnect`, not `ConnectPacket`). Using that convention files group nicely in
  file lists.
- Functions, variables: `lowerCamelCase`
- Constants: `UPPER_SNAKE_CASE`
- Member fields: `m...` (`lineNumber` -> `mLineNumber`)
- Getters: `...` (`lineNumber` -> `lineNumber()`, (field: `mLineNumber` )
- Getters: `set...`/`with...` (`lineNumber` -> `setLineNumber(...)`, `accessible` -> `withAccessible(...)`)
- Structures: commonly holds some data and does not have member functions; `CamelCase`.
              Also used for stl-like functionality (AUI/Traits), in that case, `snake_case` used
              for file names, struct name and its member functions.
- Constructors and setters: move semantics. This allows caller to choose whether copy or move the passed object
- Use const and noexcept whenever possible
- Tend to not to use macros
- Use `#pragma once` instead of C-style include guards
- Use Doxygen
- Avoid global functions (at least put them to namespaces)


Basic example:
```cpp
class User {
private:
  AString mUsername;

public:
  // User(const AString& username): mUsername(username) {} <--- outdated
  // use this instead:
  User(AString username) noexcept: mUsername(std::move(username)) {}

  [[nodiscard]
  const AString& username() const noexcept { // a typical getter; notice the const and noexcept keywords
    return mUsername;
  }

  void setUsername(AString username) noexcept { // a typical setter; also uses noexcept
    mUsername = std::move(username);
  }
};
```


# Assertions

The whole AUI framework's code filled with assertion checks so if you do something wrong the framework will tell you
about it. Also in AUI almost every assertion contains a quick tip how to solve the problem. It is recommended to you to
do the same. For example:

```cpp
assert(("AAbstractThread::processMessages() should not be called from other thread",
        mId == std::this_thread::get_id()));
```

The code above ensures that the function was not called from some other thread. As you can see, the tooltip is produced
using extra brace pair and `operator,`:

```cpp
assert(("your message", expression))
```

Do not put algorithm-necessary code inside `assert()` since asserts are removed in release builds on some compilers, i.e. don't `assert(("someAction failed!", someObject->someAction() != 0))` since it leads to hard-to-find bugs.

# STL-like functionality

It's hard to say which functionality can be called 'STL-like'. Commonly, any iterator-based algorithm (i.e. `aui::binary_search`), global functions, trait structs are STL-like functionality. The final goal is to avoid mixed-style expressions like `AString::const_iterator` which hurts eyes.

# Template metaprogramming

C++ template instantiation mechanism is Turing complete. However writing and understanding C++ template metaprogramming (TMP) code requires expert knowledge of C++ and a lot of time to understand. Use TMP deliberately.
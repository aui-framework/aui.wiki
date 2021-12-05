# Code style
AUI's code should be kept with the following code style:
- `No tabs`; only four spaces
- Row length: up to `120` characters
- Class names: `CamelCase`. Every framework class name starts with capital '`A`'. Use `GenericSpecific` pattern
  (`EventClose`, not `CloseEvent`, `PacketConnect`, not `ConnectPacket`). Using that convention files group nicely in
  file lists.
- Functions, variables: `lowerCamelCase`
- Constants: `UPPER_SNAKE_CASE`
- Member fields: `m...` (`lineNumber` -> `mLineNumber`)
- Getters: `...` (`lineNumber` -> `lineNumber()`, (field: `mLineNumber` )
- Getters: `set...`/`with...` (`lineNumber` -> `setLineNumber(...)`, `accessible` -> `withAccessible(...)`)
- Structures: commonly holds some data and does not have member functions; `CamelCase`.
              Also used for template-based functionality (like `stl`, `AUI/Traits/`), in that case, `snake_case` used
              for file names, struct name and its member functions
- Constructors: move semantics:
```cpp
class User {
private:
  AString mUsername;

public:
  // User(const AString& username): mUsername(username) {} <--- outdated
  // use this instead:
  User(AString username): mUsername(std::move(username)) {}
};
```


# Assertions

The whole AUI framework's code filled with assertion checks so if you do something wrong the framework will tell you
about it. Also in AUI almost every assertion contains a quick tip how to solve the problem. It is recommended to you to
do the same. For example:

```cpp
assert(("AAbstractThread::processMessages() should not be called from other thread" &&
        mId == std::this_thread::get_id()));
```

The code above ensures that the function was not called from some other thread. As you can see, the tooltip is produced
using brace pair and `operator&&`:

```cpp
assert(("your message" && expression))
```

Assertions work only if `CMAKE_BUILD_TYPE` set to `Debug`.
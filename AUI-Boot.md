AUI Boot is yet another package manager based on CMake. If a library uses CMake and it can be pulled using `git clone`, AUI Boot in 99% cases can provide it for you into your project. It downloads the library, compiles it and places it in `~/.aui` folder for future reuse.

# Importing AUI

```cmake
file(
    DOWNLOAD 
    https://raw.githubusercontent.com/aui-framework/aui/master/aui.boot.cmake 
    ${CMAKE_CURRENT_BINARY_DIR}/aui.boot.cmake)
include(${CMAKE_CURRENT_BINARY_DIR}/aui.boot.cmake)
auib_import(
    AUI https://github.com/aui-framework/aui 
    COMPONENTS core views)

aui_link(YOUR_APP PUBLIC aui::core
                         aui::views)
```

# Importing 3rdparty libraries

You can import any library that can be imported to your project by compiling it using CMake and finding it's package with `find_package`, i.e. Sentry:
```
# importing Sentry with AUI.Boot
auib_import(sentry https://github.com/getsentry/sentry-native
            CMAKE_ARGS -DSENTRY_BACKEND=crashpad)
target_link_libraries(YOUR_APP PUBLIC sentry::sentry)
```

# CMake commands

## auib_import

If needed, downloads and compiles project. Adds an `IMPORTED` target. Built on top of `find_package`.

### Signature
```cmake
auib_import(<PackageName> <URL>
            [VERSION version]
            [COMPONENTS components...])
```

### PackageName
Specifies the package name which will be passed to `find_package`.

### URL
URL to the git repository of the project you want to import.

### VERSION
Commit hash, tag or branch name to `checkout`.

### COMPONENTS
List of components to import which will be passed to `find_package`. Also, passed as semicolon-separated list to
dependency's `CMakeLists.txt` via `AUI_BOOT_COMPONENTS` variable. 
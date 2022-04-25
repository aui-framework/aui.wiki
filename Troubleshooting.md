In common removal CMake build directory solves 99% problems.

There're also special cases:

# Target <...> links to target <...> but the target was not found
Remove the `CMakeCache.txt` file.

# Static linked application became blurry and assets disappeared

Make sure you are using `aui_link` instead of `target_link_libraries`.
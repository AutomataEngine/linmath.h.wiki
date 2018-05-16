### About
automata-math is an upgraded version of linmath.h, which is compatible with the ANSI-C standard and C++.<br/>
It might not be fast, but it's small and maintainable than linmath.h. It can also be used as an alternative for GLM.

### Compile
For GCC, it is known to compile with the following compiler flags:<br/>
```-lm -Wall -Wextra -std=c89 -Wpedantic -Werror```

### Changes
Since the original linmath.h was written against the C99 standard, it isn't compatible with ANSI-C.<br/>
Besides, I found some useful functions to be missing. Therefore, I decided to port linmath.h to C89.

- Split header file into header and source
- Rewrote code to be compatible with C89 and C++
- Renamed various functions and parameters for concistency
- Added vec(_n_)_dot(vec(_n_) a, vec(_n_) b) function


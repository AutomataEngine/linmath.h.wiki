### Compile
For GCC, it is known to compile with the following compiler flags:<br/>
```-lm -Wall -Wextra -std=c89 -Wpedantic -Werror```

### Changes
Since the original linmath.h was written against the C99 standard, it wouldn't be compatible with C89 (ansi C).<br/>
Besides, I found some useful functions to be missing.

- Split header file into header and source
- Rewrote code to be compatible with C89 and C++
- Renamed various functions and parameters for concistency
- Added vec(_n_)_dot(vec(_n_) a, vec(_n_) b) function


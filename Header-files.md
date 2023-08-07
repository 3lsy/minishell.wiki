### Header directory
This is the [header directory](https://github.com/3lsy/minishell/tree/master/include)

#### Always include minishell.h
```C
#include "minishell.h"
```

#### Files
- [minishell.h](https://github.com/3lsy/minishell/blob/master/include/minishell.h)
- [eval.h](https://github.com/3lsy/minishell/blob/master/include/eval.h)
- [analyzer.h](https://github.com/3lsy/minishell/blob/master/include/analyzer.h)
- [libraries.h](https://github.com/3lsy/minishell/blob/master/include/libraries.h)

The minishell.h is what we will **always** include on every C source file.

The evaluator functions and structures must be inside *eval.h*.
The analyzer functions and structures must be inside *analyzer.h*.

The libraries.h are every external library needed to include. But they are already there.
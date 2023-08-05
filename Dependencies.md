### Missing readline library
```bash
./include/libraries.h:16:11: fatal error: 'readline/readline.h' file not found
# include <readline/readline.h>
          ^~~~~~~~~~~~~~~~~~~~~
```
#### Install the library
```bash
sudo apt-get install libreadline-dev
```
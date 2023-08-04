## Internal important functions

| C Function        | Description                                                 |
|-------------------|-------------------------------------------------------------|
| `<function>`      | <function description>                                      |

## External allowed functions

| C Function        | Description                                                 |
|-------------------|-------------------------------------------------------------|
| `readline`        | Read a line from the user input with editing support.       |
| `rl_clear_history`| Clear the history of previously entered lines in readline.  |
| `rl_on_new_line`  | Signal readline that the cursor is on a new line.          |
| `rl_replace_line` | Replace the current input line in readline.                |
| `rl_redisplay`    | Redisplay the current input line in readline.              |
| `add_history`     | Add a line to the history list in readline.                |
| `printf`          | Print formatted data to the standard output.               |
| `malloc`          | Allocate memory dynamically.                               |
| `free`            | Deallocate dynamically allocated memory.                   |
| `write`           | Write data to a file descriptor.                           |
| `access`          | Check user's permissions for a file.                       |
| `open`            | Open a file or create it if it doesn't exist.              |
| `read`            | Read data from a file descriptor.                          |
| `close`           | Close a file descriptor.                                   |
| `fork`            | Create a new process by duplicating the current process.   |
| `wait`            | Wait for any child process to terminate.                   |
| `waitpid`         | Wait for a specific child process to terminate.            |
| `wait3`           | Wait for child process termination with resource usage information. |
| `wait4`           | Wait for child process termination with additional options. |
| `signal`          | Set a signal handler for a specific signal.                |
| `sigaction`       | Set or get signal action.                                  |
| `sigemptyset`     | Initialize an empty signal set.                            |
| `sigaddset`       | Add a signal to a signal set.                              |
| `kill`            | Send a signal to a process.                                |
| `exit`            | Terminate the current process.                             |
| `getcwd`          | Get the current working directory.                         |
| `chdir`           | Change the current working directory.                      |
| `stat`            | Get file status.                                           |
| `lstat`           | Get symbolic link status.                                  |
| `fstat`           | Get file status from file descriptor.                      |
| `unlink`          | Delete a name from the file system.                        |
| `execve`          | Execute a program.                                         |
| `dup`             | Duplicate a file descriptor.                               |
| `dup2`            | Duplicate a file descriptor to a specific file descriptor number. |
| `pipe`            | Create a pipe (interprocess communication).                |
| `opendir`         | Open a directory for reading.                              |
| `readdir`         | Read a directory entry.                                    |
| `closedir`        | Close a directory stream.                                  |
| `strerror`        | Get string representation of error number.                 |
| `perror`          | Print error message to standard error.                     |
| `isatty`          | Check if a file descriptor refers to a terminal.           |
| `ttyname`         | Get the name of the terminal.                              |
| `ttyslot`         | Get the slot number of the current terminal in the tty database. |
| `ioctl`           | Control device (input/output) operations.                  |
| `getenv`          | Get the value of an environment variable.                  |
| `tcsetattr`       | Set terminal attributes.                                   |
| `tcgetattr`       | Get terminal attributes.                                   |
| `tgetent`         | Initialize the terminfo database.                          |
| `tgetflag`        | Get boolean terminfo capability.                           |
| `tgetnum`         | Get numeric terminfo capability.                           |
| `tgetstr`         | Get string terminfo capability.                            |
| `tgoto`           | Generate a cursor motion string.                           |
| `tputs`           | Output a string with terminal capabilities.                |

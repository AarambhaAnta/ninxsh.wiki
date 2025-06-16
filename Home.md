# 📦 Pre-requisits to Learn (Before or Along the Way)
| Topic                             | Use                         |
| --------------------------------- | --------------------------- |
| `fork()`, `exec()`, `wait()`      | Process creation/ execution |
| `dup2()`, `pipe()`                | Redirection & piping        |
| `signal()`                        | Handle Ctrl+C, Ctrl+Z       |
| `getcwd()`, `chdir()`, `getenv()` | Buit-in commands, paths     |
| Terminal I/O                      | Prompt handling             |
| File I/O                          | Logging (Optional)          |
| Makefiles                         | For build automation        |
| Git                               | For version tracking        |

---
# 📅 14-Day Development Roadmap

>**Track every day using Git Commits** (feature branch per module if you want). 

## Day 1: Project Kickoff
- [x] Create a new Git repo
- [x] Set up directory structure:
```less
ninxsh/
|-- src/
|	|--main.cpp    // Main loop
|	|--shell.cpp   // Shell class
|	|--command.cpp // Parsing + execution
|	|--executor.cpp// Implements Executor
|	|--builtin.cpp // Implements Builtins
|	|--utils.cpp   // Misc helpers
|	|--history.cpp // Optional
|-- include/
|	|--shells.hpp
|	|--command.hpp
|	|--executor.hpp
|	|--builtins.hpp
|	|--util.hpp
|	|--history.hpp
|-- Makefile
|-- README.md
|-- .gitignore
```
- [x] Implement basic REPL loop:
```cpp
while(1){
	print_prompt(1);
	read_input();
	parse_input();
	execute();
}
```
- [x] Milestone
	- [x] `shell::run()` reads and prints prompt
	- [x] Handle empty input
- [x] Git commits:
	- [x] `chore: initialize ninxsh project with structure`
	- [x] `feat: add REPL loop with prompt display`
```ad-important
Learn: `getline()`, string tokenization
```

## Day 2: Command Execution
- [x] Use `fork()` & `execvp()` to run external commands
- [x] Handle:
	- `ls`, `pwd`, `echo`, `date`, etc.
- [x] Basic error handling (invalid commands)

## Day 3: Built-in Commands (v1)
- [x] implement internal commands:
	- [x] `cd`
	- [x] `exit`
	- [x] `clear`
```ad-important
Learn: `chdir()`, `getenv()`
```

## Day 4: Path Resolution + Absolute/ Relative Handling
- [x] Handle commands in relative/ absolute paths
- [x] Expand environment variables like `~`, `$HOME`

## Day 5: I/O Redirection
- [x] Support:
	- [x] Output: `command > file.txt`
	- [x] Input: `command < file.txt`
- [x] Use `dup2()`
```ad-important
Learn: file descriptors, `open()`, `close()`
```

## Day 6: Pipes (`|`)
- [x] Support chaining commands:
	- [x] `ls -l | grep txt`
- [x] Use `pipe()` and multiple `fork()`s
```ad-important
Learn: piping, multi-process communication
```

## Day 7: Background Execution (`&`)
- [x] Handle `&` to run jobs in background
- [x] Print job PID
- [x] Avoid zombi processes using `waitpid()`

## Day 8: Signal Handling
- [ ] Handle `Ctrl+C` & `Ctrl+Z` properly
- [ ] Prevent shell from terminating
- [ ] Handle background process cleanup
```ad-important
Learn: `signal()`, `SIGINT`, `SIGTSTP`
```

## Day 9: Command History (Basic)
- [ ] Store previous N commands in memory
- [ ] Optional: Save/load history from file
```ad-important
Learn: File I/O, `fopen()`, `fgets()`
```

## Day 10: Advanced Built-in Commands
- [ ] Add:
	- [ ] `history`
	- [ ] `jobs`
	- [ ] `kill <pid>`
	- [ ] `fg`, `bg` (optional, stretch goal)

## Day 11: Terminal Improvements
- [ ] Improve prompt: `username@host:path$`
- [ ] Coloured prompt using ANSI escape codes
- [ ] Clear formatting bugs (like when piping)

## Day 12: Refactoring + Modularisation
- [ ] Split code into:
	- [ ] `input.c` - Reading input
	- [ ] `execute.c` - Forking + exec
	- [ ] `builtin.c` - Built-ins
	- [ ] `pipe.c`, `redirect.c`, `jobs.c`, ...
- [ ] Add headers in `include/`
```ad-important
Learn: Header files, modular C projects
```

## Day 13: Makefile + Polishing
- [ ] Create a `Makefile` to build your shell
- [ ] Final polish of README.md
- [ ] CLI arguments (e.g., `--version`, `--help`)

## Day 14: Final Testing + GitHub Push
- [ ] Test all features
- [ ] Create usage examples
- [ ] Push to GitHub with:
	- [ ] Good README
	- [ ] Features list
	- [ ] Build + run instructions


---
# 🔮 Future Improvements (Stretch Goals)
| Feature                                  | What It Adds                   |
| ---------------------------------------- | ------------------------------ |
| Command autocompletion (Using `readlin`) | UX boost                       |
| Scripting support                        | Run `.sh` scripts              |
| Aliases                                  | Like `ll` -> `ls -l`           |
| Tab completion                           | Advanced input handling        |
| `fg`/`bg` job control                    | Shell job management           |
| GUI shell dashboard                      | Visual stats (CPU, jobs, etc.) |

---
# 🧠 Resources
- [MIT Shell Lectures](https://missing.csail.mit.edu/2020/course-shell/)
- [Chatgpt](https://chatgpt.com/c/682d5c03-3198-800c-86f0-a9fc69a317fa)
- [Codecrafter Build your own shell](https://app.codecrafters.io/courses/shell/overview)


---
# 😘 Other Important Things

## 🔧 Commit Message Convention: `type: short summary`
| Type       | Use for...                                      |
| ---------- | ----------------------------------------------- |
| `feat`     | Adding a new feature (e.g., piping, prompt)     |
| `fix`      | Fixing a bug                                    |
| `refactor` | Code restructuring that doesn't change behavior |
| `docs`     | Updating the README or comments                 |
| `style`    | Formatting, spacing, indentation only           |
| `test`     | Adding/modifying tests                          |
| `chore`    | Build process, dependencies, misc               |
### ✍ Example Commit for `ninxsh`
```bash
feat: add basic command parsing and execution
feat: implement 'cd' as a built-in command
fix: resolve crash on empty input
refactor: modularize input & execution logic
style: Fix indentation & spacing in exec.c
docs: update README with usage instructions
chore: add Makefile for easier builds
```


# CommandRunner

A C programming project that explores executing Linux shell commands from C functions using `popen()` and `pclose()`.

## Overview

CommandRunner demonstrates how C programs can interact with the Linux command-line environment.

The project contains multiple approaches to executing shell commands:

- Calling individual command-handling functions.
- Using functions that accept different command arguments.
- Capturing command output through pipes.
- Organizing reusable functions using C header and source files.
- Building multiple executable targets with CMake.

The repository also includes a Bash script for network-search-related functionality.

## Features

- Execute Linux shell commands from C.
- Capture and display command output.
- Use reusable command-handling functions.
- Organize code across multiple header and implementation files.
- Build multiple C executables through CMake.
- Explore Bash scripting.

## Technologies Used

| Technology | Purpose |
|---|---|
| C | Main programming language |
| C99 | C language standard |
| Linux | Target operating system |
| Bash | Shell scripting |
| CMake | Build configuration |
| GCC | C compiler |
| popen() | Opens a process pipe |
| pclose() | Closes a process pipe |

## Project Structure

```text
CommandRunner/
│
├── CallingFunctionsOfCmd/
│   ├── easy.c
│   └── firstfile.c
│
├── HeaderFileForMultiCmdFunc/
│   └── file.h
│
├── HeaderFiles/
│   └── cmdFunc.h
│
├── HeaderFuncDefinition/
│   └── cmdFunc.c
│
├── HeaderMultiFuncDefinition/
│   └── file.c
│
├── SearchBashScript/
│
├── build/
│
├── CMakeLists.txt
└── README.md
```

## Requirements

You need:

- Linux operating system.
- GCC compiler.
- CMake.
- Git.

The project is designed around Linux shell functionality and is not a native Windows command-execution application.

## Installation

### 1. Install the development tools

For Debian, Ubuntu, or Kali Linux:

```bash
sudo apt update
sudo apt install build-essential cmake git -y
```

### 2. Verify installations

Check GCC:

```bash
gcc --version
```

Check CMake:

```bash
cmake --version
```

Check Git:

```bash
git --version
```

## Clone the Repository

```bash
git clone https://github.com/Malph-Jen/CommandRunner.git
```

Navigate into the project:

```bash
cd CommandRunner
```

## Build Instructions

The project uses CMake and requires C99.

### 1. Generate the build files

```bash
cmake -S . -B build
```

### 2. Compile the project

```bash
cmake --build build
```

### 3. Build in Release mode

For generators that support build configurations:

```bash
cmake --build build --config Release
```

### 4. Check generated executables

On Linux with the default CMake Makefiles generator:

```bash
ls -l build/program_easy build/program_firstfile
```

CMake defines two executable targets:

| Executable | Source entry point |
|---|---|
| `program_easy` | `CallingFunctionsOfCmd/easy.c` |
| `program_firstfile` | `CallingFunctionsOfCmd/firstfile.c` |

## How It Works

### popen()

The project uses `popen()` to execute shell commands and open a pipe to read their output.

General function signature:

```c
FILE *popen(const char *command, const char *mode);
```

The `"r"` mode opens a pipe for reading command output.

### pclose()

The project uses `pclose()` to close the pipe and collect the process termination status.

General function signature:

```c
int pclose(FILE *stream);
```

### fgets()

The project uses `fgets()` to read command output from the pipe.

This allows the program to process output line by line.

## Main Source Files

### CallingFunctionsOfCmd/easy.c

Contains the entry point for `program_easy`.

It calls four reusable functions with different numbers of arguments.

### CallingFunctionsOfCmd/firstfile.c

Contains the entry point for `program_firstfile`.

It demonstrates calling functions declared in a separate header file.

### HeaderFuncDefinition/cmdFunc.c

Contains command-handling function implementations, including:

- `powerFunc()`
- `OpenorColseProg()`
- `vlmFunc()`
- `Search()`
- `searchOnline()`
- `delFiles()`

### HeaderMultiFuncDefinition/file.c

Contains another set of reusable command-handling functions:

- `func1()`
- `func2()`
- `func3()`
- `func4()`

### CMakeLists.txt

Defines the CMake project, C99 standard, source files, and executable targets.

## Security Considerations

**Important:** This project executes shell commands through `popen()`.

Passing untrusted input into shell commands can introduce command injection vulnerabilities.

Additional considerations:

- Avoid passing user-controlled strings directly to `popen()`.
- Do not run the application with unnecessary privileges.
- Avoid executing destructive commands.
- Validate command arguments.
- Prefer direct process-execution APIs with separate arguments instead of constructing shell command strings.
- Use harmless commands and a dedicated test environment.

The current source also constructs shell command strings using `snprintf()`. This does not make those commands safe from shell injection.

## Current Limitations

- Command construction relies on string concatenation.
- Input validation is limited.
- Error handling can be improved.
- Some functions do not consistently return a status.
- Argument-count validation is missing in the entry-point functions.
- The implementation relies on Linux shell behavior.
- The Bash network-search script requires separate inspection and documentation.

## Future Improvements

- Replace shell-based execution with safer process APIs.
- Add input validation and argument-count checks.
- Improve error handling and return values.
- Add command-output handling improvements.
- Separate command execution from application logic.
- Add automated tests.
- Document and test the Bash script.
- Add clear usage examples based on harmless test commands.

## Author

Repository: https://github.com/Malph-Jen/CommandRunner

## Project Information

| Field | Details |
|---|---|
| Project | CommandRunner |
| Language | C |
| Standard | C99 |
| Build System | CMake |
| Platform | Linux |
| Shell | Bash |
| Category | Systems Programming |
| Purpose | Learning Linux command execution through C |

---

*Educational project for understanding C programming, Linux shell interaction, process pipes, and command execution.*

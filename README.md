[![progress-banner](https://backend.codecrafters.io/progress/shell/f37322ef-2355-4362-996e-ca11b79bff45)](https://app.codecrafters.io/users/Gajulapalli-SriSowmya?r=2qF)

This is a starting point for Java solutions to the
["Build Your Own Shell" Challenge](https://app.codecrafters.io/courses/shell/overview).

# Build Your Own Shell (Java)

A lightweight POSIX-inspired shell built in Java from scratch.

This project is my implementation of the CodeCrafters "Build Your Own Shell" challenge, where I recreated core shell functionality including command parsing, built-in commands, process execution, path resolution, piping, and redirection.

## Features

* Interactive REPL (Read-Eval-Print Loop)
* Built-in commands

  * `echo`
  * `pwd`
  * `cd`
  * `type`
  * `exit`
* External command execution
* PATH-based executable discovery
* Quoted string and escape sequence handling
* Input/Output redirection
* Command pipelines
* POSIX-style shell behavior

## Tech Stack

* Java
* Maven
* ProcessBuilder API
* POSIX Shell Concepts

## Project Structure

```text
src/
└── main/
    └── java/
        └── Main.java

your_program.sh
pom.xml
README.md
```

## Running the Shell

### Prerequisites

* Java 17+
* Maven

### Start the Shell

```bash
./your_program.sh
```

### Submit to CodeCrafters

```bash
codecrafters submit
```

## Example

```bash
$ echo Hello World
Hello World

$ pwd
/home/user

$ cd projects

$ type echo
echo is a shell builtin

$ ls
README.md
src/
pom.xml
```

## What I Learned

Building this project helped me understand:

* How command-line shells work internally
* Process creation and management
* Command parsing techniques
* Input and output streams
* File redirection
* Inter-process communication using pipes
* Operating system fundamentals

## Future Enhancements

* Command history
* Auto-completion
* Environment variable expansion
* Background job execution
* Alias support
* Shell scripting support

## Acknowledgements

Inspired by the CodeCrafters "Build Your Own Shell" challenge, which focuses on building real-world software from first principles.

## License

This project is licensed under the MIT License.

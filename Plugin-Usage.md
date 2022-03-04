# Plugin Usage

## Commands
Plugin files share all of the [commands](https://github.com/RAMENtheNOODLES/text-adventure-creator/wiki/instructions) that a regular story or area file have.

There are some unique commands as well:

- Functions
  - Example:
    - ```
      func example {
        text: This is an example function!
      }
      ```
  - Usage:
    - ```
      func [function name] {
        [commands]
        ...
      }
      ```
  - The func command allows you to create functions in a plugin file. You can run it from the `run` command (explained below) or run it from a [prompt](https://github.com/RAMENtheNOODLES/text-adventure-creator/blob/b537223811bd64099a9507c8753decc6465896c5/plugins/example.plugin).
- Run
  - Example:
    - ```
      run > hello
      
      func hello {
        text: Hello World!
      }
      ```
  - Usage:
    - `run > [function name]`
  - The run command allows you to run a function within a plugin file.

---
[Return to Table of Contents](toc.md)
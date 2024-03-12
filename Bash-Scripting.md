# What is Linux Shell?

A Shell provides an environment for a user to execute commands and interact with the kernel.

# There are different types of shell

* bash
* sh
* ksh
* tsh
* fish
* zsh

# What is my shell type?
We can check using.

`echo $0`

We can also check the supported bash on my terminal.

`cat /etc/shells`

# What is shell scripting?

* Shell script consists of sets of commands to perform a task.
* All the commands execute sequentially.
* Some tasks like file manipulation, program execution, user interaction, automation of tasks etc can be done.

# Let's create the first basic script

In the script file use **sh** file extension. This is not mandatory but a good practice.

```bash
#!/bin/bash 

echo "Hello Script"
```

What is SHEBANK?

A shebang (also known as a hashbang or sha-bang) is the **#!** character sequence at the beginning of a script in Unix-like operating systems. The shebang is followed by the interpreter or the command that should be used to execute the script. It's not mandatory. 

`#!/bin/bash`

# How to run a script?

* Make sure the script has execute permission **rwx**
* Run using

```bash
./script.sh

./path/script.sh

bash script.sh
```

* Ctrl+C to terminate
* Ctrl+z to stop

# How to give permission for execution to script file?

`chmod +x script_name.sh`

# How to give comments in script ?

For single line
`#`

For multiline use

```bash
<<comment   
All the text is commented
comment
```

# Variables in the script

Syntax  `var_name = "var_value"`

Syntax constant variable  `readonly  var_name = "var_value"`

Syntax to access variable `$var_name`

To execute any command in script and store the command output in the variable syntax will be `var_name = $(put_here_command)`
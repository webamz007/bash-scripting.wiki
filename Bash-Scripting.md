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

# Arrays

## How to define an array in script?

In the script arrays element will be space separated.

**Syntax** `mrArray = (name age class)`

## How to get values from an arrays?

**Syntax** `echo "${myArray[0]}"`

## How to get all values of array?

**Syntax** `echo "${myArray[*]}"`

## How to get length of array?

**Syntax** `echo "${#myArray[*]}"`

## How to get specific values from array?

In the below example it will get all the values from element position one.

**Syntax** `echo "${myArray[*]:1}"`

In the below example it will get all the values from element position one to two.

**Syntax** `echo "${myArray[*]:1:2}"`

## How to update an array?

**Syntax** `myArray += ( item1 item2 item3 )`

## Key-value pair array

**Syntax**

```bash
myArray = ( [name] = paul [age] = 20 )
echo "${myArray[name]}"
```

# What is String Operations?

Manipulation with the string for multiple operation called string operation.

**Syntax:**

```bash
myVar = "Hello World!"
length = ${#myVar}
upper = ${myVar^^}
lower = ${myVar,,}
replace = ${myVar/World/Buddy}
slice = ${myVar:6:11}
```

# What is user interaction in script?

Taking input from the user then manipulate the input in the script called user interaction.

**Syntax:**

`read var_name`

If we want to print some message to the user before taking input we can use this syntax.

`read -p "What is your name?" var_name`

# Arithmatic Operations in script

```bash
# Can not we use experation directly. Otherwise it will take it as an string

A = 10 * 50  #This will print as it is.

# Todo Operations we can use this syntax ( let )

let A = 10 * 50 #This will do mathmatical calculations

# We can use another syntax for calculation using bracket.

(( A = 10 * 50 )) #This will do mathmatical calculations

# If we want to do calculations inside double quatations use $

echo "Here is the Substraction $(( A = 10 * 50 ))"
```

# Conditional Statement

## Operators

| Operators | Expressions     
| :-------- | :------- 
| `Equal` | `-eq/==`
| `Greather Than Or Equal To` | `-ge`
| `Less Than Or Equal To` | `-le`
| `Not Equal` | `-ne/!=`
| `Greater Than` | `-gt`
| `Less Than` | `-lt`

Let's create a script.

### IF ELIF ELSE
```bash
#!/bin/bash

read -p "Enter your marks: " var_name
If [[ var_name -gt 40 ]]
then
    echo "You are pass."
elIf [[ var_name -gt 60 ]]
then
    echo "You are Toper"
else
    echo "You are fail."
fi
```

### CASE
```bash
#!/bin/bash

echo "Provide an option"
echo "a for print date"
echo "b for list of scripts"
echo "c to check the current location"

read choice

case $choise in
    a) date;;  #double semicolon to end the case Statement.
    b) ls;;
    c) pwd;;
    *) echo "Please provide a valid value."
esac



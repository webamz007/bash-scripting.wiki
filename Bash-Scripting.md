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
```
# Logical Operators

**Syntax:**

`condition1 && condition2`
`condition1 || condition2`

Let's create an example script.

```bash
#!/bin/bash

read -p "What is your age?" age
read -p "Your Country:" country

if [[ $age -ge 18 ]] && [[ $country == "India" ]] 
then
    echo "You can vote"
else
    echo "You can't vote"
fi

# Short form of if condition using OR example

[[ $age -ge 18 ]] && echo "Adult" || echo "Minor"
```

# Loops

**Syntax:**

```bash
for i in 1 2 3 4 5
do
    echo "Number is $i"
done

# Other ways to write For loop

for j in Raju Sham Baburao

for p in {1..20}
```

## Iterate values from file

**Syntax:**

```bash
items = "/home/paul/file.txt"

for item in $( cat $items )
do
    echo $item
done    
```

Let's create example with the array

```bash
#!/bin/bash

myArray = ( 1 2 3 Hello Hi )
length = ${#myArray[*]}
for (( i=0; i<length; i++ )) # double bracket using because Arithmatic operation getting perform
do
    echo "Value of array is ${mrArray[$i]}"
done    
```

## While loop

**Syntax:**

```bash
count = 0
num = 10

While [[ $count -le $num ]]
do
    echo "Numbers are $count"
    let count++
done    
```

## Until loop

Loop will be continue untill contdition false

**Syntax with example:**

```bash
#!/bin/bash

a = 10
untill [[ $a -eq 1 ]]
do
    echo "Value of a is $a"
    let $a--  
done    
```

## Infinite Loop

If we want to take constant backup or monitoring we can use this loop.

```bash
#!/bin/bash

While true
do
    echo "Hi Buddy"
    sleep 2s # This loop will iterate with the 2s interval constantly
done

# We can also use for loop to constant interaction

for (( ;; ))
do
    echo "Hi Buddy"
    sleep 2s
done    
```

## While loop iteration from a file

**Syntax with example:**

```bash
#!/bin/bash

While read myVar
do
    echo "Value from file is $myVar"
done < file.txt

# Read content from csv file
# This way we have to use the same file col name in while to read values

While IFS="," read col1 col2 col3
do
    echo "Col1 value is ${id}"
    echo "Col2 value is ${id}"
    echo "Col3 value is ${id}"
done < file.csv

# Second way to read content from csv file
# This way we don't have to use the same file col name in while to read values

cat file.csv | awk '!NR=1 {print}' | While IFS="," read col1 col2 col3
do
    echo "Col1 value is ${id}"
    echo "Col2 value is ${id}"
    echo "Col3 value is ${id}"
done
```

# Functions

- Block of code which perform some task and run when it is called.
- Can be reuse many times in our program which lessen our lines of code.
- We can pass arguments to the method.

**Syntax with example**

```bash
#!/bin/bash

# To make function
function welcomeNote {
    echo "--------"
    echo "Welcome"
    echo "--------"
}

# To call our function
welcomeNote
welcomeNote

# Second way to make the function
welcomeNotes() {
    echo "--------"
    echo "Welcome Again"
    echo "--------"
}

# To call our function
welcomeNotes
```

## How to use Arguments in Functions

**Syntax with example:**

```bash
#!/bin/bash

# To make function
function welcomeNote {
    echo "--------"
    echo "Welcome ${name}"
    echo "--------"
}

# To call our function
welcomeNote Raju
```

# How to pass Arguments in script

To pass the arguments in script write call script with the arguments.

**Syntax:**

`script.sh arg1 arg2`

Let's create the script.

```bash
#!/bin/bash

# To access the arguments

echo "First argument is $1"
echo "Second argument is $2"

echo "All the arguments are - $@"
echo "Number of arguments are - $#"

# Loop over the arguments
for arg in $@
do
    echo "Arguments is $arg"
done

# Shifing arguments when passing in script

echo "Creating User"
echo "User is $1"

shift
echo "Description is $@"
```

# Useful Concepts

To Stop the loop
`break`

To Skip the iteration
`continue`

To create delay between two executions
`sleep 1s/1m`

To stop script at a point
`exit`

To get the status of previous command if that was successfull.
If the status is 0 it's mean previous command status was successfull.
`$?`

To check the connection with any site.
`ping -c l site_name.com`

Strip directory info and only give filename
`basename`

Strip the filename and gives directory path
`dirname`

Gives you full path for a file
`realpath`

To check file/dir exist `if [[ -d folder_name ]]` `if [[ -f file_name ]]`

Let's create a script to see the example.

```bash
#!/bin/bash

filePath = "/home/paul/myScripts/file.csv"
if [[ -f $filePath ]]
then
    echo "File exists"
else
    echo "Creating new file"
    touch $filePath
fi      
```

## Bash Variables

To generate random integer between 0 and 32767
`RANDOM`

To get the logged in user id
`UID`

Let's create a script with example.

```bash
#!/bin/bash

# To generate random number between 1 to 6

NO = $(( $RANDOM % 6 + 1 ))
echo "Number is $NO"

# To check if the user is root or not
# Root user always have 0 id

if [[ $UID -eq 0 ]]
then
    echo "User is root"
else
    echo "User is not root"
fi        
```
## Redirection in script

We can redirect any output of the command anywhere like in the file.

`>` used to overwrite the content in which we are redirecting and `>>` used to add the output with existing file content.

Let's create a script with an example.

```bash
#!/bin/bash

# Ls command will store output in the detail.log file.
# If file already existing it will use that file else will create

ls > detail.log
```

## What is DEV/NULL

If we don't want to print any output of the command on terminal or file we can use `&> /dev/null` in front of that command.

## Print name of the script

We can print the name of our script using `${0}`syntax.

## Log message

If you want to maintain the logging for your script, you can use `logger` in your script.

You can find the log under `/var/logs/messages`

Example: `#logger "Hey Buddy"`

## Debugging Script

If we want to debug our complete script to check each line in script we can use `set -x` at the starting of the script.

If we want to exit our script when any command fail then we can use
`set -e` at the top of the script.
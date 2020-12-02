# Processes And Channels

A protocol is defined by a number, mostly 2, processes that use channels between them to communicate.
There is only one channel between two processes and one channel connects two processes.
A process corresponds to a communication partner, while a channel corresponds to the connection.

A process can send messages into a channel. The channel holds them in the order they are send and passes them on to the process receiving in the same order. When describing a channel's contents using a sequence (m1; m2; m3; ...), the first message of that sequence corresponds to the first message send in which will be received by the receiving process next. A channel is able to hold an unlimited number of messages.

# The Attributes of a process

A process has different constants *(const)* that he can't change, while they might be changeable by other processes. 
A process also has variables *(var)* and actions. The variables can be changed by the actions of the process.

Both constants and variables can be one of following types: **boolean**, **integer**, **text**, **range** and **array**. *Text* is a special type of *integer*. Constants are defined using the keyword `const` in the definition block of a process and variables using `var`:
```
var is_true : boolean
    txt     : text
```

## Actions

Actions consist of a guard determining whether the action is executed, an arrow `-->` and the statement to be executed:
```
    <guard> --> <statement>
```
<br>

The *guard* can be a *local guard* being a boolean expression using the constants and variables of the process.
The *statement* will in that case only be executed if the expression is true.
A *receiving guard* will try to receive a message and execute the *statement* afterwards. Here `<to>` is the variable that should be read into and `<process name>` the name of a existing process. The message will be received from the channel connecting the current process with the process *<process name>*:
```
    rev <to> from <process name> --> <statement>
```
<br>


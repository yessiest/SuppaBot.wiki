# Tasks
Tasks are available through the "tasks" plugin. They allow the creation of cron-like jobs that will be executed either at a specific time (according to the current UTC offset for your server) or at a specific event. 

## Command format
To add a new task, simply use the ``task`` command as follows:
```
task "<condition>" "<command to execute>"
```
Condition has 2 formats: time format and event format.

## Time format
The time format is very similar to [cron](https://en.wikipedia.org/wiki/Cron).
```
minute hour day month
```
Hour, day and month can be replaced with ``*`` to specify that this task should run every hour / day / month.

By default, the timezone is set to UTC+0. To change this, use the ``utc`` command. (see ``help utc`` for more instructions)


## Event format 
The event format is as follows:
```
@event
```
Where event is the name of the event you want to subscribe the command to.
Events can sometimes take additional arguments using this form:
```
task "@event" "arg1" "arg2" ... "argN" "command"
```
So, everything between the event name and command is an argument.
Depending on the type of the event, arguments will filter the input in a specific way.

Also, events can sometimes pass additional variables to the command, which can be included using a dollar sign prepended before the variable name.

Command example:
```
"/echo $user just triggered this event"
```
The ``$user`` variable here will get replaced with the ID of the user that triggered this event. 

All events are (or will be) documented at the Event page

## A word of caution
All events retain their permission from the user that created them.
Therefore, they can be unsafe to use in some cases

Example:
```
task "@message" "/ban $user"
```
Let's assume this task was created by an administrator.
Even if the user that triggered this message doesn't have the permission to execute the ``ban`` command, it will still get executed because the task itself was created by a user that has permissions to execute this command.

Remember the sudo warning:
> We trust you have received the usual lecture from the local System
> Administrator. It usually boils down to these three things:
> 
>   #1) Respect the privacy of others. <br />
>   #2) Think before you type. <br />
>   #3) With great power comes great responsibility.

# Notice

This page is **deprecated**. The script system proved to be rather useless in the face of its rather incomplete syntax model. 

# Scripts 
Scripts can be created with the "shell" plugin. They allow automating some tasks and binding more complex command sequences than the ones you can get with the ``alias`` command of the ``meta`` plugin.

## Syntax
A script consists of a series of commands separated by a semicolon and the meta properties of the script. All commands have to start with the prefix. 

## Meta properties
Meta properties define the name of the script and some additional information. Meta properties use this form:
```
@property = value;
```
By default, each script should have a ``name`` meta property. It will define the way to call the script.

Example:
```
@name = example;
```

## Commands
Commands that can be accessed via scripts are the same as the ones loaded on your server + additional internal commands. Every command has to end with a semicolon (even the ones at the end of the script).

Example:
```
/print "Hi"
```

All of the commands are by default muted within the script, meaning that they are still being executed, they just don't show the messages.

There are some exceptions to this, to allow some form of output. These exceptions are the ``print`` command and the ``embed`` command.

``print`` command works exactly the same as ``echo``, but instead of directly writing messages, it accumulates the output and then writes it as a single message. (see example above)

``embed`` command works only with strings that contain an embed in a form of a JSON object. 

Example:
```
@name = embed;
/embed {"embed":{
  "title":"Embed title",
  "description":"Embed description",
  "fields":[
    {
      "name":"Field name",
      "value":"Field value"
    }
  ]
}};
```
Note that semicolons should be escaped with a ``\`` before them.

## Permissions
All permissions for the scripts are calculated from the permissions of the script's user.

For example, ```/ban <id here>``` inside a script would only work if the user has the permission to ban someone.

## Example scripts
Here are some example scripts that show the functionality of the scripting system.

Note: these will only work if all of the commands inside the script are loaded and if the prefix is set to ``/``.
```
@name = /dadmode;
/alias Im "/echo Hi, ..., I'm dad!";
/alias im "/echo Hi, ..., I'm dad!";
/alias I'm "/echo Hi, ..., I'm dad!";
```
```
@name = /undadmode;
/unalias Im;
/unalias im;
/unalias I'm;
```
YATAB modules system was created with simplicity in mind

## Command Modules
To create your command module you have to place your file inside `modules/commands`

It have to contains a class that has the name of your command and the callback

```
class myNewCommand:
    name = "NewCommand" #that's how the new command will be called via chat message so it will be /NewCommand
    cb = NewCommandCb # this is the callback that will be executed every time the command is called
    args = False  # True if the Command need arguments, so giving /NewCommand foo the function will read foo too
    desc = "This is the new command" #Command description
```
see [pong](https://github.com/Nhoya/YATAB/blob/master/modules/commands/pong.py) for example 

## Onjoin Modules
To create your Onjoin module you have to place your file inside `modules/onjoin`

It have to contains a class that has the same name of your command and the callback

```
class OnjoinModule:
    name = "NewOnjoin"
    cb = OnjoinCB
    desc = "This is a new Onjoin module"
```

### Integrating the Modules in config file
To integrate the new modules in config file you just have to import the new class and insert the name of the class inside the right array, eg:

I created the new Command Module `myNewCommand`
in `config.py` i will add:

```
from modules.commands.myNewCommand import myNewCommand # from path.to.file import className
...
commands = [song,pong,myNewCommand]
```

# How to use Latte
Using latte is pretty simple:
* `latte install` installs a package.
* `latte remove` removes a package.
* `latte list` lists all packages installed with Latte.
* `latte version` shows you the version of Latte you have installed.
* `latte build` lets you build a .latte package from another directory to wherever you want.

## `latte install`
This one is pretty self-explanatory. You just run `latte install <path-to-package>`.

## `latte remove`
This one is also pretty self-explanatory. you just need to run `latte remove <package-name>` and it will remove the package for you.

## `latte list`
Typing in `latte list` will list all of the packages you have installed with latte. This is useful to help you identify packages that could be misbehaving.

## `latte version`
Typing in `latte version` will show you the version of latte you have installed. This is just for people who like being up to date, or for me to see if I put the right version in the release.

## `latte build`
Using this command will build a package provided you have the directory for one and the right syntax in the command. [Go here to find out more about building these packages](https://github.com/Waddle250/latte/wiki/How-to-make-.latte-packages)

## `latte inspect`
Using this command will let you see the details of a package or any file that you use it on. This will `cat` the file and show you its checksum as well.

## `latte help`
This command will show syntax for each command. It's useful if you are new to latte, or if you forget a command.
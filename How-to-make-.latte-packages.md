# How to make a .latte package
## Setup
To set up a .latte package, you simply need to put your files into a folder that mimics the root directory. The folder must have metadata.txt asa direct child, and you simply need to put the files wherever they need to be put after installation (for example, binaries or shell scripts go usually go into /bin. so you would make a folder called bin inside of your mock root folder, and simply put the file there.).
### Metadata.txt
Metadata.txt only has to have these 2 declarations in it so far:
```
NAME="your-package-name"
VERSION="your-package-version"
```
Save your metadata.txt, and now we can move on to the building process.
## Building the package
To build a .latte package, you simply need an installation of latte installed, and you then need to run this command:
```
sudo latte build <path-to-your-mock-root-directory> <path to output folder>/<package-name>.latte
```
###What did this do?
The command just built your package from your package folder to a directory of your choosing. Isn't it easy?
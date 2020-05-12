# UNDER CONSTRUCTION
For this example, we'll be using the [Msys2](https://www.msys2.org/) building platform to build and run our engine. 

> There are other ways of going about this but this is the one that I managed to get working. In the future, I will try to make a Visual Studio solution approach.

Make sure that `msys2`is installed. If you are unfamiliar with it, there are three types of `msys2` terminals:
* Msys2 Msys
* Msys2 MinGW 32bit
* Msys2 MinGW 64bit

Open the `Msys2 Msys`.

Download the chicken-scheme v5.2.0 source code found [here](https://code.call-cc.org/). Chicken-scheme is used to allow scripting for the engine.

Place this anywhere and extract it using the following code inside the terminal:

```bash
$ tar -xf chicken-5.2.0.tar.gz
$ cd chicken-5.2.0/
```
Install the needed packages:
```
$ pacman -S make gcc
```
Then start make with:
```
$ make PLATFORM=cygwin install
```
This will compile chicken and install it to `c:\tools\chicken\bin`.

To make sure that we can access chicken binaries from anywhere, add `c:\tools\chicken\bin\` to the `Path` of your environment variables. Don't forget the trailing "\".

Install the needed dependencies for scripting:

```bash
# chicken-install -v bind
```

If the above does not install, refer to the troubleshooting section below.

> NOTE: On the next steps, you should enter the commands in the `msys2` shell (This will already be installed, thanks to Chocolatey).

Clone the repository and enter the directory:

  ```bash
  $ git clone git@github.com:accidentalrebel/rebel-game-engine.git 
  $ cd rebel-game-engine/
  ```
  
Build the engine as a library:

  ```bash
  $ make build
  ```
  
Run the engine (Runs whatever code is in `scripts/game.scm`):

  ``` bash
  $ make PLATFORM=windows
  ```

Congratulations, you are now ready to start working!

***

# Troubleshooting
## Chicken weirdness. Chicken does not work. Complains of missing packages
* Uninstall the `chicken` package downloaded by Chocolatey
```bash
> choco uninstall chicken
```
* Download the chicken package from their website.
* Extract the `tar.gz`file and enter the created folder.
* Using `msys2` terminal enter the command below
```
$ make PLATFORM=cygwin install
```
This will install the package in `c:/tools/chicken/`

## chicken-install does not work
Ìf running `chicken-install -v bind`does not work from Powershell try running the command from `msys2.

## Cannot find -glfw
It is possible that it cannot find the `libglfw3.a`file. Make sure that it is found in the following location:

> c:\tools\msys64\mingw64\lib

If this file is located elsewhere then update the variable `MINGW_LIB_DIR` inside `Makefile`. 

Take note of the correct use of slashes. For example, if the file is located in `c:\mysys64\ming64\lib` then the value should be `/c/mysys64/ming64/lib`
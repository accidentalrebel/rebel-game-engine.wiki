# UNDER CONSTRUCTION
For this example, we'll be using the [Chocolatey package manager](https://chocolatey.org/).

> Note: This whole process may seem convoluted with lots of steps and using multiple shells (Powershell and Msys2). I'll be improving this process in the future. For now, as long as you follow this step by step, it should work.

Install the needed packages from Powershell.

```cmd
> choco install git make mingw glfw3
> choco install chicken --version 5.2.0
```

Add `c:\tools\chicken\bin\` to the `PATH` of your environment variables. Don't forget the trailing "\".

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

## Cannot find -glfw or -glfw3
It is possible that it cannot find the `libglfw3.a`file. Make sure that it is found in the following location:

> c:\tools\msys64\mingw64\lib

If this file is located elsewhere then update the variable `MINGW_LIB_DIR` inside `Makefile`. 

Take note of the correct use of slashes. For example, if the file is located in `c:\mysys64\ming64\lib` then the value should be `/c/mysys64/ming64/lib`
# UNDER CONSTRUCTION
For this example, we'll be using the [Chocolatey package manager](https://chocolatey.org/).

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

# Troubleshooting
## Chicken weirdness. Chicken does not work. Complains of missing packages
* Uninstall the `chicken` package downloaded by Chocolatey
```bash
> choco uninstall chicken
```
* Download the chicken package from their website.
* Extract the `tar.gz`file and enter the created folder.
* Using `msys2` terminal (This will already be installed, thanks to Chocolatey) enter the command below
```
$ make PLATFORM=cygwin install
```
This will install the package in `c:/tools/chicken/`

## chicken-install does not work
Ìf running `chicken-install -v bind`does not work from Powershell try running the command from `msys2.
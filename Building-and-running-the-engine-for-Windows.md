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
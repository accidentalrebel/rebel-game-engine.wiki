Install the needed packages:

  ```bash
  # pacman -S glfw-x11 binutils chicken
  ```
  
Install the needed dependencies for scripting:

  ```bash
  # chicken-install -v bind
  ```
  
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

### Above code not working?
Because of package naming conflicts, the `chicken` package may be invoked with `csc` or `chicken-csc`. To test, try the command below:

```bash
$ csc -version
```

If the above command outputs the following:
> Microsoft (R) Visual C# Compiler version 3.3.1-beta4-19462-11 (66a912c9)

Then it means that it's picking up the wrong binary.

To fix this, open the `Makefile` and change the value of `CSC = csc` to `CSC = chicken-csc`. Then run `make` again.

```bash
make
```



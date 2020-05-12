We'll be using the [Homebrew package manager](https://brew.sh/) to compile and build the files. You'll also be needing [clang](https://clang.llvm.org/get_started.html) for compiling, which should already be on your machine if [Xcode](https://developer.apple.com/xcode/) is installed.

Install the needed packages:
* glfw - For graphics, input, and window handling
* chicken - For lisp scheme scripting

```bash
% brew install glfw chicken
```
  
Install the needed dependencies for scripting:

  ```bash
  % chicken-install -v bind
  ```
  
Clone the repository and enter the directory:

  ```bash
  % git clone git@github.com:accidentalrebel/rebel-game-engine.git 
  % cd rebel-game-engine/
  ```
  
Build the engine as a library:

  ```bash
  $ make build
  ```
  
Run the engine (Runs whatever code is in `scripts/game.scm`):

  ``` bash
  $ make PLATFORM=macosx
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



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
  $ make
  ```

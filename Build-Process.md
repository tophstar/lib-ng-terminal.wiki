## Compile via Terminal Commands

````
git clone https://github.com/tophstar/lib-ng-terminal.git
npm install
grunt (or npx grunt)
````

## Grunt Task: Default
- [ ] **Definition**: This is the tasked executed by default when the grunt command is used.
    - [ ] https://github.com/tophstar/lib-ng-terminal/blob/master/Gruntfile.js#L95
- [ ] **Sub-Tasks**
    - [ ] **setup_build**
        - [ ] Creates the build directory
        - [ ] Moves requirejs into the build dir as it is a in page script depenency needed to launch the application
    - [ ] **Jshint**
        - [ ] See Dependencies
    - [ ] **requirejs**
        - [ ] See Dependencies
    - [ ] **Uglify**
        - [ ] Minifies the bundled js file
    - [ ] **Less**
        - [ ] See Dependencies
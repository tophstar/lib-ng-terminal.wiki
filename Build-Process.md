## Terminal Commands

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
        - [ ] Lint the javascript files in the source dir
    - [ ] **requirejs**
        - [ ] Require gathers the AMD modules
            - [ ] What are AMD modules: https://www.davidbcalhoun.com/2014/what-is-amd-commonjs-and-umd/
            - [ ] https://www.sitepoint.com/building-library-with-requirejs/
        - [ ] Outputs the bundled (monolithic) js file into the build dir
        - [ ] Builds in library dependencies
            - [ ] angular
                - [ ] Front-end "MVC" framework library
            - [ ] bootstrap
                - [ ] Used for simple responsive design
            - [ ] dialogs
                - [ ] @todo
    - [ ] **Uglify**
        - [ ] Minifies the bundled js file
    - [ ] **Less**
        - [ ] Builds the css from less entry point index file terminal.less
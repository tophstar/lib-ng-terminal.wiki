## Definition:
The TerminalOutput directive provides the entry point for client interaction with the application.

- [ ] Module: https://github.com/tophstar/lib-ng-terminal/blob/master/source/terminal/src/providers/command-broker.js

## Logic Breakdown:

- [ ] User command triggers keydown event caught in link
- [ ] Link calls the controller function execute to emit a ````terminal-input````
    - [ ] ````terminal-input```` then dealth with by CommandBroker


## State
- [ ] $scope.commandLine
- [ ] $scope.showCommandTerminal
- [ ] $scope.waiting
- [ ] $scope.results
- [ ] $scope.showPromt
## Events:
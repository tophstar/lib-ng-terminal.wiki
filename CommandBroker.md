## Definition:
The CommandBroker is a provider that holds the possible TerminalCommands in state and has the logic needed to execute the invocation TerminalCommand handler functions when requested by the client.

- [ ] Module: https://github.com/tophstar/lib-ng-terminal/blob/master/source/terminal/src/providers/command-broker.js

## Logic Breakdown:

### Invoking TerminalCommand handlers
- [ ] The provider's main job is to invoke the TerminalCommand handle functions via javascript's apply() (to pass in the arguments and context)
    - [ ] Handler Invocation:
        - [ ] Code:
            - [ ] https://github.com/tophstar/lib-ng-terminal/blob/master/source/terminal/src/providers/command-broker.js#L63
    - [ ] Context:
        - [ ] Type: Object
        - [ ] Description: The passed in context is the TerminalCommand AMD object
    - [ ] Args:
        - [ ] session: tempSession
            - [ ] Used so the session is not overridden when passed into the handler
            - [ ] Application $scope.session is updated via after the handle function finishes executing or the promise resolves
                - [ ] After function executes: https://github.com/tophstar/lib-ng-terminal/blob/master/source/terminal/src/providers/command-broker.js#L78
                - [ ] After Promise Resolved: https://github.com/tophstar/lib-ng-terminal/blob/master/source/terminal/src/providers/command-broker.js#L78
        - [ ] cmd: consoleInput
            - [ ] Type: String
            - [ ] Description: The command input by the client
        - [ ] scope: scope
            - [ ] Type: Object
            - [ ] Description: The $scope object, needed for some special TerminalCommands
        - [ ] consoleInputArgs:
            - [ ] not supported

### Handling Asynchronous Commands
- [ ] Implemented commands with asynchronous operations
    - [ ] Async commands return promise based handle functions.
    - [ ] Wait on the promise to resolve then
        - [ ] Add a child handler if relevant
        - [ ] scope.safeApply to kick of the angular lifecycle so changes can be displayed
            - [ ] https://github.com/tophstar/lib-ng-terminal/blob/master/source/terminal/src/providers/command-broker.js#L80


## State
This module contains the handlers and child handlers that are "loaded" when the angular application is bootstrapped.
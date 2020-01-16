# Definition
TerminalCommands are the most dynamic aspect of the application, represented as the commands that the client displays in the terminal interface.  The goal with TerminalCommands is to create a standard way to add or removed commands from the application.  In code the code base these are AMD modules that are loaded into the application via a terminal commands index.  

- [ ] AMD Modules: https://github.com/tophstar/lib-ng-terminal/tree/master/source/terminal/src/terminal_commands/
- [ ] Index: https://github.com/tophstar/lib-ng-terminal/blob/master/source/terminal/src/terminal_commands.js

# Structure
A terminal module has:

- [ ] **command**
    - [ ] Type: String
    - [ ] The unique name of the handler
    - [ ] Used as a reference for logic that determines next command (see more on “next” command relationship)
- [ ] **description**
    - [ ] Type: Array<String>
    - [ ] Elements are a text description of the command
    - [ ] This is used in by the help command
        - [ ] https://github.com/tophstar/lib-ng-terminal/blob/CWC/standard-terminal-commands/source/terminal/src/terminal_commands/help.js#L21
- [ ] **parentCommand**
    - [ ] Type: Array<String>
    - [ ] Elements are string values indicate which “parent” commands can invoke this command
        - [ ] Must be a match to another terminal_command’s command property
        - [ ] Generally includes a reference to itself so that it can invoke itself to handle errors
            - [ ] CommandBroker will filter out “parent” commands that can invoke this command. (see more on “next” command relationship)
                - [ ] https://github.com/tophstar/lib-ng-terminal/blob/CWC/standard-terminal-commands/source/terminal/src/providers/command-broker.js#L130
- [ ] **handle**
    - [ ] Type: Function
    - [ ] Description: This is the function that is invoked when the command is executed by the client (see command broker)
    - [ ] @params:
        - [ ] session
            - [ ] Type: Object
            - [ ] This is where $scope.session is passed into the handler
            - [ ] sessions.output.push used to output / safeApply a response to the terminal via a watchCollection
                - [ ] https://github.com/tophstar/lib-ng-terminal/blob/CWC/standard-terminal-commands/source/terminal/src/controllers/term_ctrl.js#L24
        - [ ] cmd
            - [ ] Type: String
            - [ ] This is where the client command input is passed into the handler
            - [ ] Used in logic that determines the response of the handler.
        - [ ] scope
            - [ ] Type: Object
            - [ ] This is where $scope is passed in
            - [ ] Used to broadcast events like terminal wait when it’s an async command
              - [ ] https://github.com/tophstar/lib-ng-terminal/blob/CWC/standard-terminal-commands/source/terminal/src/terminal_commands/blog/blog-redirect.js#L22
    - [ ] **@returns**
        - [ ] Nothing
            - [ ] In this case something must be pushed to the session.output array.
            - [ ] Or it is possible to call safeApply manually as with the clear command
                - [ ] https://github.com/tophstar/lib-ng-terminal/blob/CWC/standard-terminal-commands/source/terminal/src/terminal_commands/clear.js#L14
        - [ ] A promise
            - [ ] The broker will wait until the promise has been resolved to complete the command (see CommandBroker)
- [ ] **outText**(s)
    - [ ] Type: Array<String>
    - [ ] This is not currently a module / object property
    - [ ] Each possible logic branch will have an associated outText

# State
General TerminalCommands are stateless.
# Definition
This page is an index of the major state drivers in this application.  The strategy for state management here is generally to store it at the module level and to share state across modules via the $scope though events and watchers.

## CommandBroker
- [ ] See: https://github.com/tophstar/lib-ng-terminal/wiki/CommandBroker#state

## TeminalController
- [ ] Description: This module contains the engine used to drive the application.
- [ ] Collection watchers that wait for the state to change to execute.

## TerminalOutput
- [ ] See: https://github.com/tophstar/lib-ng-terminal/wiki/TerminalOutput#state

## $scope
- [ ] Top level $scope is used to broadcast events and bind watchers

## Options and Terminal Config
- [ ] Options are passed in via the terminal-harness, this state is help in the Options module and is generally immutable

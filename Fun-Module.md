The Fun module contains some fun commands. It should be disabled by default, on all servers.

It should have the following commands:

### Karma Command


The bot should respond to several karma commands:

* `@user(\s+)?++` and `@user(\s+)?--` (must be a mention. Don't want people karmaing non-users)
* `karma @user` - Fetch the user's karma
* `karma (top|best|worst|bottom) (\d+)?` - Fetch the top|bottom n(d=10) karma
* `karma clear|reset` - Reset the karma graphs

### Trivia Command

The bot should be able to run a trivia game. 

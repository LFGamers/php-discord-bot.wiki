# Modules

## Core Module

The core module is basically just the "core" commands of a bot. As a module, it should be required, and always on, regardless of the server.

It should have the following commands:

### Help command

The bot should reply to <prefix>help (insensitive) in a server, and both <prefix>help and help, via PM.

It should reply with a list of the modules, and their commands, sorting admin commands at the bottom, only displaying admin commands, if the user is an admin.

### Stats command

The bot should reply to <prefix>stats (insensitive) in a server, and both <prefix>stats and stats, via PM.

It should reply with a server/channel and a online/total users count. Along with uptime, and any other cool stats.

### Eval command

The bot should reply to an eval command, that will execute Java (or a sublang?) within the scope of the bot. THIS NEEDS TO BE RESTRICTED TO ONLY THE BOT DEVS.

### Ignore command

The bot should reply to an ignore command, that will allow toggling of ignores for servers, channels, and users. THIS NEEDS TO BE RESTRICTED TO ONLY THE BOT DEVS.

### Module command

This bot should reply to a module command, that will allow toggling of modules for servers.

### Prefix command

This bot should reply to a prefix command, that will allow server managers the ability to change the bot's prefix.

### Restart command

This bot should reply to a restart command, that will restart the bot. THIS NEEDS TO BE RESTRICTED TO ONLY THE BOT DEVS.
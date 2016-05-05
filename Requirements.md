1. Bot should be database driven

    All of the features should be configurable via mysql. 

2. Should be able to be on multiple servers
    
    People like the features of the bot (specifically the event log right now), and will want it on their server.
    Server Managers (anyone with the Manage Server permission) should be able to configure the bot for their specific server.
    Configurable items include, but not limited to:

    * Bot Prefix
    * Toggle Modules
    * Interactive (Does it respond to commands, or send messages to users in the server)

3. Should be able to ignore

    The bot should be able to ignore:
    
    * Itself (always)
    * Other bots (should just be able to check if the user is a bot account)
    * Servers
    * Channels
    * Users

3. Should be modular

    The bot should be able to have "modules" that can be toggled per server. The following are examples of modules

    * [Core module](Core-Module): Help Command, Stats Command, Eval command, Ignore command, Module command, Prefix command, Restart command
    * [Moderation Module](Moderation-Module): Color command, Mentions command, Names command, Online command, Prune command
    * [Fun Module](Fun-Module): Karma Command
    * [LFG Module](LFG-Module): (The main module) LFG Command or something


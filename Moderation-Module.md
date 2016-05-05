The moderation module contains all the moderation commands for the Looking For Gamers server. It should be disabled by default, on all servers.

It should have the following commands:

### Welcome Command

If the `new-users` channel is available, and viewable by LFG, this command should be enabled.

When a new users joins the server, the bot should PM them a welcome message, and the rules. The channel header for `new-users` should be set to say something along the lines of:

    To view all the channels of this server, you must agree to the rules. After reading the rules: <link to rules>, yype "I agree to the rules" if you agree.


Once a user types that, the user should be granted a configurable role, that has access to other channels.

### Color command

The bot should reply to a color command that can do the following:

* Get the color of a role, or user
* Set the color of a role
* Create a role, for a user, if there isn't one, and give that role a color

### Stike Command

The bot should reply to a strike command, that will give a strike to a given user, for the given rule. It should then post in a hidden mod channel how many strikes a user has (total, and that month). It should also PM the user with a link to the rule they violated.

### Invite Command

If this bot receives an invite link, via PM, or via mention, it should reply with a message along the lines of:

    If you want this bot to join your server, please click this link:

And the link should be the bots OAuth URL.

### Mention Command

This bot should reply to a mentions command, that will PM the user their last 5 (configurable by user) mentions. Should include username, nickname, here, everyone, and role mentions.

### Names Command

This bot should reply to a names command, that will echo out all the previous names of the given user. Be careful to sanitize the names, as we don't want users with the name @everyone.

### Info Command

This bot should reply to an info command, with the following features:

* If passed with no arguments, should return basic information about the server: ID, Created Date, Owner, Roles (sanitize), icon, Channels, region, name, and members
* If passed a channel, should return channel info. Basic for now, don't think there is much info.
* If passed a user, should return basic user info: Name, Nickname, Id, Names, Avatar, Servers shared with the bot, Created date, Joined date (server joined), Last Seen, Last Spoke, and Roles

### Prune Command

This bot should respond to a prune command, with the following features:

* If passed with nothing, kill the last 5 messages
* If passed with a number, kill the last n messages
* If passed with a user, kill the last 5 user messages
* If passed with a user, and a number, kill the last n user messages
* if passed with `all`, as the number, kill all the messages (for the user if passed)


### Poll/Vote Command

The bot should be able to create a poll. Things to consider:

* Private poll? If so, restricted to certain role(s). PM Poll/vote to members of that role. Don't allow sending to everyone.
* Anonymous Poll? Should answers be tied to a user, visually?
* Should users be able to see the results?

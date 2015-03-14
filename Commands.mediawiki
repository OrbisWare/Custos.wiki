# Information
Most of the Console Commands can also be typed directly into the chat with one of the given [[Configuration#Chat Prefixes|Chat Prefixes]].

# List of Commands
* `cu_help <command>`
    Prints all the commands you have access too or help on that command.
    * Chat: `!help`

* `cu_setgroup <player name>`
    Set a user's user group.
    * Permission: `cu_setusergroup`

* `cu_runlua <code>`
    Run server side Lua code.
    * Chat: `!runlua`
    * Permission: `cu_runlua`
    * Plugin: `core/sv_runlua`

* `cu_ban <name/steamid> <time> <reason>`
    Ban players that are bad.
    * Chat: `!ban`
    * Permission: `cu_ban`
    * Plugin: `core/sv_ban`

* `cu_unban <steamid>`
    Unban players.
    * Chat: `!unban`
    * Permission: `cu_unban`
    * Plugin: `core/sv_ban`
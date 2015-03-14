# Information
These are Custos class server side functions.

## Group Functions
* `Custos.CreateGroup([string]group id, [string]group name, [table]color object, [string]group parent, [tableg]group permissions, [integer]immunity)`
    * Create a group in the group table, groups are automatically saved to the database when server shuts down.
* `Custos.CreateDefaultGroups()`
    * Create the default groups in the group table.
* `Custos.LoadGroups()`
    * Load all the groups in the database to the group table.
* `Custos.UnloadGroups()`
    * Saves all of the groups in the group table to the database then clears the group table.
* `Custos.ReloadGroups()`
    * Unloads all of groups then loads them again.
* `Custos.SaveGroups()`
    * Saves all of the groups in the groups table to the database.
* `Custos.CheckGroupPerm(group id, permission)`
    * Checks if the specified group has access to a permission.
* `Custos.AddGroupPerm(group id, permission)`
    * Adds the specified group permission to the group's table.
* `Custos.RemoveGroupPerm(group id, permission)`
    * Removes the specified group permission from the group.
* `Custos.GetGroupPerms(group id)`
    * Returns the specified group's permission table.
* `Custos.GetGroupImmunity(group id)`
    * Returns the specified group's immunity integer.
* `Custos.GetGroupDisplay(group id)`
    * Returns the specified group's display name.
* `Custos.GetGroupParent(group id)`
    * Gets the specified group's parent.
* `Custos.GetGroupColor(group id)`
    * Gets the specified group's color object.

## User Functions
* `Custos.LoadUsers()`
    * Load the users with a rank from the database into the user table.
* `Custos.SaveUsers()`
    * Save the user's from the user table to the database.
* `Custos.AddUser(player, group id)`
    * Add the specified user to a user group.
* `Custos.UnloadUsers()`
    * Saves the users from the user table and then clears the user table.
* `Custos.ReloadUsers()`
    * Unloads all of users then loads them again.

## Other Functions
* `Custos.WriteLog(log prefix, body)`
    * Writes stuff to the log file.
* `Custos.FindPlayer(string, player, unrestricted boolean)`
    * Finds and returns selected player's object from a player's partial name.
* `Custos.AddConCommand(name, [callback], permission, help)`
    * Create a console command restricted by a permission.
* `Custos.AddChatCommand(name, console command)`
    * Create a chat command that runs a console command.
* `Custos.RemoveChatCommand(chat command)`
    * Removes a chat command.
* `Custos.Query(string.format(query, arguments))`
    * Runs a SQL query that automatically escapes with string.format.
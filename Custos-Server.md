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
* `Custos.CheckGroupPerm([string]group id, [string]permission)`
    * Checks if the specified group has access to a permission.
* `Custos.AddGroupPerm([string]group id, [string]permission)`
    * Adds the specified group permission to the group's table.
* `Custos.RemoveGroupPerm([string]group id, [string]permission)`
    * Removes the specified group permission from the group.
* `Custos.GetGroupPerms([string]group id)`
    * Returns the specified group's permission table.
* `Custos.GetGroupImmunity([string]group id)`
    * Returns the specified group's immunity integer.
* `Custos.GetGroupDisplay([string]group id)`
    * Returns the specified group's display name.
* `Custos.GetGroupParent([string]group id)`
    * Gets the specified group's parent.
* `Custos.GetGroupColor([string]group id)`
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
* `Custos.WriteLog([string]log prefix, [string]body)`
    * Writes stuff to the log file.
* `Custos.FindPlayer(string, player, [boolean]unrestricted)`
    * Finds and returns selected player's object from a player's partial name.
* `Custos.AddConCommand([string]name, [callback], [string]permission, [string]help)`
    * Create a console command restricted by a permission.
* `Custos.AddChatCommand([string]name, [string]console command)`
    * Create a chat command that runs a console command.
* `Custos.RemoveChatCommand([string]chat command)`
    * Removes a chat command.
* `Custos.Query(string.format([string]query, arguments))`
    * Runs a SQL query that automatically escapes with string.format.
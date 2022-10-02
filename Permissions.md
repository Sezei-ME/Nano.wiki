# Permissions 
## What are permissions?

Permissions in Nano is the fundemental part which allows the developers and game owners
to select which commands (or sometimes, even functions) the administrators or players
can access in their games.

They are usually structured by their commands, such as this; `Folder.Command`.
## How do permissions work?
**THIS ASSUMES YOU HAVEN'T MODIFIED THE FOLDERS!**

Permissions usually work by checking if the players have the folder enabled, or if they
have only a specific command.

### Example for giving specific commands
Let's say you want to allow the moderators to use a kick command, but not the ban command.
In order to do so, you can grant them the `Moderation.Kick` permission, but not the
`Moderation.Ban` one.

### Example for giving full access to all commands in a folder
Alternatively, you could use an asterisk to give a staff member full access to a certain
folder, or even full access to the system.

In order to do so, you can use `Moderation.*` in order to give a staff member full
access to the Moderation folder.

### Negations
"*But what if I don't want them to use one of the commands in it?*" - Guaranteed one
of the readers if this wasn't here; For that, there are Negations.

Negations are used to disallow specific permissions from a full-access flag. In order
to create them, you first put the negated permission (*The one prefixed with a minus
sign*), add a semi-colon (**;**), and then add the folder you want to give full access
to.

Example; `FlagGroup = "-Moderation.Ban;Moderation.*"` -> Will allow everything except
the ban command in the Moderation folder.
## Default Nano Permissions

By default, Nano is coming with a few permissions, most of which come with a 'Nano.' prefix.

Here's the list of the permissions;

**\* = Unused / Planned**

Permission Flag | Purpose of the permission
--- | ---
Nano.Sudo | Allows 'forcing' the server to do the commands.
Nano.NoDebounce | Allows sending the same command multiple times by spamming the send button.
Nano.GameSettings | ~~Allows editing the game's Nano settings.~~<br/>**NEW CONCEPT IN TESTING:** Required permission to open the game's Nano settings. Can't edit other settings without it, so be careful.<br/>*View permissions below.*
Nano.GameSettings.Players * | Allows editing the permissions of the administrators in-game. **IN TESTING**
Nano.GameSettings.EditSelf * | Allows self-editing of Nano permissions. **IN TESTING**
Nano.GameSettings.General * | Allows editing of general settings. **IN TESTING**
Nano.GameSettings.Mods * | Allows editing of mod settings. **IN TESTING**
~~Nano.IgnoreImmunity~~ | Allows the staff members to ignore others' immunity levels. **SCRAPPED**
Nano.Logs.Chat | Allows seeing the chat logs.
Nano.Logs.Errors | Allows seeing the logged errors.
Nano.Logs.Commands * | Allows seeing the command logs. **PLANNED**
Chat | *N/A* - Made only to check if the player can use Nano using Chat. Will always return true regardless of true permission if the '*' flag is present.
UI | *N/A* - Made only to check if the player can use Nano using the Panel. Will always return true regardless of true permission if the '*' flag is present.
Nil / None * | Always returns true. **PLANNED**
# Commands
Players interact with game by issuing commands like `status`, `who', `help', `buy`, `sell`, and many more. Two **tightly coupled** components are used to process commands: the `CommandTable` and the `DoCommand` function. The command table contains the following information for each command;
* Name
* Admin - only the owner of the mud should be able to issues these commands
* Level - minimum player level before they can use this command
* Position - minimum player position for this command to be valid. It doesn't make sense for player to be asleep and issue the `buy` command.
* Social - Some commands are social commands like `smile` or `wave`. These are typically handled in a generic way by a `DoSocial` function.
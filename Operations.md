# Operations on collections the user does not own

If the user is a contributor to a collection the syntax to make every operations that involves selecting one or more collections is a little different. When the user has to insert the name of a collection instead of just typing `<collection name>` the user has to insert `<collection owner username>.<collection name>`.
This way the user tells actorbase to operate on a collection not of his own.
This is also to let the user to create a collectionG with the same name of a collectionG of which he has access to but it is not of his own.

# Operations on collections the user own

The following sections requires the actorbase CLI to be configured and running. The features described are divided by the type of the user.

## Acceptable values

Every operations that accepts parameters like the collection name or the key of an item has some limitations on the value:

* Keys and collection names must contains only alphanumeric characters.

## Standard user operations

### Exit from CLI

**Description**: every user can exit from the actorbase CLI using this procedure. 

**How to**: type `exit` on the CLI

### Help - generic help

**Description**: this feature allows the user to ask for help.
The CLI will answer with a list of all the possible operations alongside their right syntax. 

**How to**:

* Type `help`
* The CLI will display a help message

### Help - specific help

**Description**: this feature allows the user to ask for help for a specific command.
The CLI will answer with a message explaining how to use that command and which parameters it needs. 

**How to**:

* Type `help <command name>`
* The CLI will display a message explaining how to use the command and his syntax

**Possible errors**: the CLI will answer with self explanatory error messages

* If the command name the user typed is not a command of the actor base CLI


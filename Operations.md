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

### Create a collection

**Description**: this feature allows the user to create a collection into the database.

**How to**:

* Type `createCollection “<collection name>”`
* The CLI will display a message explaining how to use the command and what parameters it needs

**Possible errors**: the CLI will answer with self explanatory error messages

* If the collection the user wants to create is already in the server the CLI will answer with a message

### List collections

**Description**: this feature allows the user to see a list of the collections he has permission on.

**How to**:

* Type `listCollection`
* The CLI will display a list of all the collectionsG the user has permission on

### Delete a collection

**Description**: this feature allows the user to remove a collection and all the items inside it from the database.

**How to**:

* Type `deleteCollection “<collection name>”`

### Add a contributor to a collection

**Description**: this feature allows the user to add a contributor to a collection of his own. The contributor will have the permission to operate on the selected collection depending on the what permissions the user decide to give him.

**How to**: 

* Type `addContributor “<username>” to “<collection name>” <ReadOnly|ReadWrite>`

**Possible errors**: the CLI will answer with self explanatory error messages

* If the collection the user wants to add the contributor to does not exists on the server or it is not a collectionG the user own
* If the username the user typed does not correspond with a user registered in actor base
* If the permissions the user typed are not ReadOnly or ReadWrite

### Remove contributor from a collection

**Description**: this feature allows the user to remove a contributor from a collection of his own.

**How to**:

* Type `removeContributor “<username>” from “<collection name>”`

**Possible errors**: the CLI will answer with self explanatory error messages

* If the collection the user wants to remove the contributor from does not exists on the server or it is not a collection the user owns
* If the username the user typed does not correspond with a user registered in Actorbase

### Export one or more collections to file

**Description**: this feature allows the user to export one or more collections he has access to.

The filename the user insert can be a relative or absolute path; if the path is not present, it will be created.

The collection list can contain zero or more collections’ name, if empty it will export all the collections the user has access to (possibly resulting in an expensive operation).

To export collections that you are contributor on see contributor operations.

**How to**:

* Type `export “<collection name1>”, “<collection name2>”, ... , to “<filename>”`

**Possible errors**: the CLI will answer with self explanatory error messages

* If at least one of the collectionsG ’ name the user inserted does not exist on the server
* If the filename the user inserted contains a path that is not valid

The produced JSON file follow some rules explained in JSON format.

### Insert item

**Description**:  this feature allows the user to insert an item in a particular collection.

With this command it’s not possible to overwrite an item, to do that see Update item.

The `<key>` is a String representing the key of the item the user wants to insert.

The `<value>` can be anything the user wants to insert and it represent the value of the item itself.


If the user wants to insert the item in a non existing collection the server will automatically create that collection.
To insert in a collection that you are contributor on see contributor operations.

**How to**:

* Type `insert ( “<key>” -> “<value>” ) to “<collection name>”`

**Possible errors**: the CLI will answer with self explanatory error messages

* If the collection the user wants to insert the item in a collection in which he is a contributor with no write permissions
* If the user decides to insert an item with an already existing key in that collection and the overwrite option has not been chosen.

### Update item

**Description**: this feature allows the user to insert an item in a particular collection.
With this command it’s possible to overwrite an item already existing.

The <key> is a String representing the key of the item the user wants to insert.

The <value> can be anything the user wants to insert and it represent the value of the item itself.

If the user wants to insert the item in a non existing collectionG the server will automatically create that collection.

To insert in a collections that you are contributor on see contributor operations.

**How to**:

* Type `update ( “<key>” -> “<value>” ) to “<collection name>”`

**Possible errors**: the CLI will answer with self explanatory error messages

* If the collection the user wants to insert the item in a collectionG in which he is a contributor with no write permissions

### Import from file

**Description**: this feature allows the user to insert a list of collectionsG and items from a file. The file has to be formatted as specified in (see JSON format)

**How to**:

* Type `import “<path/to/filename>”`

**Possible errors**: the CLI will answer with self explanatory error messages

* If the file is not a JSON file
* If the file is not formatted as specified in JSON format
* If the file specified the creation of collection that the user can not create (see create collection)
* If the file specified the insertion of items that the user can not insert

### Remove item

**Description**: this feature allows the user to remove an item from a collection.

`<key>` represents the key of the item the user wants to remove from the collection.

To remove items from collections that you are contributor on see contributor operations.

**How to**:

* Type `remove “<key>” from “<collection name>”`

**Possible errors**: the CLI will answer with self explanatory error messages

* If the collection the user typed does not exist in the server or if the user does not have permission to remove items from

### Search items in one or more collections

**Description**: 
Description: this feature lets the user search for an item in one or more collectionsG ; the user must have the permission to read these collections.

**How to**:

* Type `find “<key>” from “<collection name 1>”, “<collection name 2>”, ... , “<collection name N>”`

**Possible errors**: the CLI will answer with self explanatory error messages

* If at least one of the collectionsG does not exist on the server or if the user has not read permission on some
of the collections.

### Search items in the entire database

**Description**: this feature lets the user search for an item in the entire database visible to him.

**How to**:

* Type `find “<key>”`

### Search for all the items of one or more collections

**Description**: this feature lets the user retrieve all the items contained in one or more collections.

**How to**:

* Type `find from “<collection name 1>”, “<collection name 2>”, ... , “<collection name N>”`

**Possible errors**: the CLI will answer with self explanatory error messages

* If at least one of the collectionG does not exist on the server or if the user doesn’t have access to it

### Get all database items grouped by collection

**Description**: this feature lets the user to retrieve all the items contained in the section of the database that is visible to him grouped by collection.

This operation could be expensive.

**How to**:

* Type `find`

### Change password

**Description**: this feature allows the user to change his password.

This operation could be expensive.

**How to**:

* Type `changePassword`
* Type `“<old password>”`
* Type `“<new password>”`
* Type `“<repeat new password>”`

**Possible errors**: the CLI will answer with self explanatory error messages

* If the old password typed was wrong
* If the new password typed doesn’t follow the rules explained here
* If the repeated new password is no the same as the new password typed before.

## Administrator user operations

### Add user

**Description**: this feature allows the administrator to add a new user to the database with a default password

**How to**: 

* Type `addUser “<username>”`

### Remove user

**Description**: this feature allows the administrator to remove an user from the database.

**How to**: 

* Type `removeUser “<username>”`

### Reset password

**Description**: this feature allows the administrator to change the password of an user to the one that was set by default.

**How to**: 

* Type `resetPassword “<username>”`

### List users

**Description**: this feature allows the administrator to get a list of all the users registrated in actor base.

**How to**: 

* Type `listUsers`
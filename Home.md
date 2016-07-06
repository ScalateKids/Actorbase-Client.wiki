# Actorbase client

## Overview

### DSL

The DSL (Domain System Language), upon which the actorbase CLI (Command Line Interface) is based, has been developed trying to make it as close as possible to spoken English in order to make it easier to understand.

### Error management

There are two kinds of errors that are shared by every command which will be now explained:

* In case of an unrecognized command, or in case of a typographical error, the CLI will show an unrecognized command error followed by a list of all the commands available to the user;
* In case of a connection error, which can be caused by not receiving a response from the server in a prede- termined time, the CLI will show a timeout connection error.

There are some errors that are specific to some commands, these will be explained in the section dedicated to the commands that cause them.

### Password requirements

Every password must contain at least one uppercase, one lowercase letter and one digit and be at least 8 characters long.
The default password of actorbase for users that are just added or after a password reset is `Actorb4se`.

## Configuration and running

### Configuration of the actor base CLI

The actorbase CLI is designed specifically to operate with the actorbase server software.
To work properly an actorbase server instance must be running (anywhere) and the user must configurate the access point on the configuration file.

### Running the actor base CLI

To run the Actorbase CLI some requirements needs to be fullfilled before starting it.
The user has to download and install all the software requirements (see link) and an instance of actorbase server must be running.
When all those requirements are fullfilled to start the CLI the use has to open a terminal and type:

`java -jar <pathToActorbaseCLIJar>`


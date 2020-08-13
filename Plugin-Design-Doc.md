# Plugins

This is the design document for the plugin system.

The goal of plugins is to allow for ruleset specific features to be implemented
without adding them to the core engine. They also allow for adding features
to the server without recompilation.

## General
A plugin is located in the `plugins` folder next to the server executable.
A plugin is a single folder containing its scripts and data. Plugins can add
features to both the client as well as the server.

Plugins are considered trusted code, and there are no additional security
checks. They may run code on both the server as well as the client. While
their access to os resources is limited they may still be able to do harm.
An untrusted plugin should never be installed.


## Server
The server part of the plugin consists of a lua script. This script file
is always called `Plugin.lua`. It has to define a global function `init` which
will be called by the server to initialize the plugin.

The following names are expected to exist within the plugin:
* `PLUGIN_NAME`: Used as a name for the plugin. Must only contain alphanumeric
  characters and `-_`.
* `init() ->`: The init function called once to initialize the plugin. This is
  the only place where new commands may be registered.

The following special functions are available:

* `addCommand(name: string, handler: string)`: Adds a new
  command to the chat. `handler` should be the name of a global function that
  takes a table containing the arguments and returns one of the `SEND_TO_`
  constants as well as the answer string.
* `listenToPacket(name:string, handler: string)`: Adds a packet listener to
  allow for communication with the client side of the plugin. The `handler` has
  to take a single table argument. The decoded json from the client is contained
  in the tables `data` field (in the form of another table).
* `broadcastPacket(name: string, data: table)`: Sends a packet to the client
  side of the plugin. The client must register the packet using
  `listenToPacket`. `data` is transformed into json. All its keys must be
  strings. All values must be `number`, `boolean`, `string`, or `table`.
* `writeToChat(message: string)`: Adds the message to the chat log.

Constants:
* `SEND_TO_ALL` Send the message to all connected clients
* `SEND_TO_SENDER` Send the message to the initiator only
* `SEND_TO_NOBODY` Do not send aything out

Server plugins have access to the lua standard library.

## Client
Plugins for the client consist of a `plugin.html`, `plugin.css` and
`plugin.js` file. The plugin is a self contained element in the ui, which
can be opened through the menu. It is then placed into its own dock. The root
element of the html should be a `div`.

The plugin files are loaded via `/plugin/<name>/[html,css,js]`. If the plugin
needs more data it can put that into a data subfolder and load it using
`/plugin/name/data/<filename>`

To interact with the remainder of the application the plugin should create
a global object with the name of the plugin. This object should contain an
`init` function taking a single plugin utils object. This object contains
several useful functions to interact with the remainder of the application:

* `listenToPacket (name: string, handler: function)`: Listen to packets from
  the server side of the packet. `handler` is a function that should take in
  an object. The data sent from the server is contained in the objects `data`
  field.
* `sendPacket (name: string, data: any)`: Sends the data to the server side of
  the plugin. The server side has to have the packet registered using
  `listenToPacket`

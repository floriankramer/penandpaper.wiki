# Getting Started
This document serves as a short reference of the currently implemented features. It is also intended to introduce newcomers to the features.

## Starting the server
Follow the installation instructions in the readme. Then run `penandpaper --no-key` to start the server with all access protection disabled. You should only do this on your local machine. Otherwise, run `penandpaper` and connect to `https://<your-domain>/auth?key=<key>`. The key is printed to stdout when you start the server.

## Player permissions
The first player to connect is automatically made the game master. All other players are simply players. These permissions persists through reloads in the browser.

## The Ui
![Screenshot](https://raw.githubusercontent.com/floriankramer/penandpaper-wiki-res/master/img/ui_map.png)
The ui of the penandpaper tools is split into 4 areas. At the center sits the map and wiki.  
The map is the main play area. The colored circles in there are called tokens, and represent players or npcs in the world.
The wiki is only accessible to the gm and can be used to write campaigns, or any other information the gm wants to persistently store.  
The area at the top is the toolbar. It is only visible to the gm. It provides a variety of tools for interaction with the map. At the top right sits the list of known players. The panel on the right is a chat, allowing for communication and commands.

## The Map
This is where most of the gameplay happens. Depending on the selected tool, the interactions with the map change. All tools have some things in common though:
* Lmb on the background and moving the mouse moves the view.
* The mousewheel zooms.
* Pressing the mousewheel resets the camera.
* Lmb on a token selects that token
* Rmb with a token selected moves the token
* Rmb and dragging moves the token and sets its rotation
* Ctrl+Lmb triggers the tools creation function, if it has one (e.g. place a new token)
* Ctrl+Rmb triggers the tools deletion function, if it has one (e.g. remove a room)
* delete removes a selected token
* f toggles if a token is an enemy (red border)

The tools in the toolbar in order are:
* View Tool. The default tool for all players. Allows looking around and controlling tokens.
* Token Tool. Craetes tokens on Ctrl+Lmb
* Line Tool. Ctrl+Lmb dragging creates lines. Can be removed using the `Clear Doodads` button

The remaining tools are used to control the building system
* Floor Tool. Creates rectangular floors
* Wall Tool. Creates walls
* Door Tool. Creates Doors. Hold alt while creating a door to use the default size. Drag in the direction the door should face.
* Furniture Tool. Creates rectangles that can be used to represent beds, tables, cubpoards etc.
* Reveal Tool. By default buildings are only visible to the gm (and rendered semi transparently to signify this) Toggles the visibility of all selected building parts for players.

## The Chat
The chats primary purpose are commands. Use `/help` to receive a list of commands. The up and down arrows can be used to reenter a previously used command.  
Commands:

* `/roll <d> <d> ...`
    * Rolls a set of dice. The <d> are the number of sides of the specific die. `/roll 20 20 20 6` would roll three 20 sided and one 6 sided die
* `/rollp <d> <d> ...`
    * Rolls a set of dice. The result is only shown to the player invoking the command.
* `/setname <newname>`
    * Changes the players name to the newname


Gm Commands:
* `/settiles <path>`
    * Loads a tile map from the webserver and shows it to all players. Tilemap creation is not yet implemented in the tool. See Tilemaps for a quick description of the expected format
* `/cleartiles`
    * Removes any loaded tilemap

## Tilemaps
Tilemaps can currently only be loaded, not created and only support one level of zoom. This simply serves as a short reference to their format.

A  tilemap is a folder with the following structure:
* meta.json
* <zoom>
    * <y>
        * <x.png>

meta.json has the following structure:
```
{
  "width": <num columns>,
  "height": <num rows>,
  "tilesize": <size of a tile in m>
}
```

Tile are always square images. The tilemap is always rendered centered. With the current implementation the optimal tile size appears to be 1024 x 1024. The tilemap can be created by first craeting a large image, and then slicing it into 1024 px chunks. The original image should probably not exceed a resolution of 8192 x 8192.

## The Wiki
The wiki is currently under active development, and not yet ready for production usage.

Vie Mode:
![wiki](https://github.com/floriankramer/penandpaper-wiki-res/raw/master/img/ui_wiki.png)
Edit Mode:
![wiki_edit](https://github.com/floriankramer/penandpaper-wiki-res/raw/master/img/ui_wiki_edit.png)

The wiki is currently split into two areas, the Index on the left, and the content area in the center.

### The Index
In the index new articles can be created `+`, edited `e` or deleted `-`. Subtrees can also be collapsed by clicking on the `+` or `-` on their left, and articles be viewed by clicking on their name.

### The Content Area
The content area can be in view or edit mode. In view mode it displays a rendered version of the currently selected article, as well as its attributes.

#### Edit Mode
In edit mode two textareas appear. The upper one contains all attributes. Attributes in here consist of a predicate and a value separated by whitespace. To enter a predicate or a value containing whitespace, use quotation marks `"`.

The second text area contains the content of the article.
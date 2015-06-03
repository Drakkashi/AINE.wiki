This page will go through the concepts necessary to properly understand how the Engine works, and how to setup your first game in AINE.

### Content

1. [Understanding file relations](#understanding-file-relations)
    1. [Including files](#including-files)
        1. [Code](#code)
        2. [Images](#images)
        3. _Sound_
    2. [The Console](#the-console)
2. [Creating game objects](#creating-game-objects)
    1. [The Player](#the-player)
    2. [Rooms](#rooms)
        1. [Navigation](#navigation)
    4. [Characters](#characters)
    3. [Items](#items)
3. [Summary](#summary)

---

# Understanding file relations

Consider the three Engine files; the Flash Document (`Engine.fla`), the Shockwave Flash Object (`Engine.swf`), and the HTML Document (`Engine.html`).

* The Flash Document is only required by adept users who wish to change or extend the Engine code, and artists who wish to alter the Graphical User Interface (GUI) directly in the Engine. The files in the script folder are only required by the Flash Document

* The Shockwave Flash Object is a pre-compiled file from the Flash Document, and is the core Engine file, which will run your game.

* The HTML Document is a simple file with the Shockwave Flash Object embed.

You can change the name of the Engine files, e.g. to reflect the name of your game. If you choose to chance the name of the Shochwave Flash Object, remember to change the name in the HTML Document too, otherwise the object will not be displayed properly.

## Including files

The `config.xml` file is a required component of the Engine, and is the file used to communicate with the `Engine.swf` file. The Config file should be in the same folder as the Engine file by default, otherwise the Engine will not be able to locate it.

An empty Config file should look like this:

    <?xml version="1.0" encoding="utf-8"?>
    <config>

    </config>

Start by setting a title for your game. (Optinal)

    <?xml version="1.0" encoding="utf-8"?>
    <config>
        <Game title="myTitle" />
    </config>

A title is only required if you want for the Engine to enable players to save their progress in your game. For more details on the `<Game>` element, see <http://www.drakkashi.com/aine/ref/game.php>.

### Code

Before you can write code to the Engine, you need to create a file and link it to the Engine through the Config file. To avoid swarming the Engine folder with files, I recommend placing Code files within another folder. For this example we will make a folder named "data", and place a Code file within it named "player".

If you are using Notepad++ with AINE resources, I recommend saving the file as an AINE file (`player.aine`), as the editor will then be able to automatically track the language, otherwise you can save the file as a Text file (`player.txt`).

After you have created the file, you need to add a new line to your Config file, so it looks like this:

    <?xml version="1.0" encoding="utf-8"?>
    <config>
        <Game title="myTitle" />
        <Load dir="data/player.txt"/>
    </config>

Make sure to write `player.aine` instead of `player.txt`, if that is how you saved it.

You will now be able to write code to the Engine through the Code file. For more details on the `<Load>` element, see <http://www.drakkashi.com/aine/ref/load.php>.

### Images

Before you can use an image in the Engine, you most first import it by including it in the Config file. For this example we create a new folder to contain our Image files named "assets", and place a PNG file in it named "logo".

![Logo](http://drakkashi.com/aine/assets/github/logo.png)

After the Image file is in place, add another line to the Config file, so it looks something like this:

    <?xml version="1.0" encoding="utf-8"?>
    <config>
        <Game title="myTitle" />
        <Load dir="data/player.txt"/>
        <Image dir="assets/logo.png"/>
    </config>

Make sure the file type extension matches the actual file type of the Image files you are importing. `jpg` or `jpeg` for JPEG files, and `png` for PNG files, etc.

The Image file will now be loaded by the Engine at start-up, and you will be able to call to it in your code. For more details on the `<Image>` element, see <http://www.drakkashi.com/aine/ref/image.php>.

## The Console

The Console is used for debugging and tracing errors, and consists of three files similar to the Engine. When the console window is open, errors will be parsed from the Engine to the Console when running your game. The Console is a **VERY** useful tool for tracing and correcting errors, and should be used whenever you experience errors with the Engine.

You can also print text to the Console at will, by using the `print()` function in your code, see <http://www.drakkashi.com/aine/ref/print.php>.

# Creating game objects

There are 6 types of game objects:

* The Player object
* Room objects
* Item objects
* Character objects
* Generic objects
* Event objects

In this guide we will disregard Event objects, as they are inherently different from all other objects. See [Basic: Creating Interaction](https://github.com/Drakkashi/AINE/wiki/Creating-Interaction) on how to use Event objects.

The Engine treats object types differently, e.g. rooms can contain characters, while items can be carried by characters or placed in rooms. This means objects of different types have different restrictions (for instance a room cannot be carried by a character etc.), in addition to being displayed differently on the GUI. It is important to understand how objects of different types interact with one another, and this guide will teach you exactly how each type works.

All variables and events have to be nested within a game object, so the first thing we must do is creating a game object to contain the rest of our code. For this example we will create a Generic object named "holder", for holding some global variables for us. The minimum code for doing so looks like this:

    Object:holder

Write it to your `player` file.

The code before the `:` is the object type for the object, while the code after the `:` is the instance name of the object, which is the identifier used to call this object in the code: in this case "holder".

A Generic object has all the shared properties of the other types, but is neither of them. This means a Generic object has no inherent interaction with other objects, and cannot be displayed on the GUI, which makes the Generic object type ideal for storing global variables and events. For more details on Generic objects, see <http://www.drakkashi.com/aine/ref/object.php>.

We will now prepare 4 properties for the Generic object, which could look something like this:

    Object:holder{
        name: "myName"
        image: "logo"
        desc: "myDescription"
        tooltip: "myTooltip"
    }

These are the 4 properties shared among all object types: `name`, `image`, `tooltip`, and `desc`. The code before the `:` is the property identifier, while the code after the `:` is the value to be stored in the property. The curly braces indicate where the code for the object begins and ends.

These 4 variables can only store a String. Strings are indicated by either `"` or `'` (string operators), and the text between two identical string operators is the value of the String (the text which is stored by the String). This is how the Engine recognizes what is text, and what is code.

Properties declared by an object type are used by the Engine, which is the reason for the restrictions on these properties. In addition to these properties, you can also create your own properties which has no restrictions.

Adding a property named "num", with a numeric value of `5`, and a property named "b", with a boolean value of `true`, the code can look like this:

    Object:holder{
        name: "myName"
        image: "logo"
        desc: "myDescription"
        tooltip: "myTooltip"

        num: 5
        b: true
    }

In addition to Strings, the Engine understands numeric values as being numbers. You can also write decimal numbers such as `5.5`. Properties can also store boolean values of `true` and `false`, `null`, and instance names of objects. `null` is the equivalent of no value.

The code stored within all game objects is in markup language, except for Event objects, which only contain programming language. Markup language is not computed by the Engine, which means it does not recognize statements such as `5 + 5` for being `10`. When declaring properties, all values must be of a single simple value. For how to make computatons at start-up, see [Basic: Creating Interaction](https://github.com/Drakkashi/AINE/wiki/Creating-Interaction) on how to use the `Game_Start` event.

Now that you have learned how to create a game object, you are ready to create the Player object.

## The Player

The absolute minimum required to run a game in this Engine, is a Player object and a Room object for the player to start in. These are generated automatically by the Engine, if missing.

The Player is a unique object, of which there is only one. When several Player objects are declared in the code, the Engine will merge those objects into a single Player object.

The code for a player object can look like this:

    Player:{
        name: "myPlayerName"
        image: "logo"
        gender: 'male'
        tooltip: "This is you."
    }

Replace the code in the `player` file with this.

An instance name is not required for the Player object. The default instance name for the Player object is `player`, which is a reserved identifier for calling to the player in the code. If another instance name set for the Player object, that instance name will be used as an alias for calling the Player object.

The image property is used for the player portrait on the GUI. The value should be equal to the file name of the image you want to display, without the file type extension.

![Player Portrait](http://drakkashi.com/aine/assets/github/player_portrait.png)

You can also declare your own image names, see <http://www.drakkashi.com/aine/ref/image.php>.

The Player object also has a gender property. If the image property has not value, and the gender property is set to either `male` or `female`, then the GUI will display a default male or female portrait for the player, respectively.

![Default Male Portrait](http://drakkashi.com/aine/assets/github/player_male.png)
![Default Female Portrait](http://drakkashi.com/aine/assets/github/player_female.png)

For more details on the Player object, see <http://www.drakkashi.com/aine/ref/player.php>.

## Rooms

Room objects are how the Engine understand different scenes in the game. They can also represent outdoor environment, and you can think of Room objects as being much like tiles in a board game, where the player can travel between tiles.

A Room object can look like this:

    Room: someRoom {
        name: "someRoomName"
        image: "someRoomImage"
    }

Create a new `rooms` file in your data folder for storing room related code, and write this code to it. Make sure to include it in the Config file.

The name of the room the player is currently in will be displayed in the uppermost right corner of the screen, while the image of the room will be used as background. In this example, no background will be displayed, as we have no image with name given by the `image` property.

![Room](http://drakkashi.com/aine/assets/github/room.png)

Now that we have a Room object, we can set the starting room for the player, which should look something like this:

    Player:{
        start: someRoom
        name: "myPlayerName"
        image: "logo"
        gender: 'male'
        tooltip: "This is you."
    }

In the future, the player will always start in the room given by the `start` property.

For more details on Room objects, see <http://www.drakkashi.com/aine/ref/room.php>.

### Navigation

The Engine has navigation arrows representing a compass by default, which allows the player to travel north, east, south, west, north-east, south-east, south-west, and north west.

![Compass Navigation](http://drakkashi.com/aine/assets/github/compass.png)

The default set of arrows can be replaced by another set that represents a cross, and simulates the player travelling forward, left, right, and backwards. The player will not be able to travel diagonally with these navigation arrows.

![Cross Navigation](http://drakkashi.com/aine/assets/github/cross.png)

You can change the navigation arrows by setting the `nav` property of the `<Game>` element in your Config file, see <http://www.drakkashi.com/aine/ref/game.php>.

    <config>
        <Game title="myTitle" nav="cross" />
        <Load dir="data/player.txt"/>
        <Image dir="assets/logo.png"/>
    </config>

For this example we will be using the compass navigation arrows.

Before the player can use the navigation arrows to travel, we need to set paths between rooms. This is done slightly differently from setting other properties. We will create 3 new Room objects and connect them with the starting room:

    Room: someRoom {
        northwest = westRoom
        ne => eastRoom
        s: southRoom

        name: "someRoomName"
        image: "someRoomImage"
    }

    Room: westRoom
    Room: eastRoom
    Room: southRoom

The code before the operator is the direction in which the player can travel from the current room, and the code after the operator is the room which the player will travel to. There are several ways to declare a direction. For the full alias list for the `north` property, see <http://www.drakkashi.com/aine/ref/north.php>.

The `=` operator sets a path which goes between both rooms, so you will not have to declare a path going back from the other room. The `=>` operator sets a one-way path from the current room. The `:` operator is treated as being equivalent to the `=>`. 

![Red Navigation Arrows](http://drakkashi.com/aine/assets/github/arrows_red.png)

Now change the code so you will not get stuck in a room when moving around:

    Room: someRoom {
        northwest = westRoom
        ne = eastRoom
        s = southRoom

        ...
    }

For more details on how to use navigation, see the related property descriptions of the Room object at <http://www.drakkashi.com/aine/ref/room.php>.

## Characters

Character objects are in many ways similar to the Player object, e.g. characters also have a `gender` property. As with player, the `gender` property can be used to display a default gender portrait for a character.

![Default Male Portrait](http://drakkashi.com/aine/assets/github/character_male.png)
![Default Female Portrait](http://drakkashi.com/aine/assets/github/character_female.png)

Create a new `characters` file in your data folder for storing character related code. Make sure to include it in the Config file.

Start by creating 2 Character objects:

    Character: char1 {
        gender: "female"
    }

    Character: char1 {
        gender: "male"
    }

We now have a simple male and female character, which we need to place in a room. Unlike the Player object, Character objects do not have the `start` property. Instead, characters are placed in rooms from the Room object. This is done by using the `chars` property of the Room object:

    Room: someRoom {
        ...

        chars: char1
    }

When placing a single character in a room, one can simply assign the instance name of the character to the `chars` property. However, if one wants to place several characters in the same room, one needs to tell the Engine that the assigned value is a list of characters, instead of a single entry:

    Room: someRoom {
        ...

        chars: [char1,char2]
    }

The brackets indicate where the list begins and ends, while the comma is used to seperate entries in the list. For the `chars` property, all entries must be characters, but for custom properties it is possible to mix entry types. It is even possible to place a list within another list.

For more details on Character objects, see <http://www.drakkashi.com/aine/ref/character.php>.

## Items

Items are useful in the sense that they are the only item which can be carried by the player and characters.

Create 2 item in your `player`, named "someItem" and "someOtherItem":

    Item: someItem
    Item: someOtherItem

Place these items on the player, by using the `items` property. This is done similar to the `chars` property on Room objects:

    Player:{
        ...

        items: [someItem,someOtherItem]
    }

Items carried by the player will show up in the player inventory, which is displayed underneath the character protrait.

![Inventory](http://drakkashi.com/aine/assets/github/inventory.png)

The `items` property can also be used on Character- and Room objects. Create two more items, one named "charItem" in the `characters` file, and another named "roomItem" in the `rooms` file.

    Item: charItem

    Item: roomItem

Place the "charItem" on the female character, and the "roomItem" in the starting room:

    Room: someRoom {
        ...

        chars: [char1,char2]
        item: roomItem
    }

    Character: char1 {
        gender: "female"
        items: charItem
    }

Items placed in the current room can be seen in the upper right corner of the screen, right underneath the name of the room. Items carried by characters, however, are not visible to the player.

![Room Items](http://drakkashi.com/aine/assets/github/room_items.png)

You can set the display name of an item with the `name` property:

    Item: someItem{
        name: "Pen"
    }

    Item: someOtherItem{
        name: "Paper"
    }

![Inventory](http://drakkashi.com/aine/assets/github/inventory2.png)

For more details on Item objects, see <http://www.drakkashi.com/aine/ref/item.php>.

# Summary

The final result should look like this, when the game starts:

![Final result](http://drakkashi.com/aine/assets/github/final1.png)

The resolution is smaller than the default for it to better fit this page. See _Advanced: Customizing the GUI_ on how to change the resolution of the Engine.

In this guide you have been taught:

* The `Engine.swf` and `config.xml` files are the only files necessary for the Engine to run.
* You can change the name of the `Engine.swf`, `Engine.fla`, and `Engine.html` files.
* The Console is useful for finding and correcting errors in the code.
* There are default gender portraits for the Player- and Character objects. 
* There are 2 sets of navigation arrows to choose from.
* Object properties cannot take programming statements when declared.
* Event objects are inherently different from other object types.
* The Player object does not require an instance name as the only object.
* How to write code to the Engine, and how to include images and sound.
* How to set a title for your game, and enable players to save their progress
* How to create a Player object, and set a starting room for the player.
* How to create Room objects and set paths between rooms, which the player can use to travel. 
* How to create Character objects and place these in rooms.
* How to create Item objects and place these in rooms, and on the player and characters.
* How to create a String to contain text.
* How to create a list of items and characters.
* How to use preset properties and create custom properties.
* How to use images for the player, rooms and characters.

**Next guide:** [Basic: Creating Interaction](https://github.com/Drakkashi/AINE/wiki/Creating-Interaction)

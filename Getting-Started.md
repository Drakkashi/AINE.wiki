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
    3. [Items](#items)
    4. _Characters_
3. _Summary_

---

# Understanding file relations

Consider the tree Engine files; the Flash Document (`Engine.fla`), the Shockwave Flash Object (`Engine.swf`), and the HTML Document (`Engine.html`).

* The Flash Document is only required by adept users who wish to change or extend the Engine code, and artists who wish to implement their own Graphical User Interface (GUI) directly in the Engine. The files in the script folder too, are only used by the Flash Document

* The Shockwave Flash Object is a pre-compiled file from the Flash Document, and is the core Engine file which will run your game.

* The HTML Document is a simple file with the Shockwave Flash Object embed.

You can change the names of the Engine files. You could for instance change the names to reflect the name of your game. If you choose to chance the name of the Shochwave Flash Object, remember to change the name in the HTML Document too, otherwise the object will not be displayed.

## Including files

The `config.xml` file is a required component for the Engine, and is the file used to communicate with the `Engine.swf` file. The Config file should be in the same folder as the Engine file by default, otherwise the Engine will not be able to locate it.

An empty Config file should look like this:

    <?xml version="1.0" encoding="utf-8"?>
    <config>

    </config>

Start by setting a title for your game. (Optinal)

    <?xml version="1.0" encoding="utf-8"?>
    <config>
        <Game title="myTitle" />
    </config>

A title is only required if you want the Engine to enable players to save their progress in your game. For more details on the `<Game>` element, see <http://www.drakkashi.com/aine/ref/game.php>.

### Code

Before you can write code to the Engine, you need to create a file, and link it to the Engine through the Config file. To avoid swarming the Engine folder with files, I recommend placing Code files within another folder. For this example we will make a folder, named "data", and place a Code file within it, named "player".

If you are using Notepad++ with AINE resources, I recommend saving the file as an AINE file (`player.aine`), as the editor will then be able to automatically track the language. Otherwise, you can make a Text file (`player.txt`).

After you have created the file, you need to add a new line to your Config file, so it looks like this:

    <?xml version="1.0" encoding="utf-8"?>
    <config>
        <Game title="myTitle" />
        <Load dir="data/player.txt"/>
    </config>

Make sure to write `player.aine` instead of `player.txt`, if that is how you saved it.

You will now be able to write code to the Engine in the Code file. For more details on the `<Load>` element, see <http://www.drakkashi.com/aine/ref/load.php>.

### Images

Before you can use an image in the Engine, you most first import it by including it in the Config file. For this example we create a new folder to contain our Image files, named "assets", and place a PNG file within it, named "logo".

After the Image file is in place, add another line to the Config file, so it looks something like this:

    <?xml version="1.0" encoding="utf-8"?>
    <config>
        <Game title="myTitle" />
        <Load dir="data/player.txt"/>
        <Image dir="assets/logo.png"/>
    </config>

Make sure the file type extension matches the actual file type of the Image files you are importing. `jpg` or `jpeg` for JPEG files, `png` for PNG files, and etc.

The Image file will now be loaded to the Engine at start-up, and you will be able to call to it in your code. For more details on the `<Image>` element, see <http://www.drakkashi.com/aine/ref/image.php>.

## The Console

The Console is used for debugging and tracing errors, and consists for tree files similar to the Engine. When the console window is open, errors will be parsed from the Engine to the Console when running your game. The Console is a **VERY** useful tool for tracing and correcting errors, and should be used whenever you experience errors with the Engine, or with your code.

If the previous step is causing you trouble, it may be a good idea to use the Console, in order to get insight in what exactly is causing you trouble.

You can also print text to the Console at will, by using the `print()` function when coding, see <http://www.drakkashi.com/aine/ref/print.php>.

# Creating game objects

There are 6 types of game objects:

* The Player object
* Room objects
* Item objects
* Character objects
* Generic objects
* Event objects

The Engine treats different object types differently, e.g. rooms can contain characters, while items can be carried by characters or placed in rooms. This means objects of different types have different restrictions (for instance a room cannot be carried by a character etc.), and objects are displayed on the GUI according to their type. Object types have been implemented to help authors control and display their game objects.

It is important to understand how objects of different types interact with one another, and this guide will teach you exactly how each type works. In this guide we will disregard Event objects, as they are inherently different from all other objects. See _Basic: Creating Interaction_ on how to use Event objects.

All variables and events has to be nested within a game object, so the first thing we must code is a game object to contain the rest of our code. For this example we will create a Generic object, named "holder", for holding some global variables for us. The minimum code for doing so looks like this

    Object:holder

The text before the `:` is the object type for the object, while the text after the `:` is the instance name of the object which is the identifier used in the code to call this object, in this case "holder".

A Generic object has all the shared properties of the other types, but is neither of them. This means a Generic object has no inherent interaction with other objects, and cannot be displayed on the GUI, which makes the Generic object type ideal for storing global code and variables. For more details on Generic objects, see <http://www.drakkashi.com/aine/ref/object.php>.

We will now prepare 4 properties for our Generic object, which should look something like this:

    Object:holder{
        name: "myName"
        image: "logo"
        desc: "myDescription"
        tooltip: "myTooltip"
    }

These are the 4 properties shared among all object types: `name`, `image`, `tooltip`, and `desc`. The text before the `:` is the property identifier, while the text after the `:` is the variable to be stored in the property. The curly braces indicate where the code for the object begin and end.

These 4 variables can only store a String. Strings are indicated by either `"` or `'` (String operators), and the text between two identical operators is the value of the String (the text which is stored by the string). This is required for the Engine to recognize what is text, and what is code.

Properties declared by the object type are used by the Engine, which is the reason for the restrictions on these properties. In addition to the properties declared by the object type, you can also create your own properties which has no restrictions.

Adding a property named "num", with a numeric value of `5`, and a property named "b", with a boolean value of `true`, the code can look like this:

    Object:holder{
        name: "myName"
        image: "logo"
        desc: "myDescription"
        tooltip: "myTooltip"

        num: 5
        b: true
    }

In addition to Strings, the Engine understands numeric values as being numbers. You can also write decimal numbers such as `5.5`. Properties can also store boolean values of `true` and `false`, `null`, and instance names of objects, in addition to numbers and Strings. `null` is the equivalent of a property with no assigned value.

The code stored within all game objects is mark-up code, except for Event objects which only contain script code. Mark-up code is not computed by the Engine, which means it does not recognize statements such as `5 + 5` for being `10`. When declaring properties all values must be of a single simple value. See _Basic: Creating Interaction_ for how to use the `Game_Start` event to make computations at start-up.

Now that you have learned how to create a game object, you are ready to create the Player object.

## The Player

The absolute minimum required to run a game in this Engine, is a Player object and a Room object for the player to start in. These are generated automatically by the Engine, if missing.

The Player is a unique object, of which there is only one. When several Player objects are declared in the code, the Engine will merge those objects into a single Player object.

The code for a player object can look like this:

    Player:{
        name: "myPlayerName"
        image:
        gender: 'male'
        tooltip: "This is you."
        desc: ""
    }

An instance name is not required for the Player object. The default instance name for the Player object is `player`, which is a reserved identifier for calling to the player in the code. If another instance name set for the Player object, that instance name will be used as an alias for calling the Player object.

The image property of the Player object is used for the player portrait on the GUI. The Player object also has a gender property. If the image property is unset, and the gender property is set to either `male` or `female`, then the GUI will display a default male or female portrait for the player, respectively. For more details on the Player object, see <http://www.drakkashi.com/aine/ref/player.php>.

## Rooms

Room objects are how the Engine understand different scenes in the game. They can also represent outdoor environment, and you can think of Room objects as being much like tiles in a board game, where the player can move from tile to tile, and each tile has different properties etc.

A Room object can look like this:

    Room: myRoom {
        name: "myRoomName"
        image: "myRoomImage"
        tooltip:
        desc:
    }

Now that we have a Room object, we can set the starting room for the player, which should look something like this:

    Player:{
        start: myRoom
        name: "myPlayerName"
        gender: 'male'
        tooltip: "This is you."
    }

In the future, the player will start in the room set for the `start` property. For more details on the Room object, see <http://www.drakkashi.com/aine/ref/room.php>.

### Navigation

We need a way for the player to navigate between rooms, and the Engine has a system in place for this. The Engine has navigation arrows representing a compass by default, which allows the player to travel north, east, south, west, north-east, south-east, south-west, and north west.

The default set of arrows can be replaced by another set that represents a cross, and simulates the player travelling forward, left, right, and backwards. You can change the navigation arrows by setting the `nav` property of the `<Game>` element in your Config file, see <http://www.drakkashi.com/aine/ref/game.php>.

    <config>
        <Game title="myTitle" nav="cross" />
        <Load dir="data/player.txt"/>
        <Image dir="assets/logo.png"/>
    </config>

Setting paths between rooms is done slightly differently from setting other properties. See example blow.

    Room: northRoom {
        sw = westRoom
        se => eastRoom
        south: southRoom
    }
    Room: westRoom
    Room: eastRoom
    Room: southRoom

The text before the operator is the path in which the player can travel from the room containing the code, and the text after the operator is the room which the player will travel to. The `=` operator sets a path which goes between both rooms, so you will not have to declare another path going back from the room being navigated to. The `=>` operator sets a one-way path which goes from the room containing the code, to the room following the operator. The `:` operator is treated as being equivalent to the `=>`, see <http://www.drakkashi.com/aine/ref/north.php>.

For more details on how to use navigation, see the related property descriptions of the Room object at <http://www.drakkashi.com/aine/ref/room.php>.

## Items

This page will go through the concepts necessary to properly understand how the Engine works, and how to setup your first game in AINE.

### Content

1. [Understanding file relations](https://github.com/Drakkashi/AINE/wiki/Getting-Started#understanding-file-relations)
    1. [Including files](https://github.com/Drakkashi/AINE/wiki/Getting-Started#including-files)
        1. [Code](https://github.com/Drakkashi/AINE/wiki/Getting-Started#code)
        2. [Images](https://github.com/Drakkashi/AINE/wiki/Getting-Started#images)
        3. _Sound_
    2. [The Console](https://github.com/Drakkashi/AINE/wiki/Getting-Started#the-console)
2. [Creating the player](https://github.com/Drakkashi/AINE/wiki/Getting-Started#creating-the-player)
3. Rooms and navigation
4. Items
5. Characters
6. Summary

___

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

# Creating the player

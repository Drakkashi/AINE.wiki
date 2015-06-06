This page will go through the basic ways to create interaction in your game. This include such things as conversing with other characters and picking up items etc.

This guide will continue from the previous guide, [Gettting Started](getting-started). If you have not already gone through this guide, I recommend going through it before you continue with this one, as you may otherwise face difficulty understanding the content of this page.

### Content

1. [Introduction to Event objects](#introduction-to-event-objects)
2. [Using event listeners](#using-event-listeners)
    1. [Game start events](#game-start-events)
    2. [Leave- and enter events](#leave--and-enter-events)
3. [Creating custom events](#creating-custom-events)
4. [Examples](#examples)
    1. [Basic conversation](#basic-conversation)
    2. [Take/Drop](#takedrop)
    3. _Wear/Remove_
    4. _Give_
    5. _Container_
5. _Summary_

---

# Introduction to Event objects

Event objects are objects declared within the Player, Room, Character, and Item objects. They are very different from the other objects, in the sense that they contain programming language instead of markup language, allowing for much more advanced code.

Event objects do not have properties, and function souly as holders for programming code, which can be triggered in various ways when the object they are declared in is interacted with.

The basic code for creating an Event object is similar to the other objects:

    Event: Game_Start {
    }

>`Event` tells the Engine that the following code will be an Event object for the parent object, instead of a property. The code following the `:` is the event indentifier, which tells the Engine when to trigger the event. The `Game_Start` event listener tells the Engine to trigger this event at start-up, which is right after the Engine has finished loading the game. The curly braces indicate where the code within the Event begins and ends.

For more details on Event objects, see <http://www.drakkashi.com/aine/ref/event.php>.

# Using event listeners

Event listeners are used to trigger events when the player interacts with the GUI in different ways. This guide will look at these event listeners:

* Game_Start
* Enter_Room
* Enter_Room_First
* Leave_Room
* Leave_Room_First

See _Advanced: Creating Interaction II_ for how to use the remaining event listeners.

For the full list of event listeners, see <http://www.drakkashi.com/aine/references.php>. 

## Game start events

Event objects with the `Game_Start` event listener trigger at start-up. This is a useful event listener, since other object types cannot use programming language when declared. In some cases, one will want to use programming language before the game starts, e.g. for having items placed randomly. See _Advanced: Creating Interaction II_ on how to distribute items randomly.

Write an empty `Game_Start` event to the Player object:

    Player:{
        ...

        Event: Game_Start {
        }
    }

We will use this event to set a description for the Player object:

    Event: Game_Start {
        desc = "You are carrying a " + someItem.name + " and a " + someOtherItem.name + "."
        print(desc)
            // output: "You are carrying a Pen and a Paper."
    }

>When using a property of the parent object, you do not need to prefix the property with the instance name of the object, as you can see with `desc` in this example. This is otherwise required for the Engine to know which object to read the property from, as with the `name` property of the items.

>The `print()` function should output the value of the `desc` property to the Console at start-up, if open. `//` is a comment operator, and the remaining text on the same like after the operator will be ignored by the Engine. This comment is stating what the output should look like for this example.

You can also perform mathematical computatons at start-up with the `Game_Start` event listener:

    Event: Game_Start {
        ...

        num = 5 + 5*10
            // num is 55
    }

For more details on the `Game_Start` event listener, see <http://www.drakkashi.com/aine/ref/game_start.php>.

## Leave- and enter events

There are two types of leave- and enter event listeners. There are the `Leave_Room` and `Enter_Room` event listeners, which triggers whenever the player leaves or enters a room where the object, with the events, is present, respectively. Then there are the `Leave_Room_First` and `Enter_Room_First` event listeners, which only triggers the first time the previous conditions are true.

If an `Enter_Room_First` event triggers, then an `Enter_Room` event for the same object will not trigger also. Same goes for leave events. For this example we will make an `Enter_Room_First` event which triggers the `Enter_Room` event manually.

    Player: {
        ...

        Event: Enter_Room_First {
            trigger(Enter_Room);
        }

        Event: Enter_Room {
            
        }
    }

>`trigger()` is a method shared by all normal object types. Methods are functions which are called to through an object, and which normaly effects that same object directly. When calling to a property or method of the parent object (the object which the Event object is declared within), it is unnecessary to write the object as a prefix to the property or method. For more information, see <http://www.drakkashi.com/aine/ref/this.php>.

>`trigger()` triggers the event of the object with the parsed event listener manually. For more details on `trigger()`, see <http://www.drakkashi.com/aine/ref/trigger.php>.

It is important to understand that leave- and enter events will always trigger when you leave or enter a room, if placed within the Player object, as the player will always be present in these cases. Whereas if you have leave- and enter events in an item, these events will trigger only if the item is present in the room the player leaves or enters. Meaning if the player is carrying the item, it will be the same if the events were in the Player object, as the item will now always follow the player around, etc.

It is also useful to know the time at which these events trigger, exactly, because there is a method on the Player object named `moveTo()`, and another on the Room object named `enter()`, which can be used to move the player around. If a `Leave_Room` event moves the player to another room, then the `Enter_Room` event of the room the player was moving towards before being moved again will not trigger. Additionally, the `moveTo()` method never triggers any leave- or enter events, while the `enter()` method always does.

For more details on `moveTo()`, see <http://www.drakkashi.com/aine/ref/moveto.php>.

For more details on `enter()`, see <http://www.drakkashi.com/aine/ref/enterroom.php>.

# Creating custom events

Custom events represent actions for the given object, which the player can perform, in order to interact with that particular object. By default, custom events will be displayed as a list of options, when the player clicks the object on the GUI.

For creating a custom event, simply write a String text to the event identifier, instead of an event listener:

    Character: char1 {
        desc: "A red haired woman."
        ...

        Event: "Examine" {
            display(desc)
        }

        Event: "option2" {
        }

        Event: "option3" {
        }
    }

>This is a simple example with 3 custom events

Now if the player clicks on the female character, an option to examine the character will be displayed. If the player clicks on the event from the list, then the event will trigger. In this case, displaying the description of the female character.

Otherwise custom events are similar to events using event listeners, and can also be triggered manually using `trigger()`, see <http://www.drakkashi.com/aine/ref/trigger.php>.

![List of custom events](http://drakkashi.com/aine/assets/github/custom_events.png)

>Custom events will be listed in the order they are declared, so the upper most declared custom event will also be the upper most in the list. Events using event listeners will not show in the list.

# Examples

You now know the basics of how to use event listeners and custom events, so you are ready to learn how to use events, in order to make more common interactions in your game.

## Basic conversation

We will use custom events, in order to create some basic conversation with the female character. It is time we introduce another way of declaring events; for declaring events which are not enabled at game start:

    Character: char1 {
        ...

        Event: ["option3",false] {
        }
    }

>You can declare a list as the identifier of an Event object. The Engine expects the first entry to be the actual identifier for the Event object; an event listener for those types of events, and a String for custom events. The second entry should be either `true` or  `false`, and defines whether the event is enabled at game start.

When creating dynamic conversation it is useful to have different conversation actions which can be toggled depending on where the player is with the given character.

We will now change the name of our second custom event to "Greet", and third custom event to "Ask her name":

    Event: "Greet" {
    }

    Event: ["Ask her name",false] {
    }

![List of custom events](http://drakkashi.com/aine/assets/github/basic_conversation.png)

>Custom events which are disabled will not show on the list.

Next we wish to put some code into our Event objects, so we can display a conversation when the player clicks on these actions.

    Event: "Greet" {
        displaySpeech("Greetings my lady.",null,player);
        displaySpeech("Greetings sir, may I help you with anything?.",null,this);
        disableEvent("Greet");
        enableEvent("Ask her name");
    }

    Event: ["Ask her name",false] {
        displaySpeech("What's the name of such a fair lady?",null,player);
        displaySpeech("You my call me Stephernie. What's your name, traveler?",null,this);
    }

>`displaySpeech()` is a function which displays text with an image of the person attached to the text box, in addition to the text scrolling to insinuate speech. The first argument parsed to the function is the text, the second is for using an image as background, in this case `null`, and the third is the object of the person to display. For more details on `displaySpeech()`, see <http://www.drakkashi.com/aine/ref/displayspeech.php>.

![List of custom events](http://drakkashi.com/aine/assets/github/basic_conversation_greet.png)

>`enableEvent()` and `disableEvent()` are methods which enables and disables events with the parsed identifier, respectively. In this case it is used to hide the first option from the list, and show the second option in its place.

>For more details on `enableEvent()`, see <http://www.drakkashi.com/aine/ref/enableevent.php>.

>For more details on `disableEvent()`, see <http://www.drakkashi.com/aine/ref/disableevent.php>.

>`this` is an operator which refers to the parent object of the event. In this case the `this` refers to `char1`. For more details on `this`, see <http://www.drakkashi.com/aine/ref/this.php>.

Now that we have the character asking a question back, we should give the player a few replies to pick from:

    Character: char1 {
        ...

        Event: ["Ask her name",false] {
            ...

            disableEvent("Ask her name");
            enableEvent("Give her your name");
            enableEvent("Refuse!");
        }

        Event: ["Give her your name",false] {
            displaySpeech("A fair request, indeed. Thou may call me " + player.name + ".",null,player)
            displaySpeech("And I shall, " + player.name + ". Now that we are properly introduced, may I ask your true agenda?",null,this)
        }

        Event: ["Refuse!",false] {
            displaySpeech("Good riddance!",null,player)
            displaySpeech("My, such rudenss!",null,this)
        }
    }

This should give you the gist of how to make basic conversation. See _Basic: Displaying text and images_ for more ways to show text, and images.

## Take/Drop


# Nodes



## Root node

Root node are use to indicate witch dialogue will be the first to be displayed. Every new scene scene will contains one root node.

![root node](./images/root_node.png)

### Relations rules

Right connection rules (output connection)

 * Can only have one DIALOGUE (1 to 1)
 * Can be connected to multiple conditions node (1 to n)
 * Cannot be connected to SIGNALS
 * Cannot be connected to CHOICES



Left connection rules (incoming connection)

* None, only right connections are enables

  

## Dialogue Node

Dialogues node, as explicit their names are, will manage your character, portrait and what he's about to said at this specific time. It's composed of

- Character field: All the characters you have created with the character modal (Menu -> Settings -> Characters)
- Portrait: Linked to the selected character, it contains the portrait you want to display in your game
- Text: What the character will said. Will display the current sentence related to the current selected language
- Expand Button: Will open an external modal to wrote more text

![dialogue node](./images/dialogue_node.png)



### Relations Rules

Left connection rules (incoming connection)

 * Multiples DIALOGUES can have point to a single DIALOGUE (n to 1)

 * Only one conditions node can be connected to a Dialogue (1 to 1)

 * A choice is related to one dialogue (1 to 1)

  

Right connection rules (output connection)

 * Can only have an one to one connection to another DIALOGUE (1 to 1)
 * Can only have an one to one connection to an SIGNALS node (1 to 1)
 * Can be connected to multiple conditions node (1 to n)
 * Can have multiples choices (1 to n)





## Choice Node



![choice node](./images/choice_node.png)





## Condition Node

If you want to control witch dialogue or choice to be displayed at a specific moment, you will need to use the condition node. Be sure to manage the empty condition if you want a default path.

Two type are supported for the moment

* Boolean
* Number (greater, equal, lower, different)

![conditions node](./images/conditions_node.png)



### Relations Rules

Left connection rules (incoming connection)

 * ROOT can have one right connection to multiple CONDITIONS. A CONDITION can only be linked to one ROOT  (1 to 1)

 * DIALOGUE can have one right connection to multiple CONDITIONS. A CONDITION can only be linked to one DIALOGUE  (1 to 1)


  

Right connection rules (output connection)

 * Can be connected to one DIALOGUE (1 to 1)
 * Can be connected to one CHOICE (1 to 1)



## Signal Node

Signal are something really [Godotish](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html) but can be use on other engine. In my case, I use it directly with the Godot signal system.

Can emit 4 types of signals

* Empty
* String
* Vector2
* Number

![signal node](./images/signal_node.png)

### Relations Rules

Left connection rules (incoming connection)

 * Can only be linked by DIALOGUE (1 to 1)

  

Right connection rules (output connection)

 * None
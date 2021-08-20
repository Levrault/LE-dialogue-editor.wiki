

# Understanding the different types of node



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

  

### JSON

Root is the only node that doesn't use an uuid. Why? Because it will always be unique and called `root`. Your custom dialogue system should always look for the `root` key first. 



If there is no condition at all, only the next property will be set. 

```json
  "root": {
    "next": "8ca8447f-140a-4f62-b366-138d080a35a7"
  },
```



When combinin with the condition node, a `conditions` property will be add inside the root node. 

```json
   "root":{
      "conditions":[
         {
            "parent":"root",
            "next":"f52b144c-6ba9-4d3b-8255-a92e343123c5"
         },
         {
            "has_meet":{
               "value":true,
               "operator":"equal",
               "type":"boolean"
            },
            "parent":"root",
            "next":"f240e052-cea1-4e61-aa80-c927f5015fff"
         }
      ]
   },

```





## Dialogue Node

Dialogues node are well, what will be use by your dialogue UI. It can have a portrait, name and text.

- **Character field**: All the characters you have created with the character editor 
- **Portrait**: Since a character can have multiple emotion, a dropbox is created to let you choose with portrait should be use for this dialogue
- **Text**: What the character will said. Will display the current sentence related to the current selected language
- **Expand Button**: Will open an external modal to wrote more text
- **Characters counter**: A character counter can be set when creating a new projet. It will advert you if your text contains too much characters

![dialogue node](./images/dialogue_node.png)



Note that if you create a new name+text, the portrait field will be hide.

If you choose text only project, well, only the text field would be displayed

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



### JSON

Every dialogue is represented by an UUID at the first level of the json. 

```json
    "f52b144c-6ba9-4d3b-8255-a92e343123c5": { // UUID
        "name": "Actor1",
        "portrait": "res://assets/examples/godot.png",
        "text": {
            "en": "The empty condition should be the default\npath of your dialogue system",
            "fr": ""
        },
        "parent": "5fdfd233-bb75-4a80-890e-383dd9ab478c"
    },
```

* **name** represents the entity that is speaking (won't be present in text-only mode)
* **portrait** is an image to support the dialogue, this value is set in every dialogue if you want to change the portrait depending on the entity's reaction (only there in complete mode)
* **text** an object that will contains the dialogue in all the available language
* **next** the UUID of the next dialogue to be displayed



This structure can be use to create dialogue like this

<img src="/Users/lflangis/Devs/LE-dialogue-editor.wiki/images/castlevania_aria_sorrow_gba_dialogue.png" alt="Castlevania: Aria of Sorrow dialogue" style="zoom:50%;" />



Just like the root node, it can be linked to a condition node

```json
    "f52b144c-6ba9-4d3b-8255-a92e343123c5": { // UUID
         "conditions":[
           {
              "parent":"f52b144c-6ba9-4d3b-8255-a92e343123c5",
              "next":"f52b144c-6ba9-4d3b-8255-a92e343123c5"
           },
           {
              "has_meet":{
                 "value":true,
                 "operator":"equal",
                 "type":"boolean"
              },
              "parent":"f52b144c-6ba9-4d3b-8255-a92e343123c5",
              "next":"f240e052-cea1-4e61-aa80-c927f5015fff"
           }
        ],
        "name": "Actor1",
        "portrait": "res://assets/examples/godot.png",
        "text": {
            "en": "The empty condition should be the default\npath of your dialogue system",
            "fr": ""
        },
        "parent": "root"
    },
```





## Choice Node



![choice node](./images/choice_node.png)



Well this is almost like a dialogue node, but with only a small among of text. But the main different is that the choice node, will always be inside a dialogue node in the json file. 



### JSON

Just I wrote below, the choice node is contained inside a dialogue node

```json
    "a89874ed-2fa8-4818-a49c-044a3464eb0c": {
        "name": "Actor1",
        "portrait": "res://assets/examples/godot.png",
        "text": {
            "en": "Do you want to build a complexe dialogue\nsystem?",
            "fr": ""
        },
        "parent": "root",
        "choices": [ // here it is
            {
                "text": {
                    "en": "YES",
                    "fr": ""
                },
                "next": "4744ae77-d778-4eb1-8a84-068cc1687cd5",
                "parent": "a89874ed-2fa8-4818-a49c-044a3464eb0c"
            },
            {
                "text": {
                    "en": "No I just want some cute and short\ndialogue with a little bit of complexity",
                    "fr": ""
                },
                "next": "d0d5e299-28a6-4716-8712-4efa8d956e0d",
                "parent": "a89874ed-2fa8-4818-a49c-044a3464eb0c"
            }
        ]
    },
```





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



### JSON

Condition only exist inside a Root node and a Dialogue Node. 

```json
   "conditions": [
      { "next": "fd6200dc-6623-4e20-96a0-61ba6632be15" },
      {
        "live": { "value": 3, "operator": "equal", "type": "int" },
        "next": "7c7d4384-8bc4-487f-b560-98184ec06141"
      },
    ], 
```


## 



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



### JSON

4 types are managed for the moment
Empty, String, Vector2, Number

```json
    "f240e052-cea1-4e61-aa80-c927f5015fff": {
        "name": "Actor1",
        "portrait": "res://assets/examples/godot.png",
        "text": {
            "en": "Hey, I know you!",
            "fr": ""
        },
        "parent": "5fdfd233-bb75-4a80-890e-383dd9ab478c",
        "signals": {
            "hide_ui": {},
            "camera_offset": {
                "Vector2": {
                    "x": "10",
                    "y": "20"
                }
            },
            "camera_shake": {},
            "parent": "f240e052-cea1-4e61-aa80-c927f5015fff"
        }
    },
```


## 
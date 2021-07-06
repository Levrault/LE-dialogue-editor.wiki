Alright folks, since you can now export your dialogue, you will certainly want to use them in your game engine. Sadly, I can give you at universal and out of the box solution, since every game engine is different. But I hope those step will make it easier for you. 

My explanations are based on my working example made with Godot Engine that can be found right [here](https://github.com/Levrault/Levrault-s-2D-platformer-starter)



## Roles and delegations

### Player

- Should detect a NPC and display an indication to the user when it's happen
- Should sent witch input is pressed to the NPC to initiate the dialogue sequence



### NPC

- Load JSON file and manage with text should be loaded into the dialogue box. On my case, I set the name to match the path json file. eg. Npc_level_01 will check for `Npc_level_01.json`
- Wait for an input to be pressed when the player is in the interaction zone
- React depending on witch input is pressed



### Dialogue box

- Will receive the current dialogue data, sent by the NPC script
- Manage his own animation and transition
- Can be an unique instance or created when needed depending on your needs



![system](.\images\system.png)



## A working example with GDScript for the Godot Engine



### Download and test the dialogue system

Check [my platformer starter pack](https://github.com/Levrault/Levrault-s-2D-platformer-starter) to see an working example (DebugDialogue.tscn)

> Take note that my system is designed with portrait. It would needs some minors change to be use without it.



### Player scene and NPC interactions

If we check at my player scene, you will see an Area2D called `NpcInteraction`

![player_scene](.\images\player_scene.png)



His role is to check, whenever the player can interact with a NPC. It will also manage freeze the player and set the input to manage the dialogue instead of the player. 



```python
# Detect NPC and manage interactions the player can
# have with them
extends Area2D

enum States { idle, pending, continuing, choosing, ending }

var _npc: Npc = null
var _state = States.idle


# Should receive dialogue_box signals to indicate the current dialogue behavior (text, choices etc.)
func _ready() -> void:
	Events.connect("dialogue_last_text_displayed", self, "_on_State_changed", [States.ending])
	Events.connect("dialogue_text_displayed", self, "_on_State_changed", [States.continuing])
	Events.connect("dialogue_choices_displayed", self, "_on_State_changed", [States.choosing])
	Events.connect("dialogue_choices_pressed", self, "_on_State_changed", [States.pending])
	Events.connect("dialogue_timed_out", self, "_on_State_changed", [States.pending])
	connect("body_entered", self, "_on_Npc_entered")
	connect("body_exited", self, "_on_Npc_exited")
	set_process_unhandled_input(false)


# Listen to the interaction key to change the dialogue's status and only trigger it if the player is in the right state
# e.g. Start, skip, end dialogue
func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed("interaction"):
		_interact()
		return
	# allow jump to display next when dialogue is enable
	if not _state == States.idle and event.is_action_pressed("jump"):
		_interact()
		return


# Is it possible to interact with the npc ?
# @param {Npc} body
func _on_Npc_entered(body: Npc) -> void:
	set_process_unhandled_input(true)
	_npc = body
	_npc.is_interactable = true

	if _npc.is_auto_trigger:
		_interact()


# Is no longer possible to interact with the npc
# @param {Npc} body
func _on_Npc_exited(body: Npc) -> void:
	body.is_interactable = false
	set_process_unhandled_input(false)
	_npc = null


# Change Npc's interaction state
# @param {int} value - should be valid State's enum value
func _on_State_changed(value: int) -> void:
	_state = value


# Depending on the current dialogue box status (in animation, choice etc.)
# is witth change or emit the correct signals to update the behavior to the NPC and the dialogue box
func _interact() -> void:
	# last dialogue/interaction was displayed, end the interaction
	if _state == States.ending:
		owner.is_handling_input = true
		_npc.is_in_interaction = false
		_state = States.pending
		_state = States.idle
		Events.emit_signal("dialogue_finished")
		return

	# interaction with npc has begun
	if not _npc.is_in_interaction:
		owner.is_handling_input = false
		_npc.is_in_interaction = true
		_state = States.pending
		return

	if _state == States.continuing:
		_npc.next_interaction()
		_state = States.pending
		return

	if _state == States.choosing:
		return

	# call next interaction
	Events.emit_signal("dialogue_animation_skipped")

```



### NPC Scene and DialogueController



![npc_scene](.\images\npc_scene.png)



Npc.gd is used to set all needed conditions for the dialogue to be displayed. By that, I mean if you needs to set flag to change the dialogue behavior based on his condition field, it would be there.

It will also change the character state to know when he needs to listen to the player's input.



```python
# Non playable character
tool
class_name Npc
extends KinematicBody2D

export var conditions := {}
export var is_auto_trigger := false

var is_interactable := false setget set_is_interactable
var is_in_interaction := false setget set_is_in_interaction

onready var dialogue_controller: DialogueController = $DialogueController as DialogueController


# Set if the npc needs to listen the player's input
# @param {bool} value
func set_is_interactable(value: bool) -> void:
	is_interactable = value
	$Talk.visible = value


# Listent to the player's input until the NPC leave the interaction state
# When it's happen, all the dialogue tree is cleaned
# @param {bool} value
func set_is_in_interaction(value: bool) -> void:
	is_in_interaction = value
	if value:
		dialogue_controller.load()
		dialogue_controller.start()
	else:
		dialogue_controller.clear()


# If the npc is still listening the player's input, it will check for the possible next dialogue
# @param {bool} value
func next_interaction() -> void:
	dialogue_controller.next()


# Is used when the npc is displayed on a cinematic
func cinematic_close_dialogue() -> void:
	self.is_in_interaction = false
	Events.emit_signal("dialogue_finished")


```



This is where almost all the magic happen. The dialogue controller will read the json file and set the next dialogue, choices or emit the signals fields. In my case, it also linked to DialogueBox state, to know what action needs to be done when the user trigger the interaction key (skip to display all the dialogue, accept an choice etc.)

```python
# Owner dependant
# Read associated dialogue json file to NPC
# Based on NPC name
# Order and manage which dialogue is send to DialogueBox
class_name DialogueController
extends Node2D

const JsonReader: Script = preload("res://src/Utils/JsonReader.gd")

var _portraits_res := {}
var _dialogues := {}
var _conditions := {}
var _current_dialogue := {}

onready var dialogue_json: Dictionary = JsonReader.get_json(
	"res://assets/dialogues/%s.json" % [owner.get_name()]
)


# preload all portrait resources into memory
func _ready() -> void:
	_load_portrait_in_memory()


# Player has pressed the interaction button
# DialogueBox is displayed and root's node is readed to display the first text
func start() -> void:
	Events.emit_signal("dialogue_started")
	owner.set_process_unhandled_input(false)
	_current_dialogue = get_next(dialogue_json.root)
	change()


# @see Npc.gd 
# Will preload owner's condition in memory before displaying the first dialogue box
func load() -> void:
	_conditions = owner.conditions if owner.get("conditions") else {}


# Predict the next dialogue based on the current one
func next() -> void:
	_current_dialogue = get_next(_current_dialogue)
	change()


# Based on the json's file is data, the following interaction can be sent to the DialogueBox scene
# - Text and Portrait
# - Choice
# - Signal
# - Timer
# 
# @see DialogueBox.tscn and DialogueBox.gd 
func change() -> void:
	var text: String = _current_dialogue["text"][TranslationServer.get_locale()]
	Events.emit_signal(
		"dialogue_changed",
		_current_dialogue["name"],
		_portraits_res[_current_dialogue["portrait"]],
		text
	)

	if _current_dialogue.has("signals"):
		_emit_dialogue_signal(_current_dialogue["signals"])

	# player can make some choice
	if _current_dialogue.has("choices"):
		var conditions: Array = (
			_current_dialogue.get("conditions")
			if _current_dialogue.has("conditions")
			else []
		)
		Events.emit_signal(
			"dialogue_choices_changed", get_choices(_current_dialogue.choices, conditions)
		)
		Events.connect("dialogue_choices_finished", self, "_on_Choices_finished")
		return

	# timed dialogue
	if _current_dialogue.has("timer"):
		Events.emit_signal("dialogue_timed", _current_dialogue["timer"])

	# there is not linked dialogue
	if not _current_dialogue.has("conditions") and not _current_dialogue.get("next"):
		Events.emit_signal("dialogue_last_dialogue_displayed")
		clear()


# Clean all data when an interaction is over and the JSON file has been readed
func clear() -> void:
	_dialogues = {}
	_current_dialogue = {}
	_conditions = {}


# Extract the next dialogue box to be displayed based on the JSON file's data
# and current game's conditions
func get_next(node: Dictionary) -> Dictionary:
	if node.has("next"):
		return dialogue_json[node.next]

	var next := ""
	var default_next := ""
	if node.has("conditions"):
		var conditions = node.conditions.duplicate(true)
		var matching_condition := 0

		for condition in conditions:
			var predicated_next: String = condition.next
			condition.erase("next")

			if condition.empty():
				default_next = predicated_next

			# partial matching
			var current_matching_condition := 0
			for key in condition:
				if _conditions.has(key):
					# conditions will never match
					if _conditions.size() < condition.size():
						continue

					if condition.empty():
						default_next = predicated_next

					if _check_conditions(condition, key):
						current_matching_condition += 1

			if current_matching_condition > matching_condition:
				matching_condition = current_matching_condition
				next = predicated_next

	if not next.empty():
		return dialogue_json[next]

	assert(default_next.empty() == false)
	return dialogue_json[default_next]


# Extract choices for the current dialogue json data
func get_choices(choices: Array, conditions: Array = []) -> Array:
	if conditions.empty():
		return choices

	var result := []
	var conditional_choices := {}

	for choice in choices:
		if choice.has("uuid"):
			conditional_choices[choice.uuid] = choice
		else:
			result.append(choice)

	if conditional_choices.empty():
		return choices

	var matching_condition := 0
	for condition in conditions:
		var current_matching_condition := 0
		for key in condition:
			var predicated_next: String = condition.next
			condition.erase("next")

			if _conditions.has(key):
				# conditions will never match
				if _conditions.size() < condition.size():
					continue

				if condition.empty():
					result.append(conditional_choices[predicated_next])

				if _check_conditions(condition, key):
					current_matching_condition += 1

			if current_matching_condition > matching_condition:
				result.append(conditional_choices[predicated_next])

	# dialogue json file was badly configuarated since it doesn't have a default choice
	assert(not result.empty())
	return result


# Convert the json's file condition system to godot compatible conditions
# @param {Dictionary} condition
# @param {String} key
# @returns {bool}
func _check_conditions(condition: Dictionary, key: String) -> bool:
	match condition[key].operator:
		"lower":
			return condition[key].value > _conditions[key]
		"greater":
			return condition[key].value < _conditions[key]
		"different":
			return condition[key].value != _conditions[key]
		_:
			return condition[key].value == _conditions[key]


# Check all dialogue portrait and load them in memory
func _load_portrait_in_memory() -> void:
	for key in dialogue_json:
		var values: Dictionary = dialogue_json[key]
		if (
			not values.has("portrait")
			or values.portrait.empty()
			or _portraits_res.has(values.portrait)
		):
			continue
		_portraits_res[values.portrait] = load(values.portrait)


# Convert the json's file type value to godot compatible conditions
# Use by the signals data
func _convert_value_to_type(type: String, value):
	match type:
		"Vector2":
			return Vector2(value["x"], value["y"])

	return value


# Player has interacted with the choice, load next dialogue
func _on_Choices_finished(key: String) -> void:
	Events.disconnect("dialogue_choices_finished", self, "_on_Choices_finished")

	# get choice
	_current_dialogue = dialogue_json[key]
	change()


# Emit signal at current dialogue
# @param {Dictionary} signals
func _emit_dialogue_signal(signals: Dictionary) -> void:
	for key in signals:
		if not signals[key] is Dictionary:
			if signals[key] == null:
				Events.emit_signal(key)
				continue
			Events.emit_signal(key, signals[key])
			continue

		var multi_values_signal: Dictionary = signals[key]
		for type in multi_values_signal:
			var value = _convert_value_to_type(type, multi_values_signal[type])
			Events.emit_signal(key, value)

```



### DialogueBox container

This script manage most of the DialogueBox state. 

![dialogue_box_scene](.\images\dialogue_box_scene.png)



```python
# Receive and display dialogue between player and Npc
extends Control

enum States { pending, questionning }

var _message := ''
var _is_last_dialogue := false
var _state: int = States.pending

onready var _text = $Panel/Wrapper/Contents/Text/Message
onready var _name = $Panel/Wrapper/Contents/Text/Name
onready var _portrait = $Panel/Wrapper/Contents/Portrait
onready var _choices_panel = $Choices
onready var _choices_contents = $Choices/Wrapper/Contents
onready var _next = $Next
onready var _end = $End
onready var _timer = $Timer


func _ready() -> void:
	Events.connect("dialogue_started", self, "_on_Dialogue_started")
	Events.connect("dialogue_changed", self, "_on_Dialogue_changed")
	Events.connect("dialogue_finished", self, "_on_Dialogue_finished")
	Events.connect("dialogue_last_dialogue_displayed", self, "_on_Last_dialogue")
	Events.connect("dialogue_choices_changed", self, "_on_Choice_changed")
	Events.connect("dialogue_timed", self, "_on_Timed_changed")
	_timer.connect("timeout", self, "_on_Timeout")

	_next.hide()
	_end.hide()
	_choices_panel.hide()

	set_process_unhandled_input(false)


# Show/hide action button and manage when this is the last dialogue box
# that need to be displayed
func next_action() -> void:
	if _state == States.questionning:
		_choices_panel.visible = true
		_choices_contents.get_child(0).grab_focus()
		Events.emit_signal("dialogue_choices_displayed")
		_next.show()
		return

	if _is_last_dialogue and _state == States.pending:
		Events.emit_signal("dialogue_last_text_displayed")
		_end.show()
		return

	Events.emit_signal("dialogue_text_displayed")
	_next.show()


# show dialogue box
func _on_Dialogue_started() -> void:
	visible = true


# Convert text to bb_code, start text animation
# @param {String} message
func _on_Dialogue_changed(name: String, portrait: StreamTexture, message: String) -> void:
	_timer.stop()
	_message = message
	_name.text = name
	_portrait.texture = portrait
	_text.visible_characters = 0
	_text.parse_bbcode(message)
	_text.toggle_animation(true)


# Add and display player's choice
# @param {Array} choices
func _on_Choice_changed(choices: Array) -> void:
	_state = States.questionning
	for choice in choices:
		var button: Button = Button.new()
		button.text = choice["text"][TranslationServer.get_locale()]
		button.connect("pressed", self, "_on_Choice_pressed", [choice["next"]])
		_choices_contents.add_child(button)


func _on_Choice_pressed(next: String) -> void:
	for choice in _choices_contents.get_children():
		choice.queue_free()
	_state = States.pending
	_choices_panel.hide()
	Events.emit_signal("dialogue_choices_finished", next)
	Events.emit_signal("dialogue_choices_pressed")


# Reset dialogue
func _on_Dialogue_finished() -> void:
	hide()
	_timer.stop()
	_next.hide()
	_end.hide()
	_choices_panel.hide()
	_is_last_dialogue = false
	_text.toggle_animation(false)


# Last dialogue box has been displayed
# Is managed by DialogueController
func _on_Last_dialogue() -> void:
	_is_last_dialogue = true


# Timer controlled dialogue
# @param {float} time_left
func _on_Timed_changed(time_left: float) -> void:
	_timer.start(time_left)


# Hide and tell the player that dialogue box has timed out
func _on_Timeout() -> void:
	_on_Dialogue_finished()
	Events.emit_signal("dialogue_timed_out")

```


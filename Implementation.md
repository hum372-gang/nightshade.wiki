# Implementation

## Primitives

* Inkleton
  * The Inkleton is a singleton that orchestrates the Ink story's control over the frontend and vice versa.
  * The Inkleton can be blocked one or more times, which prevents it from being scheduled by Godot or emitting any more directives until it is unblocked at least as many times.
    * `blockers` is a counter; blocking increments it with no limit, and unblocking decrements it no lower than zero.
    * The Inkleton blocks itself once when the game first loads, and once every time it reaches a choice.
  * The Inkleton parses directives like `Verb1: Body;; Verb2: Body #SomeTag`
    * Directives on the same line separated by a double-semicolon will be emitted immediately following one another, even if one of them blocks.
    * Tags are applied to all of the directives on a line.
    * The Inkleton doesn't perform any validation on these directives, and it will probably break something if they are invalid.
* Directive
  * A directive is a Godot signal issued by the Inkleton. It has three fields: a verb or type, a body, and a set of tags, all of which are strings.
  * Anything can listen for directives, and uncaught directives are silently ignored.
* Choice
  * A choice is requested by the Inkleton. It can contain an arbitrary string, and exactly one choice can be taken whenever they are requested.
  * When choices are available, no directives can be issued, because the Inkleton is blocked.
* Actor
  * A Godot scene, stored in `res://actors`, extending `res://ent/actor/Actor.tscn`, and named like `ID.tscn`.
  * An actor has a globally-unique ID
    * The player actor's ID is `P`, which is hardcoded in several places and cannot be changed.
  * An actor has some set of children extending `ActorDriver`, which control its movement on the navigation mesh.
    * The player actor has a `HumanActorDriver` which reads controller inputs. Technically, any actor can have this, but they probably shouldn't.
  * An actor can be blocked one or more times, and will not be able to move (except by drivers where `bypasses_control_setting()` returns true) until it is unblocked an equal or greater number of times.
* Scene
  * A Godot scene, stored in `res://scene`, named like `ID.tscn`.
  * A scene has a globally-unique ID
  * A scene is loaded by `Scene: ID` directives.
  * A scene should contain a navmesh, but otherwise it can contain anything (except actors, those should be added via directives after loading the scene)

## Example Sequence of Events

```mermaid
sequenceDiagram
participant I as Inkleton
participant DQ as DialogueQueue
actor P as Player

activate I
I->>DQ: Thought: Hello, world!
DQ->>I: Block
deactivate I
note over DQ: Thoughts are blocking by default.<br>Also, Godot is single-threaded,<br>so this signal handler will always<br>run before the call to emit returns
create participant TH1 as ThoughtBubble
DQ->>TH1: Spawn
TH1->>P: Hello, world!
destroy TH1
TH1->>DQ: Done
DQ->>I: Unblock
activate I
note over I: Reached choice!
I->>I: Block
note right of I: Blocking doesn't immediately<br/>stop the Inkleton, it only<br>checks before and after<br>directives are sent.
create participant IH as InteractHandle
I-)IH: [Inspect: Thing, Exit: Door]
deactivate I
note over TH1,IH: This handle is for Inspect: Thing
P->>IH: Interact
IH->>I: Inspect: Thing
destroy IH
IH->>I: Unblock
activate I
note over I,DQ: Et cetera...<br>Repeat until the story is done.
I->>I: Block
deactivate I

```

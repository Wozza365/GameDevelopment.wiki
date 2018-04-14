Welcome to the ChangeLog for the **Echoes of Time MS1 Build**

changes with links are ones that I need to ask devs about

##### Table of Contents  
### [Changelog](#changelog)  
### [New features](#newfeatures)  
* [HUD Widgets](#menu)
* [Doors](#doors)
* [Windows](#windows)
* [Technical Debt](#debt)
* [End Game](#endgame)
* [Puzzle 1](#puzzle1)
* [Puzzle 2](#puzzle2)
* [Puzzle 3](#puzzle3)
* [HUD](#hud)
* [Art](#art)
* [SFX](#audio)

<a name="headers"/>

# Changelog (See closed pull requests for completion dates)
* Added HUD widgets for pause, menu, and settings
* Added split screen for two cooperative players, added ability for PC player switch between the two by pressing 'K' 
* Added gitignore file to repository
* created separate information for either player
* create timer that counts down on both UIs
* added the ability to pick up objects by pressing 'E'
* Fixed bug that caused player to fly by disabling collision with player and moving objects
* Removed the FPS mesh  placeholder from the FPS starter project
* Added functioning doors
* Created technical debt macros
* Added the endgame
* Imported first map mesh build into the game map
* Added the ability for the player to climb a ladder
* Added plant pot 
* Added door opened by two triggers
* Added gamepad prompt
* Added subtitles
* Added triggerbox prefab with an index that will trigger a dialog
* revisited game pad, implemented bug fixes
* Inserted art assets into the game
* Added basic animations into the game
* Added sound assets that may be triggered when picking up objects
* Added artifact blueprint
* Trigger the timer countdown when artifact picked up
* Inserted new art assets into the map
* Trigger plant pot based on three triggers
* Added sacrifice object and child flower instances
* Create sacrifice bowl
* Added door that opens when sacrifice bool has the correct flowers inside
* Added interact-able windows
* Added more art assets
* Replaced sacrifice bowl 'table' mesh with bowl mesh
* Added water particles FX and dissolving mesh FX
* Re-added the original starter content to the project into their own separate folder
* Insert bronze door mesh and material
* Created stand that the artifact with be placed in
* Added sounds for picking up and placing artifact
* Added ability to pick up artifact
* place artifact in stand if player approaches stand with artifact
* Added animation for unlocking a door with a key
* created windowswing and window controller classes
* Add script to level blueprint to trigger a door animation
* added sacrifice sound effects
* created door blueprint with sequence that animates open
* Deleted default starter content from assets
* created valve model asset
* Create blueprint that will rotate a valve when triggered
* Game map given new layout
* Made courtyard area thinner
* Bugfix for object teleporting between players
* Remove player colliding with flower assets
* Made item pickup prompt
* Created trapdoor
* Update door blueprint
* Separated maps into each puzzle, each of us can work seperately on our own map without conflicts
* Updated flower model
* Created an outline feature that would display any interact able object in a glowing outline when player is looking at it while in range (https://github.com/Wozza365/GameDevelopment/pull/122)
* Added new sound library
* Added door to new map that blocks player for puzzle one area
* Added flowers to future map
* Added sound effects for door grinding open and sacrifice bowl success sound effects
* Add the hint text in the map
* Reject incorrect flowers
* fix scale of flowers
* Added animation for climbing
* polished the game controller and keyboard
* Added Dialog Lines
* Added 'flair' to the main menu
* Added flowerbed meshes for the first puzzle
* Added post-processing to make the two timelines to look different
* Added ladder climbing
* Updated Gamepad prompt image
* Modified font

<a name="newfeatures"/>

# New features

<a name="menu"/>

## HUD Widgets [WIP]

* main menu map added to the project
* created main menu HUD widget
* add widget to HUD on main menu map load
* add buttons for exiting game

* added game pad support

<a name="doors"/>

## Doors [WIP]
* press F to open doors

<a name="windows"/>

## Windows [WIP]

<a name="debt"/>

## Technical Debt [WIP]
### Macros
* object interaction macro
* read & write to text file
* subtitle and hud prompt

<a name="endgame"/>

## Endgame [WIP]

* Added trigger for endgame that is activated when the game timer hits 0 or player enters a triggerbox

<a name="puzzle1"/>

## Puzzle One [WIP]

### Door opens when bowl is filled correctly

### Sacrifice Object

### Sacrifice Bowl

<a name="puzzle2"/>

## Puzzle Two [WIP]

### Plant Pot

### Door with two triggers

<a name="puzzle3"/>

## Puzzle Three [WIP]

### Artifact

* added collider that adds the artifact to player stores when colliding
* artifact is placed in stand when player in range and has artifact

<a name="hud"/>

## HUD Prompts


### Gamepad icon Prompts

### Subtitles

<a name="art"/>

## Created Art Assets [WIP]

### Animations

<a name="audio"/>

## Audio Assets [WIP]
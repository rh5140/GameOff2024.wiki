# Yarn Commands
Defined in [YarnCommands.cs](https://github.com/rh5140/GameOff2024/blob/main/CatAndNeighborsVN/Assets/Scripts/YarnCommands.cs)

## Changing Character Sprites
`<<Character {NAME} {true/false}>>`
- {NAME} is case-insensitive
  - Valid names: cat, selina, fashiondesigner, marie-elle, marieelle, vampirenurse, dorian, dorianvayne, pitfulrobot, fern
- {true/false} is case-sensitive and for whether the character appears on screen or not
- Ex. {Character Fern true} will display Fern, the pitiful robot, on screen

*Remember to set the sprite back to false at the end of the scene they're in*

## Changing Background
`<<Scene {IMAGE FILE NAME}>>`
- On the writing end, just put a comment instead of the command -- programmers can handle putting in the correct filename (case-sensitive)

## Show/Hide Selina and Item on Screen
`<<show_living_room>>` and `<<hide_living_room>>`

## Initiate Item Interaction
`<<item_interaction>>`

## End Item Interaction and Hide Item Sprite
`<<hide_item>>`

## Initiate Neighbor Selection
`<<neighbor_selection>>`

## Changing Scene
`<<change_scene {UNITY SCENE NAME}>>`
- Fades in the transition card (should update text with `<<update_card {STRING}>>`)

## Play Audio File
`<<play_audio {AUDIO_FILE_NAME}>>`
- The audio file must be inside the Assets/Resources/Audio folder

## Transition Cards
`<<wait 1.5>>`
- MUST INCLUDE THIS DELAY AFTER EACH FADE OUT to prevent dialogue from running while card is fading out

`<<update_card {STRING}>>`
- DO BEFORE EACH DAY'S SCENE TRANSITION
- You can include spaces by enclosing the string in quotes, like "Day 1"

`<<commute_to_home {STRING}>>`

`<<wait 2.5>>`

- Command for FADING IN a transition card DURING A SCENE (not between) with the desired string
- You can include spaces by enclosing the string in quotes, like "Later that day,\nat Apartment T8..."
- MUST INCLUDE THE DELAY
- Bad naming -- I thought this would only be used for TART scenes but needed to also be used for the ONE MEOWNTH LATER in the epilogue

`<<home_from_tart>>`
- Command for FADING OUT the current transition card
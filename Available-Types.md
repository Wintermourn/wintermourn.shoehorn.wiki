# Monster
Registers `Monsters` in PMDO, automatically handling sprites and IndexNums.

## Required Fields
- `files: object` : Files used to replace data. All fields are optional.
  - `data: string?` : Path to a monster's `.json` data. (Currently likely does not support `.jsonpatch` files.)
  - `portraits: string?` : Path to a portrait spritesheet, a `.portrait` file.
  - `sprites: string?` : Path to a monster's spritesheet, a `.chara` file.

## Optional Fields
- `habitat-tags: string[]` : A list of tags associated with a monster, used to assign the monster to dungeons/zones. (Note: not currently used as of version `0.1`)

# Element
Registers `Elements` in PMDO, handling matchups and types for monsters and skills.

Note: Elements will not have icons when registered (using a word joiner space), as a method to modify the font file is not yet known/implemented.

## Required Fields
- `file: string` : Path to a custom [[Element Data]] `.json` file.

# Skill

## Required Fields
- `file: string` : Path to a skill's `.json` data. (Currently does not support `.jsonpatch` files.)

# Intrinsic
Also known as an "Ability". 

## Required Fields
- `file: string` : Path to an intrinsic's `.json` data. (Currently does not support `.jsonpatch` files.)
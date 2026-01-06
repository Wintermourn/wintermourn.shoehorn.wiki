> [!WARNING]
> This page covers how to create a Shoehorn Pack as of version `0.1`. This information might become out of date with future changes.

To create and distribute data through Shoehorn, you must put everything you want to change into a Shoehorn pack. Doing this is very simple.

## 1. Create a folder inside `Shoehorn/`
This can be inside *any* mod in your mods folder, though I would recommend putting it inside the Shoehorn mod itself if you plan on sharing the pack individually.

------

## 2. Create the `.shoehorn` info file inside the folder
A `.shoehorn` file is used to specify what data types you want your pack to load and *how* you want them to be handled. This is essentially just a `.json` file underneath, so make sure to set your editor to use that for highlighting.

If you can't or don't want to use the name `.shoehorn` (for example, if your system automatically hides those files), you can also use these names:
- `pack.shoehorn`
- `pack.shoehorn.json`

------

## 3. Enter required information

A shoehorn pack info file **must** include a short set of fields in order to be loaded. You can view an example of this [here](https://github.com/Wintermourn/wintermourn.shoehorn/blob/main/_Examples/Shoehorn%20Pack%20Info/minimum%20viable%20pack.shoehorn).

- `shoehorn-version: number` : the first two version numbers of Shoehorn. Not currently used, but will likely be in the future in case of breaking changes. (as of writing, this should be `0.1`)
- `name: string` : the "friendly" name of your pack. This is something players and others will see when your pack is loaded, so use something nice.
- `description: string` : a description of your pack and what it does. This can be short, this can be long, it can be whatever you like.

In addition to these fields, you can also include an array of authors using `authors: ["name-1", "name-2"]`.

------

## 4A. Input Registration Data
Only follow this step if you want to register things in the game.

To register data with Shoehorn, your info file must include a `registration` table. This is split into a separate list for each available type. You can view more info [[here|Available Types]].

Each available type has a few shared fields that they use:
- `preferred-id: string` : The ID that you want for that entry. Note that this can be changed depending on the replacement mode below.
- `replacement-mode: string` : This controls how your data is handled in the case that something already exists with your `preferred-id`:
  - `replace` : the old data is replaced by the new data in your pack. This is the default.
  - `rename` : the ID of your data is changed until it doesn't match anything, following the pattern of `(preferred-id)-1`, `(preferred-id)-2`, and so on.
  - `ignore` : the new data is not registered, leaving the old data behind.

------

## 4B. Input Patch Data
Only follow this step if you want to patch quests and zones.

-- todo --

------

# Optional Fields
There are some optional fields that you may want to fill out in your info file if you want to create more advanced systems:
- `id-namespace: string?` : The namespace for your pack, used in [[ID resolution|ID Resolution]].
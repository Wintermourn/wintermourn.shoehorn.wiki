Certain fields in registered data files will be handled through Shoehorn's ID resolution system, something you may notice if you have overlapping names that you have fixed with the `rename` replacement mode. If you don't want this to work this way, you can control the system through the following means.

# Ignore Renaming
If you *do not* want Shoehorn to automatically change reference IDs to match the new given name of an entry, simply prefix the identifier with an exclamation mark (e.g. `"Element1": "dragon"` becomes `"Element1: "!dragon").

# Fallbacks & Namespacing
If you want to specifically reference an entry from another pack (note: incomplete as of version `0.1`) or fall back to something else if it does not exist, you may want to use the full ID resolver system.

To use this system, format the value like this: `!shoehorn{id1|fallback1|fallback2|...}`. 

Using this system grants access to a few things:
- **Fallbacks**: If `id1` does not exist, then each following entry will be tested until one does: `fallback1`, then `fallback2`, and so on. (If none are valid, then the whole thing is used and will probably error)
- **Namespaced IDs**: These follow the format `namespace:preferred-id`, using the [[namespace defined in your info file|Creating a Shoehorn#Optional Fields]]. If something exists in the pack with a matching `preferred-id`, it will automatically resolve to that entry's actual ID.
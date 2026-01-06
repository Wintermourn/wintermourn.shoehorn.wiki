This is a custom format for dynamically registering elements into the game.

# Fields
- `name: object` : Handles the player-friendly name of the element, shown in menus. This constructs a `LocalText` object.
  - `default: string` : The default name of the element.
  - `localizations: {[string]: string}` : Localized names of the element. Keys should be locale names, as seen in PMDO-native data files.
- `relations: object` : Controls relations with other elements in attacking and defending strength.
  - `strength-against: {[string]: string|integer}` : How effective this element is in attacking another element. This follows the standard format with [extensions listed below](#attacking-strength-against). Anything not defined here will default to `4` (default strength).
  - `resistance-against: {[string]: string|integer}` : How effective this element is in resisting against another element. This follows the standard format (note that this is defining another element's strength against this one) with [extensions listed below](#defending-resistance-against). Anything not defined here will default to `4` (default resistance).

# Effectivity Aliases
If you aren't familiar with the numbering system that PMDO uses for type effectivity, you can use these alternative strings instead:
## Attacking (`strength-against`)
- Equivalent to **0** (no strength): `none`
- Equivalent to **2** (very weak): `very_low`, `very_weak`
- Equivalent to **3** (weak): `low`, `weak`
- Equivalent to **4** (normal): `normal`, `average`
- Equivalent to **5** (super effective): `high`, `strong`
- Equivalent to **6** (extremely effective): `very_high`, `very_strong`

## Defending (`resistance-against`)
- Equivalent to **0** (immune): `immune`
- Equivalent to **2** (very high): `very_high`, `very_strong`
- Equivalent to **3** (high): `high`, `strong`
- Equivalent to **4** (normal): `normal`, `average`
- Equivalent to **5** (low): `low`, `weak`
- Equivalent to **6** (extremely low): `very_low`, `very_weak`
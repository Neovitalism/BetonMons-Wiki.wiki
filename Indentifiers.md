Identifiers are used to finely tune what the additions can do. There are currently 4 types of Identifiers, "Spec", "Apricorn", "Berry", and "Item". All of which more information can be found on below.

# Spec Identifiers
Spec identifiers are the most powerful of the Identifier types, able to specify any Pokémon down to the T. Spec identifier tags are not case-sensitive. Some specs have special rules, and some can only be used in certain additions. Multiple spec identifiers may be specified at once by separating them with a comma, like "p=ponyta,p=rapidash,shiny" will check if the Pokémon is a shiny Ponyta or Rapidash. All spec identifiers are found in the chart below. Remove all spaces from any entries.
| Spec | Values | Description |
|-|-|-|
| `AB:` | [abilityName] | Checks if the Pokémon has an ability by this name. Using more than one acts as "OR". |
| `Boss:` | [bossID] or "any" | Checks if the Pokémon is a boss of the specified type. Using more than one acts as "OR". Only usable in "[killpokemon](killpokemon link)" and "[takepicture](takepicture link)" objectives. Any will simply check if the Pokémon is a boss. |

# Apricorn Identifiers
Apricorn identifiers are the different colours of Apricorns (not case-sensitive), that's it. All options are "Red", "Yellow", "Blue", "Green", "Pink", "White", "Black", and "Any". You can specify multiple apricorns by adding a comma between each, like so: "red,blue,green,yellow".

# Berry Identifiers
Berry identifiers are simply the name of any berry, not case-sensitive, like "Sitrus", "aguav", or "oRaN". You can specify multiple berries by adding a comma between each, like so: "sitrus,aguav,oran". You can simply put "any" to specify any berry. 

# Item Identifiers
Item identifiers aren't quite like the other 3 identifiers.
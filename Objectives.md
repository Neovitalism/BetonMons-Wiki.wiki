Objectives are the most complicated out of the additions, but there's also the most of them. "[ ]" means the argument is non-optional. "<>" means that the argument is optional. All objectives that include the optional "\<notify:#>" must be added to BetonQuest's messages.yml under the language in use for notify to function. Every objective that uses notify will need a key added to the messages.yml. A copy of all notify keys together with some defaults will be at the bottom of this page for quick copying. For all notify keys that have "{3}", that's better explained on the config.yml page [here](). Otherwise, "{1}" will always be the player's progress out of "{2}", what you defined [amount] to be.

## Pixelmon Integration
| Objective Name | Description | Format | Notify Key |
|-|-|-|-|
| `breedpokemon` | This objective is passed when [amount] of eggs matching the Spec Identifier are collected. | "breedpokemon [Spec Identifier] [amount] \<notify:#>" | |
| `buyfromshopkeeper` | This objective is passed when the player purchases [amount] of items by the name specified from a shopkeeper. | "buyfromshopkeeper [Item Name (use -- for a space)] [amount] \<notify:#>" | |
| `catchpokemon` | | "catchpokemon [Spec Identifier] [amount] \<notify:#>" | |
| `choosestarter` | | "choosestarter" | |
| `craftnbt` | | "craftnbt [Item Identifier Key] [amount] \<notify:#>" | |
| `defeattrainers` | | "defeattrainers [amount] \<includeExtras> \<notify:#>" | |
| `evolvefrom` | | "evolvefrom [Spec Identifier] [amount] \<notify:#>" | |
| `evolveto` | | "evolveto [Spec Identifier] [amount] \<notify:#>" | |
| `gainexp` | | "gainexp [Spec Identifier] [amount] \<notify:#>" | |
| `hatchpokemon` | | "hatchpokemon [Spec Identifier] [amount] \<notify:#>" | |
| `killpokemon` | | "killpokemon [Spec Identifier] [amount] \<notify:#>" | |
| `levelpokemon` | | "levelpokemon [Spec Identifier] [amount] \<notify:#>" | |
| `pickapricorn` | | "pickapricorn [Apricorn Identifier] [amount] \<notify:#>" | |
| `pickberry` | | "pickberry [Berry Identifier] [amount] \<notify:#>" | |
| `selltoshopkeeper` | | "selltoshopkeeper [Item Name (use -- for a space)] [amount] \<notify:#>" | |
| `takepicture` | | "takepicture [Spec Identifier]" | |
| `trainerdefeat` | | "trainerdefeat [UUID]" | |
| `trainerloss` | | "trainerloss [UUID]" | |

## NeoExtras Integration
BetonMons adds 2 extra objectives if you have NeoExtras installed, to use with virtual trainers.
| Objective Name | Description | Format |
|-|-|-|
| `extrastrainerdefeat` | | "extrastrainerdefeat [Trainer File Name(without ".yml")]" |
| `extrastrainerloss` | | "extrastrainerloss [Trainer File Name(without ".yml"]" |

**All notify additions to add to messages.yml:**
```yaml
  breed_pokemon: '&6{3} bred: &e{1}/{2}'
  buy_from_shopkeeper: '&6{3} purchased: &e{1}/{2}'
  catch_pokemon: '&6{3} caught: &e{1}/{2}'
  craft_nbt: '&6{3} crafted: &e{1}/{2}'
  defeat_trainers: '&6Trainers defeated: &e{1}/{2}'
  evolve_from_pokemon: '&6{3} evolved: &e{1}/{2}'
  evolve_to_pokemon: '&6Pokémon evolved into {3}: &e{1}/{2}'
  gain_exp: '&6Experience gained on {3} Pokémon: &e{1}/{2}'
  hatch_pokemon: '&6{3} hatched: &e{1}/{2}'
  kill_pokemon: '&6{3} defeated: &e{1}/{2}'
  level_pokemon: '&6{3} defeated: &e{1}/{2}'
  pick_apricorn: '&6{3} apricorns picked: &e{1}/{2}'
  pick_berry: '&6{3} berries picked: &e{1}/{2}'
  sell_to_shopkeeper: '&6{3} sold: &e{1}/{2}'
```
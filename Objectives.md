Objectives are the most complicated out of the additions, but there's also the most of them. [] means the argument is non-optional. <> means that the argument is optional. All objectives that include the optional "<notify:#>" must be added to BetonQuest's messages.yml under the language in use for notify to function. Every objective that uses notify will be explained what's getting added to the messages.yml, along with a copy of them all together at the bottom of this page for quick copying. For all notify keys that have {3}, that's better explained on the config.yml page [here]().

## Pixelmon Integration
| Objective Name | Description | Format | Notify |
|-|-|-|-|
| `breedpokemon` | | "" | |
| `buyfromshopkeeper` | | "" | |
| `catchpokemon` | | "" | |
| `choosestarter` | | "" | |
| `craftnbt` | | "" | |
| `defeattrainers` | | "" | |
| `evolvefrom` | | "" | |
| `evolveto` | | "" | |
| `gainexp` | | "" | |
| `hatchpokemon` | | "" | |
| `killpokemon` | | "" | |
| `levelpokemon` | | "" | |
| `pickapricorn` | | "" | |
| `pickberry` | | "" | |
| `selltoshopkeeper` | | "" | |
| `takepicture` | | "" | |
| `trainerdefeat` | | "" | |
| `trainerloss` | | "" | |

## NeoExtras Integration
BetonMons adds 2 extra objectives if you have NeoExtras installed, to use with virtual trainers.
| Objective Name | Description | Format | Notify |
|-|-|-|-|
| `extrastrainerdefeat` | | "" | |
| `extrastrainerloss` | | "" | |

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
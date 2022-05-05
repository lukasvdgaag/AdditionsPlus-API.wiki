# Overview
On this page, we will be discussing how you can create all different kinds of custom items with the AdditionsPlus plugin. For all features to work correctly, please make sure that you are running the latest version of AdditionsPlus. Please know that some features may not be available on all versions of Bukkit/Minecraft.

* [The basic item](#The-basic-item)
* [Add click actions & additional options](#Add-click-actions-&-additional-options)
* [Special materials](#Special-materials)
  * [Player heads](#Player-heads)
  * [HeadDatabase integration](#HeadDatabase-integration)
  * [ItemsAdder integration](#ItemsAdder-integration)
  * [Potions](#Potions)
  * [Colored leather armor](#Colored-leather-armor)


## The basic item
Within AdditionsPlus, we work with custom items that each have unique identifiers. This identifier is used to identify the item in an inventory, but also to give the item to players and is case-sensitive.
As you probably know, all items in Minecraft have basic information like the material type, amount, display name, lore, enchantments, durability, and item flags. Below is an example configuration of all these basics combined into one item.
All strings (messages) in the AdditionsPlus plugin allow the usage of (player-specific) placeholders, with PAPI support. You can also add HEX colors and gradients on 1.16+ servers.
```yaml
customItem: # the unique identifier
  material: DIAMOND_SWORD
  amount: 1
  displayName: "&6Magic Sword"
  lore:
  - "&7This is a &bmagic sword &7that"
  - "&7should be kept safe at all times."
  - ""
  - "&eWatch it, &d%player%&e!"
  - "&eBecause it can only be used 5 times."
  # format for enchantments are: 'ENCHANTMENT:LEVEL', eg 'DAMAGE_ALL:2'
  # these need to follow Bukkit names, which can differ from Minecraft names.
  # https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html
  enchantments:
  - DAMAGE_ALL:5
  - KNOCKBACK:1
  durability: 5 # the durability that's left of the item.
  # item flags also need to follow Bukkit names, which can be found here:
  # https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html
  itemFlags:
  - HIDE_ENCHANTS
```

## Add click actions & additional options
AdditionsPlus offers a broad variety of actions that can be used to execute certain actions within your server, often tied to players. For items, you can add these actions for left- and right-click interactions. Add the following to your item configuration:  
You can find a list of actions here: https://www.gcnt.net/additionsplus/actions
```yaml
  left_click_actions:
  - "[msg]&aYou left-clicked this cool item!"
  - "[command]help"
  
  right_click_actions:
  - "[msg]&aYou right-clicked this cool item!"
  - "[title]&d&lHEY!\n&eCool, right?"
```

# Special materials
## Player heads
AdditionsPlus allows you to create a skull with the skin of a player by setting the material to `HEAD-<playerNameHere>`. Replace <playerNameHere> with the name of the player that you want to be displayed if you know the name. It is also possible to create dynamic heads, with the owner of the viewer/owner of the item/menu by using `%player%` as the player name: `HEAD-%player%`.
```yaml
  material: "HEAD-%player%" # Skull of the viewer/owner of the item or menu.
  material: HEAD-bob # Skull of the player bob.
```

## HeadDatabase integration
We allow you to use [HeadDatabase](https://www.spigotmc.org/resources/14280/) skulls as base items by setting the material to `HDB-<skullId>`. Here, you replace <skullId> with the name of the skull. You can find the ids in the lore of the skull item (in-game), or on the [Minecraft Heads website](https://minecraft-heads.com/).
```yaml
  material: "HDB-51897" # Displays a Snail head
```

## ItemsAdder integration
We allow you to display your [ItemsAdder](https://www.spigotmc.org/resources/73355/) creations as base items by setting the material to `IA-<itemId>`. Here, you replace <itemId> with the complete identifier of the ItemsAdder item.
```yaml
  material: "IA-example_item"
```

## Potions
You can customize potions by changing the base potion and additionally the color. Potions include the materials `SPLASH_POTION`, `POTION`, and `LINGERING_POTION`. Potions hold a couple of extra properties besides the default ones: the potion type, whether it's upgraded (higher level), whether it's extended (longer duration), and an additional color that overrides the default.  
**[!]** *Currently it is not yet possible to add custom potion effects to the potions.*
```yaml
  material: SPLASH_POTION
  # the base type of the potion.
  # this needs to follow Bukkit names, which can be found here:
  # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionType.html
  potion_type: POISON
  potion_extended: true # whether the potion is extended (longer duration).
  potion_upgraded: false # whether the potion is upgraded (higher level).
  # the HEX color of the potion.
  # please know that using this will set the base potion to "WATER" since they can't all have colors.
  potion_color: "#118c44"
```

## Colored leather armor
In Minecraft, leather armor supports the use of custom RGB colors. This includes `LEATHER_HELMET`, `LEATHER_CHESTPLATE`, `LEATHER_LEGGINGS`, and `LEATHER_BOOTS`. Colors should be in HEX format.
```yaml
  material: LEATHER_CHESTPLATE
  armor_color: "#5ed6b0" # light blue-colored armor
```
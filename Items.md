# Overview
On this page, we will be discussing how you can create all different kinds of custom items with the AdditionsPlus plugin. For all features to work correctly, please make sure that you are running the latest version of AdditionsPlus. Please know that some features may not be available on all versions of Bukkit/Minecraft.

## A basic item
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

## Added click actions & additional options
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
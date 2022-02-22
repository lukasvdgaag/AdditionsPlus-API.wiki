[wiki-hook]: ./Hook-into-AdditionsPlus
[actionSender]: https://www.gcnt.net/javadocs/additionsplus/net/gcnt/additionsplus/api/actions/ActionSender.html

# Overview
On this page, we will be explaining how you can integrate the AdditionsPlus action in your plugin. You will eventually be able to execute a list of action strings from the config. Please make sure that you have set up the dependency correctly. You can read how [here]([wiki-hook]).

# Perform a list of actions
In AdditionsPlus, we work with [ActionSenders]([actionSender]). This is basically a wrapper class / bridge for console senders and players.
All queued actions have a primary executor. This is often the 'owner' of the action, to whom the actions are targeted.

Let's say you are making a game plugin, and you want to perform a list of win actions for the player that won the game. Below is a method that allows you to do this:
```java
public void performWinActions(Player player) {
    AdditionsPlugin additions = (AdditionsPlugin) Bukkit.getPluginManager().getPlugin("Additions");
    ActionSender sender = additions.getAPI().getActionSender(player);

    List<String> actions = main.getConfig().getStringList("win-actions"); // gets the 'win-actions' from the config.yml file. Replace main with your main class.
    additions.getAPI().performActions(sender, actions); // queues the actions.
}
```
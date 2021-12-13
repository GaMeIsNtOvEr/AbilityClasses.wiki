Creating ClassAbilities would be the hardest part of your code 
I mean there is nothing harder than this part but it is not really hard it is based on the ability you want to create.
However lets get started with Creating a custom Class which i really recommend
After naming it add implement Listener and register your class as listener in main class
now lets create an InteractEvent
```java
public class cool implements Listener {
    @EventHandler
    public void onPlayerAction(PlayerInteractEvent event) {
        
    }
}
```
So the next thing would be checking if the player even has the cool class or no
so we can start by adding a basic if : 
```java
    @EventHandler
    public void onPlayerAction(PlayerInteractEvent event) {
        Player player = event.getPlayer();
        if (AbilityClassPlayer.hasAbility(player, "cool")) {
            player.sendMessage("woah! you're so cool!");
        }
    }
```
 In this code AbilityClassPlayer.hasAbility will gets a player from you to load the player data file and an string which is class name
it will simply checks player data files and if Class : "cool" so it will returns true and if it returns true that message would be sent to the player.
you can also use this to check if player has selected a class or not AbilityClassPlayer.hasAbility(player);
so when we checked that player has the class so ... we need to make sure that player cant use the ability while his ability is in cooldown so: 
```java
   @EventHandler
    public void onPlayerAction(PlayerInteractEvent event) {
        Player player = event.getPlayer();
        if (AbilityClassPlayer.hasAbility(player, "cool")) {
            if (AbilityClassPlayer.ableToUseAbility(player, 1)) {
                player.sendMessage("You are cool! because you can use this ability!");
            }
        }
    }
``` 
we've checked that player can use his first ability or not
AbilityClassPlayer.ableToUseAbility will check the player configuration file so it needs a player to load his files.
after that we have an integer its abilitynumber
forexample we are now looking for 
```yml
Ability1 : true
```
And if Ability1 is true so it will returns a true and that message would be sent to the player.
After All... we need to define what action is player doing so!
```java
  @EventHandler
    public void onPlayerAction(PlayerInteractEvent event) {
        Player player = event.getPlayer();
        if (AbilityClassPlayer.hasAbility(player, "cool")) {
            if (AbilityClassPlayer.ableToUseAbility(player, 1)) {
                if (AbilityKeysAPI.RightClick(event,player)) {
                    //create some magics
                }
            }
        }
    }
```
this will checks if player rightclicked or not.
(Rightclicking on air with an empty hand would not work)
This was the basic of creating abilities that you may needed to know
AbilityClasses DOES NOT has any Custom abilities to add but im thinking on it.
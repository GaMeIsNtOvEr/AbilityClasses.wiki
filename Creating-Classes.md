so...
You may want to create your own custom classes but you have no idea because the api may be a bit difficult to you and you may couldnt expect some methods!
There are 2 ways to create your classes.
Using api or not using it
But i highly recommend you to use API it makes creating classes really easy.
However we can start by creating an PlayerJoinEvent. 
```java
@EventHandler
public void onPlayerJoin(PlayerJoinEvent event) {


}
```
The First step is really easy. you should add your class icon and description and some more details to it!
sooo i'd rather to create another void
```java
    public void cool() {
        ItemStack cool = new ItemStack(Material.STICK, 1); //your class icon in joinGUI
        ItemMeta coolMeta = cool.getItemMeta(); //your class icon item meta in joinGUI (It is used to configure more)
        coolMeta.setDisplayName(ChatColor.WHITE + "cool"); //Name of your class in the joinGUI (if cursor moves on your class icon it shows this name)
        List<String> lore = new ArrayList<>(); // now lets start by creating a lore so you can describe more about your class
        lore.add(ChatColor.GRAY + "§7Im a cool class"); // line 1
        lore.add("Type : " + "Offensive"); //line 2
        lore.add(ChatColor.YELLOW + "⭐⭐⭐⭐⭐⭐⭐⭐⭐⭐⭐⭐");//line 3 (you can add more lines if you want 
        String coolName = "&bcool".replace("&","§"); //Name of your class in the joinGUI 
    }
```
So we've created our icon and its ready to get added to the join GUI but... how?
well i've created a method that makes it really easy with just giving these information to it.
```java
AbilityClassAPI.create(classname, icon, iconMeta , lore ,nameinConfigurationFiles, amountofAbilities);
```
It may looks hard a bit but it isnt.
Now we want to add this to our class
it should looks like this : 
```java
    ItemStack cool = new ItemStack(Material.STICK, 1); //your class icon in joinGUI
        ItemMeta coolMeta = cool.getItemMeta(); //your class icon item meta in joinGUI (It is used to configure more)
        coolMeta.setDisplayName(ChatColor.WHITE + "cool"); //Name of your class in the joinGUI (if cursor moves on your class icon it shows this name)
        List<String> lore = new ArrayList<>(); // now lets start by creating a lore so you can describe more about your class
        lore.add(ChatColor.GRAY + "§7Im a cool class"); // line 1
        lore.add("Type : " + "Offensive"); //line 2
        lore.add(ChatColor.YELLOW + "⭐⭐⭐⭐⭐⭐⭐⭐⭐⭐⭐⭐");//line 3 (you can add more lines if you want 
        String coolName = "&bcool".replace("&","§"); //Name of your class in the joinGUI
        AbilityClassAPI.create(coolName.replace("&","§"), cool, coolMeta,lore,"cool",3); //Adding the class into GUI
    }
```

Classname must be a String.
icon must be an ItemStack.
iconMeta must be an ItemMeta it doesnt matter if you dont want to have it or you want you should give it even if you didnt added something!
lore is a List you dont need to use ```java itemMeta.setLore(lore);``` you must only give the lore 
nameinConfigurationFile is really important and you should not give it randomly
well AbilityClass will save every class data's which would be needed.
nameinConfigurationFile will set the class name for player
I mean if you name it "Cool"
it would be like this in your class:
```yml
Class : cool
```
And you need this information while adding your custom abilities.
AmountofAbilities is a kind of Integer it only detects how much abilities does your class has (It stores them in player data configuration files)
if you set it 3 as an example
you can see this in your player data configuration file
```yml
Class : cool
Ability1 : true 
Ability2 : true
Ability3 : true
```
you can use these Ability+number for creating cooldown.
However...
Done Your class has been created :)
But it isnt all thing you need to know.
you've just created your class but your class doesnt do anything when player choose it cause where is the main part... i mean your super cool abilities?
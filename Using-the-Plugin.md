The information on this page is meant for people who have already installed Iocia Economy in their plugins folder and have started their server at least once to generate config files. Or for people curious about the functionality of the plugin.

**Creating Currency Types**    
Here I will show you how to create your own currency type, after each step, I will show an example of what it would look like in your Currency.yml config file. In this example, I will create a currency type called "Iron".   
First, I must decide on an ID tag to give my new currency. I will use "iron" as my ID tag to keep it simple. It should be noted this ID tag can be anything you want, as long as it is unique from all other IDs.  
~~~~
iron:
~~~~     
Now I must add attribute tags to my new currency. Currently there are four supported attribute tags:  
**1.    display-name:** The "user friendly" name that appears in game (supports color codes).  
**2.    permissions:** A string list of any permissions required to use the currency. As long as a player has at least one of the        permissions in the list, they can use the currency (they DO NOT have to have all of the permissions in the list).   
**3.    enabled:** Sets whether or not this currency can be directly used by players. If set to true, the currency can be traded, used in transactions, and seen by the player. If set to false, players cannot directly interact with the currency; this can be used if plugins which implement this plugin want to use the economy API to store hidden economy data such as points in a minigame or specific counters like vote counters.   
**4.    initial-amount:** The starting value that players will have upon joining the server for the first time.   
I will some tags to my new iron currency:  
~~~~
iron:   
    display-name: "&fIron"   
    permissions: [economy.iron]   
    enabled: true   
    initial-amount: 1250
~~~~ 
   
**Commands**
All commands which can have different currency types in the parameters such as /Pay use the currency type ID.  
* **/Balance**: Allows players to see the balance of currency types they have access to. Aliases: /bal, /b.
* **/BalanceOther**: Allows admins to the see the balance of other players. Aliases: /balo, /bo, /balother, /bother.
* **/Pay**: Allows players to pay or transfer funds to another player.
* **/Economy**: Allows access to admin economy commands. Aliases: /econ.
* **/Economy Give**: Give funds to another player.
* **/Economy Subtract**: Subtract funds from another player. Aliases: /Economy sub.
* **/Economy Set**: Set a player's balance.
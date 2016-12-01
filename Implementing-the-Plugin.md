**I will update this page as I refine my documentation**   
Once you have added Iocia Economy as a dependency in your project, there are two ENUMs you can use to perform actions on:   
**1. PlayerCoinController:** Access this ENUM to modify player specific economy data. Some example code form the controller ENUM would look like this:   
`PlayerCoinController.getPlayerCoin(playerUUID).setBalance("currencyID", 100);`  
   
**2. CurrencyContainer:** Access to methods to access the registered currency data. Some example code from the container ENUM would look like this:   
`String name = CurrencyContainer.getCType("currencyID").getDisplayName();`
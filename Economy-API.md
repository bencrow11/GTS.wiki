# Using a different Economy mod with GTS.

GTS has an interface that is used for transactions. You need to implement this and it's functions using your chosen economy mod:

```java
import org.pokesplash.gts.api.economy.GtsEconomy;

public class MyEconomyBridge implements GtsEconomy {

   @Override
   public boolean add(UUID player, double amount) {
      // Your code goes here.
      return true;
   }

   @override
   public boolean remove(UUID player, double amount) {
      // Your code goes here.
      return true;
   }

   @Override
   public boolean transfer(UUID sender, UUID receiver, double amount) {
      // Your code goes here.
      return true;
   }

}
```

Now that you have implemented the interface with the transactions. You have to tell GTS to use the class. To do this, you add it to the GtsEconomyProvider class:

```java
import org.pokesplash.gts.api.economy.GtsEconomyProvider;

GtsEconomyProvider.putEconomy(Priority.HIGH, new MyEconomyBridge());
```

The above code should likely be in the mod initializer method somewhere. If you're running fabric, you might need to run this code after both GTS and the other economy mod have loaded with a lifecycle event. 

You can find an example of an economy bridge [here](https://github.com/bencrow11/Gts-BlanketEconomy-Bridge).
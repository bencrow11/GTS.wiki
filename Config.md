# Default Config

```
{
  "version": "2.0.0",
  "broadcastListings": true,
  "enablePermissionNodes": true,
  "maxListingsPerPlayer": 8,
  "listingDuration": 72,
  "minPrice1IV": 10000,
  "minPrice2IV": 20000,
  "minPrice3IV": 30000,
  "minPrice4IV": 40000,
  "minPrice5IV": 50000,
  "minPrice6IV": 60000,
  "minPriceHA": 50000,
  "minPriceLegendary": 50000,
  "minPriceUltrabeast": 30000,
  "maximumPrice": 1000000,
  "customItemPrices": [
    {
      "item_name": "cobblemon:assault_vest",
      "min_price": 10000.0
    }
  ],
  "bannedItems": [
    "cobblemon:lucky_egg"
  ],
  "bannedPokemon": [
    "magikarp"
  ]
}
```

# Config Settings

- **version** - ``String`` - The file version, this should not be touched.
- **broadcastListings** - ``boolean``- should listing events be sent in chat.
- **enablePermissionNodes** - ``boolean`` - Should user commands ignore permission nodes.
- **maxListingsPerPlayer** - ``integer`` - The number of listings a player can have at once.
- **listingDuration** - ``integer`` - The duration, in hours, that a listing should last, setting this to -1 will remove listing timers.
- **minPrice1IV** - ``double`` - The minimum price for a pokemon with one full stat (31 IVs).
- **minPrice2IV** - ``double`` - The minimum price for a pokemon with two full stats (31 IVs).
- **minPrice3IV** - ``double`` - The minimum price for a pokemon with three full stats (31 IVs).
- **minPrice4IV** - ``double`` - The minimum price for a pokemon with four full stats (31 IVs).
- **minPrice5IV** - ``double`` - The minimum price for a pokemon with five full stats (31 IVs).
- **minPrice6IV** - ``double`` - The minimum price for a pokemon with six full stats (31 IVs).
- **minPriceHA** - ``double`` - The minimum price for a pokemon with a hidden ability.
- **minPriceLegendary** - ``double`` - The minimum price of legendary pokemon.
- **minPriceUltrabeast** - ``double`` - The minimum price of ultrabeast pokemon.
- **maximumPrice** - ``double`` - The maximum possible value a listing can be sold at.
- **customItemPrices** - ``list`` - A list of item IDs and their minimum prices.
- **bannedItems** - ``list`` - A list of items that should not be allowed to be listed.
- **bannedPokemon** - ``list`` - A list of pokemon that should not be allowed to be listed.
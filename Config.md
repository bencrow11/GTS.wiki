# Default Config

```
{
  "version": "2.1",
  "broadcastListings": true,
  "enablePermissionNodes": true,
  "maxListingsPerPlayer": 8,
  "listingDuration": 72,
  "discord": {
    "useWebhooks": false,
    "url": "WEBHOOK_URL"
  },
  "showBreedable": false,
  "minPrice1IV": 10000.0,
  "minPrice2IV": 20000.0,
  "minPrice3IV": 30000.0,
  "minPrice4IV": 40000.0,
  "minPrice5IV": 50000.0,
  "minPrice6IV": 60000.0,
  "minPriceHA": 50000.0,
  "minPriceLegendary": 50000.0,
  "minPriceUltrabeast": 30000.0,
  "maximumPrice": 1000000.0,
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
- **discord** - Discord webhook settings.
- **showBreedable** - ``boolean`` - Should GTS show if the Pokemon is breedable or not.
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
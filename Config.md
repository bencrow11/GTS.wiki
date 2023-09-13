# Default Config

```
{
  "max_listings_per_player": 8,
  "listing_duration": 72,
  "min_price_1_IV": 10000.0,
  "min_price_2_IV": 20000.0,
  "min_price_3_IV": 30000.0,
  "min_price_4_IV": 40000.0,
  "min_price_5_IV": 50000.0,
  "min_price_6_IV": 60000.0,
  "min_price_HA": 50000.0,
  "maximum_price": 1000000.0,
  "min_item_prices": [
    {
      "item_name": "cobblemon:assault_vest",
      "min_price": 10000.0
    }
  ],
  "banned_items": [
    "cobblemon:lucky_egg"
  ]
}
```

# Config Settings

- **max_listings_per_player** - ``integer`` - The maximum amount of listings a player can have.
- **listing_duration** - ``integer`` - The time, in hours, a listing should last for.
- **min_price_1_IV** - ``float`` - The minimum price a Pokemon that has 1 stat with 31 IVs should be listed for.
- **min_price_2_IV** - ``float`` - The minimum price a Pokemon that has 2 stats with 31 IVs should be listed for.
- **min_price_3_IV** - ``float`` - The minimum price a Pokemon that has 3 stats with 31 IVs should be listed for.
- **min_price_4_IV** - ``float`` - The minimum price a Pokemon that has 4 stats with 31 IVs should be listed for.
- **min_price_5_IV** - ``float`` - The minimum price a Pokemon that has 5 stats with 31 IVs should be listed for.
- **min_price_6_IV** - ``float`` - The minimum price a Pokemon that has 6 stats with 31 IVs should be listed for.
- **min_price_HA** - ``float`` - The minimum price a Pokemon that has a Hidden Ability should be listed for.
- **maximum_price** - ``float`` - The maximum price a listing can be listed at.
- **min_item_prices** - ``list`` - A list of items with their minimum prices. Each item must have:
  - **item_name** - ``string`` - The id of the item.
  - **min_price** - ``double`` - The minimum price that item can be listed for.
- **banned_items** - ``list of strings`` - The id's of the items that should not be allowed to be listed.
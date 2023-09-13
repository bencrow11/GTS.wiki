# Default Language Config

```
{
  "title": "Gts",
  "purchase_pokemon_message_buyer": "§2You have bought {pokemon} from {seller}!",
  "purchase_item_message_buyer": "§2You have bought {item} from {seller}!",
  "cancel_pokemon_listing": "§6The {pokemon} listing has been cancelled!",
  "cancel_item_listing": "§6The {item} listing has been cancelled!",
  "return_pokemon_listing_success": "§2You have received the {pokemon} listing!",
  "return_pokemon_listing_fail": "§cCould not receive the {pokemon} listing.",
  "return_item_listing_success": "§2You have received the {item} listing!",
  "return_item_listing_fail": "§cCould not receive the {item} listing.",
  "maximum_listings": "§cYou can only have a total of {max_listings} listings.",
  "minimum_listing_amount": "§cYour listing must meet the minimum price of {min_price}",
  "maximum_listing_price": "§cYour listing must be below the maximum price of {max_price}",
  "listing_success_pokemon": "§2Successfully added your {pokemon} to GTS!",
  "listing_fail_pokemon": "§cFailed to add your {pokemon} to GTS!",
  "no_pokemon_in_slot": "§cCould not find any Pokemon in the given slot!",
  "no_item_in_hand": "§cCould not find an item in your hand!",
  "item_is_banned": "§c{item} is banned from GTS!",
  "not_enough_items": "§cYou don\u0027t have enough {item} in your inventory to list this item!",
  "listing_success_item": "§2Successfully added your {item} to GTS!",
  "listing_fail_item": "§cFailed to add your {item} to GTS!",
  "no_item_id_found": "§cCould not find an item!",
  "item_amount_is_zero": "§cListing amount can not be zero!",
  "reload_message": "§2Reloaded Configs!",
  "insufficient_funds": "§cYou do not have enough money to purchase this listing!",
  "listing_bought_pokemon": "§2Your {pokemon} has been bought by {buyer}",
  "listing_bought_item": "§2Your {item} has been bought by {buyer}"
}
```

# Language Values
- ``title`` - The title that is shown at the top of all GTS menus.
- ``purchase_pokemon_message_buyer`` - The message sent to the buyer when purchasing a Pokemon.
- ``purchase_item_message_buyer`` - The message sent to the buyer when purchasing an Item.
- ``cancel_pokemon_listing`` - The message sent to the owner and person who cancelled a Pokemon listing.
- ``cancel_item_listing`` - The message sent to the owner and person who cancelled an Item listing.
- ``return_pokemon_listing_success`` - The message sent when a Pokemon was successfully returned to the player from their expired menu.
- ``return_pokemon_listing_fail`` - The message sent when a Pokemon could not be returned to the player from their expired menu.
- ``return_item_listing_success`` - The message sent when an Item was successfully returned to the player from their expired menu.
- ``return_item_listing_fail`` - The message sent when an Item could not be returned to the player from their expired menu.
- ``maximum_listings`` - The message when a player tries to list more listings than allowed in the config.
- ``minimum_listing_amount`` - The message when a player tries to list something for less than its minimum price.
- ``maximum_listing_price`` - The message when a player tries to list something for higher than the allowed price in the config.
- ``listing_success_pokemon`` - The message when a Pokemon was successfully listed.
- ``listing_fail_pokemon`` - The message when a Pokemon could not be listed.
- ``no_pokemon_in_slot`` - The message when a player tries to create a Pokemon listing with an empty slot.
- ``no_item_in_hand`` - The message when a player tries to create an item listing with an empty hand.
- ``item_is_banned`` - Message sent to the player when the item they try to list is banned.
- ``not_enough_items`` - Message sent to the player when they try to list more of an item than they have.
- ``listing_success_item`` - The message when an Item was successfully listed.
- ``listing_fail_item`` - The message when an Item could not be listed.
- ``no_item_id_found`` - The message when an item could not be identified (This shouldn't happen)
- ``item_amount_is_zero`` - Message when a player tries to list an item with an amount of 0.
- ``reload_message`` - Message sent if the reload command was successful.
- ``insufficient_funds`` - Message sent to the player when they try to buy a listing that they can't afford.
- ``listing_bought_pokemon`` - Message sent to the seller when their Pokemon has been bought.
- ``listing_bought_item`` - Message sent to the seller when their Item has been bought.

# Placeholders
Please note that not all placeholders are valid for each message. For example, you can't use a pokemon placeholder in an item listing message.

- ``{pokemon}`` - The Pokemon of the listing.
- ``{item}`` - The Item of the listing.
- ``{seller}`` - The seller of the listing.
- ``{buyer}`` - The buyer of the listing.
- ``{max_listings}`` - The amount of listings a player can have.
- ``{min_price}`` - The minimum price of the listing.
- ``max_price}`` - The maximum price of the listing.
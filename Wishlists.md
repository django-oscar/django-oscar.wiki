## Structure

* A wishlist has a name, an owner and can be public or private

## Stories

A user can:
* add a product to one of their wishlists
* create a new named wishlist
* change the name and sharing settings of a wishlist
* remove a product from an existing wishlist
* move a product from their wishlist to their basket
* move a product to another wishlist
* search public wishlists by customer name or email address
* view another user's public wishlist
* can specify a default delivery address for each of their own wishlists
* buy an item off another user's wishlist, sending it to either the default address (for the list) or a new address
  * Does that mean I can buy an item for someone else and send it to the default address specified in the list? 
* choose the priority of each item in their wishlists

Notes:
* Landmark already has wishlists so we should try and cherry-pick the good bits
* We should use Amazon as a guide for how to do this well.

## Questions

* should public/visible lists be searchable? Amazon makes a difference between 
  1. private
  2. shared by link but not in search
  3. public (shows up in searches)
* Should we replicate that behaviour or is a simple private/public separation enough?

Each client will need to be authenticated as a stock partner:

Supported methods and resources:

**Set a new stock record for an item:**

`PUT /product/9780552149525/stock/AA123330/` 

Here `9780552149525` is the UPC for the item, while `AA123330` is the partner reference for this product.  Often, these values will be the same.

Request body:

`{ 'price_excl_tax': 12.99, 'num_in_stock': 45}`

`{'currency_code': 'GBP', 'price_excl_tax': 12.99, 'num_in_stock': 45}` - Currency is optional (will use site default if not specified)

**Update stock-level/price for an item:**

`POST /product/9780552149525/stock/AA123330/` 

Request body:

`{'num_in_stock': 45}`

`{'price_excl_tax': '10.99'}`

**Remove a stock record for an item:**

`DELETE /product/9780552149525/stock/AA123330/` 
While modeling purchased goods with an established SKU is fairly straight forward in Envizi-SCI, its less obvious how to properly model purchases that do not have a proper SKU (which is especially common with purchased services).

For example, consider if there are line items of purchases such as:
*  Electrical wiring - 12 hours @ $100/hr ($1200)
*  Electrical box installation - 4 hours @ $150/hr ($600)
*  Misc electrical parts ($600)
*  Electric boxes, 2x @ $250 ($500)
Total: $2900

These may be all categorized similarly, but as there is no defined SKU for each of these line items (with a defined product value, etc) it may not be clear how to model this.

The recommended approach is to register a "Product" to represent the similarly categorized spend (e.g "Misc electronics spend") where the value is 1 USD (`product.value` of `1` and `product.valueCurrency` of `USD`) and `product.category` is set appropriately to a Catalog object that is mapped to the appropriate EORA factor code.  Then, this easily translates to OrderLines of:
Misc electronics spend - quantity 1200
Misc electronics spend - quantity 600
Misc electronics spend - quantity 600
Misc electronics spend - quantity 500

The above pattern is a simple way to represent services data such that it:
 - Allows for accurate spend-based emissions estimates
 - Allows for accurate spend totals
 - Allows for logical representation in charts including time data
 - Is simple to integrate for data import
While modeling purchased goods is fairly straight forward in Envizi-SCI, its less obvious how to properly model purchased services where there may not be a formal part number and cataloged product value, but may simply come from a line on an invoice.  The following pattern is a simple way to represent services data such that it:
 - Allows for accurate spend-based emissions estimates
 - Allows for accurate spend totals
 - Allows for logical representation in charts including time data

Consider if there are two services descriptions such as:
  Electrical wiring - 12 hours @ $100/hr ($1200)
  Electrical box installation - 4 hours @ $150/hr ($600)

These may be categorized in the same manner, and in the same manner as future electrical service work, but there is not a single product - each might have a slightly different description or cost.  This work is unlikely to have any reported emissions, but spend based factors can be used against it.

The recommended approach is to register a "Product" of "Electrical services USD" where the value is 1USD that is categorized against the appropriate EORA factor code.  Then, this easily translates to two orders of:
Electrical services USD - quantity 1200
Electrical services USD - quantity 600
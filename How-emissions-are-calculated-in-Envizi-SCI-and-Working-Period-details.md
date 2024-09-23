### Association of a per-unit factor to associate with an OrderLine
When an OrderLine is ingested in Envizi-SCI, a rule will find the appropriate per-unit emissions factor (stored as a ComplianceRecord object) to apply to that order.  The logic to find that per-unit factor is as follows:
 1) If a Supplier-specific PCF is available for the product in the OrderLine, use that as the per-unit factor.
 2) Else, if we have already calculated a per-unit factor for that same product from the same source country within the same calendar month (based on plannedShipDate), use that
   - Note: Month is the default working period - can be configured
 3) Else, create a per-unit factor for the product/source location and use that
 4) Else, if no factor is able to be matched, this OrderLine becomes "Unaccounted for spend"

### Working period benefits
The working period essentially enables as a cache of per-unit emissions values.  This has several benefits including:
 - Its significantly less records/data created (cost)
 - It reduces ingestion time for computation processing (processing the unaccounted for emissions by going through the above process)
 - It allows for historical data to be more easily updated to use new factor sets (utility not yet available, but we could update historical data by simply modifying the smaller number of ComplianceRecords)

### Working period drawbacks
This does have a few drawbacks such as:
 - Updates to the product (value, categorization, factor mapping) or factor values will not be reflected until the next calendar month
   - Since factor-based emissions itself have inherent variance, this may be acceptable
 - Incorrect prices in data upload due to data error can create cache values that are very bad and result in emissions values with significant errors.
   - To resolve this, you must:
     - Correct the bad data (for example, update product.value)
     - Delete the OrderLine data that was ingested against the bad data (using job manager)
     - Delete the cached values (ComplianceRecord objects) that referenced the bad data
       - While other steps are logical, this step is non-obvious and can be missed
     - Re-upload the OrderLine data (and let the cache be recreated)

Note: Product is evaluating a change that would resolve the two drawbacks: 
  - Product changes impacting emissions (value, categorization, factor mapping) would bypass the cache and not need to wait for the next calendar month to impact emissions
  - When cleaning up incorrect data, the cache would automatically be bypassed without need to delete the cached values
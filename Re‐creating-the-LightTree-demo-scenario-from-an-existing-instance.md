These instructions will show you how to refresh a tenant with the sample LightTree to re-create a standard demo environment.  The supplied CSV files may be modified to create a custom user experience.

## Pre-requisites
- Your tenant includes data upload for Factor, FactorGroup, and Factor provider organization (these are loaded by default)
- [Download LightTree sample files](https://github.com/IBM/envizi-supply-chain/raw/refs/heads/main/Envizi-SCI-LightTree-data.zip)

## Steps

### 1. Delete data via Job Manager
- Catalog
- Product
- Organization
  - Note: If you have prior LightTree data and have engaged organizations via the supplier portal, skip this step.
- Location
- Contact
- Order
- OrderLine
- ComplianceRecord
- SupplierComplianceRequirement

### 2. Load master data
Purpose | File | Data map
-- | -- | --
Master -   Product | LightTree-master-Product.csv | masterDataProduct
Master - Supplier | LightTree-master-Supplier.csv | masterDataProductMapping
Master - Purchasing organization | LightTree-master-Purchasing   organization.csv | masterDataPurchasingOrganization
Master - Purchasing location | LightTree-master-Purchasing   location.csv | masterDataPurchasingLocation

### 3. Load mapping and factor files
Purpose | File | Data map
-- | -- | --
Custom   factor - Category | LightTree-custom-factor-Category.csv | customFactorCategory
Master - Product mapping | LightTree-master-Product   mapping.csv | masterDataSupplier

### 4. Load supplier requests and responses
Purpose | File | Data map
-- | -- | --
Request   - PCF | LightTree-request-PCF.csv | supplierRequestPcf
Request - Survey | LightTree-request-Survey.csv | supplierRequestSurvey
Supplier - Emissions targets | LightTree-supplier-Emissions   targets.csv | supplierDataEmissionsTargets
Supplier - Corporate emissions | LightTree-supplier-Corporate   emissions.csv | supplierDataCorporateEmissions
Supplier - ESG survey | LightTree-supplier-ESG   survey.csv | supplierDataEsgSurvey

### 5. Load 2023 order lines
Purpose | File | Data map
-- | -- | --
Transaction   - Order Line | LightTree-transaction-Order   line-2023.csv | transactionDataOrderLine

Note: There is currently a gap in our calculation rules for hybrid and supplier-specific methods where orders must be loaded before order lines.  Do this by selecting the map and first loading order lines only, checking Job Manager to ensure they are complete, then load OrderLine only.

![image](https://github.com/user-attachments/assets/8aa06167-ee35-419b-ab8f-e489704bed81)

### 6. Wait for all emissions to be calculated
 - Depending on system load the time for this can vary.  With the standard demo data set, you should see 2% "Unaccounted for emissions" on the Emissions dashboard, this indicates that all emissions calculations and compliance records have been created.

### 7. Load PCFs
Purpose | File | Data map
-- | -- | --
Supplier   - PCF | LightTree-supplier-PCF.csv | supplierDataPcf

### 8. Load 2024 order lines
Purpose | File | Data map
-- | -- | --
Transaction   - Order Line | LightTree-transaction-Order   line.csv | transactionDataOrderLine

Note:  Follow the order and orderLine split as mentioned above.
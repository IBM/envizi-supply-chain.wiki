These instructions will show you how to load an empty tenant with the sample LightTree to re-create a standard demo environment.  The supplied CSV files may be modified to create a custom user experience.

## Pre-requisites
- Tenant is provisioned with Emissions Management bundle
- Bundle includes data upload for Factor, FactorGroup, and Factor provider organization
  - This is done by default during provisioning
- [Download sample CSV files](https://github.com/IBM/envizi-supply-chain/raw/main/Envizi-SCI%20LightTree%20sample%20data.zip)

## Steps
### 1. Import CSV master data – type is as follows
- Catalog
- Product
- Location
- Organization
- Contact

### 2. Import CSV pcf files – type is ComplianceRecord
- Holloway - PCF Requests - Populated
- Litesource - PCF Requests - Populated
- McGrey - PCF Requests - Populated

### 3. Import CSV orders and orderlines - type is as follows
- Orderline
- Order

### 4. Mark 3 suppliers as material
- Supplier engagement, first tab
- Click “Mark as material” for each of these 3 suppliers
  - McGrey
  - Holloway
  - Litesource

### 5. Indicate that suppliers have been engaged
- Go to Work Queues → “Suppliers prioritized for PCF data collection”
  - For each supplier go to the resolution “Upload supplier PCF data”
  - Click the “I have sent the request” button at the bottom of the screen

### 6. Wait for all data to load
- Go to Emissions management tab
- Select date range 1/1/2023-12/31/2024 
- (ComplianceRecords are being created in the background via a rule)

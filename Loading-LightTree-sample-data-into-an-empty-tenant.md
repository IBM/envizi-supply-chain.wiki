Instructions for loading LightTree sample data to Envizi-SCI (no integration)

## Pre-requisites
- Tenant is provisioned with Emissions Management bundle
- Bundle includes data upload for Factor, FactorGroup, and Factor provider organization
  - This is done by default during provisioning

## Steps
1. Import CSV master data – type is as follows
  1.1 Catalog
  1.1 Product
  1.1 Location
  1.1 Organization
  1.1 Contact
2. Import CSV pcf files – type is ComplianceRecord
  1. Holloway - PCF Requests - Populated
  1. Litesource - PCF Requests - Populated
  1. McGrey - PCF Requests - Populated
3. Import CSV orders and orderlines - type is as follows
  1. Orderline
  2. Order
4. Mark 3 suppliers as material
 1. Supplier engagement, first tab
 2. Click “Mark as material” for each of these 3 suppliers
  1. McGrey
  2. Holloway
  3. Litesource
5. Indicate that suppliers have been engaged
 1. Go to Work Queues → “Suppliers prioritized for PCF data collection”
  1. For each supplier go to the resolution “Upload supplier PCF data”
  2. Click the “I have sent the request” button at the bottom of the screen
6. Wait for all data to load
 1. Go to Emissions management tab
 2. Select date range 1/1/2023-12/31/2024 
 3. (ComplianceRecords are being created in the background via a rule)

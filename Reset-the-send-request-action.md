In a customer demo or POC you may find your data set had gotten to the point that all products within material suppliers have been sent to the suppliers, and no additional products have the ability to be sent to suppliers for PCF requests.  This tutorial will show you how to reset a supplier.

In the example below, we can see that all products for Autonomic, Brewers, Flexilux, and Glickman have been marked as material.
![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/7582cc7a-5fe7-4cc5-9c3b-cde03ef2d76b)

Let's click into Glickman to see if the PCF requests have been sent:

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/b3ce722a-1d2f-443c-8b0f-d5e71dd7af5f)

We can see based on the Status = "Requested" that these products have been sent to the supplier either via CSV download or portal.  Let's reset these by deleting the SupplierComplianceRequrement records that were created when the products were marked as material.

### 1. Browse to Job Management and click on "New Job" and "Delete data"

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/ec012ae4-03dd-407d-a4b4-a299d1391a41)

### 2. Define the delete job and criteria
- Under "Criteria type" select "Create new"
- Primary data object = "SupplierComplianceRequirement"
- Under Criteria editor, set the first criteria to `supplier.name` `Equals` `Glickman Lighting`
- Under Criteria editor, set the second criteria to `complianceRecordType` `Equals` `PCF`

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/42d63470-b83e-49c8-b3a1-d6d487f1fc45)

### 3. Define the delete job result settings
- Click on "Result settings"
- Select supplierComplianceRequirement -> supplier -> name
- Select product -> partNumber
- Click OK

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/4c1d88fb-dfdb-4b30-96a5-844137b7a395)

### 4. Review and Verify
- Verify that the list of products matches what is expected (6)
- Click Verify
- On the next screen click Submit

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/14eadd44-f649-4f7f-aa6f-2964e3a6df6f)

### 5. Wait for records to be deleted
- Click the Job ID and view the status
- Once the status is Complete go to the next step

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/f3d1d955-6b86-4f6b-90e1-ac4edae86ca3)

### 6. Re-mark supplier as material
- Navigate to Supplier Engagement
- See that Glickman now has no prioritized products
![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/e4a83316-a016-479b-af2f-ca93a7b4eb8e)

- Click on Glickman Lighting
- Click "Mark as material"
![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/530e2f15-ef73-48b3-be42-3ba633a3d55a)

- Refresh the page, and all parts should have the "Send request" option available again:
![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/8d669ace-d074-40a4-998d-1945f237228b)




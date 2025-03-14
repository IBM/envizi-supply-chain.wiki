Envizi-SCI can be configured to capture and report on scope 3 category 1 and category 2 data in the same instance with simple data setup and configuration.  The GHG protocol calculation logic is essentially the same for both category 1 purchased goods and services (PG&S) and category 2 capital goods (CG) and Envizi SCI can be configured to calculate both in parallel.   

There are two main approaches to capturing category 1 and 2 separately depending on the requirements - either a purchasing organization-based or a product-based approach.  Both methods will allow users to filter between PG&S and CG data using the corresponding filters in the Emissions overview dashboards, and allows an administrator to customize the summary report for synchronization to ESG reporting.  Using either approach, there are two primary tasks to perform:

**Task 1 - Configure Envizi-SCI for emissions calculation and analysis**

1. Set up master data files to account for category 1 and category 2 (explained below)
2. Configure and upload data per standard implementation (see **existing docs link**)
3. Analyze data in the Emissions management section of the application using filters for category 1 and 2

**Task 2 - Configure Envizi-SCI for reporting synchronization**

1. Configure core Envizi ESG account styles to accept both category 1 and category 2 (see **existing docs link**)
2. Configure an additional Summary report tab for reporting additional categories (explained below)

***
## Set up master data files to account for category 1 and category 2

### Option 1 - Using purchasing organizations

When orders or transactions are flagged by the originating ERP systems as either PG&S or CG, it is best to use a purchasing organization based approach to clearly delineate category 1 and 2.  This is done by using either a Purchasing organization or a Purchasing organization L1 to designate orders as PG&S or CG.

Using a purchasing organization:  If the purchasing organization is not being used for any other purpose you can directly define purchasing organizations as, for example “Purchased goods and services” and “Capital goods” in the Purchasing organization template.  Then label each order line with the corresponding Organization ID.  For example:  

![image](https://github.com/user-attachments/assets/036b1966-1260-4dea-888b-7bfac542b319)

Note that the actual ID and name are not strict and can be defined as needed for the customer, for example in a preferred language.   Alternatively, if purchasing organization is being used, and if the distinct purchasing organizations can each be designated as either a PG&S or CG organization, then the Organization L1 category code can be used:

![image](https://github.com/user-attachments/assets/160c3b6e-c1c6-4e78-9e34-9106404bc123)

### Option 2 - Using product category

When the products and or services purchased can be specifically categorized as PG&S versus CG, a product category based classification would be preferred.  This can be done by defining a Product category L1 to be used to designate each product ID as PG&S or CG in the Product mapping template, then referencing this Product category for each product in the Product template.  For example:

Product template:

![image](https://github.com/user-attachments/assets/b1247bb9-edac-4a7e-9911-597be8ae959f)

Product mapping template:

![image](https://github.com/user-attachments/assets/1ebd978b-3d38-4310-bbfd-98e9bdca5698)

Note that the actual ID and name are not strict and can be defined as needed for the customer, for example in a preferred language. 

**Tip:**  These methods can also be used to calculate and capture additional scope 3 categories in customized implementations if inbound data can be modelled as transactions (order lines) using appropriate custom factor data.  For example, category 11, downstream use of sold products, can be uploaded into the system as monthly or other frequency energy consumption transactions (order lines) with a measurement unit representing energy (for example, kWh or MJ).  Custom average-data factors representing energy use matched to the product category could be uploaded and would then apply to all transactions.  Energy-based orders and physical purchase orders can both be resident in the system together as long as order line identifiers are unique.


***

## Configure additional Summary report tabs for reporting additional categories

[ee (Optional Category context variable configurations](https://github.com/IBM/envizi-supply-chain/wiki/Optional-Category-context-variable-configurations)

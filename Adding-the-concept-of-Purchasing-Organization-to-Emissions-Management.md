**_(1) As an Envizi-SCI user, I want to be able to see my emissions by Purchasing Organization in addition to the Suppler, Category, Location, and Source country views._**

**_(2) As an Envizi-SCI user, I want to be able to filter my Emissions Management dashboard by Purchasing Organization._**

Some companies may choose to model their purchased goods and services data with internal Purchasing Organization information to represent a one-or-more level hierarchy of internal subsidiaries or organizations.  This tutorial will show you how this can be accomplished, by extending the existing LightTree demo data set and making modifications to the Emissions Management dashboard.

## Part 1 - Data modeling

There are two primary ways to model the concept of a purchasing organization, depending on the customer needs:

### Option 1. Customer has a single list of purchasing organizations and wants to filter or categorize on this list only

For example, the customer has Org1, Org2, Org3, and Org4, and would want these 4 items in a filter or as bars on a chart.  In this case, the data would be set up with `Order.buyer` = `Org1`, etc.  These would be the steps needeed:

1. Create Organization objects for each purchasing organization, with `orgType = OPERATIONS`
2. For each `Order`, set `Order.buyer` to the OrganizationIdentifier.

### Option 2. Customer has many detailed level purchasing organizations (purchase codes), and wants to filter or categorize on a hierarchy of those organizations.

In this more advanced case, we will add the concept of a `Catalog` object and use the following fields on Organization to represent an organization hierarchy:

- `Organization.category1`
- `Organization.category2`
- `Organization.category3`
- `Organization.category4`

These steps would be needed for data preparation:

1. Create `Catalog` objects representing all of the values in the hierarchy, with `catalogType` = `OPERATIONS` and `levelType` = `CATEGORY1` or `CATEGORY2`, etc.
2. Create Organization objects for each purchasing organization, with `orgType = OPERATIONS`
3. For each Organization, set the 'category1.code', 'category2.code', etc and the types to the values in the Catalog object.
4. For each `Order`, set `Order.buyer` to the OrganizationIdentifier.

## Part 2 - Prepare and load data

For the purposes of this tutorial, we will modify the screens for the simpler Option 1 above, but we provide a sample set of data here which does show an example data set for both options:

- [LightTree-orders-with-purchasing-organizations.csv](https://github.com/IBM/envizi-supply-chain/blob/main/tutorials/Adding%20purchasing%20organization%20to%20Emissions%20Management/LightTree-orders-with-purchasing-organizations.csv)
- [LightTree-organization-catalog.csv](https://github.com/IBM/envizi-supply-chain/blob/main/tutorials/Adding%20purchasing%20organization%20to%20Emissions%20Management/LightTree-organization-catalog.csv)
- [LightTree-purchasing-organizations.csv](https://github.com/IBM/envizi-supply-chain/blob/main/tutorials/Adding%20purchasing%20organization%20to%20Emissions%20Management/LightTree-purchasing-organizations.csv)

Here are some screen shot samples depicting how the data was prepared.  

Example of a 2-level organization hierarchy:

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/cb293fb5-504b-4eaa-be4b-f7384c143b2d)

Ten purchasing organizations referencing the category hierarchy:

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/0396adba-dd5e-4012-9a25-5f693c29fbfd)

Orders referencing the 10 buying organizations:

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/6340b0e1-83ac-4901-b648-156550727a4e)

## Part 3 - Add `Purchasing organization` to the content switcher



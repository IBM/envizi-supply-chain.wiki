**_(1) As an Envizi-SCI user, I want to be able to see my emissions by Purchasing Organization in addition to the Suppler, Category, Location, and Source country views._**

**_(2) As an Envizi-SCI user, I want to be able to filter my Emissions Management dashboard by Purchasing Organization._**
(see [Adding new filters to Emissions Management](https://github.com/IBM/envizi-supply-chain/wiki/Adding-new-filters-to-Emissions-Management))

Some companies may choose to model their purchased goods and services data with internal Purchasing Organization information to represent a one-or-more level hierarchy of internal subsidiaries or organizations.  This tutorial will show you how this can be accomplished, by extending the existing LightTree demo data set and making modifications to the Emissions Management dashboard.

# Part 1 - Data modeling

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

# Part 2 - Prepare and load data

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

# Part 3 - Add Purchasing organization to the content switcher

## 1. Copy and modify three cards from Supplier to Organization

1. Go to `Page builder`
2. Find and click on the `Emissions` page

### Modify the donut chart

1. Click on the 3 dots and select "Create a copy"
2. Change the Card name to "Top emissions contributors (organization) donut"
  - All query changes are done from the 2nd tab
3. Modify `Query 1`
  - `order.vendor.orgType` -> `order.buyer.orgType`
  - `VALUE: "SUPPLIER"` -> `VALUE: "OPERATIONS"`
4. Modify `Query 2`
  - `order.vendor.orgType` -> `order.buyer.orgType`
  - `VALUE: "SUPPLIER"` -> `VALUE: "OPERATIONS"`
  - `order.vendor.organizationIdentifier` -> `order.buyer.organizationIdentifier`
  - `order.vendor.id` -> `order.buyer.id`
5. Modify `Query 3`
  - `order.vendor.orgType` -> `order.buyer.orgType`
  - `VALUE: "SUPPLIER"` -> `VALUE: "OPERATIONS"`
  - `order.vendor.organizationIdentifier` -> `order.buyer.organizationIdentifier`
  - `order.vendor.id` -> `order.buyer.id`
6. Verify the chart looks good
7. Save and click "X" to close

### Modify the bar chart

1. Click on the 3 dots and select "Create a copy"
2. Change the Card name to "Top emissions contributors (organization) chart"
  - All query changes are done from the 2nd tab
3. Modify `Query 1`
  - `order.vendor.orgType` -> `order.buyer.orgType`
  - `VALUE: "SUPPLIER"` -> `VALUE: "OPERATIONS"`
  - `order.vendor.organizationIdentifier` -> `order.buyer.organizationIdentifier`
  - `order.vendor.id` -> `order.buyer.id`
4. Modify `Query 3`
  - `order.vendor.orgType` -> `order.buyer.orgType`
  - `VALUE: "SUPPLIER"` -> `VALUE: "OPERATIONS"`
  - `order.vendor.organizationIdentifier` -> `order.buyer.organizationIdentifier`
  - `order.vendor.id` -> `order.buyer.id`
5. Verify the chart looks good
6. Save and click "X" to close

### Modify the list view

1. Click on the 3 dots and select "Create a copy"
2. Change the Card name to "Top emissions contributors (organization) table"
  - All query changes are done from the 2nd tab
3. Modify `Query 2`
  - `order.vendor.orgType` -> `order.buyer.orgType`
  - `VALUE: "SUPPLIER"` -> `VALUE: "OPERATIONS"`
  - `order.vendor.id` -> `order.buyer.id`
4. Modify `Get details`
  - `order.vendor.id` -> `order.buyer.id` (all instances)
  - `order.vendor.orgType` -> `order.buyer.orgType`
  - `VALUE: "SUPPLIER"` -> `VALUE: "OPERATIONS"`
  - `order.vendor.organizationIdentifier` -> `order.buyer.organizationIdentifier`
  - `order.vendor.name` -> `order.buyer.name`
  - `order.vendor.location.country` -> `order.buyer.location.country`
5. Change the first 2 column titles to "Purch org ID" and "Purch org name"
6. Verify the chart looks good
7. Save and click "X" to close

## 2. Create a copy of the Emissions sub-section and add the 3 new cards

1. Go to `Page builder`
2. Find and click on the `Emissions supplier view` page
3. Click "Copy"
4. Change the name to `Emissions organization view`
5. Take note that the ID of this page is `emissionsOrganizationView`
6. Click `Create`
7. Delete the 3 cards on the page by clicking the 3-dots and selecting "Delete"
8. Add your 3 new cards from "My Cards"
9. Move and resize as desired
10. Save and click "X" to close

## 3. Create a copy of the Emissions dashboard and save as an override

1. Go to `Page builder`
2. Find and click on the `Emissions` page
3. Click "Copy"
4. Set the Name = `Emissions`
5. Set the ID = `MATERIAL_EMISSIONS_DASHBOARD` (this causes the override of the default)
6. Click `Create`

## 4. Add a new content tab for "Purchasing organization"

There is no builder method for adding a content switcher, so we will do it in the source view.

1. Click on `</>` near the top of the page to open the source view
2. Add these properties to the parameters JSON object

```
{
    "name": "elements[0].items[4].label",
    "metaInformation": "layoutOption",
    "values": [
        "Purchasing organization"
    ]
}, {
    "name": "elements[0].items[4].id",
    "metaInformation": "layoutOption",
    "values": [
        "emissionsOrganizationView"
    ]
}
```
3. Save and click "X" to close

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/5329de8a-a49a-4ab7-af33-e17f9dcfda88)

# Part 4 - Add and respond to new filter categories

##  Adding new filter categories
1. Override filter on dashboard by creating a new card of type filter and giving it the id of “MATERIAL_EMISSIONS_FILTER_V2”. Then, click on the <> in the top right corner and add the following devConfigurations then hit Save .

2. Open up the query and go to Code editor, add your queries for getting the values for the new categories. For CorporateLevelOne and CorporateLevelTwo, you can use the following:

<details>

```
  CorporateLevelOne: businessObjects(
    simpleFilter: {type: Catalog, tenantId: $tenantId, fieldNameForDistinctValues: "name"}
    advancedFilter: {AND: [{EQUALS: [{SELECT: "levelType"}, {VALUE: "CATEGORY1"}]}, {EQUALS: [{SELECT: "catalogType"}, {VALUE: "OPERATIONS"}]}]}
    cursorParams: {first: 50, sort: {fieldPath: "name", order: ASC}}
  ) {
    totalCount
  }
  CorporateLevelTwo: businessObjects(
    simpleFilter: {type: Catalog, tenantId: $tenantId, fieldNameForDistinctValues: "name"}
    advancedFilter: {AND: [{EQUALS: [{SELECT: "levelType"}, {VALUE: "CATEGORY2"}]}, {EQUALS: [{SELECT: "catalogType"}, {VALUE: "OPERATIONS"}]}]}
    cursorParams: {first: 50, sort: {fieldPath: "name", order: ASC}}
  ) {
    totalCount
    edges {
      object {
        ... on Catalog {
          id: name
          name: name
        }
      }
    }
  }

```

</details>

3. Then go to the “Transform” tab next to code editor,  add the following to the transformation: 

```
		{
			"totalCount": "{{this.data.CorporateLevelOne.totalCount}}",
			"results": {
				"{{#each this.data.CorporateLevelOne.edges}}": {
					"id": "{{this.object.id}}",
					"name": "{{this.object.name}}"
				}
			}
		},
		{
			"totalCount": "{{this.data.CorporateLevelTwo.totalCount}}",
			"results": {
				"{{#each this.data.CorporateLevelTwo.edges}}": {
					"id": "{{this.object.id}}",
					"name": "{{this.object.name}}"
				}
			}
		}

```

Within the `data` array. 

5. Hit Done then “Save”. 

6. You should now see the new categories show up in builder preview. Because this card has been overwritten, your saved version should now show up on the dashboard. 

## Have other cards respond to new filter category selections

1. Override the card you want to respond to the new filter category (same process as overwriting filter card above - create new card of same type with the same id). For a list of cards and their respective ids, see the mappings below. 
2. Then, edit the card’s query under Code editor.
3. Make sure the card is being passed the filter as a query variable by adding something like
 ` $corporateLevelOneFilter: BooleanExp = {CONSTANT_VALUE: true}, `
  `$corporateLevelTwoFilter: BooleanExp = {CONSTANT_VALUE: true},`
To the query variables (like how tenantId is passed next to the query name).
4. Also update the query variables value in the bottom - make sure the names match. For example,

<details>


```

  "corporateLevelOneFilter": {
    "EQUALS_ANY": [
      {
        "SELECT": "order.buyer.category1.name",
        "type": "STRING"
      },
      {
        "VALUES": "{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelOne.ids }}",
        "type": "STRING"
      }
    ]
  },
  "corporateLevelTwoFilter": {
    "EQUALS_ANY": [
      {
        "SELECT": "order.buyer.category2.name",
        "type": "STRING"
      },
      {
        "VALUES": "{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelTwo.ids }}",
        "type": "STRING"
      }
    ]
  },

```

</details>

Note that the VALUES structure is `<template id of the page>.appliedFitlers.<filter id>.ids`

5. Use the filter expression in your query. Just like any other filter, you want to reference it to make sure the data is filtered correctly. For example, 
`$corporateLevelOneFilter, $corporateLevelTwoFilter,`

should be included in your advancedFilter at the same level as other filters. 

Here is a full example of overrides for corporateLevelOne and corporateLevelTwo for cards of several different types. 



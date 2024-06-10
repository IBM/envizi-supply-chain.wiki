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

For reference, here is an overwritten filter card for this page that has the 2 categories for CorporateLevelOne and CorporateLevelTwo:

<details>

```

{
  "id": "MATERIAL_EMISSIONS_FILTER_V2",
  "identifier": "MATERIAL_EMISSIONS_FILTER_V2",
  "defaultLanguage": "en",
  "description": {
    "name": "Material Emissions Filter",
    "language": "en",
    "description": "The filter on Material Emissions Dashboard"
  },
  "tags": [
    "filter"
  ],
  "userConfigurations": [
    {
      "name": "chartType",
      "values": [
        "filter"
      ]
    }
  ],
  "adminConfigurations": [],
  "subscriptionData": [],
  "devConfigurations": [
    {
      "name": "widgetInitialized",
      "values": [
        "refreshData"
      ],
      "metaInformation": "eventSubscription"
    },
    {
      "name": "draggable",
      "values": [
        "false"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.title",
      "values": [
        "COMMON.EMPTY_TITLE"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.body",
      "values": [
        "COMMON.EMPTY_BODY"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.label",
      "values": [
        "COMMON.EMPTY_LINK_LABEL"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.href.type",
      "values": [
        "EXTERNAL_LINK"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.href.path",
      "values": [
        "https://www.ibm.com/docs/en/scis?topic=troubleshooting-no-data-display"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.type",
      "values": [
        "text_header"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.title",
      "values": [
        "COMMON.FILTERS.FILTER_TITLE"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "searchEnabled",
      "values": [
        true
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "filter.selections",
      "values": [
        "{{MATERIAL_EMISSIONS_DASHBOARD.appliedFilters}}"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.searchText",
      "values": [
        "refreshData"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.appliedFilters",
      "values": [
        "refreshOptions",
        "refreshSavedState"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "filterChanged",
      "values": [
        "$shared.MATERIAL_EMISSIONS_DASHBOARD"
      ],
      "metaInformation": "stateScope"
    },
    {
      "name": "filterSearched",
      "values": [
        "$shared.MATERIAL_EMISSIONS_DASHBOARD"
      ],
      "metaInformation": "stateScope"
    },
    {
      "name": "resources[0].request.path",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.method",
      "values": [
        "POST"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.headers.Authorization",
      "values": [
        "Bearer {{ $session.infohubToken }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.operationName",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.query",
      "values": [
        "query MaterialEmissionsFilterV2($tenantId: String!, $typeAheadFilter: BooleanExp = {CONSTANT_VALUE: true}) { Location: searchStrings( simpleFilter: {type: Location, tenantId: $tenantId} advancedFilter: {AND: [{EQUALS: [{SELECT: \"matchedFields\", type: STRING}, {VALUE: \"locationIdentifier\", type: STRING}]}, $typeAheadFilter]} cursorParams: {first: 50, sort: {fieldPath: \"matchingString\", order: ASC}} ) { totalCount edges { cursor object { id: matchingString name: matchingString } } } Country: searchStrings( simpleFilter: {type: Location, tenantId: $tenantId} advancedFilter: {AND: [{EQUALS: [{SELECT: \"matchedFields\", type: STRING}, {VALUE: \"country\", type: STRING}]}, $typeAheadFilter]} cursorParams: {first: 50, sort: {fieldPath: \"matchingString\", order: ASC}} ) { totalCount edges { cursor object { id: matchingString name: matchingString } } } Category: searchStrings( simpleFilter: {type: Catalog, tenantId: $tenantId} advancedFilter: {AND: [{EQUALS: [{SELECT: \"matchedFields\", type: STRING}, {VALUE: \"name\", type: STRING}]}, $typeAheadFilter]} cursorParams: {first: 50, sort: {fieldPath: \"matchingString\", order: ASC}} ) { totalCount edges { cursor object { id: matchingString name: matchingString } } } SupplierIdentifier: searchStrings( simpleFilter: {type: Organization, tenantId: $tenantId} advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: \"matchedFields\", type: STRING}, {VALUE: \"organizationIdentifier\", type: STRING}]}]} cursorParams: {first: 50, sort: {fieldPath: \"matchingString\", order: ASC}} ) { totalCount edges { cursor object { id: matchingString name: matchingString } } } CorporateLevelOne: businessObjects( simpleFilter: {type: Catalog, tenantId: $tenantId, fieldNameForDistinctValues: \"name\"} advancedFilter: {AND: [{EQUALS: [{SELECT: \"levelType\"}, {VALUE: \"CATEGORY1\"}]}, {EQUALS: [{SELECT: \"catalogType\"}, {VALUE: \"OPERATIONS\"}]}]} cursorParams: {first: 50, sort: {fieldPath: \"name\", order: ASC}} ) { totalCount edges { object { ... on Catalog { id:name name:name } } } } CorporateLevelTwo: businessObjects( simpleFilter: {type: Catalog, tenantId: $tenantId, fieldNameForDistinctValues: \"name\"} advancedFilter: {AND: [{EQUALS: [{SELECT: \"levelType\"}, {VALUE: \"CATEGORY2\"}]}, {EQUALS: [{SELECT: \"catalogType\"}, {VALUE: \"OPERATIONS\"}]}]} cursorParams: {first: 50, sort: {fieldPath: \"name\", order: ASC}} ) { totalCount edges { object { ... on Catalog { id:name name:name } } } } }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.tenantId",
      "values": [
        "{{ tenantId }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.typeAheadFilter",
      "values": [
        "{\"CONTAINS\":[{\"SELECT\":\"matchingString\",\"type\":\"STRING\"},{\"VALUE\":\"{{MATERIAL_EMISSIONS_DASHBOARD.searchText}}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].serviceName",
      "values": [
        "infohub"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].label",
      "values": [
        "Query 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].groupName",
      "values": [
        "Group 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].triggers",
      "values": [
        "[]"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].template",
      "values": [
        "{\"errors\":\"{{#? this.errors}}\",\"data\":[{\"totalCount\":\"{{this.data.Category.totalCount}}\",\"results\":{\"{{#each this.data.Category.edges}}\":{\"id\":\"{{this.object.id}}\",\"name\":\"{{this.object.name}}\"}}},{\"totalCount\":\"{{this.data.Location.totalCount}}\",\"results\":{\"{{#each this.data.Location.edges}}\":{\"id\":\"{{this.object.id}}\",\"name\":\"{{this.object.name}}\"}}},{\"totalCount\":\"{{this.data.Country.totalCount}}\",\"results\":{\"{{#each this.data.Country.edges}}\":{\"id\":\"{{this.object.id}}\",\"name\":\"{{this.object.name}}\"}}},{\"totalCount\":\"{{this.data.SupplierIdentifier.totalCount}}\",\"results\":{\"{{#each this.data.SupplierIdentifier.edges}}\":{\"id\":\"{{this.object.id}}\",\"name\":\"{{this.object.name}}\"}}},{\"totalCount\":\"{{this.data.CorporateLevelOne.totalCount}}\",\"results\":{\"{{#each this.data.CorporateLevelOne.edges}}\":{\"id\":\"{{this.object.id}}\",\"name\":\"{{this.object.name}}\"}}},{\"totalCount\":\"{{this.data.CorporateLevelTwo.totalCount}}\",\"results\":{\"{{#each this.data.CorporateLevelTwo.edges}}\":{\"id\":\"{{this.object.id}}\",\"name\":\"{{this.object.name}}\"}}}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "filter.fields[0].id",
      "values": [
        "category"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[0].label",
      "values": [
        "COMMON.CATEGORY"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[0].multiSelect",
      "values": [
        "true"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[1].id",
      "values": [
        "location"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[1].label",
      "values": [
        "COMMON.LOCATION"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[1].multiSelect",
      "values": [
        "true"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[2].id",
      "values": [
        "country"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[2].label",
      "values": [
        "COMMON.COUNTRY"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[2].multiSelect",
      "values": [
        "true"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[3].id",
      "values": [
        "supplier"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[3].label",
      "values": [
        "COMMON.SUPPLIER"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[3].multiSelect",
      "values": [
        "true"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[4].id",
      "values": [
        "corporateLevelOne"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[4].label",
      "values": [
        "Corporate level 1"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[4].multiSelect",
      "values": [
        "true"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[5].id",
      "values": [
        "corporateLevelTwo"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[5].label",
      "values": [
        "Corporate level 2"
      ],
      "metaInformation": "filterOption"
    },
    {
      "name": "filter.fields[5].multiSelect",
      "values": [
        "true"
      ],
      "metaInformation": "filterOption"
    }
  ]
}

```

</details>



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


KPi card:

Override of Total emissions kpi card that can respond to corporateLevelOne and corporateLevelTwo filters:

<details>

```

{
  "id": "TOTAL_EMISSIONS_KPI",
  "identifier": "TOTAL_EMISSIONS_KPI",
  "defaultLanguage": "en",
  "description": {
    "name": "TOTAL_EMISSIONS_KPI override",
    "language": "en"
  },
  "tags": [
    "summary"
  ],
  "userConfigurations": [
    {
      "name": "chartType",
      "values": [
        "summary"
      ]
    }
  ],
  "adminConfigurations": [],
  "subscriptionData": [],
  "devConfigurations": [
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.appliedFilters",
      "values": [
        "refreshData"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.dateFilter.dates",
      "values": [
        "refreshData"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "widgetInitialized",
      "values": [
        "refreshData"
      ],
      "metaInformation": "eventSubscription"
    },
    {
      "name": "draggable",
      "values": [
        "false"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.title",
      "values": [
        "COMMON.EMPTY_TITLE"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.body",
      "values": [
        "COMMON.EMPTY_BODY"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.label",
      "values": [
        "COMMON.EMPTY_LINK_LABEL"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.href.type",
      "values": [
        "EXTERNAL_LINK"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.href.path",
      "values": [
        "https://www.ibm.com/docs/en/scis?topic=troubleshooting-no-data-display"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "colSpan",
      "values": [
        "2"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "rowSpan",
      "values": [
        "9"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "resizeToContent",
      "values": [
        false
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "showFooter",
      "values": [
        false
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.title",
      "values": [
        "COMMON.TOTAL_EMISSIONS"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.type",
      "values": [
        "text_header"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "resources[0].request.path",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.method",
      "values": [
        "POST"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.headers.Authorization",
      "values": [
        "Bearer {{ $session.infohubToken }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.operationName",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.query",
      "values": [
        "query TotalEmissions($tenantId: String, $startDate: String, $endDate: String, $corporateLevelOneFilter: BooleanExp = {CONSTANT_VALUE: true}, $corporateLevelTwoFilter: BooleanExp = {CONSTANT_VALUE: true},$categoryFilter: BooleanExp = {CONSTANT_VALUE: true}, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}, $countryFilter: BooleanExp = {CONSTANT_VALUE: true}, $supplierFilter: BooleanExp = {CONSTANT_VALUE: true}) { emissions: businessObjects( hint: {viewId: \"graph\"} cursorParams: {} simpleFilter: {type: OrderLine, tenantId: $tenantId} advancedFilter: {AND: [{EQUALS: [{SELECT: \"order.vendor.orgType\", type: STRING}, {VALUE: \"SUPPLIER\", type: STRING}]}, {LESS_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $endDate}]}, {GREATER_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $startDate}]}, $corporateLevelOneFilter, $corporateLevelTwoFilter, $categoryFilter, $locationFilter, $countryFilter, $supplierFilter]} aggregationParams: {paginationParams: {first: 50, sort: [{fieldPath: \"TotalEmissions\", order: DESC}]}, reduce: {expression: {calculation: {MULTIPLY: [{SELECT: \"pcfComplianceRecord.score\"}, {SELECT: \"quantity\"}]}, type: STRING, operator: SUM}, output: {resultAlias: \"TotalEmissions\", type: STRING}}} ) { aggregationResultsTotalCount aggregationResults { dimensionValues { name value } values { name numValue } } edges { object { id } } } }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.tenantId",
      "values": [
        "{{tenantId}}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.startDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[0]?.toISOString() ?? new Date(new Date().getFullYear(), 0, 1).toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.endDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[1]?.toISOString() ?? new Date().toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.corporateLevelOneFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category1.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelOne.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.corporateLevelTwoFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category2.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelTwo.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.categoryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"product.category.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.category.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.locationFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipToLocation.locationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.location.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.countryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipFromInstructionLocation.country\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.country.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.supplierFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.vendor.organizationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.supplier.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].serviceName",
      "values": [
        "infohub"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].label",
      "values": [
        "Query 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].groupName",
      "values": [
        "Group 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].triggers",
      "values": [
        "[]"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].template",
      "values": [
        "{\"errors\":\"{{ #? this.errors }}\",\"results\":[{\"YTDEmissions\":\"{{this.data.emissions.aggregationResults[0].values[0].numValue}}\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].templateType",
      "values": [
        "selectTransform"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "items[0].count.label",
      "values": [
        "{{ YTDEmissions }}"
      ],
      "metaInformation": "gridOption"
    },
    {
      "name": "items[0].heading.label",
      "values": [
        ""
      ],
      "metaInformation": "gridOption"
    },
    {
      "name": "items[0].count.customTemplate",
      "values": [
        "numberTpl"
      ],
      "metaInformation": "gridOption"
    },
    {
      "name": "items[0].units.label",
      "values": [
        "COMMON.UNIT_EMISSIONS"
      ],
      "metaInformation": "gridOption"
    },
    {
      "name": "items[0].units.direction",
      "values": [
        "horizontal"
      ],
      "metaInformation": "gridOption"
    },
    {
      "name": "items[0].heading.tooltipEnabled",
      "values": [
        false
      ],
      "metaInformation": "gridOption"
    }
  ]
}

```

</details>

Override of table card:

Top emissions contributors details (under Supplier):

<details>

```

{
  "id": "TOP_EMISSIONS_CONTRIBUTORS_SUPPLIERS_TABLE",
  "identifier": "TOP_EMISSIONS_CONTRIBUTORS_SUPPLIERS_TABLE",
  "defaultLanguage": "en",
  "description": {
    "name": "TOP_EMISSIONS_CONTRIBUTORS_SUPPLIERS_TABLE override",
    "language": "en"
  },
  "tags": [
    "data_table"
  ],
  "userConfigurations": [
    {
      "name": "chartType",
      "values": [
        "data_table"
      ]
    }
  ],
  "adminConfigurations": [],
  "subscriptionData": [],
  "devConfigurations": [
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.appliedFilters",
      "values": [
        "refreshData"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.dateFilter.dates",
      "values": [
        "refreshData"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "widgetInitialized",
      "values": [
        "refreshData"
      ],
      "metaInformation": "eventSubscription"
    },
    {
      "name": "draggable",
      "values": [
        "false"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.title",
      "values": [
        "COMMON.EMPTY_TITLE"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.body",
      "values": [
        "COMMON.EMPTY_BODY"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.label",
      "values": [
        "COMMON.EMPTY_LINK_LABEL"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.href.type",
      "values": [
        "EXTERNAL_LINK"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.href.path",
      "values": [
        "https://www.ibm.com/docs/en/scis?topic=troubleshooting-no-data-display"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "colSpan",
      "values": [
        "4"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "rowSpan",
      "values": [
        "22"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "resizeToContent",
      "values": [
        false
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "pagination.enable",
      "values": [
        false
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "showFooter",
      "values": [
        false
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "horizontalScroll.enable",
      "values": [
        true
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.title",
      "values": [
        "COMMON.TOP_EMISSIONS_CONTRIBUTORS_DETAILS"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.type",
      "values": [
        "text_header"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "resources[0].request.path",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.method",
      "values": [
        "POST"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.headers.Authorization",
      "values": [
        "Bearer {{ $session.infohubToken }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.operationName",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.query",
      "values": [
        "query SupplierTable($tenantId: String, $corporateLevelOneFilter: BooleanExp = {CONSTANT_VALUE: true}, $corporateLevelTwoFilter: BooleanExp = {CONSTANT_VALUE: true}, $categoryFilter: BooleanExp = {CONSTANT_VALUE: true}, $startDate: String, $endDate: String, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}, $countryFilter: BooleanExp = {CONSTANT_VALUE: true}, $supplierFilter: BooleanExp = {CONSTANT_VALUE: true}) { totalEmissions: businessObjects( hint: {viewId: \"graph\"} cursorParams: {first: 10} simpleFilter: {type: OrderLine, tenantId: $tenantId} advancedFilter: {AND: [{EQUALS: [{SELECT: \"order.vendor.orgType\", type: STRING}, {VALUE: \"SUPPLIER\", type: STRING}]}, {LESS_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $endDate}]}, {GREATER_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $startDate}]}, $corporateLevelOneFilter, $corporateLevelTwoFilter, $categoryFilter, $locationFilter, $countryFilter, $supplierFilter]} aggregationParams: {paginationParams: {first: 10, sort: [{fieldPath: \"totalEmissions\", order: DESC}]}, dimension: [{fieldPath: \"order.vendor.id\", type: STRING}], reduce: [{expression: {calculation: {MULTIPLY: [{SELECT: \"pcfComplianceRecord.score\"}, {SELECT: \"quantity\"}]}, type: STRING, operator: SUM}, output: {resultAlias: \"totalEmissions\", type: STRING}}]} ) { aggregationResults { dimensionValues { value } values { numValue } } } }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.tenantId",
      "values": [
        "{{ tenantId }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.now",
      "values": [
        "{{ (new Date()).toISOString().slice(0,-1) }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.startDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[0]?.toISOString() ??  new Date(new Date().getFullYear(), 0, 1).toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.endDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[1]?.toISOString() ?? new Date().toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.corporateLevelOneFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category1.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelOne.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.corporateLevelTwoFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category2.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelTwo.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.categoryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"product.category.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.category.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.locationFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipToLocation.locationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.location.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.countryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipFromInstructionLocation.country\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.country.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.supplierFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.vendor.organizationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.supplier.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].serviceName",
      "values": [
        "infohub"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].label",
      "values": [
        "Query 2"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].groupName",
      "values": [
        "Group 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].triggers",
      "values": [
        "[]"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].template",
      "values": [
        "const errors = data.errors;\nconst pageInfo = data.totalEmissions.pageInfo;\nconst totalCount = data.totalEmissions.totalCount;\nconst results1 = [];\n\ndata.totalEmissions?.aggregationResults?.forEach((ed) =>\n  results1.push({\n    vendorId: ed.dimensionValues[0].value,\n    totalEmissions: ed.values[0].numValue\n  })\n);\n\n// unique vendorIds\nconst vendorIds = Array.from(\n  data.totalEmissions.aggregationResults\n    .map((entry) => entry.dimensionValues?.[0]?.value)\n    .reduce((accumulator, event) => {\n      accumulator.add(event);\n      return accumulator;\n    }, new Set())\n);\n\nreturn { errors, results1, pageInfo, totalCount, vendorIds };\n"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].templateType",
      "values": [
        "javascript"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.path",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.method",
      "values": [
        "POST"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.headers.Authorization",
      "values": [
        "Bearer {{ $session.infohubToken }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.operationName",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.query",
      "values": [
        "query RowDetails($tenantId: String, $vendorIds: [String]! = [\"6a09d2d9-7bcc-4562-9288-abd55ec3aa5e\"], $corporateLevelOneFilter: BooleanExp = {CONSTANT_VALUE: true}, $corporateLevelTwoFilter: BooleanExp = {CONSTANT_VALUE: true}, $categoryFilter: BooleanExp = {CONSTANT_VALUE: true}, $startDate: String, $endDate: String, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}, $countryFilter: BooleanExp = {CONSTANT_VALUE: true}, $supplierFilter: BooleanExp = {CONSTANT_VALUE: true}) { TotalSpend: businessObjects( hint: {viewId: \"graph\"} cursorParams: {} simpleFilter: {type: OrderLine, tenantId: $tenantId} advancedFilter: {AND: [{EQUALS_ANY: [{SELECT: \"order.vendor.id\"}, {VALUES: $vendorIds}]}, {LESS_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $endDate}]}, {GREATER_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $startDate}]}]} aggregationParams: {paginationParams: {first: 10, sort: [{fieldPath: \"TotalSpend\", order: DESC}]}, reduce: {expression: {calculation: {MULTIPLY: [{SELECT: \"product.value\"}, {SELECT: \"quantity\"}]}, type: STRING, operator: SUM}, output: {resultAlias: \"TotalSpend\", type: STRING}}} ) { aggregationResults { dimensionValues { name value } values { name numValue } } } TotalEmissions: businessObjects( hint: {viewId: \"graph\"} cursorParams: {first: 0} simpleFilter: {type: OrderLine, tenantId: $tenantId} advancedFilter: {AND: [{EQUALS_ANY: [{SELECT: \"order.vendor.id\"}, {VALUES: $vendorIds}]}, {LESS_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $endDate}]}, {GREATER_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $startDate}]}]} aggregationParams: {paginationParams: {first: 10, sort: [{fieldPath: \"TotalEmissions\", order: DESC}]}, reduce: {expression: {calculation: {MULTIPLY: [{SELECT: \"pcfComplianceRecord.score\"}, {SELECT: \"quantity\"}]}, type: STRING, operator: SUM}, output: {resultAlias: \"TotalEmissions\", type: STRING}}} ) { aggregationResults { dimensionValues { name value } values { name numValue } } } totalEmissions: businessObjects( hint: {viewId: \"graph\"} cursorParams: {first: 10} simpleFilter: {type: OrderLine, tenantId: $tenantId} advancedFilter: {AND: [{EQUALS_ANY: [{SELECT: \"order.vendor.id\"}, {VALUES: $vendorIds}]}, {EQUALS: [{SELECT: \"order.vendor.orgType\", type: STRING}, {VALUE: \"SUPPLIER\", type: STRING}]}, {LESS_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $endDate}]}, {GREATER_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $startDate}]}, $corporateLevelOneFilter, $corporateLevelTwoFilter, $categoryFilter, $locationFilter, $countryFilter, $supplierFilter]} aggregationParams: {paginationParams: {first: 10}, dimension: [{fieldPath: \"order.vendor.organizationIdentifier\", type: STRING}, {fieldPath: \"order.vendor.id\", type: STRING}, {fieldPath: \"order.vendor.name\", type: STRING}, {fieldPath: \"order.vendor.location.country\", type: STRING}], reduce: [{expression: {fieldPath: \"product.id\", operator: COUNT_DISTINCT, type: INT}, output: {resultAlias: \"uniqueProducts\", type: INT}}, {expression: {fieldPath: \"quantity\", operator: SUM, type: FLOAT}, output: {resultAlias: \"totalQuantity\", type: FLOAT}}, {expression: {calculation: {MULTIPLY: [{SELECT: \"product.value\"}, {SELECT: \"quantity\"}]}, operator: SUM, type: STRING}, output: {resultAlias: \"totalSpend\", type: STRING}}]} ) { aggregationResults { dimensionValues { name value } values { name numValue } } } }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.tenantId",
      "values": [
        "{{ tenantId }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.vendorIds",
      "values": [
        "{{$root.$requests[0].output.vendorIds}}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.corporateLevelOneFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category1.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelOne.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.corporateLevelTwoFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category2.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelTwo.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.categoryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"product.category.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.category.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.startDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[0]?.toISOString() ??  new Date(new Date().getFullYear(), 0, 1).toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.endDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[1]?.toISOString() ?? new Date().toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.locationFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipToLocation.locationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.location.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.countryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipFromInstructionLocation.country\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.country.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.supplierFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.vendor.organizationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.supplier.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].serviceName",
      "values": [
        "infohub"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].label",
      "values": [
        "Get details"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].groupName",
      "values": [
        "Group 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].triggers",
      "values": [
        "[]"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].template",
      "values": [
        "const errors = data.errors;\nconst results1 = $requests[0].output.results1;\nconst results = [];\ndata.totalEmissions.aggregationResults.forEach((ed, i) =>\n  results.push({\n    supplierId: ed.dimensionValues[0].value,\n    supplierFullId: $requests[0].output.results1[i].vendorId,\n    supplierName: ed.dimensionValues[2].value,\n    group: 'Emissions with PCF',\n    groupId: 'Emissions with PCF',\n    country: ed.dimensionValues[3].value,\n    totalEmissions: $requests[0].output.results1[i].totalEmissions,\n    uniqueProducts: ed.values[0].numValue,\n    totalQuantity: ed.values[1].numValue,\n    overallTotalSpend: data.TotalSpend.aggregationResults[0].values[0].numValue,\n    overallTotalEmissions: data.TotalEmissions.aggregationResults[0].values[0].numValue,\n    totalSpend: Intl.NumberFormat('en-US', {\n      style: 'currency',\n      currency: 'USD',\n      maximumFractionDigits: 0\n    }).format(ed.values[2].numValue),\n    percentTotalSpend:\n      ed.values[2].numValue / data.TotalSpend.aggregationResults[0].values[0].numValue,\n    percentTotalEmissions:\n      $requests[0].output.results1[i].totalEmissions /\n      data.TotalEmissions.aggregationResults[0].values[0].numValue\n  })\n);\n\nreturn {\n  errors,\n  results,\n  pageInfo: $requests[0].output.pageInfo,\n  totalCount: $requests[0].output.totalCount\n};\n"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].templateType",
      "values": [
        "javascript"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "columns[0].cell.label",
      "values": [
        "{{ this['supplierId'] }}"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].cell.customTemplate",
      "values": [
        "linkTpl"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].header.label",
      "values": [
        "COMMON.SUPPLIER_ID"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].sequence",
      "values": [
        "0"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].cell.href.params",
      "values": [
        "organizationId={{supplierFullId}},organizationIdentifier={{supplierId}}"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].cell.href.type",
      "values": [
        "LAYOUT_TEMPLATE"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].cell.href.id",
      "values": [
        "SUPPLIER_SPEND_DETAIL"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[1].cell.label",
      "values": [
        "{{ this['supplierName'] }}"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[1].cell.customTemplate",
      "values": [
        "textTpl"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[1].header.label",
      "values": [
        "COMMON.SUPPLIER_NAME"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[1].sequence",
      "values": [
        "1"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[2].cell.label",
      "values": [
        "{{ this['country'] }}"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[2].cell.customTemplate",
      "values": [
        "textTpl"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[2].header.label",
      "values": [
        "COMMON.COUNTRY"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[2].sequence",
      "values": [
        "2"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[3].cell.label",
      "values": [
        "{{ this['totalEmissions'] }}"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[3].cell.customTemplate",
      "values": [
        "numberTpl"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[3].header.label",
      "values": [
        "COMMON.TOTAL_EMISSIONS"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[3].sequence",
      "values": [
        "3"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[4].cell.label",
      "values": [
        "{{ this['percentTotalEmissions'] }}"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[4].cell.customTemplate",
      "values": [
        "percentTpl"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[4].header.label",
      "values": [
        "COMMON.TOTAL_EMISSIONS_PERCENT"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[4].sequence",
      "values": [
        "4"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[5].cell.label",
      "values": [
        "{{ this['totalSpend'] }}"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[5].cell.customTemplate",
      "values": [
        "numberTpl"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[5].header.label",
      "values": [
        "COMMON.TOTAL_SPEND"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[5].sequence",
      "values": [
        "5"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[6].cell.label",
      "values": [
        "{{ this['percentTotalSpend'] }}"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[6].cell.customTemplate",
      "values": [
        "percentTpl"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[6].header.label",
      "values": [
        "COMMON.TOTAL_SPEND_PERCENT"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[6].sequence",
      "values": [
        "6"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[7].cell.label",
      "values": [
        "{{ this['uniqueProducts'] }}"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[7].cell.customTemplate",
      "values": [
        "numberTpl"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[7].header.label",
      "values": [
        "COMMON.NUMBER_OF_PRODUCTS"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[7].sequence",
      "values": [
        "7"
      ],
      "metaInformation": "tableColumn"
    }
  ]
}

```

</details>

Override of meter card - Emissions by factor type:

<details>

```

{
  "id": "EMISSIONS_BY_FACTOR_TYPE_METER",
  "identifier": "EMISSIONS_BY_FACTOR_TYPE_METER",
  "defaultLanguage": "en",
  "description": {
    "name": "EMISSIONS_BY_FACTOR_TYPE_METER override",
    "language": "en"
  },
  "tags": [
    "carbon_chart",
    "meterChart"
  ],
  "userConfigurations": [
    {
      "name": "chartType",
      "values": [
        "carbon_chart"
      ]
    }
  ],
  "adminConfigurations": [],
  "subscriptionData": [],
  "devConfigurations": [
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.appliedFilters",
      "values": [
        "refreshData"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.dateFilter.dates",
      "values": [
        "refreshData"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "colSpan",
      "values": [
        "4"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "rowSpan",
      "values": [
        "11"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "draggable",
      "values": [
        "false"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.type",
      "values": [
        "meterChart"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.title",
      "values": [
        "COMMON.EMPTY_TITLE"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.body",
      "values": [
        "COMMON.EMPTY_BODY"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.label",
      "values": [
        "COMMON.EMPTY_LINK_LABEL"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.href.type",
      "values": [
        "EXTERNAL_LINK"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.href.path",
      "values": [
        "https://www.ibm.com/docs/en/scis?topic=troubleshooting-no-data-display"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.title",
      "values": [
        "COMMON.EMISSIONS_BY_FACTOR_TYPE"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.type",
      "values": [
        "text_header"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widgetInitialized",
      "values": [
        "refreshData"
      ],
      "metaInformation": "eventSubscription"
    },
    {
      "name": "chart.options.total.text",
      "values": [
        "COMMON.TOTAL_EMISSIONS_WITH_COLON"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.total.unit",
      "values": [
        "COMMON.UNIT_EMISSIONS"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.enabled",
      "values": [
        true
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.position",
      "values": [
        "bottom"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.alignment",
      "values": [
        "left"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.clickable",
      "values": [
        false
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.tooltip.enabled",
      "values": [
        true
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "showFooter",
      "values": [
        false
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.enabled",
      "values": [
        "true"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "resources[0].request.path",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.method",
      "values": [
        "POST"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.headers.Authorization",
      "values": [
        "Bearer {{ $session.infohubToken }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.operationName",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.query",
      "values": [
        "query TotalEmissionsByFactorType($tenantId: String, $startDate: String, $endDate: String, $corporateLevelOneFilter: BooleanExp = {CONSTANT_VALUE: true}, $corporateLevelTwoFilter: BooleanExp = {CONSTANT_VALUE: true}, $categoryFilter: BooleanExp = {CONSTANT_VALUE: true}, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}, $countryFilter: BooleanExp = {CONSTANT_VALUE: true}, $supplierFilter: BooleanExp = {CONSTANT_VALUE: true}) { emissions: businessObjects( hint: {viewId: \"graph\"} simpleFilter: {type: OrderLine, tenantId: $tenantId} advancedFilter: {AND: [{EQUALS: [{SELECT: \"order.vendor.orgType\", type: STRING}, {VALUE: \"SUPPLIER\", type: STRING}]}, {LESS_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $endDate}]}, {GREATER_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $startDate}]}, {EXISTS: [{SELECT: \"pcfComplianceRecord.sourceType\"}]},$corporateLevelOneFilter, $corporateLevelTwoFilter, $categoryFilter, $locationFilter, $countryFilter, $supplierFilter]} aggregationParams: {paginationParams: {first: 50, sort: [{fieldPath: \"TotalEmissionsByFactorType\", order: DESC}]}, dimension: [{fieldPath: \"pcfComplianceRecord.sourceType\", type: STRING}], reduce: {expression: {calculation: {MULTIPLY: [{SELECT: \"pcfComplianceRecord.score\"}, {SELECT: \"quantity\"}]}, type: STRING, operator: SUM}, output: {resultAlias: \"TotalEmissionsByFactorType\", type: STRING}}} ) { aggregationResultsTotalCount aggregationResults { dimensionValues { name value } values { name numValue } } edges { object { id } } } }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.tenantId",
      "values": [
        "{{tenantId}}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.startDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[0]?.toISOString() ?? new Date(new Date().getFullYear(), 0, 1).toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.endDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[1]?.toISOString() ?? new Date().toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.corporateLevelOneFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category1.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelOne.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.corporateLevelTwoFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category2.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelTwo.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.categoryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"product.category.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.category.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.locationFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipToLocation.locationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.location.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.countryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipFromInstructionLocation.country\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.country.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.supplierFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.vendor.organizationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.supplier.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].serviceName",
      "values": [
        "infohub"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].label",
      "values": [
        "Query 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].groupName",
      "values": [
        "Group 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].triggers",
      "values": [
        "[]"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].template",
      "values": [
        "{\"errors\":\"{{#? this.errors}}\",\"results\":{\"{{#each this.data.emissions.aggregationResults}}\":{\"group\":\"{{this.dimensionValues[0].value}}\",\"value\":\"{{this.values[0].numValue}}\"}}}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].templateType",
      "values": [
        "selectTransform"
      ],
      "metaInformation": "resourceOption"
    }
  ]
}

```

</details>

Override of donut chart - top emissions contributors (supplier):

<details>


```

{
  "id": "TOP_EMISSIONS_CONTRIBUTORS_SUPPLIERS_2",
  "identifier": "TOP_EMISSIONS_CONTRIBUTORS_SUPPLIERS_2",
  "defaultLanguage": "en",
  "description": {
    "name": "TOP_EMISSIONS_CONTRIBUTORS_SUPPLIERS_2 override",
    "language": "en"
  },
  "tags": [
    "carbon_chart",
    "donut"
  ],
  "userConfigurations": [
    {
      "name": "chartType",
      "values": [
        "carbon_chart"
      ]
    }
  ],
  "adminConfigurations": [],
  "subscriptionData": [],
  "devConfigurations": [
    {
      "name": "chart.options.width",
      "values": [
        "550px"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.height",
      "values": [
        "325px"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.truncation.numCharacter",
      "values": [
        "30"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "colSpan",
      "values": [
        "2"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "rowSpan",
      "values": [
        "27"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "draggable",
      "values": [
        "false"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.type",
      "values": [
        "donut"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.type",
      "values": [
        "text_header"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.title",
      "values": [
        "COMMON.TOP_EMISSIONS_CONTRIBUTORS"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widgetInitialized",
      "values": [
        "refreshData"
      ],
      "metaInformation": "eventSubscription"
    },
    {
      "name": "showFooter",
      "values": [
        false
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.title",
      "values": [
        "COMMON.EMPTY_TITLE"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.body",
      "values": [
        "COMMON.EMPTY_BODY"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.label",
      "values": [
        "COMMON.EMPTY_LINK_LABEL"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.href.type",
      "values": [
        "EXTERNAL_LINK"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.href.path",
      "values": [
        "https://www.ibm.com/docs/en/scis?topic=troubleshooting-no-data-display"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.enabled",
      "values": [
        true
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.position",
      "values": [
        "left"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.alignment",
      "values": [
        "left"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.clickable",
      "values": [
        true
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.tooltip.enabled",
      "values": [
        true
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.appliedFilters",
      "values": [
        "refreshData"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.dateFilter.dates",
      "values": [
        "refreshData"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "chart.options.pie.alignment",
      "values": [
        "center"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.donut.center.label",
      "values": [
        "COMMON.UNIT_EMISSIONS"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "resources[0].request.path",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.method",
      "values": [
        "POST"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.headers.Authorization",
      "values": [
        "Bearer {{ $session.infohubToken }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.operationName",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.query",
      "values": [
        "query TotalEmissionsByAllSupplier($tenantId: String, $corporateLevelOneFilter: BooleanExp = {CONSTANT_VALUE: true}, $corporateLevelTwoFilter: BooleanExp = {CONSTANT_VALUE: true}, $categoryFilter: BooleanExp = {CONSTANT_VALUE: true}, $startDate: String, $endDate: String, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}, $countryFilter: BooleanExp = {CONSTANT_VALUE: true}, $supplierFilter: BooleanExp = {CONSTANT_VALUE: true}) { TotalEmissionsByAllSupplier: businessObjects( hint: {viewId: \"graph\"} cursorParams: {first: 0} simpleFilter: {type: OrderLine, tenantId: $tenantId} advancedFilter: {AND: [{EQUALS: [{SELECT: \"order.vendor.orgType\", type: STRING}, {VALUE: \"SUPPLIER\", type: STRING}]}, {LESS_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $endDate}]}, {GREATER_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $startDate}]}, $corporateLevelOneFilter, $corporateLevelTwoFilter,$categoryFilter, $locationFilter, $countryFilter, $supplierFilter]} aggregationParams: {paginationParams: {sort: [{fieldPath: \"TotalEmissionsByAllSupplier\", order: DESC}]}, reduce: {expression: {calculation: {MULTIPLY: [{SELECT: \"pcfComplianceRecord.score\"}, {SELECT: \"quantity\"}]}, type: STRING, operator: SUM}, output: {resultAlias: \"TotalEmissionsByAllSupplier\", type: STRING}}} ) { aggregationResultsTotalCount aggregationResults { dimensionValues { name value } values { name numValue } } } }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.tenantId",
      "values": [
        "{{tenantId}}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.startDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[0]?.toISOString() ??  new Date(new Date().getFullYear(), 0, 1).toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.endDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[1]?.toISOString() ?? new Date().toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.corporateLevelOneFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category1.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelOne.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.corporateLevelTwoFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category2.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelTwo.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.categoryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"product.category.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.category.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.locationFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipToLocation.locationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.location.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.countryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipFromInstructionLocation.country\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.country.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.supplierFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.vendor.organizationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.supplier.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].serviceName",
      "values": [
        "infohub"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].label",
      "values": [
        "Query 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].groupName",
      "values": [
        "Group 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].triggers",
      "values": [
        "[]"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].template",
      "values": [
        "{\"errors\":\"{{ #? this.errors }}\",\"TotalEmissionsByAllSupplier\":\"{{ this.data.TotalEmissionsByAllSupplier.aggregationResults.reduce((acc, curr) => (acc + curr.values[0].numValue), 0)}}\"}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].templateType",
      "values": [
        "selectTransform"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.path",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.method",
      "values": [
        "POST"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.headers.Authorization",
      "values": [
        "Bearer {{ $session.infohubToken }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.operationName",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.query",
      "values": [
        "query TotalEmissionsByTopTenSupplier($tenantId: String, $corporateLevelOneFilter: BooleanExp = {CONSTANT_VALUE: true}, $corporateLevelTwoFilter: BooleanExp = {CONSTANT_VALUE: true}, $categoryFilter: BooleanExp = {CONSTANT_VALUE: true}, $startDate: String, $endDate: String, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}, $countryFilter: BooleanExp = {CONSTANT_VALUE: true}, $supplierFilter: BooleanExp = {CONSTANT_VALUE: true}) { TotalEmissionsByTopTenSupplier: businessObjects( hint: {viewId: \"graph\"} cursorParams: {first: 0} simpleFilter: {type: OrderLine, tenantId: $tenantId} advancedFilter: {AND: [{EQUALS: [{SELECT: \"order.vendor.orgType\", type: STRING}, {VALUE: \"SUPPLIER\", type: STRING}]}, {LESS_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $endDate}]}, {GREATER_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $startDate}]}, $corporateLevelOneFilter, $corporateLevelTwoFilter, $categoryFilter, $locationFilter, $countryFilter, $supplierFilter]} aggregationParams: {paginationParams: {first: 10, sort: [{fieldPath: \"TotalEmissionsByTopTenSupplier\", order: DESC}]}, dimension: [{fieldPath: \"order.vendor.organizationIdentifier\", type: STRING}, {fieldPath: \"order.vendor.id\", type: STRING}], reduce: {expression: {calculation: {MULTIPLY: [{SELECT: \"pcfComplianceRecord.score\"}, {SELECT: \"quantity\"}]}, type: STRING, operator: SUM}, output: {resultAlias: \"TotalEmissionsByTopTenSupplier\", type: STRING}}} ) { aggregationResultsTotalCount aggregationResults { dimensionValues { name value } values { name numValue } } } }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.tenantId",
      "values": [
        "{{tenantId}}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.startDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[0]?.toISOString() ??  new Date(new Date().getFullYear(), 0, 1).toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.endDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[1]?.toISOString() ?? new Date().toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.corporateLevelOneFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category1.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelOne.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.corporateLevelTwoFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category2.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelTwo.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.categoryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"product.category.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.category.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.locationFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipToLocation.locationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.location.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.countryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipFromInstructionLocation.country\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.country.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.supplierFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.vendor.organizationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.supplier.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].serviceName",
      "values": [
        "infohub"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].label",
      "values": [
        "Query 2"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].groupName",
      "values": [
        "Group 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].triggers",
      "values": [
        "[]"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].template",
      "values": [
        "{\"errors\":\"{{ #? this.errors }}\",\"results\":{\"{{#each this.data.TotalEmissionsByTopTenSupplier.aggregationResults}}\":{\"key\":\"{{dimensionValues[0].value}}\",\"supplierID\":\"{{dimensionValues[1].value}}\",\"value\":\"{{values[0].numValue}}\"}}}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].templateType",
      "values": [
        "selectTransform"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.path",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.method",
      "values": [
        "POST"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.headers.Authorization",
      "values": [
        "Bearer {{ $session.infohubToken }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.body.operationName",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.body.query",
      "values": [
        "query totalEmissionsWithPCF($tenantId: String, $corporateLevelOneFilter: BooleanExp = {CONSTANT_VALUE: true}, $corporateLevelTwoFilter: BooleanExp = {CONSTANT_VALUE: true}, $categoryFilter: BooleanExp = {CONSTANT_VALUE: true}, $startDate: String, $endDate: String, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}, $countryFilter: BooleanExp = {CONSTANT_VALUE: true}, $supplierFilter: BooleanExp = {CONSTANT_VALUE: true}) { totalEmissionsWithPCF: businessObjects( hint: {viewId: \"graph\"} cursorParams: {first: 0} simpleFilter: {type: OrderLine, tenantId: $tenantId} advancedFilter: {AND: [{EQUALS: [{SELECT: \"order.vendor.orgType\", type: STRING}, {VALUE: \"SUPPLIER\", type: STRING}]}, {LESS_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $endDate}]}, {GREATER_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $startDate}]}, {EQUALS: [{SELECT: \"pcfComplianceRecord.sourceType\"}, {VALUE: \"Supplier\"}]}, $corporateLevelOneFilter, $corporateLevelTwoFilter, $categoryFilter, $locationFilter, $countryFilter, $supplierFilter]} aggregationParams: {paginationParams: {first: 10, sort: [{fieldPath: \"totalEmissionsWithPCF\", order: DESC}]}, dimension: [{fieldPath: \"order.vendor.organizationIdentifier\", type: STRING}, {fieldPath: \"order.vendor.id\", type: STRING}], reduce: {expression: {calculation: {MULTIPLY: [{SELECT: \"pcfComplianceRecord.score\"}, {SELECT: \"quantity\"}]}, type: STRING, operator: SUM}, output: {resultAlias: \"totalEmissionsWithPCF\", type: STRING}}} ) { aggregationResultsTotalCount aggregationResults { dimensionValues { name value } values { name numValue } } } }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.body.variables.tenantId",
      "values": [
        "{{ tenantId }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.body.variables.startDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[0]?.toISOString() ??  new Date(new Date().getFullYear(), 0, 1).toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.body.variables.endDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[1]?.toISOString() ?? new Date().toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.body.variables.corporateLevelOneFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category1.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelOne.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.body.variables.corporateLevelTwoFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category2.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelTwo.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.body.variables.categoryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"product.category.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.category.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.body.variables.locationFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipToLocation.locationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.location.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.body.variables.countryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipFromInstructionLocation.country\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.country.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.body.variables.supplierFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.vendor.organizationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.supplier.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].serviceName",
      "values": [
        "infohub"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].label",
      "values": [
        "Query 3"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].groupName",
      "values": [
        "Group 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].triggers",
      "values": [
        "[]"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].template",
      "values": [
        "{\"errors\":\"{{ #? this.errors }}\",\"pageInfo\":{},\"results\":\"{{function() {var queryResults = [...$root.$requests[1].output.results.map(b=> ({'key': b.key, group: b.key, 'groupId': b.key, 'value': b.value - ($root.data.totalEmissionsWithPCF.aggregationResults.filter(o => o.dimensionValues[1].value == b.supplierID).length > 0 ? $root.data.totalEmissionsWithPCF.aggregationResults.filter(o => o.dimensionValues[1].value == b.supplierID)[0].values[0].numValue : 0)})), ...this.data.totalEmissionsWithPCF.aggregationResults.map((a)=> ({'key': a.dimensionValues[0].value,'group': a.dimensionValues[0].value,'groupId': a.dimensionValues[0].value,'value': a.values[0].numValue }))]; var sum = {}; queryResults.forEach(item => sum[item.key] = (sum[item.key] || 0) + item.value); var sortedData = Object.fromEntries(Object.entries(sum).sort(([,a],[,b]) => a - b)); var sortKeysRev = Object.keys(sortedData).reverse(); var newsortObj = {}; sortKeysRev.forEach(keya=> newsortObj[keya] = sortedData[keya]); var finalResults = []; Object.keys(newsortObj).forEach(ab => (finalResults.push({...queryResults.find(a => (a.key === ab)) ,value: newsortObj[ab]}))); var finalResults1 = [...finalResults, {'key': 'Other', 'group': 'Other', 'groupId': 'Other', 'value': $root.$requests[0].output.TotalEmissionsByAllSupplier - finalResults.reduce((acc, curr) => (acc + curr.value), 0)}]; return finalResults1.filter(item=> item.value > 0) } }}\"}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].templateType",
      "values": [
        "selectTransform"
      ],
      "metaInformation": "resourceOption"
    }
  ]
}

```


</details>

Override of stacked bar - top emissions contributors (supplier):

<details>


```
{
  "id": "TOP_EMISSIONS_CONTRIBUTORS_SUPPLIERS_1",
  "identifier": "TOP_EMISSIONS_CONTRIBUTORS_SUPPLIERS_1",
  "defaultLanguage": "en",
  "description": {
    "name": "TOP_EMISSIONS_CONTRIBUTORS_SUPPLIERS_1 override",
    "language": "en"
  },
  "tags": [
    "carbon_chart",
    "stackedBar"
  ],
  "userConfigurations": [
    {
      "name": "chartType",
      "values": [
        "carbon_chart"
      ]
    }
  ],
  "adminConfigurations": [],
  "subscriptionData": [],
  "devConfigurations": [
    {
      "name": "chart.options.legend.truncation.type",
      "values": [
        "none"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "colSpan",
      "values": [
        "4"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "rowSpan",
      "values": [
        "24"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "draggable",
      "values": [
        "false"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.type",
      "values": [
        "stackedBar"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.type",
      "values": [
        "text_header"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.title",
      "values": [
        "COMMON.TOP_EMISSIONS_CONTRIBUTORS"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.bottom.mapsTo",
      "values": [
        "key"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.bottom.scaleType",
      "values": [
        "labels"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.bottom.title",
      "values": [
        "COMMON.SUPPLIERS"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.left.mapsTo",
      "values": [
        "value"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.left.title",
      "values": [
        "COMMON.TOTAL_EMISSIONS_WITH_UNIT"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.tooltip.showTotal",
      "values": [
        true
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widgetInitialized",
      "values": [
        "refreshData"
      ],
      "metaInformation": "eventSubscription"
    },
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.appliedFilters",
      "values": [
        "refreshData"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.dateFilter.dates",
      "values": [
        "refreshData"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "showFooter",
      "values": [
        false
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.title",
      "values": [
        "COMMON.EMPTY_TITLE"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.body",
      "values": [
        "COMMON.EMPTY_BODY"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.label",
      "values": [
        "COMMON.EMPTY_LINK_LABEL"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.href.type",
      "values": [
        "EXTERNAL_LINK"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.link.href.path",
      "values": [
        "https://www.ibm.com/docs/en/scis?topic=troubleshooting-no-data-display"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.bottom.visible",
      "values": [
        true
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.top.visible",
      "values": [
        false
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.left.visible",
      "values": [
        true
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.right.visible",
      "values": [
        false
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.enabled",
      "values": [
        true
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.position",
      "values": [
        "bottom"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.alignment",
      "values": [
        "left"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.legend.clickable",
      "values": [
        true
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.tooltip.enabled",
      "values": [
        true
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.top.mapsTo",
      "values": [
        "key"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.right.mapsTo",
      "values": [
        "value"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.left.scaleType",
      "values": [
        "linear"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.top.scaleType",
      "values": [
        "labels"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.right.scaleType",
      "values": [
        "linear"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.appliedFilters",
      "values": [
        "refreshData"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "MATERIAL_EMISSIONS_DASHBOARD.dateFilter.dates",
      "values": [
        "refreshData"
      ],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "chart.options.axes.left.stacked",
      "values": [
        "true"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.top.stacked",
      "values": [
        "true"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.bottom.stacked",
      "values": [
        "true"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.right.stacked",
      "values": [
        "true"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "chart.options.axes.left.titleTranslationParams",
      "values": [
        "{\"currency\": \"{{currency}}\"}"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "resources[0].request.path",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.method",
      "values": [
        "POST"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.headers.Authorization",
      "values": [
        "Bearer {{ $session.infohubToken }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.operationName",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.startDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[0]?.toISOString() ??  new Date(new Date().getFullYear(), 0, 1).toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.endDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[1]?.toISOString() ?? new Date().toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.corporateLevelOneFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category1.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelOne.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.corporateLevelTwoFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category2.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelTwo.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.categoryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"product.category.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.category.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.locationFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipToLocation.locationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.location.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.countryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipFromInstructionLocation.country\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.country.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.supplierFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.vendor.organizationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.supplier.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables.tenantId",
      "values": [
        "{{tenantId}}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.query",
      "values": [
        "query TotalEmissionsByTopTenSupplier($tenantId: String, $corporateLevelOneFilter: BooleanExp = {CONSTANT_VALUE: true}, $corporateLevelTwoFilter: BooleanExp = {CONSTANT_VALUE: true}, $categoryFilter: BooleanExp = {CONSTANT_VALUE: true}, $startDate: String, $endDate: String, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}, $countryFilter: BooleanExp = {CONSTANT_VALUE: true}, $supplierFilter: BooleanExp = {CONSTANT_VALUE: true}) { TotalEmissionsByTopTenSupplier: businessObjects( hint: {viewId: \"graph\"} cursorParams: {first: 0} simpleFilter: {type: OrderLine, tenantId: $tenantId} advancedFilter: {AND: [{LESS_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $endDate}]}, {GREATER_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $startDate}]}, {EQUALS: [{SELECT: \"order.vendor.orgType\"}, {VALUE: \"SUPPLIER\"}]}, $corporateLevelOneFilter, $corporateLevelTwoFilter, $categoryFilter, $locationFilter, $countryFilter, $supplierFilter]} aggregationParams: {paginationParams: {first: 10, sort: [{fieldPath: \"TotalEmissionsByTopTenSupplier\", order: DESC}]}, dimension: [{fieldPath: \"order.vendor.organizationIdentifier\", type: STRING}, {fieldPath: \"order.vendor.id\", type: STRING}], reduce: {expression: {calculation: {MULTIPLY: [{SELECT: \"pcfComplianceRecord.score\"}, {SELECT: \"quantity\"}]}, type: STRING, operator: SUM}, output: {resultAlias: \"TotalEmissionsByTopTenSupplier\", type: STRING}}} ) { aggregationResultsTotalCount aggregationResults { dimensionValues { name value } values { name numValue } } } }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].serviceName",
      "values": [
        "infohub"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].label",
      "values": [
        "Query 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].groupName",
      "values": [
        "Group 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].triggers",
      "values": [
        "[]"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].template",
      "values": [
        "{\"errors\":\"{{ #? this.errors }}\",\"results\":{\"{{#each this.data.TotalEmissionsByTopTenSupplier.aggregationResults}}\":{\"key\":\"{{dimensionValues[0].value}}\",\"supplierID\":\"{{dimensionValues[1].value}}\",\"value\":\"{{values[0].numValue}}\"}}}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].templateType",
      "values": [
        "selectTransform"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.path",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.method",
      "values": [
        "POST"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.headers.Authorization",
      "values": [
        "Bearer {{ $session.infohubToken }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.operationName",
      "values": [
        ""
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.query",
      "values": [
        "query totalEmissionsWithPCF($tenantId: String, $corporateLevelOneFilter: BooleanExp = {CONSTANT_VALUE: true}, $corporateLevelTwoFilter: BooleanExp = {CONSTANT_VALUE: true}, $categoryFilter: BooleanExp = {CONSTANT_VALUE: true}, $startDate: String, $endDate: String, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}, $countryFilter: BooleanExp = {CONSTANT_VALUE: true}, $supplierFilter: BooleanExp = {CONSTANT_VALUE: true}) { totalEmissionsWithPCF: businessObjects( hint: {viewId: \"graph\"} cursorParams: {first: 0} simpleFilter: {type: OrderLine, tenantId: $tenantId} advancedFilter: {AND: [{EQUALS: [{SELECT: \"order.vendor.orgType\", type: STRING}, {VALUE: \"SUPPLIER\", type: STRING}]}, {LESS_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $endDate}]}, {GREATER_THAN: [{SELECT: \"plannedShipDate\"}, {VALUE: $startDate}]}, {EQUALS: [{SELECT: \"pcfComplianceRecord.sourceType\"}, {VALUE: \"Supplier\"}]}, $corporateLevelOneFilter, $corporateLevelTwoFilter, $categoryFilter, $locationFilter, $countryFilter, $supplierFilter]} aggregationParams: {paginationParams: {first: 10, sort: [{fieldPath: \"totalEmissionsWithPCF\", order: DESC}]}, dimension: [{fieldPath: \"order.vendor.organizationIdentifier\", type: STRING}, {fieldPath: \"order.vendor.id\", type: STRING}], reduce: {expression: {calculation: {MULTIPLY: [{SELECT: \"pcfComplianceRecord.score\"}, {SELECT: \"quantity\"}]}, type: STRING, operator: SUM}, output: {resultAlias: \"totalEmissionsWithPCF\", type: STRING}}} ) { aggregationResultsTotalCount aggregationResults { dimensionValues { name value } values { name numValue } } } }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.tenantId",
      "values": [
        "{{ tenantId }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.startDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[0]?.toISOString() ??  new Date(new Date().getFullYear(), 0, 1).toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.endDate",
      "values": [
        "{{ this.MATERIAL_EMISSIONS_DASHBOARD?.dateFilter?.dates?.[1]?.toISOString() ?? new Date().toISOString() }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.corporateLevelOneFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category1.id\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelOne.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.corporateLevelTwoFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.buyer.category2.id\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.corporateLevelTwo.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.categoryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"product.category.name\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.category.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.locationFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipToLocation.locationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.location.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.countryFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"shipFromInstructionLocation.country\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.country.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body.variables.supplierFilter",
      "values": [
        "{\"EQUALS_ANY\":[{\"SELECT\":\"order.vendor.organizationIdentifier\",\"type\":\"STRING\"},{\"VALUES\":\"{{ MATERIAL_EMISSIONS_DASHBOARD.appliedFilters.supplier.ids }}\",\"type\":\"STRING\"}]}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].serviceName",
      "values": [
        "infohub"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].label",
      "values": [
        "Query 2"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].groupName",
      "values": [
        "Group 1"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].triggers",
      "values": [
        "[]"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].template",
      "values": [
        "{\"errors\":\"{{ #? this.errors }}\",\"pageInfo\":{},\"results\":{\"{{ #concat }}\":[{\"{{ #each $root.$requests[0].output.results }}\":{\"key\":\"{{this.key}}\",\"group\":\"Emissions without PCF\",\"groupId\":\"Emissions without PCF\",\"value\":\"{{this.value - ($root.data.totalEmissionsWithPCF.aggregationResults.filter(o => o.dimensionValues[1].value == this.supplierID).length > 0 ? $root.data.totalEmissionsWithPCF.aggregationResults.filter(o => o.dimensionValues[1].value == this.supplierID)[0].values[0].numValue : 0)}}\"}},{\"{{ #each this.data.totalEmissionsWithPCF.aggregationResults }}\":{\"key\":\"{{this.dimensionValues[0].value}}\",\"supplierId\":\"{{this.dimensionValues[1].value}}\",\"group\":\"Emissions with PCF\",\"groupId\":\"Emissions with PCF\",\"value\":\"{{this.values[0].numValue}}\"}}]}}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].templateType",
      "values": [
        "selectTransform"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "dataGroups[0].groupId",
      "values": [
        "Emissions with PCF"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "dataGroups[0].label",
      "values": [
        "COMMON.EMISSIONS_WITH_PCF"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "dataGroups[0].override",
      "values": [
        "true"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "dataGroups[0].customColor",
      "values": [
        "#004144"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "dataGroups[1].groupId",
      "values": [
        "Emissions without PCF"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "dataGroups[1].label",
      "values": [
        "COMMON.EMISSIONS_WITHOUT_PCF"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "dataGroups[1].override",
      "values": [
        "true"
      ],
      "metaInformation": "widgetOption"
    },
    {
      "name": "dataGroups[1].customColor",
      "values": [
        "#009D9A"
      ],
      "metaInformation": "widgetOption"
    }
  ]
}

```

</details>

# Part 5 - Exporting data through job management
In this example, the export file will be showing emissions and total spend data, along with a few other attributes for Orderlines of order.vendor.orgType SUPPLIER. 


To export data:
1. Go to Job management on the left navigation side
2. Click “New job” 
3. Select “Export data”
4. Criteria type should be “Create new”
5. Primary data object should be “Orderline”
6. Select “Aggregated data that matches the follow criteria”
7. Advanced filter selection would be above “Aggregation criteria” - change to whatever you want to select, for example, “order.vendor.orgType EQUALS SUPPLIER”
8. Under aggregation criteria, paste your criteria. For example:

<details>

```

{
        "dimension": [
            {
                "fieldPath": "order.vendor.organizationIdentifier",
                "type": "STRING"
            },
            {
                "fieldPath": "order.vendor.name",
                "type": "STRING"
            },
            {
                "fieldPath": "order.vendor.location.country",
                "type": "STRING"
            },
            {
                "fieldPath": "order.vendor.orgType",
                "type": "STRING"
            },
            {
                "fieldPath": "product.valueCurrency",
                "type": "STRING"
            }
        ],
        "reduce": [
            {
                "expression": {
                    "calculation": {
                        "MULTIPLY": [
                            {
                                "SELECT": "quantity"
                            },
                            {
                                "SELECT": "pcfComplianceRecord.score"
                            }
                        ]
                    },
                    "type": "STRING",
                    "operator": "SUM"
                },
                "output": {
                    "resultAlias": "emissions",
                    "type": "STRING"
                }
            },
            {
                "expression": {
                    "calculation": {
                        "MULTIPLY": [
                            {
                                "SELECT": "quantity"
                            },
                            {
                                "SELECT": "product.value"
                            }
                        ]
                    },
                    "type": "STRING",
                    "operator": "SUM"
                },
                "output": {
                    "resultAlias": "spends",
                    "type": "STRING"
                }
            }
        ]
    }

```

</details>

<img width="1205" alt="Screenshot 2024-06-10 at 10 33 15 AM" src="https://media.github.ibm.com/user/110770/files/7c99404d-6f58-43a1-be63-becf2dc166a7">

9. Then hit “Result settings” - this is where the values for each column are configured

10. Select attributes you want to show. For each value, you have to hit the + , add the name, then make sure that one is selected on Confirm. Here is an example attribute selection.
<img width="1180" alt="Screenshot 2024-06-10 at 10 36 13 AM" src="https://media.github.ibm.com/user/110770/files/79a58c3a-317b-4f6e-bbe6-5a4144d88f48">


11. Then hit Next to configure column names for each attribute you selected.  Make sure to hit Done next to the column when editing. Here are example column names.

<img width="1212" alt="Screenshot 2024-06-10 at 10 38 49 AM" src="https://media.github.ibm.com/user/110770/files/621adbbc-4183-4ab6-8cb6-4c24ef941a86">

12. Then add a file name and hit Next.

13. Confirm the details then hit “Export”.

14. You should then see the export in job management. Once completed, it can be downloaded.
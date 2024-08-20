## Background

The process to add additional columns to a table can be done with card builder. For example, let's take a table of orderlines like the following which has an export button and add 2 new columns to the export that are not displayed in the table:

1. Add a simple column "Planned ship date" with value plannedShipDate 
2. Add a calculated column "Order line emissions (kgCO2e)" with value  pcfComplianceRecord.score * quantity 


<img width="1093" alt="Screenshot 2024-08-20 at 10 56 40 AM" src="https://media.github.ibm.com/user/110770/files/02fceee1-0545-4115-b1e9-5e5020db8986">


Currently, any rest api call will need to be managed with edit source. Click on the `<>` "Edit source" button in the top right corner when opening a card in card builder. 

![Screenshot 2024-08-20 at 1 25 40 PM](https://media.github.ibm.com/user/110770/files/1c5ba678-4164-485a-a6f0-3b368d346423)
![Screenshot 2024-08-20 at 1 25 53 PM](https://media.github.ibm.com/user/110770/files/5b6b75b8-d720-4156-b787-5e828d82e5d9)



 The current rest api call for this table is as follows:


<details>

```


    {
      "name": "resources[1].request.headers.Authorization",
      "values": [
        "Bearer {{ $session.infohubToken }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.body",
      "values": [
        "{ \"type\": \"export\",  \"tenantId\": \"{{ tenantId }}\",\"name\": \"{{`Export test-${new Date().toISOString().slice(0,-5).replaceAll('T', '_').replaceAll(':','').replaceAll(':','')}`}}\", \"fileName\": \"{{`Export test-${new Date().toISOString().slice(0,-5).replaceAll('T', '_').replaceAll(':','').replaceAll(':','')}.csv`}}\", \"fileType\": \"csv\", \"cursorParams\": {\"sort\": [{\"fieldPath\": \"order.orderIdentifier\", \"order\": \"DESC\"}]}, \"hint\": { \"viewId\": \"graph\" }, \"simpleFilter\": { \"tenantId\": \"{{ tenantId }}\", \"type\": \"OrderLine\" }, \"advancedFilter\": { \"AND\":   [ { \"GREATER_EQUALS\": [ { \"SELECT\": \"plannedShipDate\" },{ \"VALUE\": \"{{ this.ORDER_REPORT?.dateFilter?.dates?.[0]?.toISOString() ??  new Date(new Date().getFullYear(), 0, 1).toISOString() }}\" } ] }, { \"LESS_THAN\": [ { \"SELECT\": \"plannedShipDate\" },{ \"VALUE\": \"{{ this.ORDER_REPORT?.dateFilter?.dates?.[1]?.toISOString() ?? new Date().toISOString() }}\" } ] },  { \"EXISTS\": [{ \"SELECT\": \"pcfComplianceRecord.score\" }] } ] } , \"fieldsToSelect\": [ \"order.orderIdentifier\", \"product.partNumber\", \"product.name\", \"order.vendor.name\", \"pcfComplianceRecord.score\", \"quantity\"], \"fieldsToSelectColumnNames\": [ { \"columnName\": \"Order ID\", \"fieldPath\": \"order.orderIdentifier\" },  { \"columnName\": \"Supplier\", \"fieldPath\": \"order.vendor.name\" },  { \"columnName\": \"Product ID\", \"fieldPath\": \"product.partNumber\" },  { \"columnName\": \"Product name\", \"fieldPath\": \"product.name\" }, { \"columnName\": \"Quantity\", \"fieldPath\": \"quantity\" }, { \"columnName\": \"Emissions per unit (kgCO2e)\", \"fieldPath\": \"pcfComplianceRecord.score\" } ] }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.path",
      "values": [
        "/jobs"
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
      "name": "resources[1].template",
      "values": [
        "{ \"totalCount\": 1 }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].triggers",
      "values": [
        "buttonClicked"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].serviceName",
      "values": [
        "infohub_metadata"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].onSuccess[0].action",
      "values": [
        "showSuccessBanner"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].onSuccess[0].payload.msg",
      "values": [
        "COMMON.CSV_EXPORT_SUCCESS_JOB_MANAGER"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].onFailure[0].action",
      "values": [
        "showFailureBanner"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].onFailure[0].payload.msg",
      "values": [
        "COMMON.EXPORT_FAILED"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].label",
      "values": [
        "Export with date, without filters"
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

```

</details>

## About export calls

The part to update will be resources[1].request.body.  Here's a breakdown of each piece: 

EXPORT-SPECIFIC FIELDS:

**type** - this will always need to be included
`\"type\": \"export\",`  

**tenantId**  - this will always need to be included 
`\"tenantId\": \"{{ tenantId }}\", `

**name**  - change this to meet your use case

```

\"name\": \"{{`Export test-${new Date().toISOString().slice(0,-5).replaceAll('T', '_').replaceAll(':','').replaceAll(':','')}`}}\",
```

**fileName** - change this to meet your use case

```

\"fileName\": \"{{`Export test-${new Date().toISOString().slice(0,-5).replaceAll('T', '_').replaceAll(':','').replaceAll(':','')}.csv`}}\",

```


***fileType*** - types supported are csv or json

`\"fileType\": \"csv\",` 


QUERY ATTRIBUTES:

***cursorParams***
`\"cursorParams\": {\"sort\": [{\"fieldPath\": \"order.orderIdentifier\", \"order\": \"DESC\"}]},`

***hint***

`\"hint\": { \"viewId\": \"graph\" }`,

***simpleFilter***

`\"simpleFilter\": { \"tenantId\": \"{{ tenantId }}\", \"type\": \"OrderLine\" },`


***advancedFilter***

```
\"advancedFilter\": {
   \"AND\":   [
      { \"GREATER_EQUALS\": [ { \"SELECT\": \"plannedShipDate\" },{ \"VALUE\": \"{{ this.ORDER_REPORT?.dateFilter?.dates?.[0]?.toISOString() ??  new Date(new Date().getFullYear(), 0, 1).toISOString() }}\" } ] },
      { \"LESS_THAN\": [ { \"SELECT\": \"plannedShipDate\" },{ \"VALUE\": \"{{ this.ORDER_REPORT?.dateFilter?.dates?.[1]?.toISOString() ?? new Date().toISOString() }}\" } ] }, 
     { \"EXISTS\": [{ \"SELECT\": \"pcfComplianceRecord.score\" }] } ] } ,

```

EXPORT FIELD ATTRIBUTES:

***fieldsToSelect***

```

\"fieldsToSelect\": [  
  \"order.orderIdentifier\", \"product.partNumber\", \"product.name\", \"order.vendor.name\", \"pcfComplianceRecord.score\", \"quantity\"], 
```

***fieldsToSelectColumnNames***

```

\"fieldsToSelectColumnNames\": [ { \"columnName\": \"Order ID\", \"fieldPath\": \"order.orderIdentifier\" },  { \"columnName\": \"Supplier\", \"fieldPath\": \"order.vendor.name\" },  { \"columnName\": \"Product ID\", \"fieldPath\": \"product.partNumber\" },  { \"columnName\": \"Product name\", \"fieldPath\": \"product.name\" }, { \"columnName\": \"Quantity\", \"fieldPath\": \"quantity\" }, { \"columnName\": \"Emissions per unit (kgCO2e)\", \"fieldPath\": \"pcfComplianceRecord.score\" } ] 

}

```

Two areas need to be updated to add a column:

fieldsToSelect - this should be a list of attributes you want to grab from the query (think of it as the body of the query)
fieldsToSelectColumnNames - lets the export file know how those should display in the file. "columnName" is the name of the column in the spreadsheet and "fieldPath" is the matching attribute. 


## Add a simple column with value from a query

We will add a simple column "Planned ship date" with value plannedShipDate.

1. First, add that attribute in fieldsToSelect. Because this is an OrderLine based query, the attribute is plannedShipDate.fieldsToSelect becomes:

```

\"fieldsToSelect\": [  
  \"order.orderIdentifier\", \"product.partNumber\", \"product.name\", \"order.vendor.name\", \"pcfComplianceRecord.score\", \"quantity\", \"plannedShipDate\"],

```

2. Then, add it to fieldsToSelectColumnNames. Give the column name the preferred name and reference the value in fieldPath. fieldsToSelectColumnNames becomes:

```

\"fieldsToSelectColumnNames\": [ { \"columnName\": \"Order ID\", \"fieldPath\": \"order.orderIdentifier\" },  { \"columnName\": \"Supplier\", \"fieldPath\": \"order.vendor.name\" },  { \"columnName\": \"Product ID\", \"fieldPath\": \"product.partNumber\" },  { \"columnName\": \"Product name\", \"fieldPath\": \"product.name\" }, { \"columnName\": \"Quantity\", \"fieldPath\": \"quantity\" }, { \"columnName\": \"Emissions per unit (kgCO2e)\", \"fieldPath\": \"pcfComplianceRecord.score\" }, { \"columnName\": \"Planned ship date\", \"fieldPath\": \"plannedShipDate\" }] 

```

3. Save your changes, now if the page with this table is reloaded and  "Export" button is pressed, the exported file should contain the new column "Planned ship date" with the value (if there is data for that value).


## Add a column with a calculated value

We will add a calculated column "Order line emissions (kgCO2e)" with value  pcfComplianceRecord.score * quantity. 

For columns with values that require some manipulation, there is a slight change. 

1. First, add that attribute in fieldsToSelect. Because this is an OrderLine based query, we need to ensure pcfComplianceRecord.score and quantity are included which they are.

2. Next, add a new column to fieldsToSelectColumnNames. The value will use operations since we want to multiply pcfComplianceRecord.score and quantity. 

```
\"fieldsToSelectColumnNames\": [ { \"columnName\": \"Order ID\", \"fieldPath\": \"order.orderIdentifier\" },  { \"columnName\": \"Supplier\", \"fieldPath\": \"order.vendor.name\" },  { \"columnName\": \"Product ID\", \"fieldPath\": \"product.partNumber\" },  { \"columnName\": \"Product name\", \"fieldPath\": \"product.name\" }, { \"columnName\": \"Quantity\", \"fieldPath\": \"quantity\" }, { \"columnName\": \"Emissions per unit (kgCO2e)\", \"fieldPath\": \"pcfComplianceRecord.score\" }, { \"columnName\": \"Planned ship date\", \"fieldPath\": \"plannedShipDate\" }, { \"columnName\": \"Order line emissions\", \"fieldPath\": \"MULTIPLY(SELECT(pcfComplianceRecord.score), VALUE(SELECT(quantity), FLOAT))\" }] 

```

3. Save your changes, now if the page with this table is reloaded and  "Export" button is pressed, the exported file should contain the new column "Order line emissions" with the value (if there is data for that value).




In order to add a new filter category to a filter, there a few places that need to be updated.


 Take for example, a simple filter with one category on Location Ids where we would like to add "Product Ids" as an additional filter category:

![Screenshot 2024-08-05 at 1 36 07 PM](https://media.github.ibm.com/user/110770/files/fd5067a1-bda9-4099-a59d-b459ea80d56b)




# Update query to get values

The current query is as follows:

<details>

```

query MaterialEmissionsFilterV2($tenantId: String!, $typeAheadFilter: BooleanExp = {CONSTANT_VALUE: true}) {
  Location: searchStrings(
    simpleFilter: {type: Location, tenantId: $tenantId}
    advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING},
      {VALUE: "locationIdentifier", type: STRING}]}, $typeAheadFilter]}
    cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}
  ) {
    totalCount
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }

```

</details>


We need to add a query that grabs all possible values for that category. For Product Ids, we could then add:

<details>

```

  ProductId: searchStrings(
    simpleFilter: {type: Product, tenantId: $tenantId}
    advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "partNumber", type: STRING}]}]}
    cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}
  ) {
    totalCount
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }

```

</details>

Note that the variables would be as follows:

<details>

```

{
  "tenantId": "{{ tenantId }}",
  "typeAheadFilter": {
    "CONTAINS": [
      {
        "SELECT": "matchingString",
        "type": "STRING"
      },
      {
        "VALUE": "{{MATERIAL_EMISSIONS_DASHBOARD.searchText}}", // where MATERIAL_EMISSIONS_DASHBOARD is replaced with the template id of the current page the filter is on
        "type": "STRING"
      }
    ]
  }
}

```

</details>

# Update transform to map values

The current transform is:

<details>

```

{
	"errors": "{{#? this.errors}}",
	"data": [
		{
			"totalCount": "{{this.data.Location.totalCount}}",
			"results": {
				"{{#each this.data.Location.edges}}": {
					"id": "{{this.object.id}}",
					"name": "{{this.object.name}}"
				}
			}
		}
	]
}

```

</details>

To add the product id values, we add:



```

{
"totalCount": "{{this.data.ProductId.totalCount}}",
"results": {
	"{{#each this.data.ProductId.edges}}": {
"id": "{{this.object.id}}",
"name": "{{this.object.name}}"
	}
  }
}

```

So the new transform becomes:

```

{
	"errors": "{{#? this.errors}}",
	"data": [
		{
			"totalCount": "{{this.data.Location.totalCount}}",
			"results": {
				"{{#each this.data.Location.edges}}": {
					"id": "{{this.object.id}}",
					"name": "{{this.object.name}}"
				}
			}
		},
			{
			"totalCount": "{{this.data.ProductId.totalCount}}",
			"results": {
				"{{#each this.data.ProductId.edges}}": {
					"id": "{{this.object.id}}",
					"name": "{{this.object.name}}"
				}
			}
		}
	]
}

```

# Select new category

Once transform is updated, go to the second tab and click "Add" next to "Filters". Then, once added you can "Edit" it to rename the category's label. 

![Screenshot 2024-08-05 at 2 07 04 PM](https://media.github.ibm.com/user/110770/files/b179142c-e093-4b1d-a87e-9c5f3ddb29b0)
![Screenshot 2024-08-05 at 2 07 47 PM](https://media.github.ibm.com/user/110770/files/bfeb9c90-0d37-4687-b18c-4071d0f2c475)
![Screenshot 2024-08-05 at 2 08 01 PM](https://media.github.ibm.com/user/110770/files/fc308f42-e34d-4581-ac36-a618904dad19)





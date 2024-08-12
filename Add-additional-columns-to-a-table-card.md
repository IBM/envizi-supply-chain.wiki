The process to add additional columns to a table can be done with card builder. For example, let's take a table of orderlines like the following and add a new column that displays product category name. 

![Screenshot 2024-08-05 at 2 22 25 PM](https://media.github.ibm.com/user/110770/files/e4311c22-4632-4b4d-9749-452b276d3bc9)



# Ensure query has all the necessary information returned 

First, the query needs to be updated to add category { name } under product. 

The current query:

<details>

```

query supplierSpecificEmissions($tenantId: String, $sortBy: String = "updateReceived", $cursorId: String = "", $sortOrder: SortOrder = DESC, $pageLength: Int = 10, $startDate: String, $endDate: String, $categoryFilter: BooleanExp = {CONSTANT_VALUE: true}, $locationNameFilter: BooleanExp = {CONSTANT_VALUE: true}, $countryFilter: BooleanExp = {CONSTANT_VALUE: true}, $efTypeFilter: BooleanExp = {CONSTANT_VALUE: true}) {
  supplierSpecificEmissions: businessObjects(
    simpleFilter: {tenantId: $tenantId, type: OrderLine}
    cursorParams: {after: $cursorId, first: $pageLength, sort: {fieldPath: $sortBy, order: $sortOrder}}
    advancedFilter: {AND: [{EQUALS: [{SELECT: "order.orderType", type: STRING}, {VALUE: "INBOUND", type: STRING}]}, {LESS_THAN: [{SELECT: "plannedShipDate"}, {VALUE: $endDate}]}, {GREATER_THAN: [{SELECT: "plannedShipDate"}, {VALUE: $startDate}]}, $categoryFilter, $locationNameFilter, $countryFilter, $efTypeFilter]}
    hint: {viewId: "graph"}
  ) {
    pageInfo {
      hasNextPage
      endCursor
    }
    totalCount
    edges {
      object {
        ... on OrderLine {
          quantity
          quantityUnits
          orderLineIdentifier
          order {
            orderIdentifier
            vendor {
              organizationIdentifier
              id
            }
          }
          orderLineNumber
          id
          plannedShipDate
          requestedShipDate
          updateReceived
          product {
            value
            valueCurrency
            id
            partNumber
            name
          }
          shipToLocation {
            locationName
            country
          }
          shipFromInstructionLocation {
            locationIdentifier
            locationName
            id
          }
          pcfComplianceRecord {
            sourceType
            factor {
              provider {
                name
              }
            }
            score
          }
        }
      }
    }
  }
}

```

</details>

The updated query:

<details>

```

query supplierSpecificEmissions($tenantId: String, $sortBy: String = "updateReceived", $cursorId: String = "", $sortOrder: SortOrder = DESC, $pageLength: Int = 10, $startDate: String, $endDate: String, $categoryFilter: BooleanExp = {CONSTANT_VALUE: true}, $locationNameFilter: BooleanExp = {CONSTANT_VALUE: true}, $countryFilter: BooleanExp = {CONSTANT_VALUE: true}, $efTypeFilter: BooleanExp = {CONSTANT_VALUE: true}) {
  supplierSpecificEmissions: businessObjects(
    simpleFilter: {tenantId: $tenantId, type: OrderLine}
    cursorParams: {after: $cursorId, first: $pageLength, sort: {fieldPath: $sortBy, order: $sortOrder}}
    advancedFilter: {AND: [{EQUALS: [{SELECT: "order.orderType", type: STRING}, {VALUE: "INBOUND", type: STRING}]}, {LESS_THAN: [{SELECT: "plannedShipDate"}, {VALUE: $endDate}]}, {GREATER_THAN: [{SELECT: "plannedShipDate"}, {VALUE: $startDate}]}, $categoryFilter, $locationNameFilter, $countryFilter, $efTypeFilter]}
    hint: {viewId: "graph"}
  ) {
    pageInfo {
      hasNextPage
      endCursor
    }
    totalCount
    edges {
      object {
        ... on OrderLine {
          quantity
          quantityUnits
          orderLineIdentifier
          order {
            orderIdentifier
            vendor {
              organizationIdentifier
              id
            }
          }
          orderLineNumber
          id
          plannedShipDate
          requestedShipDate
          updateReceived
          product {
            category {
              name
            }
            value
            valueCurrency
            id
            partNumber
            name
          }
          shipToLocation {
            locationName
            country
          }
          shipFromInstructionLocation {
            locationIdentifier
            locationName
            id
          }
          pcfComplianceRecord {
            sourceType
            factor {
              provider {
                name
              }
            }
            score
          }
        }
      }
    }
  }
}

```

</details>

# Update transform to include new returned values


Current transformation:

<details>

```

{
	"errors": "{{ #? this.errors }}",
	"results": {
		"{{ #each this.data.supplierSpecificEmissions.edges }}": {
			"id": "{{ object.id }}",
			"locationId": "{{object.shipFromInstructionLocation.id}}",
			"orderIdentifier": "{{object.order.orderIdentifier}}",
			"orderId": "{{object.order.orderIdentifier}}",
			"orderLineNumber": "{{object.orderLineNumber}}",
			"productId": "{{object.product.partNumber}}",
			"productObjectId": "{{object.product.id}}",
			"productName": "{{object.product.name}}",
			"supplierId": "{{object.order.vendor.organizationIdentifier}}",
			"supplierObjectId": "{{object.order.vendor.id}}",
			"emissions": "{{(object.pcfComplianceRecord.score * object.quantity).toFixed(2)}}",
			"factorProvider": "{{object.pcfComplianceRecord.sourceType === 'Supplier' ? 'Supplier' : this.object.pcfComplianceRecord.factor.provider.name}}",
			"quantity": "{{(this.object.quantity>0?this.object.quantity.toString():'0') + ' ' + this.object.quantityUnits}}",
			"quantityUnits": "{{object.quantityUnits}}",
			"value": "{{(this.object.product.value>0?this.object.product.value.toString():'0') + ' ' + this.object.product.valueCurrency}}",
			"valueCurrency": "{{object.product.valueCurrency}}",
			"plannedShipDate": "{{object.plannedShipDate}}",
			"updatedDate": "{{object.updateReceived}}",
			"shipFromLocationId": "{{object.shipFromInstructionLocation.locationIdentifier}}",
			"shipFromLocation": "{{object.shipFromInstructionLocation}}"
		}
	},
	"pageInfo": "{{ this.data.supplierSpecificEmissions.pageInfo }}",
	"totalCount": "{{ this.data.supplierSpecificEmissions.totalCount }}"
}

```

</details>

Updated transform:


<details>

```

{
	"errors": "{{ #? this.errors }}",
	"results": {
		"{{ #each this.data.supplierSpecificEmissions.edges }}": {
			"id": "{{ object.id }}",
			"productCategoryName": "{{object.product.category.name}}", //added 
			"locationId": "{{object.shipFromInstructionLocation.id}}",
			"orderIdentifier": "{{object.order.orderIdentifier}}",
			"orderId": "{{object.order.orderIdentifier}}",
			"orderLineNumber": "{{object.orderLineNumber}}",
			"productId": "{{object.product.partNumber}}",
			"productObjectId": "{{object.product.id}}",
			"productName": "{{object.product.name}}",
			"supplierId": "{{object.order.vendor.organizationIdentifier}}",
			"supplierObjectId": "{{object.order.vendor.id}}",
			"emissions": "{{(object.pcfComplianceRecord.score * object.quantity).toFixed(2)}}",
			"factorProvider": "{{object.pcfComplianceRecord.sourceType === 'Supplier' ? 'Supplier' : this.object.pcfComplianceRecord.factor.provider.name}}",
			"quantity": "{{(this.object.quantity>0?this.object.quantity.toString():'0') + ' ' + this.object.quantityUnits}}",
			"quantityUnits": "{{object.quantityUnits}}",
			"value": "{{(this.object.product.value>0?this.object.product.value.toString():'0') + ' ' + this.object.product.valueCurrency}}",
			"valueCurrency": "{{object.product.valueCurrency}}",
			"plannedShipDate": "{{object.plannedShipDate}}",
			"updatedDate": "{{object.updateReceived}}",
			"shipFromLocationId": "{{object.shipFromInstructionLocation.locationIdentifier}}",
			"shipFromLocation": "{{object.shipFromInstructionLocation}}"
		}
	},
	"pageInfo": "{{ this.data.supplierSpecificEmissions.pageInfo }}",
	"totalCount": "{{ this.data.supplierSpecificEmissions.totalCount }}"
}

```

</details>

# Add column for display

Once the data is returned and included in the transform, a new column can be added by clicking “Add” next to “Columns” on the second tab on card builder. 


![Screenshot 2024-08-05 at 2 22 25 PM](https://media.github.ibm.com/user/110770/files/bd83b974-bc8b-4869-ab72-cca2a7c35acd)
![Screenshot 2024-08-05 at 2 27 42 PM](https://media.github.ibm.com/user/110770/files/503039f7-7208-4895-97a6-10fc7cf0c5e0)

The new column should be in the list and can be checked to be selected. 

![Screenshot 2024-08-05 at 2 27 58 PM](https://media.github.ibm.com/user/110770/files/bd876a10-bf09-4a8b-bfd3-26986366727f)
![Screenshot 2024-08-05 at 2 28 12 PM](https://media.github.ibm.com/user/110770/files/d0b59352-6145-448d-8184-8c711d90f7d6)
![Screenshot 2024-08-05 at 2 28 20 PM](https://media.github.ibm.com/user/110770/files/dbe68ad6-b38f-4b86-8def-4c2bac9d5ca1)

Once “Edit” is clicked, the name and type of column can be modified. 

![Screenshot 2024-08-05 at 2 28 27 PM](https://media.github.ibm.com/user/110770/files/ad54770d-1ac9-4243-9bc8-b41ec49fe904)


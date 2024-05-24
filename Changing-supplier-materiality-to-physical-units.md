The Envizi Supply Chain materiality page provides most views of supplier activity by spend.  Some companies may prefer to see this view by physical units such as mass instead.  This tutorial shows you how you can create a custom version of the Materiality tab based on weight instead of spend.

We will change the main 4 cards on the page, starting with the list view.

## Prerequisites

Weight must be present on the Product object as `product.measurement`.  If you are using a standard LightTree demo tenant, weight may not be in the data set and must be added.  This [LightTree product with weight CSV]( https://github.com/IBM/envizi-supply-chain/blob/main/tutorials/Changing%20supplier%20materiality%20to%20physical%20units/LightTree-product-with-measurements.csv) can be imported into to any LightTree demo tenant to enable the views below.


## 1. Copy the first card

1. Navigate to `Page builder`
2. Click on `Materiality`
3. Find the first card `Top 10 suppliers by amount spent`
4. Click the kebab (three dots)
5. Select `Create a copy`.  You should now be in the Card builder.

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/847308b1-f8ef-4a64-958c-14c399ac0a46)

## 2. Modify the card query from spend to weight

1. On the 2nd tab, select Query 1 ... `Edit`
2. Click on the `Code editor` tab, and `Prettify`
3. In the first query `aggregationParams`, change `product.value` to `product.measurement`
4. Make the same change in the second query

## 3. Modify the transform

1. Click on the `Transform` tab
2. In the transform section, make these changes:

From
```
"value": "{{ Intl.NumberFormat('en-US', { style: 'currency',currency: 'USD' , maximumFractionDigits:0 }).format(values[0].numValue)}}",
```

To
```
"value": "{{ values[0].numValue }}",
```

From
```
"value": "{{ Intl.NumberFormat('en-US', { style: 'currency',currency: 'usd' , maximumFractionDigits:0 }).format(this.data.topSuppliersByTotalSpend.aggregationResults.reduce(function(acc, val) { return acc + val.values[0].numValue; }, 0)) }}",
```

To 
```
"value": "{{ this.data.topSuppliersByTotalSpend.aggregationResults.reduce(function(acc, val) { return acc + val.values[0].numValue; }, 0) }}",
```

3. Verify the transform is working in `Transform result`
```
{
	"totalCount": 0,
	"results": [
		{
			"group": ".",
			"isTotal": true,
			"value": 0,
			"percentOfTotal": "0%"
		}
	],
	"organizationIdentifiers": [
		"NO_ID_MATCHES"
	]
}
```
4. Click `Done`

## 4. Modify the card query and transform from spend to weight

1. On the first tab, change the card name to "Top suppliers by weight"
2. On the second tab, change the 2nd column name to "Total weight"
3. Change the Template to `Number`
4. On the third tab, under `Header`, change the card title to `Top 10 suppliers by purchased weight`

## 5. Make a copy of the Materiality page

1. Navigate to `Page builder`
2. Click on `Materiality`
3. Click `Copy` in the upper right corner of the screen
4. Click `Create`.  Leave the name `Materiality copy` for now.

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/acb57cce-de90-4110-9fae-2b3913380792)

## 6. Insert the new card and remove the old

1. Locate the existing `Top 10 suppliers by amount spent` 
1. Click the kebab (three dot) icon and select `Delete`
1. Under `My cards`, find your new card `Top 10 suppliers by purchased weight`
1. Click the `+` button to add to the page
1. Click the kebab (three dot) icon and select `Move`
1. Use the arrow keys to place in correct position


## 7. Copy and modify the next 3 cards

1. Follow steps 1, 2, 3, 4, and 6 for the other 3 cards
2. Note - the bar charts may have additional attributes to change.  This is left as a learning exercise for you!

## 8. Replace the dashboard ??
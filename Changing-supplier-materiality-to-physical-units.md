The Envizi Supply Chain materiality page provides most views of supplier activity by spend.  Some companies may prefer to see this view by physical units such as mass instead.  This tutorial shows you how you can create a custom version of the Materiality tab based on weight instead of spend.

We will change the main 4 cards on the page, starting with the list view.

## Prerequisites

Weight must be present on the Product object as `product.measurement`.  If you are using a standard LightTree demo tenant, weight may not be in the data set and must be added.  This [LightTree product with weight CSV]( https://github.com/IBM/envizi-supply-chain/blob/main/tutorials/Changing%20supplier%20materiality%20to%20physical%20units/LightTree-product-with-measurements.csv) can be imported into to any LightTree demo tenant to enable the views below.


## 1. Make a copy of the card

1. Navigate to `Page builder`
2. Click on `Materiality`
3. Find the first card `Top 10 suppliers by amount spent`
4. Click the kebab (three dots)
5. Select `Create a copy`.  You should now be in the Card builder.

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/847308b1-f8ef-4a64-958c-14c399ac0a46)

## 2. Change the card title and columns

1. Select the first tab on the card editor.
2. Before making any changes, note that the card ID is `HIGHEST_SPEND_SUPPLIERS-copy`.
  - _If you are modifying additional cards later, it will be important to take note of the original card ID._
3. Change the card name to `Top suppliers by weight`
4. Set the card ID to `HIGHEST_SPEND_SUPPLIERS`
  - _Note: Here we are intentionally setting your new card ID to be the same as the default version which causes it to override the default._
5. On the second tab, change the 2nd column name to `Total weight`
6. Change the Template to `Number`
7. Change the 3rd column name to `Percent of all purchased weight`
8. On the third tab, under `Header`, change the card title to `Top 10 suppliers by purchased weight`
9. Change the description if desired.

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/751d99ca-0361-418b-9867-1d353d75db1c)

## 3. Modify the query and transform

1. On the 2nd tab, select Query 1 ... `Edit`
1. Click on the `Code editor` tab, and `Prettify`
1. In the first query `aggregationParams`, change `product.value` to `product.measurement`
1. Make the same change in the second query
1. Click on the `Transform` tab
1. In the transform section, make these changes:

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

7. Verify the transform is working in `Transform result`

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/0324ce39-547a-4081-bd9f-87e6a3e2d0c0)

8. Click `Done`
9. Click `Save`

## 4. Copy and modify the next 3 cards

1. Follow steps 1-3 for the other cards on the page
2. Note - other cards may have slightly different attributes to change.  This is left as a learning exercise for you!
3. Make any additional changes by navigating to `Card builder` -> `My cards`

## 5. Test
The Envizi Supply Chain materiality page provides most views of supplier activity by spend.  Some companies may prefer to see this view by physical units such as mass instead.  This tutorial shows you how you can create a custom version of the Materiality tab based on weight instead of spend.

We will change the main 5 cards on the page, starting with the list view.

## Prerequisites

Weight must be present on the Product object as `product.measurement`.  If you are using a standard LightTree demo tenant, weight may not be in the data set and must be added.  This [LightTree product with weight CSV]( https://github.com/IBM/envizi-supply-chain/blob/main/tutorials/Changing%20supplier%20materiality%20to%20physical%20units/LightTree-product-with-measurements.csv) can be imported into to any LightTree demo tenant to enable the views below.


## 1. Make a copy of the card

1. Navigate to `Page builder`
2. Click on `Materiality`
3. Find the first card `Top 10 suppliers by amount spent`
4. Click the kebab (three dots)
5. Select `Create a copy`.  You should now be in the Card builder.

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/847308b1-f8ef-4a64-958c-14c399ac0a46)

## 2. Set this card to override the default

Before making any changes, first save this card as an override to the default by following these steps:

1. Change the card ID from `HIGHEST_SPEND_SUPPLIERS-copy` to `HIGHEST_SPEND_SUPPLIERS`
1. Click `Save` and close the page by clicking `X`
1. Navigate to `Card builder`
1. Re-open the card you just saved

## 3. Customize the card title and columns

1. Change the card name to `Top suppliers by weight`
2. Change the description if desired.
3. On the second tab, change the 2nd column name to `Total weight (KG)`
4. Change the Template to `Number`
5. Change the 3rd column name to `Percent of overall total`
6. On the third tab, under `Header`, change the card title to `Top 10 suppliers by purchased weight`

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/751d99ca-0361-418b-9867-1d353d75db1c)

## 4. Modify the query and transform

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

8. Click `Done` and `Save`

## 5. Copy and modify the other cards on the dashboard

1. Follow steps 1-3 for the other cards on the page
2. Note - other cards may have slightly different attributes to change.  This is left as a learning exercise for you!
  - Tip: On the meter chart, the text "Total supplier spend" can only be changed in Edit Source
  - Tip: Transforms only need to be changed for the list views
3. Make any additional changes by navigating to `Card builder` -> `My cards`
4. If you make any mistakes and want to start over, just delete the card in Card builder and start over.

## 6. Test
![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/9b7d51f4-5d7e-4af5-b0e2-dd8340330d9a)



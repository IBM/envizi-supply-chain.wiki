The Envizi Supply Chain materiality page provides most views of supplier activity by spend.  Some companies may prefer to see this view by physical units such as mass instead.  This tutorial shows you how you can create a custom version of the Materiality tab based on weight instead of spend.

We will change these 4 cards starting with the list view.

## 1. Make a copy of the Materiality page

1. Navigate to `Page builder`
2. Click on `Materiality`
3. Click `Copy` in the upper right corner of the screen
4. Click `Create`.  Leave the name `Materiality copy` for now.

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/acb57cce-de90-4110-9fae-2b3913380792)

## 2. Copy the first card

1. Navigate to `Page builder`
2. Click on `Materiality`
3. Find the first card `Top 10 suppliers by amount spent`
4. Click the kebab (three dots)
5. Select `Create a copy`.  You should now be in the Card builder.

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/847308b1-f8ef-4a64-958c-14c399ac0a46)

## 3. Modify the card query from spend to weight

1. On the 2nd tab, select Query 1 ... `Edit`
2. Click on the `Code editor` tab, and `Prettify`
3. In the first query `aggregationParams`, change `product.value` to `product.measurement`
4. Make the same change in the second query

## 4. Modify the transform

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
"value": "{{ values[0].numValue }}",
```
4. Click `Done`


## 5. Modify the card query and transform from spend to weight

1. On the first tab, change the card name to "Top suppliers by weight"
2. On the second tab, change the 2nd column name to "Total weight"
3. On the third tab, under `Header`, change the card title to `Top 10 suppliers by purchased weight`

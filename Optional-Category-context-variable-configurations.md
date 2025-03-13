# Background

Refer to https://github.com/IBM/envizi-supply-chain/wiki/Configuring-for-scope-3-category-1--and-category-2

In order to distinguish between category 1 and category2, we can use one of 3 methods - filtering the data on Category L1 (Product.family.code), Purchasing organization (Order.buyer.organizationIdentifier) or Purchasing L1 (Order.buyer.category1.code). Any of these can be figured with the variables that are configured at the page level. 

# Requirement

The Envizi sync page has certain conditions/fields/values that should be configurable using page parameters. 

The following are the page parameters that are configured
1. **purchasingOrganizationFilter** : filter data on purchasing organization identifier
2. **categoryLevelOneFilter** : filter data on product family code
3. **purchasingLevelOneFilter** : filter data on purchasing organization category1 code
4. **accountNumberPrefix**: the account number prefix for the page (it will be prefixed on all exports for this page)


# Creating separate Summary pages

1. Go to "Page builder" on the left nav. 

2. Check the "Summary" page and click "Copy" on the top right.

![image](https://github.com/user-attachments/assets/4ff9f69f-a6cd-43f0-9e07-dfe331874e8f)
 
3. Give your page a name. For example "Summary - Purchasing organization". Give your page a description if necessary. 

4. Click "Create" in the top right corner. Then, configure your variables as per the below section in "Configuration". 

5. Now, enable your new pages by going to "Page builder" on the left nav. In the top right, click "Manage pages". 

6. While on "Manage pages", select "Emissions management" tab then switch to "All pages" on the top right. 

![image](https://github.com/user-attachments/assets/7b361683-d956-4381-9011-dfc6bbf5a41b)

7. You can uncheck the original Envizi sync ("Summary") page if you'd like and check the pages you've created to enable them. 

![image](https://github.com/user-attachments/assets/a7d5aee5-3a11-4c16-8617-e5aaafdcbf29)

8. Once checked, they should be enabled and you can go to the left navigation's panel "Emissions management" to see your new tabs show up there. 




# Configuration

## **purchasingOrganizationFilter**

> 1. Go to the page builder and click on configure
> ![image](https://github.com/user-attachments/assets/e98e04b6-0fae-4252-ab66-0274eeb7d321)


> 2. In the panel, scroll down till you find 'purchasingOrganizationFilter' and click on edit 
> ![image](https://github.com/user-attachments/assets/9f971f5e-b7f3-4209-8fc4-7fcddb3ed389)

> 3. Enter filter value for 'purchasingOrganizationFilter' and click on 'edit'
> ![image](https://github.com/user-attachments/assets/94f517cc-fb19-45bc-b195-da72749a11e6)

> 4. Verify entered value in the main panel and click on done
> ![image](https://github.com/user-attachments/assets/aee60946-b1a2-4d09-a84b-900c30777ccd)

> 5. Click on 'save' button on the right top end of page builder
> ![image](https://github.com/user-attachments/assets/c830ebb3-6e95-484e-8e91-2c11b90401f6)

> 6. Go to the main page (dashboard page) and reload the page. By doing so recent configurations changes will be applied to the page. 


## **categoryLevelOneFilter**

> 1. Go to the page builder and click on configure on the top right of the page
> ![image](https://github.com/user-attachments/assets/df8fbf3c-e4ba-42a2-85bb-1c1a31a266b4)

> 2. In the panel, scroll down till you find 'categoryLevelOneFilter' and click on edit 
> ![image](https://github.com/user-attachments/assets/47fc6172-0359-4dac-a715-77e920281610)

> 3. Enter filter value for 'categoryLevelOneFilter' and click on 'edit'
> ![image](https://github.com/user-attachments/assets/e2b301b6-1745-4dc0-9e24-b9429e3308e1)

> 4. Verify entered value in the main panel and click on done
> ![image](https://github.com/user-attachments/assets/773778c0-7425-4e58-8fe9-b52142a99051)

> 5. Click on 'save' button on the right top end of page builder
> ![image](https://github.com/user-attachments/assets/1479d61a-d773-47cf-a7b8-376266f1a802)

> 6. Go to the main page (dashboard page) and reload the page. By doing so recent configurations changes will be applied to the page. 


##  **purchasingLevelOneFilter**

> 1. Go to the page builder and click on configure on the top right of the page
> ![image](https://github.com/user-attachments/assets/843c6f9a-f65e-4719-b153-2978aa94acbf)


> 2. In the panel, scroll down till you find 'purchasingLevelOneFilter' and click on edit 
> ![image](https://github.com/user-attachments/assets/cfa4e646-04a9-476a-a1da-f1b0dcbf7cd3)


> 3. Enter filter value for 'purchasingLevelOneFilter' and click on 'edit'
>  ![image](https://github.com/user-attachments/assets/172fd080-3e4d-4947-9b54-4b8f297f0662)


> 4. Verify entered value in the main panel and click on done
>  ![image](https://github.com/user-attachments/assets/1d9d10e3-fcf9-454b-8130-af7b95ca569d)


> 5. Click on 'save' button on the right top end of page builder
>  ![image](https://github.com/user-attachments/assets/a35b8102-da6d-4eb4-9194-a58bff00a236)


>  6. Go to the main page (dashboard page) and reload the page. By doing so recent configurations changes will be applied to the page.


# FAQ

**Question: how do I set the variables back to empty (as in the original state)?**

To get a filter back to the original state, where no filter is applied for that area, you can take the following steps:

1. Go to "Page builder" in the left nav. 
2. Click on the name of the page you want to change context variables for. 
3. Click on </> in the top right corner (to the left of the gear icon). 
4. Scroll down to the bottom where `contextVariables` are set. Look for the one you want to set to the default state. For example, if I want to set `purchasingLevelOneFilter` to empty (so no filter is applied). I would set `contextVariables[7].testValue` to `""` like so:

```

    {
      "name": "contextVariables[7].testValue",
      "metaInformation": "contextOption",
      "values": [
        ""
      ]
    }

```

![image](https://github.com/user-attachments/assets/28cf4e6f-2073-4aeb-a913-5e202837cde6)



##  **accountNumberPrefix**

> 1. Go to the page builder and click on configure on the top right of the page
> ![image](https://github.com/user-attachments/assets/082ac713-e223-4a89-b926-4c93d6e0db9e)


> 2. In the panel, scroll down till you find 'accountNumberPrefix' and click on edit 
> ![image](https://github.com/user-attachments/assets/4551f1ea-c99a-46a9-8584-7ff5e15956b9)


> 3. Enter filter value for 'accountNumberPrefix' and click on 'edit'
> ![image](https://github.com/user-attachments/assets/dbd3d3a3-275c-4eca-b885-98342b0850ee)


> 4. Verify entered value in the main panel and click on done
> ![image](https://github.com/user-attachments/assets/b8768535-c3f1-4a61-b55d-5b17fdc4c3f5)


> 5. Click on 'save' button on the right top end of page builder
>  ![image](https://github.com/user-attachments/assets/9dc9fde1-c049-45e4-9124-e6884528af1f)


>  6. Go to the main page (dashboard page) and reload the page. By doing so recent configurations changes will be applied to the page.

# FAQ

**Question: how do I set the variables back to empty (as in the original state)?**

To get a filter back to the original state, where no filter is applied for that area, you can take the following steps:

1. Go to "Page builder" in the left nav. 
2. Click on the name of the page you want to change context variables for. 
3. Click on </> in the top right corner (to the left of the gear icon). 
4. Scroll down to the bottom where `contextVariables` are set. Look for the one you want to set to the default state. For example, if I want to set `purchasingLevelOneFilter` to empty (so no filter is applied). I would set `contextVariables[7].testValue` to `""` like so:

```

    {
      "name": "contextVariables[7].testValue",
      "metaInformation": "contextOption",
      "values": [
        ""
      ]
    }

```

![image](https://github.com/user-attachments/assets/219652d0-7822-44b5-b834-e8d2bda68091)

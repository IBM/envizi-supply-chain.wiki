Not using the standard 20351 / 20208 / 20207 which were set up for the 3.1 use case?

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/aa9e93a9-64e1-40a2-8419-acf1b211ad9b)

### Step 1: Create an override

In the tenant that you want to change account styles, navigate to:

https://www.app.ibm.com/envizisupplychain/appbuilder/pages?cuiURL=%2Fbuilders%2Fpages%2Fcards%2Fnew%3Faction%3Dcopy%26tabIndex%3Dfirst%26navigatedFrom%3Dbuilders%252Fpages%252Fpreview%26templateId%3DSUPPLIER_SPEND%26widgetDefinitionId%3DENVIZI_CARBON_SUMMARY_ORDER_LINES

Set the card name to: `Envizi carbon summary order lines override`

Set the card ID to `ENVIZI_CARBON_SUMMARY_ORDER_LINES`

Click ’Save”. You have now created an override in your tenant that you can change. At this point its functionally the same as the default version. If you decide you want to change to the default version, go to Card builder page and delete the `Envizi carbon summary order lines override` card – it will return to its default state.

### Step 2: Change the account styles

Click on the `</>` button next to the Save button to edit source.

Click the copy button: in the top right to copy the source – this allows you to edit in an editor like VSCode that is easier to use
Search for references to the account styles you want to override from the defaults and replace the values with the new ones.

```
20208 (Supplier-specific)
20207 (Spend-based)
20351 (Average data – not commonly used)
```

Copy your changes back into Edit Source and click Save.

You can do the same thing for the date selector to make it go back more than 2 years on the summary tab - follow these steps but replace with ENVIZI_CARBON_SUMMARY_ORDER_LINES with MONTH_SELECTOR

(https://www.app.ibm.com/envizisupplychain/appbuilder/pages?cuiURL=%2Fbuilders%2Fpages%2Fcards%2Fnew%3Faction%3Dcopy%26tabIndex%3Dfirst%26navigatedFrom%3Dbuilders%252Fpages%252Fpreview%26templateId%3DSUPPLIER_SPEND%26widgetDefinitionId%3DMONTH_SELECTOR)

The change I expect for that would be to increase the number of months here:





``` for(let i=1;i<=24;i++) ```
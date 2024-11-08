When suppliers are invited to your partner portal, they are provided with a default email message.  This email will automatically use the organization name, primary color, and portal URL that are defined in your TenantParameters.  However, you may further customize that email content as follows:

A user with the Builder role in your tenant can:
1) Navigate to the [Message Builder](https://www.app.ibm.com/envizi/appbuilder/emailMessageTemplates/list)
2) Select "Portal invite for scope 3.1" and then click "Copy"
3) Give your message a name and logical name (for your organizational purposes - not shared in the outgoing email)
4) Click the "Configure content" tab and change the _Message subject_ or _Message body_ as desired.  Changing message content may require the HTML source tab.  Note that values in double braces such as `{{payload.tenantParameters.brandInfo.organizationDisplayName}}` are evaluated to variables when the message is sent.  Additional variables CAN be passed in from the Notification rule but this is an advanced operation and not covered here.  Available variables are:
 - {{payload.tenantParameters.brandInfo.organizationDisplayName}}
 - {{payload.supplier.primaryContact.firstName}}
 - {{payload.tenantParameters.brandInfo.primaryColor}}
 - {{payload.tenantParameters.brandInfo.url}}
5) Hit save.
6) Navigate to the [Card Builder](https://www.app.ibm.com/envizi/appbuilder/cards/list)
7) Next the the New Card button, click the filter and under "Other card types" select "Button" and click "Apply filters"
<img width="511" alt="image" src="https://github.com/user-attachments/assets/c8de9c6a-baae-4236-8680-183cbf225e4c">

8) From the list select "Preview Button" and select "Create an override" from the overflow menu and click Continue
<img width="1277" alt="image" src="https://github.com/user-attachments/assets/1bdbfc30-d2cb-459b-9b65-70302b8fa2e5">

9) Next to the Save button, click the `</>` button to edit source
<img width="213" alt="image" src="https://github.com/user-attachments/assets/e5c2ff4b-38d9-4fe9-a21a-0988879312dc">

Scroll down to find `"resources[1].request.body"` and replace the text `portalInviteForScope31` with the logical name of the message you created above.

```
    {
      "name": "resources[1].request.body",
      "values": [
        "{ \"emailMessageTemplateLogicalName\": \"portalInviteForScope31\", \"notificationType\": \"email\", \"contacts\": [{\"firstName\": \"{{$root.viewData?.IBMMeta?.userFirstName}}\", \"lastName\": \"{{$root.viewData?.IBMMeta?.userLastName}}\", \"emailAddress\": \"{{$root.viewData?.IBMMeta?.userEmail}}\"}],  \"primaryBusinessObject\": [\"Organization\"], \"type\": \"notification\", \"tenantId\": \"{{tenantId}}\", \"name\": \"{{$root.viewData?.IBMMeta?.userFirstName}}\", \"additionalInfo\": [{\"name\":\"supplier.primaryContact.firstName\", \"value\":\"{{$root.viewData?.IBMMeta?.userFirstName}}\"}, {\"name\":\"supplier.primaryContact.lastName\", \"value\":\"{{$root.viewData?.IBMMeta?.userLastName}}\"}, {\"name\":\"tenantParameters.brandInfo.url\", \"value\":\"{{$requests[0].output.brandUrl}}\"}, {\"name\":\"tenantParameters.brandInfo.primaryColor\", \"value\":\"{{$requests[0].output.primaryColor}}\"}, {\"name\":\"tenantParameters.brandInfo.organizationDisplayName\", \"value\":\"{{$requests[0].output.orgDisplayName}}\"}, {\"name\":\"objectId\", \"value\":\"{{$requests[0].output.objectId}}\"}], \"specialRenderingMode\": \"DEFAULT\" }"
      ],
      "metaInformation": "resourceOption"
    },
```

10) Click the button to test your message... check your inbox to ensure the email renders as you expect.  Modify the message from the Message Builder as needed (in a different tab) and when happy Click "Save" to save your override.  Note that you can delete the override at any time to return to the default state.

11) Navigate to the [Rule Builder](https://www.app.ibm.com/envizi/appbuilder/rules/list)
12) Select "Send invite for scope 3.1" and then click "Copy"
13) Give your message a name and logical name
14) Click configure and scroll to the bottom, click the edit icon on the "Email" Actions.
15) Change the Message radio to select the message you created above.  Hit Done and then Save.
16) Activate the rule you just created and deactivate the "Send invite for scope 3.1" rule



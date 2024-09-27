Each supplier is represented by an `Organization` object, and each organization has a primary contact associated with it (a `Contact` object).  The primary contact is the contact that is registered to use the portal when you invite your supplier, and also sent a welcome email with a link to your portal.  Once logged in, this contact can choose to add colleagues within their organization if they want to delegate the responsibility of actually filling out the requests.

The following are steps to create or modify the contact.

1) Create a csv file with the following columns:

```
contactIdentifier	firstName	lastName	emailAddress	phoneNumber
```

Then, populate a row for each supplier contact you want to upload - `contactIdentifier` must be populated and unique for each

2) Create a csv file to associate the contact with the organization.  This only needs two columns:

```
organizationIdentifier	primaryContact.contactIdentifier
```

Then, populate a row for each organization you want to set the contact for.  The `organizationIdentifier` value must match the _Organization ID_ field as shown in the application (for example, in the _Organizations_ tab of the _Data explorer_).  The `primaryContact.contactIdentifier` must match the value in the `contactIdentifier` from the first spreadsheet.

3) From the _Job Manager_, click _New Job_.  Leave _Import data_ selected and click _Next_.  Click _Add file_ and choose the file from step 1.  In the _Object type_ field select _Contact_ and then click _Next_.  Click _Import_.

4) Repeat step 3 with the csv from step 2, this time selecting _Organization_ in the _Object type_ field.

5) After a few minutes, click _Job management_ again to refresh the page.  Ensure that both import jobs show as _Completed_.  If there are errors, click the job to find what the errors are.
The Envizi-SCI survey form for SBTi status is being released in Preview pending full availability of programs.  In the meantime, you can follow these simple instructions to enable a SBTi survey to be present in portal for custom POC and demo needs.

In technical terms, adding a new survey request to the portal is done by creating a record called a `supplierComplianceRequirement` and, in the case of SBTi or supplier emissions forms, associating it with a supplier.  The type of survey or form to be enabled is defined as the `complianceRecordType`, for example:

```
complianceRecordType = "PCF"
complianceRecordType = "Organization_Emissions"
complianceRecordType = "SBTi_Target"
```

In addition, we also need to set the status of the `supplierComplianceRequirement` to `Requested` and set the `creationDate` and `effectiveDate`.  The resulting CSV will look like this:

![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/7a9decb3-fdd9-4624-aef1-9cfe2beed305)

Here is the data in CSV form:
```
supplier.organizationIdentifier,complianceRecordType,status,creationDate,effectiveDate
Flexilux,SBTi_Target,Requested,2024-07-01T00:00:00Z,2024-07-01T00:00:00Z
```



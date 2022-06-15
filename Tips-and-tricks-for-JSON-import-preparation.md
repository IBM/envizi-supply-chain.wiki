If you need to quickly prepare a JSON from a CSV or XLS file, the following instructions may help you.

### 1. Prep a CSV file with these headers:

```
eventCode
tenantId
eventDetails/businessObject/type
eventDetails/businessObject/globalIdentifiers/0/name
eventDetails/businessObject/globalIdentifiers/0/value
eventDetails/businessObject/<attribute1>
eventDetails/businessObject/<attribute2>
...
eventDetails/businessObject/<attributen>
```

### 2. Fill in the first 5 columns as follows:

```
eventCode = "objectUpsertEvent"
tenantId = <<YOUR_TENANT_ID>>
eventDetails/businessObject/type = <<YOUR_OBJECT_TYPE>>
eventDetails/businessObject/globalIdentifiers/0/name = "sterlingSupplyChain.globalId"
eventDetails/businessObject/globalIdentifiers/0/value = <<an appropriate `globalIdentifier` for the data type>>
```

### 3. Add your attributes using the pattern `eventDetails/businessObject/<attribute1>`

### 4. Additional nested identifiers use a similar nomenclature.  Resulting file will look something like this:
![image](https://user-images.githubusercontent.com/91155826/173906047-a59bfa1c-fc4f-40bc-a22a-f024211290df.png)

### 5. Go to https://www.convertcsv.com/csv-to-json.htm

### 6. Select these options
![image](https://user-images.githubusercontent.com/91155826/173906119-299887c5-4850-4146-8ebf-fe1e3c0cba2d.png)

### 7. Convert

### 8. Upload to COS
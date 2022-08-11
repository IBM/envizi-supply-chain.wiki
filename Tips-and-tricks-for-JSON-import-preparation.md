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
eventDetails/businessObject/<attributeN>
```

### 2. Fill in the first 5 columns as follows:

```
eventCode = "objectUpsertEvent"
tenantId = <<YOUR_TENANT_ID>>
eventDetails/businessObject/type = <<YOUR_OBJECT_TYPE>>
eventDetails/businessObject/globalIdentifiers/0/name = "sterlingSupplyChain.globalId"
eventDetails/businessObject/globalIdentifiers/0/value = <<an appropriate `globalIdentifier` for the data type>>
```

### 3. Add your attributes 
Using the pattern `eventDetails/businessObject/<attribute1>`

### 4. Additional nested identifiers use a similar nomenclature as above

Resulting file will look something like this:

![image](https://user-images.githubusercontent.com/91155826/173906047-a59bfa1c-fc4f-40bc-a22a-f024211290df.png)

### 5. Go to https://www.convertcsv.com/csv-to-json.htm
Select these options under `Step 3: Choose output options (optional)`

![image](https://user-images.githubusercontent.com/91155826/173906119-299887c5-4850-4146-8ebf-fe1e3c0cba2d.png)

You probably also want to check this to suppress any empty values

![image](https://user-images.githubusercontent.com/91155826/173978737-6156f3c2-42fa-4c43-9ea9-9e4963f8b123.png)

### 6. Convert to json, save locally, and upload to COS
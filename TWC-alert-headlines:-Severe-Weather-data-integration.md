_As a supply chain risk manager, I need severe weather event data to evaluate whether my supply chain operation locations may be at risk of business continuty._

SCIS offers severe weather data as a pre-built optional suite connector which is powered by the Environmental Intelligence Suite alerts headlines service.  This data source provides severe weather from around the world such as fire, flooding, winter storms, and high wind -- 24 hours per day, 7 days per week. 

------
## Production customer instances
Select the `Suite overview` menu then click on the `Connectors` page

![image](https://user-images.githubusercontent.com/91155826/161436265-5e9afc41-e0e1-4f1f-b946-1b03105f936c.png)

Click "Learn more" then "Request setup" to send an email to the product team. (Note - this process will be automated in the future)

![image](https://user-images.githubusercontent.com/91155826/161436245-00ee76db-e30d-4cf7-8904-dd04aa531f0e.png)

------
## Demo and trial instances

### Step 1 - Request Severe Weather Events enablement

Contact the IBM SCIS team via slack via the internal channel `#scis-adopter-help` with a request register the Severe Weather Events key for your instance.  Please provide your `orgId`, `tenantId`, and an explanation of the demo or customer scenario.  The operations team will register the appropriate COS key to your organization.

### Step 2 - Register the Severe Weather Events import rule

Replace <<YOUR_TENANT_ID>> and <<YOUR_JWT>> to perform this API operation

```
curl--location--request POST 'https://api.ibm.com/infohub/run/metadata/api/v1/na/data/import/rules' \
--header 'x-ibm-client-id: infohub-<<YOUR_TENANT_ID>>' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <<YOUR_JWT>>' \
--data - raw '{
    "name": "SCIS severe weather connector",
    "tenantId": "<<YOUR_TENANT_ID>>",
    "validateTenantIds": "false",
    "instructions":
    {
        "source":
        {
            "sourceType": "COS",
            "COS":
            {
                "bucketName": "weather-connector-pr",
                "prefixName": "severe_weather/",
                "endpoint": "s3.private.us.cloud-object-storage.appdomain.cloud",
                "instanceId": "crn:v1:bluemix:public:cloud-object-storage:global:a/69a92444d0c448d994ceb2f517b2fd39:7f9f9642-108c-4e01-91a5-44e70172866c::",
                "bucketRegion": "us-geo",
                "secretName": "scis_weather_secret",
                "isPublicUrl": "false"
            }
        },
        "routeTo":
        {
            "destinationType": "streamingIngest",
            "streamingIngest":
            {
                "priority": "1"
            }
        }
    }
}
```

### Step 3 - Verify data is loading

Using the [SCIS job manager](https://www.supply-chain.ibm.com/supply-chain-intelligence/datamanager/jobmanager/list) ensure that data is being loaded successfully.  Note - it is normal at this time for three (3) header rows to fail import.

### Step 4 - Implement user interface(s) for your users to see and use weather data

- Browse weather data by implementing the [Severe Weather Events](https://github.com/IBM/intelligence-suite-supply-chain-solutions/wiki/Severe-weather-events) dashboard
- Correlate weather to supply chain risk using the [Inventory at risk due to fire and flood](https://github.com/IBM/intelligence-suite-supply-chain-solutions/wiki/Inventory-at-risk-due-to-fire-and-flood) dashboard
- Create your own solutions and contribute them to our [Supply Chain Solutions](https://github.com/IBM/intelligence-suite-supply-chain-solutions/wiki) showcase

### Step 5. Test on https://www.supply-chain.ibm.com/
![image](https://user-images.githubusercontent.com/91155826/161435625-faa9335e-427e-4407-a035-f277e462b13b.png)
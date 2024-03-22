Instructions for a implementation Admin (Services, POC owner, Business partner) to configure Envizi-SCI to be able to send aggregated, location based spend and supplier data to an Envizi instance.

## Prerequisites
1. Envizi environment is provisioned with product ‘Supply Chain Intelligence’ (enabling account styles and SCI quick link button).  These steps should be done by default during provisioning.
1. Envizi-SCI environment is provisioned with location-based summary tab, properly configured export button, and parameters for Organization ID and Organization Name. These steps should happen by default during provisioning). 
1. You have administrator access to both systems.

## Steps

### 1. Create S3 data service (Envizi)
- [Create Pipeline in Envizi](https://knowledgebase.envizi.com/home/data-flow-automation-examples-ai-assist-and-sci)
- [Create Data Service in Envizi](https://knowledgebase.envizi.com/home/data-flow-automation-examples-ai-assist-and-sci)
- [Capture S3 instance details](https://knowledgebase.envizi.com/home/provisioning-amazon-s3-cloud-storage-service-owned)
  - Record the Bucket region, Bucket name, Folder name, Access Key, Secret Access Key

### 2. Define the S3 integration (Envizi-SCI)
- Navigate to **Data Management → Cloud storage**
- Click **Add storage bucket**
  - Name = Envizi bucket
  - Select Type = **Amazon Cloud Object Storage (AWS-S3)**
- Click Configure
  - Bucket region = Bucket region from step 2
  - Bucket name = Bucket name from step 2
  - Select Bucket location endpoint = https://s3.amazonaws.com
  - Bucket access key Id = Access Key from step 2
  - Default file location = Folder name from step 2
  - Click on **Click here to upload or update an API key**
    - API key name = "<organization name> SCI S3 SCI key"
    - API key = Secret Access Key from above
    - Click **Save**
  - API key name = "<organization name> SCI S3 key"
  - Click **Save**

### 3. Configure and export locations (Envizi)

Configure Envizi Locations per client requirement ensuring they define a unique Location Reference as this will be used by SCI for location identification.  Create the ‘Extract for Locations’ report.

### 4. Configure location mapping (Envizi-SCI)

Location identifiers may be different in Envizi-SCI and Envizi.  Locations must be mapping by loading a CSV into Envizi-SCI.  Location mapping must be done before exporting data to Envizi.  

- **Prepare a CSV file with two columns** 
  - locationIdentifier = list of all Envizi-SCI location identifiers
  - secondaryIdentifier = corresponding Envizi location references
  - See a [sample location mapping CSV file](https://raw.githubusercontent.com/IBM/envizi-supply-chain/main/Location_ID_Mapping.csv)
- Navigate to **Job Management** → **New Job** → **Import Data** → click **Next**
  - Click **Add file**
  - Choose your CSV from your computer
  - Object type = Location
  - Click **Next**


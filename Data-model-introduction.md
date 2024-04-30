**<DRAFT - incomplete>**

Envizi Supply Chain Intelligence is built on an IBM operational data processing system that uses a structured, normalized, canonical data model.  Envizi-SCI is a self-configuring system based on this canonical data model -- which means that when data is ingested in the correct formats, the user experiences and operational flows become available.  Envizi-SCI is also stream-processing based, which means that data is continuously ingested and made available.

Envizi-SCI contains many admin-accessible utilities for browsing the schema, viewing samples, and more in the [Data management](https://www.app.ibm.com/envizisupplychain/manager/datamanager/home) section of the application.  This guide will help you as an administrator of the system to understand the structure of the data model and give you insight into how to best structure your data to populate all functionality.  Please refer to the [Envizi-SCI Data Model](https://github.com/IBM/envizi-supply-chain/raw/main/Envizi-SCI%20Data%20Dictionary.xlsx) for more detailed information.

## 1. Master and Order data schema
![image](https://github.com/IBM/envizi-supply-chain/assets/91155826/03f0738a-db04-4110-8704-c36cfb8777d7)

This partial data model shows the most important normalized files in the model.  Organization, Product, Location, and Catalog are master data which typically do not update often.  Order and Orderline data are transactional records which can be sent into Envizi-SCI either periodically or on a regular basis.  Note that there are many fields available in the model, but the partial relationship diagram above shows only the important subset of data.  For more guidance on the required, recommended, and optional attributes please see the [Envizi-SCI Data Model](https://github.com/IBM/envizi-supply-chain/raw/main/Envizi-SCI%20Data%20Dictionary.xlsx).

You will note that each object type has a set of field marked as identifiers.  When loading data into the system in CSV form. it is critical to select values for these identifier fields which define unique records.  During ingest processing, identifiers are reconciled between objects, effectively creating joins.
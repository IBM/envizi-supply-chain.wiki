## Objectve

Within an existing Envizi-SCI custom demo tenant, you would like to add a new supplier and products purchased from that supplier in order to demonstrate the use of supplier portal to capture product PCF.  In addition, let's look at what an export of that data could look like for the purposes of data exchange automation.

## Steps

### 1. Prepare new data to be ingested

See this zip of CSV files that were created and used for this example:  

- Organization - only one row needed to define the new supplier
- Product - defined 112 new products from this supplier, with appropriate names and descriptions
- ProductSupplier - this file defines the supplier part number for the products (each product may have multiple suppliers)
- Catalog - created four new product categories, Capacitors, Filters, Inductors, and Thermistors.  In this file I associated all four new product categories to the EORA `factorCode` = `Computer and electronic products` to pick up default spend-based factors
- Contact - one record to define the name and email address to be used in the invitation email (use your own email address here so you will get the portal invite)
- Location - one record to define the ship-from location for the new supplier
- Order - created several hundred sample orders from the supplier over the year.  Defined the supplier and ship-from and ship-to locations in the Order record.
- OrderLine 1H and 2H - associated one OrderLine to each Order for the first 6 months of the year.  Referenced the 112 products with randomized quantities to show a variable amount of purchases over the year

Orderline 1H will be loaded first (before PCFs), which will cause the carbon calculations to use default spend-based factors.  After we fill out some supplier PCF forms, we can then load the 2H OrderLine data to cause carbon calculations to use the PCF data for the second half of the year.

### 2. Load all data (except 2H OrderLines) using Job manager

![Screenshot 2024-04-16 173927](https://github.com/IBM/envizi-supply-chain/assets/91155826/60a87744-f9c3-4b4b-906c-09efc86fbafa)

### 3. Check results

Monterro is now our second largest supplier, which is nice to demo:
![Screenshot 2024-04-16 182032](https://github.com/IBM/envizi-supply-chain/assets/91155826/5d78253b-e0d5-46f5-b681-9c048baf484e)

We can see our four new categories loaded fine:
![Screenshot 2024-04-16 182105](https://github.com/IBM/envizi-supply-chain/assets/91155826/8cc5a8aa-4343-42f1-8744-1bca0d02f7af)

### 3. Mark products as material

Go to the Monterro details page and click "Mark as material" to prioritized the first 20 products for data capture
![Screenshot 2024-04-16 182127](https://github.com/IBM/envizi-supply-chain/assets/91155826/1e7529a0-b4d3-483d-b762-395a45f0904c)

### 4. Invite the supplier to the portal

Go to the work queue for suppliers prioritized, and click the "Send PCF requests" button in the appropriate resolution
![Screenshot 2024-04-16 182329](https://github.com/IBM/envizi-supply-chain/assets/91155826/6cc5c9cc-5321-4b6b-ac5e-5a6e73db1e57)

### 5. Check your email for the invitation

Click on the button to log into the portal
![Screenshot 2024-04-16 184857](https://github.com/IBM/envizi-supply-chain/assets/91155826/f79646dd-92e6-435c-82f3-96ee9108206d)

### 6. Log into portal
![Screenshot 2024-04-16 201132](https://github.com/IBM/envizi-supply-chain/assets/91155826/ab89ed0f-b0b2-43ea-bc0e-196c5ee6269b)

### 7. 






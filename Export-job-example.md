_As an Envizi-SCI user, I want to perform a one-time export of data out of the system to a CSV_

While we have plans for a more full-featured export management user interface, our product currently provides a limited Export Job interface to schedule one-time exports of any data in the system.  This brief tutorial will show you how to create an export on-demand, and how to download the file.

The use case shown here is "I want an export of all products with approved PCFs"

Prerequisite:  You must be an administrator of your system with access to Job Management.

1. Navigate to `Job management`

2. Click on "New Job"

![image](https://github.com/user-attachments/assets/b71fc546-5ab9-46d9-bfba-abbf424a1e9f)

3. Select "Export data"

![image](https://github.com/user-attachments/assets/756ce48a-6e65-455d-96c9-6a7a337ad10c)

4. In `Export query` set the criteria

- Click `Create new`
- Set the `Primary data object` = `ComplianceRecord`
- In the first `Criteria editor` row set `complianceRecordType` to `Equals` `PCF`
- In the second `Criteria editor` row set `status` to `Equals` `APPROVED`

![image](https://github.com/user-attachments/assets/f61a7d6b-aff7-46c7-bc2c-38d1bd8949fe)

5. In `Export query` select the `Result settings` tab select the following attributes

![image](https://github.com/user-attachments/assets/2d57aefc-ede9-469a-808f-830d3d0dce11)

6. In the "Destination and format" tab, set a file name

7. In the "Destination and format" tab, you can choose to rename attributes to more user-friendly terms

![image](https://github.com/user-attachments/assets/8952f2f5-28f0-42c3-8ab7-3f0566f6e247)

8. In the last step, validate the content and click "Export"

![image](https://github.com/user-attachments/assets/20fcfaf9-0889-4f79-9618-a523910f2d44)

9. Navigate back to Job manager to download your file.

![image](https://github.com/user-attachments/assets/0620162b-9b7a-4fc4-9a4a-0fe88de308a3)





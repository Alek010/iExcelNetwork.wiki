# Basic Network

The basic table contains two columns, From and To, which represent network nodes. Each row in the table corresponds to a link or edge between two nodes. The direction of the link goes from the node in the From column to the node in the To column. Column names may be written in either uppercase or lowercase.

1. Create table with columns From-To and select range.

![image](https://github.com/user-attachments/assets/1e5e7eef-96c7-47e9-b950-79858a13fe94)

2. Select table range.

![image](https://github.com/user-attachments/assets/4a2df9f3-517c-4c1a-b123-248f6d7c0f67)

3. When range is selected press Select Range button.

![image](https://github.com/user-attachments/assets/50720017-dabf-4813-a55c-b62e4e35ee92)

4. After press Build Network button.

![image](https://github.com/user-attachments/assets/70ac958c-311c-48a4-8e92-0d00e098ee2c)

5. Network visualization will opens in a generated HTML file.

![image](https://github.com/user-attachments/assets/4518f0fb-e6c8-4e32-a3d4-086bab4bdac0)

6. Duplicate rows are aggregated by summing their occurrences. For instance, the A–B link appears twice, resulting in a value of 2.

7. By default, the file is saved in your machine's temporary folder with the name VisjsNetwork.html.

## Basic Network Data Table
To avoid manually typing the columns, you can use predefined data tables with the correct structure.

1. Click on the Data Tables button to display a dropdown list. This list shows all available combinations of table structures that can be used to build a network.

![image](https://github.com/user-attachments/assets/0523d876-c948-4238-a132-e7149d5d8f3d)

2. Select "From-To Table," and a window will pop up asking where to place the table. Additionally, clicking the "Data Tables" button will, by default, generate the From-To Table.

![image](https://github.com/user-attachments/assets/4763506f-19a3-4bbf-909e-956c027e3f86)

3. Press OK and Excel table will be generated with columns From and To.

![image](https://github.com/user-attachments/assets/2362291f-3e78-457c-ab28-da9f7c6f2b9c)

## Output folder and generated network file name

Define the location of the output folder and the HTML file name for the generated network visualization.

1. Set output folder by pressing _Output Folder_ button.

![image](https://github.com/user-attachments/assets/d8abefd9-c8d2-4a57-9f98-1b60457d40d6)

2.Set the network HTML file name by selecting Network File Name in the Network Settings.

![image](https://github.com/user-attachments/assets/6c365d12-3472-40dd-a200-059ec34d7f2f)

3. If you set a new output folder and file name, the configuration will be saved, and these settings will persist the next time you open Excel.

## Ensuring HTML File Data Integrity.

A TXT file containing the SHA-256 hash of the HTML content will be generated alongside the HTML file to verify its integrity. This TXT file will be saved in the specified output folder and will share the same name as the HTML file.

![image](https://github.com/user-attachments/assets/f446eb31-8814-481c-8184-419513bbb913)

The TXT file will contain information about the iExcelNetwork version, the network file name, the SHA-256 hash, and about project.

![image](https://github.com/user-attachments/assets/035d8d69-e602-47d9-8b4c-f254d201ddca)

# Basic Network with Count column

![image](https://github.com/user-attachments/assets/57e5cb05-bc19-49a9-9d54-9bacdcad1b8a)

1. Let's paste the same data from the Basic Network and assign values to the Count column. ***Count column accepts only integers!***

![image](https://github.com/user-attachments/assets/22239f6d-ac57-4147-9f22-6141f9f32e15)

2. This will produce the following network:

![image](https://github.com/user-attachments/assets/608d170d-ca47-48a7-b6ef-8d32a1274845)

3. You can observe that Count column values were summed in the case of duplicated rows.

# Basic Network with Link Confirmation

A Basic Network has _Link is Confirmed_ column with dropdown values TRUE and FALSE.

![image](https://github.com/user-attachments/assets/7820ffb4-9680-42c8-9eb3-b9a104eba1a3)

1. Let's paste the same data from the Basic Network and assign values to the _Link Is Confirmed_ column.

![image](https://github.com/user-attachments/assets/5e622f9e-39c9-4da7-ac82-b77e7fa7d767)

2. This will generate a network where dashed links represent unconfirmed connections.

![image](https://github.com/user-attachments/assets/fefe0c9f-a8e7-49b1-86cb-59dda72e2625)

3. Please note that you will get error if duplicated rows has different values of _Link Is Confirmed_ column.

![image](https://github.com/user-attachments/assets/f3355541-0c9c-483f-97bd-7c00d2716f84)



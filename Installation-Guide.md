### Step 1
Once you provide us with your Dynamics 365 organization id, we'll provide the links where to find the installation package. You can find the organization id in the Settings, Customizations, Developer Resources in Dynamics:

![image](https://user-images.githubusercontent.com/54570193/158003190-6e7e42b7-6753-48a8-91e5-09b592118fa0.png)

### Step 2
Edit the provided CLI script with your organization-specific information and the parameters provided by **Donostek LLC**. Note: These parameters will **only** work for your organization. Refer to the attached readme.txt for further instructions.
### Step 3
On your Azure portal (portal.azure.com), open the PowerShell console.
![image](https://user-images.githubusercontent.com/54570193/157162933-400da6e9-57b7-4457-8bee-57d93b9abede.png)
### Step 4
Upload the files with extensions ps1 and zip from the folders Installation Scripts and ZipFiles respectively.
### Step 5
Run the provided PowerShell script (./DScheduler_All_Functions.ps1)

The installation process should take about 10 minutes. Don't exit your PowerShell console until you see this on the screen:
![image](https://user-images.githubusercontent.com/54570193/157814397-40858537-03d7-444b-a60b-bdd008673ab8.png)
### Step 6
In Dynamics 365 while logged in as a **System Administrator**, import the 4 provided solutions in the following order: 
1. HoudiniMetaData_Managed.zip
1. TimePickerPCF_1_0_0_7_managed.zip
1. WokflowSchedulerBase_1_0_21_managed.zip
1. WorkflowSchedulerWebhook_1_0_2_managed.zip
### Step 7
Use the plugin registration tool or XrmToolbox to customize the webhook. Make sure you log in as a System Administrator.
First, get the URL for the Azure function named **WorkflowScheduler**
![image](https://user-images.githubusercontent.com/54570193/157998302-805a086e-3662-4da1-a6db-2b0e7fad1e49.png)

Open the plugin named **DScheduler WebHook**, then edit the URL and Key Values. Remember, the previous step will provide a URL using the following format:

`https://<Your Company Name>workflowscheduler.azurewebsites.net/api/WorkflowScheduler`?code=`<Key Value>`

We just need to paste the highlighted parts in the corresponding boxes.

![image](https://user-images.githubusercontent.com/54570193/157998537-89ad555d-5cc2-441a-b900-2253ac7b523e.png)

After the webhook info has been entered, we need to create two steps, one for the **create event** and the other for the **update event**. Please review the following images for guidance:

![image](https://user-images.githubusercontent.com/54570193/157999648-7a224a03-da9b-41a5-87b5-0b72c6948362.png)

![image](https://user-images.githubusercontent.com/54570193/157999667-571eafeb-235f-49d8-b055-3654d28415f8.png)

![image](https://user-images.githubusercontent.com/54570193/157999676-c16d958b-d7f8-42a3-aeb9-1d3cdbf1524a.png)


### Step 8
While in Dynamics 365, make sure that you add the entity **WorkflowScheduler** to your MDA of choice and/or sitemap.




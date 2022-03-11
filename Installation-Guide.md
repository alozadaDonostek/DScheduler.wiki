### Step 1
Once you provide us with your Dynamics 365 organization id, we'll provide the links where to find the installation package.
### Step 2
Edit the provided CLI script with your organization-specific information and the parameters provided by Donostek LLC. Note: These parameters will only work for your organization. Refer to the attached readme.txt for further instructions.
### Step 3
On your Azure portal (portal.azure.com), open the PowerShell console.
![image](https://user-images.githubusercontent.com/54570193/157162933-400da6e9-57b7-4457-8bee-57d93b9abede.png)
### Step 4
Upload the files with extensions ps1 and zip from the folders Installation Scripts and ZipFiles respectively.
### Step 5
Run the provided PowerShell script (./DScheduler_All_Functions.ps1)
### Step 6
The installation process should take about 10 minutes. Don't exit your PowerShell console until you see this in the screen:
![image](https://user-images.githubusercontent.com/54570193/157814397-40858537-03d7-444b-a60b-bdd008673ab8.png)
### Step 7
In Dynamics 365 while logged in as a System Administrator, import the 4 provided solutions in the following order: 
1. HoudiniMetaData_Managed.zip
1. TimePickerPCF_1_0_0_7_managed.zip
1. WokflowSchedulerBase_1_0_19_managed.zip
1. WorkflowSchedulerWebhook_1_0_2_managed.zip
### Step 8
Use the plugin registration tool or XrmToolbox to customize the webhook. Make sure you login as a System Administrator.
First, get the URL for the Azure function named **WorkflowScheduler**

Open the plugin named **DScheduler WebHook**, then edit the URL and Key Values:

### Step 9
While in Dynamics 365, make sure that you add the entity **WorkflowScheduler** to your MDA of choice.




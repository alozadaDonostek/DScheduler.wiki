### Step 1
Once you provide us with your Dynamics 365 organization ID, we'll enable your organization with the appropriate license and also provide you with a few values specific to your organization for the CLI script to become operational. You can find the **organization ID** by following these steps:
* Open an instance of powerapps (https://make.powerapps.com/)
* Select the environment where you are installing DScheduler on
* Click on the gear icon and select **Session details**
* In the popup dialog that appears, copy **Organization ID**

![GetOrgId](https://github.com/user-attachments/assets/923623a3-318b-4d85-b539-1fad0b33c8ed)

### Step 2
Edit the installation CLI script (File name: DScheduler_All_Functions.ps1 available here: https://github.com/alozadaDonostek/DScheduler/tree/main/Installation%20Scripts) with your organization-specific information and the parameters provided by **Donostek LLC**. Note: These parameters will **only** work for your organization. You will also need to download all files in the ZIP folder to your local machine.
### Step 3
On your Azure portal (portal.azure.com), open the PowerShell console.
![image](https://user-images.githubusercontent.com/54570193/157162933-400da6e9-57b7-4457-8bee-57d93b9abede.png)
### Step 4
Upload the edited installation script (DScheduler_All_Functions.ps1) and Zip files.
### Step 5
Run the provided PowerShell script using this syntax: ./DScheduler_All_Functions.ps1

The installation process should take about 10 minutes. Don't exit your PowerShell console until you see this on the screen:
![image](https://user-images.githubusercontent.com/54570193/157814397-40858537-03d7-444b-a60b-bdd008673ab8.png)
### Step 6
In Dynamics 365 while logged in as a **System Administrator**, import the 4 provided solutions in the following order: 
1. HoudiniMetaData_Managed.zip
1. TimePickerPCF_1_0_0_7_managed.zip
1. WokflowSchedulerBase_1_0_22_managed.zip

### Step 7
Use the plugin registration tool or XrmToolbox to customize the WorkflowScheduler plugin. Make sure you log in as a System Administrator.
First, get the URL for the Azure function named **WorkflowScheduler**
![image](https://user-images.githubusercontent.com/54570193/157998302-805a086e-3662-4da1-a6db-2b0e7fad1e49.png)

Open the plugin named **WorkflowScheduler**, then add the URL for Azure Function **WorkflowScheduler** to the 'Secure Configuration' of the Post-Operation Create and Post-Operation Update steps. Remember, the previous step will provide a URL using the following format:

`https://<Your Company Name>workflowscheduler.azurewebsites.net/api/WorkflowScheduler`?code=`<Key Value>`

![image](https://github.com/alozadaDonostek/DScheduler/assets/54570193/f852a94a-ee7b-4149-92f1-c41232d84c56)


### Step 8
While in Dynamics 365, make sure that you add the entity **WorkflowScheduler** to your MDA of choice and/or sitemap.

### Step 9
Finally, you need to modify the environment variable named **Connection String** on two Azure functions that end in "WorkflowProcessor" and "WorkflowExecutor". The value you need to replace is the connection string to access your instance of Dynamics 365, since **Donostek LLC** does not keep or need access to your Dynamics 365. The format for this string is as follows:  _AuthType=ClientSecret;Url=https://yourorg.crm.dynamics.com;ClientId=your-client-id;ClientSecret=your-client-secret_



DScheduler © is a powerful tool that enables you to schedule both classic Dynamics 365 workflows and Microsoft PowerApps Flows with ease. Classic workflows are always related to an entity record, while Flows can either be associated with a record or stand-alone. With DScheduler ©, you can easily configure and monitor your schedules with just a few clicks. Here are some specific details on how to get started with configuring and monitoring your schedules using DScheduler ©.
## Classic Workflows
Here are the steps to schedule a classic workflow:
1.	Select **Classic Workflow** from the Mode dropdown

![Mode](https://user-images.githubusercontent.com/54570193/236708850-1bcffb54-9009-48c8-abf0-034dfb386b2d.PNG)

2.	Pick the entity associated with your workflow 

 ![Entity](https://user-images.githubusercontent.com/54570193/236708866-f849ee55-26e0-4daa-ac0c-d72745b96fda.PNG)

3.	The warnings that appear after you select an entity are normal. They will disappear when you fill out the referred boxes
 
![NormalWarning](https://user-images.githubusercontent.com/54570193/236708918-353eddca-2867-41e7-b13c-5a10ed378f3b.PNG)

4.	Select the view that filters the records that you want to execute your workflow on

![Views](https://user-images.githubusercontent.com/54570193/236708939-286d8773-c350-4589-89ee-5624f6b26370.PNG) 

5.	Choose the workflow to schedule. Notice that only the workflows associated with the selected entity will be displayed

![Workflow](https://user-images.githubusercontent.com/54570193/236708991-e3bc7810-bf89-40f4-a284-f676261bfdb2.PNG)
 
6.	Select the frequency at which you want your workflow to execute
 
![Frequency](https://user-images.githubusercontent.com/54570193/236709005-52591a3d-ead9-456b-aa92-c79754007234.PNG)

7.	The field **Frequency Multiplier** is an optional one. It defaults to 1; however, if you need a different frequency, you can select an integer value greater than 1. For example, in the following image, your workflow would run every 6 hours

![Multiplier](https://user-images.githubusercontent.com/54570193/236738321-30e22e80-cc60-47fc-b3ed-e93a1101a0c0.png)
 
8.	The next two optional fields will tell DScheduler © to run only during a range of hours during the day, for example, office hours

![StartHour](https://user-images.githubusercontent.com/54570193/236709058-73e51ad9-ec0d-4770-8ef8-9a72ceadca06.PNG)
![EndHour](https://user-images.githubusercontent.com/54570193/236709059-118d5dc9-71cb-498f-8b92-7e49da8cee8d.PNG)
 
9.	The **Exclude Holidays** field will work in conjunction with Dynamics 365 Business Closures’ calendar. If you have configured for example the list of holidays for your business, and you select **Yes** in this field, then your workflow will not run on any of the configured holidays and weekends
 
![NoHolidays](https://user-images.githubusercontent.com/54570193/236709092-da83ee3c-aec2-4952-a740-318477802d4e.PNG)

10.	The Next Execution field indicates when will your workflow run next. Make sure that on the creation of your schedule, you select a timestamp in the future (a minimum of 5 minutes lead time is recommended). This field will automatically be updated with every execution. 
To recap, after all the select fields in this example, the workflow **TEST ORDER** will run for all **Orders** found in the view **Non Cancelled Orders**, every hour, every weekday from 8:00 AM to 6:00 PM
 
![Timestamp](https://user-images.githubusercontent.com/54570193/236709118-61089ac5-5f7b-430e-a15a-d72ed7c4dddb.PNG)

11.	Finally, the last 2 optional fields **Valid From** and **Valid Until** will allow you to determine a time range when DScheduler © will run your workflow. If left empty, the workflows will always run at the configured time. On the other hand, if you enter a time range, DScheduler © won’t run your workflow outside that range. This is particularly useful if you want to **retire** a schedule but want to keep it for historical purposes

 
![ValidityRange](https://user-images.githubusercontent.com/54570193/236709135-54282a74-ebfb-4f3b-a747-22adb714a639.PNG)

## Unbound Modern Flows
When you select Unbound Modern Flow, you have fewer options to fill out
 
![UnboundFlowSelection](https://user-images.githubusercontent.com/54570193/236709149-7c75e08a-9777-40e4-ac88-18e3f3785788.PNG)

Besides the mandatory name, you must be aware that DSCheduler © has some requirements for your flows. First that they are triggered via HTTP request and they carry an empty payload. Notice that your flow must be included in a solution so that Dynamics 365 can see it.
 
![SampleUnboundFlow](https://user-images.githubusercontent.com/54570193/236739495-7883a2d8-ac47-4fce-8f70-35ea7b2e12c9.PNG)

On the Workflow Scheduler form, you will need to search for your flow by filtering only **Active Modern Flows** (under Advanced Lookup):
 
![ModernFlowFilter](https://user-images.githubusercontent.com/54570193/236709173-434c6e00-730b-432c-8e3e-558dc844fed4.PNG)

Once your flow has been selected, you will need to copy and paste the flow’s URL onto the field **Flow URL**:
 
![UnboundedFlow](https://user-images.githubusercontent.com/54570193/236740915-f5a28343-84e3-4126-9089-7507148ef38d.PNG)

The configuration steps after you select the **Flow URL** are identical to those for **Classic Workflows**.
## Bound Modern Flow
When you select Bound Modern Flow you will have to select an entity and a view similar to that of Classic Workflows. In this case, the selected flow will run once per record matched in the selected view. Your flow again will need to be triggered via HTTP request and the payload will need to include the logical name of the primary key for the selected entity. In the following example, your unbound flow runs for Leads:

![BoundFlow](https://user-images.githubusercontent.com/54570193/236739802-638dc2f9-df29-4e32-8c3c-5612a73672ba.PNG)
 
In Dynamics 365, your schedule should look somewhat like this:
 
![oundFlow](https://user-images.githubusercontent.com/54570193/236709237-52df4c7a-c550-4e80-87a6-fd2d35896c90.PNG)

The configuration steps after you select the **Flow URL** are identical to those for **Classic Workflows**.

## Monitoring
One of the nice features of DScheduler © is that it offers a condensed view of all your schedules and it even includes an icon that indicates the health of your schedules. All this is included in the **Active Workflow Schedules** view which you could include in a dashboard or sitemap.

![ListView](https://user-images.githubusercontent.com/54570193/236712361-770eba6c-912a-439e-a4cb-597c31a6cc81.PNG)

## Troubleshooting
In the event that a workflow/flow fails to run, there are a few places that you can look at:

![BackgroudProcesses](https://user-images.githubusercontent.com/54570193/236712398-582eb62e-44d1-42ec-baa2-b37912fe0fb5.PNG)

If that doesn’t show a clear reason for such failure, you can review the Monitor section for any of the 3 Azure Functions that are used by DScheduler ©. Use the timestamp of the creation of the failed workflow entry and use this to filter your query in App Insights. Here is an example of such a query:

_traces_
_| project timestamp, message,operation_Id,  operation_Name, cloud_RoleName_
_| where cloud_RoleName =~ 'YourCompanyWorkflowSchedulerProcessor' and operation_Name =~ 'Monitor' and timestamp >= datetime('2023-06-02 18:00') and timestamp < datetime('2023-06-02 19:00')_
_| order by timestamp desc_
_| take 2000_

The result of this query can be exported to a CSV file, which under column "Message" you will need to look for errors. When a workflow does not execute on time, chances are you will find the string _"State: TimerExpired"_.

For more information, please refer to the following [Azure Function Monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring).

In the majority of cases, such failures are due to glitches or interruptions in either Dynamics 365 or Azure. All failed schedules can be restarted by updating the **Next Execution** field to a date-time in the future.
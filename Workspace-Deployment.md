Before following these steps, make sure you have downloaded the Workspace from GitHub and unzipped it onto your development machine, as you will need to copy the files directly into the file system of your AppWorks server.

These steps assume you are working in the _System_ organization.

### Create Empty Placeholder Workspace
Open the Workpace Documents / CWS tool and click the **plus** button to create a new Workspace .
![](https://github.com/mobilenik/AWP-Examples/blob/master/Shared%20Assets/Images/Deployment/New_Workspace.png)

Give it a **Name** and **Description** of _AWP-Examples_, and click **Next**.
![](https://github.com/mobilenik/AWP-Examples/blob/master/Shared%20Assets/Images/Deployment/New_Workspace_Step1.png)

Enter a **Project Name** of _Shared Assets_, and a **Package Owner** of _Examples_, and click **Next**.  This project is required, but you only have to manually create this first project.
![](https://github.com/mobilenik/AWP-Examples/blob/master/Shared%20Assets/Images/Deployment/New_Workspace_Step2.png)

On the final summary screen click **Create** to create the new Workspace.
![](https://github.com/mobilenik/AWP-Examples/blob/master/Shared%20Assets/Images/Deployment/New_Workspace_Step3.png)

When the new Workspace opens up, click the **Synchronize All** button to create the folder structure on the file system of your development system.   When done, click the **Close** button.
![](https://github.com/mobilenik/AWP-Examples/blob/master/Shared%20Assets/Images/Deployment/Synchronize.png)

In Windows Explorer, navigate to the sync folder of your AppWorks Platform instance.  The path is <install_dir>/defaultInst\cws\sync\system\AWP-Examples

Copy the contents of the Workspace from here into this folder, replacing anything in the existing _Shared Assets_ folder.  The file system should then look something like this.



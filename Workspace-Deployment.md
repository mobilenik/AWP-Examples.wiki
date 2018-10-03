Before following these steps, make sure you have downloaded the Workspace from GitHub and unzipped it onto your development machine, as you will need to copy the files directly into the file system of your AppWorks server.

These steps assume you are working in the _System_ organization.

### Create Empty Placeholder Workspace
Open the Workpace Documents / CWS tool and click the **plus** button to create a new Workspace.<br/>
![](https://github.com/mobilenik/AWP-Examples/blob/master/Examples%20Workspace/Shared%20Assets/Images/Deployment/New_Workspace.png)
https://github.com/mobilenik/AWP-
Give it a **Name** and **Description** of _AWP-Examples_, and click **Next**.<br/>
![](https://github.com/mobilenik/AWP-Examples/blob/master/Examples%20Workspace/Shared%20Assets/Images/Deployment/New_Workspace_Step1.png)

Enter a **Project Name** of _Shared Assets_, and a **Package Owner** of _Examples_, and click **Next**.  This project is required, and you will then create further projects for each example that you want to deploy.<br/>
![](https://github.com/mobilenik/AWP-Examples/blob/master/Examples%20Workspace/Shared%20Assets/Images/Deployment/New_Workspace_Step2.png)

On the final summary screen click **Create** to create the new Workspace.<br/>
![](https://github.com/mobilenik/AWP-Examples/blob/master/Examples%20Workspace/Shared%20Assets/Images/Deployment/New_Workspace_Step3.png)

When the new Workspace opens up, for each of the example projects you want to deploy, right-click on **Projects** and choose **New Project** from the menu.<br/>
![](https://github.com/mobilenik/AWP-Examples/blob/master/Examples%20Workspace/Shared%20Assets/Images/Deployment/New_Project.png)

Enter the **Name** of the project (in this example it is _Send Email To Many_) and click **Finish**.<br/>
![](https://github.com/mobilenik/AWP-Examples/blob/master/Examples%20Workspace/Shared%20Assets/Images/Deployment/New_Project_Step1.png)

When you have created all of the project folders, click the **Synchronize All** button to create the folder structure on the file system of your development server.   When done, click the **Close** button.<br/>
![](https://github.com/mobilenik/AWP-Examples/blob/master/Examples%20Workspace/Shared%20Assets/Images/Deployment/Synchronize.png)

In Windows Explorer, navigate to the sync folder of your AppWorks Platform instance.  The path is `<install_dir>/defaultInst\cws\sync\system\AWP-Examples`<br/>
![](https://github.com/mobilenik/AWP-Examples/blob/master/Examples%20Workspace/Shared%20Assets/Images/Deployment/SyncFolder.png)

Copy the contents of the Workspace from here into this folder, replacing anything in the existing _Shared Assets_ folder.  The file system should then look something like this.<br/>
![](https://github.com/mobilenik/AWP-Examples/blob/master/Examples%20Workspace/Shared%20Assets/Images/Deployment/SyncFolderAfter.png)

Finally go back to Explorer, and click **Synchronize All** again.  This will 'read in' all of the configuration to the system, and your Workspace Documents view should update with the entities etc inside each project.<br/>
![](https://github.com/mobilenik/AWP-Examples/blob/master/Examples%20Workspace/Shared%20Assets/Images/Deployment/WorkspaceAfter.png)



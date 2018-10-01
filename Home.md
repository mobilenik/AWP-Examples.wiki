# AppWorks Platform Examples Workspace
The purpose of this AppWorks Platform Workspace is to give you a set of example projects that show how to configure specific business requirements that you may encounter, saving you time learning how to best use the tool while implementing your project.

This Workspace will work on AppWorks Platform version 16.4.2 or above.  If you have an older version of AppWorks Platform or Process Suite installed, you will not be able to install the Workspace, but you will be able to rebuild the projects contained in it on your environment using the documentation in the 'Help' folder of each project.

## Instruction on how to use
If you want you can clone this repository to your development machine using GitHub Desktop, or simply download it as a Zip file and then expand it onto your machine.

Once you have the Workspace on your developer machine follow the steps outlined on the [Workspace Deployment](https://github.com/mobilenik/AWP-Examples/wiki/Workspace-Deployment) page to deploy it to your AppWorks platform environment.

## Projects
Although the Workspace contains the following projects, there is no need to install them all if you don't want to. When setting up the Workspace in AppWorks Platform you choose which projects to deploy, and you can always update the ones you have deployed and add others at a later date.

### Send Email to Many
Demonstrates how you can use a one-to-many entity relationship to hold a repeating set of values, and then concatenate them into a single delimited string which is stored in a property of the parent object.  This property can then be used in the 'To' field of an email template for example when you want to send emails to multiple recipients associated with the entity. 
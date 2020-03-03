# Azure Function Support for IntelliJ  (Preview)

> Notice: Function support is still in alpha stage, UI and functionality may be changed or removed in the stable release.

## Alpha Bits:

You may get the alpha bits for :

- IntelliJ 2019.2.4 : [azure-toolkit-for-intellij-2019.2.4.zip](https://dev.azure.com/mseng/_apis/resources/Containers/12428796/drop?itemPath=drop%2Fazure-toolkit-for-intellij-2019.2.4.develop.11620752.03-02-2020.zip)
- IntelliJ 2019.3.3 : [azure-toolkit-for-intellij-2019.3.zip](https://dev.azure.com/mseng/_apis/resources/Containers/12446142/drop?itemPath=drop%2Fazure-toolkit-for-intellij-2019.3.develop.11624924.03-03-2020.zip)

## Prerequisites 
- JDK 1.8
- [Maven 3.5.0+](https://maven.apache.org/download.cgi)
- Latest [Function Core Tools](https://github.com/Azure/azure-functions-core-tools)
- [IntelliJ IDEA (2019.2.4 or 2019.3.3)](https://www.jetbrains.com/idea/download/other.html)
#### Installation

1. Open IntelliJ Welcom dialog(if you have opened a project previously, open `File -> Close Project` to show the welcome dialog), Select *Configure* and *Plugins* to open the plugin configuration dialog

![image](https://user-images.githubusercontent.com/17075863/75520521-b340da00-5a40-11ea-9eeb-0fc27378a0e2.png)

2. In the plugin configuration dialog, click the *Install Plugin from Disk* and select the right zip file you downloaded from **Bits** section.

![image](https://user-images.githubusercontent.com/17075863/75520778-50037780-5a41-11ea-9772-e110e7078ea8.png)

3. Click *Restart IDE* to restart Intellj IDEA.

![image](https://user-images.githubusercontent.com/17075863/75521080-e6379d80-5a41-11ea-8c49-ac8bf7918aaa.png)


## Steps in this tutorial
* Create your local project
* Run the function locally
* Add more functions
* Publish the project to Azure
* Manage azure functions

##### Create your local project
1. Open IntelliJ Welcome dialog, select *Create New Project* to open a new Project wizard, select *Azure Functions*

![image](https://user-images.githubusercontent.com/17075863/75521573-02880a00-5a43-11ea-9c48-3e4c923ad511.png)

2. Follow the wizard by Next:  select *Http Trigger* in the first page, and accept all the configurations in the second page, in the third page, select the location of the function project you want to  save, then click *Finish*, then you finish the create wizard and Intellj Idea will open you new project after sometime.

![image](https://user-images.githubusercontent.com/17075863/75521800-6c081880-5a43-11ea-9558-110ee0f0431b.png)

![image](https://user-images.githubusercontent.com/17075863/75521925-b5f0fe80-5a43-11ea-97d9-ccac954b387f.png)

#### Run the function locally
1. Open the file *src/main/java/org/example/functions/Function.java*, in the line *19*, you will notice there is a green *Run* button, click it and choose *Run 'azure-function-exam...'*, you will notice that the function is running locally with a few logs.

![image](https://user-images.githubusercontent.com/17075863/75522562-3f550080-5a45-11ea-8b21-8576e84ae1ef.png)

![image](https://user-images.githubusercontent.com/17075863/75522729-9e1a7a00-5a45-11ea-9f5b-6871c2602942.png)

2. Stop the function by clicking the *stop* button

![image](https://user-images.githubusercontent.com/17075863/75522940-0f5a2d00-5a46-11ea-84df-0e7201aea606.png)

3. Now let's try to debug this function locally, click the *Debug* button in the toolbar(if you don't see it, click 'View -> Appearance -> Toolbar' to enable Toolbar).

![image](https://user-images.githubusercontent.com/17075863/75524241-7b3d9500-5a48-11ea-899a-b3bc40163b67.png)

4. Click on line 22 of the file *src/main/java/org/example/functions/Function.java* to add a breakpoint, click the first tab in the Debug panel, and click the url *http://localhost:7071/api/HttpTrigger-Java*, you will find the breakpoint is hit, you can try more debug features like *step*, *watch*, *evaluation*. Stop the debug session by click the stop button.

![image](https://user-images.githubusercontent.com/17075863/75524480-f30bbf80-5a48-11ea-89a2-3962e5e220a6.png)

##### Add more functions
Right click on any package and fill in the class name *HttpTest* and select *HttpTrigger* in the create function class wizard, click *OK* to create, in this way, you can create new functions as you want.

![image](https://user-images.githubusercontent.com/17075863/75526442-c22d8980-5a4c-11ea-9547-d4d46689ff3b.png)

![image](https://user-images.githubusercontent.com/17075863/75526497-dbced100-5a4c-11ea-9d6c-e4299fdab6f8.png)


#### Publish the project to Azure

1. Before publish, you need to sign-in with your azure account, and choose the subscription as you want, see this *[tutorial](https://docs.microsoft.com/en-us/azure/java/intellij/azure-toolkit-for-intellij-create-hello-world-web-app)* to get more details of sign-in your account.


2. Right click your project in IntelliJ Project explorer, select *Azure -> Deploy Azure Functions*

![image](https://user-images.githubusercontent.com/17075863/75528153-12f1b200-5a4e-11ea-9001-61db524537c7.png)

3. In the deploy wizard, select *Create Function App* , type in the proper function name you want to create and choose proper subscription/platform/resource group/service plan, keep app settings unchanged(in this example doesn't require any app settings), click *OK* and wait some minutes for the new function to be created. After *Creating New Function App...* progress bar disappears, the new function you just created is selected now, click *Run* to deploy your functions.

![image](https://user-images.githubusercontent.com/17075863/75529254-6532d300-5a4e-11ea-8e4c-ddaee03bd578.png)

#### Manage azure functions
You can manage you functions with *Azure Explorer*, click on *Function App*, you will see all your functions here.

![image](https://user-images.githubusercontent.com/17075863/75536917-03279d00-5a51-11ea-9145-dceaf2cd5552.png)

Click to select on one of your functions, and right click, select *Show Properties* to open the detail page. 

![image](https://user-images.githubusercontent.com/17075863/75537085-5699eb00-5a51-11ea-9345-16a18e9e9638.png)


Right click on the *HttpTest*, and select *Trigger Function*, you will see that the browser is opened with the trigger URL.

![image](https://user-images.githubusercontent.com/17075863/75677527-a1706880-5cc6-11ea-9d4e-578ed7abcc10.png)

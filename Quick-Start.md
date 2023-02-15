## Download EasySpider

Refer to the [Releases Page](https://github.com/NaiboWang/EasySpider/releases) of github to download the latest version of EasySpider, based on your own operating system and platform (x64 or x86).

## Run EasySpider

Here, we take the version on Windows 10 x64 version for example, for other operating systems, please click the corresponding page at the sider bar after you reading this guide:

![image](https://user-images.githubusercontent.com/30287768/218071072-5e460265-28e9-42dc-979e-eb799ab3af48.png)

Unzip the [EasySpider_0.1.0_windows_amd64.7z](https://github.com/NaiboWang/EasySpider/releases/download/v0.1.0/EasySpider_0.1.0_windows_amd64.7z) file, then click the "EasySpider.exe" to run EasySpider, which shows the main UI of EasySpider:

<img src="https://user-images.githubusercontent.com/30287768/216750790-79a8d9d9-a1fe-40bd-8fd0-76a7b9251e7b.png" width=20% height=20%>
<img src="https://user-images.githubusercontent.com/30287768/216750944-6377fdd0-2e42-4a56-af8b-3da088cd2b71.png" width=50% height=50%>

**[Notice]** The software is totally not trojan/virus! If "EasySpider.exe" is mistaken by antivirus software such as windows defender as a virus, please recover it, or open "EasySpider.bat" to run EasySpider instead.

<img src="https://user-images.githubusercontent.com/30287768/216826240-77a27163-c77b-422b-8354-22380b48c154.png" width=20% height=20%>

**[Important]** Set "Allow Access" in your Windows Defender Firewall, otherwise EasySpider will not able to access the Internet!

<img src="https://user-images.githubusercontent.com/30287768/216750882-3e6437c4-e2de-44f4-8dee-26f5c59cf180.png" width=50% height=50%>

<!-- Firewall set guide -->

**[Notice]** EasySpider requires port 8084 for comminucation, which is very rarely to be occupied by other programs; in case it is in use by other program, try to find and close them before open EasySpider by the way [posted here](https://stackoverflow.com/questions/39632667/how-do-i-kill-the-process-currently-using-a-port-on-localhost-in-windows). 

For "EACCES: Permission denied 0.0.0.0:8084" error, please refer to [this page](https://stackoverflow.com/questions/9164915/node-js-eacces-error-when-listening-on-most-ports) to see the solution (just use "net stop winnat" and "net start winnat" command **under admin rights**).

### Design Task

Click the "Design Task" button at the main UI to design the task. Wait for at most 10 seconds, then a web browser will automatically started and the task list will be shown:

<img src="https://user-images.githubusercontent.com/30287768/216752023-648270ba-22ce-4a88-9b06-a0f126ca8196.png" width=50% height=50%>

Remember don't close the command line window, otherwise the browser will also be closed:
<img src="https://user-images.githubusercontent.com/30287768/216752057-7c6313a5-6543-4945-97ef-a4cb868d9e0d.png" width=50% height=50%>

And also need to "Allow Access" in the firewall for Chrome, if encountered.

Click "New Task" button to start design a new task, click "Modify Task" link in the task list to modify existing tasks:

<img src="https://user-images.githubusercontent.com/30287768/216752092-0096af18-e269-4b12-aedf-e27521d82e99.png" width=20% height=20%>

Input the URL of the web page (must start with **http://** or **https://**), and click the "Start Design" button: 

<img src="https://user-images.githubusercontent.com/30287768/216752196-401dad72-b52d-49ea-a7e1-8d4abc39faf7.png" width=50% height=50%>

Then the Web Browser will open the URL you entered, and the Workflow Manager will be shown above the browser, then you can design the task freely. 

[Notice] The first operation in the Workflow Manager should be "Open Page", if not because of the network delay, please close the Workflow Manager and click "Start Design" button again.

<img src="https://user-images.githubusercontent.com/30287768/216752292-ec82ff7f-9ad2-4850-9db4-5465e0a20035.png" width=100% height=100%>

You need to select element(s) at the web browser by **right-click** your mouse, then set task operation(s) by following the toolbox in the browser by left-click. Your defined operations will then be shown in the Workflow Manager, please refer to subsequent pages in this documentation see the details of every operation.

After finished designing the task, click the "Save Task" button in the top of the Workflow Manager Toolkit to save the task:

<img src="https://user-images.githubusercontent.com/30287768/216752354-4b0efb4e-9c44-42d4-82a8-f64e1f2813d2.png" width=40% height=40%>

<img src="https://user-images.githubusercontent.com/30287768/216752375-0b160a70-9b9c-4d6d-bdf5-daafedbc2fde.png" width=50% height=50%>

### View Task Information

Click the "View/Manage/Invoke Tasks" button at the main UI of EasySpider, and click "Task Information" link to view the information of the task in the task list:
<img src="https://user-images.githubusercontent.com/30287768/216752585-75dc47ba-6695-4843-90df-5f1620236fc2.png" width=80% height=80%>
<img src="https://user-images.githubusercontent.com/30287768/216752611-a66c751d-645f-4f2f-afaa-787a3ac494ae.png" width=80% height=80%>

### View and Modify Task Workflow

Click "Modify Task" button in the task information page to view and modify the task workflow, here you can change properties of the workflow, use the clipboard to cut, copy, delete the operations, but cannot add operations based on the web page.

![image](https://user-images.githubusercontent.com/30287768/218231018-9ce36394-5212-4649-ba1c-bb4c1f1abab9.png)

If you want to add more operations based on the web page, please use "Modify Task" link in the task list by clicking the "Design Task" button in the main UI:

![image](https://user-images.githubusercontent.com/30287768/218231226-5bf40b80-0e59-4450-ae50-f48534cee96e.png)

![image](https://user-images.githubusercontent.com/30287768/218231184-1354416c-9564-4297-a36f-66dfc9a9ba5d.png)


### Invoke Task

Click the "Invoke Task" button at the task information Page to invoke the task:

<img src="https://user-images.githubusercontent.com/30287768/216752634-5d308102-ddee-4d9f-9690-1b3d6f30f7e8.png" width=20% height=20%>

You can change input parameters to your own needs, and click the "Directly Run locally" button to run the task locally:

<img src="https://user-images.githubusercontent.com/30287768/216752707-47e6eac1-0494-489e-944a-9c9457dab628.png" width=80% height=80%>

Wait the task to be executed automatically:

<img src="https://user-images.githubusercontent.com/30287768/216752810-deeab255-cda9-452c-b4c1-402c1c9202ba.png" width=50% height=50%>

And see the final collected results in the "Data" folder, which is a ".csv" file:

<img src="https://user-images.githubusercontent.com/30287768/216752829-b9ef4d28-83ef-4d81-af60-3792b5f263b1.png" width=50% height=50%>
<img src="https://user-images.githubusercontent.com/30287768/216752874-a0093d14-746d-4b31-b329-bda5e7695e47.png" width=10% height=10%>


## Change from author's server to your own server

Note the current version uses author's own server, therefore task information will be saved there without any authentication (password) thus everyone from the Internet can access it. Please build your own web server by the code in the folder "ServiceGrid" with MongoDB database to make your task information saved in your own machines. 

After you build your own server, change the "frontEndAddress" and "backEndAddress" item in the "config.ini" configuration file to your own server addresses.

In the near future, the software will support _Local Mode, which means all task information will be saved to user's local machine instead of a web server, then you do not need to build a web server to use the software.

## XPath

Sometimes you may want to change the configurations of the generated operations on the task flow, here you need to have basic knowledge of [XPath](https://www.w3schools.com/xml/xpath_intro.asp) (which is very easy to understand and study) to know how to write and modify the XPath syntax and structure of [HTML DOM](https://www.w3schools.com/js/js_htmldom.asp).

It is very easy to get XPath of elements on the web page, just press **F12** or **Ctrl+Alt+I** on the keyboard to open the dev tools of Chrome/Edge/Firefox, and click the "Inspect" button on the top left corner to locate elements you want by mouse-click:

![image](https://user-images.githubusercontent.com/30287768/218406445-84ca4ff3-954c-4f9c-a6ff-b8e1a0e6e16a.png)

Then you can right-click to get the XPath of the element:

![image](https://user-images.githubusercontent.com/30287768/218406668-7f673fba-7804-4cb0-8e69-ce086d21a280.png)

### The XPath Helper Extension

We suggest you install the [XPath Helper](https://chrome.google.com/webstore/detail/xpath-helper/hgimnogjllphhhkhlmebbmlgjoejdpjl) extension to test your XPath expression to validate your workflow:

![image](https://user-images.githubusercontent.com/30287768/218407363-0221bac3-196c-49de-98f6-d222efda4be9.png)

## Error Handle

When encountered any errors from the software, close all windows of the software and restart it. If problem still exists, please contact the author by email for assistance.
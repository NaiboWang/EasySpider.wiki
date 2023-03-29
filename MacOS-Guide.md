Before you read this guide, please read [Quick Start](https://github.com/NaiboWang/EasySpider/wiki/Quick-Start) page first to know how to design and execute tasks on Windows.

For MacOS, (now support on Intel Chips, please wait for support on arm chips such as M1), after you unzip the .zip file, double click "EasySpider.app" to open it:

<img width="102" alt="image" src="https://user-images.githubusercontent.com/30287768/228438915-09a027ed-4cda-4200-abea-74b45af18282.png">

## Design Task

Because of the MacOS security policy, the system will not allow you to run EasySpider at the first time you open it and hint you to move to trash, here you need to click "Cancel":

![image](https://user-images.githubusercontent.com/30287768/217315348-e7d75dfc-3ecc-4546-8bf2-daeb29184f0e.png)

Then open System Preference -> Security and Privacy:

![image](https://user-images.githubusercontent.com/30287768/217315493-323666c4-2b46-4d7e-8e1f-0f1dee8465e6.png)
![image](https://user-images.githubusercontent.com/30287768/217315572-5df7d5a9-7750-4986-9fa5-26ff0f369025.png)
<img width="201" alt="image" src="https://user-images.githubusercontent.com/30287768/228439027-ccf678f9-d870-4b81-a0ec-dbb70bdb80d7.png">

Click "Open Anyway" (scroll to the bottom if cannot see):

![image](https://user-images.githubusercontent.com/30287768/217315629-46ad2015-043b-4d58-9bf7-cea23418ada1.png)

Then double click "EasySpider.app" again, click "Open":

![image](https://user-images.githubusercontent.com/30287768/217315707-5cd5d73d-60a1-4ca1-b5d2-5b8e71958e0b.png)

And now you can design the task just like in other OS:

![image](https://user-images.githubusercontent.com/30287768/218068552-8638c2c3-0098-474a-8142-559902d8307c.png)

Just to remember to bring Chrome to the front to select elements on the web page and design the task flow:

![image](https://user-images.githubusercontent.com/30287768/217315934-908311d5-953b-4571-9b98-dac1cced30a9.png)

## Execute Tasks

For MacOS, you need to artificially run the "./easyspider_executestag" command with some parameters to execute tasks in "Terminal" app in MacOS, which will be prompted when using the GUI:

<img width="501" alt="image" src="https://user-images.githubusercontent.com/30287768/228439403-0bdd8a66-647b-459b-bd4d-a739468611cf.png">

Open the "Terminal" App and change the folder to EasySpider's folder, then run tasks by the prompted command:

![image](https://user-images.githubusercontent.com/30287768/218069102-f333571c-3821-43d8-ad57-253c4fe32816.png)
![image](https://user-images.githubusercontent.com/30287768/218069305-f4592ab8-73da-4db4-9d82-af5c0c1d729a.png)

Again, the first time you run it, you need to set "Allow Anyway" in System Preference -> Security and Privacy, rerun "./easyspider_executestage EID" command and click "Open Anyway" to run the tasks:

![image](https://user-images.githubusercontent.com/30287768/217316275-1cff6d67-07cf-4f42-9180-70d264a131c7.png)
![image](https://user-images.githubusercontent.com/30287768/217316368-e738f026-4b29-4d2d-adb8-9962254f29ca.png)
![image](https://user-images.githubusercontent.com/30287768/217316436-7ba5c996-6968-4da2-b226-2652bdab32df.png)

The first time you execute a task in your machine, you need to grant access to file folder for our software:

![image](https://user-images.githubusercontent.com/30287768/217316682-e1b92b0a-c5c5-4520-a30f-ba8ba6955aa1.png)


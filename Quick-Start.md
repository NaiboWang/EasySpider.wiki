## Download EasySpider

Refer to the [Releases Page](https://github.com/NaiboWang/EasySpider/releases) of github to download the latest version of EasySpider, based on your own operating system and platform (x64 or x86).

## Run EasySpider

Take Windows 10 x64 version for example, unzip the [EasySpider_0.1.0_windows_amd64.7z](https://github.com/NaiboWang/EasySpider/releases/download/v0.1.0/EasySpider_0.1.0_windows_amd64.7z) file, then click the "EasySpider.exe" to run EasySpider.

<img src="https://user-images.githubusercontent.com/30287768/216750944-6377fdd0-2e42-4a56-af8b-3da088cd2b71.png" width=50% height=50%>

![image](https://user-images.githubusercontent.com/30287768/216750790-79a8d9d9-a1fe-40bd-8fd0-76a7b9251e7b.png)
![image](https://user-images.githubusercontent.com/30287768/216750944-6377fdd0-2e42-4a56-af8b-3da088cd2b71.png)

[Important] Set "Allow Access" in your windows Defender Firewall, otherwise EasySpider will not able to access the Internet!
![image](https://user-images.githubusercontent.com/30287768/216750882-3e6437c4-e2de-44f4-8dee-26f5c59cf180.png)


### Design Task

To design the task, click ""

### View Task

### Invoke Task

## Change the server address from author's server to your own server

Note the current version uses author's own server, therefore task information will be saved there without any password thus everyone from the Internet can access it. Please build your own web server by the code in the folder "ServiceGrid" with MongoDB database to make your task information saved in your own machines. After you build your own server, change the "frontEndAddress" and "backEndAddress" item in the "config.ini" configuration file to your own server addresses.

In the near future, the software will support local mode, which means all task information will be saved to user's local machine instead of a web server, then you do not need to build a web server to use the software.
## Download EasySpider

Refer to the [Releases Page](https://github.com/NaiboWang/EasySpider/releases) of github to download the latest version of EasySpider, based on your own operating system and platform (x64 or x86).

## Run EasySpider

Unzip the .7z file Just click the "EasySpider.exe" (on Windows 10/11) to run EasySpider.

### Design Task

To design the task, click ""

### View Task

### Invoke Task

## Change the server address from author's server to your own server

Note the current version uses author's own server, therefore task information will be saved there without any password thus everyone from the Internet can access it. Please build your own web server by the code in the folder "ServiceGrid" with MongoDB database to make your task information saved in your own machines. After you build your own server, change the "frontEndAddress" and "backEndAddress" item in the "config.ini" configuration file to your own server addresses.

In the near future, the software will support local mode, which means all task information will be saved to user's local machine instead of a web server, then you do not need to build a web server to use the software.
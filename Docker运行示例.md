1. 安装Docker
2. 运行selenium chrome镜像：

```bash
sudo docker run -d -p 4444:4444 --name selenium-chrome --shm-size="8g" selenium/standalone-chrome
```

3. 切换的本项目源码的`ExecuteStage`文件夹，安装Python环境（Python版本为3.11）：

```bash
pip3 install -r requirements.txt
```

4. 运行代码

```bash
python3 easyspider_executestage.py --ids [0] --docker_driver http://localhost:4444/wd/hub --user_data 0 --server_address http://localhost:8074 --config_folder "./" --headless 1 --read_type local --config_file_name config.json --saved_file_name
```

以上为local模式示例，在`--docker_driver`后面写远程docker的网址，默认是`http://localhost:4444/wd/hub`，`--read_type local`则需要从本地的`ExecuteStage/execution_instances`文件夹里读取`0.json`文件，否则`--read_type remote`的情况下会从`--server_address http://localhost:8074`的服务器中读取任务信息。

提示`Cannot find file ../ElectronJS/chrome_win64/stealth.min.js`的情况下，就在`../ElectronJS`文件夹下手动建立一个`chrome_win64`文件夹，再把`ElectronJS`文件夹下的`stealth.min.js`文件复制到`chrome_win64`文件夹下即可，如果其他同类错误一样的操作。
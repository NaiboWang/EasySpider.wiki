1. 安装Docker
2. 运行selenium chrome镜像：

```bash
sudo docker run -d -p 4444:4444 --name selenium-chrome --shm-size="8g" selenium/standalone-chrome
```

3. 切换的本项目源码的`ExecuteStage`文件夹，安装Python环境（Python版本为3.10及以上）：

```bash
pip3 install -r requirements.txt
```

4. 运行代码

```bash
python easyspider_executestage.py --ids [0] --user_data 0 --server_address http://localhost:8074 --config_folder "./" --headless 1 --read_type local --config_file_name config.json --saved_file_name --docker_driver http://localhost:4444/wd/hub
```

以上为local模式示例，把--docker_driver后面写远程docker的网址，默认是http://localhost:4444/wd/hub，--read_type local则需要从本地的execution_instances文件夹里读取0.json文件。
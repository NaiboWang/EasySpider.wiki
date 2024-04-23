1. 安装Docker
2. 运行selenium chrome镜像：

```bash
sudo docker run -d -p 4444:4444 --name selenium-chrome --shm-size="8g" selenium/standalone-chrome
```

3. 切换的本项目源码的`ExecuteStage`文件夹，安装Python环境（Python版本为3.10及以上）：

```
pip3 install -r requirements.txt
```

4. 运行代码
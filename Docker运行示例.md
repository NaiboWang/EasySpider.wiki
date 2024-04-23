1. 安装Docker
2. 运行selenium chrome镜像：

```bash
docker run -d -p 4444:4444 --name selenium-chrome --shm-size="8g" selenium/standalone-chrome
```
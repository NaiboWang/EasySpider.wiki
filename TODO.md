1. 自定义浏览器头从而实现伪装手机浏览器：https://www.cnblogs.com/qingqing-919/p/8717276.html
2. 构建Docker镜像和Web前端页面，可以远程访问，调用和执行服务器的爬虫任务。
3. 通用参数设置：每采集多少条本地写入一次，默认为10。
4. 处理iFrame。
5. 读取Excel作为输入字段。
6. 针对cloudfare等变态网站，使用undetected_selenium即uc库进行处理：https://bigspy.com/adspy/facebook/?app_type=3
7. 获取当前页面Cookie，可修改Cookie。
8. 执行系统命令如果失败会打印错误信息，修复了MacOS和Linux下系统命令执行失败的Bug。
9. 新增默认索引位置使用last()从后往前数的XPath提示。
10. 操作后等待时长可设置为设定时间的50%-150%的随机等待。
11. 暂停继续执行功能。
12. 流程图转代码功能。
13. 采集元素同一个提取数据操作进行并行处理提高采集速度。

发布时间：2023年7月份。

现阶段请先使用v0.3.2版本。

## 更新说明

1. 提速：极大的提升了大部分场景的采集速度。
2. 写JavaScript和系统命令代码语句时，可以用`Field["参数名"]`表示最近提取到的页面参数值。
3. 可以提取在`<iframe>`标签内的数据。
4. 增加暂停执行任务功能。
5. 输入文字操作后可用`<enter>`或`<ENTER>`表示硬回车，即输入完成后的回车操作。
6. 调用任务时可以输入参数可以通过读取Excel获得。
7. 执行系统命令如果失败会打印错误信息，修复了MacOS和Linux下系统命令执行失败的Bug。
8. 针对cloudfare等变态网站，可以使用undetected_selenium即uc库进行处理：https://bigspy.com/adspy/facebook/?app_type=3
9. 新增默认索引位置使用last()从后往前数的XPath提示。
10. 操作后等待时长可设置为设定时间的50%-150%的随机等待。
11. 任务执行后默认生成python代码。
12. 可获取当前页面Cookie，可修改Cookie。
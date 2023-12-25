本教程示例任务文件（0.6.0及以上版本）：[290.json](https://github.com/NaiboWang/EasySpider/files/13680600/290.json)，可直接放入`tasks`文件夹内读取此文件。

需求：部分页面下没有“下一页”按钮，翻页只能通过在第1页点击页码按钮2，在第2页点击页码按钮3……来实现。

![c7d2811b7b54c5934b4e13d2acbacd67](https://github.com/NaiboWang/EasySpider/assets/30287768/85cae39f-2efd-4256-ad13-775245d62638)

实现方式，以中国地震台网为例，假设此网站没有翻页的下一页按钮：

1. 正常设计流程：打开网页 -> 输入查询条件 -> 点击查询按钮。

2. 任务流程图左侧拖动一个`自定义操作`到流程图，类型为`在执行环境下运行Python代码（exec操作）`，代码内容为：

```Python
self.page = 2
```

即定义一个自定义变量`self.page`，初始值为`2`，这里设置为2的原因为第一个要点击的翻页的页码按钮就是第二页：

![image](https://github.com/NaiboWang/EasySpider/assets/30287768/5f4e0005-f5dd-4e35-9bf7-edd4453cd7b0)

3. 正常设计提取数据流程，设置

4. 在设计阶段先选中第2页的页码按钮，操作台选择`循环点击该链接`选项，生成一个
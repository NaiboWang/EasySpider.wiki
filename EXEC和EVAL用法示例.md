此案例的任务示例JSON文件在这里：https://github.com/NaiboWang/EasySpider/blob/master/Examples/Exec%20and%20Eval.json

需求：一直不停的翻页的情况下，检测到页面`//div[1]`元素的内容不再变化时停止循环翻页。

操作流程（0.5.0及以上版本）：

1. 在循环开始前添加自定义操作，执行模式为`EXEC操作`，自定义一个变量，设置一个随机的初始值：

```
self.myVar = "-1"
```

![image](https://github.com/NaiboWang/EasySpider/assets/30287768/1810c29d-2ca7-464c-bdb3-40acf230dba7)

2. 按照正常流程，设计循环点击下一页并采集数据的需求。

3. 在循环内流程的内部最后，添加`提取数据`操作，提取`//div[1]`元素的文本，字段名称可任意设置，如`检测字段`：

<img src="https://github.com/NaiboWang/EasySpider/assets/30287768/7668b276-22c8-45c6-8b27-3d55b84d356c" width=40% />

（可选）4. 如果不需要保存检测字段的值到文件，可设置`是否保存该字段`选项为`否`：

<img src="https://github.com/NaiboWang/EasySpider/assets/30287768/b0387ac9-dd1b-4e90-a797-e6fa630e1d9a" width=40% />


5. 在`提取数据`操作后，添加`条件判断`操作，最左边的`条件分支`的条件类型为`eval操作`，内容如下，来判断新提取的字段内容是否和自定义的`myVar`变量中保存的值一致：

```
self.myVar == self.outputParameters["检测字段"]
```

其中，`self.outputParameters["检测字段"]`即表示字段`检测字段`的最新提取到的值。

![image](https://github.com/NaiboWang/EasySpider/assets/30287768/d809a2ca-19f2-4e29-b77f-b618cbd7ef7c)

接下来，在此条件分支内部添加`自定义操作`，模式为`Break`，即跳出当前循环：

![image](https://github.com/NaiboWang/EasySpider/assets/30287768/99652765-324e-4b26-95a6-d17c89efe00f)

6. 最后，设置`条件判断`操作中的的第二个条件分支，即从左往右数第二个条件分支，条件类型为`无条件`，分支内部插入一个`自定义操作`，执行模式为`exec操作`，将自定义的`myVar`变量值修改为当前页面指定元素的文本，这里即用`self.outputParameters["字段名"]`来保存刚刚提取到的字段值：

```
self.myVar = self.outputParameters["检测字段"]
```

![image](https://github.com/NaiboWang/EasySpider/assets/30287768/ba050e75-3b27-4ac4-95b8-474859da5bdd)
![image](https://github.com/NaiboWang/EasySpider/assets/30287768/39046c87-5878-48aa-b8a6-11d971e357c3)

即完成了此需求。



全流程展示：

![image](https://github.com/NaiboWang/EasySpider/assets/30287768/94a9d7e9-1a2f-4884-9d71-d08c1610e17f)



## POSTMAN示例

假设有3个输入参数可以被修改，其**调用名称**分别为：`urlList_0`，`loopTimes_循环_1`，`inputText_2`，分别表示`打开网页`操作的网址列表，`循环点击下一页`操作的点击次数以及`输入文字`操作的输入值，我们分别要输入示例值如下：

<img src="https://github.com/NaiboWang/EasySpider/assets/30287768/e9b1b320-067d-4ce2-9195-7c01477f60d9" width=70% />

则在POSTMAN中，可以设置以下配置来获得新的任务ID：

- 调用方法：`POST`
- 调用地址：`http://localhost:8074/invokeTask`
- Body字段类型：`x-www-form-urlencoded`
- 键值对：
  - `id`: 任务的id号，在API调用网址后面写了`id=ID`: 
![image](https://github.com/NaiboWang/EasySpider/assets/30287768/f295492f-66e5-4db5-9ae3-50bed25c8d5c)

  - `EID`：已存在的任务执行ID，如果传递了此值，则为覆盖模式，新的配置将会覆盖原执行ID对应的配置文件（0.6.0以上支持）。

  - `params`: 一个键值对对象，包含了所有输入参数的`键:值`形式(0.5.0及之前版本请使用`paras`)，如：

    `{"urlList_0":"https://www.baidu.com/s?wd=1\r\nhttps://www.baidu.com/s?wd=1\r\nhttps://www.baidu.com/s?wd=3","loopTimes_循环_1":"15","inputText_2":"TEST"}`

示例截图如下：
   
![image](https://github.com/NaiboWang/EasySpider/assets/30287768/5e915915-685b-48c4-8647-39e7d8f82d01)


全部配置完成后点击发送请求按钮，如果成功，会得到一个任务ID号：

![image](https://github.com/NaiboWang/EasySpider/assets/30287768/e4bcfb74-f541-4be7-83ac-234f3d3ce60b)

即可通过此ID，配合命令行执行的命令来执行任务，如执行任务ID号为37的命令为：

```
cd 你的EasySpider文件夹，如cd D:\Document\Projects\EasySpider
./EasySpider/resources/app/chrome_win64/easyspider_executestage.exe --ids [37] --user_data 0 --server_address http://localhost:8074 --config_folder "D:/Document/Projects/EasySpider/ElectronJS/" --headless 0 --read_type remote --config_file_name config.json --saved_file_name 
```

## JavaScript代码示例

如果想要通过API调用的方式获得任务执行ID，可以参考以下文件：

https://github.com/NaiboWang/EasySpider/blob/v0.3.1/ElectronJS/src/taskGrid/invokeTask.html

参考此文件的第237行开始的`localExecuteInstant`方法的POST调用案例：

```JavaScript

let param = {};
let t = $('#form').serializeArray();
t.forEach(function (item, index) {
    param[item.name] = item.value;
});
let message = {
       id: TASKID, //这里写任务ID号，如1
       EID: "1", //已存在的任务执行ID，可不设置表示新增一个配置，如果设置则表示覆盖此EID对应的配置
       params: JSON.stringify(param)
}
//这里本质上就是在生成一个对象，示例的message内容为：
//{
//  "id": 157,
//  "EID": 1,
//  "params": '{"urlList_0":"https://www.jd.com","loopTimes_循环_1":"0","inputText_2":""}'
//}
$.post("http://localhost:8074/invokeTask", message, function (EID) {
   console.log("任务ID为：", EID);
});
```

以上`POST`请求将返回任务执行ID`execution_ID`，接下来使用命令行传入此ID即可执行任务。

## 后台处理逻辑

后台处理逻辑在以下文件的第223行：

https://github.com/NaiboWang/EasySpider/blob/v0.3.1/ElectronJS/server.js

后台处理参数的本质就是将`tasks`文件夹内的任务的`.json`文件中的默认的参数替换为给定的输入参数值，其余内容保持不变并在`execution_instances`文件夹内生成新的任务`.json`文件，然后供程序调用。


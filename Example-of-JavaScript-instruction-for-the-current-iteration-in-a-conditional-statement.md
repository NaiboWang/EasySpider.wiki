判断条件中针对当前循环项的JavaScript指令示例

### 中国地震台网表格案例

如下图，如要采集表格中第五项深度字段包含“10”的条目，需要在循环中添加判断条件，并将条件设置为如下命令：

<img src="https://github.com/NaiboWang/EasySpider/assets/30287768/b0b75cdd-af85-4073-95ed-ce6d7f5126b6" width=50% height=50%>
<img src="https://github.com/NaiboWang/EasySpider/assets/30287768/a1ef7432-a68a-424c-96fd-7319ceecb177" width=50% height=50%>
<img src="https://github.com/NaiboWang/EasySpider/assets/30287768/8b9df7dc-9e60-4b79-9845-e6abe5fa96e8" width=30% height=30%>

```JavaScript
return document.evaluate("./td[5]", arguments[0], null, XPathResult.FIRST_ORDERED_NODE_TYPE, null).singleNodeValue.innerText.indexOf("10") >= 0
```

原理：循环的XPATH为：`/html/body/div[1]/div[3]/div[1]/div[1]/div[2]/div[1]/div[1]/table[1]/tbody[1]/tr`，即循环检索表格中的每一行，如果条件判断简单设置为“当前循环项包含文本10”，那么不管是表格这一行的哪一项包含10都会提取当前行数据，不符合我们“只想采集当第五项’深度’字段包含10的行数据”的需求，因此需要写上面的命令。

<img src="https://github.com/NaiboWang/EasySpider/assets/30287768/48c7237b-37a2-4ee8-b57c-41df02f1373c" width=30% height=30%>

命令中的`./td[5]`是相对当前行`/html/body/div[1]/div[3]/div[1]/div[1]/div[2]/div[1]/div[1]/table[1]/tbody[1]/tr`内部的第5个`td`元素，即`深度`字段的值，`arguments[0]`表示当前行元素，`.singleNodeValue`为取结果的第一个Node节点，后面的`innerText`为元素文本，`indexOf`为字符串查找指令。


### 名录产品检索案例

https://emagecompany.com/search.php?key=%E5%8D%8F%E4%BC%9A&page=1&total=360

![image](https://github.com/NaiboWang/EasySpider/assets/30287768/5a4d1702-04e3-4a36-9d33-f7a2dd56b0ab)



如果要执行的JavaScript的语句中有正则表达式，则在EasySpider中需要用双反斜线代表反斜线，如正则表达式为`/s\n\d+/g`，则在软件中应该使用`\\n`来表示前面的`\n`，使用`\\d`来表示前面的`\d`，即

```JavaScript
return arguments[0].innerText.replace(/s\\n\\d+/g, '>');
```
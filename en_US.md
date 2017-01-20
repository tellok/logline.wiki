Welcome to the logline wiki!

# 如何上传日志

由于日志上传的特性已从v1.0.1中被移除，因此你需要自己根据自身业务特点实现上传，你可以使用`Logline.getAll`方法获得所有的日志。

``` javascript
Logline.getAll(function(logs) {
    // 在这里实现你自己业务的上传逻辑
});
```
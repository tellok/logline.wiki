# How to upload logs

As log upload ability is removed since v1.0.1中, you have to implement your own upload procedure according to your own product. you can use `Logline.getAll` to fetch all the logs。

``` javascript
Logline.getAll(function(logs) {
    // implement your own procedure here
});
```
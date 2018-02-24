Welcome to the ptemplatejs wiki!

注：最新版增加模板导入数据的props、state属性。
当模板拥有这两个属性时，set将只更新数据不更新模板，而只能用update来更新模板。
如果不拥有这两个属性时，set和update将都有相同功能。

```
$.render("name", {
...
}, parent_dom, callback);
更新后
$.render("name", {
props:{  //动态数据，更新后会更新界面
...
},
state:{  //静态数据，更新后不会更新界面
...
}
}, parent_dom, callback);
```
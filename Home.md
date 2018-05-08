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

注：为方便小型项目的使用，最新版提供了PT对象，向PT提供相应的参数和逻辑就可以快速的开发。

```
PT({
    router: {
        "/test": function(e, args) {
            console.log(args.title);
        }
    },
    store: {
        state: {
            api: {
                getdata: "/"
            }
        },
        props: {
            title: "test"
        }
    },
    ready: function(data) {
        $.render("my-main", data.props, $.query("#app"))
    }
})
```
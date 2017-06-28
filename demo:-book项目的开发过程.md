# demo: book项目的开发过程
```
1）修改package.json的scripts项，对应的值是"grunt watch:book"。
2）修改src/app.js文件增加项目配置，如：{projectName: "book",version: "0.0.1"}
3）创建目录src/book、src/book/html、src/book/js、src/book/pjs
4）创建html文件src/book/html/index.html，并填充内容。
5）创建src/book/js/index.0.0.1.js、src/book/pjs/main.pjs、src/book/pjs/header.pjs、src/book/pjs/footer.pjs，并填充内容。
6）执行 npm test，修改并保存上面的文件。
7）访问地址。
```

注：pjs单文件模板中的style使用的是less写法，在template中引入对应的样式时可以使用p-style:class=".classname"。
```
如果是：
.a {
  h1{}
  .b{}
}
在template中引用,可以写成p-style:class=".a_h1"和p-style:class=".a_.b"
```
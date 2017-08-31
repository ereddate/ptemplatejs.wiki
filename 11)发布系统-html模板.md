发布系统的html模板与pTemplatejs里的html模板有所不同。
<p>不同在于发布系统的html模板主要使用于html文件的控制中，而非服务于javascript。</p>

# 例子及说明
```
{{ include("./src/hackernews/html/modules/footer.html", {
  "ver": "0.0.1",
  "projectname": "hackernews",
  "modulename": "app",
  "random": "javascript:(Math.random(100)+'').replace(/\\./gim, '')",
  "path": "//192.168.10.47/m/ptemplatejs/dist/"
}) }}
```
以上为例，用"{{}}"包裹并用include方法引入对应文件，并传递参数。
<p>发布系统的html模板主要是html之间的引入，而非过多的逻辑判断。</p>
<p>最新的发布系统html模板引擎，增加了参数对javascript语段的支持。</p>

# 逻辑判断
```
{{ if name == "home" }}
  <h1 class="page_head_nav_logo">logo</h1>
{{ else }}
  <span class="page_head_nav_goback glyphicon glyphicon-chevron-left"></span>
{{ end if }}
```
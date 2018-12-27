# 提供的方法：
```
query(selector, parent)
选择器，返回数组，参数分别是表达式、父级

each(object, function(name, value){...}) 或 each(array, function(index, object){...})
for循环

getBaseFontSize()
获取页面基础字体大小，与setBaseFontSize方法配合使用

setBaseFontSize(16)
设置页面基础字体大小

ready(function(){...})
当页面准备完成后执行的方法

watch(object, key, object[key].value, callback)
对象值变化监控方法

extend(object1, object2)
对象扩展方法，返回被扩展对象本身

getTemplate(name)
获取指定名称的模板对象

router({...})
路由配置方法

clone(name, newName)
克隆模板，创建新名称的模板对象

createStyle({...})
创建新的数据化样式对象

getStyle(name)
获取指定名称的样式类值

createDom(tagName, arguments, children)
创建新的dom对象，文本标签使用"textnode"、标签片段使用"docmentfragment"

createTemplate(name, arguments)
创建新的模板对象，参数分别是名称、配置

render(name, arguments, parent, callback)
渲染模板，参数分别是名称、配置、插入到的父级、渲染后的回调函数
注：name可以是模板名称、模板HTML字符串、dom标签、function、包含render方法的对象

tmpl(html, data)
模板翻译，参数分别是模板（dom或string）、数据

set(name, data)
设置指定名称模板的数据值

mixElement(element)
扩展标签的私有方法，返回标签本身

animate 动画配置并执行
  animate(element, options, speed, callback, ease);
play 动画执行
  play(element, options, speed, callback, ease);
stop 动画停止
  stop();
delay 动画暂停并等待执行或延迟
  delay(time);

store(name, data) 
数据仓库，可以共享数据，返回store对象。

lazyload(element)
图片懒加载，需要引用tmpltags

components(name, data, component, component, ...)
组件集，component是组件的名称，data是component的全部数据
```
# store对象提供的方法
```
commit(data,msg) 提交数据或更新数据,传msg字符串将记录此次提交的数据及说明
get(name) 获取指定名称的数据或全部数据
clear() 清空数据
remove(name) 删除指定名称的数据或删除当前store对象
clone(name) 克隆当前store对象为指定名称的store对象
diff(data) 返回与当前数据对比后的不同
showlog(number) 返回提交记录号对应的说明及数据，不传记录号返回全部
revert(number) 回滚到记录号对应的数据
find(sql语句) 通过sql语句查询相应的数据
```
# 内部方法的调用：
```
pTemplate.__mod__内部对象，可以外部使用的方法如下：

is(b, a) 
对象间的对比判断，返回true或false

each(obj, callback)
for循环

jsonToUrlString(obj, at)
json转url参数，返回字符串

stringify(obj)
其他类型转string类型

trim(string)
清除首尾空格

dir(element, dir)
查询标签的所有指定层级标签集，返回数组

isArray(obj)
判断是否为数组

isEmptyObject(obj)
判断是否为空对象

isPlainObject(obj)
判断是否为父级对象

extend(a, b)
对象扩展

has(a, b)
判断是否包括

pSubClass对象
扩展标签私有方法时使用对象

```
# 加载外部文件
```
use(files, callback, options)
引用一个或多个外部javascript或css文件，多文件名用空格分隔

useConfig(options)
引用文件配置，保留两个字段alias文件昵称集、base基础目录
```
# 模块文件的引用
```
define(name, dependents, function(require, exports, module){ var a = reuqire(module name); })
模块文件的创建及使用，配合加载外部文件的方法使用。
```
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

注：pjs单文件模板中的style使用的是less写法


# js/app.0.0.1.js 项目主文件，一般项目的基本代码。
```
$.setBaseFontSize(16); //设定页面的主要字体大小，如果你不做适配的话可以不考虑
import {get, set} from "common.script"; //引用主要的公共代码，当然是pjs格式的文件。主要是公用的JS
import "common.style store.script common_router.script main ..."; //引用公共的样式、数据库、路由、主模板及相关JS、样式

$.useConfig({  //配置按需加载的模块
	alias:{
		index: "index.0.0.1.js",
                ...
	},
	base: $.store("my-main").get("state").debug ? "测试地址目录" : "上线地址目录"  //根据store中的debug来控制引入地址
});

!$.device.browser.isWechat ? $.query(window)._on("online", function() {  //按网络状态，提供给用户不同的交互
	$.router("/online");
})._on("offline", function() {
	$.router("/offline");
}) : $.query(document)[0]._on("WeixinJSBridgeReady",function(){  //微信环境下的网络状态控制
	WeixinJSBridge.invoke('getNetworkType',{},function(e){
		if(e.subtype === "fail"){
			$.router("/offline");
		}
		console.log(e);
	})
});

$.use(["index"], function() {  //引入主业务模块并执行
	define(function(require, exports, module) {
		var app = require("index");
		console.log(app);
		app.done(get, set);
	});
});

//js/index.0.0.1.js的代码，这个比较好明白。
define("index",[],function(require,exports,module){
	exports.done = function(get,set){
		if(!$.device.os.isiOS&&!$.device.os.isAndroid){
			console.log('ERROR');
			$.render("redpacket-main",$.extend(store.get("props"),{
				status:"ERROR",
				errormsg:"请使用Android 或 IOS设备访问，谢谢"
			}),$.query("#app"));
		}else{
			console.log('DETAILS');
			$.use("details_index",function(){
				var details_index = require("details_index");
				details_index.done(get,set);
			});
		}
	}
});
```
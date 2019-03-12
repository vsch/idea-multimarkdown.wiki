# 一、登录逻辑

## 1.1.登录等级

### 1.1.1.校验登录等级

utils.js中新增checkPageLoginLevel(pageCode),需要交易登录的页面返回1、需要指纹登录的返回0，不需要登录的返回””（空字符串）。

### 1.1.2.校验登录状态

修改前：在firstLoadFunc()中发起60315获取登录信息。

```
function firstLoadFunc() {
    var param = {
        "funcNo": "60315",
        "moduleName": "mall",
        "params": {
            "command": "login",
            "url": ""
        }
    };
    require("external").callMessage(param);
}

```
修改后：

1）在utils.js中新增checkLoginFlag_tradeRight()方法，判断缓存是否存在custo_opera_right值，1为指纹登录返回true，0为交易登录返回false；

2）在checkPermission()中根据页面的登录等级，进入无需登录的页面返回true，其他页面返回false；需要交易登录发送60310，带url；需要指纹登录的发送60315，带url；无需登录的页面未登录发送60315，不带url。

3）60310，异步接口，sdk接收到60310，app已登录返回60312，app未登录唤起登录窗体。

4）60315，同步接口，sdk接受到60315，直接返回60312（无论登录与否）。

5）60312，增加fromFuncNo：60315、tab、undefined。

```
oMyMsgFunction.function60312 = function (paramMap) {
        try {
            if (paramMap) {
                /**
                 * addby wusm 20181120
                 * 海通通知sdk打开二级页面、每次打开tabbar或者在tabbar页面通过50101打开二级页面，
                 *      sdk都会发60312，给予h5登录信息，
                 *      h5判断如果登录信息与缓存一致则不处理，不一致以sdk登录信息为准，做模拟登陆
                 */
                var _cecheSDKLoginInfo = $.extend({}, paramMap || {});
                delete  _cecheSDKLoginInfo.url;

                var tmpUrl = "", tmpParam = {}, tmpParamArr = [], toPage = "",
                    _curPageCode = appUtils.getSStorageInfo("_curPageCode");
                var backUrl = paramMap.url;
                if (backUrl) {
                    // 拆分url为pageCode + pageParam，省略代码
                    ……
                }
                var pageLoginLevel = utils.checkPageLoginLevel(toPage);

                if (paramMap.fund_account && paramMap["3rd_login_token"] && paramMap.client_mobile) {
                    paramMap["verify_code"] = global.checkCode;
                    paramMap["mobileKey"] = "0.999999999999999999";
                    paramMap["mobile_code"] = global.checkPhoneCode;
                    paramMap["account_type"] = "M";
                    paramMap["trade_pwd"] = "";
                    paramMap["auth_pwd"] = "";
                    paramMap["client_hdd"] = deviceToken;
                    paramMap["client_mac"] = deviceMAC;

                    /**
                     * 如果登录成功，存储cecheSDKLonginInfo 到 sdk 内存
                     * 剔除url进行对比
                     */
                    var sessionSDKLoginInfo = appUtils.getSStorageInfo("cecheSDKLoginInfo", true);
                    console.info("sessionSDKLoginInfo：" + JSON.stringify(sessionSDKLoginInfo));

                    if (sessionSDKLoginInfo && _cecheSDKLoginInfo
                        && sessionSDKLoginInfo.fund_account == _cecheSDKLoginInfo.fund_account
                        && sessionSDKLoginInfo.client_mobile == _cecheSDKLoginInfo.client_mobile
                        && sessionSDKLoginInfo["3rd_login_token"] == _cecheSDKLoginInfo["3rd_login_token"]
                        && sessionSDKLoginInfo.ter_type == _cecheSDKLoginInfo.ter_type
                        && sessionSDKLoginInfo.client_ver == _cecheSDKLoginInfo.client_ver
                        && sessionSDKLoginInfo.client_os_ver == _cecheSDKLoginInfo.client_os_ver) {
                        //移除遮盖层
                        $("#loadingApp").hide();
                        $("#loading").hide();

                        if ((paramMap["fromFuncNo"] == undefined || paramMap["fromFuncNo"] == "60315")
                            && paramMap["fromFuncNo"] != "tab") {
                            if (appUtils.getPageParam("parentPage") === "TabBar") {
                                require.async(gconfig.scriptsPath + "mhtsec/index", function (page) {
                                    page.signCheckTcqb();
                                    page.loginShowDom();
                                });
                            } else if (){
                                ……
                            } else {
                                if (pageLoginLevel === 0 && !utils.checkLoginFlag_tradeRight()) {
                                    require("external").callMessage({
                                        "funcNo": "60310",
                                        "moduleName": "mall",
                                        "params": {
                                            "command": "login",
                                            "url": utils.makeLoginSuccessRefershUrl(toPage, tmpParam) //获取登录成功后的page和param
                                        }
                                    })
                                } else if (pageLoginLevel === 1 || pageLoginLevel === "") {
                                    appUtils.pageInit(_curPageCode, toPage, tmpParam)
                                } else {
                                    appUtils.pageInit(_curPageCode, toPage, tmpParam)
                                }
                            }
                        } else if (paramMap["fromFuncNo"] === "tab") {
                            require.async(gconfig.scriptsPath + "mhtsec/index", function (page) {
                                page.signCheckTcqb();
                                page.loginShowDom();
                            });
                        }
                    } else {
                        //发送异步请求，进行登录
                        mobileService.userLogin(paramMap, function (resultVo) {
                            loginComplate(resultVo, paramMap.url, _cecheSDKLoginInfo);
                        }, {
                            isGlobal: true,
                            isLastReq: false,
                            isShowWait: false
                        });
                    }
                } else {
                    utils.cleanupInfo();
                    // 0：需要交易登录；1：需要指纹登录；""：不需要登录
                    if (pageLoginLevel === 0 || pageLoginLevel === 1) {
                        // 移除APP的遮盖层
                        $("#loadingApp").hide();
                        $("#loading").hide();
                        //当前只有查询权限,且需要进入交易权限
                        require("external").callMessage({
                            "funcNo": "60310",
                            "moduleName": "mall",
                            "params": {
                                "command": "login",
                                "url": utils.makeLoginSuccessRefershUrl(toPage, tmpParam) //获取登录成功后的page和param
                            }
                        })
                    } else {

                    }
                }
            } else {
                utils.cleanupInfo();
            }
        } catch (e) {
        }
    };
```

### 1.1.3.页面权限级别
#### 需要交易登录的页面
```
["buy/commonbuy", "buy/fundbuy", "assetcenter/fundcdxq",
"assetcenter/funddtjh", "assetcenter/funddtxq", "assetcenter/fundfhsz", "assetcenter/fundsh",
"banktransfer/left", "banktransfer/middle", "fund/fundautoinve", "hft/setquota",
"hft/signcontract", "otc/otccd", "otc/otcqrsh", "xjyj/ksqx", "xjyj/ktxjyj", "xjyj/ptqx", "xjyj/qxchoose",
"xjyj/t0xy"];
```
#### 需要指纹登录的页面
```
['assetcenter/fund*', 'assetmanage/fixedpro', 'banktransfer/*', 'buy/*',
'fund/fundautoinve', 'lc/alllclist', 'lc/dqlist', 'lc/otclist', 'lc/qlcb', 'mhtsec/nxb/*',
'mhtsec/other/gold', 'mhtsec/other/index', 'mhtsec/otcall', 'otc/*', 'privatefund/*',
'xjyj/*', 'hft/bonusrecords', 'hft/setquota', 'hft/signcontract'];
```

## 1.2.模拟登录

### 1.2.1.登录信息存储

app内登录信息以app登录信息为主，sdk不存储登录信息。h5发起60310或60315请求，sdk调用h5 60312功能号。

h5登录信息判断：

1、fund_account、3rd_login_token、client_mobile 3个参数有一个为空，则清理登录信息，如果backurl需要登录则发起60310；

2、判断60312返回的登录信息是否与h5缓存（50040）用户信息一致，如果一致则不进行模拟登录，否则反之；

2、模拟登录成功，优先判断当前页面param包含parentPage=TabBar，则局部刷新首页；
```
if (appUtils.getPageParam("parentPage") === "TabBar") {
   require.async(gconfig.scriptsPath + "mhtsec/index", function (page) {
       page.signCheckTcqb();
       page.loginShowDom();
   });
}else if{
   ……
}
```
3、模拟登录成功，param.url 为空，获取appUtils.getSStorageInfo("_curPageCode")，执行当前页面的destroy()与init()；

4、模拟登录成功，param.url 为空，刷新局部刷新首页；
```
require.async(gconfig.scriptsPath + "mhtsec/index", function (page) {
     page.signCheckTcqb();
     page.loginShowDom();
});
```
5、每次进入tabbar，sdk判断如果登录信息存在则给h5发起60312。

# 二、皮肤切换

1、sdk 调用 50104 通知 h5 修改皮肤，theme字段数据字典（目前只有0、1、2），0：红色，1：蓝色，2：黑色，3：黄色，9：绿色；

2、在firstLoadFunc中获取皮肤信息：
```
var appTheme = appUtils.getSStorageInfo("appTheme", true) || "";
if (appTheme.toString()) {
    utils.changeTheme(appTheme);
} else {
    var resultsVo = require("external").callMessage({
        "funcNo": "50043",
        "key": "TK_MEM_MALL_ThemeColor"
    });//50043 -从用户缓存获取数据
    console.info("主题信息为：" + JSON.stringify(resultsVo));
    if (resultsVo && "0" == resultsVo.error_no && resultsVo.results && resultsVo.results[0] && resultsVo.results[0].value) {
        appTheme = resultsVo.results[0].value;
        utils.changeTheme(appTheme);
        appUtils.setSStorageInfo("appTheme", appTheme, true);
    }
}
```

# 三、其他修改

1、底部tabber打开商城首页时，新增parentPage=TabBar；

2、h5判断，如果首页包含参数parentPage=TabBar，则打开二级页面时，使用50101打开新的webview，h5带parentPage=TabBar参数；

3、50101新增 secondaryPageURL ，需要打开页面的原始链接；
```
funcNo = 50101;
moduleName = mall;
params = {
    jumpURL = "ehtsec://log?pageCode=mhtsec_index&prePageCode=&cp=&deepread=0&eventId=31&openType=2",
    secondaryPageURL = "www/m/mall/inde.html?pageCode=mhtsec_index&prePageCode=&cp=&deepread=0&eventId=31&openType=2"
};
```
4、埋点功能号更改为使用60317，不再使用50101；

5、每次页面加载完毕（pageLoadComplete），使用60316，通知sdk页面修改、提供title给sdk、给sdk标识是否显示搜索按钮；
```
"funcNo": "60316",
"moduleName": "mall",
"params": {
    "events": "pageChange",
    "isShowSearchBtn": _curPageCode === "search/index" ? "0" : "1",
    "title": $curPage.attr("data-sdkPageTile") || "海通证券.e海通财"
}
```
6、app中页面头部部分内容隐藏，class包含sdk_hide_header的元素；
```
if ("1" == gconfig.platform || "2" == gconfig.platform) {
    var $hideHeader = $("#" + pageId_check + " .sdk_hide_header");
    if ($hideHeader.length !== 0) {
        $hideHeader.hide().css({"height": 0});
    }
}
```
7、sdk右上角按钮，调用60313，type  0或者无：打开客服（50101）；1：打开搜索  （h5的pageInit），tabbar上的商城首页多传递 parentPage=TabBar；
```
if (param.type && param.type == 0) {
    // 通知原生，打开客服
    _param = {
        "funcNo": "50101",
        "moduleName": "mall",
        "params": {
            "jumpURL": url
        },
    };
    require("external").callMessage(_param);
} else if (param.type == 1) {
    // h5处理，跳转到搜索页面
    if (param.parentPage === "TabBar") {
        _param = {"parentPage": "TabBar"};
    } else {
        _param = {};
    }
    var _curPageCode = appUtils.getSStorageInfo("_curPageCode");
    _curPageCode = _curPageCode ? _curPageCode : "mhtsec/index";
    utils.htPageInit(_curPageCode, "search/index", _param);//htPageInit中根据parentPage=TabBar区分打开50101或者直接做页面跳转.
}
```



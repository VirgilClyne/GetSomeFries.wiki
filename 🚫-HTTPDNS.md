## 简介
  * 阻止常见的 HTTPDNS 服务器列表/插件/模块

## 关于 HTTPDNS
  * HttpDNS是使用HTTP协议向DNS服务器的80端口进行请求，代替传统的DNS协议向DNS服务器的53端口进行请求。也就是使用Http协议去进行dns解析请求，将服务器返回的解析结果（域名对应的服务器IP），直接向该IP发起对应的API服务请求，代替使用域名。
    * LocalDNS劫持
      * 由于HttpDNS是通过 IP直接请求http获取服务器A记录地址，不存在向本地运营商询问Domain解析过程，所以从根本避免了劫持问题。
    * 平均访问延迟下降
      * 由于是IP直接访问省掉了一次Domain解析过程，（即使系统有缓存速度也会稍快一些“毫秒级”）通过智能算法排序后找到最快节点进行访问。
    * 用户连接失败率下降
      * 通过算法降低以往失败率过高的服务器排序，通过时间近期访问过的数据提高服务器排序，通过历史访问成功记录提高服务器排序。如果ip(a)访问错误，在下一次返回ip(b)或者ip(c) 排序后的记录。（LocalDNS很可能在一个ttl时间内（或多个ttl）都是返回记录)。

## 为什么阻止 HTTPDNS 请求/流量


## 安装链接
  * Loon:
    * 中国大陆 ASN
      * [ASN.China.list](../blob/auto-update/ruleset/ASN.China.list?raw=true "🌐ASN for Mainland China")
        * 在配置文件中`[Remote Rule]`段落引用此规则组，并将策略`DIRECT`替换为`你要是用的代理组名称`(一般保持直连`DIRECT`即可)。
          * ```
            https://raw.githubusercontent.com/VirgilClyne/GetSomeFries/auto-update/ruleset/ASN.China.list, policy=DIRECT, tag=🌐ASN for Mainland China, enabled=true
            ```
  * Surge:
    * 中国大陆 ASN
      * [~~ASN.China.sgmodule~~](../blob/main/sgmodule/ASN.China.sgmodule?raw=true "🌐ASN for Mainland China")
        * 因模块优先级始终高于配置文件，此模块无法实现策略置底的筛选分流效果，故不推荐使用此模块达成效果
      * [ASN.China.list](../blob/auto-update/ruleset/ASN.China.list?raw=true "🌐ASN for Mainland China")
        * 在配置文件中`[Rule]`段落引用此规则组，代替`GEOIP,CN,DIRECT`，并将策略`DIRECT`替换为`你要是用的代理组名称`(一般保持直连`DIRECT`即可)。
          * ```
            RULE-SET,https://raw.githubusercontent.com/VirgilClyne/GetSomeFries/auto-update/ruleset/ASN.China.list,DIRECT
            ```
    * Telegram ASN
      * [ASN.Telegram.list](../blob/main/ruleset/ASN.Telegram.list?raw=true "🌐ASN for Telegram Messenger Inc")
        * 在配置文件中`[Rule]`段落引用此规则组，并将策略`PROXY`替换为`你要是用的代理组名称`。
          * ```
            RULE-SET,https://raw.githubusercontent.com/VirgilClyne/GetSomeFries/main/ruleset/ASN.Telegram.list,PROXY
            ```
  * Stash:
    * 中国大陆 ASN
      * [ASN.China.stoverride](../blob/auto-update/stoverride/ASN.China.stoverride?raw=true "🌐ASN for Mainland China")

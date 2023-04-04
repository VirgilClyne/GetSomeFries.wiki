## 简介
  * 阻止常见的 HTTPDNS 服务器列表/插件/模块

## 关于 HTTPDNS
  * 匹配中国大陆ASN的域名与IP全部直连
    * 代替GeoIP方案，提供更准确的匹配结果
    * 中国大陆ASN列表详见:
      * https://bgp.he.net/country/CN
      * https://dnslytics.com/bgp/cn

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

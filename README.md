# ZtbWrt — Airoha AN758x PON 云编译
> 固件免费开源分享。如果帮你省了事、省了心，欢迎扫码支持一下 ☕ —— 您的每一份心意，都是本ID继续编译、持续更新的动力
>
> <img src="docs/donate.png" alt="赞赏码" width="240"/>

---
基于 P3TERX `Actions-OpenWrt` 模板重构，源码指向 [pbs05/ponwrt](https://github.com/pbs05/ponwrt)（默认分支 `master`），
## 支持的机型

| SoC | profile |
|-----|---------|
| AN7581 | `fiberhome_hg5382a` `fiberhome_hg5585f-ct` `fiberhome_hg5585f-cu` `gemtek_xg2010g` `nokia_xg-040g-md-ubi` `nokia_xg-040g-tf-ubi` `unionman_ung00a` `znxt_zn504xg-d` `znxt_zn515xg-d` |
| AN7583 | `nokia_xg-040g-mf` `nokia_xg-040g-mf-ubi` |

## Release 变体(强烈推荐 honk，dae，honk&dae2者一起)

- <s>openclash</s>：https://github.com/vernesong/OpenClash
- dae/honk： https://github.com/daeuniverse  https://github.com/daeuniverse/honk
  <br> honk内核可以去这个大佬的库下载 https://github.com/6106757-lab/honk-inbound
  <br> 有更多协议支持，比如xhttp
- 裸版

另荐nikki-concord插件：  
https://github.com/Vialibrex/concord  
https://github.com/user-7392/nikki-concord

注意，本hub编译的404大佬的honk自带v2ray的geoip/site库（/user/share/v2ray/），在honk启动时候加入变量引入使用。
配置可以参考https://github.com/QiuSimons/luci-app-daeuniverse说明

## 个性化说明
1. 默认优化参数是LAN2口是IPTV使用，类似ITV口，请不要连接上网使用，设置里面把iptv设置lan2口，br-lan会删掉LAN2
2. honk默认是不支持xhttp等等，如果有需要，可以自己替换/usr/bin/honk-core文件和doona面板，doona面板安装在那里取决你的配置 看/etc/daeuniverse/honk/config.d/api.dae (这个也要看/etc/daeuniverse/honk/config.dae )，honk配置可以看“七尺宇的视频和配置”，如果有需要，本ztb也可以分享出来
3. 大部分fork库里面的会动态优化根据CPU的核心，如果有啥问题欢迎修正
4. 不再编译openclash版本，请直接apk add 添加使用
5. 默认允许安装未签名的apk包，如果觉得不安全，请直接删除/etc/apk/config文件

### AN7583 带硬解AES功能，AN7581带软解

## ☕ 赞赏支持

固件为**免费开源**分享。如果您觉得好用，欢迎扫码支持一杯咖啡，让ZTB有动力持续维护、继续编译更新。

<img src="docs/donate.png" alt="赞赏码" width="240"/>



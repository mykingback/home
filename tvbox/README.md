# TVBox 接口整理

来源（每天自动抓取两个站，按地址去重、新的追加）：

- A 站：[https://526900.pages.dev/p/Sb3e96Z0](https://526900.pages.dev/p/Sb3e96Z0)（TVBox 接口中心）
- B 站：[https://tvbox.shenzjd.com/](https://tvbox.shenzjd.com/)（TvBox 资源导航）

每天自动抓取、测活、整理。任一站的接口有增减或换地址时，这里会自动跟着变。

- **更新时间：2026-12-20 03:41:55**
- **点播接口：58 个**（测活通过 55 个，未验证 0 个）
- **直播接口：114 个**（测活通过 95 个，未验证 2 个）
- **开车涩涩：1 个**（测活通过 1 个，未验证 0 个）
- **本次 B 站新追加：125 个**（地址在 A 站没有的）

## 直链（直接粘贴到 TVBox 里用）

- 点播：`https://raw.githubusercontent.com/mykingback/home/main/tvbox/vod.txt`
- 直播：`https://raw.githubusercontent.com/mykingback/home/main/tvbox/live.txt`
- 开车涩涩：`https://raw.githubusercontent.com/mykingback/home/main/tvbox/adult.txt`
- 完整数据（含全部镜像地址与测活状态）：`https://raw.githubusercontent.com/mykingback/home/main/tvbox/interfaces.json`

## 文件说明

- `vod.txt` / `live.txt` / `adult.txt`：`名称,接口地址`，每行一个接口，首选地址是测活通过的镜像
- `interfaces.json`：每个接口的全部镜像地址、测活状态、来源站、备注

## 注意

- “未验证”是指本次抓取的机器连不上该地址（可能是网络限制），不等于死了；在你自己的网络或电视上可能能用，标出来是提醒你先试一下
- 全死的接口不会出现在 txt 里，只在 interfaces.json 里有记录
- 测活只看接口能不能打开、是不是有效的 TVBox 配置，不保证里面每个源都能播

## 本次状态

- B 站新追加的接口：小米、菠菜园、香雅情、王二小7线、王二小6线、王二小2线、挺好、宝盒2线、高天流云_XYQ、少儿频道、高天流云、ray、源聚合站、软件小哥、凯弟3线、真六、老张、刺桐、Kimentanm、优选、Guovin1线、南风直播源、suxuang、地方直播2、cluntop、全球TV直播、TvLive、欧美大片直播、live1线、4GTV怡淳酒店梯子台湾节点720p、B站直播2线、裤佬体育直播备、夜空1、易发源有、gambiarras、B站直播、EPG直播、Kimentanm4线、电视家、全球直播、新加坡梯子、综合直播、裤佬斗鱼直播、有效期27年7月.php、电视直播、易发TV直播、Yoursmile、Ipv4、应该能看、YY轮播、PPV体育赛事直播.php、mlzlzj、虎牙一起看、斗鱼一起看、suxuang1线、无界UpdatedDaily版、斗鱼一起看1线、华视TV直播、世界杯、歌手直播、虎牙一起看1线、线路1、裤佬来疯直播、develop2021线、驸马影视电信专线、地方台直播、juli、华视界APP抓包.php、APTV、驸马影视移动专线、MV、没4K.php、很少、乌拉TV直播、挺好直播、Kimentanm3线、范明明需开启V6网络1线、线路5、游魂、俄罗斯源有、裤佬体育直播、Mytv、奥斯卡、经典电视剧、iptv直播、手动不知何时更新、裤佬TikTok直播、港奥台国际、裤佬IPTV直播、裤佬抖音直播、YY轮播1线、裤佬酷狗直播、初秋语、咪咕、FMMIPV6、台湾台、Guovin、国际TV、BMCH、B站直播1线、线路、develop202、范明明、YanG1线、综合直播1线.php、央视频、cluntoptest、薄荷直播、Tianmu、移动、联通、ipv63、yuan、综合直播3线、锋云直播、无界台标预览版、各大源合集、探花、范明明需开启V6网络、黄蚂蚁先锋推流源、韩国Panda直播、咪咕TV直播.php、咪咕直播、澜露TV、线路6
- 全死的点播接口：X4菠菜pro、X4更新专用接口、源聚合站
- 全死的直播接口：山东电信、北京腾讯、浙江电信、上海电信1、上海电信2、辽宁联通、广东电信、无界UpdatedDaily版、裤佬来疯直播、地方台直播、华视界APP抓包.php、咪咕、线路、develop202、央视频、无界台标预览版、咪咕TV直播.php
- 全死的开车涩涩：无
- 未验证的点播接口：无
- 未验证的直播接口：奥斯卡、裤佬抖音直播
- 未验证的开车涩涩：无

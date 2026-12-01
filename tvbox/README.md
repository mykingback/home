# TVBox 接口整理

来源（每天自动抓取两个站，按地址去重、新的追加）：

- A 站：[https://526900.pages.dev/p/Sb3e96Z0](https://526900.pages.dev/p/Sb3e96Z0)（TVBox 接口中心）
- B 站：[https://tvbox.shenzjd.com/](https://tvbox.shenzjd.com/)（TvBox 资源导航）

每天自动抓取、测活、整理。任一站的接口有增减或换地址时，这里会自动跟着变。

- **更新时间：2026-12-01 14:19:48**
- **点播接口：58 个**（测活通过 55 个，未验证 0 个）
- **直播接口：114 个**（测活通过 98 个，未验证 1 个）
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

- B 站新追加的接口：王二小7线、王二小6线、菠菜园、挺好、小米、真六、高天流云、ray、软件小哥、少儿频道、宝盒2线、刺桐、王二小2线、香雅情、高天流云_XYQ、老张、凯弟3线、源聚合站、YY轮播1线、应该能看、gambiarras、斗鱼一起看1线、虎牙一起看1线、手动不知何时更新、虎牙一起看2线、初秋语、咪咕直播3、咪咕TV直播、裤佬体育直播备、地方直播2、Yoursmile、移动、优选、欧美大片直播、全球TV直播、联通、develop202、薄荷直播、suxuang、范明明需开启V6网络、live1线、南风直播源、有效期27年7月.php、Kimentanm3线、斗鱼一起看2线、新加坡梯子、Guovin1线、挺好直播、suxuang1线、电视直播、PPV体育赛事直播.php、B站直播1线、线路1、裤佬体育直播、YanG1线、地方台直播、BMCH、Kimentanm、驸马影视电信专线、MV、Tianmu、无界UpdatedDaily版、YY轮播2线、世界杯、易发源有、YY轮播、B站直播2线、驸马影视移动专线、裤佬来疯直播、无界台标预览版、范明明需开启V6网络1线、奥斯卡、EPG直播、develop2021线、乌拉TV直播、锋云直播、ipv63、虎牙一起看、斗鱼一起看、APTV、TvLive、电视家、裤佬抖音直播、夜空1、没4K.php、很少、俄罗斯源有、裤佬IPTV直播、港奥台国际、Ipv4、线路3、4GTV怡淳酒店梯子台湾节点720p、Kimentanm4线、经典电视剧、全球直播、裤佬斗鱼直播、华视TV直播、FMMIPV6、B站直播、mlzlzj、各大源合集、游魂、裤佬酷狗直播、裤佬TikTok直播、综合直播2线、裤佬虎牙直播、cluntop、裤佬快手直播、歌手直播、咪咕直播、综合直播1线.php、探花、咪咕、Guovin、线路、cluntoptest、iptv直播、国际TV、综合直播3线、澜露TV、央视频、黄蚂蚁先锋推流源、台湾台、咪咕TV直播.php、韩国Panda直播
- 全死的点播接口：X4菠菜pro、X4更新专用接口、源聚合站
- 全死的直播接口：山东电信、北京腾讯、浙江电信、上海电信1、上海电信2、辽宁联通、广东电信、develop202、无界UpdatedDaily版、无界台标预览版、综合直播2线、咪咕、线路、央视频、咪咕TV直播.php
- 全死的开车涩涩：无
- 未验证的点播接口：无
- 未验证的直播接口：线路1
- 未验证的开车涩涩：无

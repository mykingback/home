# TVBox 接口整理

来源（每天自动抓取两个站，按地址去重、新的追加）：

- A 站：[https://526900.pages.dev/p/Sb3e96Z0](https://526900.pages.dev/p/Sb3e96Z0)（TVBox 接口中心）
- B 站：[https://tvbox.shenzjd.com/](https://tvbox.shenzjd.com/)（TvBox 资源导航）

每天自动抓取、测活、整理。任一站的接口有增减或换地址时，这里会自动跟着变。

- **更新时间：2026-12-19 03:53:38**
- **点播接口：58 个**（测活通过 55 个，未验证 0 个）
- **直播接口：113 个**（测活通过 96 个，未验证 1 个）
- **开车涩涩：1 个**（测活通过 1 个，未验证 0 个）
- **本次 B 站新追加：124 个**（地址在 A 站没有的）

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

- B 站新追加的接口：菠菜园、小米、香雅情、王二小6线、王二小7线、王二小2线、挺好、源聚合站、高天流云、宝盒2线、高天流云_XYQ、ray、少儿频道、软件小哥、真六、凯弟3线、老张、刺桐、地方直播2、Guovin1线、Kimentanm3线、suxuang1线、TvLive、cluntop、Kimentanm、南风直播源、欧美大片直播、suxuang、优选、新加坡梯子、live1线、PPV体育赛事直播.php、电视直播、EPG直播、全球直播、Yoursmile、全球TV直播、应该能看、电视家、裤佬体育直播备、Kimentanm4线、B站直播、手动不知何时更新、易发源有、4GTV怡淳酒店梯子台湾节点720p、歌手直播、YY轮播、易发TV直播、gambiarras、斗鱼一起看、虎牙一起看、综合直播、mlzlzj、Ipv4、无界UpdatedDaily版、有效期27年7月.php、iptv直播、裤佬抖音直播、APTV、华视TV直播、线路1、地方台直播、夜空1、juli、华视界APP抓包.php、斗鱼一起看1线、裤佬来疯直播、裤佬斗鱼直播、很少、没4K.php、俄罗斯源有、裤佬体育直播、线路5、乌拉TV直播、Mytv、范明明需开启V6网络1线、经典电视剧、世界杯、B站直播2线、驸马影视电信专线、develop2021线、驸马影视移动专线、线路、港奥台国际、挺好直播、MV、YY轮播1线、奥斯卡、虎牙一起看1线、裤佬IPTV直播、裤佬酷狗直播、裤佬TikTok直播、咪咕、初秋语、Guovin、B站直播1线、台湾台、develop202、范明明、综合直播1线.php、BMCH、Tianmu、YanG1线、联通、央视频、FMMIPV6、国际TV、薄荷直播、锋云直播、cluntoptest、移动、无界台标预览版、ipv63、综合直播3线、各大源合集、探花、yuan、黄蚂蚁先锋推流源、韩国Panda直播、咪咕TV直播.php、咪咕直播、线路6、澜露TV、范明明需开启V6网络
- 全死的点播接口：X4菠菜pro、X4更新专用接口、源聚合站
- 全死的直播接口：山东电信、北京腾讯、浙江电信、上海电信1、上海电信2、辽宁联通、广东电信、无界UpdatedDaily版、地方台直播、华视界APP抓包.php、裤佬来疯直播、咪咕、develop202、央视频、无界台标预览版、咪咕TV直播.php
- 全死的开车涩涩：无
- 未验证的点播接口：无
- 未验证的直播接口：线路
- 未验证的开车涩涩：无

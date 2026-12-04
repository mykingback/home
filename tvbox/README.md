# TVBox 接口整理

来源（每天自动抓取两个站，按地址去重、新的追加）：

- A 站：[https://526900.pages.dev/p/Sb3e96Z0](https://526900.pages.dev/p/Sb3e96Z0)（TVBox 接口中心）
- B 站：[https://tvbox.shenzjd.com/](https://tvbox.shenzjd.com/)（TvBox 资源导航）

每天自动抓取、测活、整理。任一站的接口有增减或换地址时，这里会自动跟着变。

- **更新时间：2026-12-04 12:58:16**
- **点播接口：58 个**（测活通过 55 个，未验证 0 个）
- **直播接口：120 个**（测活通过 102 个，未验证 3 个）
- **开车涩涩：1 个**（测活通过 1 个，未验证 0 个）
- **本次 B 站新追加：131 个**（地址在 A 站没有的）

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

- B 站新追加的接口：小米、菠菜园、王二小6线、王二小7线、挺好、高天流云、高天流云_XYQ、宝盒2线、香雅情、凯弟3线、ray、少儿频道、软件小哥、老张、真六、源聚合站、刺桐、王二小2线、YanG1线、初秋语、移动、Yoursmile、suxuang1线、全球TV直播、FMMIPV6、gambiarras、suxuang、应该能看、mlzlzj、B站直播1线、锋云直播、BMCH、斗鱼一起看1线、develop202、地方直播2、EPG直播、电视直播、Kimentanm、Ipv4、YY轮播1线、南风直播源、虎牙一起看1线、cluntop、易发源有、无界UpdatedDaily版、夜空1、Tianmu、新加坡梯子、优选、裤佬体育直播备、薄荷直播、欧美大片直播、4GTV怡淳酒店梯子台湾节点720p、华视TV直播、易发TV直播、B站直播、无界台标预览版、综合直播、TvLive、PPV体育赛事直播.php、YY轮播、ipv63、虎牙一起看、全球直播、联通、各大源合集、斗鱼一起看、线路3、APTV、歌手直播、咪咕直播3、电视家、Kimentanm4线、地方台直播、yuan、综合直播2线、挺好直播、有效期27年7月.php、live1线、乌拉TV直播、线路1、Kimentanm3线、juli、Guovin1线、裤佬斗鱼直播、很少、没4K.php、斗鱼一起看2线、B站直播2线、世界杯、develop2021线、线路2、驸马影视电信专线、范明明需开启V6网络1线、线路5、裤佬来疯直播、驸马影视移动专线、咪咕TV直播、俄罗斯源有、裤佬体育直播、Mytv、YY轮播2线、经典电视剧、MV、奥斯卡、范明明需开启V6网络、游魂、裤佬TikTok直播、虎牙一起看2线、裤佬抖音直播、裤佬IPTV直播、港奥台国际、裤佬虎牙直播、裤佬酷狗直播、线路、范明明、咪咕、综合直播1线.php、综合直播3线、Guovin、台湾台、cluntoptest、国际TV、央视频、黄蚂蚁先锋推流源、iptv直播、咪咕直播、探花、韩国Panda直播、澜露TV、咪咕TV直播.php
- 全死的点播接口：X4菠菜pro、X4更新专用接口、源聚合站
- 全死的直播接口：山东电信、北京腾讯、浙江电信、上海电信1、上海电信2、辽宁联通、广东电信、develop202、无界UpdatedDaily版、无界台标预览版、地方台直播、综合直播2线、线路、咪咕、央视频
- 全死的开车涩涩：无
- 未验证的点播接口：无
- 未验证的直播接口：很少、没4K.php、咪咕TV直播.php
- 未验证的开车涩涩：无

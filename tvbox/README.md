# TVBox 接口整理

来源（每天自动抓取两个站，按地址去重、新的追加）：

- A 站：[https://526900.pages.dev/p/Sb3e96Z0](https://526900.pages.dev/p/Sb3e96Z0)（TVBox 接口中心）
- B 站：[https://tvbox.shenzjd.com/](https://tvbox.shenzjd.com/)（TvBox 资源导航）

每天自动抓取、测活、整理。任一站的接口有增减或换地址时，这里会自动跟着变。

- **更新时间：2027-01-02 04:53:03**
- **点播接口：57 个**（测活通过 54 个，未验证 0 个）
- **直播接口：104 个**（测活通过 82 个，未验证 2 个）
- **开车涩涩：1 个**（测活通过 1 个，未验证 0 个）
- **本次 B 站新追加：114 个**（地址在 A 站没有的）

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

- B 站新追加的接口：菠菜园、小米、王二小7线、王二小6线、王二小2线、挺好、源聚合站、少儿频道、香雅情、高天流云、宝盒2线、凯弟3线、高天流云_XYQ、软件小哥、刺桐、真六、老张、Guovin1线、Ipv4、Yoursmile、YY轮播、Kimentanm、cluntop、gambiarras、4GTV怡淳酒店梯子台湾节点720p、TvLive、B站直播、电视直播、suxuang1线、地方直播2、南风直播源、易发源有、裤佬体育直播备、裤佬IPTV直播、虎牙一起看、Kimentanm5线、EPG直播、斗鱼一起看、无界UpdatedDaily版、线路1、APTV、优选、夜空1、新加坡梯子、电视家、PPV体育赛事直播.php、全球直播、live1线、驸马影视电信专线、驸马影视移动专线、歌手直播、线路5、YY轮播1线、B站直播2线、iptv直播、Kimentanm3线、挺好直播、Mytv、斗鱼一起看1线、世界杯、很少、没4K.php、裤佬斗鱼直播、虎牙一起看1线、综合直播、juli、经典电视剧、澜露TV、乌拉TV直播、俄罗斯源有、develop2021线、MV、港奥台国际、裤佬抖音直播、裤佬TikTok直播、裤佬酷狗直播、裤佬快手直播、移动、台湾台、联通、探花、范明明、ipv63、咪咕、线路、B站直播1线、develop202、FMMIPV6、综合直播1线.php、Tianmu、欧美大片直播、Kimentanm4线、YanG1线、yuan、suxuang、应该能看、mlzlzj、锋云直播、综合直播3线、Guovin、初秋语、cluntoptest、各大源合集、无界台标预览版、BMCH、国际TV、薄荷直播、咪咕直播、央视频、黄蚂蚁先锋推流源、线路6、范明明需开启V6网络1线、范明明需开启V6网络、咪咕TV直播.php
- 全死的点播接口：X4菠菜pro、X4更新专用接口、源聚合站
- 全死的直播接口：山东电信、北京腾讯、浙江电信、上海电信1、上海电信2、辽宁联通、广东电信、裤佬IPTV直播、无界UpdatedDaily版、裤佬斗鱼直播、裤佬抖音直播、裤佬TikTok直播、裤佬酷狗直播、裤佬快手直播、咪咕、线路、develop202、无界台标预览版、央视频、咪咕TV直播.php
- 全死的开车涩涩：无
- 未验证的点播接口：无
- 未验证的直播接口：PPV体育赛事直播.php、综合直播
- 未验证的开车涩涩：无

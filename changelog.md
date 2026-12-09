# 更新日志
## 2026-12-09

### 新增

- 沃尔玛 (__@Ianzb__)

### 贡献者

@damn

## 2026-10-31

### 移除

- mt管理器：此应用已适配沉浸 (__@Yuu518__)

### 贡献者

[@Yuu518](https://github.com/Yuu518)

## 2026-10-23

### 优化

- 微信 (__@abaaba123456__)

### 贡献者

@abaaba123456

## 2026-10-13

### 修复

- **订阅组合按系统版本区分**：HyperOS 4.x 只需社区规则源（官方规则由系统实时提供），HyperOS 4.0 以下（2.2 / 3.0 / 3.3）需同时订阅官方规则源（下方基底）+ 社区规则源（上方覆盖）；文档与模块首次启动的默认订阅已按此口径调整
- **`navBarVisibility`（手势提示线）仅在 HyperOS 4.0 生效**：3.3 及以下提示线由系统 / 桌面各自实现，模块侧 Hook 无法覆盖，已在文档中标注
- **同活动覆盖按样式对齐**：`merge.json` / 生成流程在做同一活动键覆盖时，显式给出样式就按「整样式替换」处理，样式变化会清理旧样式的 `color` / `sf_sampling_mode`，避免残留取值带到新规则上（`scripts/rule.py`）

## 2026-10-12

### 新增

- 支持应用级 `navBarVisibility` 字段（手势提示线 / 小白条显示控制）：`default`（跟随全局默认模式，默认值）、`alwaysShow`（始终显示）、`autoHide`（3 秒后自动隐藏）、`alwaysHide`（始终隐藏），详见 [document.md](document.md)
- 生成与校验流程同步支持该字段：`scripts/rule.py` 读写并显式写出默认值，`scripts/remove_duplicates.py` 补全缺失值，`scripts/validate_json.py` 校验取值合法性

### 优化

- **预置 19 个应用的手势提示线默认规则**（默认**始终隐藏**：日历、时钟、录音机、酷安、DeepSeek、支付宝、相册插件、相册、相册编辑、笔记、主题商店、天气、Kimi、ChatGPT、IT之家、KernelSU；默认**始终显示**：QQ、小红书、WhereToSleepInNJU）
- 规则文件为全部应用显式写出 `navBarVisibility`（默认 `default`），与 `hookExcluded` 的「生成时始终显式写出」约定保持一致
- 跨屏协同服务 (__@Ianzb__)

### 致谢

- 上述手势提示线默认规则参考并合并自开源项目 [HyperModifier](https://github.com/AritxOnly/HyperModifier)（作者 [@AritxOnly](https://github.com/AritxOnly)），在此致以诚挚感谢
- 同时感谢 HyperModifier 对模块「手势提示线」显示控制实现上的参考价值

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-10-06

### 优化

- 学习通 (__@Ianzb__)
- 美团 (__@Ianzb__)
- 闲鱼 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-09-28

### 变更

- `hookExcluded` **默认值改为 `true`**：默认不把模块注入第三方应用进程，避免被应用检测到 Hook；仅需应用进程内取色（非全屏 / 分屏采样）的应用才显式设为 `false`（详见 [document.md](document.md)）
- 规则数据（社区源 `rules/immerse_rules.json` 与官方源 `backup/backup.json`）已为全部应用显式写入 `hookExcluded: true`，使 **旧版本应用同样不再注入**模块
- 生成流程（`scripts/rule.py`、`scripts/remove_duplicates.py`）与校验（`scripts/validate_json.py`）统一保证： **所有应用始终显式写出 `hookExcluded`**，不再省略默认值

## 2026-09-27

### 新增

- 支持应用级 `hookExcluded` 字段：标记该应用不注入模块，用于会检测 Xposed 注入并主动退出的应用（详见 [document.md](document.md)）

### 优化

- 航旅纵横 (__@Ianzb__)
- 爱玩机工具箱 (__@Ianzb__)
- 学信网 (__@Ianzb__)
- 菜鸟 (__@damn__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)
@damn

## 2026-09-20

### 新增

- EMobile7 (__@damn__)

### 贡献者

@damn
[@Ianzb](https://github.com/Ianzb)

## 2026-09-09

### 新增

- WinPlay安装器 (__@Ianzb__)

### 优化

- 哔哩哔哩 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-08-26

### 优化

- 哔哩哔哩 (__@Yuu518__)

### 贡献者

[@Yuu518](https://github.com/Yuu518)

## 2026-08-23

### 新增

- EasyConnect (__@Ianzb__)
- 南京大学 (__@Ianzb__)

### 优化

- 美团 (__@Ianzb__)
- 航旅纵横 (__@Ianzb__)
- 小米商城 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-08-18

### 新增

- 模块使用基于官方格式修改后的新规则格式，在功能不变的情况下提高了简洁度

### 优化

- 哔哩哔哩 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-08-14

### 优化

- 社区规则源移除与官方规则源重复的活动规则，仅保留自定义规则；使用时需同时订阅官方规则源与社区规则源

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-08-02

### 优化

- 百度地图 (__@Ianzb__)
- 森空岛 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-07-15

### 优化

- 去哪儿旅行 (__@Ianzb__)
- 大麦 (__@Ianzb__)
- 夸克网盘 (__@Ianzb__)
- 美团 (__@Ianzb__)
- 哔哩哔哩 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-07-12

### 优化

- 考试宝 (__@Ianzb__)
- 大麦 (__@Ianzb__)
- 菜鸟 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-07-07

### 优化

- 支付宝 (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)

## 2026-07-04

### 新增

- 考试宝极速版 (__@Ianzb__)
- 考试宝 (__@Ianzb__)
- HMA-OSS (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-07-02

### 优化

- 百度地图 (__@Ianzb__)
- 百度网盘 (__@@Ianzb__)
- 向日葵远程控制 (__@Ianzb__)
- 抖音 (__@Ianzb__)
- 微信 (__@Ianzb__)
- 哔哩哔哩 (__@Ianzb__)

### 修复

- merge.json不会自动清空 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-07-01

### 优化

- 支持通过merge.json自动合并规则 (__@Ianzb__)
- 京东 (__@Ianzb__)
- 美团 (__@Ianzb__)
- 闲鱼 (__@Ianzb__)
- 淘宝 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-06-30

### 新增

- 东方航空 (__@Yuu518__)
- 四川航空 (__@Yuu518__)
- pixiv (__@Yuu518__)
- 库街区 (__@Yuu518__)
- 亚朵 (__@Yuu518__)

### 优化

- MT管理器 (__@Yuu518 @Ianzb__)
- MT管理器（测试版） (__@Yuu518 @Ianzb__)
- 爱玩机工具箱 (__@Yuu518__)
- 米游社 (__@Yuu518__)
- 森空岛 (__@Yuu518__)
- 哔哩哔哩 (__@Yuu518__)
- QQ音乐 (__@Yuu518__)

### 贡献者

[@Yuu518](https://github.com/Yuu518)
[@Ianzb](https://github.com/Ianzb)

## 2026-06-27

### 优化

- 现在会将官方配置和模块配置文件单独上传一份到服务器，并临时禁用模块zip打包 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-06-22

### 新增

- AuthKey提取器 (__@Ianzb__)

### 优化

- 拼多多 (__@Ianzb__)
- 京东 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-06-14

### 优化

- 同步官方260520配置文件 (__@Ianzb__)
- 修复规则合并脚本的一处逻辑错误 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-05-31

### 新增

- 五菱汽车 (__@Ianzb__)
- AIR-Look (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-05-29

### 优化

- 支付宝 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-05-23

### 新增

- 网鱼 (__@Ianzb__)

### 优化

- 拼多多 (__@Ianzb__)
- 小米运动健康 (__@Ianzb__)
- 小米商城 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-05-17

### 新增

- 体教联盟 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-05-16

### 新增

- 飞书 (__@Ianzb__)
- 悠悠有品 (__@Ianzb__)

### 优化

- 上汽大众 (__@Ianzb__)
- 大麦 (__@Ianzb__)
- 网易大神 (__@Ianzb__)
- 虎扑 (__@Ianzb__)
- 牛客 (__@Ianzb__)
- 拼多多 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-05-15

### 新增

- NoActive (__@Rainophey__)

### 优化

- 抖音 (__@Vistre__)
- 网易大神 (__@Vistre__)

### 贡献者

[@Rainophey](https://github.com/Rainophey)
[@Vistre](https://github.com/vistre)

## 2026-05-10

### 新增

- 有道翻译官 (__@Ianzb__)
- 步道乐跑 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-05-08

### 新增

- 微软必应 (__@Ianzb__)

### 优化

- 美团 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-05-07

### 新增

- 一汽大众 (__@Ianzb__)

### 优化

- 京东金融 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-05-03

### 新增

- 花小猪打车 (__@Vistre__)

### 优化

- 大众点评 (__@Vistre__)
- X (__@Vistre__)
- 哔哩哔哩 (__@CnBarrier__)

### 贡献者

[@CnBarrier](https://github.com/CnBarrier404)
[@Vistre](https://github.com/vistre)

## 2026-05-03

### 新增

- 追萝卜 (__@Ianzb__)
- 抖省省 (__@Ianzb__)

### 优化

- 小红书 (__@Ianzb__)
- 淘宝 (__@Ianzb__)
- 小米运动健康 (__@Ianzb__)
- 微信 (__@Ianzb__)
- 支付宝 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-05-02

### 新增

- 小米智能卡网页组件 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-05-01

### 新增

- Outlook (__@Ianzb__)
- 银联可信服务安全组件小米版本 (__@Ianzb__)

### 优化

- 抖音 (__@Ianzb__)
- 微信 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-04-29

### 新增

- 储存空间清理 (__@Ianzb__)
- 全球网测 (__@Ianzb__)
- Tyranor模拟器 (__@Ianzb__)
- RealSR放大图片 (__@Ianzb__)

### 优化

- 掌上无畏契约 (__@Ianzb__)
- 京东 (__@Ianzb__)
- 百度文库 (__@Ianzb__)
- 哔哩哔哩 (__@Ianzb__)
- 番茄免费小说 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-04-27

### 新增

- 麦当劳 (__@Ianzb__)
- 淘票票 (__@Ianzb__)

### 优化

- 同步官方260410配置文件 (__@Ianzb__)
- 抖音 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-04-26

### 新增

- 每日英语听力 (__@Ianzb__)
- 表盘自定义工具 (__@Ianzb__)
- SteamPY (__@Ianzb__)
- TIM (__@Yves9527__)
- 小灵龙 (__@Ianzb__)
- XMSLEEP (__@Ianzb__)
- Lyrico (__@Ianzb__)

### 优化

- Xbox (__@Ianzb__)
- 智学网教师端 (__@Ianzb__)
- 智学网 (__@Ianzb__)
- 智学网学生端 (__@Ianzb__)
- 一个木函 (__@Ianzb__)
- LX Music (__@Ianzb__)
- BubbleUPnP (__@Ianzb__)
- 百度 (__@Ianzb__)
- 支付宝 (__@Ianzb__)
- 信号检测仪 (__@Ianzb__)
- 中国联通 (__@Ianzb__)
- 航旅纵横 (__@Ianzb__)
- 阅读 (__@Ianzb__)
- 淘宝 (__@Ianzb__)
- 学习通 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)
[@Yves9527](https://github.com/Yves9527)

## 2026-04-25

### 新增

- 阅读新包名 (__@Ianzb__)
- 墨墨背单词 (__@Ianzb__)
- Google Chrome (__@Ianzb__)
- 中兴智慧生活 (__@Ianzb__)
- 开盘红 (__@Ianzb__)

### 优化

- 阅读 (__@Ianzb__)
- 和多号 (__@Ianzb__)
- QQ (__@Ianzb__)
- 起点读书 (__@Ianzb__)
- 掌上无畏契约 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-04-24

### 新增

- 奇瑞汽车 (__@Ianzb__)
- 上汽大众 (__@Ianzb__)

### 优化

- 招商银行 (__@Ianzb__)
- 百度 (__@Ianzb__)
- 百度极速版 (__@Ianzb__)
- 中国建设银行 (__@Ianzb__)
- EDIFIER Connect (__@Ianzb__)
- 森空岛 (__@Ianzb__)
- 快手极速版 (__@Ianzb__)
- 汽水音乐 (__@Ianzb__)
- 快手 (__@Ianzb__)
- 抖音 (__@Ianzb__)
- 微信 (__@Ianzb__)
- 网易云音乐 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-04-22

### 优化

- QQ (__@CnBarrier404__)
- 网易云音乐 (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)

## 2026-04-16

### 新增

- Share (__@CnBarrier404__)

### 优化

- 锤子便签 (__@Yves9527__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)
[@Yves9527](https://github.com/Yves9527)

## 2026-04-15

### 新增

- 微博国际版 (__@Yves9527__)
- 锤子便签 (__@Yves9527__)

### 贡献者

[@Yves9527](https://github.com/Yves9527)

## 2026-04-12

### 新增

- 微博国际版 (__@Yves9527__)
- 锤子便签 (__@Yves9527__)

### 贡献者

[@Yves9527](https://github.com/Yves9527)

## 2026-04-12

### 新增

- 扇贝知卡 (__@CnBarrier404__)

### 优化

- 抖音 (__@Ianzb__)
- 起点读书 (__@Ianzb__)
- 微信 (__@Ianzb__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)
[@Ianzb](https://github.com/Ianzb)

## 2026-04-11

### 新增

- EDIFIER Connect (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-04-08

## 优化

- 阿里巴巴 (__@Rainophey__)
- 微信 (__@Rainophey__)

### 贡献者

[@Rainophey](https://github.com/Rainophey)

## 2026-04-05

## 新增

- 酷我音乐 (__@CnBarrier404__)
- Geekbench 6 (__@Rainophey__)
- 手机性能排行 (__@Rainophey__)

## 优化

- 微信 (__@Rainophey__)
- 网易云音乐 (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)
[@Rainophey](https://github.com/Rainophey)

## 2026-04-04

## 新增

- 搜狗输入法 (__@Rainophey__)

### 贡献者

[@Rainophey](https://github.com/Rainophey)

## 2026-03-30

### 新增

- 和包 (__@CnBarrier404__)
- 悦享校园 (__@CnBarrier404__)
- 魔镜慧眼 (__@KIITTID__)
- 返利 (__@KIITTID__)

### 优化

- 重新添加自动排序功能 (__@Ianzb__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)
[@Ianzb](https://github.com/Ianzb)
[@KIITTID](https://github.com/KIITTID)

## 2026-03-28

### 新增

- MusicFree (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)

## 2026-03-26

### 优化

- 喜马拉雅 (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)

## 2026-03-23

### 优化

- 支持音量键手动选择适配模式 (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)

## 2026-03-22

### 优化

- 重构优化大量逻辑，支持在模块信息中显示配置状态，支持3.0和3.3规则分开处理 (__@Ianzb__)
- 移除单独的适配列表 (__@Ianzb__)
- 抖音 (__@Ianzb__)
- 夸克 (__@Ianzb__)
- 支付宝 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-03-16

### 优化

- 淘宝闪购 (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)

## 2026-03-15

### 优化

- 淘宝主页 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-03-10

### 优化

- 迁移更新功能至个人服务器 (__@Ianzb__)

### 移除

- 森空岛 (__@CnBarrier404__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)
[@CnBarrier404](https://github.com/CnBarrier404)

## 2026-03-09

### 优化

- 整理工作流代码，取消机器人Release提交 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-03-07

### 优化

- 微信 (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)

## 2026-03-01

### 优化

- 同步官方260129配置文件 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-02-10

### 优化

- 中国联通 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-02-09

### 优化

- 微信 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-02-08

### 优化

- 微信 (__@Ianzb__)
- 哔哩哔哩 (__@Ianzb__)
- 网易云音乐 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-02-07

### 新增

- 森空岛 (__@Ianzb__)

### 优化

- 小黑盒 (__@Ianzb__)
- 拼多多 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-01-27

### 新增

- MX 播放器专业版 (__@CnBarrier404__)

### 优化

- 哔哩哔哩 (__@CnBarrier404__)
- 小黑盒 (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)

## 2026-01-26

### 新增

- 开盘啦 (__@Ianzb__)

### 移除

- 欢律 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-01-25

### 重构

- 适配HyperOS 3.3，重构格式转换脚本，支持三种格式任意转换/拼接。

### 新增

- DVPL 转换器 (__@Ianzb__) (#46)
- 欢律 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-01-22

### 新增

- 旅法师营地 (__@miaonai__)
- 1DM+ (__@Ianzb__) (#43)
- MT管理器（测试版） (__@Ianzb__) (#45)

### 贡献者

[@miaonai](https://github.com/miaonai)
[@Ianzb](https://github.com/Ianzb)

## 2026-01-19

### 优化

- 微信 (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)

## 2026-01-10

### 优化

- 修复模块可能卸载不干净的Bug (__@Ianzb__)
- 修复备份标记逻辑错误的Bug (__@Ianzb__)
- 修复配置保活逻辑错误的Bug (__@Ianzb__)
- 微信 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-01-03

### 新增

- CIT (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2026-01-01

### 重构

- 适配HyperOS 3.0，新增格式转换脚本，支持自动切换json模式和xml模式 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2025-12-14

### 新增

- 天学网学生 (__@Ianzb__)
- 天学网教师 (__@Ianzb__)

### 优化

- 钱包 (__@Ianzb__)

### 移除

- 创建快捷方式 - 底栏显示异常 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2025-12-14

### 新增

- Epic Games (__@Ianzb__)
- Xbox (__@Ianzb__)
- YouTube (__@Ianzb__)
- Google Earth (__@Ianzb__)
- 澎湃工具箱 (__@Ianzb__)
- 阅读 (__@Ianzb__)
- 资源猫 (__@Ianzb__)
- 淘客猫 (__@Ianzb__)
- Reqable (__@Ianzb__)
- Startum (__@Ianzb__)
- 一个木函 (__@Ianzb__)
- 钱包 (__@Ianzb__)
- RoseLink (__@Ianzb__)
- 设置（Sui模块） (__@Ianzb__)
- Fuck for VIP (__@Ianzb__)
- 哔哩漫游 (__@Ianzb__)
- QAuxiliary (__@Ianzb__)
- WAuxiliary (__@Ianzb__)

### 优化

- BubbleUPnP (__@Ianzb__)
- 信号检测仪 (__@Ianzb__)
- 123云盘 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2025-10-19

### 优化

- QQ (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2025-10-10

### 新增

- Edge Beta (__@Ianzb__)
- Edge Canary (__@Ianzb__)
- Edge Dev (__@Ianzb__)

### 优化

- Edge (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2025-10-06

### 新增

- 哔哩哔哩 - 浏览器页面上滑底栏变黑 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2025-09-29

### 新增

- 云班课 (__@QNquenan__)

### 贡献者

[@QNquenan](https://github.com/QNquenan)

## 2025-09-28

### 新增

- 小黑盒 (__@CnBarrier404__)

### 移除

- 网易云音乐 - 主页底栏显示异常 (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)

## 2025-09-27

### 优化

- 哔哩哔哩 - 直播间无法发送弹幕 (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)

## 2025-09-21

### 优化

- 自动生成更新日志 (__@Ianzb__)
- 修复自动更新xml的工作流 (__@Hz6826__)
- 修改XML格式检测方式 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)
[@Hz6826](https://github.com/Hz6826)
[@CnBarrier404](https://github.com/CnBarrier404)

## 2025-09-18

### 优化

- 改进目标文件检查逻辑 (__@Seyud__)
- 添加系统版本验证 (__@Seyud__)
- 重构脚本逻辑 (__@Seyud__)

### 贡献者

[@Seyud](https://github.com/Seyud)

## 2025-09-16

### 优化

- 百度地图 (__@Ianzb__)
- 微信 (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)
[@Ianzb](https://github.com/Ianzb)

## 2025-09-15

### 新增

- KonaBess (__@CnBarrier404__)
- Steam (__@CnBarrier404__)
- 创建快捷方式 (__@ChenXiaoming233__)
- 取件助手 (__@ChenXiaoming233__)
- 什么值得买 (__@ChenXiaoming233__)
- 西窗烛 (__@ChenXiaoming233__)
- 中国电信 (__@ChenXiaoming233__)
- 中国广电 (__@ChenXiaoming233__)
- 中国建设银行 (__@ChenXiaoming233__)
- 中国联通 (__@ChenXiaoming233__)
- 中国移动 (__@ChenXiaoming233__)
- 最会买 (__@ChenXiaoming233__)
- 知乎日报 (__@ChenXiaoming233__)

### 优化

- Edge (__@ChenXiaoming233__)
- Github (__@ChenXiaoming233__)
- Thanox (__@ChenXiaoming233__)
- 大众点评 (__@ChenXiaoming233__)
- 微信 (__@ChenXiaoming233 @CnBarrier404__)

### 贡献者

[@ChenXiaoming233](https://github.com/ChenXiaoming233)
[@CnBarrier404](https://github.com/CnBarrier404)

## 2025-09-14

### 优化

- Github (__@Ianzb__)
- 番茄免费小说 (__@Ianzb__)
- 米游社 (__@CnBarrier404__)
- 一木记账 (__@Ianzb__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)
[@Ianzb](https://github.com/Ianzb)

## 2025-09-13

### 新增

- 米游社 (__@CnBarrier404__)
- 一木记账 (__@Ianzb__)

### 优化

- Edge (__@Ianzb__)
- Seestar (__@Ianzb__)
- 九号出行 (__@CnBarrier404__)
- 掌上无畏契约 (__@Hz6826__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)
[@Hz6826](https://github.com/Hz6826)
[@Ianzb](https://github.com/Ianzb)

## 2025-09-12

### 新增

- 123云盘 (__@ChengXiaoming233__)
- Edge (__@ChengXiaoming233__)
- Thanox (__@ChengXiaoming233__)
- To Do (__@ChengXiaoming233__)
- 百词斩 (__@ChengXiaoming233__)
- 百度网盘 (__@ChengXiaoming233__)
- 哔哩哔哩 (__@ChengXiaoming233__)
- 滴滴出行 (__@ChengXiaoming233__)
- 大众点评 (__@ChengXiaoming233__)
- 番茄ToDo (__@ChengXiaoming233__)
- 航旅纵横 (__@ChengXiaoming233__)
- 京东 (__@ChengXiaoming233__)
- 交互百词斩 (__@ChengXiaoming233__)
- 美团 (__@ChengXiaoming233__)
- NGA 玩家社区 (__@ChengXiaoming233__)
- 牛客 (__@ChengXiaoming233__)
- 钱迹 (__@ChengXiaoming233__)
- 淘宝 (__@ChengXiaoming233__)
- 同花顺 (__@ChengXiaoming233__)
- 铁路12306 (__@ChengXiaoming233__)
- 闲鱼 (__@ChengXiaoming233__)
- 易班 (__@ChengXiaoming233__)
- 支付宝 (__@ChengXiaoming233__)
- 中国大学 MOOC (__@ChengXiaoming233__)
- 志愿汇 (__@ChengXiaoming233__)

### 优化

- QQ (__@ChengXiaoming233__)
- 百度 (__@Ianzb__)
- 微信 (__@ChengXiaoming233__)

### 贡献者

[@ChengXiaoming233](https://github.com/ChengXiaoming233)
[@Ianzb](https://github.com/Ianzb)

## 2025-09-10

### 新增

- 九号出行 (__@CnBarrier404__)
- 音乐标签 (__@CnBarrier404__)

### 贡献者

[@CnBarrier404](https://github.com/CnBarrier404)

## 2025-09-08

### 移除

- 铁路12306 (__@Seyud__)

### 贡献者

[@Seyud](https://github.com/Seyud)

## 2025-09-07

### 新增

- DevCheck (__@Ianzb__)

### 优化

- 百度 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2025-09-06

### 新增

- USB摄像头 (__@Ianzb__)

### 优化

- 闲鱼 (__@Seyud__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)
[@Seyud](https://github.com/Seyud)

## 2025-09-05

### 新增

- 小米WiFi (__@Seyud__)

### 优化

- 微信 (__@Seyud__)

### 贡献者

[@Seyud](https://github.com/Seyud)

## 2025-08-27

### 新增

- WiFiman (__@Seyud__)
- 渝通行 (__@Seyud__)
- Minecraft DLC Free (__@Ianzb__)
- 小米运动健康 (__@Ianzb__)

### 贡献者

[@Seyud](https://github.com/Seyud)
[@Ianzb](https://github.com/Ianzb)

## 2025-08-23

### 新增

- 米家 (__@Ianzb__)
- 文小言 (__@Ianzb__)
- 小米商城 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2025-08-22

### 新增

- 甲壳虫 ADB 助手 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

## 2025-08-21

### 新增

- Activity Manager (__@Ianzb__)
- BubbleUPnP (__@Ianzb__)
- DSU Sideloader (__@Ianzb__)
- Guise (__@Ianzb__)
- Kernel Flasher (__@Ianzb__)
- LX Music (__@Ianzb__)
- Scene (__@Ianzb__)
- 爱玩机工具箱 (__@Ianzb__)
- 百度地图 (__@Ianzb__)
- 百度翻译 (__@Ianzb__)
- MT 管理器 (__@Ianzb__)
- 完美图标计划 (__@Ianzb__)
- 学而思 (__@Ianzb__)
- 学而思启蒙 (__@Ianzb__)
- 信号检测仪 (__@Ianzb__)
- 小米电子邮件 (__@Ianzb__)
- 向日葵远程控制 (__@Ianzb__)
- 希望优课 (__@Ianzb__)
- 阅读 (__@Ianzb__)
- 自动点击器 (__@Ianzb__)
- 智学网 (__@Ianzb__)
- 智学网教师端 (__@Ianzb__)
- 智学网学生端 (__@Ianzb__)

### 贡献者

[@Ianzb](https://github.com/Ianzb)

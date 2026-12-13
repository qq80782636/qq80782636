[![中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3%20%E4%B8%AD%E6%96%87%E7%89%88-%E7%82%B9%E8%BF%99%E9%87%8C-red?style=for-the-badge)](README_CN.md) [![English](https://img.shields.io/badge/EN-English-blue?style=for-the-badge)](README.md)

# 宝马NBT 无线CarPlay 全套开源方案

**给2013-2016年的老宝马，带来不输新款车的CarPlay体验。**

钥匙解锁，车机悄然准备就绪；坐进车里按下启动键，导航、音乐、电话已经在屏幕上等你。iPhone上车即连，中控旋钮、方向盘按键、液晶仪表全部联动——就像这台车出厂就该有的样子。

适用：宝马F底盘原厂NBT主机（5系F18、3系F30、X5 F15等，2013-2016）。全程中文教程，实车验证。

## 两个项目，一套方案

### 1️⃣ [nbt-carplay-headunit-cn](https://github.com/qq80782636/nbt-carplay-headunit-cn) — 车机端：有线CarPlay中文增强版

刷进车机的CarPlay核心（iPhone插线即用，配下面的无线桥即变无线），在国外原版基础上为中文用户深度定制：

- **液晶仪表中文导航**——路名终于不是乱码，转弯提示看得懂
- **全中文界面**——菜单、音量弹窗、设置页全部汉化
- **按键定制**——长按进主屏、语音键秒醒Siri、电话键直达最近通话
- **顽疾修复**——倒车花屏、音乐爆音、切歌音量突变，逐项实车验证修复
- 一键安装器+小白图文教程，装过原版的三分钟升级

### 2️⃣ [nbt-carplay-wireless-bridge](https://github.com/qq80782636/nbt-carplay-wireless-bridge) — 无线桥：把有线变无线（摆脱数据线）

**上车即连，手机都不用掏。**

钥匙按解锁的瞬间板子就通电启动，你拉开车门坐进去、按下启动键——CarPlay已经停在屏幕上等你。没有数据线，不用手动点连接，体验和原厂无线CarPlay一模一样。

- 一块 Radxa ZERO 3W 主板+TF卡，刷入镜像即用，藏在扶手箱或主机后面完全无感
- **冷启动约11秒就位，比车机开机还快**；音质无延迟无衰减
- 中英文教程，Windows 7-11一键写入工具

## 实车验证

2026年12月起在2017款宝马5系（F18）上每日自用：每个按键映射、每项修复都在真实用车场景反复验证过，不是纸上谈兵。

## 致谢

站在巨人肩膀上：[valinet](https://github.com/valinet/nbt-android-auto) 完成了原版项目的几乎所有核心工作，[JayJay3071](https://github.com/JayJay3071/nbt-android-auto) 做了整合与安装器。本项目是中文增强分支。

---

**觉得好用就点个 Star，分享给身边开老款宝马的朋友。打赏请移步 [ko-fi.com/80782636](https://ko-fi.com/80782636)**

# 未来已来

> **记录今天，管理未来。**

一个面向个人的日常管理与成长记录工具：**待办、日历、工作记录、便签备忘、加班调休、月度回顾**，都放在同一个地方。

它不只是用来记考勤。更重要的是，你能看见自己今天做了什么、这周推进了什么、这个月积累了什么。


## 它是什么

未来已来把“记录”和“管理”放在一起：

- **待办**：今天要做什么，分工作、个人、学习，支持优先级和置顶；
- **日历**：哪天上什么班、做了什么、有哪些待办，一眼看到；
- **当天记录**：工作内容、备注、打卡时间、加班和调休都留在当天；
- **便签备忘**：任务背后的上下文、链接、想法，可以写得更详细；
- **台账**：加班时长、报加班费额度、调休余额和历史结转；
- **月报**：把一个月的工作与出勤整理成可导出的 Excel；
- **多端同步**：macOS、Windows、Android 使用同一份数据，可选坚果云 WebDAV。

它不是番茄钟，也不给你打“效率分”。它更像一本能回看的个人工作与生活记录本。

## 三端界面

<p align="center">
  <a href="广告图/macOS.png"><img src="广告图/macOS.png" width="32%" alt="未来已来 macOS" /></a>
  &nbsp;
  <a href="广告图/Windows.png"><img src="广告图/Windows.png" width="32%" alt="未来已来 Windows" /></a>
  &nbsp;
  <a href="广告图/Android.png"><img src="广告图/Android.png" width="32%" alt="未来已来 Android" /></a>
</p>

<p align="center"><sub>macOS · 总览 / 月历 / 台账　　Windows · 同一套桌面界面　　Android · 今天 / 日历 / 台账</sub></p>

## 一天可以怎么用

**早上打开「今天」**

看到今天的工作、个人、学习待办，按优先级排好；置顶的事情放在最上面。

**白天在「待办」里推进**

点圆圈就完成，变灰并进入“已完成”；再点一次恢复。右键或三点按钮可以调整日期、优先级、板块，也可以打开便签写上下文。

**做完一件事，顺手留下记录**

右键「标记完成并追加到当天工作内容」，任务会自动完成，标题进入当天工作记录，一行一个。删除待办时，对应记录也会同步移除。

**晚上打开日历回看**

某一天做了什么、当天有哪些待办、加班和调休是什么状态，都在当天抽屉里。

**月底导出**

出勤、加班、调休和每日明细一起导出 Excel；上报版和完整版分开。

## 核心功能

### 今日待办

- 工作 / 个人 / 学习三个默认板块；
- 高 / 中 / 低优先级，未完成按置顶和优先级排序；
- 点对勾完成，进入已完成分组；再点一次恢复；
- 右键菜单：日期、优先级、置顶、移动板块、创建副本、复制文字、查看当天、追加当天记录、删除；
- 任务详情可写多行便签，汇总在「备忘」页签；
- 完成、删除、恢复都会同步到日历和当天记录。

### 日历与当天记录

- 月历显示上班、休息、加班、调休、请假、出差、培训等状态；
- 法定节假日、调休补班、农历、节气和小节日；
- 日历格子底栏显示当天待办数量和出勤数字，不与日期文字重叠；
- 点开某一天，可以看当天工作内容、备注、打卡、待办和加班调休。

### 工作记录与便签

- 每天可写工作内容、备注和打卡时间；
- 待办可以关联到当天工作内容；
- 任务详情支持标题、日期、板块、优先级和多行便签；
- 「备忘」页签集中查看所有带便签的任务。

### 加班与调休

- 工作日加班 2h = 0.25 天、4h = 0.5 天；3h 按 2h 算，1h 不计；
- 周末半天 = 0.5 天、全天 = 1 天；
- 每月报加班费额度默认 3 天，可在设置中自定义；
- 节假日/值班可选择“报加班费”或“转调休”；
- 调休按加班日期“先加先抵”，支持多笔组合；
- 自定义假期额度、历史结转、年度清零；
- 不允许透支，也不允许先休后加。

### 月报与数据

- 月报导出 Excel：上报版保留符号和统计，完整版带抵扣明细和每日明细；
- 数据默认保存在本机，不上传服务器；
- 可选坚果云 WebDAV 同步，支持同步存档、冲突说明和恢复；
- 支持 JSON 备份、导入和自动备份。

## 下载

- [GitHub Releases](https://github.com/zhanglinglingc/weilai-kaoqin-releases/releases/latest)
  - macOS：`weilai-kaoqin-1.3.24-arm64.dmg`
  - Windows：`weilai-kaoqin-Setup-1.3.24.exe`
  - Android：`weilai-kaoqin-mobile-1.3.24.apk`
- 校验：[SHA256SUMS-1.3.24.txt](https://github.com/zhanglinglingc/weilai-kaoqin-releases/releases/download/v1.3.24/SHA256SUMS-1.3.24.txt)

> 安装包未做代码签名。macOS 首次打开如提示“已损坏”，见下方修复说明。
> Android 为 debug 签名，首次安装需允许“安装未知应用”。

## 1.3.24 主要更新

- 修复加班不足有效门槛时，“计入调休”被错误显示为“不计入调休”；
- 任何“计入调休”的加班记录都能手动修改获得天数，默认仍按规则折算；
- 修改报加班费额度后，台账、日历和设置页的说明同步更新；
- 超出额度时明确提示，并引导按日期重新分配；
- 移除坚果云账号前增加二次确认。

## 坚果云同步

默认关闭，使用你自己的坚果云 WebDAV，不需要应用服务器。

### 开启

在「设置 → 坚果云同步」填写：

- 服务器：`https://dav.jianguoyun.com/dav/`
- 账号：坚果云账号
- 应用密码：坚果云生成的 WebDAV 应用密码

### 自动与手动

- 启动后自动同步一次；
- 保存后延迟合并，避免频繁请求；
- 设置页可手动立即同步；
- 支持同步存档，默认保留最近 5 次。

### 同步规则

- 按记录 ID 合并，同一字段以更新时间较新的为准；
- 设置按字段合并；
- 两边同时修改时会显示可读冲突说明，可以保留本机或云端版本；
- 同步失败不会影响本地使用，错误会保留在同步日志里。

## 数据位置

macOS：

```text
~/Library/Application Support/未来已来/attendance.json
~/Library/Application Support/未来已来/backups/
~/Library/Application Support/未来已来/logs/
```

Windows：

```text
%APPDATA%\未来已来\
```

旧版数据目录：

```text
macOS：~/Library/Application Support/未来已来考勤系统/
Windows：%APPDATA%\未来已来考勤系统\
```

升级后首次启动会自动迁移旧数据，原目录保留。

## 源码目录

```text
src/
  main/        Electron 主进程：数据、Excel、同步、窗口
  preload/     IPC 暴露
  renderer/    桌面端 React 界面
  shared/      三端共用的类型、规则、同步逻辑
mobile/
  src/         Android React 界面
  android/     Capacitor Android 工程
广告图/        三端广告图与原始截图
docs/          旧版素材与说明
```

## 开发

```bash
cd app
pnpm install
pnpm dev          # 桌面端
pnpm test         # 规则与同步测试
pnpm build        # 构建桌面端
```

手机端：

```bash
cd app/mobile
pnpm install
pnpm dev
pnpm build
pnpm exec cap sync android
```

## 打包

### macOS

```bash
cd app
pnpm build
pnpm exec electron-builder --mac dmg --arm64 --publish never
```

### Windows

```bash
cd app
pnpm build:win
```

### Android

```bash
cd app/mobile
pnpm build
pnpm exec cap sync android
cd android
./gradlew assembleDebug
```

### 发布

推送 `v*` 标签后，GitHub Actions 会构建 macOS 和 Windows 安装包并创建 Release；Android APK 可手动构建后上传。

## macOS 提示“已损坏”

安装后如果系统提示“已损坏”或“无法验证开发者”，在终端执行：

```bash
sudo xattr -rd com.apple.quarantine "/Applications/未来已来.app"
```

也可以使用 DMG 内的「已损坏修复.command」。

## 规则口径

- 默认工作日：09:00–18:00，午休 12:00–13:30；可在设置中修改；
- 工作日加班：2h = 0.25 天，4h = 0.5 天；3h 按 2h 算；
- 周末/节假日加班：半天 = 0.5 天，全天 = 1 天；
- 默认每月报加班费额度 3 天，可按 0.5 天调整；
- 调休按“先加先抵”消耗最早批次；
- 每年 12 月 31 日后未使用额度自动过期；
- 出勤从设置的开始记录月份开始统计。

## 说明

- 个人使用，月报只显示姓名，不出现组织名称；
- 数据默认保存在本机；开启坚果云同步后才会上传到你的云盘；
- 不追求“效率评分”，重点是记录、回看和管理自己的节奏。

---

如果这个工具对你有帮助，欢迎在 GitHub 点一个 Star。

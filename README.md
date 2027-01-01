# FloatCorner · 角落小窗

供 [jinsb](https://github.com/34306/jinsb) 内置 MilkyWay 使用的实验性手势插件，当前版本为 0.2.2。**此版本尚未在 iPhone 上验证**。已完成桌面模拟测试，实际手势识别、卡片动画和切换到浮窗的效果取决于系统版本、机型和 jinsb 运行环境。

## 更新到 0.2.2

已添加过源的用户，打开 **Sources** 下拉刷新，点 **UPDATE**，确认显示 0.2.2。关闭并重新打开 jinsb，回首页点 **Inject**。

本版修复了首次开窗前手势一直等待的问题。MilkyWay 容器就绪后就能注册手势，无需先手动打开浮窗。正常直上滑仍由系统处理。请从底部正中向上滑，不松手转向右上角，在出现「松手变小窗」提示时松开。

在 Log 中查找 `FloatCorner 0.2.2`。启动时短暂出现「等待 MilkyWay 启动」是正常的。可依次检查「MilkyWay 容器就绪」「系统手势已注册」「收到上滑」「右上角松手」「已请求 MilkyWay 开窗」「已放到右上角」。如果没有成功，只需保留这些相关行以及「入口未注册」或「未开窗」的具体提示。

## 添加插件源

在 jinsb 的 **Sources** 页面点 **＋**，粘贴下面的完整地址。

```text
https://raw.githubusercontent.com/moploe/FloatCorner-jinsb/main/repo.json
```

1. 打开刚添加的源，在 FloatCorner 旁点 **GET**。如已安装旧版，点 **UPDATE**。
2. 确认在 Tweaks 里已开启 **MilkyWay** 和 **FloatCorner**，并在 Log 右上角设置中启用 **Stay without jinsb**。
3. 回首页点 **Inject**。升级后如仍运行旧版本，先关闭并重新打开 jinsb，再点 Inject。测试时保持 jinsb 运行。

## 手势

- 打开一个 App，从系统 Home 指示条中间向上滑，保持按住并拖到右上角，出现「松手变小窗」时松手。拖回目标区外松手会取消收窗，系统仍可处理原来的 Home 或多任务手势。
- 轻点迷你窗展开，拖动标题中央移动。拖四条边可以等比调整大小，达到上限后再往外拖约 32 点并松手，可尝试切回全屏。双击迷你窗或标题中央也可还原。
- 再打开另一个 App，重复收窗手势可试用双小窗。暂不支持同一个 App 的多个窗口。

## 兼容性与停用

插件没有额外的底部横条。它请求和系统 Home 手势同时识别。只有识别到右上拖动并匹配到当前应用的系统卡片，才会尝试调整卡片动画。不能匹配时保留系统动画。松手后需等 iOS 离开前台 App，再请求 MilkyWay 开窗，可能短暂显示桌面。切回全屏会关闭小窗并重新唤起原 App，页面能否保留由 App 和系统决定。

需要支持常驻脚本的运行环境及其 `newClass` 接口。若常驻接口缺失，插件不加载手势。若仅系统手势不可用，可从多任务界面长按 App 卡片建立 MilkyWay 小窗，单独测试四边缩放。日志中可搜索 `FloatCorner`。

建议在测试设备上使用，提前保存工作。插件在系统桌面进程中运行，可能与系统手势冲突或导致桌面重启。如遇异常，关闭 FloatCorner，必要时在 jinsb 里使用 Respring。首次测试请勿开启自动重试。

源文件 `repo.json` 直接包含插件脚本及设置定义。参考 [jinsb 的插件模板](https://github.com/34306/jinsb/tree/388ee8c595b944d7ebfc4193faa67a1845eb02a7/source_template) 和 [MilkyWay 的窗口接口](https://github.com/34306/jinsb/tree/388ee8c595b944d7ebfc4193faa67a1845eb02a7/tweak_sources/MilkyWay)。

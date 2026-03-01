<h1 align="center">MaaZeroFrameAction</h1>
<p align="center">
  明日方舟PC端划火柴工具<br><br>
  <img alt="软件图标" src="https://github.com/AUTO-MAS-Project/MaaZeroFrameAction/blob/main/res/MZFA.ico">
</p>

---

<p align="center">
  <a href="https://github.com/AUTO-MAS-Project/MaaZeroFrameAction/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/AUTO-MAS-Project/MaaZeroFrameAction?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/MaaZeroFrameAction/network"><img alt="GitHub Forks" src="https://img.shields.io/github/forks/AUTO-MAS-Project/MaaZeroFrameAction?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/MaaZeroFrameAction/releases/latest"><img alt="GitHub Downloads" src="https://img.shields.io/github/downloads/AUTO-MAS-Project/MaaZeroFrameAction/total?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/MaaZeroFrameAction/issues"><img alt="GitHub Issues" src="https://img.shields.io/github/issues/AUTO-MAS-Project/MaaZeroFrameAction?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/MaaZeroFrameAction/graphs/contributors"><img alt="GitHub Contributors" src="https://img.shields.io/github/contributors/AUTO-MAS-Project/MaaZeroFrameAction?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/MaaZeroFrameAction/blob/main/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/AUTO-MAS-Project/MaaZeroFrameAction?style=flat-square"></a>
  <a href="https://deepwiki.com/AUTO-MAS-Project/MaaZeroFrameAction"><img alt="DeepWiki" src="https://deepwiki.com/badge.svg"></a>
</p>

## 软件介绍 / Introduction

基于 [MaaFramwork](https://github.com/MaaXYZ/MaaFramework) 框架的 **明日方舟 PC 端划火柴工具**，本项目是 AUTO-MAS 的衍生项目。

当前已实现：

- 1 帧选中干员
- 1 帧技能释放
- 1 帧撤退干员

> 1 帧的意思是每次操作耗费约 1 帧

默认键位：

| 按键 | 功能 |
| --- | --- |
| f10 | 工具功能启用/禁用 |
| w | 鼠标悬浮在已部署干员上，按键选中干员 |
| r | 鼠标悬浮在已部署干员上，按键使用干员技能 |
| t | 鼠标悬浮在已部署干员上，按键撤退干员 |
| f | 让游戏向前进 1 帧 |
| space | 自定义退出、暂停键位 |

## 重要声明 / Important Notice

本开发团队承诺，不会主动修改游戏本体与相关配置文件。本项目使用GPL开源，相关细则如下：

- **作者：** MaaZeroFrameAction 项目作者为 AUTO-MAS Team，AUTO-MAS Team 的所有权利均授权给 [DLmaster (@DLmaster361)](https://github.com/DLmaster361)，仅该被授权人能代表 AUTO-MAS Team 行使全部权利。
- **使用：** MaaZeroFrameAction 使用者可以按自己的意愿自由使用本软件。依据GPL，对于由此可能产生的损失，AUTO-MAS Team 不负任何责任。
- **分发：** MaaZeroFrameAction 允许任何人自由分发本软件，包括进行商业活动牟利。若为直接分发本软件，必须遵循 GPL 向接收者提供本软件项目地址、完整的软件源码与 GPL 协议原文（件）；若为修改软件后进行分发，必须遵循 GPL 向接收者提供本软件项目地址、修改前的完整软件源码副本与 GPL 协议原文（件），违反者可能会被追究法律责任。使用本项目进行商业活动的，必须自行建立客户社群，自行向客户提供售后服务，不得将客户引导到由 AUTO-MAS 项目组维护运营的官方社群。利用开源社群资源牟利的，将被列入黑名单并进行公示。
- **传播：** MaaZeroFrameAction 原则上允许传播者自由传播本软件，但无论在何种传播过程中，不得删除原有版权声明，不得隐瞒 AUTO-MAS Team 的存在。由于软件性质，AUTO-MAS Team 不希望发现任何人在游戏官方媒体（包括官方媒体账号与官方社区等）下提及 MaaZeroFrameAction，希望各位理解。
- **衍生：** MaaZeroFrameAction 允许任何人对软件本体或软件部分代码进行二次开发或利用。但依据GPL，相关成果再次分发时也必须使用GPL或兼容的协议开源。
- **图像：** `MaaZeroFrameAction 图标` 并不适用开源协议，著作权归 [趙宇桀-ZHAO](https://space.bilibili.com/279558016) 画师所有，商业使用权归 [DLmaster (@DLmaster361)](https://github.com/DLmaster361) 所有，软件用户仅拥有非商业使用权。不得以开源协议已授权为由在未经授权的情况下使用 `MaaZeroFrameAction 图标`，不得在未经授权的情况下将 `MaaZeroFrameAction 图标` 用于任何商业用途。

以上细则是本项目对GPL的相关补充与强调。未提及的以 GPL 为准，发生冲突的以本细则为准。如有不清楚的部分，请发 Issues 询问。若发生纠纷，相关内容也没有在 Issues 上提及的，AUTO-MAS Team 拥有最终解释权。

---

# 使用方法 / Usage

<div style="border: 1px solid #ddd; border-left: 5px solid #007bff; padding: 16px; border-radius: 6px; background-color: #f9f9f9; margin: 15px 0; line-height: 1.6; color: #333;">
  <strong>⚠️ 注意：</strong> 在使用本工具时，您需要保证：
  <ul style="margin: 8px 0 0 20px; padding: 0;">
    <li>明日方舟 <code>设置 -> 游戏 -> UI缩放</code> 需设为 <code>100%</code></li>
    <li>明日方舟分辨率需为 <code>16:9</code>，推荐设置 <code>720×1280</code> 或 <code>1080×1920</code></li>
  </ul>
</div>

- 直接使用发行版

  下载发行版，并运行 `MaaZeroFrameAction.exe` 即可。

- 在 Python 环境中运行

  1. 安装 Python 3.12 或更高版本

  2. 安装依赖包
  ```bash
  pip install -r requirements.txt
  ```
  3. 运行 `main.py`
  ```bash
  python main.py
  ```
- 在完成开发后打包发行版

  1. 安装 Nuitka
  ```bash
  pip install nuitka
  ```
  2. 运行打包脚本
  ```bash
  python package.py
  ```

---

# 关于 / About

## 贡献者 / Contributors

感谢以下贡献者对本项目做出的贡献

<a href="https://github.com/AUTO-MAS-Project/MaaZeroFrameAction/graphs/contributors">

  <img src="https://contrib.rocks/image?repo=AUTO-MAS-Project/MaaZeroFrameAction" />

</a>

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=AUTO-MAS-Project/MaaZeroFrameAction&type=Date)](https://star-history.com/#AUTO-MAS-Project/MaaZeroFrameAction&Date)

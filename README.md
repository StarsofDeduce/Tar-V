<p align="center">
  <img src="tray.png" width="96" alt="Tar V 图标">
</p>

<h1 align="center">Tar V</h1>

<p align="center">
  <strong>快速、简洁、可定制的 Windows 本地启动面板</strong><br>
  <sub>应用、游戏、文件、文件夹与快捷方式，一处集中管理 · 本地存储零账号 · 沙箱与严格 CSP 隔离</sub>
</p>

<p align="center">
  <strong>简体中文</strong>
  &nbsp;·&nbsp;
  <a href="./README.en.md">English</a>
  &nbsp;·&nbsp;
  <a href="./README.ja.md">日本語</a>
  &nbsp;·&nbsp;
  <a href="./README.fr.md">Français</a>
</p>

<p align="center">
  <a href="#界面预览">界面预览</a>
  &nbsp;·&nbsp;
  <a href="#主要功能">主要功能</a>
  &nbsp;·&nbsp;
  <a href="#安装与升级">安装与升级</a>
  &nbsp;·&nbsp;
  <a href="#安全设计">安全设计</a>
  &nbsp;·&nbsp;
  <a href="#开发">开发与构建</a>
  &nbsp;·&nbsp;
  <a href="#常见问题">常见问题</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-2.0.1-61269C?style=flat-square" alt="Version 2.0.1">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/framework-Electron-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-2EA44F?style=flat-square" alt="MIT License"></a>
</p>

---

## 项目简介

Tar V 是一款面向 Windows 的本地快捷启动工具。它把应用、Steam 游戏、文件、文件夹、网址和快捷方式集中到一个可随时呼出的面板中，让常用内容不必散落在桌面、开始菜单和多级目录里。

你可以通过全局快捷键打开 Tar V，按分组浏览或搜索项目，然后直接启动。面板支持拖放添加、标签管理、批量编辑、管理员启动、自动收起以及多种键鼠切换方式；所有配置与图标缓存均保存在本机，不需要账号或云端服务。

---

## 界面预览

### 启动面板

<p align="center">
  <img src="docs/screenshots/panel.png" width="760" alt="Tar V 启动面板">
  <br>
  <sub>分组、搜索、Windows 原生图标与快捷启动</sub>
</p>

### 设置中心

<table>
  <tr>
    <td align="center"><strong>深色模式</strong></td>
    <td align="center"><strong>浅色模式</strong></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/settings.png" alt="Tar V 深色设置中心"></td>
    <td><img src="docs/screenshots/settings-light.png" alt="Tar V 浅色设置中心"></td>
  </tr>
</table>

> [!NOTE]
> 截图使用测试配置与 Windows 内置项目，不包含个人文件、账号或本机路径。

---

## 主要功能

### 快速呼出与启动

- 使用可自定义的全局快捷键显示或隐藏面板。
- 支持单击或双击启动。
- 支持普通用户权限启动和单次管理员权限启动。
- 可在启动项目后自动收起，也可在面板失去焦点或按下 `Esc` 时收起。
- 面板可显示在屏幕中央或鼠标指针附近。

### 项目与分组管理

- 支持应用、游戏、文件、文件夹、网址、`.lnk` 和 `.url` 快捷方式。
- 将文件、文件夹或快捷方式拖入面板即可添加。
- 支持从文件夹批量导入项目。
- 可新增、重命名、删除和拖动排序分组。
- 项目可使用插入排序或位置交换两种拖动模式。
- 右键菜单支持启动、管理员启动、打开位置、编辑和删除。

### 搜索与批量操作

- 输入关键词即时筛选名称和所属分组。
- 批量移动项目、修改启动参数或管理员启动设置。
- 按名称整理项目并清除重复项。
- 扫描失效路径并清理不存在的本地目标。
- 清理空分组。

### 个性化与分组切换

- 深色、浅色和跟随系统主题；可独立配置或联动启动面板与设置中心的配色、透明度、圆角、每行列数与字号，并支持隐藏项目名称的纯图标布局。
- 支持点击标签、鼠标悬停、鼠标滚轮循环及数字键 `1`–`9` 快速切换分组。

### 备份与恢复

- 将分组、项目和设置导出为 JSON 备份；导入前执行字段、类型、长度和关联关系校验。
- 应用备份前显示变更摘要，并特别提示开机启动、全局快捷键和管理员启动项目。

---

## 设置中心

| 分类 | 可配置内容 |
| :--- | :--- |
| **常规** | 显示语言、开机启动、搜索框显示 |
| **外观** | 界面风格、设置中心跟随模式、配色、透明度、圆角、列数、项目名称和字号 |
| **偏好** | 单击/双击启动、拖动行为、启动后收起、失焦收起 |
| **唤出与收起** | 全局快捷键、`Esc` 行为、窗口位置与居中 |
| **切换标签** | 悬停、滚轮和数字键切换 |
| **常用软件** | Windows 内置工具的快捷入口 |
| **维护** | 图标修复、排序、去重、失效路径和空分组清理 |
| **备份与恢复** | 导出配置、审查并导入备份 |

---

## 安装与升级

### 安装

1. 从 [Releases](../../releases) 下载 `Tar V Setup 2.0.1.exe`。
2. 运行安装程序并选择安装目录。
3. 根据需要创建桌面快捷方式和开始菜单快捷方式。
4. 启动 Tar V，在设置中心配置全局快捷键和常用项目。

安装包使用 NSIS 构建，支持自定义安装目录，并注册到 Windows 的应用卸载列表。

### 从 2.0.0 或 1.x 升级

2.0.1 会保留已有分组、项目和设置，并自动清理已废弃的实验设置字段。升级前仍建议先在“备份与恢复”中导出 JSON，以便随时恢复。

<details>
<summary><strong>查看 2.0.1 维护更新与 2.0.0 重大更新说明</strong></summary>

### 2.0.1 维护更新

2.0.1 集中修复导入启动、Windows 图标识别和后台刷新问题，并重新整理右键菜单与错误提示：

- 修复拖入、批量导入和手动添加的项目在保存失败后仍显示于界面、重启后丢失或无法启动的问题。
- 快捷方式会保留原始来源并在启动前重新解析；路径失效时可查找候选项目，经用户确认后再修复。
- 目录始终使用 Windows 当前的文件夹类型图标，不再根据名称或目录内程序猜测图标。
- 改进 `.exe`、`.lnk`、`.url`、资源索引和 Squirrel.Windows 应用的图标解析，适用于 Discord 等使用 `Update.exe --processStart` 的程序。
- 图标缓存以完整项目来源区分，避免同名软件、同名文件夹或相似路径串用图标。
- 后台迁移会合并重复请求，并只提交图标元数据，不再反复保存整份配置或覆盖同时进行的编辑。
- 统一项目、标签和背景右键菜单，移除 Emoji，补充键盘导航、焦点恢复和危险操作样式。
- 启动失败改为结构化中文提示；PowerShell 原始错误与 CLIXML 不再直接显示到界面。
- 设置保存改为事务处理：快捷键或开机启动应用失败时，同时恢复系统状态与配置文件。
- 限制图标输入、缓存记录和数据 URL 大小，降低异常文件导致内存或磁盘占用过高的风险。

### 2.0.0 重大更新

Tar V 2.0.0 围绕图标兼容、设置体验、性能与安全进行了一次整体重构：

- **更可靠的 Windows 图标读取**：支持读取快捷方式声明的图标文件与资源索引、改进 Steam 等协议型游戏快捷方式识别、受限内存/磁盘 LRU 缓存与任务队列，以及清晰的文件/文件夹/网页回退图标。
- **全新的设置中心**：紧凑横向分类导航、深色/浅色/跟随系统三主题、“设置中心跟随界面风格”开关、外观即时预览与取消回滚、统一纯色视觉体系。
- **性能、稳定性与安全**：图标数据移出主配置、缓存条目与字节双重上限、设置窗口关闭即释放引用、加固配置导入校验/启动参数/IPC 来源验证/文件边界、严格沙箱与 CSP 以及发布前脱敏审计。

</details>

### 图标兼容说明

Tar V 会依次参考项目路径、快捷方式本身、快捷方式声明的图标文件和资源索引。协议链接无法直接提取本地图标时，会根据协议类型选择回退图标。若升级后个别项目仍显示旧图标，请打开 **设置中心 → 维护 → 图标修复**，或在需要时重新添加原始 `.lnk` / `.url` 快捷方式。

---

## 安全设计

Tar V 需要启动本地程序、解析快捷方式和读取图标，因此跨越了普通网页应用不具备的桌面权限边界。项目对这些能力进行了以下约束：

| 边界 | 防护措施 |
| :--- | :--- |
| **启动参数** | 将参数解析为数组，在不经过 Shell 的情况下创建进程；批处理文件使用独立转义并拒绝 `%VAR%` 与 `!VAR!` 展开载荷。 |
| **管理员启动** | 通过 Windows UAC 请求授权，目标和参数分开处理，不把用户输入直接拼接成命令。 |
| **PowerShell** | 使用 UTF-16LE `EncodedCommand`，路径和参数按字面值传递。 |
| **Renderer 隔离** | 开启 `sandbox` 和 `contextIsolation`，关闭 `nodeIntegration`，阻止外部导航与弹窗。 |
| **内容安全策略** | 禁止远程脚本、内联脚本、内联事件和插件对象；字体随应用本地提供。 |
| **配置导入** | 只接受允许的字段与类型，限制数量和字符串长度，拒绝悬空分组和重复 ID，并要求确认敏感变更。 |
| **IPC** | 校验来源窗口、顶层 Frame 与本地页面地址；启动请求只提交项目 ID，主进程从已验证配置重新读取真实目标。 |
| **文件访问** | 对路径进行规范化和边界检查，仅向已经授权的文件或目录开放相关操作。 |
| **发行检查** | 扫描打包内容中的本机路径、凭据模式和个人信息特征。 |

> [!CAUTION]
> 请不要在公开 Issue 中发布可直接利用的安全细节。可先提交不含漏洞细节的 Issue 请求与维护者建立私下沟通渠道。

### 本地数据与隐私

- 不要求登录账号；配置、备份和图标缓存默认保存在本机，不上传云端。
- 公开反馈问题时，请先遮挡截图中的用户名、文件路径和私人应用名称。

---

## 开发

### 环境要求与启动

需要 Windows 10 / 11（x64）、Node.js 20+ 与 npm：

```powershell
git clone https://github.com/StarsofDeduce/Tar-V.git
cd Tar-V
npm install
npm start
```

### 测试与构建

```powershell
# 运行 Node.js 功能与安全测试（参数转义、路径边界、配置校验、命令注入防护等）
npm test

# 运行 Electron 界面回归测试（沙箱、严格 CSP、preload 桥接、外部导航与弹窗拦截）
npm run test:renderer

# 构建安装包与免安装目录，并执行发行包脱敏审计
npm run dist
npm run audit:release
```

| 默认输出文件 | 用途 |
| :--- | :--- |
| `dist/Tar V Setup 2.0.1.exe` | Windows x64 NSIS 安装程序 |
| `dist/win-unpacked/Tar V.exe` | 用于本地验证的免安装构建 |

<details>
<summary><strong>查看项目目录结构</strong></summary>

```text
Tar-V/
├── main.js                  # Electron 主进程、窗口、托盘和 IPC
├── preload.js               # 受限的 Renderer API 桥接
├── lib/
│   ├── args.js              # Windows 启动参数解析与转义
│   ├── config-schema.js     # 配置导入校验与规范化
│   ├── icon-cache.js        # 按条目和字节限制的 LRU 图标缓存
│   ├── icon-service.js      # 图标解析、提取、缓存与回退
│   ├── launch-policy.js     # 启动项目选择与权限策略
│   ├── launch.js            # 进程启动流程
│   ├── path-guard.js        # 文件系统访问边界
│   ├── powershell.js        # PowerShell 编码调用与图标提取
│   ├── security-boundary.js # 窗口、导航和 IPC 来源校验
│   └── shortcut.js          # `.lnk`、`.url` 与协议链接解析
├── renderer/                # 主面板、设置中心、样式和本地字体
├── scripts/                 # 发行包审计工具
├── test/                    # 功能、安全、图标和界面回归测试
├── docs/screenshots/        # README 界面截图
├── tray.png                 # 应用与托盘图标
├── package.json             # 脚本、依赖和打包配置
└── LICENSE                  # MIT License
```

</details>

---

## 常见问题

<details>
<summary><strong>为什么某些游戏只显示通用图标？</strong></summary>

游戏快捷方式可能只是 `steam://` 等协议链接，不一定包含可直接读取的图片。Tar V 会优先读取快捷方式声明的本地图标；如果资源已经被游戏平台移动或删除，则使用协议回退图标。

</details>

<details>
<summary><strong>为什么管理员启动会显示 UAC 提示？</strong></summary>

这是 Windows 的权限确认机制。Tar V 不会绕过 UAC；只有明确选择管理员启动时才会请求提升权限。

</details>

<details>
<summary><strong>可以同步到多台电脑吗？</strong></summary>

当前版本不提供云同步。你可以在“备份与恢复”中导出 JSON，再在另一台电脑上导入。目标文件和应用仍需存在于对应路径。

</details>

<details>
<summary><strong>支持 macOS 或 Linux 吗？</strong></summary>

暂不支持。图标提取、快捷方式解析、全局启动和安装流程均针对 Windows 设计。

</details>

---

## License

本项目使用 [MIT License](./LICENSE)。

<p align="center">
  <sub>Made with care by <a href="https://github.com/StarsofDeduce">StarsofDeduce</a></sub>
</p>

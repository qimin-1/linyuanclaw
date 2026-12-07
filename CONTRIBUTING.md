# 参与开发（Contributing）

Lin渊Claw 是 Windows 桌面自动化 AI 助手：Electron 做界面，Python 后端起识别与
AI 服务，Interception 驱动层做键鼠注入，内置五笔输入法上屏。

**先读三份文档**：`README.md`（这是什么、能做什么、边界在哪）、`BUILD.md`
（从源码构建的每一步和会踩的坑）、`TRADEMARK.md`（品牌与图标的使用限制）。

## 前置条件

| 组件 | 版本 | 为什么必须是这个版本 |
|---|---|---|
| Windows | 10 / 11，64 位 | 用到 x64 内核驱动，其他系统不支持 |
| Python | **3.13.x** | 仓库里有 `cp313` ABI 编译的 `.pyd`，3.12 / 3.14 加载不了 |
| Node.js | 20 以上 | Electron 38 要求 |
| Visual Studio Build Tools | 2019 或 2022 | 构建时 Cython 要把 `.py` 编译成 `.pyd` |
| 管理员权限 | 仅安装驱动时需要 | 装 Interception 需要 |

## 从源码跑起来

```bat
start_dev.bat
```

它会自动建 venv、装依赖、启动。想打安装包用 `build_all.bat`，产物在
`electron\dist\`。完整步骤见 `BUILD.md`。

**第三方二进制不在仓库里。** `wind_input.exe`、`wind_tsf*.dll`、
`vc_redist.x64.exe`、`interception.dll`、`install-interception.exe` 被排除在
Git 之外（见 `.gitignore` 末段）。按 `windinput/THIRD_PARTY_NOTICES.txt` 指出的
上游项目自行获取并放回对应目录，或直接用 Releases 里的安装包。

## 自检怎么做

改动后至少要跑通这几条，缺一条就不算做完：

1. **后端能起**：`python main.py` 起得来（默认 `:9527`），日志无异常。
2. **前端能连**：Electron 窗口打开后能连上后端，界面不是空白。
3. **打字链路能通**：驱动已安装时，能让它打出一行字到目标输入框。
   驱动没装时至少确认按钮给出明确的"未安装驱动"提示，而不是静默失败。
4. **改动涉及的模块单独验证**：改了识别逻辑就用同一张截图看输出；改了 RPA 就实际
   执行一次；改了配置读写就重启一次确认持久化生效。

**不要在自检里用真实聊天账号做长时间自动化。** 需要验证注入行为时用记事本或
自建测试窗口，别拿真实会话试。

## 改哪里

| 关注点 | 位置 |
|---|---|
| 界面 | `frontend/index.html`（单页应用）、`frontend/i18n_strings.js`（四语言文案） |
| 主进程 | `electron/main-loader.js` → `main.js`；`preload.js` 是渲染进程桥 |
| 安装包与驱动安装 | `electron/installer.nsh`、`electron/uninstaller.nsh` |
| 后端入口 | `python/main.py`（FastAPI） |
| 路由 | `python/api/`（core / platform / preview / features / report / memory） |
| 识别与回复 | `python/ai/`（视觉分析、回复生成、记忆、知识库、人工接管） |
| 消息监控 | `python/detection/`（红点、气泡、限流、调试录制） |
| 键鼠与输入法 | `python/rpa/`（键鼠执行、五笔编码、WindInput RPC、驱动检测） |
| 授权 | `python/auth.py`、`python/auth_proxy.py`、`frontend/auth_client.js` |
| 打包 | `python/build_secure.py`、`electron/build.bat`、`build_all.bat` |

新增路由挂到 `python/api/` 里已有的分组下，不要另起并行入口；新增前端文案要同时
补 `i18n_strings.js` 的四种语言，否则会显示成 key。

## 提交规范

- Conventional Commit 前缀：`feat:`、`fix:`、`docs:`、`refactor:`、`chore:`。
- 一次提交一件事。修 bug 的提交写清：现象、根因、怎么验证的。
- **不要提交** `electron/dist/`、`app/dist/`、`python/build/`、`python/dist/`、
  `python/logs/`、`python/data/`、`config/config_user_*.json`、任何 `.exe` / `.dll`
  预编译件——这些都在 `.gitignore` 里，确认自己的改动没有把它们带进来。

## 安全与隐私

**绝对不要提交**：API key、账号 cookie、真实聊天记录、`.db` 运行数据、
`config_user_*.json`、真实域名或路径。示例配置用占位符。

这个项目会读取屏幕、模拟键鼠、可能保存对话内容——任何涉及这些的改动都要先想清楚
数据存在哪、会不会被日志带出去。报告安全问题请不要开公开 issue，见
[SECURITY.md](SECURITY.md)。

## 许可与商标

AGPL-3.0，见 [LICENSE](LICENSE)。品牌名与图标受 `TRADEMARK.md` 约束：fork 后
请换成自己的名字和图标，不要沿用。

# 架构

Lin渊Claw 是 Windows 上的桌面自动化工具。它截屏识别聊天窗口里的新消息，交给 AI
生成回复，再用驱动层模拟的键盘输入把回复打进去。整个过程中不注入、不修改聊天软件本身。

本文说明各层职责与数据流，改动前应当读一遍。功能与使用说明见 `README.md`，
构建步骤见 `BUILD.md`。

## 四层结构

```
frontend/         界面（单页 HTML + i18n + 授权客户端）
    ↕ HTTP :9527
python/           后端：FastAPI
    ├── api/          路由分组
    ├── ai/           视觉分析、回复生成、记忆、知识库、人工接管
    ├── detection/    红点、气泡、消息监控、限流、调试录制
    ├── rpa/          键鼠执行、五笔编码、WindInput RPC、驱动检测
    └── core/         初始化、安全、加密
    ↕ 进程内 / 本地调用
electron/         主进程：窗口、生命周期、安装包
    ↕ 驱动层
Interception + WindInput   键鼠注入与中文上屏
```

各层的边界：

- **`frontend/` 不直接碰 Windows API**，它只调后端 HTTP 接口。所有需要系统能力的
  事情都在 Python 侧。
- **`electron/` 负责进程生命周期与窗口**，不承载业务逻辑。主进程崩溃会带走整个
  应用，因此这里只做编排。
- **`python/` 是唯一有系统权限的一层**：截屏、模拟输入、读配置文件都在这里。

## 一次回复的数据流

```
detection/  发现新消息（红点 / 气泡 / 消息监控）
    ↓
ai/         截取窗口 → 视觉分析理解上下文 → 生成回复
    ↓
rpa/        五笔编码 → WindInput RPC 上屏 → 键鼠执行
    ↓
detection/  记录结果、限流
```

关键约束：

- **检测与执行是两条独立链路。** 检测出「有新消息」不代表一定要回复——限流、人工
  接管、模式规则都可能决定不回。把两者耦合会导致改限流就改坏检测。
- **上屏走五笔而不是剪贴板粘贴。** 粘贴在多数聊天软件里会被识别为粘贴操作，
  五笔是逐字输入。这也意味着中文必须经过编码器，`rpa/` 里的编码逻辑不能省。
- **AI 输出不是命令。** 模型生成的文本只能作为要打进去的内容，绝不能被执行、
  拼接成命令行或写入配置。

## 驱动层

键鼠注入依赖 Interception 内核驱动，必须手动安装一次：

```bat
cd python\rpa
install-interception.exe /install
```

驱动是这台机器上权限最高的一块：一旦装上，任何进程只要能用它的接口就能模拟输入。
因此：

- 驱动**不随仓库分发**（`.gitignore` 排除），需要的人自行从上游获取；
- `rpa/` 里的驱动检测要给出明确状态，未安装时必须报「未安装」，不能静默失败；
- 任何把外部输入拼进注入调用的改动都要先确认它不会是任意键序列。

## 输入法（windinput）

内置五笔输入法（WindInput，MIT）由三部分组成：`wind_input.exe`（主体）、
`wind_tsf.dll` / `wind_tsf_x86.dll`（TSF 组件）、`data/`（码表、词库、主题、简繁）。
后端通过 RPC 驱动它上屏。

`ChsWubi.lex` 是码表，仓库根目录与 `electron/` 下各有一份（打包时用后者）。

## 配置与数据

| 类型 | 位置 | 说明 |
|---|---|---|
| 默认配置（入库） | `config/config.json`、`config/keyboard_layout.json` | 不含任何密钥 |
| 用户配置（不入库） | `%APPDATA%\LinYuanClaw\config\config.json` | 界面「设置」写在这里 |
| 用户私有配置（不入库） | `config/config_user_*.json` | `.gitignore` 排除 |
| 运行时数据（不入库） | `python/data/`、`python/logs/` | 对话、日志、数据库 |

配置读取集中在 `config_manager.py`。**不要在其他模块直接读环境变量或文件**——
改配置要生效，必须经过同一个读取点，否则会出现「改了没反应、重启才行」。

## 授权

`python/auth.py` 与 `python/auth_proxy.py` 负责与授权服务通信，
`frontend/auth_client.js` 是界面侧客户端。授权服务是独立项目
[linyuanclaw-auth](https://github.com/qimin-1/linyuanclaw-auth)。

授权检查不应散落在各业务模块里：业务代码只判断「当前是否已授权」这一个状态，
令牌校验与刷新在授权层完成。

## 打包

```
python/build_secure.py   Cython 编译 .py → .pyd，PyInstaller 打包后端
electron/build.bat       electron-builder 打安装包（含 NSIS 安装脚本）
build_all.bat            依次调用上面两步
```

`.pyd` 是 Python 3.13 (`cp313`) ABI 的产物，换 Python 版本必须重编。

## 有意不做的事

- **不注入、不 hook 聊天软件进程。** 全部走外部截屏 + 驱动层输入，不修改第三方程序。
- **不针对风控做专门规避。** README 已明确这一点，实现里也不应有绕过检测的代码。
- **不做对外服务。** 这是单机、单账号的自用工具，不是多租户系统。
- **不静默吞异常。** 出错要显示出来，否则问题永远修不掉。

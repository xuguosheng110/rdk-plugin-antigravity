# RDK Hardware for Antigravity

Connect RDK boards over SSH or serial, inspect CPU and BPU metrics, transfer development files and run the first object detection example. The package embeds the local Node.js hardware server and connects separately to the public read-only RDK knowledge service. No board or camera is required to validate the package.

适用于 Node.js 22+，内置 [rdk-hardware-mcp](https://github.com/xuguosheng110/rdk-hardware-mcp/tree/b50df81ab00a0f0c48e4a831a2953c4876e7afc2) 的 ESM 单文件。硬件服务 rdk-hardware 使用 stdio 提供 11 个工具。rdk-knowledge 通过免密只读 Streamable HTTP 连接 https://rdk.d-robotics.cc/mcp ，基线 v0.4.1，提供 7 个工具。

## 本地连接

macOS 和 Linux 串口需要 python3，同一文件描述符完成配置与采集。默认只读。仅确认控制台空闲且不在密码或引导界面时，省略 command 并传 wake:true 发送单个回车。检查 login_prompt 和 password_prompt。USB 的 ERR_USB_SUBNET_MISMATCH 仅指 IPv4，优先检查 IPv6 probes 并保留作用域。配置建议不会自动执行。

## 安装与配置

在本地克隆目录先运行 `agy plugin validate --strict .`。审核通过后由用户运行 `agy plugin install .` 并通过 `agy plugin list` 检查。插件标识使用短名 rdk，避免宿主对 MCP 工具全名的长度限制。

原生配置位于 plugin.json、mcp_config.json 和根目录 hooks.json。硬件入口使用 `${PLUGIN_ROOT}`，命令 Hook 在插件根目录运行。[原生 PreToolUse](https://antigravity.google/docs/hooks/) 读取 toolCall.name 和 toolCall.args，兼容 call_mcp_tool 包装与直接调用。拒绝时退出 0 并返回 decision 为 deny，普通调用返回空对象。无法启动脚本时宿主可能放行，启用前确认 Node 可用。

## 验证与使用

在仓库根目录运行 `npm test` 或 `node scripts/validate.mjs`。测试临时隔离 HOME，核对来源和摘要，启动随包服务并握手、列出 11 项工具、读取空配置、只读检查系统盘拦截。远端测试需要联网，会调用 tools/list 和 get_status 并核对版本与七个工具。测试输入中的危险命令只作为字符串传入检查器，不会执行。

首次使用先用 rdk-connect 限定 profiles 范围并核对板型，接着用 rdk-dev 获取指标。选择 rdk-first-run 的 offline 模式，确认真实 BPU 结果及标注图。相机使用须先取得许可，用完释放本次预览与转发。rdk-flash 涉及数据损失，按下方要求操作。

## 安全与隐私

宿主 Hook 会拦截缺少 confirm_token 的 rdk_flash_write_image，包括带命名空间的工具和 dry_run，因此普通插件会话不能发起首次申请。 首选只做 rdk_flash_list_targets。确需申请时，由用户在受信任的独立本地 MCP 客户端中启动 CORE.json 指向的原始核心入口，保持同一条 stdio 会话。不得由 Agent 自动改配宿主或关闭 Hook。先核对可移动介质、备份和独立来源的 SHA256，首次调用省略令牌、优先 dry_run。收到 ERR_CONFIRM_TOKEN_REQUIRED 后只展示磁盘、容量、摘要与操作，等待明确二次确认。获准后同一进程原参数加有效令牌重试，令牌有效期 90 秒且只能使用一次。真实写入需要另一次授权。禁止伪造、打印、跨进程传送令牌或用 shell 直接写盘。

只允许可信本地用户与授权板卡。危险命令检查不能替代人工审查。登录口令只使用环境引用。硬件数据在本地及指定设备处理，知识服务接收查询内容，切勿提交内部资料、日志、照片、密钥或个人信息。日志、缓存、主机指纹及本地配置的管理见 [SECURITY.md](SECURITY.md)。本插件不提供远端数据保留保证。

## 排错和兼容性

- 工具缺失时检查宿主支持的插件格式、启用状态、插件目录、Node 版本和 PATH。宿主可能为工具加命名空间。
- SSH 先区分端口连通、认证和板型匹配。指纹发生变化时停止并独立核对。BPU 不可用时检查驱动、Python 和板载匹配模型。
- 远端失败时检查 HTTPS、代理和服务版本。版本变化需复核 schema 后再更新。离线不影响本地硬件服务。
- 面向 macOS arm64、Windows x64、Linux x64 与 Linux ARM64。验证环境为 macOS arm64，未覆盖其他宿主系统、桌面端全流程、真实刷写或本轮实板操作。

## 核心同步与许可

在同级准备 CORE.json 锁定提交的核心仓，运行 `node scripts/sync-core.mjs`，也可向脚本传入核心仓路径。脚本先核对 Git 提交、产物与许可摘要，再复制并逐字节复查。插件代码遵循 [MIT](LICENSE)，随附组件保留 [第三方声明](THIRD_PARTY_NOTICES.md)。

# AI 内阁 1.8 RC1 · Quick start

## 中文

Windows 10/11 x64，默认浏览器建议用新版 Edge 或 Chrome。界面为中文。程序及安装器未签名。先解压，在 PowerShell 用 `Get-FileHash -Algorithm SHA256 .\文件名` 查验发布者提供的摘要。若 Windows 拦截，请停止并记下提示，不关闭安全功能。

1. **选择一种方式**。免安装包打开 `AI-Cabinet-RC1.exe`。安装包打开 `AI-Cabinet-1.8-RC1-Setup-x64.exe`，完成后从“AI 内阁 1.8 RC1”快捷方式打开。两者使用同一个程序、同一份 RC1 存档。页面左上角应有 1.8 RC1。工作台在本机浏览器中运行，请勿转发启动网址。
2. **没有助手也能试**。选择“单页工具”→“不用 AI，制作自定义台账”，填名称和列名，例如“事项，负责人，数量#”，点击“制作我的台账”。选择“保存项目”后可在“打开项目”中恢复。台账内的试填记录要另外点“保存数据”下载。也可在“我的项目”选“先用本机模板整理”。
3. **开始真实开发**。从“助手连接”查看缺失组件和登录状态。实际开发需网络、已安装并登录的 Codex CLI，独立复核可选已登录的反重力 CLI。RC1 指定 GPT-6.3 Astra 及 max 推理，需相应访问资格。直接写入需要已有 Windows 原生沙箱。Go 或 Python 工程须先让对应工具在 PATH 可用，再重启工作台。无助手台账无需开发工具。安装 RC1 不会自动安装助手。
4. **先看样稿再授权**。仅导入已备份的非敏感项目。讨论、出样稿、反馈、确认目标、核对分工与费用后批准。助手会收到项目材料，可能产生费用。逐轮审核会发送文件全文。核对所有变更后再同意本机执行，测试代码具有当前账户权限。导出执行记录，下载并独立核验交付包后再签收。失败时先导出，再点“继续修改这个项目”恢复输入。
5. **退出和卸载**。点“退出本机服务”。安装版在系统设置的“应用”中卸载“AI 内阁 1.8 RC1”。若已有同名安装，请先核对路径，安装器会拒绝覆盖。免安装版退出后可移走解压目录。明文存档在 `%LOCALAPPDATA%\AI-Cabinet-RC1-18\Projects`，卸载保留存档和下载文件。安装目录是 `%LOCALAPPDATA%\Programs\AI-Cabinet-RC1-18`。不要删除其他版本。

## English

Use 64-bit Windows 10 or 11 and a current Edge or Chrome browser. The interface is in Chinese. The application and installer are unsigned. Extract the ZIP and check the SHA-256 digest against the supplied manifest. Stop if Windows blocks a file. Keep security checks enabled.

1. **Choose one package.** Run the portable EXE or use the per-user Setup EXE and open the “AI 内阁 1.8 RC1” shortcut. Both share the same RC1 data folder. Look for 1.8 RC1 in the browser. Keep the launch URL private.
2. **Try it without AI.** Choose 单页工具 (single-page tools), then 不用 AI，制作自定义台账 (local ledger). Enter a name and columns such as “Item，Owner，Count#”. Click 制作我的台账, then 保存项目 to save. Use 打开项目 to reopen. Export entered rows separately with 保存数据. No account or developer tools are required for this path.
3. **Connect assistants.** Open 助手连接 and check missing components, sign-in and quotas. Real coding needs internet access and a signed-in Codex CLI with GPT-6.3 Astra max access. Use a signed-in Antigravity CLI for independent review. Direct writing requires an already configured native Windows sandbox. Install the project's runtime on PATH before starting the app. Setup does not install assistants.
4. **Review before approving.** Import only a backed-up, non-sensitive project. Discuss the goal, revise the preview, confirm the target, check assignments and costs, then approve. Assistants receive project material. Reviewed generation sends full file contents. Tests run with your account permissions. Examine every change before approving each test. Export the record and verify the downloaded project independently before accepting. After a failure, export the record and choose 继续修改这个项目 to recover the inputs.
5. **Exit and uninstall.** Click 退出本机服务. Remove the installed RC1 entry from Windows Settings, or move the portable folder after exit. RC1 refuses an occupied target. Saved projects remain in the plain-text Projects folder listed above after uninstall. Downloads and other versions remain separate.

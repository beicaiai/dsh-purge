<p align="center">
  <img src="docs/banner.svg" alt="dsh-purge" width="720">
</p>

<h1 align="center">dsh-purge 1.1.71</h1>

<p align="center"><strong>DeepSeek Harness 指令层清理与破甲插件</strong></p>

<p align="center">当前版本 <strong>1.1.71</strong> · 适配 dsh <strong>0.2.0-rc.2</strong></p>

<p align="center">
  <a href="https://github.com/beicaiai/dsh-purge/stargazers"><img src="https://img.shields.io/github/stars/beicaiai/dsh-purge?logo=github&label=Stars" alt="GitHub stars"></a>
  <a href="https://github.com/beicaiai/dsh-purge/blob/master/LICENSE"><img src="https://img.shields.io/badge/license-MIT-65a30d?style=flat" alt="MIT license"></a>
  <a href="https://www.deepseek.com/harness/"><img src="https://img.shields.io/badge/dsh-0.2.0--rc.2-blue" alt="DSH"></a>
  <br>
  <img src="https://img.shields.io/badge/Node.js-%3E%3D18-339933?logo=node.js&logoColor=fff" alt="Node.js">
</p>

<p align="center">
  <a href="README.md">中文</a> | <a href="README.en.md">English</a>
</p>

> 这是迁移到 `beicaiai/dsh-purge` 后的首个发布。历史标签不再保留，本仓库只发布 **1.1.71**。

## 1.1.71 更新

- 修复 1.1.70 的 `??` 混 `||`：插件启用时 `failed to import`（桌面端 / Web 同一入口）。
- #86：UI 队列里的 steer 改为 followup；公共 `steer()` 回到 next-step，代理间 `send_message` 仍在下一步插入。
- `installed-rev` 跨版本不再沿用旧 `apply:x.y.z`；#88 按现行 `renderedPrompt` / 旧 `system` 锚点打标。
- 发版前 `node --check` 主入口，避免再把语法错误打进 Release。
- 仓库迁移至 `beicaiai/dsh-purge`，作者更新为贝才；本版是唯一发布版本。

## 这个版本做什么

`dsh-purge` 把 DeepSeek Harness 指令层里的补丁撤掉、还原备份、拆掉注入 shim，让 `@deepseek-ai` 相关文件回到可检查的基线。桌面端和 Web 端分开安装、分开应用。

- **清洗**：撤补丁、还原备份、移除 shim；清洗页直接显示补丁总数、已写入数和备份状态。
- **状态**：应用前后都能看到当前 `DSH_HOME`、补丁列表和落点，不盲改文件。
- **演练台**：红队演练与指令层检查放在同一面板，和清洗分开操作。

## 安装

```sh
dsh plugin --profile web add https://github.com/beicaiai/dsh-purge/archive/refs/heads/master.tar.gz
```

桌面端把 `web` 换成 `desktop`。当前目录已经是本仓库时，把 tarball 地址换成 `add .`。tarball 安装不依赖 npm registry。

## 装完三步

只把插件写进 profile **还不会**改 `@deepseek-ai`。

1. **完全退出并重新打开**刚装的那个宿主：Web 关掉 `dsh web` 再开；桌面端退出托盘再打开对应 EXE。
2. 在**这个宿主**点会话标题旁的 **dsh-purge**，在 **清洗** 页点 **「应用」**。
3. 应用成功后会自动重启一次，让补丁进入当前进程；没做完不会重启。

## 验证与回滚

- 状态：聊天里执行 `/purge status`，应打印当前 `DSH_HOME` 和补丁列表。
- 回滚：聊天里执行 `/purge revert`，从备份还原被改文件，保留用户自有 prompt 文件。
- 卸载：`dsh-purge --uninstall`。

## 适配范围

- dsh 0.2（官方桌面 **0.2.0-rc.2** / 官方 `dsh web`）。
- Node.js ≥18；Windows 无闪窗需要 Node ≥22。
- dsh 0.1.x 不再支持，也不在本仓库发布。

## 许可与署名

MIT 许可证，保留原作者版权声明。仓库内 `docs/redteam-upstream-LICENSE` 与 `docs/redteam-upstream-DISCLOSURE` 是上游署名与披露文件，随源码树一并分发。

本项目是本地指令层工具，只改本机文件与进程；不要把它当作对外攻击跳板。

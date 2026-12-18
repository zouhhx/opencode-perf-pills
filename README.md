# opencode-perf-pills

OpenCode Desktop 2.6.x 的性能指标插件（Psychoscript GUI），在输入框上方显示三个紧凑的 Composer Pill：

- 耗时
- 生成速度
- 缓存命中率

每个 Pill 打开一个扁平菜单，没有二级折叠。插件保持只读，不申请 capabilities，服务端入口不执行额外操作。

当前版本：**1.0.0**

## 功能

- 耗时菜单：
  - `本轮耗时`（空闲时显示 `—`）
  - `累计耗时`
  - `主 Agent 耗时`
  - `SubAgent 耗时/数量`（仅存在 SubAgent 时显示）
  - `压缩次数`（仅压缩次数 > 0 时显示）
- 速度菜单固定 3 行：
  - `本轮生成速度`
  - `累计生成速度`
  - `首次响应（TTFT）`
- 缓存菜单固定 3 行：
  - `缓存命中率`（仅百分比）
  - `累计 Token 数`
  - `命中缓存/未命中缓存/输出`（单行斜杠分隔，例如 `43.3M/278K/181K`）
- 紧凑的 `K` / `M` / `B` Token 格式化与原生图标
- 运行状态颜色与实时估算
- 完整服务端历史加载（包含压缩移除的消息）与加载进度
- SubAgent 会话族聚合

会话运行中，Pill 优先显示本轮值，括号中显示累计值：

```text
12.4s (1m 03s)
~86 tok/s (72 tok/s)
```

会话族中任一会话运行时，耗时与速度图标显示为橙色。

## 指标口径

- **耗时**：`主 Agent 完成耗时 + SubAgent 完成耗时 + 当前轮耗时`
- **生成速度**：与 OpenCode 宿主口径一致，`(output + reasoning)` 除以逐 step 累加的 `streamed - firstToken`（排除工具执行和 step 间隔）。实时估算在达到 200 估算 Token 且持续 500ms 后才显示；step 结束后显示精确值。
- **TTFT**：最近一轮第一个模型 step 的 `firstToken - created`；空闲时保留最后一轮结果。历史 export 会重新计算本轮速度与 TTFT。
- **缓存命中率**：`cache.read / (input + cache.read + cache.write)`
- **缓存三行口径**：命中 = `cache.read`，未命中 = `input + cache.write`，输出 = `output + reasoning`
- **累计 Token 数**：`input + output + reasoning + cache.read + cache.write`

插件加载前的历史耗时由 Assistant 消息时间戳恢复；运行中的执行通过 OpenCode 事件及 `eventCreated` 时间戳计时；两个来源合并时不会重复计数。

压缩产生的用量计入 Token 与费用总计，但不计入流式速度，因为压缩消息没有流式传输时间。

## 要求

- OpenCode Desktop 2.6.x（2.6.3、2.6.4 已实测）
- Psychoscript GUI contract `1.15`
- 仅桌面端生效；只读，无 capabilities

## 仓库

https://github.com/zouhhx/opencode-perf-pills

## 安装

本地路径加载：

```sh
opencode plugin add D:\plugin\metrics-fork
```

或在全局 `opencode.json(c)` 中写入绝对路径：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["D:/plugin/metrics-fork"]
}
```

也可以直接克隆仓库后加载：

```sh
git clone https://github.com/zouhhx/opencode-perf-pills.git
opencode plugin add /absolute/path/to/opencode-perf-pills
```

安装或修改后重启 OpenCode Desktop（必要时在桌面端按 `Ctrl+R`）。

## 目录结构

- `gui/plugin.toml`：Psychoscript GUI 插件声明（id、version、contract）
- `gui/init.js`：GUI 贡献项、事件订阅、历史加载与聚合逻辑
- `gui/metrics.js`：指标 reducer、速度/TTFT 计算与格式化函数
- `gui/icons/clock.svg`：图标资源
- `index.ts` 与 `src/`：服务端入口及辅助模块，只读

## 开发

```sh
npm install
npm run typecheck
npm test
```

Psychoscript GUI 直接从 `gui/plugin.toml` 与 `gui/init.js` 加载，不需要打包步骤。

## License

MIT

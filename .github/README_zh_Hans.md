<!-- Generated from readme/README_zh_Hans.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# Grok Video Dify 插件

用文字或参考图生成 Grok 视频，再查询完成的视频。

[English](README.md) · [服务和价格](https://platform.acedata.cloud/services/cbfe0ade-0b4e-4c42-83f4-3e2d5b429545?utm_source=github&utm_medium=referral&utm_campaign=evergreen) · [下载工作流](https://raw.githubusercontent.com/AceDataCloud/GrokDify/main/docs/quickstart.dify.yml)

## 1. 安装插件

### 从 Dify Marketplace 安装

在 Dify Marketplace 打开 [Grok Video](https://marketplace.dify.ai/plugin/acedatacloud/grok)，选择 **Install（安装）** 和目标工作区。 在插件列表中按发布者 `acedatacloud` 和插件 ID `grok` 找到该条目。

### 本地安装

若工作区允许安装本地包，从 [GitHub Releases](https://github.com/AceDataCloud/GrokDify/releases/latest) 下载 `.difypkg`。在 Dify 选择 **Plugins → Install Plugins → Local Package**，上传下载的文件。

插件需要能通过 HTTPS 访问 `api.acedata.cloud`。

![Installed plugin in Dify](https://raw.githubusercontent.com/AceDataCloud/GrokDify/468ddfea0493e7d7c69b62ca58e1681e810d04af/_assets/tutorial/01-installed.png)

## 2. 获取能调用该服务的 API Key

1. 登录 [Ace Data Cloud → 我的应用](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen)。
2. 找到 **通用应用**。若没有这个卡片，点击 **初始化通用应用**。通用应用 Key 可用于账号有权使用的多个服务；服务专用 Key 仅限对应服务。首次运行前，检查 **Grok** 的调用权限、余额和当前价格。
3. 如果 **通用应用** 卡片上没有 Key，先点击 **创建 API Key**。然后点击图中 **①复制** 使用当前 Key；要给 Dify 单独创建一个 Key，点击 **②管理密钥**，再点右上角 **创建**。

![复制已有Key或打开管理密钥](https://raw.githubusercontent.com/AceDataCloud/GrokDify/468ddfea0493e7d7c69b62ca58e1681e810d04af/_assets/tutorial/get-api-key-en.png)

4. 为单独创建的 Key 填名称，例如 `Dify`，按需设置用量、过期时间和 API 限制，点击 **创建**，再从列表或应用页复制 Key。如果启用了 **Allowed APIs / 允许的 API**，应同时包含本例所需的生成和任务查询接口：`/grok/tasks`, `/grok/videos`。

![创建独立的Dify凭据](https://raw.githubusercontent.com/AceDataCloud/GrokDify/468ddfea0493e7d7c69b62ca58e1681e810d04af/_assets/tutorial/create-api-key-en.png)

Dify 只粘贴复制出的 Token 字符串，不加 `Bearer `、引号或截图中的遮挡字符。不要用 `platform-...` 一类平台管理 Token 代替调用服务的 API Key。首次运行前确认服务权限和余额。

## 3. 在 Dify 中保存凭据

1. 进入 **Integrations → Tools → Tool Plugin → Grok Video**。
2. 点击 **API Key Authorization Configuration（API Key 授权配置）**。如果已有凭据，先点 **1 Authorization**，再进入配置。
3. **Authorization Name（授权名称）**填写 `Ace Data Cloud`；**Ace Data Cloud Bearer Token** 填刚复制的 Key。
4. 选择谁可以使用该凭据，点 **Save（保存）**。不要把 Key 放进提示词或导出的工作流。

![Dify工具授权窗口](https://raw.githubusercontent.com/AceDataCloud/GrokDify/468ddfea0493e7d7c69b62ca58e1681e810d04af/_assets/tutorial/02-authorize.png)

## 将聊天工作流迁移到 Ace Data Cloud 模型供应商

新聊天工作流请添加原生 **LLM** 节点，选择 [Ace Data Cloud](https://marketplace.dify.ai/plugin/acedatacloud/acedatacloud) 和实际需要的 Grok 模型 ID。当前市场版的预设范围有限。所需模型在工作区可选并通过验证前，沿用现有工作流。

过渡期间保留已有的 `grok_chat_completions` 节点。LLM 节点输出文本或结构化结果，旧工具还返回完整的 `result` 和 `data`。请先复制工作流，将下游文本或 JSON 字段绑定到 LLM 结果。若原工作流读取响应元数据、传递 `response_format` 或指定调用某个工具，先验证可用的替代行为再切换。视频生成和任务查询继续使用现有工具 ID。

## 4. 创建最小工作流并填参数

打开 **Studio（工作室）→ Create from Blank（从空白创建）→ Workflow（工作流）**，输入名称。点击节点旁的 **+** 添加 Tool，在本插件下选择准确的工具名称。按顺序拖动节点右侧连接点：

**Start → Grok Generate Video（Grok 生成视频） → Grok Video Retrieve Task（查询任务） → Output**。

把生成节点重命名为 **Grok**，查询节点命名为 **Retrieve completed task**，便于对照截图。首跑先用固定参数，Start 不用加输入。生成节点的 **Retry on Failure（失败重试）**保持关闭。

![节点连线总览](https://raw.githubusercontent.com/AceDataCloud/GrokDify/468ddfea0493e7d7c69b62ca58e1681e810d04af/_assets/tutorial/03-workflow.png)

选中生成/调用节点，按表填写；没有列出的可选参数先留空。

| Dify 字段 | 首跑值 |
|---|---|
| 模型 (`model`) | `grok-imagine-video-1.5-fast:reverse` |
| 时长（秒） (`duration`) | `6` |
| 分辨率 (`resolution`) | `480p` |

**提示词** (`prompt`):

```text
A teal cube slowly rotates on a cream tabletop, studio lighting, no text.
```

本流程选择 **Grok Generate Video** 视频工具，不是独立对话工具。图生视频时按所选模型要求增加参考图片参数。

![填写实际参数](https://raw.githubusercontent.com/AceDataCloud/GrokDify/468ddfea0493e7d7c69b62ca58e1681e810d04af/_assets/tutorial/03-configure.png)

## 5. 绑定同一个任务并等待结果

选中 **Grok Video Retrieve Task**。在 **Task ID（任务 ID）**框点击变量选择器（或输入 `/`），选择 **Grok → task_id**。必须选生成节点的输出变量，不能把变量名称作为普通文字输入。**Wait up to seconds（最长等待秒数）**填 `240`，本例 Trace ID 留空。

![选择生成节点的task_id变量](https://raw.githubusercontent.com/AceDataCloud/GrokDify/468ddfea0493e7d7c69b62ca58e1681e810d04af/_assets/tutorial/04-task-id.png)

选中 **Output**，点击 **+** 添加以下输出，并从 **Retrieve completed task** 节点选择对应变量：

| 输出名称 | 查询节点变量 | 类型 |
|---|---|---|
| status | status | String |
| success | success | Boolean |
| task_id | task_id | String |
| media_urls | media_urls | Array[String] |
| result | result | Object |

![输出变量映射](https://raw.githubusercontent.com/AceDataCloud/GrokDify/468ddfea0493e7d7c69b62ca58e1681e810d04af/_assets/tutorial/05-output.png)

点击 **Test Run → Start Run**。如果 240 秒内未生成完，返回 `status=pending` 是正常情况。**不要重跑整个工作流**，否则会再次提交生成。复制已有 task_id，另建 **Start → Grok Video Retrieve Task → Output**，Task ID 填原来的值，等待填 0 或 240；只查询这个任务，直到 `status=succeeded` 且 `success=true`，再打开 `media_urls` 中的链接。Dify 流程绿色成功不等于服务任务已经完成。

## 6. 检查预期输出

完成后结果形态如下；示例 URL 只说明字段位置，要使用你自己返回的链接：

```json
{
  "status": "succeeded",
  "success": true,
  "media_urls": [
    "https://.../result.mp4"
  ]
}
```

![真实Dify成功结果](https://raw.githubusercontent.com/AceDataCloud/GrokDify/468ddfea0493e7d7c69b62ca58e1681e810d04af/_assets/tutorial/06-result.png)

实际运行示例；你的任务 ID 和链接会不同。

## 常见问题

| 现象 | 处理方法 |
|---|---|
| 授权失败、401/403 | 重新复制完整 API Token，去掉 `Bearer `；检查服务权限、余额、过期时间和允许的 API。 |
| 参数错误、400 | 按视频示例选择模型、时长和分辨率。使用参考图片时，提供可访问的 URL。 |
| `pending` / 媒体列表为空 | 继续查原任务 ID，不重新生成。 |
| 429 限流 | 稍后再试并降低并发；不要打开付费生成的自动重试。 |
| 超时、5xx、任务失败 | 先看原任务与请求历史，再决定是否重提；联系支持只提供 task_id/trace_id，不提供 Key。 |
| 链接打不开 | 先确认任务最终成功，再检查 Dify 服务器/浏览器是否能访问返回的链接。 |

[下载可导入工作流](https://github.com/AceDataCloud/GrokDify/raw/refs/heads/main/docs/quickstart.dify.yml)。在 Studio 导入后配置自己的凭据；文件不含任何 Key。

## 隐私、费用与支持

插件免费，API 按当前服务价格计费。插件把所选输入与凭据发送至 `api.acedata.cloud`，凭据由 Dify 保存；详见[隐私说明](https://github.com/AceDataCloud/GrokDify/blob/main/PRIVACY.md)。只提交有权处理的内容。

[源码](https://github.com/AceDataCloud/GrokDify) · [问题反馈](https://github.com/AceDataCloud/GrokDify/issues) · dev@acedata.cloud · [高级功能](https://github.com/AceDataCloud/GrokDify/blob/main/CAPABILITIES.md)。开发、品牌来源和验证材料位于源码仓库，不影响以上首跑步骤。

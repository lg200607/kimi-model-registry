# Kimi Code 模型注册表

[api.json](./api.json) 收录 TeamoRouter 的 8 个对话模型。清单沿用 [models.dev](https://models.dev/api.json) 的供应商和模型结构，并为 Kimi Code 添加协议类型 `type` 和思考档位 `support_efforts`。清单由人工维护。

## 协议选择

同一份清单使用三个供应商条目，均连接 TeamoRouter。Kimi Code 按条目的 `type` 选择协议。

| 系列 | 供应商 ID | 协议 | 基础地址 |
| --- | --- | --- | --- |
| DeepSeek | `teamorouter` | [Chat Completions](https://teamorouter.ai/docs/install-deepseek-harness) · `openai` | `https://api.teamorouter.ai/v1` |
| GPT | `teamorouter-gpt` | [Responses](https://teamorouter.ai/docs/responses) · `openai_responses` | `https://api.teamorouter.ai/v1` |
| Gemini | `teamorouter-gemini` | [Google GenAI](https://teamorouter.ai/docs/gemini-stream) · `google-genai` | `https://api.teamorouter.ai` |

Gemini 的 SDK 会自行拼接 `/v1beta/models/…`，请保留不带 `/v1` 的基础地址。

**从旧清单更新**时，8 个模型的请求 ID 和显示名都保持不变。DeepSeek 沿用原来的本地别名。GPT 和 Gemini 的本地别名前缀分别改为 `teamorouter-gpt/` 和 `teamorouter-gemini/`。如果原来默认使用这两个系列，刷新后请重新选择模型和思考档位，并更新引用旧别名的配置。

## 导入前先看密钥设置

**请勿向 GitHub 注册表填写或绑定 TeamoRouter API Key。** [Kimi Code 的注册表说明](https://github.com/MoonshotAI/kimi-code/blob/main/docs/zh/configuration/providers.md)指出，有些版本会把同一个密钥用于拉取清单和调用模型。即使首次导入时留空，之后给该来源下的供应商设置密钥，也可能在刷新时把密钥发给 GitHub。`env` 中的 `TEAMOROUTER_API_KEY` 只是变量名提示。

### 只查看或测试导入

在 Kimi Code 的「设置 → 模型供应商 → 添加供应商 → api.json」中粘贴以下地址，**API Key 留空**。如果已经有同名供应商，请先检查是否冲突。

```text
https://raw.githubusercontent.com/lg200607/kimi-model-registry/main/api.json
```

### 使用自己的密钥

- **只用一两个模型**时，直接在「自定义」中按上表选择对应协议和基础地址，填写模型清单中的 ID。仅在这个独立供应商中配置密钥。
- **批量导入**时，可把 [api.json](https://raw.githubusercontent.com/lg200607/kimi-model-registry/main/api.json) 下载到只含此文件的本地目录，检查三个条目的 `api` 与上表一致。确认本机已安装 Python 3，在该目录运行以下命令。

```sh
python -m http.server 8765 --bind 127.0.0.1
```

在运行 Kimi Code 的同一台电脑上，选择「api.json」，以 `http://127.0.0.1:8765/api.json` 作为注册表地址。首次导入时留空密钥，核对源和供应商地址后，再为这个本地来源配置密钥。共享凭证的版本会把密钥也发送给本地服务，请确保该端口始终由自己控制。更新时替换本地文件，在服务运行期间用相同地址重新导入。若客户端不支持本地 HTTP 地址，可使用上面的「自定义」方式。

## 模型清单

| 模型 ID | 显示名 |
| --- | --- |
| `deepseek-flash-1214` | DeepSeek V4.1 Flash 1214 |
| `deepseek-flash-1214-free` | DeepSeek V4.1 Flash 1214 (Free) |
| `gpt-6.3-astra` | GPT-6.3 Astra |
| `gpt-6.2-sol` | GPT-6.2 Sol |
| `gemini-4-neon` | Gemini 4 Neon |
| `gemini-helium` | Gemini Helium |
| `gemini-4-carbon` | Gemini 4 Carbon |
| `gemini-4-hydrogen-free` | Gemini 4 Hydrogen (Free) |

带 `-free` 后缀的是 TeamoRouter 福利版，目录显示的折后价格仍高于零。使用前请核对当前费率和额度。

## 数据与限制

- 模型 ID、上下文和标价参考 [TeamoRouter 目录](https://teamorouter.ai/models)。`cost` 使用美元每百万 token 的参考标价，未计入渠道折扣、峰谷时段和长上下文阶梯费用。实际费用以供应商账单为准。
- 能力和输出上限参考 models.dev，优先采用供应商公开的限制。供应商未公布输出上限时使用对应模型的参考值，且不超过上下文窗口。清单可导入不代表账号已开通所有模型或支持全部档位。
- 更新时保持模型键与 `id` 一致。公开文件中只保存元数据，不提交密钥、令牌或带鉴权参数的链接。

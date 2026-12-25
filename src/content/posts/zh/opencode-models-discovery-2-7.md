---
title: "opencode-models-discovery 2.7.0：元数据生态扩容、企业级鉴权与运行时稳定性"
description: "从 v2.0.0 到 v2.7.0，opencode-models-discovery 将内置元数据格式扩展至 17 种，补齐 OpenCode V2 企业级 OIDC 与动态 OAuth 鉴权，并围绕宿主升级、零依赖分发与错误可观测性完成了一系列演进。"
publishedAt: 2026-12-25
lang: zh
tags:
  - OpenCode
  - LLM
  - 本地模型
  - 开源
cover:
  src: /images/posts/opencode-models-discovery-2-7/cover.png
  thumbnail: /images/posts/opencode-models-discovery-2-7/cover-thumb.png
  alt: opencode-models-discovery v2.7.0 架构演进总览图：17 种模型元数据格式与企业级 OIDC/OAuth 鉴权汇入插件，输出模型别名增强、SSO 集成、多工作区稳定性与零依赖打包提示能力。
translationSlug: opencode-models-discovery-2-7
---

两个多月前，[`opencode-models-discovery` v2.0.0](/zh/posts/opencode-models-discovery-v2-release/) 正式发布，完成了面向 OpenCode V2 的原生架构迁移：凭证移交 `Integration API`、缓存与模型覆盖交由宿主 `Storage` 持久化、管理界面通过强类型 RPC 与 TUI 解耦。

从 `v2.0.0` 到今天发布的 `v2.7.0`，项目又迭代了 7 个次版本，这些变更主要可以归纳为四条主线：**元数据增强生态扩容**、**企业级 SSO 鉴权支持**、**跟随宿主演进的运行时稳定性治理**，以及**分发与日常运维体验改进**。

## 一、元数据增强生态扩容与精细化（从 9 种到 17 种）

插件始终保持同一个边界：基础模型发现只访问标准的模型列表接口；只有在对应 Provider 上显式声明 `modelInfoFormat` 时，才会按对应格式解析上下文窗口、输出上限、多模态、工具调用、推理强度或价格信息。

继 `v2.0.0` 支持 9 种格式（`aiproxy`、`bifrost`、`litellm`、`llama-swap`、`lmstudio`、`models.dev`、`omniroute`、`openrouter`、`vllm`）之后，`v2.1.0` 至 `v2.7.0` 又根据社区使用场景新增了 **8 种**内置格式，总数达到 **17 种**：

- **本地推理服务**：
  - `ollama`（`v2.1.0`）：以受控并发请求 Ollama 原生的 `POST /api/show`，补齐真实的上下文长度与模型能力。
  - `localai`（`v2.4.0`）：读取 `/v1/models/capabilities`，映射 `context_size`、输入输出模态及 `chat`、`vision`、`tools`、`thinking` 标记。
  - `rapid-mlx`（`v2.7.0`）：面向 Apple Silicon 上的 Rapid-MLX 服务，直接解析 `/v1/models` 内联的 `max_model_len` 与多模态/推理能力，并默认跳过无 `text` 能力的 Embedding、Whisper、TTS 或 Reranker 模型。
- **网关与代理工具**：
  - `gproxy`（`v2.4.0`）：优先读取 `/v1/models` 内联限制、模态、工具参数与推理等级，并支持通过 `modelInfoEndpoint` 单次补充目录信息。
  - `litellm-inline`（`v2.4.0`）：将 `/v1/models` 内联的 `mode` 和 token 上限与 `/v1/model/info` 的能力标志结合，同时保持原有 `litellm` 模式兼容不变。
  - `cliproxyapi`（`v2.5.0`）：结合 `models.dev` 与同源 `client_version` Codex 目录补充上下文窗口与推理强度变体，并禁止跨源重定向以保护凭据。
  - `otari`（`v2.6.0`）：无需额外请求，直接解析内联窗口限制、百万 token 基础/缓存价格与推理变体，自动跳过 `private_only` 模型。
  - `gomodel`（`v2.7.0`）：内联解析 `metadata` 中的窗口限制、能力、定价，并在开启 `filterNonChat` 时按 `modes` 过滤非对话模型。

除了新增格式，元数据组装本身也在几处高频痛点上做了打磨：

- **`modelInfoAliases` 模型别名映射（`v2.4.0`）**：不少网关会暴露自定义名称或套餐专属 ID，导致无法直接命中 `models.dev`。现在可以通过 `modelInfoAliases` 显式指定映射关系：

  ```json
  {
    "modelsDiscovery": {
      "enabled": true,
      "modelInfoFormat": "models.dev",
      "modelInfoAliases": {
        "k3.1-pro": "moonshotai/kimi-k3.1-pro",
        "kimi-for-coding": "moonshotai/kimi-k2.8-preview"
      }
    }
  }
  ```

- **网关声明上限优先与推理字段兼容**：在使用 `models.dev` 或 `aiproxy` 时，若网关内联返回了有效的上下文或输出限制，插件会优先采用网关真实值（`v2.2.0`）；自动保留并缓存 `models.dev` 声明的自定义推理强度变体（`v2.3.0`）；同时在 V2 中不再强行写死 `compatibility.reasoningField`，让宿主能在多轮工具调用中原样回传网关的结构化推理或签名字段（`v2.4.0`）。
- **匹配与命名细节修正**：支持剥离带小数点的 `:tag` 后缀（如 `:1.5b`）再匹配 `models.dev`（`v2.5.0`）；修复多层路径网关 ID（如 `openrouter/moonshotai/kimi-k2.6`）在 `smartModelName` 下的命名提取（`v2.5.0`）；并在 V2 缓存命中时按当前选项重新执行内联解析器（`v2.4.2`）。

## 二、企业级 SSO 鉴权：原生支持 OIDC `identity` 与动态 OAuth

`v2.0.0` 解决了静态 API Key 通过 `/connect` 托管的问题。而在企业内部环境中，统一模型网关往往接入了公司级 OIDC 单点登录（SSO）或动态刷新的 OAuth 连接。

从 **OpenCode `v2.6.0`** 开始，宿主正式引入并默认启用了面向企业单点登录的顶层 `identities`（Company Sign-In / OIDC）特性（并在 `v2.6.7` 将 `/connect` 中的 OIDC 登录状态指示转为正式特性）。紧跟宿主的这一能力，`opencode-models-discovery` 在 `v2.7.0` 中为顶层 `identities`（`providers.<id>.identity`）与动态 OAuth 提供了原生支持：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "opencode-models-discovery@2.7.0"
  ],
  "identities": {
    "company-sso": {
      "type": "oidc",
      "name": "Company SSO",
      "issuer": "https://id.example.com",
      "client_id": "example-client-id",
      "scope": "openid email profile offline_access",
      "token": "id"
    }
  },
  "providers": {
    "gateway-sso": {
      "name": "Enterprise Gateway",
      "package": "@opencode/ai/providers/openai-compatible",
      "identity": "company-sso",
      "settings": {
        "baseURL": "https://gateway.example.com/v1",
        "modelsDiscovery": {
          "enabled": true,
          "modelInfoFormat": "litellm",
          "identityToken": "id"
        }
      }
    }
  }
}
```

围绕动态凭据的安全边界，这一版明确了几项关键机制：

- **短期 Token 用完即弃**：动态 OAuth / OIDC 凭据仅在模型发现请求期间驻留内存，**不会**被固化写入 `Provider.Info.headers.authorization`，从而避免后台静默续期后旧 JWT 残留或覆盖新凭据。
- **适配 ID Token 网关与 SSO 排他性**：新增 `identityToken: "id"` 以支持校验 OIDC `id_token` 的企业网关；绑定了 `identity` 的 Provider 不会再被注入多余的 `"API key"` 登录选项，且在登出或刷新被拒时严格快速失败（fail-closed），绝不回退到其他静态密钥。
- **账号级缓存隔离与同源保护**：V2 缓存键纳入 `authIdentity` 与 `connectionID`（后台常规续期保持命中，切换账号自动失效）；发现与元数据请求仅向与 `baseURL` 同源的地址附带 `Authorization` 请求头。

## 三、跟随 OpenCode V2 宿主演进的运行时稳定性治理

随着 OpenCode V2 从 `2.0` 演进到 `2.6+`，宿主的请求透传策略和多项目管理机制也带来了新的边界问题。我们在 `v2.6` 与 `v2.7` 中重点解决了两类运行时问题：

- **干净剥离 `settings.modelsDiscovery`，防止污染模型请求体（`v2.6.0`–`v2.6.1`）**  
  从 OpenCode `v2.6.0` 开始，宿主会将 `providers.<id>.settings` 下未识别的字段直接透传进 `/v1/chat/completions` 与 `/v1/responses` 的请求 JSON 中，导致严格校验参数的网关返回 `HTTP 400`（`Unsupported parameter: modelsDiscovery`）。插件现在会在宿主加载完配置后，通过后置的 `provider.transform` 将 `modelsDiscovery` 捕获到私有内存并从运行时 `settings` 中剥离；即使宿主发生局部插件热重载（partial plugin reload），过滤器也会自动重挂并保留已有模型目录。

- **消除多工作区（Multi-Location）启动重载风暴（`v2.7.0`）**  
  当一个 OpenCode V2 服务同时打开十几个项目目录时，外部插件收到的跨目录事件广播与重复的 `provider.reload()` 调用会形成 $O(N^2)$ 级别的刷新放大，甚至在未启用模型发现的项目里拖慢启动。`v2.7.0` 增加了 `event.location` 工作区过滤，在宿主事件总线层显式声明只订阅 6 类生命周期事件（过滤掉高频的 `session.*`、`filesystem.*`、`pty.*` 流量），并跳过了空目录与无配置场景下的冗余重载，将跨工作区的额外开销降至零。

（关于这两处问题背后的 OpenCode V2 状态机执行序与事件总线机制，后续会单独整理成插件开发专题文章展开。）

## 四、分发性能、目录清理与错误可观测性

在日常安装、排障和长期运行体验上，`v2.2.0` 到 `v2.7.0` 也补上了三块实用能力：

- **零依赖单包捆绑分发（`v2.2.0`）**：插件在构建期直接将所需的 OpenCode 插件 SDK 打包进发布产物，并在正式包中剔除 sourcemap（同时自动生成并校验 `THIRD-PARTY-NOTICES.md`）。这让已发布包保持零运行时依赖，避免了过去每次安装都要在插件缓存目录解包约 3 万个依赖文件的问题，在启用实时文件扫描的系统上安装与更新速度提升尤为明显。
- **可选自动清理下线模型 `pruneMissing`（`v2.2.0`）**：在 V2 配置中开启 `pruneMissing: true` 后，插件会自动移除上游接口已不再返回的旧模型；同时保留空列表保护机制——当过滤结果为空或接口短暂返回空列表时，不会误清空当前已有的模型目录。
- **鉴权与发现错误显式可见（`v2.3.0`）**：当遇到 HTTP 401/403 凭据过期或模型接口异常时，不再静默失败。TUI 会收到错误提示 Toast（鉴权失败时附带 `/connect` 指引），`/models-discovery-console` 会标记 `[Auth Error]` 状态，`models_discovery_status` 与 `models_discovery_refresh` 工具也会输出按 Provider 结构化的错误详情。

## 升级方式

在 OpenCode V2 中，将 `opencode.json` 里的插件版本更新至 `2.7.0` 即可（升级后如宿主仍命中旧包缓存，可重启服务或刷新插件缓存）：

```json
{
  "plugins": [
    "opencode-models-discovery@2.7.0"
  ]
}
```

使用 OpenCode V1 的存量环境同样无需担心：内置的 V1 兼容适配器依然随同一 npm 包继续维护与发布。

完整配置文档、17 种元数据格式说明及社区 Provider 配置示例见 [GitHub 仓库](https://github.com/yuhp/opencode-models-discovery) 与 [npm 包主页](https://www.npmjs.com/package/opencode-models-discovery)。感谢这段时间在社区提交 Issue、配置示例与 Pull Request 的每一位贡献者。

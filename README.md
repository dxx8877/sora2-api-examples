# Sora2 API 实现视频生成

> **Sora2** 提供的一个强大工具，用于以编程方式生成高质量视频。本文将指导开发者完成 **Sora2 API** 的集成过程，涵盖其关键端点、请求结构和最佳实践。该 API 支持使用 **Sora2** 或 **Sora2-Pro** 模型进行基本和高清（HD）视频生成，配置灵活，适用于从广告到创意内容制作的多种应用场景。

---

## Sora2 API 概览

Sora2 API 提供两个主要端点：

| 接口 | 方法 | 功能 |
|------|------|------|
| `POST https://api.ttapi.io/sora/generations` | POST | 使用 Sora2 或 Sora2-Pro 模型启动异步视频生成任务 |
| `POST/GET https://api.ttapi.io/sora/fetch` | GET/POST | 获取视频生成任务的结果 |

视频生成基于文本提示，支持可选的参考图片、方向、时长和尺寸参数。API 使用 **API 密钥**进行身份验证，并支持**异步回调**以通知任务完成。

---

## 前置条件

在集成 Sora2 API 之前，请确保：

- 拥有来自 **TTAPI** 的有效 `TT-API-KEY` 用于请求授权。
- 具备支持 HTTP 请求的开发环境（如 Python 的 `requests`、Node.js 的 `axios` 等）。
- 熟悉 JSON 和异步编程概念。

---


## 集成步骤

### 步骤 1：设置身份验证

所有 API 请求都需要在请求头中包含 `TT-API-KEY`：

```http
TT-API-KEY: 你的_api_密钥
```

> **安全提示**：请使用环境变量等方式安全存储密钥，**不要硬编码在代码中**。

---

### 步骤 2：生成视频

向 `https://api.ttapi.io/sora/generations` 发送 **POST** 请求，请求体为 JSON 对象。

#### 请求参数说明

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| `model` | String | 是 | 视频模型：`sora-2`（基础）或 `sora-2-pro`（高清） |
| `prompt` | String | 是 | 视频文本描述（最大 4000 字符） |
| `referImages` | Array | 否 | 参考图片 URL（**禁止包含人物头像**） |
| `orientation` | String | 否 | 视频方向：`portrait`（纵向）或 `landscape`（横向） |
| `duration` | Integer | 否 | 视频时长（秒）：`10`、`15`、`25`（仅 Sora2-Pro） |
| `size` | String | 否 | 视频质量：`small`（基础）或 `large`（高清，仅 Sora2-Pro） |
| `hookUrl` | String | 否 | 任务完成/失败的回调地址 |

> **注意**：25 秒视频仅支持 `small` 尺寸。

#### 示例请求（Python）

```python
import requests

url = "https://api.ttapi.io/sora/generations"
headers = {
    "TT-API-KEY": "你的_api_密钥",
    "Content-Type": "application/json"
}
payload = {
    "model": "sora-2-pro",
    "prompt": "风格：现代广告，现实主义，iPhone 摄影。场景：市中心咖啡馆。一名穿浅色衬衫的男子打开笔记本电脑并喝咖啡。镜头：特写，略微缩放。光线：窗户柔光，桌面反光。动作：抬头、微笑、打字",
    "orientation": "portrait",
    "duration": 15,
    "size": "large",
    "hookUrl": "https://你的回调端点.com/callback"
}

response = requests.post(url, json=payload, headers=headers)
if response.status_code == 200:
    job_id = response.json()["data"]["jobId"]
    print(f"视频生成已启动。任务 ID: {job_id}")
else:
    print(f"错误: {response.json()['message']}")
```

#### 成功响应

```json
{
  "status": "SUCCESS",
  "message": "",
  "data": {
    "jobId": "ed1a1b01-7d64-4c8a-acaa-71185d23a2f3"
  }
}
```

> **请保存 `jobId`**，用于后续查询结果。

---

### 步骤 3：获取视频结果

视频生成是**异步任务**，需通过 `fetch` 端点轮询或使用 `hookUrl` 接收回调。

#### 方法一：轮询获取（GET）

```python
url = "https://api.ttapi.io/sora/fetch"
headers = {"TT-API-KEY": "你的_api_密钥"}
params = {"jobId": "ed1a1b01-7d64-4c8a-acaa-71185d23a2f3"}

response = requests.get(url, headers=headers, params=params)
if response.status_code == 200:
    result = response.json()
    if result["status"] == "SUCCESS":
        video_url = result["data"]["videoUrl"]
        print(f"视频已生成: {video_url}")
    else:
        print(f"任务状态: {result['message']}")
else:
    print(f"错误: {response.json()['message']}")
```

#### 成功响应示例

```json
{
  "status": "SUCCESS",
  "message": "success",
  "jobId": "2615bbab-7c9a-4699-87b3-9292c2012417",
  "data": {
    "model": "sora-2",
    "prompt": "风格：现代广告，现实主义，iPhone 摄影...",
    "referImages": null,
    "videoUrl": "https://cdn.ttapi.io/other/2025-10-10/35f50ab8-6f98-493d-94c4-5587ca246bb3.mp4",
    "quota": "3",
    "finishTime": "2025-10-10 07:24:42",
    "hookUrl": null
  }
}
```

> `videoUrl` 即为最终生成的视频下载链接。

---

## 最佳实践

| 实践 | 建议 |
|------|------|
| **错误处理** | 检查 `status` 和 `message`，失败时使用指数退避重试 |
| **轮询策略** | 未使用 `hookUrl` 时，建议每 **10 秒**轮询一次 |
| **提示工程** | 明确风格、场景、镜头、光线、动作等细节 |
| **配额管理** | 关注响应中的 `quota` 字段，避免超限 |
| **安全性** | 密钥使用环境变量，禁止明文存储 |
| **模型选择** | `sora-2` 更快更便宜，`sora-2-pro` 更高质量 |

---

## 示例用例：生成咖啡馆宣传视频

```json
{
  "model": "sora-2-pro",
  "prompt": "一个充满活力的咖啡馆场景，人们在聊天，咖啡师在服务咖啡，阳光透过大窗户洒进来。风格：电影化，温暖色调。镜头：广角，缓慢平移。动作：顾客微笑，啜饮咖啡。",
  "orientation": "landscape",
  "duration": 15,
  "size": "large",
  "hookUrl": "https://你的应用.com/webhook"
}
```

生成后可将视频用于：
- 网站嵌入
- 社交媒体推广
- 数字广告投放

---

## 限制与注意事项

| 项目 | 说明 |
|------|------|
| **参考图片** | 禁止包含人物头像 |
| **时长与尺寸** | 25 秒仅支持 `small` 尺寸 |
| **异步延迟** | 生成非实时，需轮询或 webhook |
| **配额限制** | 超出配额将导致请求失败 |

---

## 结论

**Sora2 API** 为开发者提供了一个强大且灵活的视频生成解决方案。通过异步生成 + 获取机制，可轻松集成到 Web、App 或自动化流程中。无论是营销内容、创意可视化还是交互媒体，Sora2 都能将创意快速转化为现实。

> 更多详情，请参阅 [TTAPI 官方文档](https://ttapi.io/docs/apiReference/sora)

---

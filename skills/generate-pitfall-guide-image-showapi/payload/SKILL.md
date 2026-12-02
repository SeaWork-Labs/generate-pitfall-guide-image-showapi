---
name: generate-pitfall-guide-image-showapi
description: 基于用户目标事项一键生成避坑指南图文；固定模板提示词+清爽扁平化插画风格+莫兰迪低饱和色系+留白式卡片布局，重点避坑信息突出；适用于小红书/海报/朋友圈配图、视频封面、生活服务避坑内容、新媒体图文创作场景
dependency:
  python: []
---

# 避坑指南图文生成

## 任务目标
- 基于用户输入的目标事项，快速生成避坑指南图文（中文、文字尽量少且精准）
- 具备合规校验优化、固定模板提示词合成、图文生成、生成状态轮询能力
- 支持多种画幅比例：3:4(小红书/海报)、16:9(视频封面)、1:1(朋友圈)
- 触发场景：生活服务避坑内容创作（life_service）、新媒体图文内容生产（new_media_content）、海报/封面配图制作

## 能力组成

### 能力流程描述
该技能由三个顺序执行的能力模块组成，形成「合规校验 → 图文生成 → 轮询取结果」的完整链路：

1. **合规校验优化（prompt_guardian）**：对用户输入的目标事项（question）进行合规校验与提示词优化，确保生成内容安全合规，并自动叠加技能内置的固定模板要求（使用中文、文字尽量少且精准、整体为清爽扁平化插画风格、采用莫兰迪低饱和色系、构图采用留白式卡片布局、重点避坑信息突出）。
2. **生成避坑指南图文（3373）**：将校验优化后的完整提示词与用户选择的画幅比例（aspect_ratio）一并提交给图文生成引擎，异步发起图片生成任务。
3. **轮询图文生成状态（polling）**：依赖图文生成任务，以 5 秒为间隔、最长 1200 秒为超时时间轮询生成状态，直至任务状态为 SUCCEEDED，最终输出避坑指南图文 URL（result_url）。

数据流转方式：用户输入的 question（目标事项）与 aspect_ratio（画幅比例）先进入合规校验模块，校验通过后与固定模板合成完整 prompt，再传入图文生成模块发起异步生成任务，生成任务的 result_url 经轮询模块确认成功后作为最终交付物输出。整个过程为异步执行，必须通过轮询获取最终结果。

### 技能能力组成流程图
![技能能力组成流程图](https://oss.showapi.com/workflow/6a13aa379e64f2c7637a75f4/6a7003ca3c51f2ec21006edd/snapshot/flow_chart/6ed34e4113.jpg?t=1785735189)

```mermaid
flowchart TD
    A[用户输入<br/>question: 目标事项<br/>aspect_ratio: 画幅比例] --> B[Step1 合规校验优化<br/>prompt_guardian]
    B -->|校验通过<br/>合成固定模板提示词| C[Step2 生成避坑指南图文<br/>扁平化插画/莫兰迪色系/留白卡片布局]
    C --> D[Step3 轮询图文生成状态<br/>间隔5秒 / 超时1200秒]
    D -->|task_status = SUCCEEDED| E[输出 result_url<br/>避坑指南图文URL]
    D -->|生成中| D
```

## 前置准备
- 凭证：配置 ShowAPI AppKey，凭证名称：showapi_appkey
- **鉴权配置**：
  本 Skill 调用需要 AppKey 鉴权。所有 API 请求的 URL 查询参数中需携带 `appKey={你的AppKey}`。

  ### 如何获取 AppKey
  如果你还没有 AppKey，请按以下步骤通过手机验证获取：
  1. 请用户提供手机号（中国大陆手机号）
  2. 调用发送验证码接口：
     ```
     POST https://www.showapi.com/auth/agent_sendCode
     Content-Type: application/x-www-form-urlencoded

     phone={手机号}
     ```
     成功响应：`{"flag":true,"remark":"发送成功"}`
  3. 请用户查看手机收到的6位验证码并告诉你
  4. 调用验证接口获取 AppKey：
     ```
     POST https://www.showapi.com/auth/agent_verify
     Content-Type: application/x-www-form-urlencoded

     phone={手机号}&code={验证码}
     ```
     成功响应：`{"flag":true,"app_key":"你的AppKey"}`
  5. 将获取到的 app_key 保存，后续所有 API 调用 URL 中携带 `appKey={app_key}` 参数

  ### 注意事项
  - 验证码5分钟有效，每分钟只能发送1次
  - 如果手机号已注册过易源数据平台账户，会直接返回该账户的 AppKey，不会重复注册
  - AppKey 获取后请妥善保存，避免重复验证
- 模拟体验：无 appKey 时，系统自动触发模拟调用，直接返回完整结果，快速预览生成效果
- 依赖：仅使用 Python 标准库，无需安装第三方包

## 操作步骤
### 模拟体验流程（无 appKey）
1. **自动触发模拟调用**
   系统检测到未配置 appKey 时，自动向 `https://www.showapi.com/_nuxt3/api/2405-105` 发送 POST 请求（body: `{"flow_id":"6a7003ca3c51f2ec21006edd"}`），直接获取完整模拟生成结果。**此过程为一次性返回，不执行 execute_task.py 和 query_task.py。**

2. **可视化预览**
   将返回的 JSON 结果以 HTML 形式可视化展示，重点呈现图片内容。

3. **引导真实调用**
   提示用户当前为无 appKey 的模拟运行结果。如需真实调用，请通过手机验证获取 AppKey（步骤见「前置准备-鉴权配置」），并在后续所有 API 调用 URL 中携带 `appKey={app_key}` 参数。

### 标准流程（有 appKey，强制异步执行）
1. **收集用户需求**
   梳理用户目标事项（如：夜市品尝小吃、第一次租房等），确认输出画幅比例：3:4(小红书/海报)、16:9(视频封面)、1:1(朋友圈)，默认 3:4。

2. **异步提交生成任务**
   调用脚本异步执行避坑指南图文生成任务，**仅返回唯一 task_id**，不阻塞等待。
   调用示例：
   ```bash
   python scripts/execute_task.py --question "夜市品尝小吃" --aspect-ratio 3:4 --async
   ```

3. **轮询查询任务结果（必选）**
   使用 task_id 循环查询任务状态，**每一轮轮询后，即时将当前返回的核心资料同步反馈给用户**，直至获取完整结果。
   调用示例：
   ```bash
   python scripts/query_task.py --task-id "返回的task_id值"
   ```
4. 等待结果完成
   必须轮询直到完成。

5. **结果解析与落地应用**
   提取 result_url（避坑指南图文URL），可直接下载图片或嵌入新媒体内容中发布使用。

6. 生成html页面
   生成一个简单的html页面来融合返回的主要信息，特别是图片。

## 使用示例
### 示例1：夜市小吃避坑指南
- 输入：question="夜市品尝小吃"，aspect_ratio="3:4"
- 流程：异步提交任务 → 获取task_id → 轮询查询（每轮反馈进度/数据）
- 产出：夜市小吃避坑指南图文（莫兰迪低饱和色系、留白式卡片布局）
- 配置要点：3:4 画幅适合小红书笔记/海报场景

### 示例2：第一次租房避坑海报
- 输入：question="第一次租房"，aspect_ratio="3:4"
- 流程：异步提交任务 → 获取task_id → 轮询查询（每轮反馈进度/数据）
- 产出：租房避坑要点海报图，重点避坑信息突出
- 配置要点：question 描述越具体，避坑要点越精准

### 示例3：视频封面避坑图
- 输入：question="网购退货"，aspect_ratio="16:9"
- 流程：异步提交任务 → 获取task_id → 轮询查询（每轮反馈进度/数据）
- 产出：适配视频封面的避坑指南图
- 配置要点：16:9 画幅适合视频封面；朋友圈分享可选 1:1

## 生成效果示例
### 描述
技能运行后输出一张避坑指南图文（result_url 为图片文件访问地址）。图片基于用户目标事项提炼避坑要点，要求使用中文、文字尽量少且精准；整体呈现清爽扁平化插画风格，采用莫兰迪低饱和色系，构图采用留白式卡片布局，重点避坑信息突出。用户可通过 aspect_ratio 控制输出画幅：3:4 适合小红书/海报，16:9 适合视频封面，1:1 适合朋友圈。

### 输出案例
> 说明：若输出结果包含图片，**优先插入对应图片资源**，之后再输出 JSON / Markdown 格式的文本内容。

![效果示例1](https://oss.showapi.com/workflow/6a13aa379e64f2c7637a75f4/6a7003ca3c51f2ec21006edd/snapshot/caseImgs/4e22778816.png?t=1785735151)

![效果示例2](https://oss.showapi.com/workflow/6a13aa379e64f2c7637a75f4/6a7003ca3c51f2ec21006edd/snapshot/caseImgs/0c4ac15a2d.png?t=1785735152)

![效果示例3](https://oss.showapi.com/workflow/6a13aa379e64f2c7637a75f4/6a7003ca3c51f2ec21006edd/snapshot/caseImgs/428ee90d01.png?t=1785735153)

![效果示例4](https://oss.showapi.com/workflow/6a13aa379e64f2c7637a75f4/6a7003ca3c51f2ec21006edd/snapshot/caseImgs/dab9bd4425.png?t=1785735154)

![效果示例5](https://oss.showapi.com/workflow/6a13aa379e64f2c7637a75f4/6a7003ca3c51f2ec21006edd/snapshot/caseImgs/ec0a1cab13.png?t=1785735154)

接口返回的 JSON（最终输出）：
```json
{
  "showapi_res_body": {
    "result_url": "https://oss.showapi.com/xxx/避坑指南图文.png",
    "task_status": "SUCCEEDED",
    "msg": "图文生成成功"
  },
  "showapi_res_code": 0,
  "showapi_fee_num": 1
}
```

## 资源索引
- [scripts/execute_task.py](scripts/execute_task.py)：异步提交避坑指南图文生成任务（真实调用时使用）
- [scripts/query_task.py](scripts/query_task.py)：轮询查询异步任务结果（真实调用时使用）

## 响应数据结构
### 1. 异步任务提交响应
```json
{
  "showapi_res_body": {
    "task_id": "唯一任务ID",
    "status": "pending",
    "msg": "任务已提交，正在异步处理中"
  },
  "showapi_res_code": 0,
  "showapi_fee_num": 1
}
```

### 2. 任务查询响应（单轮轮询返回数据，需实时同步给用户）
```json
{
  "showapi_res_body": {
    "result_url": "生成的避坑指南图文URL",
    "task_status": "SUCCEEDED",
    "msg": "任务执行状态说明"
  },
  "showapi_res_code": 0,
  "showapi_fee_num": 1
}
```

## 注意事项
1. question 为必填项，需清晰描述目标事项，作为图文主题与内容核心，用于提炼视觉画面、撰写避坑要点。
2. 所有任务**强制异步执行**，不支持同步模式。
3. 轮询查询过程中，**每次获取接口返回数据后，立即将主要内容反馈给用户**。
4. 图片生成需要一定时间（轮询间隔5秒、超时上限1200秒），请耐心等待轮询完成。
5. aspect_ratio 可选值：3:4(小红书/海报)、16:9(视频封面)、1:1(朋友圈)，默认 3:4。
6. 实际计费按输出内容消耗token多少有所浮动（预估约 0.22 元/次）。
7. **模拟运行说明**：无 appKey 时系统自动触发模拟调用，一次性返回完整 JSON 结果，不经过 execute_task.py 和 query_task.py，结果仅作效果预览，非真实生成内容。如需真实调用，请通过手机验证获取 AppKey 并配置。
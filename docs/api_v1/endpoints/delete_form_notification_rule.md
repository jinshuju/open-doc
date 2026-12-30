---
sidebar_custom_props:
  method: DELETE
sidebar_label: 删除提醒推送
---

# v1 API 删除提醒推送

> API 使用者，可以通过本接口，删除指定表单的某条提醒推送规则

| 功能 | 免费版 | 专业版/专业增强版 | 企业基础版 | 企业协作版 | 企业高级版 |
| ------ | ------ | ------ | ------ | ------ | ------ |
| 删除提醒推送 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

## 认证方式

[V1 Bearer 认证方式](/api_v1/authentication)

## headers 设置

需要在请求中设置如下 headers

* `Content-Type: application/json`
* `Accept: application/json`
* `Authorization: 放入上一步骤生成的 CODE`

## 接口说明

* 仅表单管理员可以调用；使用 OAuth 授权时需要 `form_setting` scope。
* `ID` 是规则 ID，可以从[获取提醒推送列表](/api_v1/endpoints/get_form_notification_rules)接口取得。
* 删除后，该规则已排期、未发送的消息会一并取消。

## 接口描述

### Request

```
DELETE https://jinshuju.net/api/v1/forms/FORM_TOKEN/notification_rules/ID
```

<!-- openapi:params deleteNotificationRule -->

| 参数名称 | 是否必须 | 类型 | 说明 |
| ------ | ------ | ------ | ------ |
| FORM_TOKEN | 是 | String | 表单 Token（URL 路径参数） |
| ID | 是 | String | 规则 ID（URL 路径参数） |

<!-- /openapi -->

### Response

删除成功时返回被删除的规则 ID。

```json
{
    "id": "675a1b2c3d4e5f6a7b8c9d0e"
}
```

<!-- openapi:response deleteNotificationRule -->

| 参数名称 | 是否必须 | 类型 | 说明 |
| ------ | ------ | ------ | ------ |
| id | 是 | String | 被删除的规则 ID |

<!-- /openapi -->

### 状态码

<!-- openapi:status deleteNotificationRule -->

| 状态码 | 说明 |
| ------ | ------ |
| 200 | 删除成功 |
| 401 | 未认证 |
| 402 | 当前套餐不支持 V1 API |
| 403 | 无权限（OAuth scope 不足，或不是表单管理员） |
| 404 | 表单或规则不存在，或无权访问 |
| 429 | 超过请求速率限制 |

<!-- /openapi -->

## 示例代码

### HTTP

```http
DELETE https://jinshuju.net/api/v1/forms/$FORM_TOKEN/notification_rules/$ID

Content-Type: application/json
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### Python

```python
import requests

access_token = 'YOUR_ACCESS_TOKEN'
form_token = 'YOUR_FORM_TOKEN'
rule_id = 'YOUR_RULE_ID'

response = requests.delete(
    f'https://jinshuju.net/api/v1/forms/{form_token}/notification_rules/{rule_id}',
    headers={'Authorization': f'Bearer {access_token}'}
)

print(response.text)
```

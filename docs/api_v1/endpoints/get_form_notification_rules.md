---
sidebar_custom_props:
  method: GET
sidebar_label: 获取提醒推送列表
---

# v1 API 获取提醒推送列表

> API 使用者，可以通过本接口，获取指定表单的提醒推送规则

| 功能 | 免费版 | 专业版/专业增强版 | 企业基础版 | 企业协作版 | 企业高级版 |
| ------ | ------ | ------ | ------ | ------ | ------ |
| 获取提醒推送列表 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |

## 认证方式

[V1 Bearer 认证方式](/api_v1/authentication)

## headers 设置

需要在请求中设置如下 headers

* `Content-Type: application/json`
* `Accept: application/json`
* `Authorization: 放入上一步骤生成的 CODE`

## 接口说明

* 仅表单管理员可以调用；使用 OAuth 授权时需要 `form_setting` scope。
* 按创建时间倒序，一次返回全部规则。
* 返回通过后台页面和接口创建的规则。

## 接口描述

### Request

```
GET https://jinshuju.net/api/v1/forms/FORM_TOKEN/notification_rules
```

<!-- openapi:params listNotificationRules -->

| 参数名称 | 是否必须 | 类型 | 说明 |
| ------ | ------ | ------ | ------ |
| FORM_TOKEN | 是 | String | 表单 Token（URL 路径参数） |

<!-- /openapi -->

### Response

```json
{
    "count": 1,
    "data": [
        {
            "id": "675a1b2c3d4e5f6a7b8c9d0e",
            "approach": "WEBHOOK",
            "enabled": true,
            "trigger_scope": "matched_new",
            "scope_conditions": [
                { "trigger": "field_3", "operator": "any_in", "value": ["aB1c"], "group_index": 0 }
            ],
            "schedule_time_rule": null,
            "url": "https://example.com/hooks/entries",
            "notifications_count": 12,
            "page_url": "https://next.jinshuju.net/forms/aB3dE5/setting/notification_rules",
            "sendable": true,
            "blocked_reasons": [],
            "created_at": "2026-12-01T10:00:00+08:00",
            "updated_at": "2026-12-01T10:00:00+08:00"
        }
    ]
}
```

<!-- openapi:response listNotificationRules -->

| 参数名称 | 是否必须 | 类型 | 说明 |
| ------ | ------ | ------ | ------ |
| count | 否 | Integer | 规则总数 |
| data | 否 | Array([NotificationRule](#notificationrule)) | 提醒推送规则列表 |

<!-- /openapi -->

### 状态码

<!-- openapi:status listNotificationRules -->

| 状态码 | 说明 |
| ------ | ------ |
| 200 | 获取成功 |
| 401 | 未认证 |
| 402 | 当前套餐不支持 V1 API |
| 403 | 无权限（OAuth scope 不足，或不是表单管理员） |
| 404 | 表单不存在，或无权访问 |
| 429 | 超过请求速率限制 |

<!-- /openapi -->

## 数据类型

<!-- openapi:types -->

### NotificationRule

| 参数名称 | 是否必须 | 类型 | 说明 |
| ------ | ------ | ------ | ------ |
| id | 否 | String | 规则 ID |
| approach | 否 | String | 推送方式：`SMS` / `EMAIL` / `WEIXIN_ONETIME` / `WXWORK` / `DING_TALK` / `WEBHOOK` |
| enabled | 否 | Boolean | 是否启用 |
| trigger_scope | 否 | String | 触发方式：`all_new` / `all_update` / `matched_new` / `matched_update` / `schedule_time` |
| scope_conditions | 否 | Array([NotificationRuleScopeCondition](#notificationrulescopecondition)) | 推送条件，没有条件时为空数组 |
| schedule_time_rule | 否 | [NotificationRuleScheduleTimeRule](#notificationrulescheduletimerule) / null | 定时规则；触发方式不是 `schedule_time` 时为 `null` |
| recipients | 否 | Array(String) | 收件手机号或邮箱，或对应字段的 `api_code`（仅短信、邮件） |
| sms_template_id | 否 | String | 短信模板 ID（仅短信） |
| placeholder_keys | 否 | Array(String) | 依次填充模板变量的字段 `api_code`（仅短信） |
| signature | 否 | String | 短信签名（仅短信） |
| subject | 否 | String | 标题（仅邮件、微信一次性订阅消息） |
| content | 否 | String | 推送内容；短信为模板内容。Webhook 没有该字段 |
| smtp_account_id | 否 | String / null | 自定义 SMTP 账号 ID；`null` 表示用系统邮箱发送（仅邮件） |
| weixin_onetime_url | 否 | String | 点击消息后打开的链接（仅微信一次性订阅消息） |
| url | 否 | String | 接收地址（仅企业微信、钉钉、Webhook） |
| mentioned_mobile_list | 否 | Array(String) | 要 @ 的手机号，`@all` 表示所有人（仅企业微信、钉钉） |
| notifications_count | 否 | Integer | 已发送的消息数 |
| page_url | 否 | String | 后台「提醒推送」设置页的地址 |
| sendable | 否 | Boolean | 当前能否发送 |
| blocked_reasons | 否 | Array(String) | 不能发送的原因，如 `disabled`（已停用）；可发送时为空数组 |
| created_at | 否 | DateTime | 规则创建时间 |
| updated_at | 否 | DateTime | 规则最后更新时间 |

### NotificationRuleScopeCondition

| 参数名称 | 是否必须 | 类型 | 说明 |
| ------ | ------ | ------ | ------ |
| trigger | 是 | String | 条件字段的 `api_code`；表格题的列写成 `<表格题>.<列>` |
| operator | 是 | String | 操作符，每种字段只支持其中一部分 |
| value | 否 | Any | 比较值，格式取决于字段和操作符；选项字段用选项的 `api_code` |
| group_index | 否 | Integer | 条件分组：同组须同时满足，不同组满足任一组即可 |
| scope_attr | 否 | String / null | 按预约字段的日期判断时为 `date_time` |

### NotificationRuleScheduleTimeRule

| 参数名称 | 是否必须 | 类型 | 说明 |
| ------ | ------ | ------ | ------ |
| date_key | 是 | String | 日期字段或预约字段的 `api_code`，或 `created_at` / `updated_at` |
| reservation_item_key | 否 | String | 预约项目的 `value`；`date_key` 为预约字段时必填 |
| date_offset_action | 否 | String | `before`（之前）/ `that_day`（当天）/ `after`（之后） |
| date_offset_number | 否 | Integer | 偏移量；`before` / `after` 时须传，否则不会发送 |
| date_offset_unit | 否 | String | 偏移单位：`minute` / `hour` / `day` / `week` / `month` |
| hour | 否 | Integer / null | 发送时刻的小时，0–23，须与 `minute` 一起设置 |
| minute | 否 | Integer / null | 发送时刻的分钟，0–59，须与 `hour` 一起设置 |

<!-- /openapi -->

## 示例代码

### HTTP

```http
GET https://jinshuju.net/api/v1/forms/$FORM_TOKEN/notification_rules

Content-Type: application/json
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### Python

```python
import requests

access_token = 'YOUR_ACCESS_TOKEN'
form_token = 'YOUR_FORM_TOKEN'

response = requests.get(
    f'https://jinshuju.net/api/v1/forms/{form_token}/notification_rules',
    headers={'Authorization': f'Bearer {access_token}'}
)

print(response.text)
```

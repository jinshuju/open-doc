---
sidebar_custom_props:
  method: PATCH
sidebar_label: 编辑提醒推送
---

# v1 API 编辑提醒推送

> API 使用者，可以通过本接口，修改指定表单的某条提醒推送规则

| 功能 | 免费版 | 专业版/专业增强版 | 企业基础版 | 企业协作版 | 企业高级版 |
| ------ | ------ | ------ | ------ | ------ | ------ |
| 短信 | ✔️ | ✔️ | ✔️ | ✔️ | ✔️ |
| 邮件 | ❌ | ✔️ | ✔️ | ✔️ | ✔️ |
| Webhook | ❌ | ✔️ | ✔️ | ✔️ | ✔️ |
| 微信一次性订阅消息 | ❌ | ❌ | ✔️ | ✔️ | ✔️ |
| 企业微信 | ❌ | ❌ | ✔️ | ✔️ | ✔️ |
| 钉钉 | ❌ | ❌ | ✔️ | ✔️ | ✔️ |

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
* 需要当前套餐支持对应的推送方式，否则返回 402；短信不限套餐，发送时扣短信余额。只传 `enabled: false` 停用规则时也会检查套餐。
* 只修改传入的参数，未传的保持不变；`scope_conditions` 和 `schedule_time_rule` 传入时整体替换。
* `approach` 不能修改，要换推送方式请新建规则。
* 保存启用的定时规则时，表单已有数据中发送时间未到的也会排期。

## 接口描述

### Request

```
PATCH https://jinshuju.net/api/v1/forms/FORM_TOKEN/notification_rules/ID

{
    "enabled": false,
    "scope_conditions": [
        { "trigger": "field_3", "operator": "any_in", "value": ["aB1c", "dE2f"], "group_index": 0 }
    ]
}
```

<!-- openapi:params updateNotificationRule -->

| 参数名称 | 是否必须 | 类型 | 说明 |
| ------ | ------ | ------ | ------ |
| FORM_TOKEN | 是 | String | 表单 Token（URL 路径参数） |
| ID | 是 | String | 规则 ID（URL 路径参数） |

<!-- /openapi -->

### 请求体参数

请求体只接受公共参数和该规则推送方式的专用参数，各参数的说明见[创建提醒推送](/api_v1/endpoints/create_form_notification_rule)。

| 推送方式 | 可修改的参数 |
| ------ | ------ |
| 所有方式 | `enabled`、`trigger_scope`、`scope_conditions`、`schedule_time_rule` |
| `SMS` | `recipients`、`sms_template_id`、`placeholder_keys` |
| `EMAIL` | `recipients`、`subject`、`content`、`smtp_account_id` |
| `WEIXIN_ONETIME` | `subject`、`content`、`weixin_onetime_url` |
| `WXWORK` / `DING_TALK` | `url`、`content`、`mentioned_mobile_list` |
| `WEBHOOK` | `url` |

> `trigger_scope` 改为 `matched_new` / `matched_update` 以外的方式时，已有的 `scope_conditions` 会被清空。

### Response

更新成功时返回更新后的规则。

```json
{
    "id": "675a1b2c3d4e5f6a7b8c9d0e",
    "approach": "WEBHOOK",
    "enabled": false,
    "trigger_scope": "matched_new",
    "scope_conditions": [
        { "trigger": "field_3", "operator": "any_in", "value": ["aB1c", "dE2f"], "group_index": 0 }
    ],
    "schedule_time_rule": null,
    "url": "https://example.com/hooks/entries",
    "notifications_count": 12,
    "page_url": "https://next.jinshuju.net/forms/aB3dE5/setting/notification_rules",
    "sendable": false,
    "blocked_reasons": ["disabled"],
    "created_at": "2026-12-01T10:00:00+08:00",
    "updated_at": "2026-12-02T10:00:00+08:00"
}
```

<!-- openapi:response updateNotificationRule -->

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

<!-- /openapi -->

### 状态码

<!-- openapi:status updateNotificationRule -->

| 状态码 | 说明 |
| ------ | ------ |
| 200 | 更新成功 |
| 400 | 参数不合法，如推送条件的字段、操作符或值不正确 |
| 401 | 未认证 |
| 402 | 当前套餐不支持 V1 API，或不支持该推送方式 |
| 403 | 无权限（OAuth scope 不足，或不是表单管理员） |
| 404 | 表单或规则不存在，或无权访问 |
| 429 | 超过请求速率限制 |

<!-- /openapi -->

## 数据类型

<!-- openapi:types -->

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
PATCH https://jinshuju.net/api/v1/forms/$FORM_TOKEN/notification_rules/$ID

Content-Type: application/json
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN

{
  "enabled": false,
  "scope_conditions": [
    { "trigger": "field_3", "operator": "any_in", "value": ["aB1c", "dE2f"], "group_index": 0 }
  ]
}
```

### Python

```python
import requests

access_token = 'YOUR_ACCESS_TOKEN'
form_token = 'YOUR_FORM_TOKEN'
rule_id = 'YOUR_RULE_ID'

payload = {
    "enabled": False,
    "scope_conditions": [
        {"trigger": "field_3", "operator": "any_in", "value": ["aB1c", "dE2f"], "group_index": 0}
    ]
}

response = requests.patch(
    f'https://jinshuju.net/api/v1/forms/{form_token}/notification_rules/{rule_id}',
    headers={'Authorization': f'Bearer {access_token}'},
    json=payload
)

print(response.text)
```

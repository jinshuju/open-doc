---
sidebar_custom_props:
  method: POST
sidebar_label: 创建提醒推送
---

# v1 API 创建提醒推送

> API 使用者，可以通过本接口，为指定表单创建提醒推送规则，在收到或修改数据时发送短信、邮件、微信一次性订阅消息、企业微信、钉钉或 Webhook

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
* 需要当前套餐支持对应的推送方式，否则返回 402；短信不限套餐，发送时扣短信余额。
* 每种推送方式的参数不同，见下方「各推送方式的参数」；传入其他方式的参数会返回 400。
* 创建后可以在后台表单设置的「提醒推送」页面查看和修改。
* 创建启用的定时规则时，表单已有数据中发送时间未到的也会排期。

## 接口描述

### Request

```
POST https://jinshuju.net/api/v1/forms/FORM_TOKEN/notification_rules

{
    "approach": "WEBHOOK",
    "url": "https://example.com/hooks/entries",
    "trigger_scope": "matched_new",
    "scope_conditions": [
        { "trigger": "field_3", "operator": "any_in", "value": ["aB1c"], "group_index": 0 }
    ]
}
```

<!-- openapi:params createNotificationRule -->

| 参数名称 | 是否必须 | 类型 | 说明 |
| ------ | ------ | ------ | ------ |
| FORM_TOKEN | 是 | String | 表单 Token（URL 路径参数） |
| approach | 是 | String | 推送方式：`SMS` / `EMAIL` / `WEIXIN_ONETIME` / `WXWORK` / `DING_TALK` / `WEBHOOK` |

<!-- /openapi -->

### 各推送方式的参数

**公共参数**

| 参数名称 | 是否必须 | 类型 | 说明 |
| ------ | ------ | ------ | ------ |
| approach | 是 | String | 推送方式，取值见下表；创建后不能修改 |
| enabled | 否 | Boolean | 是否启用，默认 `true` |
| trigger_scope | 否 | String | 触发方式，默认 `all_new`，见下方「触发方式」 |
| scope_conditions | 否 | Array(Object) | 推送条件，`matched_new` / `matched_update` 时必填，见下方「推送条件」 |
| schedule_time_rule | 否 | Object | 定时规则，配合 `schedule_time` 使用，见下方「定时规则」 |

**专用参数**

| approach | 参数名称 | 是否必须 | 类型 | 说明 |
| ------ | ------ | ------ | ------ | ------ |
| `SMS` | recipients | 是 | Array(String) | 手机号，或手机字段的 `api_code` |
| `SMS` | sms_template_id | 是 | String | 短信模板 ID，模板须有签名且未被驳回。获取方式见下方说明 |
| `SMS` | placeholder_keys | 否 | Array(String) | 依次填充模板变量的字段 `api_code`，数量须与模板变量一致 |
| `EMAIL` | recipients | 是 | Array(String) | 邮箱地址，或邮箱字段的 `api_code` |
| `EMAIL` | subject | 是 | String | 邮件标题 |
| `EMAIL` | content | 是 | String | 邮件正文 |
| `EMAIL` | smtp_account_id | 否 | String / null | 自定义 SMTP 账号 ID，需专业增强版或企业版；不传时用系统邮箱发送。获取方式见下方说明 |
| `WEIXIN_ONETIME` | subject | 是 | String | 消息标题，最多 15 字 |
| `WEIXIN_ONETIME` | content | 是 | String | 消息内容，最多 200 字 |
| `WEIXIN_ONETIME` | weixin_onetime_url | 否 | String | 点击消息后打开的链接 |
| `WXWORK` | url | 是 | String | 企业微信群机器人地址，域名须为 `qyapi.weixin.qq.com` |
| `DING_TALK` | url | 是 | String | 钉钉群机器人地址，域名须为 `oapi.dingtalk.com` |
| `WXWORK` / `DING_TALK` | content | 否 | String | 消息内容 |
| `WXWORK` / `DING_TALK` | mentioned_mobile_list | 否 | Array(String) | 要 @ 的手机号，`@all` 表示所有人 |
| `WEBHOOK` | url | 是 | String | 接收数据的地址，不能是内网地址 |

* `subject` 和 `content` 中可以用 `$(api_code)` 插入字段值，如 `$(field_1)`。
* 一张表单最多一条微信一次性订阅消息规则，只发给提交时订阅了消息的填写者。
* `sms_template_id` 和 `smtp_account_id` 在后台不显示，暂无公开的查询方式；已有规则使用的 ID 可以从[获取提醒推送列表](/api_v1/endpoints/get_form_notification_rules)的响应中取得。后台短信模板列表中的「模板ID」不是 `sms_template_id`。

### 触发方式

| trigger_scope | 触发时机 |
| ------ | ------ |
| `all_new` | 收到新数据（默认） |
| `all_update` | 数据被修改 |
| `matched_new` | 收到满足 `scope_conditions` 的新数据 |
| `matched_update` | 数据被修改后满足 `scope_conditions`，且**所有条件字段都在这次修改中发生变化** |
| `schedule_time` | 到达 `schedule_time_rule` 设定的时间 |

> 只有 `matched_new` / `matched_update` 使用 `scope_conditions`，其他触发方式会忽略并清空它。

### 推送条件

`scope_conditions` 的每个元素是一个条件。`group_index` 相同的条件须同时满足，不同组之间满足任一组即可。

| 元素 | 是否必须 | 类型 | 说明 |
| ------ | ------ | ------ | ------ |
| trigger | 是 | String | 条件字段的 `api_code`；表格题的列写成 `<表格题>.<列>` |
| operator | 是 | String | 操作符，见下表 |
| value | 否 | Any | 比较值；`null` / `not_null` 不需要传 |
| group_index | 否 | Integer | 条件分组，默认 `0` |
| scope_attr | 否 | String / null | 按预约字段的日期判断时传 `date_time`，其他情况不传 |

常用的操作符（条件的完整写法见「[按来源推送到不同地址](#按来源推送到不同地址)」）：

| 字段 | operator | value 形式 | value 示例 |
| ------ | ------ | ------ | ------ |
| 单选、多选、下拉 | `any_in` / `none_in` | 选项 `api_code` 数组 | `["aB1c"]` |
| 文本类、`x_field_1` | `like` / `not_like` | 关键词 | `"北京"` |
| 文本类、`x_field_1` | `any_in` | 字符串数组 | `["channel_a"]` |
| 数字 | `eq` / `gt` / `gte` / `lt` / `lte` | 数字 | `100` |
| 数字 | `between` | 数组 `[最小值, 最大值]` | `[80, 100]` |
| 多数字段 | `null` / `not_null` | 不传 | 不传 |

> 条件的键名是 `trigger`，不是数据筛选用的 `field`。字段不支持所传的操作符或值时返回 400，错误信息会列出可用的操作符和值的格式。

### 定时规则

`schedule_time_rule` 以每条数据中的某个日期为基准，计算发送时间。

| 参数名称 | 是否必须 | 类型 | 说明 |
| ------ | ------ | ------ | ------ |
| date_key | 是 | String | 日期字段或预约字段的 `api_code`，或 `created_at` / `updated_at` |
| reservation_item_key | 否 | String | 预约项目的 `value`；`date_key` 为预约字段时必填 |
| date_offset_action | 否 | String | `before`（之前）/ `that_day`（当天）/ `after`（之后，默认） |
| date_offset_number | 否 | Integer | 偏移量；`before` / `after` 时须传，否则不会发送 |
| date_offset_unit | 否 | String | 偏移单位：`minute` / `hour` / `day`（默认）/ `week` / `month` |
| hour | 否 | Integer / null | 发送时刻的小时，0–23，须与 `minute` 一起传 |
| minute | 否 | Integer / null | 发送时刻的分钟，0–59，须与 `hour` 一起传 |

例如，在 `field_6` 的日期前一天 9:00 发送邮件：

```json
{
    "approach": "EMAIL",
    "recipients": ["field_2"],
    "subject": "活动提醒",
    "content": "$(field_1)，您报名的活动将于明天开始。",
    "trigger_scope": "schedule_time",
    "schedule_time_rule": {
        "date_key": "field_6",
        "date_offset_action": "before",
        "date_offset_number": 1,
        "date_offset_unit": "day",
        "hour": 9,
        "minute": 0
    }
}
```

### 按来源推送到不同地址

用扩展属性 `x_field_1` 区分来源时，为每个地址各创建一条规则，条件中填写对应的来源值。

第一条规则，来源为 `channel_a` 的数据：

```json
{
    "approach": "WEBHOOK",
    "url": "https://example.com/hooks/channel-a",
    "trigger_scope": "matched_new",
    "scope_conditions": [
        { "trigger": "x_field_1", "operator": "any_in", "value": ["channel_a"] }
    ]
}
```

第二条规则，来源为 `channel_b` 的数据：

```json
{
    "approach": "WEBHOOK",
    "url": "https://example.com/hooks/channel-b",
    "trigger_scope": "matched_new",
    "scope_conditions": [
        { "trigger": "x_field_1", "operator": "any_in", "value": ["channel_b"] }
    ]
}
```

* 使用 `matched_new`。`x_field_1` 在提交后一般不变，用 `matched_update` 不会触发。
* 表单需要先生成来源链接（「发布」-「跟踪数据来源」-「设置扩展属性」，见[扩展属性](/url_params/x_field)），或已收到带 `x_field_1` 的数据，`x_field_1` 才能作为条件，否则返回 400。
* 接口不检查来源值是否存在。填写还没出现过的值，规则仍会正常触发，但后台页面会显示「选项已被删除」「发送停止」，建议先生成对应的来源链接。

### Response

创建成功时返回新创建的规则。

```json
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
    "notifications_count": 0,
    "page_url": "https://next.jinshuju.net/forms/aB3dE5/setting/notification_rules",
    "sendable": true,
    "blocked_reasons": [],
    "created_at": "2026-12-01T10:00:00+08:00",
    "updated_at": "2026-12-01T10:00:00+08:00"
}
```

<!-- openapi:response createNotificationRule -->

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

<!-- openapi:status createNotificationRule -->

| 状态码 | 说明 |
| ------ | ------ |
| 201 | 创建成功 |
| 400 | 参数不合法，如推送条件的字段、操作符或值不正确 |
| 401 | 未认证 |
| 402 | 当前套餐不支持 V1 API，或不支持该推送方式 |
| 403 | 无权限（OAuth scope 不足，或不是表单管理员） |
| 404 | 表单不存在，或无权访问 |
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
POST https://jinshuju.net/api/v1/forms/$FORM_TOKEN/notification_rules

Content-Type: application/json
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN

{
  "approach": "WEBHOOK",
  "url": "https://example.com/hooks/entries",
  "trigger_scope": "matched_new",
  "scope_conditions": [
    { "trigger": "field_3", "operator": "any_in", "value": ["aB1c"], "group_index": 0 }
  ]
}
```

### Python

```python
import requests

access_token = 'YOUR_ACCESS_TOKEN'
form_token = 'YOUR_FORM_TOKEN'

payload = {
    "approach": "WEBHOOK",
    "url": "https://example.com/hooks/entries",
    "trigger_scope": "matched_new",
    "scope_conditions": [
        {"trigger": "field_3", "operator": "any_in", "value": ["aB1c"], "group_index": 0}
    ]
}

response = requests.post(
    f'https://jinshuju.net/api/v1/forms/{form_token}/notification_rules',
    headers={'Authorization': f'Bearer {access_token}'},
    json=payload
)

print(response.text)
```

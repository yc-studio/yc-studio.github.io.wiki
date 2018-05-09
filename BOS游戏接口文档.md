
## 角色查询

* 接口地址： `https://act-api.bos.ycgame.com/game/channels/{channel}/characters`
* 请求方式： GET
* 查询参数：
  - `area` 游戏区编号
  - `account_id` 渠道账号唯一性ID
* 响应内容类型：`application/json`
* 认证方式: `HTTP Basic`
* 响应说明

|   字段  |   类型 |  说明   |
| ------ | ------ | ------ |
| `data` | `Characters[]` | 角色列表 |

### 对象列表:

#### Characters 角色集合

|   字段  |   类型 |  说明   |
| ------ | ------ | ------ |
| `name` | `string` | 角色名称 |

### 示例

```json
https://act-api.bos.ycgame.com/game/channels/de/characters?area=test&account_id=testuser
{"data":[{"name":"TestUser"}]}
```


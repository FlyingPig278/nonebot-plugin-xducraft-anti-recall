# XDUCraft Anti-Recall

记录群聊中被撤回的消息，仅 SUPERUSER 可私聊机器人查询。撤回事件发生时不在群内播报。

如果需要部署包含全部插件的完整机器人，请阅读[整套机器人的安装说明](https://github.com/FlyingPig278/XDUCraft-bot)。

## 功能与行为

插件仅对已开启反撤回功能的群缓存消息内容，未开启的群不写入消息缓存。收到撤回通知后固化记录并下载图片媒体。若收到包含合并转发的消息，插件会展开内部节点，便于原消息撤回后在私聊中回放。

回放保留 Markdown、JSON/XML 卡片和链接分享的消息段；能否原样显示取决于协议端和 QQ 客户端。仍按撤回时间选取最近的记录，合并转发里的消息按原发送时间从早到晚排列。

## 安装与加载

在现有 NoneBot 2.4.x 项目环境中，先安装 Core 核心包，再安装本插件：

```bash
pip install "nonebot-plugin-xducraft-core[onebot] @ git+https://github.com/FlyingPig278/nonebot-plugin-xducraft-core.git@v0.3.0"
pip install "nonebot-plugin-xducraft-anti-recall @ git+https://github.com/FlyingPig278/nonebot-plugin-xducraft-anti-recall.git@v0.1.0"
```

在已有项目的 `pyproject.toml` 中的 `plugins` 列表中追加模块，不要覆盖已有配置：

```toml
[tool.nonebot]
plugins = [
    # ... 已有插件 ...
    "xducraft_config",
    "xducraft_anti_recall",
]
```

## 启用步骤

插件全局总开关与群开关默认均为关闭。当群开关未开启时，Core 会在消息预处理阶段拦截群内指令，因此不能直接在群内发送 `/反撤回 on` 首次开启该群。

首先在 WebUI 管理面板的插件页面开启反撤回插件，或者参考[不使用网页时启用插件](https://github.com/FlyingPig278/nonebot-plugin-xducraft-core#不使用网页时启用插件)在代码中单次启用。

接着在需要记录的群内开启该功能。若安装了 `nonebot-plugin-xducraft-features` 插件，群管理员可在群内发送 `/功能 on 反撤回`；若未安装该插件，请在 WebUI 管理面板的群聊页面开启，或者参考上述 Core 链接中的代码启用该群。

需要注意，在群内执行 `/反撤回 off` 会联动关闭该群的插件开关，关闭后后续群内指令将被拦截，无法直接在群内发送 `/反撤回 on` 恢复，必须再次通过 WebUI 管理面板、Features 插件的 `/功能 on 反撤回` 或 Core 代码重新开启。

## 指令与查询权限

### 群内管理指令

必须在群聊中发送，需具备群主、群管理员身份或 SUPERUSER 权限。支持别名 `/antirecall` 与 `/anti_recall`：

- `/反撤回 status`：查看本群反撤回启用状态与已记录数量。
- `/反撤回 clear`：清空本群已记录的撤回消息与消息缓存。
- `/反撤回 off`：关闭本群反撤回记录（联动关闭该群插件开关，后续群内指令将被拦截）。
- `/反撤回 on`：开启本群反撤回记录（仅在群插件开关已开启时生效）。

### 私聊查询指令

必须在与机器人的私聊中发送，群内发送此指令将保持静默不予响应。支持别名 `/recall` 与 `/查撤回`：

- 仅 NoneBot 配置的 SUPERUSER 可以查看已启用反撤回的群的记录；普通群成员、群主和群管理员没有查询权限，除非也是 SUPERUSER。
- `/撤回`：查询撤回记录。若仅有一个可查看群存在记录，直接以合并转发形式发送；若有多个群，机器人返回数字列表菜单，在两分钟内私聊回复数字即可选择查看，回复“取消”可退出。
- `/撤回 <群号> [条数]`：指定群号和查询条数回放撤回记录。查询条数受群级配置的 `max_query_results`（默认 30 条）限制。

## 可选配置与数据存储

以下参数可在 WebUI 管理面板或 Core 配置中调整：

- 全局豁免用户（`exempt_user_ids`）：配置的 QQ 号列表中的用户消息不记录。
- 机器人自身消息（`include_self`）：是否缓存机器人自己发送的消息，默认为 `False`。
- 缓存保留时长（`cache_retention_hours`）：未撤回消息的缓存保留小时数，默认为 48 小时。
- 撤回记录保留时长（`recall_retention_days`）：已撤回记录的保留天数，默认为 7 天。
- 媒体下载上限（`max_media_mb`）：撤回时下载单文件的大小上限，默认为 20 MB。
- 单次查询上限（`max_query_results`）：群级配置，本群每次私聊查询最多返回的记录数，默认为 30 条。
- 定时清理：每日凌晨 04:17 自动清理过期的缓存、记录与本地媒体。

消息缓存与撤回记录保存在数据目录下的 `plugins/anti_recall/anti_recall.db` 中，下载的媒体文件保存在 `plugins/anti_recall/media/` 目录下。全局与群级配置保存在 Core 配置数据库中。若存在历史配置文件 `anti_recall_config.json`，启动时会自动导入，旧文件不再保存新设置，后续修改以数据库为准。

若需要指定外部数据目录，必须在启动前通过操作系统环境变量设置 `XDUCRAFT_DATA_DIR`（绝对路径），不能仅写在 `.env` 中。

## 本地开发与测试

```bash
pip install "nonebot-plugin-xducraft-core[onebot] @ git+https://github.com/FlyingPig278/nonebot-plugin-xducraft-core.git@v0.3.0"
pip install -e ".[dev]"
pytest
python -m build
```

## 许可证

本项目采用 [MIT License](LICENSE) 授权开源。

# 世界计划风格签到插件

# 注意
需要提前将数据配置到持久化目录，否则插件无法正常运行。

下载链接：

[123Pan(登录免付费)](https://1817184181.share.123865.com/123pan/fDUVVv-XM0Vh)  

[我的NAS](https://share.fnnas.net/s/ff8f53b4752e4016a6)

将文件解压到 `AstrBot/data/plugin_data/astrbot_plugin_signin/` 目录下。

确保文件目录结构如下：  

```
/AstrBot/data/plugin_data/astrbot_plugin_signin/
├── img/
│   ├── ena/
│   ├── knd/
│   └── ...
└── song/
    ├── songs.json
    └── images/

```


## 安装

```bash
cd AstrBot/data/plugins
git clone https://github.com/yonglanws/astrbot_plugin_signin.git
```

## 使用

发送 `签到` 即可。支持指定角色与签到角色：

```
签到                    # 随机角色（已设置签到角色时使用签到角色）
签到 ena                # 本次指定角色（东云绘名卡面）
设置签到角色 ena         # 把 ena 设为默认签到角色（东云绘名）
查看签到角色             # 查看当前签到角色
清除签到角色             # 清除签到角色，恢复签到时随机
设置签到昵称 可莉        # 设置签到卡片上显示的名字
```

角色选择优先级：`签到 <角色>`（本次指定）> 签到角色（`设置签到角色` 保存的值）> 随机。

签到昵称优先级：`设置签到昵称` 保存的值 > 平台昵称 > 默认名。

## 目录说明

| 目录|路径|说明|
|---|---|---|
|插件目录|`AstrBot/data/plugins/astrbot_plugin_signin/`|代码、字体、默认资源|
|**持久化目录**|`AstrBot/data/plugin_data/astrbot_plugin_signin/`|运行时数据，更新插件**不会**丢失|

首次启动时，插件会自动将默认资源（图片、歌曲）同步到持久化目录。此后所有运行时读写都在持久化目录中进行。

## 配置

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `sign_in_command` | string | `签到` | 签到触发指令 |
| `image_quality` | int | `90` | 图片质量（1-100），越大越清晰、体积越大 |
| `image_max_kb` | int | `300` | 图片大小上限（KB），发送前二次压缩的目标上限 |
| `history_keep_days` | int | `365` | 签到历史保留天数 |

在 AstrBot WebUI 插件设置页面直接修改后重载即可。

## 自定义

### 新增角色

在**持久化目录** `AstrBot/data/plugin_data/astrbot_plugin_signin/img/` 下操作：

1. 创建角色名目录（如 `miku/`）
2. 放入 `ok.png`、`yi.png`、`ji.png` 和卡面图片 `card_*.jpg`
3. 在插件目录的 `characters.json` 中添加角色信息（可选，用于别名搜索）
4. 重载插件即可

### 添加歌曲

编辑持久化目录下的 `plugin_data/astrbot_plugin_signin/song/songs.json`，封面放入 `song/images/{id}.png`。

### 更换字体

插件默认使用 `res/misans-subset.b64.txt`（MiSans WOFF2 子集，base64 约 1.8 MB，覆盖 GB2312 全部汉字、JIS X 0208 日文、假名和界面文案），比完整字体的 ~10.5 MB base64 小 83%。

修改 `main.py` 模板、`characters.json` 或歌曲数据后重新生成：

```bash
pip install fonttools brotli
python tests/build_font.py
# 可选：把生产数据目录带进来，把实际歌曲标题的字形也扫进去
python tests/build_font.py --data-dir /AstrBot/data/plugin_data/astrbot_plugin_signin
```

老部署没有 `res/misans-subset.b64.txt` 时会回退到插件根目录的 `MiSans-Medium.ttf`；替换完整 TTF 后重载即可，但请求体会回到 ~10.5 MB base64。子集里缺失的生僻字会逐字回退到系统字体栈。

## 常见问题

**Q: 图片显示不出来？**  
A: 检查持久化目录 `AstrBot/data/plugin_data/astrbot_plugin_signin/img/`。渲染失败会自动降级为文字签到。

**Q: 如何备份数据？**  
A: 复制持久化目录下的 `signin.db`（内含 QQ 号、签到昵称、签到角色、签到次数与历史）。

**Q: 设置了签到角色后如何确认？**  
A: 发送 `查看签到角色` 查看；发送 `清除签到角色` 恢复随机。`签到 <角色名>` 只覆盖本次，不改变已设置的签到角色。

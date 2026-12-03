# HITOMIRI Release

Official Android release distribution and issue feedback repository for **HITOMIRI**.  
**HITOMIRI** 安卓端官方发布与问题反馈渠道。

## Download / 下载安装

Download the latest Android APK from the [Releases](https://github.com/HITOMIRI/HITOMIRI-Release/releases) page.  
请前往 [Releases 页面](https://github.com/HITOMIRI/HITOMIRI-Release/releases) 获取最新安卓 APK 安装包。

### System Requirements / 运行要求

- **OS / 系统**：Android 7.1+（API 25+）
- **Architecture / 架构**：`arm64-v8a`
- **Graphics / 图形接口**：OpenGL ES 3.0

## Local Library & Sound Packs / 本地曲库与音效包目录

After granting storage permission on Android, HITOMIRI reads local content from `Documents/HITOMIRI/data/`:  
在安卓端完成存储授权后，HITOMIRI 会从 `Documents/HITOMIRI/data/` 读取本地内容：

| Directory / 目录 | Purpose / 用途 |
| --- | --- |
| `Documents/HITOMIRI/data/music/<Category>/<Song>/` | Local `.ugc` / `.sus` charts, audio, and jackets / 本地谱面、音频与封面 |
| `Documents/HITOMIRI/data/hitsounds/` | Hit sound packs (`.hitse`) / 打击音效包（`.hitse`） |
| `Documents/HITOMIRI/data/systemsounds/` | System UI & result sound packs (`.sysse`) / 系统与结算音效包（`.sysse`） |

> Select installed `.hitse` and `.sysse` packs under **Settings → Audio** (and use **Refresh packs** after adding or replacing files).  
> 放入 `.hitse` / `.sysse` 文件后，在游戏内 **设置 → 音频** 中刷新并选用对应音效包。

### Chart Category & Version Rules / 谱面分类与版本归属规则

- **Category (`@GENRE`)**：When both `@GENRE` and `@CHARTVER` are non-empty in a `.ugc` header, the song uses `@GENRE` as its category regardless of its folder name; otherwise, it uses the `<Category>` directory name.  
  当 `.ugc` 谱面头同时存在非空 `@GENRE` 与 `@CHARTVER` 时，分类以 `@GENRE` 为准；否则以所在一级分类目录名为准。
- **Version (`@CHARTVER`)**：Songs with a non-empty `@CHARTVER` header are grouped under that version in the Version sort view; songs without `@CHARTVER` are grouped under **`HITOMIRI`**.  
  `.ugc` 谱面头存在 `@CHARTVER` 时归类到对应版本；未填写时统一归类到 **`HITOMIRI`** 版本。

## Feedback & Bug Reports / 问题反馈与功能建议

Please submit bug reports or feature requests through [Issues](https://github.com/HITOMIRI/HITOMIRI-Release/issues/new/choose).  
如遇问题或有改进建议，请通过 [Issues](https://github.com/HITOMIRI/HITOMIRI-Release/issues/new/choose) 选择对应模板提交：

- **Bug Report / 问题反馈**：Include the app version, device model & Android version, reproduction steps, and screenshots or screen recordings when possible.
- **Feature Request / 功能建议**：Describe the use case and expected behavior clearly.

# 大冰的小屋热点监控工作台小九

#大冰的小屋　#音乐热点　#短视频选题

给歌手、乐手和短视频创作者选歌、找配乐、跟话题。先看本期推荐，再打开榜单或原帖核对选题。

[打开在线工作台](https://ngockien150-ai.github.io/dabing-music-hotspot-workbench/) · [下载 WorkBuddy 技能包和 Python 源码](https://github.com/ngockien150-ai/dabing-music-hotspot-workbench/raw/refs/heads/main/workbuddy-skill.zip)

在线版展示 2026 年 12 月 5 日 20:42（北京时间）发布的日报，共 15 张榜单、9 首精选、2 个话题和 3 条视频。网页随仓库发布更新，刷新页面不会触发采集。

## 工作内容

- 音乐分为多榜热门、飙升与新进、配乐 BGM。每首列出歌手、版本、名次、来源和推荐依据。
- 话题展示原帖、发布时间和互动读数，说明音乐创作者可以从哪里切入。
- 视频优先选适合个人复拍的弹唱、乐器和音乐创意。展示同一次核查取得的点赞、评论、收藏、转发和创作思路。
- 日报按北京时间归档。页面支持切换日期、查看本期推荐和榜单、调整外观。

## 工作原理

1. Python 从公开榜单、榜单快照和作品页收集候选。音乐来源包括抖音、汽水音乐、QQ 音乐、网易云音乐、酷狗、Shazam 和 Apple Music。每次可用来源可能不同。
2. 按歌名、歌手和录音版本匹配，合并同榜镜像。用同口径的历史榜位判断升降，用不同公司的榜单交叉核对。榜单热度与原声使用量分别记录。
3. 助手或编辑复核原帖、日期和数据，筛选可跟拍的选题。缺数、旧快照和未实播状态会标明。缺少四项互动数据的视频不入选。
4. 校验日报 JSON，按日期保存，再把各期数据嵌入单个 HTML。浏览器可离线读已保存的日报，查看外部来源和更新数据需要联网。

## 在 WorkBuddy 使用

需要支持本地文件和命令执行的桌面版 WorkBuddy。生成日报需要 Python 3.9 或更新版本，脚本只用标准库。

1. 下载上面的 ZIP，在 WorkBuddy 的技能管理页导入并启用。
2. 输入“打开大冰的小屋热点监控工作台小九，查看示例日报”。
3. 输入“更新今天的音乐热点，找出适合吉他弹唱的歌，并列出榜位和原帖”。继续使用同一工作区即可积累历史日期。

新日报留在本地。若要更新在线版，检查新生成的 HTML 后将其作为 index.html 发布。收集失败时保留上次有效数据和核验时间。平台可能限制访问或隐藏部分互动指标。

## 直接使用源码

解压技能包，在包含 SKILL.md 的目录执行以下命令，可离线生成示例工作台。

```sh
python3 scripts/workbench.py publish --workspace ./demo --input assets/example.json
```

打开 demo 目录中的“热点监控工作台.html”。更新流程见包内 SKILL.md，字段见 references/workbench.md，选曲规则见 references/music.md。

版本 1.1.0 · 维护者 ngockien150-ai · [问题反馈](https://github.com/ngockien150-ai/dabing-music-hotspot-workbench/issues)

# 媒体徽章包（Glen 定制）

仿 CapyPlayer / REX 官方"戏精俱乐部"画质徽章风格，图标使用官方 CDN 直链，稳定可用。

## 文件说明

- `badges.json` — 精选版：110 条规则 / 13 分组。覆盖分辨率、HDR、编码、色深、帧率、音频、片源、评级、封装。推荐日常使用，加载快。
- `badges-full.json` — 完整版：727 条规则 / 41 分组。在精选版基础上增加流媒体平台、字幕、配音、发行地区等全部标记。

## 导入到播放器

1. 把本目录的 JSON 上传到你自己的 GitHub 公开仓库（如 `media-badges`）。
2. 得到 raw 链接，格式：
   `https://raw.githubusercontent.com/<你的用户名>/<仓库名>/main/badges.json`
3. CapyPlayer / REX → 设置 → 媒体徽章 → 右上角「+」→ 粘贴链接 → 启用。

## 自定义

JSON 结构：

```json
{
  "groups": [ { "id": "gr", "name": "分辨率", "color": "#FFBE01", "borderColor": "#00000000", "isExpanded": true } ],
  "filters": [
    {
      "type": "filter",
      "id": "r4",
      "name": "4K Ultra HD",
      "pattern": "(?i)(...)",
      "tagColor": "#00000000",
      "borderColor": "#00000000",
      "textColor": "#FFFFFF",
      "tagStyle": "filled",
      "imageURL": "https://.../r4.png",
      "isEnabled": true,
      "groupId": "gr"
    }
  ]
}
```

- `pattern`：正则，匹配片源文件名，命中即显示该徽章
- `imageURL`：徽章图标直链（PNG）
- `groupId`：关联到 groups 里的分组，控制配色和折叠
- `tagStyle`：`filled` 或 `outline`

## 来源

规则与图标基于 `zxxlxj/rex-m` 的戏精俱乐部配置包（普通版 727 项），按 GLEN 使用习惯精简整理。图标版权归原作者所有。

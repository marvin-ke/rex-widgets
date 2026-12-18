# Rex Widgets

自用 Rex 播放器扩展模块与首页配置仓库。

## 1. 首页配置 (`marvin-home.rex`)
包含完整的 Rex 发现页布局、模块引用与 HTML 卡片模板（不含任何 Emby 密钥或密码）。

- **导入地址：**
  ```text
  https://raw.githubusercontent.com/marvin-ke/rex-widgets/main/marvin-home.rex
  ```

## 2. 模块列表

### Emby 最近更新 (`rex_emby_recent.js`)
展示 Emby / Jellyfin 最近更新的剧集（含最新季集数与更新时间提示，如 `第1季·第53集 · 2小时前`）及最近入库电影，并自动关联 TMDB ID 以便在 Rex 内直接点播。

- **导入地址：**
  ```text
  https://raw.githubusercontent.com/marvin-ke/rex-widgets/main/rex_emby_recent.js
  ```
- **模块参数：**
  - `Emby 服务器地址`：如 `http://192.168.1.10:8096`
  - `Emby API Key`：Emby 后台「高级 → API 密钥」生成
  - `用户 ID（可选）`：留空自动获取第一个用户

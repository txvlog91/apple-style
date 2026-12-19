# Apple Glass 图标包 · 发布到 AstroBox 官方源 指南

## 结论
要让大家在 AstroBox 里搜到并下载，**必须走官方源 AstroBox-Repo**，流程就是：
GitHub 建发布仓库 → 提交 Pull Request 到 `AstralSightStudios/AstroBox-Repo` → 官方审核合并（CDN 缓存 3~6 小时）→ AstroBox 客户端可搜到。
不用自己搞服务器；GitHub 只是"存文件+提交审核"的地方。

`apple_glass_repo/` 目录已经把要上传的东西全部做好了，直接拖到 GitHub 即可。

---

## 方式 A（推荐，官方网页向导，全自动）
1. 打开 https://abox.run/creator-tools/resource-management/free-resources （CreatorConsole，需登录并授权 GitHub）
2. 填写：
   - 名称：`Apple Glass`
   - 简介：复制 `apple_glass_repo/manifest_v2.json` 里的 description
   - 作者：`ZY造物`
   - 标签：`苹果;Apple Watch;液态玻璃;图标包;官方图标`
   - 支持设备：勾选 `Xiaomi Smart Band 11 (xmb11)` 和 `Xiaomi Smart Band 11 NFC (xmb11nfc)`
   - 资源包体：上传 `apple_glass_repo/apple-glass-xmb11.crpack`
   - 图标 / 封面 / 预览图：分别上传 `icon.png`、`cover.png`、`preview/` 里的三张图
3. 点「下一步」→ 填仓库名 `apple-glass` → 点「创建并上传」（自动在你的 GitHub 下建仓库并上传 manifest_v2.json + 资源）
4. 点「提交 Pull Request」→ 填标题 `提交 Apple Glass` → 提交
5. 在 CreatorConsole「资源管理 → 审核列表」看状态，通过后上线

## 方式 B（手动）
1. GitHub 新建仓库，名字 `apple-glass`，分支必须是 `main`
2. 把 `apple_glass_repo/` 里除 `index_row.txt`、`README.md` 外的文件全部上传到仓库根目录：
   ```
   manifest_v2.json
   apple-glass-xmb11.crpack
   icon.png
   cover.png
   preview/preview_sheet_wall.png
   preview/preview_sheet.png
   preview/preview_sheet_white.png
   ```
   注意：把 `manifest_v2.json` 里 `links[0].url` 的 `YOUR_GITHUB` 改成你的 GitHub 用户名。
3. 记住仓库最新一次提交的短哈希（7 位，例如 `a1b2c3d`）
4. Fork `https://github.com/AstralSightStudios/AstroBox-Repo`
5. 在你 fork 的仓库里编辑根目录 `index_v2.csv`，在文件末尾新加一行（把 `YOUR_GITHUB`、`COMMIT_HASH` 替换掉）：
   ```
   apple_glass,Apple Glass,res_pack,YOUR_GITHUB,apple-glass,COMMIT_HASH,icon.png,cover.png,"苹果;Apple Watch;液态玻璃;图标包;官方图标",xiaomi,xmb11;xmb11nfc,
   ```
6. 提交 → 回到 GitHub 向 `AstralSightStudios/AstroBox-Repo` 开 Pull Request（base 选 main，compare 选你 fork 的 main）
7. 等审核合并，3~6 小时后 AstroBox 客户端可见

---

## 字段对应关系（别填错）
- 资源类型 restype：`res_pack`（资源包/图标包，不是 quick_app 也不是 watchface）
- id：`apple_glass`（必须与仓库里的 themeId 一致，manifest 和 index_v2.csv 必须相同）
- 设备 ID：`xmb11`（小米手环 11）、`xmb11nfc`（小米手环 11 NFC）
- manifest 里的 `downloads` 键必须和 `index_v2.csv` 的 `devices` 列完全一致
- 审核要求免费资源：可以标注开源链接；付费字段 `paid_type` 留空即免费
- 官方规定：免费资源数量需 ≥ 付费资源 2 倍（你只发免费，无影响）

## 官方参考
- 文档：https://abox.run/docs/creator-tools/resource-management/free-resources
- 仓库：https://github.com/AstralSightStudios/AstroBox-Repo
- 适配规范：https://github.com/AstralSightStudios/AstroBox-Repo/blob/main/assets/docs/ResAdptV2.md
- 同类型已上线示例：`material`（Material 图标包）、`cupertino`（图标包 Cupertino）

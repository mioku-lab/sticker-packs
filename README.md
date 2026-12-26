# Mioku 表情包

Mioku 表情包资源库。

完整格式和约束见 [资源包文档](https://mioku.top/guide/resource-packs)。

## 目录

```text
packs/<name>/
  pack.json
  avatar.png
  LICENSE
  content/
    stickers.json
    images/<character>/1.png
    images/<character>/1.json
    images/<character>/2.gif
    images/<character>/2.json
```

- `pack.json` 的 `id` 必须和目录一致，例如 `packs/example-stickers/pack.json` 对应 `example-stickers`。
- `pack.json` 必须声明 `avatar`，使用透明背景的大头照，建议 256×256；旧的 `cover` 字段已移除，不再读取。
- `version` 是这个表情包的版本，改动内容后需要提升它。
- 一个资源包可以包含多张表情。每张表情用数字命名，并配一个同名的 `<数字>.json` 元数据文件；元数据为空时可以写 `{}`，聊天侧会退回使用图片文件名作为名称。
- `content/stickers.json` 列出角色和每张表情的 `id`、`character`、`file`。`id` 必须是数字并与图片文件名一致；`label` 可选，作为备用名称；`metadata` 可选，默认取图片同目录的同名 JSON。
- `<数字>.json` 可包含 `category`、`emotions`、`description`、`overlay_text`、`tags`、`scenes`，用于聊天侧的表情选择与搜索。
- 图片支持 PNG、JPG、GIF、WebP。包内不允许脚本或可执行文件。
- 包内需要一个 `LICENSE` 文件。
- 在 WebUI 下载后，表情会自动进入聊天插件的表情包候选，并按资源包文件夹勾选启用；发布新版本后，WebUI 会显示更新按钮，更新会替换旧版本并保留启用状态。

## 本地检查

```bash
npm install
npm run validate
npm run pack
```

`npm run pack` 会在 `dist/` 生成 `.mioku-pack`、`index.json` 和自动生成的 release notes。

## 发布

1. 修改表情包并提升对应 `pack.json` 的 `version`（内容变了但版本没变会导致发布失败）。
2. 提交到 `main`。
3. 推送版本标签，例如：

```bash
git tag v1.0.0
git push origin main --tags
```

发布工作流会读取最新稳定版本的 `index.json` 作为基础：只打包并上传有更新的表情包，索引里未更新的表情包继续指向原来的资源包地址。

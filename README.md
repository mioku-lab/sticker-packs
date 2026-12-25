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
    images/<character>/<sticker>.png
```

- `pack.json` 的 `id` 必须和目录一致，例如 `packs/example-stickers/pack.json` 对应 `example-stickers`。
- `pack.json` 必须声明 `avatar`，使用透明背景的大头照，建议 256×256；旧的 `cover` 字段已移除，不再读取。
- `version` 是这个表情包的版本，改动内容后需要提升它。
- `content/stickers.json` 列出角色、表情 ID、标签和图片路径。标签用来描述表情的含义，聊天侧接入后会按标签选择。
- 图片支持 PNG、JPG、GIF、WebP。包内不允许脚本或可执行文件。
- 包内需要一个 `LICENSE` 文件。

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

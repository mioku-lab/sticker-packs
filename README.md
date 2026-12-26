# Mioku 表情包

Mioku 表情包资源库。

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

## 资源和许可

除特殊说明，全部表情包均收集自网络，不遵循MIT许可。若有侵权请联系删除。
表情包元数据为原创内容，遵循MIT开源许可。

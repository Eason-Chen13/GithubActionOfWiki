# MCWiki 图片抓取（GitHub Actions）

把 `zh.minecraft.wiki` 的 64,250 张原始图片（约 10 GB）在 GitHub Actions 的境外机器上抓下来，打包成分片上传到 Release，本地再用 gh-proxy 加速拉回。

## 为什么这么做

本地直连 `zh.minecraft.wiki` 只有 21–38 KB/s（中国电信 → Cloudflare LAX），10 GB 要 80 小时。
GitHub Actions 的 runner 在 Azure 机房，抓同一个站是干净的带宽。

## 怎么跑

1. 把本目录推到 GitHub（public 或 private 都行，public 不限分钟数）
2. 仓库页面 → **Actions** → 左侧 **fetch-mcwiki-images** → **Run workflow**
3. 参数保持默认（`workers=24`, `part_limit_gb=1.8`），点 **Run workflow**
4. 大约 20–40 分钟后，去 **Releases** 页面看 `images-v1`，会有若干 `img-partNN.tar`

## 本地取回

拿到 Release 后，用 gh-proxy 加速下载（把 release 里的 asset URL 套一层）：

```
https://v4.gh-proxy.org/https://github.com/<owner>/<repo>/releases/download/images-v1/img-part01.tar
```

或者直接 `gh release download images-v1`（如果 CLI 本身够快就不必套代理）。

## 解包

```bash
# MediaWiki 根目录下执行
tar -xf img-part01.tar
tar -xf img-part02.tar
# ...
```

分片内路径是 `images/a/ab/Foo.png`，正好是 MediaWiki `$wgHashedUploadDirectory = true` 期望的布局。

## 然后

```bash
php maintenance/rebuildImages.php --missing
php maintenance/refreshImageMetadata.php --force --mediawiki-extensions
php maintenance/initSiteStats.php --update
```

## 已知限制

- Release 单文件上限 2 GB，所以按 1.8 GB 切片
- 单个 job 上限 6 小时（本流程远低于）
- `images-original.txt` 每行一个 `/images/...` 路径，来自 164,686 条引用去重后剔掉 11.6 万缩略图的结果

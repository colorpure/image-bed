# image-bed

GitHub + jsDelivr 图床，用来给图片生成外链。
仓库 `colorpure/image-bed`，公开，分支 `master`。

## 怎么用

不需要 PicGo 这类客户端。直接把图片发给 MiniMax Code（MCode）里的 `image-bed` skill，它会调用本仓库的 `upload.sh` 上传，再把外链回给你。

手动上传：

```bash
~/Projects/image-bed/upload.sh 图片1.png 图片2.jpg
```

脚本做四件事：

1. 把图片复制到 `images/年/月/`，用时间戳重命名
2. `git commit`（提交）
3. `git push`（推送）到 GitHub
4. 输出外链

外链格式：

```
https://cdn.jsdelivr.net/gh/colorpure/image-bed@master/images/2026/12/20261218-104730-31309.png
```

jsDelivr（CDN，内容分发网络）打不开时，用 raw（原始文件）直链：

```
https://raw.githubusercontent.com/colorpure/image-bed/master/images/2026/12/20261218-104730-31309.png
```

## 网络

2026-12-18 起，SSH（安全外壳协议）22 端口被 Loon 的 TUN 模式掐断，仓库改成 HTTPS 推送：

- `origin` = `https://github.com/colorpure/image-bed.git`
- 仓库级代理 `http.proxy` / `https.proxy` = `http://127.0.0.1:7899`

代理端口写在 `.git/config` 里，Loon 换端口后要改这两条。GitHub 连通性偶尔抖动，推送失败时重跑一次即可。

## 注意

- 仓库是公开的，不要传身份证、密码、私人聊天记录这类敏感图。
- jsDelivr 有缓存，删掉文件后外链仍可能长期有效。
- 删图、换图要直接操作本仓库。

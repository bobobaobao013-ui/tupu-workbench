# 静态部署

工作台入口为 `public/index.html`。不需要编译、后端、数据库、环境变量或 API Key。

## 本地预览

```bash
python3 -m http.server 8080 --directory public
```

访问 <http://localhost:8080>。也可以直接下载并在浏览器中打开 HTML。涉及剪贴板或视频编码时，浏览器的权限与能力会影响可用功能。

## 部署目录

只发布 `public` 目录即可。`docs` 中的宣传图、`examples` 中的演示工程和 README 都不需要作为应用运行时资源发布。

## Cloudflare Pages

从 Pages 的 Git 仓库导入入口连接本仓库：

| 设置 | 值 |
| --- | --- |
| Production branch | `main` |
| Framework preset | `None` |
| Build command | `exit 0` |
| Build output directory | `public` |
| Root directory | 留空 |
| Environment variables | 不需要 |

这是 Pages 的设置。已有的 Workers 部署不需要为了更新 README 或图片而更改设置；Workers 使用自己的部署流程。

参考：[Cloudflare 静态 HTML 部署](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/)。

## Vercel

导入 GitHub 仓库，并设置：

| 设置 | 值 |
| --- | --- |
| Framework Preset | `Other` |
| Root Directory | 仓库根目录 |
| Build Command | 开启 Override 后留空 |
| Output Directory | `public` |
| Environment Variables | 不需要 |

参考：[Vercel 构建设置](https://vercel.com/docs/builds/configure-a-build#skip-build-step)。

## 其他静态托管

把 `public/index.html` 放到站点根目录，索引文件设为 `index.html`。平台应以 HTML 文档响应，并通过 HTTPS 提供服务。

部署成功后仍应从目标用户的网络检查可达性。域名能打开或平台显示部署成功，并不代表不同地区和运营商都能稳定访问。

## 迁移草稿

草稿属于当前网址和浏览器的本地存储。换域名前，先在旧网址导出 JSON 工程，再到新网址导入。域名变更不会自动搬迁浏览器草稿。

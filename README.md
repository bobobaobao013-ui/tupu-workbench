# 图谱工作台 · Cloudflare Pages 发布包

当前工作台是纯静态网页。此发布包将现有 HTML 原样放到 public/index.html，保留全部图表、组合海报、导入、动画与导出功能。

不需要 Node.js 构建、后台服务器、数据库或 API 密钥。

## 文件

- public/index.html：真正要发布的工作台。
- deploy-settings.json：本项目的部署参数，供填写时对照。
- README.md：本说明。

## 第一步：把代码保存到 GitHub

1. 打开 https://github.com/new 并登录你的 GitHub。
2. 仓库名建议填写 tupu-workbench。可以选择 Private，Cloudflare Pages 也支持连接私有仓库。
3. 勾选添加 README，创建仓库，以便有一个初始分支。
4. 回到仓库首页，选择 Add file → Upload files。
5. 解压发布包，将 public 文件夹和 deploy-settings.json 上传到仓库根目录。README.md 可替换仓库初始化时的说明。
6. 提交保存。确认仓库里实际存在 public/index.html。

上传的是解压后的文件，不是 ZIP 本身。public 文件夹里应直接看到 index.html。

## 第二步：连接 Cloudflare Pages

1. 打开 https://dash.cloudflare.com/ 并登录。
2. 进入 Workers & Pages，选择 Create application。
3. 进入 Pages 分页，选择 Import an existing Git repository；部分界面显示为 Connect to Git。
4. 选择 GitHub，按页面提示安装并授权 Cloudflare Workers & Pages。
5. 在仓库权限中，可选 Only select repositories，仅选择 tupu-workbench。
6. 返回 Cloudflare，选择该仓库并进入 Begin setup。

若页面要求填写 Deploy command 或给出 npx wrangler deploy，请返回 Pages 的 Git 仓库导入流程，使用下面这组 Pages 设置。

## 第三步：按实际项目填写参数

| 设置 | 填写 |
| --- | --- |
| Project name | tupu-workbench；若已占用，加一个你喜欢的后缀 |
| Production branch | main；以 GitHub 上实际的默认分支名为准 |
| Framework preset | None |
| Build command | exit 0 |
| Build output directory | public |
| Root directory / Path | 留空 |
| Environment variables | 不用添加 |
| Custom domain | 可以暂时不配置 |

此项目没有编译步骤。exit 0 直接以成功状态结束构建，Cloudflare 随后发布 public 目录。

点击 Save and Deploy，等待页面显示部署成功。复制页面实际给出的 HTTPS 网址，通常以 .pages.dev 结尾。

## 第四步：验证发布结果

使用刚生成的网址检查：

1. 首页正常打开，能看到“图谱工作台”和图表。
2. 基础图表、组合海报均能切换。
3. 导入 CSV 后，数据和图形更新。
4. 修改配色与标题有响应。
5. 能播放动画，并实际下载一个 SVG 和透明 PNG。
6. 刷新页面后，本浏览器的草稿还能恢复。
7. 用手机打开网址，检查模板库和编辑面板。

线上网址是否能访问，需要在真正部署完成后验证；发布包准备完成不等于已经上线。

## 后续更新

替换 GitHub 仓库中的 public/index.html 并提交后，已连接的 Pages 项目会自动重新部署。

草稿保存于各自浏览器本地。第一次从本地文件切换到线上网址，可先导出 JSON 工程，再在网页导入，继续编辑自己的作品。

## 官方参考

- 静态 HTML：https://developers.cloudflare.com/pages/framework-guides/deploy-anything/
- GitHub 连接：https://developers.cloudflare.com/pages/configuration/git-integration/github-integration/
- 构建设置：https://developers.cloudflare.com/pages/configuration/build-configuration/

发布包对应工作台第 33 版，HTML SHA-256：

    9815be7db8c25941bb337b1b1e3120bc755af1d40f84265ad9f756ed051a6485

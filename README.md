# 图谱工作台 · Tupu Workbench

**把数据做成图表，也做成完整的数据海报。**

A local-first chart and infographic editor. Editable SVG, animated charts, and data-driven poster templates — in a single HTML file.

[**在线体验 →**](https://tupuworkbench.tupustudio.workers.dev/) · [下载单文件 HTML](https://github.com/bobobaobao013-ui/tupu-workbench/raw/refs/heads/main/public/index.html) · [English](README.en.md) · [示例工程](showcase/README.md) · [MIT License](LICENSE)

![图谱工作台：用现有图种生成图表模块，编排文化、生态与声音主题的数据作品](showcase/cover.jpg)

| 103 个图表与海报模板 | 15 个组合海报模板 | 96 套配色预设 | 10 种导出格式 |
| :---: | :---: | :---: | :---: |
| 88 个基础图表，覆盖比较、趋势、分布、关系与时序 | 多种图表共用数据，联动生成整页内容 | 国风、莫兰迪、清新、同色阶、高级灰与荧光 | SVG / PNG / JPG / PDF / GIF / MP4 / WebM / HTML / CSV / JSON |

不必从零写可视化代码。选一个模板，导入表格，调整配色、文字与背景，导出后继续设计。适合做信息设计练习、作品集、数据新闻、研究展示和社交平台长图。

## 看看实际怎么用

下面是当前工作台的实际操作：选择海报 → 导入 CSV → 修改数据 → 切换配色 → 播放动画 → 导出 SVG。

![实际工作台操作动图：导入数据、联动更新多图、改配色、预览动画和打开导出面板](showcase/workflow.gif)

[查看完整工作台截图](showcase/workbench.jpg)

### 一张表，联动一整页

在「组合海报」里，主图、辅助图和关键数字来自同一份数据。修改数据后，关联模块一起更新；切回「基础图表」时，两边各自保留编辑进度。

| 你想做什么 | 工作台提供什么 |
| --- | --- |
| 一张清楚的统计图 | 柱状、条形、折线、面积、饼图、热力、散点、箱线、分布图等 |
| 更有表现力的图形 | 极坐标柱状、三角柱状、叠叶扇形、放射花瓣、半圆气泡矩阵、弧形赛道、弦图、波面与织谱等 |
| 一张完整的数据海报 | 15 个组合模板，包括夜间社群、织物图谱、城市声音、关系轨迹、环形年鉴等 |
| 统一视觉风格 | 配色预设、逐色拾色器、独立背景色、自定义图片背景，以及阴影、发光、纸感等效果 |
| 精简辅助信息 | 标题、图注、图例、坐标轴、参考线等开关，以及分别可调的文字尺寸；具体选项随图种变化 |
| 接着用设计软件加工 | 导出带文字节点的 SVG，在 Illustrator 等软件中继续修改 |

[查看全部 103 个模板 →](showcase/TEMPLATES.md)

## 用现有图种做出的作品

**下面三张是图表模块导出后的排版示例。** 每个小图都由本仓库的工作台生成，整页标题、裁切、位置与编排另行设计；它们不是一个按钮直接复刻的整页模板。图中使用合成演示数据。

### 风起东方 · 地域 × 形态 × 材料

![风起东方：青绿与朱砂配色的风筝文化数据海报，包含桑基图、花瓣图、极坐标柱图与圆弧条形图](showcase/poster-kite.jpg)

[7 个可导入的模块工程](showcase/README.md#风起东方) · [完整海报 SVG](showcase/wind-from-the-east.svg)

<table>
  <tr>
    <td width="50%"><img src="showcase/poster-forest.jpg" alt="林间呼吸：鼠尾草绿生态数据海报，包含环形热力图、极坐标柱状图、圆形打包图、山脊曲线与蜂群分布图" width="100%"></td>
    <td width="50%"><img src="showcase/poster-tide.jpg" alt="潮汐有记忆：深蓝同色系声音数据海报，包含频谱网格、环形节律、点阵和半圆气泡矩阵" width="100%"></td>
  </tr>
  <tr>
    <td><strong>林间呼吸</strong><br>同色系、环形构图与多层生态观测。<br><a href="showcase/README.md#林间呼吸">7 个模块工程</a> · <a href="showcase/forest-breathing.svg">海报 SVG</a></td>
    <td><strong>潮汐有记忆</strong><br>深蓝、频谱波面与时间节律。<br><a href="showcase/README.md#潮汐有记忆">7 个模块工程</a> · <a href="showcase/tidal-memory.svg">海报 SVG</a></td>
  </tr>
</table>

想先试能直接生成整页的模板？这里还有 [3 个原生组合海报工程](showcase/README.md#原生组合海报)，导入 JSON 后即可编辑。

## 立即开始

### 在线使用

打开 [图谱工作台](https://tupuworkbench.tupustudio.workers.dev/)，选择「基础图表」或「组合海报」，载入示例或导入自己的数据。

演示站使用 Cloudflare Workers。不同地区与运营商的访问情况可能不同；也可以下载 HTML，在本地使用。

### 本地使用：不需要安装依赖

1. [下载 `public/index.html`](https://github.com/bobobaobao013-ui/tupu-workbench/raw/refs/heads/main/public/index.html)。
2. 用现代桌面浏览器打开。
3. 选择模板，导入 CSV / TSV / XLSX / JSON，调整数据映射。
4. 修改样式，预览动画，导出作品。

也可以克隆后启动一个静态服务器：

```bash
git clone https://github.com/bobobaobao013-ui/tupu-workbench.git
cd tupu-workbench
python3 -m http.server 8080 --directory public
```

然后打开 <http://localhost:8080>。Windows 如果没有 `python3` 命令，可以改用 `python`。

### 导出后还能做什么

| 格式 | 用途 |
| --- | --- |
| **SVG** | 矢量图形与文字继续编辑；打开到 Illustrator 后，文字显示还取决于本机字体 |
| **PNG / JPG / PDF** | 作品集、文档、演示与社交平台；PNG 支持透明背景 |
| **GIF / MP4 / WebM** | 图表动画；视频格式是否可用取决于浏览器的编码支持 |
| **HTML** | 分享可播放的独立图表网页 |
| **CSV / JSON** | 保存数据、备份工程、换设备继续编辑 |

## 本地处理与草稿

工作台的表格解析、绘图和导出在浏览器内完成；本项目没有业务数据上传接口，也不需要 API Key。草稿保存在当前浏览器的本地存储中。

换域名、换浏览器、清除浏览数据或换设备前，请先导出 JSON 工程。自定义背景图片也会占用本地存储，重要作品建议保留工程备份。

## 开发与部署

当前应用是一个自包含的 HTML 文件：

- [`public/index.html`](public/index.html)：工作台页面、样式、模板、渲染与导出逻辑。
- [`showcase/`](showcase/README.md)：24 个可导入工程，以及 3 张排版示例的完整 SVG。
- [`showcase/TEMPLATES.md`](showcase/TEMPLATES.md)：图种目录与组合海报清单。
- [`showcase/DEPLOYMENT.md`](showcase/DEPLOYMENT.md)：静态部署参数。
- [`CONTRIBUTING.md`](CONTRIBUTING.md)：反馈问题、补充图种与贡献方式。

不需要 Node.js 构建、后端服务或数据库。支持托管静态文件的平台均可部署。

## 一起把图表做得更好

欢迎在 [Issues](https://github.com/bobobaobao013-ui/tupu-workbench/issues) 提交新图种建议、数据映射问题或浏览器兼容问题，也欢迎通过 Pull Request 改进模板、配色和示例。

如果它帮你完成了一张图，欢迎给项目一个 **Star**，或分享你的作品和用法。真实案例会帮助这个工具继续成长。

## License

[MIT](LICENSE) · Copyright © 2026 Tupu Workbench contributors.

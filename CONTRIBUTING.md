# 参与图谱工作台 / Contributing

欢迎补充图种、改善默认配色、修复导入导出问题，或分享清楚、可复现的使用反馈。

## 报告问题

请在 [Issues](https://github.com/bobobaobao013-ui/tupu-workbench/issues) 中说明：

1. 图种名称与操作步骤。
2. 期望结果和实际结果。
3. 浏览器、系统，以及出问题的导入或导出格式。
4. 能复现问题的最小示例表格或 JSON 工程；分享前请移除个人或敏感数据。

## 提议新图种

请附参考图或来源链接，并说明：图形表达哪几个字段、需要什么数据结构、数值具体映射到什么视觉属性。也欢迎附一份小型演示数据。

## 提交代码

1. Fork 仓库，新建分支。
2. 修改 `public/index.html`；当前应用没有编译流程。
3. 在浏览器里检查受影响的模板：载入示例、编辑数据、调整样式、预览动画、导出 SVG，以及 JSON 工程导入往返。
4. 提交 Pull Request，说明解决的问题、变化后的行为及验证方式。涉及视觉效果时，请附修改前后的截图。

图种代码集中在模板定义、专用数据映射、样式面板和渲染器中。新增图种时请一并提供有针对性的示例数据、合适的动效，以及必要的辅助信息开关。组合海报应由至少两种图表组成。

## English

Issues and pull requests are welcome in Chinese or English. For bugs, include reproducible steps, browser details, expected and actual behavior, and a minimal dataset or JSON project. For new chart proposals, describe the data fields and visual encodings and attach a reference.

The application lives in `public/index.html` and has no build step. Verify changes in a browser, including data editing, animation, SVG export, and JSON import/export where relevant. Include before/after screenshots for visual changes.

Contributions are made under the repository's [MIT License](LICENSE).

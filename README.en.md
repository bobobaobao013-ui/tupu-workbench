# Tupu Workbench · 图谱工作台

**Turn spreadsheets into charts, and charts into data stories.**

A local-first chart and infographic editor in a single HTML file. Import data, explore visual forms, compose multi-chart posters, and export editable SVG or animated graphics.

[**Try the workbench →**](https://tupuworkbench.tupustudio.workers.dev/) · [Download the HTML](https://github.com/bobobaobao013-ui/tupu-workbench/raw/refs/heads/main/public/index.html) · [中文](README.md) · [Example projects](showcase/README.md) · [MIT License](LICENSE)

![Tupu Workbench: cultural, ecological, and acoustic data stories built with its chart renderers](showcase/cover.jpg)

| 103 templates | 15 composite posters | 96 palettes | 10 export formats |
| :---: | :---: | :---: | :---: |
| 88 individual chart types | Multiple charts driven by a shared dataset | Custom colors and independent backgrounds | SVG, PNG, JPG, PDF, GIF, MP4, WebM, HTML, CSV, JSON |

## See it in action

Actual editor interactions: choose a poster, import CSV, edit a value, switch palettes, preview animation, and open SVG export.

![Real editor workflow: import data, update linked charts, change palettes, preview animation, and export](showcase/workflow.gif)

[Full editor screenshot](showcase/workbench.jpg)

## What makes it useful

- **Charts for design.** Standard statistical charts alongside radial columns, triangular bars, overlapping petals, half-circle bubble matrices, curved tracks, chord diagrams, and spectral meshes. [Browse the template catalog](showcase/TEMPLATES.md).
- **Data-driven poster templates.** A main visualization, supporting charts, and summary figures can share one dataset. Chart and poster workspaces retain their editing state independently.
- **Editable vector output.** Export SVG with text nodes for further editing in Illustrator and other vector tools. Text appearance depends on locally installed fonts.
- **Control the presentation.** Palette presets, individual color pickers, adjustable type, independent background colors, uploaded image backgrounds, shadows, glow, and paper-like finishes. Available controls depend on the chart type.
- **Animation for individual charts and posters.** Preview in the editor and export GIF or video; MP4 and WebM depend on browser codec support.
- **A small deployment surface.** No package installation, API key, database, or application server. The current application is a self-contained HTML file.

The current editor interface is in Chinese. This English README documents its features and setup; it does not indicate an English UI translation.

## Gallery

The following are **editorial layouts assembled from charts exported by Tupu**. Every chart module uses this repository's renderer; typography, cropping, positioning, and page composition were arranged separately. These three complete layouts are not one-click poster templates. All datasets are synthetic demonstrations.

![Paper Takes Flight: a cultural data story combining Sankey flows, petal charts, radial columns, and arc bars](showcase/poster-kite.jpg)

[Module projects](showcase/README.md#风起东方) · [Complete SVG](showcase/wind-from-the-east.svg)

<table>
  <tr>
    <td width="50%"><img src="showcase/poster-forest.jpg" alt="A Forest, in Slow Motion: an ecological data story in sage greens" width="100%"></td>
    <td width="50%"><img src="showcase/poster-tide.jpg" alt="Tidal Memory: a blue acoustic data story with spectral meshes and circular rhythms" width="100%"></td>
  </tr>
  <tr>
    <td><strong>A Forest, in Slow Motion</strong><br><a href="showcase/README.md#林间呼吸">Module projects</a> · <a href="showcase/forest-breathing.svg">Complete SVG</a></td>
    <td><strong>Tidal Memory</strong><br><a href="showcase/README.md#潮汐有记忆">Module projects</a> · <a href="showcase/tidal-memory.svg">Complete SVG</a></td>
  </tr>
</table>

For directly editable full-page outputs, start with the [three native composite poster projects](showcase/README.md#原生组合海报).

## Quick start

Open the [live workbench](https://tupuworkbench.tupustudio.workers.dev/), or [download `public/index.html`](https://github.com/bobobaobao013-ui/tupu-workbench/raw/refs/heads/main/public/index.html) and open it in a modern desktop browser.

1. Choose a chart or composite poster template.
2. Load its sample or import CSV, TSV, XLSX, or JSON.
3. Map columns, then adjust colors, typography, and background.
4. Preview the animation and export your work.

The live demo is hosted on Cloudflare Workers. Reachability can vary by region and network; the local HTML is an alternative.

To serve the repository locally:

```bash
git clone https://github.com/bobobaobao013-ui/tupu-workbench.git
cd tupu-workbench
python3 -m http.server 8080 --directory public
```

Open <http://localhost:8080>. On Windows, use `python` if `python3` is unavailable. There is no build or dependency-install step.

## Files and exports

| Format | Intended use |
| --- | --- |
| SVG | Editable vector shapes and text |
| PNG / JPG / PDF | Documents, portfolios, presentations, and social sharing; PNG supports transparency |
| GIF / MP4 / WebM | Animated graphics; video availability depends on the browser |
| HTML | A standalone, playable chart page |
| CSV / JSON | Data exchange and editable project backups |

## Local data and drafts

Data parsing, rendering, and export run in the browser. This project has no application data-upload endpoint and requires no API key. Drafts live in the current browser's local storage.

Export JSON before changing domain, browser, or device, or clearing browser storage. Uploaded background images consume local storage too; keep backups of important projects.

## Contribute

[Open an issue](https://github.com/bobobaobao013-ui/tupu-workbench/issues) with a reproducible problem or a chart suggestion. New visual forms, better defaults, palette improvements, documentation, and accessibility fixes are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

If Tupu helps you make something, consider giving the repository a **Star** or sharing your result.

## License

[MIT](LICENSE) · Copyright © 2026 Tupu Workbench contributors.

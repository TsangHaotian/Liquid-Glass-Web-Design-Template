# Liquid Glass Web Design Template

> 液态玻璃（Liquid Glass）网页设计模板 —— 单文件、零依赖、可实时调参并一键导出静态模板的玻璃拟态参考卡片。

**[在线预览](https://tsanghaotian.github.io/Liquid-Glass-Web-Design-Template/)** · [仓库地址](https://github.com/TsangHaotian/Liquid-Glass-Web-Design-Template) · [源码 index.html](index.html)

---

## 简介

这是一张可拖拽的「液态玻璃」参考卡片：背景文字场透过卡片产生**边缘折射**，配合镜面高光与柔和投影，还原 Apple Liquid Glass 的材质观感。

右下角的调参面板可实时调节 10 项材质参数，调到满意后点击 **「导出模板」**，即可下载一份**参数已固化、不含调参代码**的独立 HTML，直接用于生产页面或作为组件起点。

## 特性

- **单文件零依赖**：纯 HTML / CSS / JS，无构建步骤、无外链资源，双击即用。
- **真实折射**：SVG `feDisplacementMap` + Canvas 程序化生成的「边缘透镜」位移贴图，中心平坦、越靠边缘折射越强，而非简单模糊。
- **实时调参**：10 项参数滑块即时生效，卡片上的规格数值同步更新。
- **一键导出**：参数写死进 CSS / SVG，剔除调参面板与脚本，内嵌预生成贴图，下载 `liquid-glass-template.html`。
- **可拖拽卡片**：基于 Pointer Events，视口内钳制；折射层与背景始终对齐，拖动时玻璃内的背景不会错位。
- **响应式**：`≤560px` 自动切换移动端布局。
- **自动部署**：已配置 GitHub Pages 工作流，推送到 `main` 即发布。

## 快速开始

### 直接打开

下载 [`index.html`](index.html) 后用浏览器打开即可（推荐 Chrome / Edge / Firefox，见[兼容性](#浏览器兼容性)）。

```bash
git clone https://github.com/TsangHaotian/Liquid-Glass-Web-Design-Template.git
cd Liquid-Glass-Web-Design-Template
# 双击 index.html，或起一个本地服务：
python -m http.server 8080
```

### GitHub Pages

仓库已包含 [`.github/workflows/static.yml`](.github/workflows/static.yml)。Fork 或上传后，在 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**，推送 `main` 即自动部署，访问地址形如：

```
https://<你的用户名>.github.io/Liquid-Glass-Web-Design-Template/
```

## 参数说明

| 参数 | 控件 ID | 范围 | 默认值 | 作用 |
| --- | --- | --- | --- | --- |
| 折射强度 | `pDisp` | 0 – 200 | `60` | `feDisplacementMap` 的 `scale`，越大边缘扭曲越强 |
| 边缘宽度 | `pEdge` | 6 – 80 px | `28px` | 折射带宽度（透镜边缘厚度），影响位移贴图 |
| 模糊 | `pBlur` | 0 – 12 px | `1px` | 折射层附加高斯模糊 |
| 饱和度 | `pSat` | 100 – 300 % | `160%` | 折射层色彩饱和度 |
| 亮度 | `pBright` | 80 – 140 % | `104%` | 折射层亮度 |
| 底色透明 | `pTint` | 0 – 12 % | `1%` | 卡片白色底的不透明度 |
| 边缘高光 | `pGloss` | 0 – 100 % | `55%` | 内描边镜面高光强度 |
| 圆角 | `pRadius` | 0 – 60 px | `26px` | 卡片圆角，同时影响贴图圆角矩形 SDF |
| 投影 | `pShadow` | 0 – 80 % | `35%` | 外投影不透明度 |
| 卡片宽度 | `pWidth` | 320 – 900 px | `680px` | 卡片最大宽度（`min(width, 100%)`） |

面板按钮：**重置**（恢复全部默认值）、**导出模板**（下载固化后的 HTML）。

## 导出模板

点击「导出模板」会下载 `liquid-glass-template.html`，相比工作台版本：

1. 当前参数**写死**进 CSS、SVG `scale` 与规格数值；
2. **移除**调参面板（HTML + CSS）及调参 / 导出脚本；
3. 位移贴图以 **data URL 内嵌**，运行时不再生成，加载更轻；
4. **保留**拖拽与背景对齐交互（如不需要，可删除文件末尾的拖拽脚本段）。

适合直接嵌入生产页面，或作为玻璃拟态组件的起点。

## 技术原理

```
背景场 .scene ──克隆──▶ 折射层 .refraction-layer ──SVG 滤镜──▶ 玻璃内的折射背景
                              │
                              ├─ feImage 引用 Canvas 生成的位移贴图
                              └─ feDisplacementMap（R→x 位移，G→y 位移）
```

- **背景场**：多层 `radial-gradient` 叠加旋转 `-8°` 的重复文字场 `.word-field`。
- **折射层**：克隆背景场并按卡片位置反向偏移（`syncBackground`），使玻璃内背景与外部对齐；施加 `filter: url(#liquid_glass_filter) blur() saturate() brightness()`。
- **位移贴图**（`buildMap`）：用圆角矩形 SDF 计算每像素到边缘的距离，中心为 `128` 灰（无位移），边缘带内沿法线方向渐变至 `±127`，按 `t²` 平滑衰减，生成「边缘透镜」。
- **镜面边缘**：卡片 `::after` 的内阴影高光模拟玻璃边缘反光。
- **拖拽**：`pointerdown / move / up` + `setPointerCapture`，`clamp` 限制在视口内。

## 浏览器兼容性

| 浏览器 | 折射效果 | 说明 |
| --- | --- | --- |
| Chrome / Edge | ✅ 完整 | 支持 HTML 元素引用 SVG 滤镜 + `feDisplacementMap` |
| Firefox | ✅ 完整 | 同上 |
| Safari | ⚠️ 可能退化 | `backdrop-filter` 正常，但对 HTML 元素引用 SVG 滤镜（`filter: url(#…)`）支持有限，折射可能不生效，退化为普通模糊玻璃 |

需要支持 Canvas、Pointer Events、ResizeObserver 的现代浏览器。

## 自定义

- **主题色**：`:root` 下的 `--accent`（默认 `#64d2ff`）、`--text` 等 CSS 变量。
- **背景**：`.scene` 的渐变颜色、`.word-field` 的文案与字号。
- **字体**：`body` 的 `font-family`（SF Pro / PingFang SC / Microsoft YaHei 回退链）。
- **卡片内容**：`.card-header`、`.specs`、`.card-note` 区块。

## 文件结构

```
.
├── index.html                    # 设计工作台（实时调参 + 导出）
├── README.md
└── .github/
    └── workflows/
        └── static.yml            # GitHub Pages 自动部署
```

## 许可证

MIT

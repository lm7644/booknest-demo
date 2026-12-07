# 自托管字体清单（OFL 1.1）

更新日期：2026-12-07。全部字体均为 SIL Open Font License 1.1，许可原文见 `licenses/`。
字体文件是**中文子集 woff2**，随 Web 产物一起分发，不引用 Google Fonts / jsDelivr 等外部字体域。

## 1. 字体与分类

| 设置项 | 分类 / 标签 | 上游字体 | 文件 | 大小 | cmap 覆盖 |
|---|---|---|---|---|---|
| 思源宋体 | 宋体 / 精致 | Noto Serif SC（variable wght 200–900） | `booknest-serif.woff2` | 2.64 MiB | 7812 / 7904 |
| 站酷小薇 | 宋体 / 雅致 | ZCOOL XiaoWei | `booknest-xiaowei.woff2` | 2.51 MiB | 7002 / 7904 |
| 思源黑体 | 黑体 / 清晰 | Noto Sans SC（variable wght 100–900） | `booknest-sans.woff2` | 1.96 MiB | 7812 / 7904 |
| 庆科黄油 | 黑体 / 圆体 | ZCOOL QingKe HuangYou | `booknest-qingke.woff2` | 1.65 MiB | 7002 / 7904 |
| 霞鹜文楷 | 楷体 / 手写 | LXGW WenKai Screen | `booknest-wenkai.woff2` | 1.82 MiB | 7864 / 7904 |
| 马善政楷 | 楷体 / 古朴 | Ma Shan Zheng | `booknest-mashan.woff2` | 3.10 MiB | 7002 / 7904 |
| 站酷快乐 | 可爱 / 圆润 | ZCOOL KuaiLe | `booknest-kuaile.woff2` | 0.83 MiB | 7005 / 7904 |

合计 14.54 MiB（7 个 woff2），目录含许可约 15 MB。CSS 家族名使用 `BookNest *` 别名，
字体内部仍保留上游版权与许可元数据；上游来源与版权见各 `licenses/*-OFL.txt` 首行。

## 2. 子集口径

- 字符集：GB2312 全部汉字（6763）+ ASCII + 中英文标点 + 全角符号/CJK 符号，共 **7904** 个码位（字符集文件在构建环境生成，不随 Web 产物发布）。
- 工具：`pyftsubset --flavor=woff2`（brotli 压缩），保留 `cmap`/`GSUB` 所需表；Noto 可变字体保留 `wght` 轴。
- 覆盖差异：Noto Serif / Noto Sans 缺 94 个、霞鹜文楷缺 43 个 GB2312 边界/生僻码位；四款 ZCOOL 字体设计字符集约 7002 字，缺约 900 个。
- **回退**：字体栈末尾保留 `Songti SC, SimSun, serif` 等系统字体；子集未覆盖的生僻字自动落到系统字体，可能出现单字字形不一致。这是控制体积的取舍，不宣称全字库覆盖。

## 3. 加载与缓存策略

1. 应用启动时 `installFontFaces()` 注入 7 个 `@font-face`（`font-display: swap`），但浏览器**只下载实际使用的家族**；默认楷体（霞鹜文楷）首次进入阅读器时按需加载。
2. 书籍 iframe 内由 `contentCss()` 注入同一组 `@font-face`（绝对 URL，适配子路径部署）；切换字体时先即时应用字体栈，再 `document.fonts.load()` 校验，失败则状态标为回退，不阻塞阅读。
3. PWA 预缓存（precache）**排除** `woff2`，首屏不背 15 MB；Service Worker 对 `/fonts/*.woff2` 使用 `CacheFirst`（缓存名 `booknest-fonts`，最多 12 项、1 年），首次选中后离线可用。
4. 子路径部署（GitHub Pages `/booknest-demo/`）时字体 URL 由 `import.meta.env.BASE_URL` 生成，已实测 200。

## 4. 许可与合规

- 7 款字体均为 OFL 1.1，允许商用、嵌入、子集化与再分发；`licenses/` 保留完整 OFL 文本与上游版权行。
- 未使用微信读书商标、UI 素材、背景图或任何未授权字体；背景均为本项目 CSS/SVG 原创。
- 若后续替换字体：保持 OFL/可商用许可，重新生成 GB2312 子集并更新本表与 `licenses/`，同时复核 `font-display` 与 SW 缓存规则。

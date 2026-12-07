# 自托管字体清单（13 款 OFL 1.1 + 1 款 IPA 1.0）

更新日期：2026-12-07。全部字体均为免费商用许可（SIL Open Font License 1.1 或 IPA Font License 1.0），许可原文见 `licenses/`。
字体文件是**中文子集 woff2**，随 Web 产物一起分发，不引用 Google Fonts / jsDelivr 等外部字体域。

## 1. 字体与分类

| 设置项 | 分类 / 标签 | 上游字体 | 文件 | 大小 | cmap 覆盖 | 许可 |
|---|---|---|---|---|---|---|
| 思源宋体 | 宋体 / 精致 | Noto Serif SC（variable wght 200–900） | `booknest-serif.woff2` | 2.64 MiB | 7810 / 7904 | OFL 1.1 |
| 站酷小薇 | 宋体 / 雅致 | ZCOOL XiaoWei | `booknest-xiaowei.woff2` | 2.51 MiB | 7002 / 7904 | OFL 1.1 |
| 朱雀仿宋 | 宋体 / 古朴 | Zhuque Fangsong v0.212（technical preview） | `booknest-zhuque.woff2` | 2.47 MiB | 7349 / 7904 | OFL 1.1 |
| 思源黑体 | 黑体 / 清晰 | Noto Sans SC（variable wght 100–900） | `booknest-sans.woff2` | 1.96 MiB | 7810 / 7904 | OFL 1.1 |
| 庆科黄油 | 黑体 / 圆体 | ZCOOL QingKe HuangYou | `booknest-qingke.woff2` | 1.65 MiB | 7002 / 7904 | OFL 1.1 |
| 霞鹜新晰黑 | 黑体 / 清新 | LXGW Neo XiHei v1.309 | `booknest-fresh.woff2` | 0.84 MiB | 7757 / 7904 | IPA 1.0 |
| 得意黑 | 黑体 / 动感 | Smiley Sans v2.0.1 | `booknest-deyi.woff2` | 0.88 MiB | 7476 / 7904 | OFL 1.1 |
| 霞鹜文楷 | 楷体 / 手写 | LXGW WenKai Screen | `booknest-wenkai.woff2` | 1.82 MiB | 7861 / 7904 | OFL 1.1 |
| 马善政楷 | 楷体 / 古朴 | Ma Shan Zheng | `booknest-mashan.woff2` | 3.10 MiB | 7002 / 7904 | OFL 1.1 |
| 志莽行书 | 楷体 / 行书 | Zhi Mang Xing | `booknest-zhimang.woff2` | 2.18 MiB | 7002 / 7904 | OFL 1.1 |
| 柳建毛草 | 楷体 / 草书 | Liu Jian Mao Cao | `booknest-liujian.woff2` | 2.22 MiB | 7002 / 7904 | OFL 1.1 |
| 站酷快乐 | 可爱 / 圆润 | ZCOOL KuaiLe | `booknest-kuaile.woff2` | 0.83 MiB | 7005 / 7904 | OFL 1.1 |
| 资源圆体 | 可爱 / 圆体 | Resource Han Rounded v0.990 SC Regular | `booknest-rhr.woff2` | 1.95 MiB | 7811 / 7904 | OFL 1.1 |
| 龙藏 | 可爱 / 软笔 | Long Cang | `booknest-longcang.woff2` | 2.80 MiB | 7002 / 7904 | OFL 1.1 |

合计 **27.83 MiB**（14 个 woff2）；本轮新增 7 款共 13.33 MiB。目录含许可约 28 MB。
CSS 家族名使用 `BookNest *` 别名；字体内部保留上游版权与许可元数据。

## 2. 子集口径

- 字符集：GB2312 全部汉字（6763）+ ASCII + 中英文标点 + 全角符号/CJK 符号，共 **7904** 个码位（字符集文件在构建环境生成，不随 Web 产物发布）。
- 工具：`pyftsubset --flavor=woff2`（brotli 压缩），保留 `cmap`/`GSUB` 所需表；Noto 可变字体保留 `wght` 轴，其余 12 款为静态字重。
- 覆盖差异：思源宋体 / 思源黑体缺 94 个、霞鹜文楷缺 43 个、霞鹜新晰黑缺 147 个、资源圆体缺 93 个 GB2312 边界/生僻码位；朱雀仿宋缺 555 个；得意黑缺 428 个；七款手写/设计字体（站酷小薇、庆科黄油、马善政楷、志莽行书、柳建毛草、站酷快乐、龙藏）设计字符集约 7000 字，缺约 900 个。
- **回退**：字体栈末尾保留 `Songti SC, SimSun, serif` 等系统字体；子集未覆盖的生僻字自动落到系统字体，可能出现单字字形不一致。这是控制体积的取舍，不宣称全字库覆盖。

## 3. 加载与缓存策略

1. 应用启动时 `installFontFaces()` 注入 14 个 `@font-face`（`font-display: swap`），但浏览器**只下载实际使用的家族**；默认楷体（霞鹜文楷）首次进入阅读器时按需加载。
2. 书籍 iframe 内由 `contentCss()` 注入同一组 `@font-face`（绝对 URL，适配子路径部署）；切换字体时先即时应用字体栈，再 `document.fonts.load()` 校验，失败则状态标为回退，不阻塞阅读。
3. PWA 预缓存（precache）**排除** `woff2`，首屏不背 28 MB；Service Worker 对 `/fonts/*.woff2` 使用 `CacheFirst`（缓存名 `booknest-fonts`，最多 16 项、1 年），首次选中后离线可用。
4. 子路径部署（GitHub Pages `/booknest-demo/`）时字体 URL 由 `import.meta.env.BASE_URL` 生成，已实测 200。

## 4. 许可与合规

- **13 款 OFL 1.1**：允许商用、嵌入、子集化与再分发；`licenses/` 保留完整 OFL 文本与上游版权行。
- **霞鹜新晰黑（IPA Font License 1.0）**： IPA 1.0 同样允许免费商用、修改与再分发，但派生分发须满足第 3 条第 1 款。为此本项目的子集版已把字体内部家族名改为 `BookNest XinXiHei`、文件名为 `booknest-fresh.woff2`，不包含上游程序名；许可原文见 `licenses/LXGWNeoXiHei-IPA.txt`。
  - 替换回上游原字体的方法：从 <https://github.com/lxgw/LxgwNeoXiHei/releases/tag/v1.309> 下载 `LXGWNeoXiHei.ttf`，按 §2 重新执行 `pyftsubset`（或直接移除 `BookNest Fresh` 的 `@font-face`，让字体栈回退到系统黑体），即视为以原字体替换本派生字体。
- **得意黑**：OFL 1.1 声明保留字体名 `<Smiley>` 与 `<得意黑>`。子集属于修改版，因此内部家族名改为 `BookNest DeYi`、文件名为 `booknest-deyi.woff2`；界面中的「得意黑」仅作上游字体署名。
- **资源圆体**：OFL 1.1 仅保留 `Source` 名称；本项目的 `BookNest RHR` 与内部名 `Resource Han Rounded SC` 均未使用该保留名。
- 未使用微信读书商标、UI 素材、背景图或任何未授权字体；背景均为本项目 CSS/SVG 原创。
- 若后续替换字体：保持 OFL/免费商用许可，重新生成 GB2312 子集并更新本表与 `licenses/`，同时复核 `font-display` 与 SW 缓存规则。

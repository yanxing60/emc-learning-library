# EMC 全球测试标准与核心知识学习库

本学习库系统整理了全球主要国家与地区（国际 IEC/CISPR/ISO、欧盟 CE、中国 CCC/GB、美国 FCC/MIL、加拿大 ISED、日本 VCCI/PSE、韩国 KC、中国台湾 BSMI、澳新 RCM、英国 UKCA、印度 TEC/BIS、俄罗斯/欧亚 EAC、巴西 ANATEL、东南亚、中东及非洲等）的电磁兼容（EMC）测试标准体系，并配套**核心知识课速查手册**与**100% 离线交互式网页学习工具**。

## 快速使用（支持手机与电脑纯离线查看）

1. 在 GitHub 页面点击 **Code → Download ZIP** 下载并解压（或直接 `git clone`）。
2. 双击打开根目录下的 **[`index.html`](index.html)** 即可在任意手机或电脑浏览器中离线使用（零外部网络依赖、支持深浅主题切换与无闪烁加载、含 **113 项全球标准**四维正交检索、**原版标准官方直达 + 本地 PDF 目录挂载阅读器**、**12 节核心知识课**进度打卡、各国标准对照、交互式 CE/低频 RE/高频 1–6G RE 限值曲线、5 项 EMC 工程计算器、**18 题**随堂自测与 **术语缩略语/工程公式速查** Tab）。
3. **原版标准查看**：每条标准均内置官方原文/官方预览直链（自动区分 `免费官方全文` 与 `官方预览/题录` 徽章）；点击「**📂 关联本地PDF**」可挂载电脑上的标准 PDF 文件夹（纯本地运行、不上传服务器），按标准号自动匹配并在站内直接阅读原版 PDF（也支持在本地/内网同目录放置 `./pdfs/<标准ID>.pdf` 探测打开）。

---

## 目录结构

| 文件 | 内容说明 |
| --- | --- |
| [index.html](index.html) | **100% 离线单文件交互式学习库**（手机/电脑自适应，四维正交筛选 + 官方原文直达 + 本地 PDF 书库挂载阅读器 + 6 大交互模块） |
| [docs/01-international-iec-cispr.md](docs/01-international-iec-cispr.md) | 国际标准体系：CISPR 发射/抗扰度、IEC 61000 全系列（含 >16A 谐波、TEM/混响室）、ISO 车载/植入医疗、光伏/WPT/智能电表/EMF/海事/IACS/IC 芯片级、ITU-T K 系列 |
| [docs/02-europe-and-uk.md](docs/02-europe-and-uk.md) | 欧盟与英国标准：EMCD 2014/30/EU、RED 2014/53/EU、EN 55011/55014/55015/55032/55035、ETSI EN 301 489 / 300 328 / 300 386、电梯 EN 12015/12016、欧空局 ECSS、UKCA 与土耳其 TSE |
| [docs/03-china-standards.md](docs/03-china-standards.md) | 中国国家与行业标准：GB/T 9254、GB 17625 全系列、GB/T 17799、GB 4343.1-2024、GB 4824-2025、GB/T 18655-2025、GB/T 19951/21437/33014、GB/T 18487.2-2026、SRRC 型号核准、GB/T 24338、GJB 151B/1389A |
| [docs/04-americas-standards.md](docs/04-americas-standards.md) | 美洲地区标准：美国 FCC Part 15/18 (§15.109(g))、ANSI C63.4/10/26、MIL-STD-461H/464D、DO-160G、SAE J1113/J2954、NEBS、FDA/AIM、加拿大 ISED、巴西 ANATEL、墨西哥 CRT/NOM、阿/智 |
| [docs/05-apac-emea-standards.md](docs/05-apac-emea-standards.md) | 亚太与欧亚中东非洲标准：日本 VCCI/PSE/MIC TELEC、韩国 KC (KS C/KN 301 489)、中国台湾、中国香港、澳新、印度、俄/欧亚、东南亚六国、沙特/海湾、阿联酋、以色列、摩洛哥、埃及、南非 |
| [docs/06-quick-study-lessons.md](docs/06-quick-study-lessons.md) | **各标准核心知识课速查手册**：12 节高频精讲（含 IC/PCB 叠层接地、X/Y 电容、场地校验、不确定度与避坑清单） |
| [docs/07-glossary-and-formulas.md](docs/07-glossary-and-formulas.md) | **EMC 术语缩写词典与常用工程公式速查**（39 条核心缩略语与 14 组高频工程公式） |
| [data/standards.json](data/standards.json) | 全球 **113 项**核心 EMC 标准四维结构化数据库（含 `level`/`categories`/`region_group`/`mandatory_tier`/`docs[]` 官方原文链接，与 `index.html` 严格同步） |

---

## EMC 标准层级速览（学习前必懂）

按照 IEC 导则 107（IEC Guide 107），全球 EMC 标准统一分为四个层级，**优先级从高到低**：

1. **产品标准（Product Standards）** — 针对特定单一产品（如医疗器械 IEC 60601-1-2、电力驱动 IEC 61800-3、光伏 PCE IEC 62920、EV 充电 IEC 61851-21），优先级最高。
2. **产品类标准（Product Family Standards）** — 针对某一类产品（如多媒体 CISPR 32/35、家电 CISPR 14-1/-2、照明 CISPR 15/IEC 61547、工科医 CISPR 11）。
3. **通用标准（Generic Standards）** — 无专用产品/产品类标准时兜底使用，按电磁环境划分：
   - 居住/商业/轻工业环境：IEC 61000-6-1（抗扰度）、IEC 61000-6-3:2026（发射）
   - 工业环境：IEC 61000-6-2（抗扰度）、IEC 61000-6-4（发射）；专业商业安装可选 IEC 61000-6-8，发电站/变电站用 IEC 61000-6-5
4. **基础标准（Basic Standards）** — 规定测试方法、设备、布置与波形，**不规定具体产品的合格限值**（如 CISPR 16 测量仪器与方法、IEC 61000-4 系列抗扰度试验方法）。

---

## 全球主要市场准入与 EMC 认证标志一览

| 国家/地区 | 监管机构 | 认证/合规标志 | 强制/自愿 | 发射 (EMI) | 抗扰度 (EMS) | 典型参考体系 |
| --- | --- | --- | --- | --- | --- | --- |
| 欧盟 (EU) | EC / CENELEC / ETSI | **CE** (EMCD / RED) | 强制 | 强制 | 强制 | EN / ETSI（等同 IEC/CISPR） |
| 英国 (UK) | OPSS / BSI | **UKCA** (并行认可 CE) | 强制 | 强制 | 强制 | BS EN（与 EN 高度同步） |
| 中国 | SAMR / CNCA / MIIT | **CCC (3C)** / SRRC / NAL | 目录内强制 | 强制 | 视产品类/行业 | GB / GB/T / YD/T / YY / GJB |
| 中国香港 | OFCA | **OFCA 标签** | 无线分类管控 | 强制（无线） | 非强制 | HKCA 10xx / 认可 EN & FCC |
| 美国 | FCC / FDA / DoD | **FCC SDoC / FCC ID** | 强制 | 强制 | 民品非强制（医疗/军工强制） | 47 CFR Part 15/18 / ANSI C63 |
| 加拿大 | ISED | **ISED (ICES / RSS)** | 强制 | 强制 | 民品非强制 | ICES-001~005 / RSS |
| 日本 | VCCI / METI / MIC | **VCCI** / **PSE** / **TELEC** | VCCI 自愿；PSE/TELEC 强制 | 强制 | 非强制（JIS 推荐） | VCCI-CISPR 32 / J550xx |
| 韩国 | RRA (MSIT) | **KC** | 强制 | 强制 | 强制 | KS C 98xx / KS C 9610 |
| 中国台湾 | BSMI / NCC | **BSMI** / **NCC** | 强制 | 强制 | 仅特定设备 | CNS 15936 / 13803 / 14115 |
| 澳大利亚/新西兰 | ACMA / RSM | **RCM** | 强制 | 强制 | 仅特定设备 | AS/NZS CISPR xx |
| 印度 | TEC / BIS / WPC | **MTCTE** / **BIS CRS** | 强制 | 强制 | 电信/工业强制 | TEC ER / IS 14700 / CISPR |
| 俄罗斯/欧亚联盟 | EEC | **EAC** (TR CU 020/2011) | 强制 | 强制 | 强制 | GOST CISPR / GOST IEC |
| 巴西 | ANATEL / INMETRO | **ANATEL** | 强制 | 强制 | 电信强制 | Act 1120 / ABNT NBR CISPR |
| 墨西哥 | **CRT**（2025-10 替代 IFT） | **NOM / CRT** | 无线与安规强制 | 配套/无线强制 | 视规范 | NOM-208 / IFT-017 / NMX-I |
| 印度尼西亚 | **DJID**（原 SDPPI）/ Komdigi | **DJID** | 强制 | 强制 | 2025-09 起分批推进 | CISPR 32 / CISPR 35 |
| 越南 | MIC | **CR** (ICT Mark) | 强制 | 强制 | 视 QCVN | QCVN 118 / QCVN 18 |
| 泰国 | NBTC / TISI | **NBTC / TISI** | 电信/目录内强制 | 强制 | 视标准 | NBTC TS 3001-2561 / TIS |
| 沙特/海湾六国 | SASO / GSO | **SABER / G-Mark** | 强制 | 强制 | 强制 | GSO / SASO IEC & CISPR (60Hz) |
| 阿联酋/土耳其/埃及 | TDRA/ECAS · TSE · NTRA | **ECAS / CE / NTRA** | 强制 | 强制 | 视类别 | 对齐 EN 55032/55035/301 489 |
| 南非 | ICASA / NRCS | **ICASA / SABS** | 强制 | 强制 | 强制 | SANS 2332 / 2335 / 211 |

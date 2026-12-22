# EMC 全球测试标准与核心知识学习库

本学习库系统整理了全球主要国家与地区（国际 IEC/CISPR/ISO、欧盟 CE、中国 CCC/GB、美国 FCC/MIL、加拿大 ISED、日本 VCCI/PSE、韩国 KC、中国台湾 BSMI、澳新 RCM、英国 UKCA、印度 TEC/BIS、俄罗斯/欧亚 EAC、巴西 ANATEL、东南亚、中东及非洲等）的电磁兼容（EMC）测试标准体系，并配套**核心知识课速查手册**与**100% 离线交互式网页学习工具**。

## 快速使用（支持手机与电脑纯离线查看）

1. 在 GitHub 页面点击 **Code → Download ZIP** 下载并解压（或直接 `git clone`）。
2. 双击打开根目录下的 **[`index.html`](index.html)** 即可在任意手机或电脑浏览器中离线使用（零外部网络依赖、支持深浅主题切换、含 58 项全球标准检索、10 节知识课进度打卡、各国标准对照、交互式 CE/RE 限值曲线、EMC 计算器与 12 题随堂自测）。

---

## 目录结构

| 文件 | 内容说明 |
| --- | --- |
| [index.html](index.html) | **100% 离线单文件交互式学习库**（手机/电脑自适应，自带深浅主题切换，无需联网） |
| [docs/01-international-iec-cispr.md](docs/01-international-iec-cispr.md) | 国际标准体系：CISPR 发射/抗扰度系列、IEC 61000 全系列、ISO 车载系列、医疗/测量/轨道/航空国际标准 |
| [docs/02-europe-and-uk.md](docs/02-europe-and-uk.md) | 欧盟与英国标准：EMCD 2014/30/EU、RED 2014/53/EU、EN 550xx、ETSI EN 301 489、UN ECE R10、UKCA |
| [docs/03-china-standards.md](docs/03-china-standards.md) | 中国国家与行业标准：GB/T 9254、GB 17625、GB 4343、GB 4824、GB/T 17626、YY 9706.102、GB 34660、GJB 151B |
| [docs/04-americas-standards.md](docs/04-americas-standards.md) | 美洲地区标准：美国 FCC Part 15/18、ANSI C63、MIL-STD-461G、RTCA DO-160G、加拿大 ISED、巴西 ANATEL、墨西哥 NOM |
| [docs/05-apac-emea-standards.md](docs/05-apac-emea-standards.md) | 亚太与欧亚中东非洲标准：日本 VCCI/PSE、韩国 KC、台湾 BSMI、澳新 RCM、印度 TEC/BIS、俄/欧亚 EAC、越南 QCVN、沙特 SASO、南非 ICASA 等 |
| [docs/06-quick-study-lessons.md](docs/06-quick-study-lessons.md) | **各标准核心知识课速查手册**：10 节高频精讲（EMI/EMS 限值、波形参数、检波器、判据 A/B/C/D、车载专项与整改清单） |
| [data/standards.json](data/standards.json) | 全球 65+ 核心 EMC 标准结构化数据库（JSON 格式，可用于检索或二次开发） |

---

## EMC 标准层级速览（学习前必懂）

按照 IEC 导则 107（IEC Guide 107），全球 EMC 标准统一分为四个层级，**优先级从高到低**：

1. **产品标准（Product Standards）** — 针对特定单一产品（如医疗器械 IEC 60601-1-2、电力驱动 IEC 61800-3、EV 充电 IEC 61851-21），优先级最高。
2. **产品类标准（Product Family Standards）** — 针对某一类产品（如多媒体 CISPR 32/35、家电 CISPR 14-1/-2、照明 CISPR 15/IEC 61547、工科医 CISPR 11）。
3. **通用标准（Generic Standards）** — 无专用产品/产品类标准时兜底使用，按电磁环境划分：
   - 居住/商业/轻工业环境：IEC 61000-6-1（抗扰度）、IEC 61000-6-3（发射）
   - 工业环境：IEC 61000-6-2（抗扰度）、IEC 61000-6-4（发射）
4. **基础标准（Basic Standards）** — 规定测试方法、设备、布置与波形，**不规定具体产品的合格限值**（如 CISPR 16 测量仪器与方法、IEC 61000-4 系列抗扰度试验方法）。

---

## 全球主要市场准入与 EMC 认证标志一览

| 国家/地区 | 监管机构 | 认证/合规标志 | 强制/自愿 | 发射 (EMI) | 抗扰度 (EMS) | 典型参考体系 |
| --- | --- | --- | --- | --- | --- | --- |
| 欧盟 (EU) | EC / CENELEC / ETSI | **CE** (EMCD / RED) | 强制 | 强制 | 强制 | EN / ETSI（等同 IEC/CISPR） |
| 英国 (UK) | OPSS / BSI | **UKCA** (并行认可 CE) | 强制 | 强制 | 强制 | BS EN（与 EN 高度同步） |
| 中国 | SAMR / CNCA / MIIT | **CCC (3C)** / SRRC / NAL | 目录内强制 | 强制 | 视产品类/行业 | GB / GB/T / YD/T / YY / GJB |
| 美国 | FCC / FDA / DoD | **FCC SDoC / FCC ID** | 强制 | 强制 | 民品非强制（医疗/军工强制） | 47 CFR Part 15/18 / ANSI C63 |
| 加拿大 | ISED | **ISED (ICES / RSS)** | 强制 | 强制 | 民品非强制 | ICES-001~005 / RSS |
| 日本 | VCCI / METI / MIC | **VCCI** / **PSE** / **TELEC** | VCCI 自愿；PSE/TELEC 强制 | 强制 | 非强制（JIS 推荐） | VCCI-CISPR 32 / J550xx |
| 韩国 | RRA (MSIT) | **KC** | 强制 | 强制 | 强制 | KS C 98xx / KS C 9610 |
| 中国台湾 | BSMI / NCC | **BSMI** / **NCC** | 强制 | 强制 | 仅特定设备 | CNS 15936 / 13803 / 14115 |
| 澳大利亚/新西兰 | ACMA / RSM | **RCM** | 强制 | 强制 | 仅特定设备 | AS/NZS CISPR xx |
| 俄罗斯/欧亚联盟 | EEC | **EAC** (TR CU 020/2011) | 强制 | 强制 | 强制 | GOST CISPR / GOST IEC |
| 印度 | TEC / BIS / WPC | **MTCTE** / **BIS CRS** | 强制 | 强制 | 电信/工业强制 | TEC ER / IS 14700 / CISPR |
| 巴西 | ANATEL / INMETRO | **ANATEL** | 强制 | 强制 | 电信强制 | Act 1120 / ABNT NBR CISPR |
| 越南 | MIC | **CR** (ICT Mark) | 强制 | 强制 | 视 QCVN | QCVN 118 / QCVN 18 |
| 沙特/海湾六国 | SASO / GSO | **SABER / G-Mark** | 强制 | 强制 | 强制 | GSO / SASO IEC & CISPR |
| 南非 | ICASA / NRCS | **ICASA / SABS** | 强制 | 强制 | 强制 | SANS 2332 / 2335 / 211 |

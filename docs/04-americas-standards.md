# 04. 美洲地区 EMC 测试标准体系（美国 FCC/MIL/RTCA、加拿大 ISED、巴西、墨西哥）

北美市场（美国、加拿大）在民用电子产品领域最大的特点是：**法规侧重强制管控 EMI（发射）以保护无线电频谱，除医疗（FDA）、汽车、军工与航空外，一般民用设备无强制 EMS（抗扰度）法规要求**（但商业客户/运营商如 Verizon、AT&T 往往要求 NEBS GR-1089）。

---

## 一、美国（FCC / ANSI / MIL / RTCA / FDA）

### 1. FCC 民用法规（47 CFR 联邦法规第 47 篇）

| 法规/标准 | 适用范围 | 认证模式 | 关键测试内容与要点 |
| --- | --- | --- | --- |
| **47 CFR FCC Part 15 Subpart B** | 无意辐射体（Unintentional Radiators）：数字设备（时钟 ≥ 9 kHz）、电脑、外设、家电、开关电源等 | **SDoC**（供应商符合性声明，须有美国本土责任方；也可自愿走 Certification） | **传导 CE**：0.15–30 MHz（AC 120V/60Hz，Class B 限值与 CISPR 32 一致）；**辐射 RE**：30 MHz – $F_{max}$（3 m/10 m）。**最高测试频率规则**（15.33）：最高时钟 <1.705 MHz 测至 30 MHz；1.705–108 MHz 测至 1 GHz；108–500 MHz 测至 2 GHz；500–1000 MHz 测至 5 GHz；>1 GHz 测至 5 次谐波或 40 GHz 取小值！ |
| **47 CFR FCC Part 15 Subpart C / E / F** | 有意辐射体（Intentional Radiators）：Wi-Fi 2.4/5/6 GHz (15C/15E)、蓝牙、Zigbee、NFC、UWB (15F) 等免许可无线设备 | **Certification (FCC ID)**（必须由 FCC 认可的 TCB 机构发证） | 发射功率、带宽、带边杂散、辐射杂散（含 15.205 受限频段）、DFS 动态频率选择（5 GHz）、SAR 射频暴露 |
| **47 CFR FCC Part 18** | 工业、科学和医疗（ISM）设备：微波炉、电磁炉、无线充电（WPT）、超声波设备、射频照明 | **SDoC** 或 **Certification** | 依据 **MP-5** 测量方法；工作在 ISM 频段内不限辐射功率，频段外限值极其严格（μV/m @ 300 m 折算） |
| **ANSI C63.4-2014** | Part 15B 无意辐射体测量方法 | 引用方法标准 | 规定 3 m / 10 m 场地、LISN 布置、桌面高度 0.8 m、电缆束扎与最高辐射扫描步骤 |
| **ANSI C63.10-2020 / C63.26** | 免许可（Part 15C/E）与许可类蜂窝无线设备测量方法 | 引用方法标准 | 无线发射机功率、带宽、带边与杂散详细测试程序 |
| **FCC KDB (Knowledge Database)** | FCC 官方技术解释与最新指导文件 | 强制遵循 | 如 KDB 680106（无线充电 WPT）、KDB 789033（UNII Wi-Fi）、KDB 996369（模块化认证） |

> **FCC Part 15B vs CISPR 32 关键差异速记**：
> 1. **30–1000 MHz Class B 辐射限值（3 m 距离）**：FCC 为分段折线 `30–88 MHz: 40.0`、`88–216 MHz: 43.5`、`216–960 MHz: 46.0`、`>960 MHz: 54.0 dBμV/m`；CISPR 32 为 `30–230 MHz: 40.0`、`230–1000 MHz: 47.0 dBμV/m`。因此在 **216–230 MHz**（CISPR 40 vs FCC 43.5）CISPR 更严，而在 **230–960 MHz**（FCC 46 vs CISPR 47）FCC 略严 1 dB！
> 2. **1 GHz 以上 Class B 限值**：FCC 在 1 GHz 以上统一为 **74 dBμV/m (PK) / 54 dBμV/m (AV)**（3 m）；CISPR 32 在 1–3 GHz 为 **70 (PK) / 50 (AV)**，更严格 4 dB！
> 3. **重要纠错 — `47 CFR §15.109(g)` 法条原文引用的是 `CISPR 22`（并非 CISPR 32！）**，且仅适用于 **1 GHz 以下**；1 GHz 以上仍必须满足 FCC §15.109(a)/(b) 限值。

### 2. 美国军用、航空、汽车与医疗专项标准
- **MIL-STD-461H (2026-04-17 发布，取代 461G)**（美国国防部军用设备与分系统 EMC 标杆）：
  - 共 19 项测试（CE101/102/106、CS101/103~105/109/114/115/116/117/118、RE101/102/103、RS101/103/105）；存量合同可继续按 F/G 执行。
  - **461H 相对 461G 重点修订**：无新增测试方法/设备；将舰船与潜艇 **CE101 上限扩展至 20 kHz**、细化接收机扫描步长、每次布置强制**过载检查**、CS114 新增舰艇电源线合规选项，并加强测试文档要求（此前 461G 相对 461F 新增了 CS117 间接雷击与 CS118 人员 ESD）。
  - 测试距离固定为 **1 m**，台面铺铜接地平面，使用 **50 μH** 军用 LISN（与民用 50 μH+5 Ω 不同）。
- **MIL-STD-464D (2020-12，2026-02 确认有效)**：武器平台系统级电磁环境效应（E3）接口标准（涵盖 HERP/HERO/HERF、EMP、雷电与 6 dB 系统裕度）。
- **RTCA DO-160G (EUROCAE ED-14G)**（民用航空机载设备环境与 EMC 测试标准）：
  - **Section 15**：磁场影响（对罗盘偏转）。
  - **Section 16**：电源输入特性（28 V DC / 115 V 400 Hz AC 畸变与中断）。
  - **Section 17**：电压尖峰（Voltage Spike）。
  - **Section 18**：音频传导敏感度（AF Conducted Susceptibility）。
  - **Section 19**：感应信号敏感度（Induced Signal Susceptibility）。
  - **Section 20**：射频敏感度（RF Susceptibility — 传导 BCI + 辐射 HIRF 高强度辐射场，最高可达数千 V/m！）。
  - **Section 21**：射频能量发射（Emission of RF Energy — 线缆电流探头法 + 1 m 辐射法，分 Category B/L/M/H/P/Q）。
  - **Section 22**：雷电感应瞬态敏感度（Lightning Induced Transient Susceptibility — 针脚注入与线束注入 5 种波形）。
  - **Section 25**：静电放电（ESD，±15 kV 空气）。
- **SAE J1113 & SAE J551**：北美汽车零部件级（J1113，如 `-4` BCI、`-11` 传导瞬态、`-13` ESD、`-21/-41`）与整车级（J551）EMC 标准，通用/福特企标大量引用。
- **FDA 医疗器械 EMC 指南 (2022)**：强制要求符合 **IEC 60601-1-2 Ed. 4.1** 及 **AIM 7351731 Rev. 3.0**（RFID 读写器 LF/HF/UHF/微波近场抗扰度测试，美国 FDA 510(k)/PMA 常见追补项！）。
- **Telcordia GR-1089-CORE (NEBS)**：北美电信运营商机房核心设备 EMC 与防雷安全强制规范（Level 1/3）。

---

## 二、加拿大（ISED，原 Industry Canada）

加拿大由创新、科学与经济发展部（**ISED**）管辖，标准与 FCC 高度互认，但要求**英法双语合规标签与说明书声明**（如 `CAN ICES-003(B) / NMB-003(B)`）。

| 标准号 | 最新版本 | 适用范围 | 核心说明 |
| --- | --- | --- | --- |
| **ICES-003** | Issue 7 (2020) | 信息技术设备 (ITE) 与数字装置 | 强制采用 ANSI C63.4 或 CAN/CSA-CISPR 32；需双语声明 |
| **ICES-001** | Issue 5 (2020) | 工业、科学和医疗 (ISM) 设备 | 对标 CISPR 11 / FCC Part 18（含感应炊具要求） |
| **ICES-002** | Issue 7 (2020) | 车辆、船舶与内燃机设备 | 对标 CISPR 12 |
| **ICES-005** | Issue 5 (2018) | 照明设备 | 覆盖 9 kHz–30 MHz 传导及辐射，对标 CISPR 15 / FCC |
| **ICES-Gen** | Issue 2 (2023) | 干扰产生设备通用要求 | 规定标签、双语声明、测量方法与通用豁免规则 |
| **RSS-Gen / RSS-247 / RSS-210** | 持续更新 | 无线电设备认证 (ISED ID) | 与 FCC ID 同步测试，须由 FCB 发证 |

---

## 三、拉丁美洲主要国家

### 1. 巴西（ANATEL & INMETRO）
- **电信与无线设备 — ANATEL**：
  - 核心技术法令：**Act (Ato) No. 1120 (2018)**（替代旧决议 442，并持续更新对接 ABNT NBR IEC/CISPR 最新版）。
  - **测试特点**：同时强制要求 **EMI（CISPR 32/22/11）+ EMS（IEC 61000-4-2/-3/-4/-5/-6/-11）+ 电信抗雷击（ITU-T K.20/K.21）**；**大多数类别要求在巴西本土认可实验室实测**，并由 OCD 指定认证机构发证，需当地持证代表。
- **家用电器与部分电子设备 — INMETRO**：主要侧重安全（IEC 60335 等），EMC 视具体产品条例引用 ABNT NBR IEC/CISPR。

### 2. 墨西哥（NOM / CRT，原 IFT）
- **重大机构变更**：**2025 年 10 月 17 日**，墨西哥根据新电信与广播法设立**电信监管委员会 CRT（Comisión Reguladora de Telecomunicaciones）**，正式取代原联邦电信局 **IFT**，接管频谱监管与型式核准业务。
- **电信与无线产品 — CRT / NOM**：依据 **NOM-208-SCFI**（2.4 GHz 扩频无线 / IFT-008）、**IFT-017-2023**（**2025-11-07 起强制执行**，覆盖 5150–5850 MHz 与 5925–6425 MHz Wi-Fi 6E 无线接入设备）、**NOM-221**（蜂窝）等；证书持证人须为墨西哥当地进口商/法人（不可转让）。
- **民用电子 EMC — NMX-I-CISPR 32 / NMX-I-61000**：多为自愿或随安全 NOM（如 NOM-001 / NOM-019）配套评估。

### 3. 阿根廷（ENACOM / IRAM）、智利（SUBTEL）
- **阿根廷 ENACOM**：无线与电信设备强制核准（RAMATEL 标签），大多需本土认可实验室射频复测与当地代表持证；安全由 IRAM S-Mark 管控。
- **智利 SUBTEL**：短距离无线设备依据 **Res. 1985**，普遍直接认可 FCC / ETSI 测试报告办理核准函，审批周期较短。

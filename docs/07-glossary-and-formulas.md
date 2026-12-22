# 07. EMC 核心术语缩写词典与常用工程公式速查

本手册汇总 EMC 测试、法规认证与硬件整改中最常用的 **缩略语词典** 及 **高频工程计算公式**，方便日常查阅、报告解读与设计核算。

---

## 一、常用测试与认证缩略语速查

| 缩写 | 英文全称 | 中文含义与要点 |
| --- | --- | --- |
| **AAN / ISN** | Asymmetric Artificial Network / Impedance Stabilization Network | 不对称人工网络 / 阻抗稳定网络（用于网口/电信端口共模传导骚扰测量） |
| **AE** | Auxiliary Equipment | 辅助设备（配合 EUT 正常工作的配套设备，测试中须隔离放置以免干扰结果） |
| **ALSE** | Absorber-Lined Shielded Enclosure | 铺设吸波材料的屏蔽室（CISPR 25 / ISO 11452-2 / MIL-STD-461 常用） |
| **AMN / LISN** | Artificial Mains Network / Line Impedance Stabilization Network | 人工电源网络 / 线性阻抗稳定网络（民用 50 Ω/50 μH；车载 50 Ω/5 μH；军用 50 μH） |
| **APD** | Amplitude Probability Distribution | 幅度概率分布（统计高频数字噪声对通信影响的新型限值表征法） |
| **AV / RMS-AV** | Average / RMS-Average Detector | 平均值 / 均方根平均值检波器（表征窄带连续波能量） |
| **BCI** | Bulk Current Injection | 大电流注入法（ISO 11452-4 / MIL CS114，用注入钳往线束灌射频电流） |
| **BOR / UVLO** | Brown-Out Reset / Under-Voltage Lock-Out | 欠压复位 / 欠压锁定（防 MCU 在电压暂降时进入假死态） |
| **CDN / CDNE** | Coupling/Decoupling Network (for Emission) | 耦合去耦网络（EFT/CS/Surge 注入用；CDNE 用于 CISPR 15 30–300 MHz 简化辐射法） |
| **CE / RE** | Conducted Emission / Radiated Emission | 传导发射 / 辐射发射 |
| **CS / RS** | Conducted Susceptibility / Radiated Susceptibility | 传导抗扰度（敏感度）/ 辐射抗扰度（敏感度） |
| **CM / DM** | Common Mode / Differential Mode | 共模干扰（同向经大地回流，1–30 MHz 主力）/ 差模干扰（L-N 往返，0.15–1 MHz 主力） |
| **CoC / DoC** | Certificate of Conformity / Declaration of Conformity | 合格证书（机构发证）/ 符合性声明（厂商自我声明） |
| **DOW** | Damped Oscillatory Wave | 阻尼振荡波（IEC 61000-4-18，电网/变电站开关瞬态） |
| **DPI** | Direct Power Injection | 直接功率注入法（IEC 62132-4 芯片级射频抗扰度） |
| **EMP / HIRF** | Electromagnetic Pulse / High-Intensity Radiated Field | 核电磁脉冲（RS105）/ 高强度辐射场（DO-160G Sec 20 航空强雷达场） |
| **ESA** | Electrical/Electronic Sub-Assembly | 车载电子电气组件（UN ECE R10 法规术语） |
| **ESD / EFT** | Electrostatic Discharge / Electrical Fast Transient | 静电放电（-4-2）/ 电快速瞬变脉冲群（-4-4） |
| **ESL / ESR** | Equivalent Series Inductance / Resistance | 等效串联电感 / 电阻（决定去耦电容自谐振频率与滤波效果） |
| **EUT** | Equipment Under Test | 受试设备（被测产品） |
| **FAR / SAC / OATS** | Fully Anechoic Room / Semi-Anechoic Chamber / Open Area Test Site | 全电波暗室 / 半电波暗室（导电地面）/ 开阔试验场 |
| **FCB / TCB / NB / OCD** | Foreign/Telecom Certification Body / Notified Body / Designated Cert. Body | 加拿大 FCB / 美国 TCB / 欧盟公告机构 NB / 巴西 OCD |
| **GTEM / RC** | Gigahertz TEM Cell / Reverberation Chamber | 吉赫兹横电磁波小室 / 混响室（多路径反射统计均匀场） |
| **ILAC-MRA** | International Laboratory Accreditation Cooperation Mutual Recognition Arrangement | 国际实验室认可合作组织多边互认协议（CNAS/A2LA 等） |
| **IPT / WPT** | Inductive / Wireless Power Transfer | 感应输电 / 无线功率传输（无线充电） |
| **ISM** | Industrial, Scientific and Medical | 工业、科学和医疗设备（CISPR 11 / FCC Part 18） |
| **MME / ITE** | Multimedia Equipment / Information Technology Equipment | 多媒体设备（CISPR 32/35）/ 信息技术设备 |
| **NSA / SVSWR** | Normalized Site Attenuation / Site Voltage Standing Wave Ratio | 归一化场地衰减（≤1 GHz）/ 场地电压驻波比（>1 GHz） |
| **PCE / EVSE / OBC** | Power Conversion Equipment / EV Supply Equipment / On-Board Charger | 光储电力转换设备 / 非车载充电桩 / 车载充电机 |
| **PFC / THD** | Power Factor Correction / Total Harmonic Distortion | 功率因数校正 / 总谐波畸变率（解决 61000-3-2 谐波） |
| **PK / QP** | Peak / Quasi-Peak Detector | 峰值检波器 / 准峰值检波器（表征脉冲重复频率主观骚扰度） |
| **PFMF** | Power Frequency Magnetic Field | 工频磁场（50/60 Hz，IEC 61000-4-8） |
| **RBW / VBW** | Resolution Bandwidth / Video Bandwidth | 分辨率带宽 / 视频带宽（CISPR 规定 6 dB 带宽） |
| **REESS** | Rechargeable Energy Storage System | 可充电储能系统（新能源汽车动力电池系统） |
| **SDoC** | Supplier's Declaration of Conformity | 供应商符合性声明（FCC Part 15B / Part 18 主流路径） |
| **SRF / SSCG** | Self-Resonant Frequency / Spread Spectrum Clock Generation | 自谐振频率 / 展频时钟（分散单频时钟谐波峰值能量） |
| **TCF** | Technical Construction File | 技术文档（欧盟 CE 合规必备归档资料） |
| **U_cispr / U_lab** | Measurement Instrumentation Uncertainty | CISPR 基准测量不确定度 / 实验室自身扩展不确定度（CISPR 16-4-2） |
| **UFA** | Uniform Field Area | 均匀场域（IEC 61000-4-3 16 点校准区域） |

---

## 二、EMC 高频工程计算公式速查

### 1. 对数分贝（dB）与物理单位换算
- **电压 / 场强 dB 换算**：
  $$\text{dB}\mu\text{V} = 20\log_{10}\left(\frac{V}{1\text{ }\mu\text{V}}\right), \qquad \text{dB}\mu\text{V/m} = 20\log_{10}\left(\frac{E}{1\text{ }\mu\text{V/m}}\right)$$
- **50 Ω 系统电压与功率换算**（**注意：仅适用于 50 Ω 端口电压，不可直接用于自由空间场强！**）：
  $$\text{dBm} = \text{dB}\mu\text{V} - 107.0 \quad (\text{精确值为 } 106.99)$$
- **场强与磁场换算（远场自由空间波阻抗 $Z_0 = 377\text{ }\Omega$）**：
  $$E\text{ (dB}\mu\text{V/m)} = H\text{ (dB}\mu\text{A/m)} + 51.5\text{ dB} \quad (20\log_{10} 377 \approx 51.53)$$
- **常见倍数速记**：`+3 dB ≈ 1.41× 电压（2× 功率）`、`+6 dB ≈ 2× 电压（4× 功率）`、`+10 dB ≈ 3.16× 电压（10× 功率）`、`+20 dB = 10× 电压（100× 功率）`。

### 2. 辐射测试距离与接收机天线系数换算
- **远场距离外推**（如 10 m ↔ 3 m）：
  $$E(d_2) = E(d_1) + 20\log_{10}\left(\frac{d_1}{d_2}\right) \implies \Delta(10\text{ m}\to 3\text{ m}) \approx +10.46\text{ dB}\ (\text{工程标准取 } +10\text{ dB})$$
- **暗室实测场强合成公式**：
  $$E\text{ (dB}\mu\text{V/m)} = V_{\text{receiver}}\text{ (dB}\mu\text{V)} + \text{AF (dB/m)} + \text{CL (dB)} - \text{Gain}_{\text{preamp}}\text{ (dB)}$$

### 3. 信号完整性与高频辐射估算
- **信号拐点带宽（Knee Frequency）**：
  $$f_{\text{knee}} \approx \frac{0.35}{t_r} \quad (t_r\text{ 为 }10\%\text{–}90\%\text{ 上升时间})$$
  *工程经验：设计关注上限频率建议取 $(3 \sim 5) \times f_{\text{knee}}$。*
- **自由空间波长与安全缝隙**：
  $$\lambda_0 = \frac{c}{f} \approx \frac{300}{f_{\text{MHz}}}\text{ (m)}, \qquad L_{\text{slot,max}} \le \frac{\lambda_0}{20}$$
  *PCB FR-4 介质中（$\varepsilon_{\text{eff}} \approx 3.8\text{–}4.2$），波长缩短为约 $\lambda_0 / \sqrt{\varepsilon_{\text{eff}}} \approx 0.5\lambda_0$！*
- **小电流环辐射场强（远场比例关系）**：
  $$E \propto \frac{f^2 \cdot A \cdot I}{r}$$
  （频率 $f$ 翻倍辐射增 **+12 dB**，环路面积 $A$ 翻倍增 **+6 dB**！）

### 4. 屏蔽效能、趋肤深度与滤波谐振
- **屏蔽效能（SE）**：$\text{SE (dB)} = A + R + B$（吸收损耗 + 反射损耗 + 多次反射修正）。
- **趋肤深度（Skin Depth）**：
  $$\delta = \sqrt{\frac{\rho}{\pi f \mu_0 \mu_r}} \quad (\text{铜在 } 20^\circ\text{C：}\delta \approx \frac{66}{\sqrt{f_{\text{Hz}}}}\text{ mm} = \frac{66}{\sqrt{f_{\text{MHz}}}}\text{ }\mu\text{m})$$
  （铜在 1 MHz 时 $\delta \approx 66\text{ }\mu\text{m}$，100 MHz 时仅约 $6.6\text{ }\mu\text{m}$！）
- **LC 滤波截止 / 电容自谐振频率（SRF）**：
  $$f_0 = \frac{1}{2\pi\sqrt{L C}}$$
- **CISPR 14-1 喀呖声（Click）放宽限值**：
  $$L_q = \begin{cases} L + 44\text{ dB}, & N < 0.2\text{ 次/分} \\ L + 20\log_{10}(30/N)\text{ dB}, & 0.2 \le N < 30\text{ 次/分} \\ L, & N \ge 30\text{ 次/分} \end{cases}$$

### 5. 浪涌 / ESD 峰值电流与电容能量估算
- **浪涌短路峰值电流**：$I_{\text{peak}} = V_{\text{oc}} / R_{\text{eff}}$（如 2 Ω 差模 1 kV = 500 A；12 Ω 共模 2 kV ≈ 167 A）。
- **ESD 储能比较**：$E = \frac{1}{2} C V^2$（同电压下 ISO 10605 的 330 pF 能量是 IEC 61000-4-2 的 150 pF 的 **2.2 倍**！）。

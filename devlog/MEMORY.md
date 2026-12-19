# MicroLED IC617 项目长期记忆

## 一、送审链路（硬规则）
开发/返工 → 打包 ZIP → 用户交独立审核 → 收 REVIEW ZIP → 按结论返工。审核方只认**ZIP 本体**，卡片≠文件。
每次产出送审 ZIP，回复**开头**必须有「需提交审核的文件」区块：**绝对路径 / 字节数 / SHA-256 / 成员数** + "请把 ZIP 本体上传给审核方"；一次只标一个包，旧包单列"已作废"。同时生成 `<LOCAL>/IC/SUBMIT_PACK_*.txt`。收到 REVIEW ZIP（常只给 @路径）直接开工，不反问。

## 二、纪律
零 Spectre / 零 RTL 编译仿真 / 零 OA / 零 guest / 零凭据读取，**除非用户逐项明确授权**。不改旧证据/旧账/旧 ZIP；新轮新建工作树（**绝不回写已送审工作树**）；不合并、不自签 GO；停在独立复审闸。**失败不擅自重试，先报原因再申请。**

## 三、环境
- PDK：`<LOCAL>/Downloads/pdk资料.zip`（SMIC 0.18um），有模型库无仿真器。
- Spectre VM：`<LOCAL>/BaiduNetdiskDownload\<VM_DIR>\...\<VM_IMAGE>`（<VM_GUEST_IP>，密钥 `<SSH_KEY>`）；Bash 工具进不去该网段。
- HDL：ModelSim ALTERA STARTER 10.5b `<LOCAL>/BaiduNetdiskDownload\FPGA\modelsim_ase\win32aloem\`。
- Python：numpy 有；**matplotlib/Pillow/cairosvg 全缺**。主机 shell 的 `Add-Type`/反射加载被安全策略拦截 → 抓屏用 Python `ctypes`。

## 四、踩过的硬坑
1. ModelSim `$display` 行带 `"# "` 前缀，解析前必须剥离。
2. `F1_TARGET_BND` 的 `frame_open=` 是 Checker `frame_open_ref`，不是 RX `frame_open`；`frame_id` 是**边沿前**采样。
3. `fail_at()` 在 target_mode 直接 return → 写口/RAM 字节比对**执行但静默**，不能算"数据通路已验"。
4. `vsim.exe` **无 `-wlf`**（只在 `modelsim.exe`）；WLF 由 `log` 生成（默认 `vsim.wlf`）。主证据用 VCD；本机有 `wlf2vcd`/`vcd2wlf`。
5. `-do "do 子目录/x.do"` 的 `/` 会被转义吃掉 → **do 文件放根目录**，并加 `onerror {quit -f}`、stdin 关闭。
6. `wave zoom range` 实际跨度 ≈ 请求值 **×0.683**（左边界保留）。
7. 补丁须对**已审基线** dry-run+应用 rc=0 且 SHA 一致；变异测试**先重绑 SHA 再重放**。

## 五、当前状态（2026-11-24 01:1x）
- 基线 CF07-R1：`source_digest=9c7b4a79…` / `plan_digest=c1911a6d…` / work `_info=f415f6aa…`。
- 动态结果：T1–T5+T7 = 当前身份正常 PASS（定向"接纳预测+FIFO 闭合"口径）；**T6 = 旧身份诊断 FAIL，不重跑、不可合算**。
- 作业（1）现状：**原题两子题**——(1) Verilog+ModelSim；(2) PDK+Virtuoso+Spectre。本项目只覆盖 (1)；提交项还缺**波形截图**（现已补 T1）与**时序报告**。
- **T1 波形采集完成**：`.../HW1_T1_WAVEFORM_EVIDENCE_20261124.zip`（217,332 B / `816a7072…` / 27 成员）。5 张真实 GUI 截图（PrintWindow 抓活窗口）+ VCD `b8e79096…` + WLF `b685e01e…`。实测 dclk 20 ns、LATCH 40 ns、`rx_reason_q` 0110→0010。
- **负面**：T1 中 `blank` 恒 1、`pwm_start/pwm_tick/scan_stb` 零脉冲（`disp_ok` 未成立）→ 时序表只能测 dclk/LATCH；其余需能放行显示通路的新用例。
- OPEN：`FRAME_LABEL_DYNAMIC_COVERAGE`；写口下游；`CF03-R01`；T5 守卫变异侧。`GO/RTL_ACCEPTANCE = NOT_GRANTED`。
- 下一步：复审 T1 证据 → 按同法采 T5/T7；补齐 SCAN/PWM 需单独立项。
- **T5/T7 波形采集完成（2026-11-24）**：`.../HW1_T5_T7_WAVEFORM_EVIDENCE_20261124.zip`（377,830 B / `5ad7edca…` / 50 成员），说明 `<LOCAL>/IC/SUBMIT_PACK_HW1_T5_T7_WAVEFORM.txt`。vsim T5=1、T7=1 有效（attempt1 是 Tcl 括号 bug 零仿真、已批准重拉）；vlib/vlog=0；GUI 10 次 -view。T5：拒收归因三条件只有 frame_open_ref 真；**预期拒收也锁存 fault_latched（9855ns）+撤销 rx_done**。T7：rearm 7780-7810，m_first/ref_head_count 保留，7825 双侧一致 frame_id/ref_head_count/m_frame 1→2，c_frame[0]=1/c_frame[1]=2；err_flags=000000、fault_latched=0。坑：do 文件数组元素必须 `{…[0]}` 花括号（Tcl 命令替换）；放大 Tk 画布不重排。
- **T5/T7 复审通过 + 文档更正（2026-11-24 11:1x）**：`T5_T7_WAVEFORM_LOG_VCD_AND_GUI_SUPPORTED / TARGETED_PASS / DOCUMENTATION_NOTES_OPEN`。更正包 `.../HW1_T5T7_DOC_NOTES_AND_SPAN_RECAPTURE_20261124.zip`（85,516 B / `72038aa1…` / 9 成员）。**N1**：`c_frame[0]/[1]` 不在 VCD `$var`（ModelSim 跳过数组元素 vcd add）→ 仅 WLF/GUI 可视佐证；**N2**：原 full 总览只到 7133/5691 ns → 重截全程版（`wave zoom range` 实际跨度≈请求×0.683）；N3 确认 fault 锁存/NOT_MEASURABLE/双次启动登记。
- **作业(1)报告初稿已交付（2026-11-24 12:2x）**：`.../hw1_report/HW1_REPORT_DRAFT_20261124.zip`（737,048 B / `fe27d7d4…` / 16 成员），说明 `<LOCAL>/IC/SUBMIT_PACK_HW1_REPORT_DRAFT.txt`。两份 DOCX（设计说明 9 章 / 仿真与时序报告 8 章）+ Markdown 原稿 + 9 张真实截图。html-review 100/100、转换 verify 零丢段。**坑：html-to-doc 转换器不解码 HTML 实体**（`&lt;`/`&amp;` 原样进文本）→ 生成器只转义 `<>` 不转义 `&`，内容用全角/数学符号替代裸 `<`。
- **报告返工 F-01~F-09 关闭（2026-11-24 13:5x）**：`.../hw1_report/HW1_REPORT_REWORK_20261124.zip`（1,964,414 B / `c802585a…` / 19 成员），说明 `<LOCAL>/IC/SUBMIT_PACK_HW1_REPORT_REWORK.txt`。容器改 Word 标准 OPC（pywin32 COM 驱动本地 Word 刷新 TOC/另存/导 PDF；外壳 COM 被策略拦但 Python 通道可行）；目录页码=版面页码（正文重起 1，页脚核对一致）；封面错置句根因修复；F-04~F-09 全部更正；img 9/9 SHA 不变。
- **报告返工被接受（DOCX_REWORK_ACCEPTED）+ 教师版修订完成 + RTL Viewer Stage-1 方案待授权（2026-11-24 15:5x）**：教师版修订包 `.../hw1_teacher/HW1_TEACHER_DOCS_REVISED_STAGE1_PLAN_20261124.zip`（384,852 B / `173c73d7…` / 15 成员），说明 `<LOCAL>/IC/SUBMIT_PACK_HW1_TEACHER_REVISED_STAGE1.txt`。DOC-T-01/02/03 已落实（图 4a 引用已审 shot_A_rej.png，全文档 10 图）。**Quartus Stage 1 = 仅一次 A&E + RTL Viewer GUI 截图，Tcl 用 project_new，FAMILY Cyclone IV E / DEVICE EP4CE10F17C8 提案；未执行，待用户授权**。
- **RTL Viewer Stage 1 完成（2026-11-24 18:0x）**：`<LOCAL>/quartus_tcon_viewer_20261124/QUARTUS_RTL_VIEWER_STAGE1_EVIDENCE_20261124.zip`（4,944,241 B / `0e459c9f…` / 146 成员），说明 `<LOCAL>/IC/SUBMIT_PACK_QUARTUS_RTLVIEWER_STAGE1.txt`。**A&E 唯一一次 Successful**（0E/6W），RTL Viewer 真实 GUI 打开（Tools→Netlist Viewers→RTL Viewer），五实例导航树+展平网图截图多张。**MODULE_DRILLDOWN_PARTIAL**（分模块隔离视图未取得）；Technology Map=Stage 2 未授权。Quartus 18.0 Standard 在 `<LOCAL>/BaiduNetdiskDownload/FPGA/quartus`。UI 自动化：pywin32/ctypes Python 通道可行（外壳 COM 被策略拦）；Quartus `-t` 是批处理。交互 GUI 会话仍在跑（后台 fVZU0e）。
- **Stage 1 收口 V2（2026-11-24 19:1x，CONDITIONAL_ACCEPT 六项整改完成）**：`QUARTUS_RTL_VIEWER_STAGE1_EVIDENCE_V2_20261124.zip`（4,951,663 B / `b46275b0…` / 149 成员），说明 `<LOCAL>/IC/SUBMIT_PACK_QUARTUS_RTLVIEWER_STAGE1_V2.txt`；V1（0e459c9f…）作废保留。整改：警告 0E/**10W**（qmsg 逐条：1 并行+2 未读+7 截断）；rc127=原因未确认；源码四方比对 6/6；72 截图五类归档（q_mod_tb 改判过程类）；GUI 会话用户终止，**后续下钻用人工辅助，不再自动化**；MODULE_DRILLDOWN_PARTIAL 维持。
- **Stage 2 A&S 异常终止（2026-11-24 19:4x）**：`<LOCAL>/quartus_tcon_techmap_20261124/QUARTUS_TECHMAP_STAGE2_EVIDENCE_20261124.zip`（382,865 B / `5388efaa…` / 51 成员），说明 `<LOCAL>/IC/SUBMIT_PACK_QUARTUS_TECHMAP_STAGE2.txt`。判定 **ANALYSIS_SYNTHESIS_ABORTED**：官方 Failed、0E/10W、无 Error 消息/WER 记录；rc127+stdout 4135B 截断（与 Stage1 同现象）；峰值 VM 4734MB（主机 OOM 已排除）；**原因未确认，按纪律未重试**。tcon_col_bank 4 阵列因异步读未推断为 RAM ✅；Post-Mapping DB 未生成、GUI 未打开。归档修正随包（第四方全量 .v 摘要、四方比对、Stage1 截图漏登 2 张核对；V2 冻结包未动）。
- **Stage 2-R1 A&S 成功（2026-11-24 20:5x）**：`<LOCAL>/quartus_tcon_techmap_r1_20261124/QUARTUS_TECHMAP_STAGE2_R1_EVIDENCE_20261124.zip`（2,658,650 B / `28249632…` / 88 成员），说明 `<LOCAL>/IC/SUBMIT_PACK_QUARTUS_TECHMAP_STAGE2_R1.txt`。EP4CE115F29C7（首选）+NUM_PARALLEL_PROCESSORS=1；**A&S 官方 Successful**（36s），退出码 0xC0000409 崩溃在定稿阶段（WER: tsbx.dll；结果已固化完好）；stdout 16,530B 无截断（4135B 现象=捕获通道相关）。资源 23,368 LE（20.4%）/reg 12,830/存储位 0；tcon_col_bank 四阵列异步读→逻辑实现（u_bank 占 95.8% 寄存器）。**Post-Mapping DB 已生成**（map.hdb+map.cdb），GUI 未打开未宣称，人工打开方法随包。执行方式：PS 原生调用+PS 层重定向（Start-Process 因 env 重复键不可用、cmd 被策略拦）。
- **根因确认 Error 276003（2026-11-24 22:0x）**：用户提交的 21:59 运行（非本会话执行）显示 **EP4CE10 上 A&S 因寄存器超器件容量明确失败**（1E/10W、4722MB、qmsg 完整）。三方证据链（EP4CE10 失败 + EP4CE115 成功 + Stage2 同象）→ **Stage2 根因 CONFIRMED：col_bank 异步读阵列以寄存器实现（12,288 reg，95.8%）超出 EP4CE10 预算**。现场 tcon_viewer 工程 summary/qmsg 被覆盖（冻结 V2 ZIP 完好、RTL 未动、qsf 内容等价仅重写、R1 完好）。归档 `<LOCAL>/IC/evidence_rootcause_276003_20261124/`。报告条目：需 EP4CE55/115 级器件；col_bank 改同步读可推断 M9K。
- **作业一最终归档（2026-11-25 17:3x，Quartus 阶段结束）**：用户人工完成完整编译（EP4CE115F29C7，Successful / 0E+22W / 23,368→17,483 LE / reg 12,830 / 0 存储位 / **最差 setup −14.323 ns Slow85C**、hold +0.180 / MPW −3.000 / 无 SDC=derive_clocks 1ns）。只读交叉核验全吻合。归档 `<LOCAL>/IC/hw1_final_archive_20261125/`（七类，00_MANIFEST.md 含核验表+缺失清单：无 SDC/无独立架构图/教师版 DOCX 未排版/T6·T8·DATA·SCAN 不在范围）→ `<LOCAL>/IC/HW1_FINAL_REPORT_MATERIALS_20261125.zip`（2,782,848 B / `77a10fec…` / 55 成员，54/54 匹配），说明 `<LOCAL>/IC/SUBMIT_PACK_HW1_FINAL_MATERIALS.txt`。后续由 GPT 据此包撰写教师版报告；教师版 DOCX 排版待定稿；T8/DATA/SCAN 暂停；**不重跑 T6**；MERGE/RTL_ACCEPTANCE/GO NOT_GRANTED。
- **最终归档 V2（2026-11-25 17:5x）**：补老师要求的原始台架源码——tb/checker/behavior models 六份（SHA 6/6 与登记摘要一致，纯复制零修改）→ `<LOCAL>/IC/HW1_FINAL_REPORT_MATERIALS_V2_20261125.zip`（2,832,400 B / `a02a9d8c…` / 62 成员，含 08_验证台架源码）；V1（77a10fec…）作废保留。说明 `SUBMIT_PACK_HW1_FINAL_MATERIALS_V2.txt`。
- 后续由 GPT 据此 V2 包撰写教师版报告；教师版 DOCX 排版待定稿；T8/DATA/SCAN 暂停；**不重跑 T6**；MERGE/RTL_ACCEPTANCE/GO NOT_GRANTED。

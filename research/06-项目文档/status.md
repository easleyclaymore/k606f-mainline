# 状态表

> 状态词只有：待调研 / 有源码线索 / 离线通过 / 真机启动 / 真机通过 / 真机失败（发布前另用 冷启动通过 / 可发布）
> 「离线通过」= 本地构建/静态验证通过，**没有**真机结果。
> 「真机通过」只由硬件指标或人眼判断，connector connected / fb0 / 背光寄存器正常**都不算点亮**。
> 最后更新：2026-12-06 17:57（B138：桥彩条在 0x5A=0x0D 下可见；DSI 正常输入仍黑，确认 DSI 侧问题）

## 当前

> 每次上机一个编号（**B1、B2…**），见 [`docs/bringup-rounds.md`](bringup-rounds.md)。
> 用编号说话，避免"上一轮"产生歧义。

- **里程碑（2026-11-01 21:10，B100–B103）**：**SSPP solidfill 证明 DPU 侧内容可变，但屏幕仍黑。**
  - B100/B101（好轮）：写 `SRC0_ADDR=0` + `CONST_COLOR=0x00ff0000`，INTF_1 MISR 签名
    `0xa20f5ced → 0x5db6bccf → 0xc04a0bce`，证明 **SSPP→LM→INTF 通路能传内容**；
    屏幕仍全黑 ⇒ 缺口在 INTF 之后或 DDR 取数。
  - B102（好轮）：`byte_intf_clk_div_2=false`（34.57→69.14 MHz），`FIFO_STATUS`
    `0x55551019 → 0x55551011`（`VIDEO_MDP_FIFO_OVERFLOW` bit0 清零），仍是黑屏 ⇒
    MDP FIFO 溢出不是根因，但为净收益。
  - B103（好轮）：回退 B93 单链，恢复 bonded 双链 2160 + 保留 B102 修复，走真实画面；
    `dsi_err=9` 稳定、双链 `FIFO=0x55551011`、桥 f0-f7 全 0，用户确认**仍只有背光**。
- **B103 附：桥 0x2C 全量对比（2026-11-01 21:18）**：Android 亮屏全量 256 字节 vs B103
  内核态 `after-drm-setcrtc`，仅 11 处不同：f0/f1/f2/f3/f4 为 sticky 错误；
  0x64/0x76 已知 AUX 残留；0x40/0x93/0x94 在不同 Android 抓取间本身会变（训练态）；
  唯一稳定的配置差异是 `0x5A`：我们 `0x0D` vs Android `0x0C`。⇒ **桥配置与 Android
  工作态实质一致，桥不再是嫌疑**；剩余缺口在「DSI 送给桥的像素内容/格式」。
  完整 diff 表见 `docs/bridge-diff-20261101.md`。
- **B103 附 2：DSI 控制器寄存器对比（2026-11-01 21:20）**：B103 日志里的 ABL 配置 vs msm 配置，
  DSI0/DSI1 各 96 项；`VID_CFG0=0x9130`（RGB888）、`VID_CFG1=0x31211101`、`ACTIVE_H=0x0454001c`、
  `TOTAL=0x05560463`、`ACTIVE_HSYNC=0x00100000` **全部一致**，差异只在命令模式/DMA/状态/中断。
  完整表见 `docs/dsi-reg-diff-20261101.md`。
- **B104（2026-12-06 10:23，镜像 `3ded25a3`）**：`blmode=3` 运行中把 INTF_1/INTF_2 的
  `INTF_CONFIG2` 从 `0x10` 写 `0x100`（ABL 值）。写入成功且保持（两个地址均读回 `0x100`）；
  `INTF1 MISR` 写前/写后均为 `0x0bcf80e3`（未变）；`dsi_err=10` 稳定、双链 `FIFO=0x55551011`、
  桥 f0-f7 全 0；`drmpaint bars 2160×1350` 软件侧成功。**用户未观察屏幕，人眼结果不可判**；
  机器侧只能说：bit8 可写入，但未改变 INTF MISR。日志 `private/logs/20261206-1030-B104/`。
- **B105（2026-12-06 10:40，镜像 `a69aa5b7`）**：双 INTF MISR 对照。INTF_1 两次签名均
  `0x547810c5`；**INTF_2 两次签名均 `0x00000000`**（SSPP solidfill 前后也全 0）；
  `dsi_err=10` 稳定、双链 `FIFO=0x55551011`、桥 f0-f7 全 0。⇒ INTF_1 有数据但为静止帧；
  **INTF_2 没有任何 MISR 输出**（需确认是 MISR 未运行，还是 DSI1/INTF2 路无数据），
  这是双链黑屏的新线索。日志 `private/logs/20261206-1040-B105/`。
- **B106（2026-12-06 10:54，镜像 `e8a6d605`）**：INTF_1/INTF_2 均 `TIMING_ENGINE_EN=1`，
  `FRAME_COUNT` 分别 `0x2b7b`/`0x2bf4`（都在递增）；两路 `MISR_CTRL` 均 `0x81000101`；
  INTF_1 SIG `0xa62be64c`，**INTF_2 SIG `0x00000000`**。⇒ INTF_2 引擎在跑、MISR 控制可写，
  但签名恒 0（该路像素为全黑或 MISR 无输入），**进一步锁定 DSI1/INTF2 像素路**。
  日志 `private/logs/20261206-1054-B106/`。
- **B107（2026-12-06 11:07，镜像 `04eab3c9`）**：INTF_2 上游配置：`LM_1 OP_MODE=0x80000002`、
  `LM_OUT_SIZE=0x05460438`（1080×1350），`LM_1 0x20/0x24=0x100/0x00ff0000`；
  `CTL_LAYER(0/1)` 均 `0x01080000`；INTF_1/INTF_2 `INTF_CONFIG` 与 `PANEL_FORMAT=0x2100` 完全一致；
  `CTL_INTF_ACTIVE=0x6`。⇒ **INTF_2 上游图层配置正常**。日志 `private/logs/20261206-1107-B107/`。
- **B108（2026-12-06 11:18，镜像 `f4533437`）**：⚠ **地址错误，作废**：实际读的 `0xae6ca5c` 是 **INTF_3** 的 MUX，
  不是 INTF_2；INTF_2 的 MUX 应为 `0xae6c25c`。本轮“INTF_2=0x000f000f”的结论不成立。
- **B109（2026-12-06 11:29，镜像 `b636558c`）**：⚠ 同样使用错误地址 `0xae6ca5c`，结果作废。
- **B110（2026-12-06 11:50，镜像 `6f7ec4d8`，内核 `7.2.0-g3a77beb581f5-dirty`）**：在 `dpu_encoder.c`
  与 `dpu_hw_intf.c` 加临时 `pr_info` 后实测：`pp assign i=0/2 num_pp=2 num_pp_per_intf=1 pp_idx=1 intf_idx=2`、
  `i=1/2 pp_idx=2 intf_idx=3`；`bind_pp intf=3 pp=2 mux_before=0x000f000f mux_after=0x000f0001`、
  `bind_pp intf=2 pp=1 mux_after=0x000f0000`。⇒ **INTF_1 绑 PP0、INTF_2 绑 PP1，初始化绑定正确**；
  B108/B109 的“INTF_2 未绑定”是读错地址造成的假结论。日志 `private/logs/20261206-1151-B110/`。
- **B111（2026-12-06 12:04，镜像 `d35f15a5`）**：正确地址复读：`INTF_1 MUX=0x00000000`、
  **`INTF_2 MUX=0x000f0001`（低 4 位=1，PP1，绑定正确）**；`PP0(0xae71000)`、`PP1(0xae71800)`
  前 0x40 全 0；`LM_1` 配置正常；`INTF_2` config/PANEL_FORMAT 正常；INTF_2 MISR 的
  `input_sel` 0/1/2/3 全部 SIG=0，`dsi_err=10`。⇒ 绑定正确，但 INTF_2 MISR 无任何输入可选。
  日志 `private/logs/20261206-1204-B111/`。
- **B112（2026-12-06 12:14，镜像 `d7c94b50`）**：把 `INTF_2 MUX` 从 `0x000f0001` 写 `0x00000001`
  （清高字段、保留 PP1），读回一致；`FRAME_COUNT=0x375a` 递增，**MISR SIG 仍 `0x00000000`**，
  `dsi_err=9`。⇒ 高字段不是原因。日志 `private/logs/20261206-1215-B112/`。
- **B113（2026-12-06 12:28，镜像 `f926521c`）**：读 PP0/PP1 全量 0xD4：PP1 全 0，PP0/PP1 仅
  `0xac/0xc8=0x0002c688`；`PP1 TEAR_CHECK_EN=0`、`AUTOREFRESH_CONFIG=0`；`INTF_2 TIMING_ENGINE_EN=1`、
  `FRAME_COUNT=0x37da`；`dsi_err=10`。⇒ video mode 下 PP1 没有配置，可能被旁路；PP 不是有效判据。
  日志 `private/logs/20261206-1228-B113/`。
- **B114（2026-12-06 12:39，镜像 `6fd96a38`）**：DSI0/DSI1 控制器 TPG 直接写入
  `TEST_PATTERN_GEN_CTRL=0x31`、`TPG_MAIN_CONTROL=0x100`、`TPG_VIDEO_CONFIG=0x5`；两路读回均为
  `0x31/0x100/0x5`，`dsi_err=5`，桥 f0-f7 干净。机器侧 TPG 已启用并保持；**用户不在设备旁，
  人眼结果未采集**。日志 `private/logs/20261206-1239-B114/`。
- **B115（2026-12-06 12:52，同一镜像 `6fd96a38`）**：用户现场观察：DSI0/DSI1 TPG 写入后
  **屏幕一直只有背光、全黑，无棋盘格**；`dsi_err=10`。⇒ **DSI 控制器 TPG 也没有产生可见输出，
  问题不在 DPU 像素路径，转查 DSI PHY/lane 与桥接收侧**。日志 `private/logs/20261206-1252-B115/`。
- **B116（2026-12-06 13:09，镜像 `46d64ddc`）**：正确地址读取 DSI0/1：`CTRL=0x1f3`（ENABLE+VID_MODE_EN）、
  `STATUS0=0x8`（VIDEO_MODE_ENGINE_BUSY）、`LANE_STATUS=0x1f1f`、`LANE_CTRL=0`；
  按位域解释：低 5 位 `0x1f` = 4 data lane + clock lane **STOPSTATE 全为 1**，即 **lane 全部处于 STOP 状态**；
  高 8-12 位 `0x1f00` 只是 `ULPS_ACTIVE_NOT`。⇒ **DSI 控制器视频引擎在跑，但 lanes 没有发送**；
  这不是“全活跃”，此前的判断已更正。`FIFO_STATUS` DSI0 `0x55551019` / DSI1 `0x55551011`，`dsi_err=5`。
  日志 `private/logs/20261206-1309-B116/`。
- **HDMI 拓扑核对（2026-12-06）**：本机有 Micro-HDMI 输入（TV-in）与 USB-C/HDMI 外接输出；当前板级 dts 明确 `&mdss_dp { status = "disabled"; }`，`psa8331` 只实现 MIPI→eDP，不包含厂商 `switch_to_tv_mode()`。**用户确认现在两路 HDMI 都未接**，因此当前黑屏不是 TV-in 占用或外接屏干扰；HDMI 输入/输出留到 v0.2 单独做。
- **B117（2026-12-06 13:23，镜像 `bae1dfa0`）**：DSI TPG 期间读桥：`0x12=0x36`（检测到 DSI 时钟）、
  `0xF0–F7` 清后全 0、DPCD `0x200=0x81`；PS8331 mux `0x33` 的 `0x00/03/10/11=00/38/0a/02`
  与厂商初始化一致；DSI0/1 PHY 前 96 个寄存器（0x000–0x17C）**完全相同**；`dsi_err=10`。
  ⇒ **桥 DSI RX 与 PHY 寄存器没有差异**，转查面板/IO mux GPIO（含 HDMI in/TV-in 选择）与桥输出。
  日志 `private/logs/20261206-1324-B117/`。
- **B118（2026-12-06 13:45，镜像 `d83e9c0d`）**：debugfs GPIO 过滤未命中（只读到总行数 222），
  GPIO 状态未取得；b118 仅作工具问题记录。日志 `private/logs/20261206-1343-B118/`。
- **B119（2026-12-06 13:59，镜像 `2baa85c0`）**：PS8331 mux `0x11` 从 `0x02` 写 `0x04`（Android 亮屏值），
  读回 `0x04`，`dsi_err=10`；用户确认**仍只有背光/全黑**。日志 `private/logs/20261206-1400-B119/`。
- **B120（2026-12-06 14:10，镜像 `a1e03868`）**：把 PS8331 mux 其余差异 `0x12/0x13/0x19/0x1e` 写 0，
  读回 `0x10-0x2f` 与 Android 亮屏基本一致；`dsi_err=10`，无可见输出（无人眼观察）。
  ⇒ **mux 0x11/0x12/0x13 等不是根因**；日志 `private/logs/20261206-1411-B120/`。
- **B121（2026-12-06 14:22，镜像 `a6f70989`）**：`0x5A` 从 `0x0D` 写 `0x0C`，读回 `0x0C`；`0x0A=0x82`、`0x96=0x01` 仍保持；DPCD `0x200=0x81`，`dsi_err=10`；无可见输出（无人眼观察）。日志 `private/logs/20261206-1423-B121/`。
- **B122（2026-12-06 14:35，镜像 `031daf56`）**：把 DSI_CTRL 从 `0x1f3` 写 `0x1f7`（补 bit2 CMD_MODE_EN，对照 ABL），
  `LANE_STATUS` 前后均 `0x1f1f`（全是 STOPSTATE），`LANE_CTRL=0`；`dsi_err=10` ⇒ bit2 不是 lane 停住的原因。
  日志 `private/logs/20261206-1436-B122/`。
- **B123（2026-12-06 14:50，镜像 `921bd392`）**：DSI0/1 `LANE_CTRL` 依次写 `0x10000000`、`0x01000000`；
  `LANE_STATUS` 始终 `0x1f1f`（全 STOPSTATE），最终 `LANE_CTRL=0x01000000`，`dsi_err=10`
  ⇒ **HS 请求位也无法唤醒 lane**，需查 DSI PHY 电源/复位/PLL。日志 `private/logs/20261206-1451-B123/`。
- **B124（2026-12-06 15:05，镜像 `d55dab9d`）**：DSI PHY `CLK_CFG0/1`：
  DSI0 原 `0x61/0x30`、DSI1 原 `0xf1/0x34`，按 ABL 全写 `0x31/0x31`，读回一致；
  `dsi_err` 从 10 降到 **9**，dmesg 的 dsi_err_worker 开始间歇打印 `LANE_STATUS=0x1f00`（lane 离开 STOP）
  与 `0x1f1f` 交替；画面仍未由人眼确认（用户不在设备旁）。⇒ **CLK_CFG 很可能是关键变量**，
  日志 `private/logs/20261206-1505-B124/`。
- **B125（2026-12-06 15:19，镜像 `09220446`）**：保持 DSI0/1 `CLK_CFG0/1=0x31/0x31`，1 秒一次采样 10 次，
  `LANE_STATUS` **始终 `0x1f1f`（全 STOP）**，`dsi_err=10` ⇒ B124 的 10→9 与间歇 `0x1f00` 只是短暂瞬态，
  不能作为稳定修复。日志 `private/logs/20261206-1520-B125/`。
- **B126（2026-12-06 15:35，离线复核）**：用 B48（ABL）与 B117（当前内核）的 DSI0/1 PHY 96 个寄存器做全量 diff：
  **差异只在 `CLK_CFG0/1`（0x10/0x14）**，`CMN_CTRL`、`PLL_CNTRL`、`PHY_RESET` 等电源/复位/PLL 寄存器全部一致；
  B124 已证明 `CLK_CFG` 写入只能造成瞬态，B125 保持后仍全 STOP。⇒ **PHY 电源/复位/PLL 不是当前根因**，
  下一步转 DSI 控制器 lane start 时序 / DSI PHY PLL 输出时钟。
- **B127（2026-12-06 15:35，镜像 `1fd62a61`）**：DSI0 PLL 输出正常：`dsi0vco=1106279882`、
  `dsi0_phy_pll_out_dsiclk=92189991`、`byteclk=69142492`；`DSI_CLK_CTRL=0x23f`，
  `DSI_CLK_STATUS=0x0080e7c3`，PLL_CTRL `0x1c`、PLL_LOCK `0x40`；`DSI_CTRL=0x1f7`、`LANE_CTRL=0x01000000`，
  `LANE_STATUS` 仍 `0x1f1f`（全 STOP），`dsi_err=6` ⇒ PLL/时钟正常，lane 仍不发。日志 `private/logs/20261206-1536-B127/`。
- **B128（2026-12-06 15:51，镜像 `a51a7a16`）**：在 `dsi_pll_7nm_vco_prepare` 的 PLL 启动前写入
  `CMN_CLK_CFG0/1=0x31/0x31`（不再依赖 runtime 写入）；`dsi_err` 稳定降到 **4**，启动日志出现
  `DSI1 LANE_STATUS=0x1f0f`（data lanes active、clock stop）、`DSI0=0x1f00`；B125 采样后期仍 `0x1f1f`，
  无视觉确认。⇒ **提前写 CLK_CFG 有稳定机器改善**，但 clock lane 仍未完全进入 HS。日志 `private/logs/20261206-1551-B128/`。
- **B129（2026-12-06 16:10，镜像 `8d305b04`）**：在 B128 基础上把 `DSI_LANE_CTRL` 写 `0x11000000`
  （`CLKLN_HS_FORCE_REQUEST | HS_REQ_SEL_PHY`）；`LANE_STATUS` 前后均 `0x1f1f`（全 STOP），
  `LANE_CTRL` 读回 `0x11000000`，`dsi_err=4`；**用户确认屏幕仍只有背光、全黑**。
  ⇒ clock lane HS 请求不解决问题；日志 `private/logs/20261206-1611-B129/`。
- **B130（2026-12-06 16:22，镜像 `8123dd6b`）**：清除 B122/B123 诊断态：`DSI_CTRL=0x1f3`、`LANE_CTRL=0`，
  保留 B128 pre-PLL `CLK_CFG=0x31/0x31`；`LANE_STATUS` 仍 `0x1f1f`（全 STOP），连续 5 次采样一致，
  `dsi_err=4`；**用户确认屏幕仍只有背光、全黑**。⇒ 诊断态残留不是原因。日志 `private/logs/20261206-1623-B130/`。
- **B131（2026-12-06 16:35，镜像 `78d60525`）**：DSI0/1 `VID_CFG0=0x9130`、`ACTIVE_H=0x0454001c`、
  `ACTIVE_V=0x054f0009`、`TOTAL=0x05560463`，INTF frame count 均为 `0x2c51`；DRM `card1-DSI-1`
  status=connected、enabled=enabled；`dsi_err=4`，`LANE_STATUS` 仍 `0x1f1f`；**用户确认仍只有背光、全黑**。
  ⇒ DPU/CRTC/DSI timing 都在跑，问题收窄到 **DSI PHY 串行化/lane 内部 shutdown**。
  日志 `private/logs/20261206-1635-B131/`。
- **B132（2026-12-06 16:50，离线复核）**：B48（ABL）与 B117（当前）的 DSI0/1 PHY 96 寄存器 diff 中：
  `CMN_CTRL_0=0x7f`（`DLN0-3/CLK/PLL/DIGTOP` 的 shutdownb 位全 1），`LN_TEST_DATAPATH`/`LN_PIN_SWAP`
  也一致；⇒ **lane 没有被 PHY 内部 shutdown，pin swap/test 也同 ABL**。
  下一步转 **DSI 控制器发送端/桥接收端数据通路**，不再从 PHY 电源/引脚方向找。
- **B133（2026-12-06 16:49，镜像 `81bbac09`）**：DSI0/1 `ACK_ERR_STATUS=0`，`DLN0_PHY_ERR=0x00088888`
  （ABL 同地址为 **0**），`VID_CFG0=0x9130`、`VID_CFG1=0`、`CTRL=0x1f3`；INTF frame count `0x2c58→0x2d84`
  （DSI1 `0x2d84→0x2eb1`）持续递增；`dsi_err=4`，用户确认仍只有背光/全黑。
  ⇒ **B128 的 CLK_CFG 补丁引入 PHY lane 错误**（ABL `DLN0_PHY_ERR=0`），已在源码回退；
  日志 `private/logs/20261206-1650-B133/`。
- **B134（2026-12-06 17:02，镜像 `3f747f52`）**：回退 B128 补丁后的基线内核复测：DSI0/1 `DLN0_PHY_ERR` **仍为 `0x00088888`**，
  `ACK_ERR_STATUS=0`，`VID_CFG0=0x9130`，`CTRL=0x1f3`；INTF frame count 持续递增；`dsi_err=10`；
  **用户确认仍只有背光、全黑**。⇒ **B128 补丁不是 PHY 错误来源**，该错误是基线就存在；
  日志 `private/logs/20261206-1703-B134/`。
- **B135（2026-12-06 17:14，镜像 `a66edc34`）**：DSI0/1 `DLN0_PHY_ERR` 清前/清后均 `0x00088888`，写 `0xffffffff` 不改变；
  B103 的 ABL 日志同地址也是 `0x88888` ⇒ **这是默认/只读状态，不是差异错误**；`dsi_err=10`，
  无视觉报告。日志 `private/logs/20261206-1715-B135/`。
- **B136（2026-12-06 17:25，镜像 `fbe33678`）**：写 `0x3C=0x10` 时读回 `0x5A=0x0C`，屏幕黑；
  说明 B121 留下的 `0x5A=0x0C` 使桥内置彩条也不出，**B122–B136 的黑屏结果受污染，不能用于 DSI 判断**。
- **B137（2026-12-06 17:36，镜像 `64e0f33f`）**：恢复 `0x5A=0x0D`，`0x3C=0x10` 保持，**用户看到桥内置彩条出现**；
  确认 `PS8331→面板` 输出侧正常。日志 `private/logs/20261206-1737-B137/`。
- **B138（2026-12-06 17:47，镜像 `405a9aaf`）**：恢复 `0x3C=0x07` 正常 DSI 输入，`0x5A=0x0D`；屏幕大部分黑、
  中间只闪一下彩条，DSI 输入仍无图像；`dsi_err=10`。⇒ **桥/面板正常，问题确定在 DSI→桥输入侧**。
  日志 `private/logs/20261206-1748-B138/`。
- **下一步（唯一）**：**B139 用正确 `0x5A=0x0D` 重做 DSI TPG/DPU 输入测试**——先把 `0x3C=0x07`、
  `0x5A=0x0D` 固定，再写 DSI0/1 TPG，观察是否有图案；若仍黑，继续查 DSI 控制器/桥 DSI RX。
- **历史更正（保留以备查）**：19:40 曾把「坏轮 byte divider=2」当根因，B94 自行推翻
  （好轮同值），代码已回退 `eb78375fd`。
- **对「bonded=0」质疑的核实（2026-11-01 19:25）**：B79 那一轮 `bonded=0` 是单链状态；
  B89 起恢复 dual 后，DSI `ACTIVE_H=0x0454001c`（ha_end 1108/ha_start 28 = 1080）、
  `TOTAL=0x05560463`（htotal 1124）证明 bonded 生效、每链半幅。
- **设备状态**：B138 收尾后已回到 Android，`adb devices` 在线（<SERIAL>，电量约 71%），
  dtbo_a 已刷回（sha256 `ada89e08…`）、槽位 `_a`；B104-B138 日志已从 `dtbo_b` 读回。
- **当前阻塞**：无（B139 待上机，设备已在线）。
- **下一轮上机协议**：① 探针定时 **520 s**（B138 identity）；② 判据看 fastboot 出现的
  **时刻**（秒级＝崩，接近定时点＝活着）；③ 一轮只改一个变量；④ 崩溃后紧接的
  那次引导不可信；⑤ **提交内核后必须重新同步全部 .ko 到 `out/kmod-probe/`**。
- **调试通道**：
  - **USB NCM + telnet**（`tools/k606f-telnet.sh`）——但 `msm` 加载后经常掉，不能依赖。
  - **持久化日志**：探针把结果写进 `dtbo_b` 第 4 KiB 起，回 Android 后
    `adb shell su -c 'dd if=/dev/block/by-name/dtbo_b bs=4096 skip=1 count=48'` 读回。
  - **人眼通道**：`tools/drmpaint.c`（DRM）与 `/dev/fb0` 直写，都能独立上屏。
- **操作者 / 运行中任务**：无。B104-B138 已完成并恢复 Android；设备 adb 在线，无运行中任务。


## 子系统

| 子系统 | 状态 | 说明 / 下一步 |
|---|---|---|
| 立项评估 | 离线通过 | `~/WorkBuddy/2026-10-28-13-20-50/YT-K606F-mainline-feasibility.md` |
| 工作区与资料池 | 离线通过 | 桌面工作区；上游 7.2 tarball + pmOS 配置 + pmOS 树。**厂商开源包 `yt_k606f_s100101_210209_row`（2026-10-29 核验）：不含板级 dtsi 与固件，只提供 ODM 驱动参考**（结论见 `docs/abandoned.md` #3） |
| 构建环境（gcc 交叉） | 离线通过 | `aarch64-linux-gnu-gcc 16.2.0` + ccache 4.14.1 |
| 构建环境（LLVM 对照） | 离线通过 | clang 23.1.3 + LLD，`TOOLCHAIN=llvm` |
| 基准内核（clang） | 离线通过 | `out/kernel-ref-7.2`：Image 46 MB、332 模块 |
| 基准内核（gcc） | 离线通过 | `out/kernel-gcc-7.2`：512 s + 168 s，332 模块 |
| pmOS sm8250 内核树 | 离线通过 | tag `sm8250-7.2.0`（`71f4068`）已检出；gcc 构通，335 `.ko` |
| 原厂取证（FDT/固件/分区/AVB） | 离线通过 | `docs/partitions.md`、`private/backups/2026-10-28/` |
| 恢复能力演练 | **真机通过** | 写回读回一致；`boot_a` 写坏→自动回 Fastboot→刷回正常（`docs/recovery-rehearsal.md`） |
| 分区备份 | 离线通过 | 已备份 GPT×6 LUN、boot_a/b、dtbo_a/b、vbmeta×4、persist、metadata；**userdata 未备份** |
| 首次启动（fastboot boot） | **真机通过** | 内核 7.2.0 启动、UFS 枚举、USB NCM + telnet shell、simpledrm 出画面（`docs/step3-firstboot.md`） |
| USB NCM 网络（调试通道） | **真机通过** | host 侧 NM 持久化 unmanaged（`/etc/NetworkManager/conf.d/99-unmanaged-usb.conf`），msm 加载后网络持续稳定 |
| 板级 dts | 离线通过 | `sm8250-lenovo-k606f.dts`（以 q706f 为骨架，已编出 dtb） |
| 显示：msm 模块化 + panel 驱动 | **真机启动** | `panel-lenovo-k606f` 双 DSI 驱动 + `CONFIG_DRM_MSM=m`；insmod 后 msm 拿到的 DRM 卡是 **`card1`**（`card0` 被 simpledrm 占了），DSI-1 connector connected |
| 显示：DSI 控制器使能 | **真机通过** | 2026-10-30：两个 DSI 都 `DSI_CTRL=0x1f1`（ENABLE=1）、`CLK_CTRL=0x23f`、`fb0=msmdrmfb`；2026-10-31 B22 补上关键一条：桥先上电时 **`dsi_err_worker` 停在 10 不再增长**，说明 DSI 有接收方 |
| 显示：eDP 桥 PSA8331（B 阶段） | **真机通过** | 仅指"桥这一层"：probe 三行、16 根 GPIO 全到手、零 warning；1p2/1p8/refclk/`mipi-to-edp-en`/TPS1 分步全部存活；**DSI86@0x2C 全量 256 字节与 Android 亮屏工作态对比见 B103 附**（实质一致）。**不含像素输出**，那条见下一行 |
| 显示：点亮 / 像素输出 | **真机失败** | 背光已由我们的驱动点亮（B7，人眼确认）。B74/B87 桥内置彩条能上屏（eDP 输出侧 ✅）；B100/B101 SSPP solidfill 证明 INTF 输入内容可变；B102 修复 byte_intf_clk/FIFO 溢出；B103 双链好轮仍只有背光；B104 `INTF_CONFIG2` bit8 可写但 INTF MISR 未变（无人眼）⇒ 缺口仍在 DSI 像素内容/格式。根因追查见 `docs/step4-display.md` B87-B104 |
| 显示链路拓扑 | 有源码线索 | **2026-10-30 本机 FDT 确认**：`/soc/i2c@984000/eDP-MUX@66` = `eDP-MUX-8331`（PSA8331），DSI → 桥 → eDP 玻璃；活动面板就是 `qcom,mdss_dsi_dual_sim_video`。厂商树有对应驱动 `techpack/display/msm/dsi/dsi86-edp-mux.c`（`docs/step4-display.md` 新增章节） |
| 触控（GT738x） | 有源码线索 | **2026-10-30 本机 FDT 定性**：`goodix,gt738x` @ `i2c@a94000`（qupv3_se13_i2c）addr `0x5d`，reset 38 / report 25 / irq 39，供电 `vtouch`（`pm8150_l16`）；厂商包有完整下游 I2C 驱动 `goodix_gt738x/`。**现有 dts 的「SPI13 + gt9916」是错的**（技术债 #16） |
| Wi-Fi（QCA6390） | 待调研 | `bdwlan.e01–e09` + `amss20.bin` 已导出 |
| 音频（wcd938x + wsa881x） | 待调研 | UCM 要自写 |
| GPU（a650） | 待调研 | `a650_zap/gmu/sqe` 已导出 |
| 充电控制 | 待调研 | **首版不做**（`docs/abandoned.md` #1）：smb5 无上游驱动；只读电量可走 bq27xxx |
| 相机 | 待调研 | **不做**（`docs/abandoned.md` #2）：SM8250 无上游 ISP |
| 开源 | 离线通过 | GitHub `easleyclaymore/k606f-mainline`（public）已推到 B78（commit `f6bb6dc`）；**内部到 B103，公开仓待同步**；发布验收按第 7 步走，尚未做 |

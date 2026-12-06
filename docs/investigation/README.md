# 调查记录（内部工作文档镜像）

这两份是我们移植过程中的**原始调查记录**，未经润色，按时间顺序追加。
供其他做同类移植的人参考：哪些路走过、哪些假设被否掉、证据长什么样。

| 文件 | 内容 |
|---|---|
| [`display-bringup.md`](display-bringup.md) | 显示接管的全部技术调查：DSI→eDP 桥链路、逐字节寄存器对齐、EOT 修复、随机坏链、单链 bisect |
| [`bringup-rounds.md`](bringup-rounds.md) | 每一次上机（B1-B123）的编号台账：改了什么变量、结果、证据路径 |

## 怎么读

- `display-bringup.md` 的**「当前结论摘要」**小节是最新状态（已确认事实 + 已否定假设全表）；
  更早的章节凡标 ⚠ 已被推翻，保留原文是刻意的（失败记录不删）。
- `bringup-rounds.md` 每行一次上机：**只记改变了哪一个变量**、机器可复核的结果、
  人眼观察单独记。B 编号可以在两份文档间互相索引。
- 配套的内核改动与桥驱动见 [`../../kernel/`](../../kernel/)，上机脚本见 [`../../tools/`](../../tools/)。

## 当前状态（2026-12-06）

双 DSI 链路：配置层与 bootloader 工作态逐位对齐后，屏幕仍黑。B116–B123 的关键更正：
`LANE_STATUS=0x1f1f` 的低 5 位是 STOPSTATE=1，DSI lanes 实际全部 STOP；
`0x5A`、PS8331 mux、`DSI_CTRL` bit2、`LANE_CTRL` HS 请求位均未恢复出图。
下一步 B124：对齐 DSI PHY `CLK_CFG0/1`（ABL 0x31/0x31）并查 PHY 电源/复位。

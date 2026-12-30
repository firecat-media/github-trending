# nv-uefi-unlocker 之 老黄刀法回退器  · [常见问题 FAQ](docs/faq.md)

## UPDATE:2026/12/29 UTC+8 开核大赛，今天起正式开赛！（16/20/40全系支持，赶快抽奖吧）

## UPDATE:2026/11/12 UTC+8 不是哥们，怎么给老黄职位也回退了？？！！
## UPDATE:2026/11/24 UTC+8 原来给老黄写0x88888888就离职了，写0x00000000就复职了

[中文](README.md) | [English](README.en.md) 

**你的 GeForce 正以半速跑 AI——这个工具在驱动加载前把它修复。**

## **[“震惊！老黄刀法还能被回退？？？”](https://physicsdolphin.github.io/nv-uefi-unlocker/tools/tflops-ceiling.html)**

[ ](https://github.com/physicsdolphin/nv-uefi-unlocker/releases/tag/v2.3.0-rc7)
[ ](docs/compatibility.md)
[ ](docs/faq.md)
[ ](LICENSE)
[ ](https://github.com/physicsdolphin/nv-uefi-unlocker/stargazers)

## GTX 16 + RTX 20 + RTX 30 + RTX 40 系列通用的 UEFI 预驱动 NVIDIA GPU 解锁工具 ##

解开 NVIDIA 显卡的 Tensor 计算性能限制。从 U 盘启动，解锁后自动进入 Windows 或 Linux 或任意操作系统，无需刷写 VBIOS；断电后恢复原状。

**先看 → [常见问题](docs/faq.md)**（USB 文件放置 / 回锁与睡眠 / 雷电与 eGPU / Secure Boot / 安全约束——绝大多数操作问题已有答案；背景概念见 [什么是 UEFI / DXE / 链式引导](docs/faq.md#uefi-primer)）

[观看项目宣传片 ↗](https://www.bilibili.com/video/BV1d6xN66ECM/)
[官方视频：工具概览 ↗](https://www.youtube.com/watch?v=y11Pluqoqhg) · [完整实操走录 ↗](https://www.youtube.com/watch?v=hrw1KBTM1EQ)

**实测 FP16 / BF16 / TF32 张量吞吐最高约 2.6× · FP8 最高约 1.9× · 图像 / 视频生成 +14–75% · DirectML 推理算子最高 +94% · LLM 推理 prefill 最高 +19%（decode +5%）· 无 VBIOS 刷写，断电即复原**（逐卡数据见[兼容性矩阵](docs/compatibility.md)；增益受功耗墙与精度路径制约——LLM 行为双卡 MoE 实测，非微基准外推）

[ ](https://physicsdolphin.github.io/nv-uefi-unlocker/tools/tflops-ceiling.html)

*理论解锁上限天梯图（FP16 · 桌面卡）——[打开可交互版](https://physicsdolphin.github.io/nv-uefi-unlocker/tools/tflops-ceiling.html)：FP32/TF32/FP16/BF16/FP8 五个精度页签、含 GTX 9 – RTX 50 桌面/笔记本/专业卡/移动工作站/矿卡/数据中心全量、可切换显示出厂现值；[`?k=fp8`](https://physicsdolphin.github.io/nv-uefi-unlocker/tools/tflops-ceiling.html?k=fp8) 直达指定精度。理论标尺与上方实测数字口径不同，见[理论提升分析](docs/theoretical-uplift.md)。*

## 兼容性速览

| 系列 | 支持情况 |
| --- | --- |
| GTX 16 · Turing | 全系支持解锁（含 CMP 30HX）：四门 64 KB 金标 + 易失 fuse-shadow Row-0/1 re-sense + clean post-Gen3 FLR；ReBAR 与 20 系标准 `tpc_unlock` 可用；下游 cmp30hx-unlocker 实测路径，主线逐卡记录继续累积 |
| RTX 20 · Turing | 全系兼容，支持笔记本与台式 |
| RTX 30 · Ampere GA10x | 全系兼容，支持笔记本与台式 |
| RTX 40 · Ada | 全系兼容，支持笔记本与台式 |
| Pascal 及更早 / GA100 / RTX 50 | 不支持 |

## 社区成功反馈与复现

以下 **硬件型号 / 形态分组** 用于大家直观查找自己的卡名字有没有成功先例（因为你第一时间可能不知道里面的pci id或者芯片代号!!!）
来源自[视频评论区](https://www.bilibili.com/video/BV1d6xN66ECM/)，部分选自[社区验证汇总](docs/community-reports.md)；评论区部分是观众报告，因为他们可能受相关限制无法访问github，我们帮助收集了他们的结果分享。同一型号多条报告时取信息量最大的一条。现行支持与已知限制仍以全量[兼容性矩阵](docs/compatibility.md)为准。

表中分别注明前后实测、只有解锁后截图和文字自述。基准算力增幅不等于实际应用增幅；同时超频或改变功耗条件的报告单独标注。

| 硬件型号 / 形态 | 社区报告的结果与条件 | 来源 |
| --- | --- | --- |
| RTX 2050 Laptop 4GB | EFI 全链通过且 Windows ssdiag 判 UNLOCKED（PLM 全开、SS 覆盖值在效）；初步 PyTorch 峰值 FP16 25.13 / BF16 25.33 TFLOPS，尚无严格锁定态 A/B | [#142](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/142) |
| RTX 3050 Laptop 6GB（MUXless） | GA107 家族第二个 in-OS 机型：v2.1.10 全链 + Windows ssdiag `UNLOCKED`；同机 A/B FP16 16.03 → 29.14（**+82%**）、BF16 +75%、TF32 +72%、FP32 双对照平；**驱动 init 存活但 S3/S5 清除**——混合本按"每引导重跑"使用 | [#188](https://github.com/physicsdolph

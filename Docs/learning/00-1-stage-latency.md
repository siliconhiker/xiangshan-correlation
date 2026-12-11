> 本文是 xiangshan-correlation 工作区的学习文档，随仓库保存；图在 `figs/`，来源见 [`figs/README.md`](figs/README.md)。文中的 `文件:行号` 都是相对本仓库的链接，点击可直接跳到对应代码行。


# 00-1 两级之间隔几拍：级间寄存器与 TimeBuffer

> 属于 [00 两种写法：gem5 的建模手法与 RTL 的实现写法](00-0-modeling-overview.md)，读法约定见总览 §0。标 ✅ 的是直接从代码或配置读出的事实，标 ❓ 的是待核实。

本篇回答一个问题：gem5 里 `delay = N`，在什么情况下等于 RTL 里两级之间隔着 N 个寄存器，什么情况下不等于。先看 RTL 的三种写法，再看 gem5 的 TimeBuffer，最后对照。

![两级之间隔几拍：RTL 的两种寄存器写法与 gem5 的 TimeBuffer](figs/drawn/stage_delay_three_forms.png)

## 1. RTL：每隔一拍就是一个寄存器

RTL 里"隔一拍"一定落在某个寄存器上。香山常见三种写法。

**写法一：带握手的级间寄存器。** IFU 的 f0→f1 是最直接的例子（摘录，注释是加的；[`IFU.scala:291-298`](../../XiangShan/src/main/scala/xiangshan/frontend/IFU.scala#L291-L298)）✅：

```scala
val f1_valid   = RegInit(false.B)
val f1_ftq_req = RegEnable(f0_ftq_req, f0_fire)   // 上游 fire 时才写入
val f1_fire    = f1_valid && f2_ready
f1_ready := f1_fire || !f1_valid                  // 当拍告诉上游能不能再送
```

数据寄存器只在上游 `fire` 时写入；下游不收（`f2_ready` 为假）时，`f1_valid` 保持为真，数据原地不动，`f1_ready` 在**同一拍**变假，上游当拍就停。这一级寄存器既是"隔一拍"，也是"堵住时存东西的地方"。

后端把这套写法封装成 [`PipelineConnect`](../../XiangShan/utility/src/main/scala/utility/PipelineConnect.scala#L108-L117) ✅：一个 `valid` 寄存器，`leftFire` 时置位、下游取走时清零、`isFlush` 时清零；数据用 `RegEnable(left.bits, leftFire)` 存；`left.ready := right.ready && !block`，同样是当拍反压。decode→rename 就用它（[`CtrlBlock.scala:578`](../../XiangShan/src/main/scala/xiangshan/backend/CtrlBlock.scala#L578)），每个译码通道一份。

![PipelineConnect.connect 的电路](figs/drawn/pipeline_connect.png)

图里要注意两点：`valid` 的次态按代码里 `when` 的先后排优先级，后写的 `isFlush` 最优先，其次是 `leftFire` 置位，最后才是 `rightOutFire` 清零，都不成立时保持；`left.ready` 只由 `right.ready` 和 `block` 组合得出，不看本级 `valid`。所以本级即使是空的，下游不收时上游也送不进来，这一点和 IFU 的 `f1_ready := f1_fire || !f1_valid` 不同。

**多级串起来时，最长的路径在 ready 链上。** PipelineConnect 只给 valid 和 data 打拍，ready 不打拍。

- **valid 和 data 往下游走的路径，不随级数变长。** 起点是上游那一级的寄存器，经过上游这一级自己的逻辑，到本级寄存器为止。以 decode→rename 为例：起点是 decode buffer 的寄存器或 IBuffer 的输出寄存器（[`CtrlBlock.scala:500`](../../XiangShan/src/main/scala/xiangshan/backend/CtrlBlock.scala#L500) 二选一），经过译码器和复杂指令的选择（[`DecodeStage.scala:226-235`](../../XiangShan/src/main/scala/xiangshan/backend/decode/DecodeStage.scala#L226-L235)）成为 `left.valid`、`left.bits`，PipelineConnect 自己只再加一个与门。
- **ready 往上游走的路径，随级数变长。** 它从最后一级的"能不能收"出发，经过每一级的与门组合地传回第一级。
- **两条路在本级寄存器的输入端汇合。** valid 的次态和 data 的写使能都含 `leftFire`（里面有 `right.ready`）；decode→rename 这一级的 `rightOutFire` 接的也是 `rename.io.in(i).ready`。所以 valid 和 data 寄存器虽然"数据"来得早，"什么时候写"却要等 ready 链算完。真正最晚到达的，是 ready 链终点上的这些寄存器输入。

香山后端从 dispatch 往回到 decode 就是这样一条链：

| 位置 | ready 怎么来 |
| --- | --- |
| dispatch 收 rename 的指令 | [`fromRename(i).ready := allowDispatch && !uopBlockByIQ && ... && lsqCanAccept`](../../XiangShan/src/main/scala/xiangshan/backend/dispatch/NewDispatch.scala#L451)，起点是发射队列、LSQ 满不满 |
| rename→dispatch 的流水寄存器 | [`PipeGroupConnect`](../../XiangShan/src/main/scala/xiangshan/backend/PipeGroupConnect.scala#L32) 的 `canAcc = outAllFire \|\| !valids.orR`，要求整组都被收走（[`toRenameAllFire`](../../XiangShan/src/main/scala/xiangshan/backend/dispatch/NewDispatch.scala#L166)） |
| rename 收 decode 的指令 | [`dispatchCanAcc = io.out.head.ready`](../../XiangShan/src/main/scala/xiangshan/backend/rename/Rename.scala#L103)，再与上各空闲寄存器列表的 `canAllocate`（[`canOut`](../../XiangShan/src/main/scala/xiangshan/backend/rename/Rename.scala#L166)），得到 [`io.in(i).ready`](../../XiangShan/src/main/scala/xiangshan/backend/rename/Rename.scala#L344) |
| decode→rename 的 PipelineConnect | `left.ready := right.ready && !block` |
| decode 收指令 | [`DecodeStage`](../../XiangShan/src/main/scala/xiangshan/backend/decode/DecodeStage.scala#L196) 的 `canAccept` 用 `io.out.head.ready` |
| **decode buffer，链在这里断开** | 注释写明 "add decode Buf for in.ready better timing"（[`CtrlBlock.scala:404`](../../XiangShan/src/main/scala/xiangshan/backend/CtrlBlock.scala#L404)）；给前端的 [`canAccept = !decodeBufValid(0) \|\| !cfVec(0).valid`](../../XiangShan/src/main/scala/xiangshan/backend/CtrlBlock.scala#L505) 只看寄存器 |

所以这条链从"发射队列和 LSQ 满不满"出发，组合地穿过 dispatch、rename（叠加空闲寄存器列表）、decode 三级，终点是 decode buffer 算"这一拍接受了几条"的优先级 MUX 和 buffer 的下一拍状态。这是按代码结构推断的，是不是真正的关键路径要看综合时序报告 ❓。

**终点的大扇出让这条路更长。** `leftFire` 要接到本级每一个数据触发器的写使能上：`DecodedInst` 有几百位，乘 6 个通道，一个信号要驱动上千个负载（数量是估算）。后果有三层：

1. **变慢。** 一个门推不动这么大的负载电容，综合工具会插一棵缓冲器树，多出几级缓冲器的延迟。这几级恰好加在已经最长的 ready 链末端。
   - **缓冲器树是什么。** 一个缓冲器是两个串联的 CMOS 反相器。缓冲器树把它们逐级扇开：源头只驱动几个缓冲器，每个再驱动几个，叶子缓冲器摆在触发器群旁边就近驱动。
   - **为什么能推大负载。** 晶体管越宽，导通电阻越小（R ∝ 1/W），给大电容充放电越快；但输入电容也随之变大（C_in ∝ W），一个巨大的门会把前一级拖慢。所以要逐级放大，每级只比前一级大几倍。
   - **加多少延迟。** 按逻辑努力（logical effort）的经验，每级扇出约 4 时总延迟最小，每级约一个 FO4（一个反相器驱动 4 个同样大小反相器的延迟），级数约为 log₄(负载电容 / 源头输入电容)。上千个负载约 5 级、5 个 FO4；不插缓冲器则延迟随负载线性增长。高性能处理器一个周期大约 15 到 25 个 FO4，这 5 级约占两到三成 ❓（经验估计，以工艺和综合报告为准）。
2. **布线长。** 上千个负载散布在一片面积上，连线的 RC 延迟随之增大，布局也受牵制。
3. **功耗高。** 这个信号每翻转一次，就要给整片负载充放电。写使能如果映射成门控时钟单元，时序要求通常还更紧，因为门控单元在时钟树上游，留给使能信号的时间更少。香山就在 ICache data SRAM 上因此关掉了门控时钟：[`withClockGate = false, // enable signal timing is bad, no gating here`](../../XiangShan/src/main/scala/xiangshan/frontend/icache/ICache.scala#L444) ✅。

常见的缓解办法是把控制信号**复制成几份寄存器**，每份只驱动一部分负载。香山 FTQ 就把取指指针复制了 [`copyNum = 5`](../../XiangShan/src/main/scala/xiangshan/frontend/NewFtq.scala#L523) 份（[`copied_ifu_ptr`](../../XiangShan/src/main/scala/xiangshan/frontend/NewFtq.scala#L529)），每份单独算一份发给 ICache 的请求（[`NewFtq.scala:908`](../../XiangShan/src/main/scala/xiangshan/frontend/NewFtq.scala#L908)），五份发往不同的地方 ✅：

- ICache 主流水的注释写明 [`0,1,2,3 -> dataArray(data); 4 -> mainPipe`](../../XiangShan/src/main/scala/xiangshan/frontend/icache/ICacheMainPipe.scala#L166)。
- data 阵列是 4 路 × 8 个 bank，共 32 块 SRAM。第 i 份（i = 0..3）只驱动 `bank % 4 == i` 的 8 块的读使能和组号地址（[`ICache.scala:450-452`](../../XiangShan/src/main/scala/xiangshan/frontend/icache/ICache.scala#L450-L452)），注释是 "io.read() are copies to control fan-out"（[`ICache.scala:420`](../../XiangShan/src/main/scala/xiangshan/frontend/icache/ICache.scala#L420)）。
- 第 4 份给主流水自己取地址、算组号、判断跨行（[`ICacheMainPipe.scala:178`](../../XiangShan/src/main/scala/xiangshan/frontend/icache/ICacheMainPipe.scala#L178) 用的是 `.last`）。发给 IFU 的请求不在这五份里，用的是没有复制的 `ifuPtr`。

复制的是整个小逻辑锥，不只是最后一根线：每份有自己的指针寄存器、旁路缓冲和 PC 存储读出，各自算"这一项能不能发"（[`NewFtq.scala:847-857`](../../XiangShan/src/main/scala/xiangshan/frontend/NewFtq.scala#L847-L857)）。指针寄存器还加了 [`dontTouch`](../../XiangShan/src/main/scala/xiangshan/frontend/NewFtq.scala#L551)，防止综合工具发现五份的值永远相同又把它们合并回去。

切断 ready 链的办法是加 skid buffer：给上游的 ready 只由自己的寄存器决定，下游堵住时已经送来的东西先存下。decode buffer 就是这样；同一个文件里的 [`PipelineConnectBuffer`](../../XiangShan/utility/src/main/scala/utility/PipelineConnect.scala#L33) 也是，2 项缓冲，[`io.in.ready := !valid.asUInt.andR`](../../XiangShan/utility/src/main/scala/utility/PipelineConnect.scala#L54) 只看寄存器，代价是多一项存储。[`PipeGroupConnect`](../../XiangShan/src/main/scala/xiangshan/backend/PipeGroupConnect.scala#L30) 里也留了 Todo："no outReadys version for better timing and lower performance"。

**写法二：不看握手的纯延迟。** [`DelayN`](../../XiangShan/utility/src/main/scala/utility/Hold.scala#L102) 是 N 个串起来的 `RegNext`，每拍无条件往后挪一格，没有 valid 也没有 ready ✅。例如前端拿到的 TLB 控制寄存器是 [`DelayN(io.tlbCsr, 2)`](../../XiangShan/src/main/scala/xiangshan/frontend/Frontend.scala#L120)：CSR 改了，前端两拍后才看到。IFU 里给 top-down 打标的 [`topdown_stages`](../../XiangShan/src/main/scala/xiangshan/frontend/IFU.scala#L161) 也是这种"只由时钟驱动"的链。

**写法三：SRAM 自带的一拍。** SRAM 的读数据在发地址的下一拍才出来，寄存器在 SRAM 宏单元里面，代码里看不到。FTB 在 s0 用 `s0_pc` 发读（[`FTB.scala:673`](../../XiangShan/src/main/scala/xiangshan/frontend/FTB.scala#L673)），读出的表项 s1 才有；为了在 s1 比 tag，s0 时要把 tag 另存进 [`req_tag`](../../XiangShan/src/main/scala/xiangshan/frontend/FTB.scala#L528) 寄存器，和 SRAM 的输出对齐（[`FTB.scala:536-538`](../../XiangShan/src/main/scala/xiangshan/frontend/FTB.scala#L536-L538)）✅。所以读 RTL 数拍数时，SRAM 也要算一级。

## 2. gem5：每隔一拍就是 TimeBuffer 里的一格

**数据结构** ✅。[`TimeBuffer`](../../GEM5-XS/src/cpu/timebuf.hh#L40) 是一个环形数组，长度为 `past + future + 1`（[`timebuf.hh:140-142`](../../GEM5-XS/src/cpu/timebuf.hh#L140-L142)），每一格放一整个结构体（例如一拍里取出的全部指令）。

- [`getWire(idx)`](../../GEM5-XS/src/cpu/timebuf.hh#L232) 返回一个绑定到"相对现在第 idx 格"的句柄。句柄记的是相对位置，不是固定的格子，所以 `getWire(-2)` 永远指向"两拍前写进去的那一格"。
- [`advance()`](../../GEM5-XS/src/cpu/timebuf.hh#L179-L188) 把基准位置往前挪一格，并清空新的"当前格"。所以每拍开始时 `getWire(0)` 都是空的。

**用法** ✅。CPU 构造时建好各级之间的 TimeBuffer，大小由 `backComSize`、`forwardComSize`（默认都是 10）决定（[`cpu.cc:116-120`](../../GEM5-XS/src/cpu/o3/cpu.cc#L116-L120)、[`BaseO3CPU.py:163-165`](../../GEM5-XS/src/cpu/o3/BaseO3CPU.py#L163-L165)）。每个 stage 在构造时拿好自己的句柄：

- fetch 写 [`toDecode = getWire(0)`](../../GEM5-XS/src/cpu/o3/fetch.cc#L413)；
- decode 读 [`fromFetch = getWire(-fetchToDecodeDelay)`](../../GEM5-XS/src/cpu/o3/decode.cc#L216)，再写 [`toRename = getWire(0)`](../../GEM5-XS/src/cpu/o3/decode.cc#L207)；
- 所有 stage 的 `tick()` 跑完后，[`CPU::tick`](../../GEM5-XS/src/cpu/o3/cpu.cc#L586) 统一 `advance()`。

于是第 t 拍写进 `getWire(0)` 的东西，第 t + delay 拍在 `getWire(-delay)` 读到，中间隔 delay 拍。

**同一个结构也用在一个 stage 内部** ✅。发射队列用 [`inflightIssues(scheduleToExecDelay, 0)`](../../GEM5-XS/src/cpu/o3/issue_queue.cc#L194-L198) 表示"选中之后还要过几拍才到执行单元"，也就是 RTL 的 og0、og1 两拍，每拍在 [`issue_queue.cc:664`](../../GEM5-XS/src/cpu/o3/issue_queue.cc#L664) 推进。

## 3. 对照：什么时候 delay = N 不等于 N 个寄存器

**等价的情况：没有反压、没有冲刷。** TimeBuffer 每拍无条件推进一格，和 RTL 的 `DelayN` 一模一样。所以比较一条路径"不堵时要几拍"时，RTL 数寄存器（连 SRAM 那一拍）、gem5 加 delay 参数，两边可以直接比。01-3 里取指的"RTL 4 拍、gem5 3 拍"就是这样数出来的。

**不等价一：反压。** 这是最大的差别。

- RTL 带握手的寄存器在下游不收时**原地保持**，`ready` 当拍组合地传回上游，上游同一拍就停。
- TimeBuffer 不能"保持"，每拍都会推进。gem5 的反压是另走一条 TimeBuffer 往回送的：decode 堵住时写 [`toFetch->decodeBlock`](../../GEM5-XS/src/cpu/o3/decode.cc#L283)，fetch 在 [`decodeToFetchDelay`](../../GEM5-XS/src/cpu/o3/fetch.cc#L397) 拍之后才读到（[`fetch.cc:1567`](../../GEM5-XS/src/cpu/o3/fetch.cc#L1567)），才停止送指令。
- 这期间已经在 TimeBuffer 里的指令照样会到 decode，所以 decode 需要一个 skid buffer 接住它们，容量是 [`(fetchToDecodeDelay + 1) × fetchWidth`](../../GEM5-XS/src/cpu/o3/decode.cc#L86) ✅。解除阻塞也一样要等 skid buffer 清空、再隔几拍才传到上游（[`decode.cc:297-299`](../../GEM5-XS/src/cpu/o3/decode.cc#L297-L299)）。

所以 RTL 里一个"带握手的寄存器"，在 gem5 里对应的是"TimeBuffer + 下游的 skid buffer + 往回走的阻塞信号"三件东西。堵住和恢复的时刻都比 RTL 晚几拍，频繁短暂堵塞时两边的空泡数可能不一样 ❓（没有量化）。

两边都用到 skid buffer，起因不同：RTL 加它（如 decode buffer）是为了切短组合 ready 链，见 §1；gem5 的 decode 必须有它，是因为反压本来就隔拍才传回去，路上的指令要有地方放。

**不等价二：冲刷。** RTL 冲刷时把各级寄存器的 `valid` 当拍清零（例如 `PipelineConnect` 的 `isFlush`）。TimeBuffer 里已经写进去的东西不会自己消失，要么由下游检查指令是否已被 squash 后丢弃，要么像发射队列那样逐格把被 squash 的指令置空（[`issue_queue.cc:777-785`](../../GEM5-XS/src/cpu/o3/issue_queue.cc#L777-L785)）✅。细节放在 00-3 冲刷与推翻（待写，见 [00 总览](00-0-modeling-overview.md) §2）。

**不等价三：SRAM。** gem5 没有 SRAM，存储结构的延迟就是一个数字（cache 的 `tag_latency`、`data_latency`，预测器的 `numDelay`）。RTL 的 SRAM 那一拍是物理上躲不掉的，旁边还要配寄存器对齐。01-3 里 ICache 命中 RTL 2 拍、gem5 1 拍，差的正是这一拍。

### 精读结论（2026-10-24）：TimeBuffer 等价于不带握手的寄存器链，反压和冲刷要另外建模 ✅

1. `delay = N` 等价于 RTL 的 `DelayN(·, N)`，即 N 个无条件推进的寄存器。数"不堵时的拍数"可以直接比。
2. RTL 大多数级间寄存器带握手：堵住时原地保持，`ready` 当拍传回。gem5 用 skid buffer 加往回走的阻塞信号来近似，反压的生效和解除都要晚 `decodeToFetchDelay` 这类参数那么多拍。
3. 做 correlation 时，"不堵时几拍"对上了，不代表"堵住之后几拍恢复"也对上了。后者要单独看两边的反压路径。

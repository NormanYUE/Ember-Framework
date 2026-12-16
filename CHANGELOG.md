# Changelog

All notable changes to the Ember ECS Framework.

## [1.17.0] — Chunk 管线与连续分桶

- `SystemChunk` 支持绑定必需、可选和可写列供 Burst 作业使用。默认索引检查行号，显式使用 `UnsafeRows` 时须自行保证范围和生命周期。
- `ChunkPipelineSystem<TChunk>` 在同步阶段间复用列描述符，结构变更保护持续到回调退出。作业必须在回调返回前完成。
- `BucketPacking` 生成按桶连续的区间，保留逐项头插顺序。
- 安全检查版仅在访问权限违规时解析组件名，消除正常校验路径上的字符串分配。

## [1.16.1] — 实体与组件访问

- 优化单个实体的创建和销毁。批量创建按块复用索引，批量销毁修正混合原型下的空行定位。
- 优化已有组件的读写和增删。源块按行完整入选且目标块有连续空间时，批量迁移可以整列复制。
- 对没有数据的 Tag，`TryGetComponentRef<T>` 返回 `false`。`TrimExcess()` 同时释放各原型尾部的空块和池内空块。

## [1.16.0] — 批量实体创建与回收

### Added

- **`World.CreateEntityBatch(ComponentMask initialMask, int count, Entity[] destination, int startIndex = 0)`**：
  一次 archetype 查找、一次行预分配，批量创建同 mask 的实体并写入调用方数组；实体 id / version
  在单个紧凑循环里分配。
- **批量回收快路径**：`DestroyEntityBatch` 在无 buffer、无父子关系、无销毁监听器时按 archetype
  缓存尾行弹出，每个 chunk 只通知一次；条件不满足时回退到原有逐实体路径。

### Changed

- 实体索引 free-list 由 `Queue<int>`（FIFO）改为 `FreeIndexList`（int[] + count，LIFO）。
  实体句柄与版本语义不变，但索引复用顺序变为后进先出，属于可观察的行为变化。

### Performance

- IL2CPP Player 100k：批量 spawn 2.70 ns/实体（Entities 1.3.14 同机 2.29，1.18×）；
  批量 despawn 6.52 ns/实体（Entities 4.19，1.56×）。

## [1.15.0] — 原生 buffer 视图（Job/Burst）、容量预留与实体 buffer API 改名

### Added

- **`BufferView<T>`**：固定容量的原生 buffer 视图，可作为字段传给 `IJob` / `IJobParallelFor`（含 Burst）。
  通过 `World.GetBufferView<T>(handle)` 取得、`World.ReleaseBufferView(view)` 归还；同一 buffer 同时只允许一个视图。
  视图内含 Unity 原生生命周期令牌，`Length` / 索引器 / `ElementAt` / `RemoveAtSwapBack` 走令牌 + 租约 + 边界检查，
  `UnsafePtr` / `UnsafePtrAt` 是显式无检查入口。`TryAppend` 容量不足返回 `false`，不会在循环里扩容或分配。

- **容量预留**：`World.ReserveBufferCapacity<T>(handle, capacity)`（单个 buffer）与
  `World.ReserveBufferStoreCapacity<T>(totalElements)`（整个 store），用
  `World.ReleaseBufferStoreCapacityReservation<T>()` 解除。预分配后兄弟 buffer 扩容不会搬移本 buffer 的指针。

- **`World.IsBufferViewValid<T>` / `World.AssertBufferViewValid<T>`**：调度前的显式检查点。

- **`BufferElementAccessor<T>.AsSpan()` / `AcquireView()` / `ReleaseView(view)`**：实体 buffer 也能直接取 span 与 Job 视图。

- 新增单元测试 `BufferViewTests`、`EntityBufferStorageTests`，以及示例工程的 buffer 存储 / Job / Burst 回归。

### Changed

- **实体 buffer API 改名**（旧名保留为 `[Obsolete]` 转发，下一个大版本移除）：
  `GetEntityBuffer` / `AppendEntityBufferElement` / `SetEntityBufferElement` / `RemoveEntityBufferElementAt` /
  `ClearEntityBuffer` / `GetEntityBufferCount`。句柄式追加改为 `AppendBufferElement(handle, value)`，
  旧名 `AddBufferElement(handle, value)` 标记 `[Obsolete]`。

- **`BufferSpan<T>` 明确为快照语义**：`Length` 在取得时固定；增删、清空、扩容、`ResizeBuffer` 后必须重新获取。
  开启安全检查的构建里使用过期 span 会抛 `InvalidOperationException`，发布构建不强制。

- 实体 buffer 与句柄式 buffer 共用同一套 `BufferStore<T>` 存储（原生 `NativeList<T>` + 范围表），
  扩容、删除、碎片策略一致。

### Fixed

- 实体 buffer 扩容不再靠文档约定：安全检查构建下，store 级结构版本会拒绝过期 span 的访问。
- `DestroyEntity` / `World.Dispose` 在 teardown 之前预检未归还的 `BufferView` 租约；有未归还视图时抛异常且状态不变。

## [1.14.0] — 版本感知句柄、销毁前置钩子、确定性随机与变更记录

### Added

- **`World.IsAlive(Entity)` / `World.TryResolve(Entity, out Entity)`**：按 `Index + Version` 判活。
  实体销毁后槽位版本自增、索引随后被回收复用，只存 `int` 索引会失去 stale 检测。
  `IsAlive(int)` 语义不变（只看槽位占用、忽略版本），已在文档里标明。

- **`EcsSystem.OnEntityDestroying(Entity)`**：销毁**前置**钩子，在 `Alive=false`、`Version++`、
  行出 chunk **之前**调用，组件数据完整可读。通知期间禁止结构变更（抛 `InvalidOperationException`），
  需要增删改请写 `ECB` 在 tick 结束回放。`OnEntityDestroyed` 仍是 teardown 之后的通知。

- **`World.Describe(Entity)`**：单实体诊断快照（存活 / 版本 / 是否落位 / archetype-chunk-row / 组件名）。
  stale 句柄返回 `Alive=false` + 当前槽位版本，且不会暴露当前占用者的组件名。

- **`QueryExplainer.Explain(world, query, entity)`**：回答「这个实体为什么没被这条查询命中」，
  区分 `MissingAll` / `BlockedByNone` / `Any` 未满足，并区分索引越界、版本不匹配、存活但未落位。

- **`QueryEnumerable.WithoutPendingDestroy()`**：迭代时跳过已标记 deferred destroy 但本帧尚未销毁的实体。
  行级过滤，默认关闭；pending destroy 是逐实体标记，无法表达为 archetype 级的 `EntityQuery` 条件。

- **`DependencyEdgeDebugView.Reason` / `.ConflictType`** + **`DependencyReason`** 枚举：
  依赖边现在带产生原因（`UndeclaredAccess` / `StructuralChanges` / `MaskConflict`），
  mask 冲突时给出具体组件类型。判定逻辑抽到 `DependencyReasonResolver`，可单测覆盖。

- **`World.Rng`（`ref Pcg32`）/ `Pcg32` / `SetRandomSeed` / `RestoreRandomState` / `Pcg32.FromState`**：
  世界级确定性随机源。PCG32、零分配、Burst 友好；拷贝结构体即快照，赋回即回滚。
  `default(Pcg32)` 首次取值时归一化序列（不会退化恒 0）；`NextInt` 用拒绝采样避免取模偏差。

- **`World.TrackChanges<T>` / `UntrackChanges<T>` / `IsTrackingChanges<T>` / `GetChangeLog<T>` / `ChangeLogTick`**
  与 `ComponentChangeLog<T>` / `ComponentChange<T>` / `ComponentChangeKind`：
  按类型 opt-in 的定长环形变更记录（实体 / 种类 / Tick / Sequence / 旧值 / 新值），写入零分配。

### Changed

- `SystemInfoDebugView` 新增 `HasEntityDestroyingHook`；`system_status` / `get_system_info` 的 hooks 输出同步增加 `entityDestroying`。
- MCP `get_dependency_graph` 增补每系统 `readComponents` / `writeComponents` 与每条边的 `reason` / `conflictType`（既有字段不变）。
- 新增 MCP 命令 **`validate_access`**（Diagnostic，共 55 条）：导出每 ticker 每系统的
  missing/over-declared 访问声明，`enableTracking` 为持久开关（跨调用保持，传 false 清除）。

### Notes

- **变更记录的覆盖边界**：只覆盖 `SetComponent` / `AddComponent` / `RemoveComponent`（Entity 与 int 两个重载）
  及 `SystemContext.Set`。批量接口、ECB 回放、`SetComponentRaw`、`ref T` 就地写字段**不记录**。
- `World` 没有帧概念，变更记录的帧号由调用方写 `world.ChangeLogTick`；`Sequence` 是世界内单调序号。
- 新增 `tests/Unit` 用例：句柄判活/解析、销毁钩子时序、查询解释与 pending 过滤、随机序列与快照、
  变更环形缓冲、依赖边原因。依赖原生容器的用例在 CLI 下按既有约定 `Ignore`，需在 Unity Test Runner 执行。
- `DependencyGraph.BuildLayers` 的层划分算法未改动，本次只补边的可解释性。

## [1.13.2] — 修复 chunk 泄漏：DestroyEntity 漏回拨 firstNonFullIndex

### Fixed

- **持续 churn 下 chunk 只增不减（原生 + 托管内存泄漏）。**

  现象：实体不断创建/销毁、总数稳定时，`World.TotalChunks` 线性增长且不收敛。
  Unity 内合成负载实测（人口稳定 300、每轮 +5/-5，共 2000 轮）：
  `TotalChunks` **4 → 82**，取样点 23 / 43 / 62 / 82，**没有任何回落**。

  每个泄漏的 chunk 占：托管 `Entity[capacity]`（capacity=128 时 1 KB）
  + `Chunk` 对象 + 原生 `layout.TotalBytes`（单组件原型 1536 B）
  + 原生 `NativeArray<int>(capacity)`（512 B）。持续泄漏最终会让
  `World.ReserveChunk` 抛 `InvalidOperationException`（默认 `MaxTotalChunks = 20000`），
  整个 World 不可再用。

  根因是两条路径不对称：**迁移路径**在 `RemoveAtSwapBack` 之后会回拨
  `Archetype.m_FirstNonFullIndex`（`NotifyChunkNotFull`），**销毁路径漏了这一步**。
  而 `FindOrCreateChunkSlot` 只从该指针**向后**扫，`RemoveEmptyChunks` 只裁剪
  「尾部连续为空」的 chunk —— 于是「位置在前、已经空掉」的 chunk 既扫不到
  （不会被复用）、也收不回（不会入池/释放），只剩 `AppendChunk()` 一条路。

  修复两处：

  1. `World.DestroyEntityInternal` 补上 `NotifyChunkNotFull(record.ChunkIndex)`，
     与迁移路径对称。`DestroyEntity` / `DestroyEntityBatch` / 级联销毁 / 延迟销毁
     全部经过这个内部方法，一处即覆盖。
  2. `Archetype.FindOrCreateChunkSlot` 在真正 `AppendChunk()` 之前**回扫**
     `[0, m_FirstNonFullIndex)` 兜底，保证今后任何忘记回拨的新路径也不会再搁置空
     chunk。该回扫只在「原本就要新建 chunk」的路径上执行，不影响常规路径开销。

  判据（可用于回归）：同样负载下 `TotalChunks` 应稳定不增；
  销毁掉某个 chunk 的全部实体后，该 chunk 应立刻被复用而不是新建。

## [1.13.1] — ECB 回放暂存池化：消除每帧一个白扔的字典

### Performance

- **`EntityCommandBuffer.PlaybackBatch` 的 4 个临时集合改为实例字段复用。**

  `PlaybackBatch` 每次调用都会 `new` 出
  `Dictionary<Entity,int>`、`Dictionary<ComponentTypeId,List<ECBCommand>>`、
  `Dictionary<ComponentTypeId,List<Entity>>`、`List<Entity>`，
  外加**每个组件类型组**一个内层 `List`、以及每个可批量组一个 `List<Entity>`。
  而 ECB 实例本身是**每系统常驻、`EndTick` 里 `Clear()` 复用**的
  （见 `SystemContext.ECB` / `EndTick`），所以这些集合完全可以提到字段上复用。

  现在：外层 4 个集合为字段（入口 `Clear()`），内层列表走「列表池 + 已用游标」
  （池只涨不缩，`Clear()` 保留容量），`Clear()` 里一并归零游标。
  预热后回放路径**零托管分配**。

- **尤其值得修的是「查重后立刻 bail」那条路径。**

  它先建 `Dictionary<Entity,int>` 做同实体查重，一旦发现同一实体出现多次
  就 `return` 回落到 `PlaybackSequential`——**刚建的字典当场变成垃圾**。

  这不是罕见路径：任何「同一实体连续加多个组件」的用法都必然命中。
  `Ember.Collision` 的 `CollisionSetupSystem` 就是典型——它 4 趟循环，
  每趟给同一批实体各加 1 个组件，于是每个新碰撞体产生 4 条同实体命令。
  实测（Unity Profiler，某一帧）：

  ```text
  EntityCommandBuffer.PlaybackBatch()       1 call   4.1 KB
  ├ Dictionary`2.set_Item()                40 calls  4.0 KB
  ├ NativeList`1.get_Item()                41 calls
  └ GC.Alloc                                1 call    80 B
  ```

  41 次迭代 / 40 次 `set_Item` 正好对上「该帧 40 个新碰撞体 → 第一趟 40 条互异命令、
  第 41 条撞到第 2 趟的第一个实体」；那 4.0 KB 就是这个字典扩容链
  （3→7→17→37→53）产生的全部垃圾。修复后这条路径不再分配。

### Notes

- **本改动不改变任何回放语义**：路径选择（batch / bail / sequential）、命令顺序、
  结果都与之前一致，只把「每次新建」换成「复用 + `Clear()`」。
- 内层列表用「列表的列表 + 已用计数」而非单个共享 scratch，是为了保持原有
  「每个组件类型组一个独立列表」的语义，避免让下游持有同一个列表实例。
- 触发条件：命令数 ≥ `k_BurstBatchThreshold`(64) 且全部为 Add/Remove/Destroy，
  且该帧新增碰撞体 ≥ 16 个。低于此门槛时 `ShouldUseBatchPlayback()` 直接返回 false，
  本来就不会分配。
- **回归防线是外部 Profiler 读数，不是单测**：`EntityCommandBuffer` 的构造就要
  `new NativeList(...)`，纯 CLI 下 `Unity.Collections` 原生容器无法分配
  （框架既有约定：这类测试一律 `Assert.Ignore("Requires Unity runtime support...")`）。
  因此这条修复无法在 CLI 测试里自证，只能由 Unity 侧 profiler 确认。

## [1.13.0] — 新增 CreateSizedBuffer：创建即定长的 buffer

### Added

- **`World.CreateSizedBuffer<T>(int length)`**：创建**长度即等于 `length`** 的 buffer，
  可直接按 `[0, length)` 下标读写。

  与 `CreateBuffer<T>(initialCapacity)` 的区别只有逻辑长度：后者建出来长度是 **0**，
  只是容量给了 `initialCapacity`，必须再调 `ResizeBuffer` 才能按下标用。两者混用时，
  「忘了设长度」的 buffer 读出来是空 span，**不会有任何提示** —— 这个坑已经咬了两次：
  `Ember.Collision` 的 `DiagnosticFlags` 与 `Ember.Navigation` 的 `FlowSlots` 等 5 个 buffer
  都是「建了容量、从未设长度」，直到真机才以空指针 / 容器未构造的形式炸出来。

  `CreateBuffer` 语义不变（空容器 + `AddBufferElement` 追加仍是合法用法，框架自身的
  `World.DeferredDestroy` 就是这么用的）。`CreateSizedBuffer` 只是把「要一个定长数组」
  这件事变成一个不会忘的调用。

  实现上它等价于 `CreateBuffer(length)` 后紧跟一次 `ResizeBuffer(handle, length)`；
  `length` 为 0 合法（得到空 buffer），为负抛 `ArgumentOutOfRangeException`。

- **README §6.1** 补上两者的区别说明。

### Notes

- 配套修复见 `Ember.Collision` 1.0.2 与 `Ember.Navigation` 0.2.5：两包的 buffer 创建点
  全部改用 `CreateSizedBuffer`，并补上 Collision 漏掉的那一处 `Grow`。
- 新增 `tests/Unit/Buffer/BufferSizedCreateTests.cs`（5 项）。这些用例依赖 Unity 原生容器，
  在 CLI 下按既有约定 Ignore，需在 Unity Test Runner 中执行。

## [1.12.0] — 组件注册时机修正（系统构造早于 World 创建）

### Fixed

- **按官方装配顺序注册系统不再抛 `unregistered component type '<X>'`。**

  系统由 `SystemTicker.Register` **立即构造**（`Register<T>()` 走 `new T()`，`Register(Type)` 走
  `Activator.CreateInstance`，`SystemGroup` 递归展开同理），而组件类型注册原本只发生在 `World`
  构造函数里 —— `World` 却要等到 `ECSManager.Start()` 才被创建。于是任何在字段初始化器里构造
  `EntityQuery` 的系统（`EntityQuery.With<T>()` / `ComponentMask.With<T>()` 会当场读
  `ComponentTypeRegistry`）在**全新 AppDomain 的第一次运行**中必然抛异常。

  症状容易被误判为环境问题：注册表是 `static`、生命周期为 AppDomain，只要该 domain 里曾经
  创建过任意 `World`（编辑器工具、上一次 Play 会话），或编辑器关闭了 Domain Reload，
  注册表就已被填满并 `Seal()`，之后不再复现。

  `Ember.Core` 的 `SpatialSystemGroup`、`Ember.Collision` 与 `Ember.Navigation` 的全部系统组
  都使用该写法，属第一方实现惯例而非使用方误用；配套的 `EntityQueryCache<T>.All`
  （泛型静态字段初始化器）是同一缺陷的第二个入口。

### Added

- **`World.EnsureComponentTypesRegistered()`（public static）**：幂等入口，确保所有
  `IComponent` 类型已注册并 `Seal()`。`World` 构造、`SystemTicker.Register<T>()` /
  `Register(Type)` / `ApplyProfile` 都会在构造系统之前调用它；不经由 `SystemTicker` 构造系统的
  宿主（编辑器工具、不建 World 的纯逻辑单测）可自行调用。

### Changed

- **注册与 `Seal()` 的实际时机前移**到「首次 `Register` / `ApplyProfile` / `EntityQueryCache<T>`
  静态访问 / `World` 构造」，四者取最早。
  组件 `TypeId` 的分配顺序不变 —— 仍由首次触发的那一次全程序集扫描固定（前提是该时刻的程序集
  集合与原先一致）。
  **约束**：`Seal()` 之后加载的程序集，其组件类型不会再被注册；若宿主在
  `Register` 之后才 `Assembly.Load` 补丁程序集，需在此之前自行调用
  `World.EnsureComponentTypesRegistered()` 之外的加载顺序保证，或把装配顺序调整为「先加载程序集，
  再注册系统」。
- **诊断文本**：`ComponentTypeRegistry` 的未注册异常与 `Seal` 后注册异常补上注册入口的指路，
  并修正了原先「the assembly ... is loaded before the World is created」这一误导性表述。
- **README 生命周期图**（中/英 §13.3）补上「`Register` 时刻已构造系统、已触发组件注册」，
  原先图中 `Register` 只写「加入待注册列表」，与实现不符 —— 这正是该缺陷难以被使用者预判的原因。

### Notes

- 配套修复见 `Ember.Core` 2.1.1、`Ember.Collision` 0.3.2、`Ember.Navigation` 0.2.2：
  四个包内 12 个系统把 `EntityQuery` 从字段初始化器移入 `OnCreate()`。
  即使本框架修复到位，任何「在 World 之前构造系统」的路径也不该依赖全局副作用，
  故两侧都要改。

## [1.11.0] — Buffer 批量长度设置

### Added
- **`World.ResizeBuffer<T>(handle, length)`**：把 World 托管 buffer 的逻辑长度一次性设为指定值，按需按 2 的幂扩容，增长区已清零；缩短保留前缀数据。替代「逐元素 `AddBufferElement` 循环撑长度」，百万级元素的大 buffer 填充从 O(n) 次调用降为一次调用 + 一次 span 写入。扩容会搬移 range 地址，必须在调度任何 Job 之前调用（与 `EnsureCapacity` 同一规则）。

### Perf
- **`SpatialTreeView` / `CollisionWorldView` 扩容路径**：两处「循环 Add 默认值撑长度」改为单次 `ResizeBuffer`，消除逐元素的 `GetRange` + `EnsureRangeCapacity` + 回写开销。

## [1.10.1] — 随机访问热路径优化

### Performance
- **BufferStore 按类型直索引**：`GetBuffer` / `AddBufferElement` / `RemoveBufferElementAtSwapBack` / `SetBufferElement` / `GetBufferLength` 等独立缓冲区 API 的每次调用不再经过 `Dictionary<Type, …>` 查找；每种元素类型在进程内分配递增 ID，World 内以数组直索引返回已缓存的 `BufferStore<T>`。
- **实体缓冲区元素少一次字典查找**：`AddBufferElement(Entity, T)` / `GetBufferElement` / `RemoveBufferElementAt` / `GetBufferElementCount` / `ClearBufferElements` 的存储叶子由“按实体再索引的字典”改为单 `List<T>` 包装，每次调用减少一次冗余哈希查找，并消除实体销毁后的孤儿条目；组件类型 ID 改用静态泛型缓存。
- **`TryGetComponent(int, out T)` 单遍校验**：合并原先 `HasComponent` + `GetComponentFast` 的双重校验链，每次调用只读取一次实体记录、一次 Archetype 和一次 Chunk。
- **Singleton 查找提速**：`TryGetSingleton` / `GetSingleton` 使用静态缓存的类型 ID 并内联实体存活校验，去掉每次调用的注册表字典查找与重复释放检查。
- 公共 API 签名与行为保持不变；以上均为内部实现优化。

## [1.10.0] — 模板批量实例化

### Added
- **零结果数组分配的模板批量 API**：新增 `World.Instantiate(string templateName, Span<Entity> roots)`，一次预检实体上限、Singleton 与 Chunk 预算，按最终 Archetype 预留所有行，并把根实体写入调用方复用的 Span。
- **模板实例化 Profiler Marker**：新增 `Ember.World.InstantiateBatch`，用于在 Unity Profiler 中独立观察批量模板创建成本。

### Changed
- **模板计划预编译**：注册时递归冻结完整模板树并缓存 preorder plan；子实体直接创建到包含 `ParentComponent` 的最终 Archetype，避免逐实体二次迁移。
- **EntityRecord 默认容量调整为 512**：将常见 240 实体突发跨过旧 256 阈值时的托管数组扩容移到 World 初始化阶段。
- **逐根完整通知**：每棵模板树完成默认值和层级初始化后再发送 created 回调；回调期间禁止结构变更，避免消费批量预留或破坏后续 root。

### Fixed
- **批量初始化失败回滚**：默认值、层级或 row 发布失败时，逆序回滚当前未通知 root，撤销 singleton、hierarchy、chunk row、record 和复用 index；rollback 失败会保留完整聚合异常。
- **注册失败不再冻结模板**：先成功编译模板 plan，再冻结并登记；可恢复的编译失败后模板仍可修改。

## [1.9.3] — 组件窗口布局修复

### Fixed
- **ComponentTypesWindow 详情遮挡列表**：改为左右分栏布局，左侧固定宽度的组件列表独立滚动，右侧选中组件详情独立滚动，避免详情块挤压或遮挡列表。

## [1.9.2] — 移除 MCP 系统依赖图 HTML 导出

### Removed
- **移除 MCP `export_system_graph` 命令与 HTML 导出**：删除 `EmberBridgeCommands.Handle_export_system_graph`、`BuildSystemGraphHtml` 及 `ECSManager.GetDependencyGraphDebugView(int tickerIndex)`；`SystemsWindow` 不再显示 "Export Graph HTML" 按钮。

## [1.9.1] — MCP 版本同步

### Fixed
- **MCP capabilities 版本不同步**：`capabilities` 返回的 `version` 改为读取 `EmberBridge.PackageVersion`，避免与包版本不一致。

## [1.9.0] — Entity 调试 UI 增强

### Added
- **EntitiesWindow**：可浏览所有实体，按组件过滤，分页显示；支持配置显示列（Entity、Archetype、Chunk、Row、ArchFill、ChunkFill、Bytes、Systems）。
- **EntityInspectorWindow**：单个 Entity 详情窗口，采用标签页式 Section 容器。
- **组件数据展开**：组件字段值、Buffer 元素列表以可折叠列表形式展示。
- **位置与内存信息**：显示 Entity 所在 Archetype、Chunk、Row、Archetype 填充率、Chunk 填充率、Entity 占用字节数以及 Placed 状态。
- **系统访问信息**：显示静态匹配到该 Entity 的系统数量与列表。
- **EntityDebugInfoProvider**：统一提供 Entity 位置、字节估算、系统匹配、Buffer 元素等调试数据。

## [1.8.0] — 可配置 Chunk 池与 ECB 批量回放

### Added
- **每个 Archetype 的空闲 Chunk 池大小可配置**：新增 `World.MaxPooledChunksPerArchetype` 属性，可限制每个 Archetype 保留的空闲 Chunk 数量；默认值为 8，设为 0 可完全禁用池化。
- **Chunk 池诊断接口**：新增 `World.PooledChunkCount` 只读属性与 `World.TrimExcess()` 方法，用于监控和立即释放所有 Archetype 的空闲 Chunk。
- **ECB 批量回放模式**：`EntityCommandBuffer` 新增内部 `BurstBatch` 回放路径，当命令数达到阈值时自动将相同类型的 Add/Remove/Destroy/Create 操作分批合并执行，提升高频结构变更场景的回放吞吐量。

### Changed
- **AppendChunk 优先复用池化 Chunk**：创建新 Chunk 前先尝试从 `m_EmptyChunkPool` 取出已有 Chunk，减少 Native 内存分配。
- **EnsureFreeRows 支持失败回滚**：批量迁移预分配 Chunk 时若发生异常，会恢复原始的 Chunk 列表、池数量和 first-non-full 索引。

## [1.7.0] — System Graph Visualization & Performance Hotspots

### Added
- **Editor-only system dependency graph visualization**: Added `Ember.Diagnostics.Core` shared assembly with `SystemGraphReport`, `SystemGraphBuilder`, and `SystemGraphSvgRenderer` for pure .NET graph building and self-contained HTML/SVG rendering.
- **`Profiler.Attach(ECSManager)` API**: Editor-only opt-in that attaches `EmberDiagnosticsService` and caches system dependency graph snapshots at 1-second intervals.
- **Enhanced `get_dependency_graph` MCP command**: Now returns `systems`, `edges`, and `systemCount`/`edgeCount` while preserving legacy `layers` output; supports optional `includeMetrics`.
- **New `export_system_graph` MCP command**: Exports a self-contained HTML file with inline SVG dependency graph and JavaScript tooltips to `Application.temporaryCachePath/EmberGraphs/` or an explicit `outputPath`.
- **Systems Window performance hotspot coloring**: Graph nodes are tinted by average tick time (≥2ms red, ≥1ms orange, ≥0.5ms yellow) alongside existing access-validation colors.
- **Systems Window "Export Graph HTML" button**: One-click export from the Editor window with Finder reveal.

## [1.6.4] — ArchetypeIndex All 查询修复

### Fixed
- **ArchetypeIndex All 查询假阳性**：当 `EntityQuery.All` 中某个必需组件尚未出现在任何 Archetype 中，且该组件不是遍历到的第一个组件时，`ArchetypeIndex.Query` 现在会清空结果并返回空匹配，避免保留前置组件的部分交集。
- **QueryCache 错误缓存防护**：新增回归测试覆盖缺失组件位于 `All` 首位、中间、末尾、`All + Any + None` 组合，以及 `QueryCache.Rebuild` 不缓存不完整查询结果。

## [1.6.3] — MCP 安全序列化修复

### Fixed
- **MCP singleton 字段序列化递归崩溃**：`get_singleton` / `get_singletons(includeFields=true)` 现在通过安全 serializer 输出字段，包含最大递归深度、引用循环保护和字段读取异常摘要，避免 Native 容器或复杂引用图导致 Unity 主线程栈溢出。
- **Unity Native 容器摘要输出**：`NativeArray<>`、`NativeList<>`、`NativeParallel*` 等 `Unity.Collections` 容器不再被反射深展开，只输出类型、`isCreated`、`length`、`capacity` 等可安全读取的摘要字段。

### Changed
- **`get_singletons` 默认不展开字段**：默认 `includeFields=false`，需要读取字段时必须显式传 `includeFields=true`。高风险运行时状态建议优先使用专门命令，例如 `get_buffer`。

## [1.6.2] — 稳健性强化与并行热路径优化

### Perf
- **TickParallelLayer 热路径合并**：并行层 schedule 与 cleanup 段的 `BeginSystemExecution`/`EndSystemExecution` 调用从每系统每帧 4 次减为 2 次，消除冗余的 system 上下文包裹。
- **ComponentPackColumnCache 缓存统一**：移除 `EnsureColumn` 的 stale-count 快速路径，始终以 `chunk.Count` 保活。

### Fixed
- **Chunk.GetReadOnlyColumn 丢失内联**：恢复 `[MethodImpl(MethodImplOptions.AggressiveInlining)]`。
- **SystemTicker.Tick 已释放 world 抛异常**：`world.IsDisposed` 从静默 `return` 改为 `ObjectDisposedException`，避免已释放 world 继续被 tick 的隐藏错误。

### Changed
- **ComponentMask.Clone**：新增深拷贝方法，Archetype/DeferredCreate/FlushDeferredCreates/BatchMigration 等字典键位置统一使用 Clone 保护。
- **Chunk 原生指针安全守卫**：`PointerViewSafetyState` generation 追踪，Chunk 释放/重置时递增，`ChunkColumn<T>`/`ReadOnlyChunkColumn<T>` 访问时校验，防止 Dangling pointer。
- **ECB 回放重入保护**：`World.Playback` 增加 `m_PlaybackDepth` 计数器 + 异常报嵌套；`CreateCommandBuffer` 也检查重入。
- **ECSManager.Tick 前置校验**：增加 World null / disposed / tickerIndex 越界三重检查。
- **DependencyGraph 无声明 barrier**：移除全 undeclared 单层 fast path，未声明系统现通过 `IsBarrier` 统一处理，未声明的 JobSystem 之间不再误放在同一并行层。

### Added
- **BufferSpan 过期防护测试**：Buffer 增长/清空/销毁后 span 访问抛出 `InvalidOperationException`。
- **ComponentMask.Clone 测试**：独立拷贝测试 + 内联仅读拷贝 + 空掩码拷贝。
- **DependencyGraph 边界测试**：未声明系统独占层 + barrier 打断声明系统层拆分。
- **SystemProfile.ExpandGroup 测试**：叶子展开/嵌套展开/空组/重复忽略/与 InsertBefore 组合。

## [1.6.1] — 修复并行层 JobHandle 安全句柄回归

### Fixed
- **并行层 JobHandle 合并安全句柄缺失**：`TickParallelLayer` 在 1.6.0 中使用 `NativeArrayUnsafeUtility.ConvertExistingDataToNativeArray` 收集 JobHandle 后一次性合并，但该数组缺少有效的 `AtomicSafetyHandle`，在 Unity 2022.3 + Burst 运行时触发 `AtomicSafetyHandle.CheckReadAndThrow` 失败。现改为使用 `Allocator.Temp` 分配真正的 `NativeArray<JobHandle>`，确保 `JobHandle.CombineDependencies` 拥有合法 safety handle，并立即 dispose。

## [1.6.0] — 稳健性与高性能优化

### Added
- **SystemProfile group 展开**：新增 `SystemProfile.ExpandGroup<T>()`，可把 `SystemGroup` 的叶子系统一次性展开到 profile 中，方便在 profile 里对 group 内系统做增删替换。
- **Source Generator 组件诊断**：组件注册生成器现在在编译期报告 `EMBER015`–`EMBER018` 诊断，包括实现多个 kind 接口、未实现 kind 接口、非 unmanaged struct、tag 组件包含实例字段。

### Changed
- **SystemGroup.Configure 过时提示**：`SystemGroup.Configure(SystemTicker)` 标记为 `[Obsolete]`（error: false），为将来改为 abstract 提供迁移期，避免直接破坏现有 group 代码。
- **组件注册错误信息**：`ComponentTypeRegistry.GetInfo` 在未注册或 ID 越界时给出更明确的错误说明，提示检查 kind 接口、Source Generator 生成结果和程序集加载时机。
- **README MCP 示例**：修正包 README 中把 `ember_execute` 命令误写成独立工具名（`ember_get_entity`、`ember_create_entity` 等）的示例，统一为 `ember_execute` 的 `commands` 数组格式。

### Perf
- **TickParallelLayer 批量合并 JobHandle**：并行层把循环内的 `JobHandle.CombineDependencies` 改为收集所有 handle 后一次性合并，减少冗余合并开销。
- **AccessDeclaration 缓存**：`SystemTicker` 在 Init 阶段缓存每个系统的 `ReadMask`/`WriteMask` 等声明，Tick 热路径不再重复 `GetAccessDeclaration`。
- **并行层实体计数缓存**：诊断模式下每 tick 缓存实体计数，避免多个系统重复全量查询。
- **DependencyGraph 层构建 O(n³)→O(n·c)**：使用 `lastReadLayer`/`lastWriteLayer` 数组替代每轮 O(n) 扫描，构建复杂度从 O(n³) 降到 O(n·c)。
- **ComponentTypeInfo 排序缓存**：新增缓存的 `AssemblyName` 和 `FullName` 属性，减少 chunk/列排序时的反射开销。
- **CreateArchetype 单次枚举**：从两次组件 ID 枚举改为一次 `List<ComponentTypeId>` 收集，减少 archetype 创建时的遍历。
- **RecordMask set bits 遍历**：`SystemContext.RecordMask` 改为遍历 mask 的 set bits 而非整个 `ComponentTypeRegistry.Count`。
- **EntityQuery 强哈希**：`GetHashCode` 改为与 `EntityQueryKey` 一致的质数混合算法，降低查询缓存冲突。
- **GetChunks 跳过冗余校验**：缓存未命中路径移除重复的 `query.Matches` 校验。

### Fixed
- **ECB 播放异常安全**：`SystemContext.EndTick` 在 ECB 播放失败时 dispose 旧 buffer 并创建新 buffer，避免残留不可播放命令。
- **ECB temp-entity 索引溢出**：`EntityCommandBuffer.CreateEntity` 在 `m_NextTempIndex == int.MinValue` 时抛明确异常。
- **并行层 cleanup 独立 playback**：`TickParallelLayer` cleanup 段的 `playbackDeferredChanges` 仅在成功进入 system 上下文且无并行错误时回放，避免失败路径下残留 ECB 被错误播放。
- **FlushDeferredCreates 结构变更阻断**：`World.Query.cs` 在 `FlushDeferredCreates` 开头调用 `m_Safety.BeforeStructuralChange()`，确保结构变更安全。
- **WorldSafety 并行层嵌套防护**：`BeginParallelLayer` 增加 `m_InParallelLayer` 嵌套检查，防止并行层嵌套进入。

## [1.5.0] — Burst Job 编译策略

### Added
- **生成式 Burst 调度入口**：Source Generator 为可访问的具体 `JobSystem<TJob>` 生成非泛型 `IJobParallelFor` 和直接调度方法。运行时只在系统初始化时解析并缓存强类型 delegate，稳定 Tick 路径不使用反射且不产生 managed allocation。
- **Job 编译策略**：新增 `EmberJobCompilationAttribute` 与 `Auto`、`Managed`、`Burst`、`BurstHotUpdate` 四种模式，可在程序集、系统基类或具体系统上选择 Unity Jobs/Burst 路径。
- **HybridCLR 策略**：AOT 系统可使用普通 Burst；标准热更新程序集可显式使用 `Managed`；支持热更新 Burst 的 HybridCLR 版本可使用带版本盐的 `BurstHotUpdate`，同程序集源码变化会自动改变生成入口。

### Changed
- **可选 Burst 依赖**：`Ember.dll` 不直接引用 `Unity.Burst`。包含 Ember JobSystem 的消费程序集需要在 asmdef 中直接引用 `Unity.Burst` 才会生成 Burst 入口；`Auto` 在缺少引用时保留兼容的泛型 Unity Jobs 路径。
- **稳定列槽顺序**：运行时和生成器统一按程序集名与组件 metadata name 排序非 tag 组件列，避免跨程序集组件访问槽漂移。

### Fixed
- **显式策略不静默降级**：`Burst` / `BurstHotUpdate` 无法生成或解析调度入口时在编译或系统初始化阶段给出明确错误；具体泛型系统、不可访问类型和缺失 Burst 引用均有对应诊断。
- **调度调用限定**：生成代码通过完全限定的 `Unity.Jobs.IJobParallelForExtensions.Schedule` 调度，避免消费程序集中的同名扩展方法劫持执行路径。

## [1.4.1] — Unity Bridge PlayMode 自动恢复

### Fixed
- **Unity Bridge 手动启动恢复**：手动启动 Ember MCP Bridge 后会持久化“保持运行”意图。停止或重启 PlayMode 触发 Bridge 暂停后，只要用户没有手动 Stop，进入稳定 Play/Edit 状态时会自动重新启动，避免每次 PlayMode 切换后都需要手动启动 Server。

## [1.4.0] — MCP 窗口与项目级 Skills

### Added
- **项目级 Skills 安装目标**：Ember MCP 窗口的 `Skills` 区域新增 AI 工具下拉选择，支持按项目安装到 Codex `.agents/skills`、Claude Code `.claude/skills` 和 OpenCode `.opencode/skills`。

### Changed
- **MCP 窗口收口**：移除 `Client Setup` 区块，不再通过 Unity 窗口写入 AI 客户端配置。AI 客户端继续使用全局 `ember-mcp stdio` 配置，Unity 窗口只负责 Bridge 状态、Skills 安装、Server 信息和请求日志。
- **Skill 文档同步**：更新已安装的 Ember Skills 和窗口内嵌 Skills 内容，修正 `AccessBuilder` 单泛型链式写法、`ChunkJobMeta` slot 获取方式、`ComponentMask` mutable struct 语义和发布验收说明。

## [1.3.0] — 全局 MCP Server 与实例发现

### Added
- **Ember.Mcp.Server 全局 .NET tool**：MCP Server 现在可作为 `Ember.Mcp.Server` NuGet global tool 发布和安装，AI 客户端默认通过 `ember-mcp stdio` 启动，不再绑定每个 Unity 项目的 `Tools~/Ember.Mcp.Server.dll` 路径。
- **桥接实例发现**：新增 `ember_instances` 工具和 `ember-mcp list-instances` CLI，用于列出当前可用的 Unity Ember Bridge 实例、项目路径、`projectHash`、端口和状态。
- **多项目定向连接**：`ember_execute` 支持可选 `projectRoot` / `projectHash` 参数；多个 Unity 项目同时打开且未指定目标时会返回清晰的歧义错误，避免误连。
- **NuGet Trusted Publishing**：新增 GitHub Actions OIDC 发布 workflow，公开 NuGet 发布不再依赖长期 API key。

### Changed
- **MCP 客户端配置**：Unity MCP 窗口现在写入用户级 `~/.codex/config.toml`，配置内容为 `command = "ember-mcp"`、`args = ["stdio"]`；旧的项目级 DLL 配置会被迁移为全局工具配置。
- **Skill 安装路径**：Ember 技能改为安装到用户级 `~/.codex/skills` 和 `~/.claude/skills`，避免每个项目重复安装。

## [1.2.0] — SystemProfile 系统组合 API

### Added
- **SystemProfile**：新增可复用、可复制的系统清单 API，支持 `Add`、`Remove`、`InsertBefore`、`InsertAfter` 和 `Replace`，适合在基础玩法 profile 上派生测试/变体配置。
- **SystemTicker.ApplyProfile**：新增 profile 应用入口，先完整构造 profile 内系统，再一次性注册到 ticker，避免构造失败后留下部分注册状态。
- **SystemTicker.Register(Type)**：新增运行时类型注册入口，供 Editor、工具链和动态配置使用；普通玩家代码仍优先使用 `Register<T>()`，IL2CPP stripping 场景需由消费工程保留目标系统构造函数。

### Changed
- **SystemProfile / SystemGroup 分工**：`SystemGroup` 继续用于代码内固定组合和嵌套展开；`SystemProfile` 用于可复制、可增删替换的系统清单，不支持直接包含 `SystemGroup`，需要先展开为叶子系统。

## [1.1.2] — SystemTicker 并行热路径优化

### Perf
- **TickParallelLayer 安全调用短路**：`GetAccessDeclaration` + 4 out 参数 + mask 版 `BeginTick` 在 `EMBER_ENABLE_SAFETY_CHECKS` 关闭时不再走无用的类型声明查询与赋值，每系统每帧省 1 次 is-cast + 4 个 ComponentMask 拷贝。
- **TickSystemAt 热路径精简**：串行系统每帧不再走 `GetAccessDeclaration`（`#if EMBER_SAFETY_CHECKS` 关闭时仅用简单重载），减少 InteractionBuild 等串行系统框架端的声明查询开销。

### Fixed
- **BeginSystemExecution / BeginTick 异常泄漏**：`worldSystemEntered` 在 `context.BeginTick` 失败时未置 true 导致 finally 跳过 EndSystemExecution 残留系统上下文。修复后 WorldSafety 不再被污染。

## [1.1.1] — Row/Pair 访问缓存与稳定性修复

### Changed
- **QueryRow / ChunkRowRef 热路径**：逐 row 读写不再重复走 `Chunk.GetComponent<T>()` 的 layout offset 查询，改为复用 `CompiledQueryCore` 共享的列缓存。
- **SystemChunk 列访问缓存**：`SystemChunk.Read/Write<T>` 复用 query 级列缓存，减少系统 chunk 遍历中的重复 offset/base pointer 解析。

### Fixed
- **缓存列访问 disposed guard**：列缓存命中后仍会检查 chunk 是否已释放，避免逃逸的 row/ref 在 World dispose 后绕过稳定性检查并触碰旧 native pointer。

## [1.1.0] — 热路径与诊断采样优化

### Added
- **perf_summary trackingMode**：`perf_summary` 新增 `trackingMode="total"`，只采样总 Tick 墙钟耗时，不打开系统级 diagnostics；默认 `trackingMode="systems"` 保持原有系统耗时分解。
- **ECSManager.TickerCount**：公开只读 ticker 数量，供工具和诊断路径在不创建调试视图的情况下验证 ticker 范围。

### Changed
- **DependencyGraph ready-set 分层**：依赖图按 ready-set 方式构建并行层，允许后置但无依赖的系统进入更早层，同时保留未声明系统和结构变化系统的 barrier 语义。
- **MCP Bridge 诊断开关**：MCP Bridge 启动/停止不再增减 `DebugWindowRefCount`，避免仅连接工具就打开 SystemTicker 采样。
- **ComponentPack 行访问热路径**：`PackReadContext` / `PackWriteContext` 不再在每次行读写时构造 `ColumnAccessor<T>`，列缓存直接按 `ComponentTypeCache<T>.TypeId` 缓存 chunk 指针与 stride。

## [1.0.1] — Chunk Job Tag 查询修复

### Fixed
- **Chunk job tag 查询**：`ITagComponent` 继续参与 `QueryMask`/依赖声明，但不再生成 `ChunkMeta` 数据访问器，也不会进入 `ChunkJobScheduler` 的数据列列表，修复包含 tag 的 JobSystem 因 tag offset = -1 抛错的问题。

## [1.0.0] — 核心热路径与稳健性硬化

### Added
- **ComponentPack**：新增 descriptor 驱动的 pack/build/writeback API，用于按 chunk 打包组件列到连续数组并批量写回。
- **只读/可写访问原语**：新增 `ReadOnlyComponentLookup<T>`、`WritableComponentLookup<T>`、`ReadOnlyChunkColumn<T>` 和 `SystemContext.Read/Write` 访问模型。
- **批量结构变化**：`AddComponentBatch` / `RemoveComponentBatch` 按源 archetype/chunk 分组并复用 migration state。
- **Artifact/Consumer/Generator 门禁**：新增公开 API、Profiler/Safety 编译符号、生成器和消费项目构建检查。

### Changed
- **系统 API 收口**：普通系统统一为 `SystemBase`；旧 `SimpleSystem`、`DeclaredSystem`、`ChunkSystem`、`EntitySystem` 和旧 `ComponentLookup<T>` 不再作为公开 API。
- **Profiler/Safety 默认关闭**：生产 DLL 默认不编译 profiler marker 和访问校验字符串；需要分析时显式启用 MSBuild 属性。
- **Query/Column 热路径**：`CompiledQuery` 共享 query core，但 read/write mask 独立；列访问与 component lookup 使用 typed accessor，`ArchetypeLayout` 高 ID 查询改为直接索引数组。
- **MCP 命令面**：旧 `query_entities_v2` 全面更名为 `query_entities`。

### Fixed
- **ComponentMask 高 ID Copy-on-Write**：修复 struct 复制后共享 `m_ExtraWords` 导致 base mask 或 dictionary key 被污染的问题。
- **Chunk row 复用清零**：新分配行与 migration 新增列不再读到旧组件数据；migration initializer 避免新增组件 clear 后再覆盖。
- **Deferred destroy 版本安全**：延迟销毁记录完整 `Entity` version，避免误杀同 index 的新实体。
- **Deferred singleton 预检**：批量 deferred create 在放置任何实体前检查 singleton 冲突。
- **SystemTicker 并行生命周期**：并行层完整执行 Begin/Complete/EndParallel/EndTick 顺序，失败系统不再回放部分 deferred changes。
- **BufferStore 长期内存**：销毁 buffer 后 value range 可复用，并暴露碎片率调试信息。
- **Source Generator**：跨语法树/表达式体 `DeclareAccess` 分析稳定，跨程序集组件槽位排序明确。

## [0.12.4] — Source Generator 路径修复

### Fixed
- **移除 Editor/ 下的 Generator 副本**：`Ember.Generator.dll` 仅保留在 `RoslynAnalyzers/` 目录，不再被 Unity 当作 Editor 插件加载。

## [0.12.3] — 生成代码安全性修复

### Fixed
- **ChunkMeta 移除 unsafe**：生成的 ChunkMeta wrapper 不再使用 `unsafe` 指针操作，改为调用 `ChunkJobMeta.Ref<T>()` 实例方法。用户程序集不再需要开启 `allowUnsafeCode`。
- **缺失 .meta 文件**：补充 `Ember.Generator.dll` 和 `OpenUPMSetup.cs` 的 Unity `.meta` 文件。

## [0.12.2] — OpenUPM 安装支持

### Added
- **OpenUPM 包名安装**：支持通过 `com.ember.ecs` 包名直接安装，无需 Git URL。
- **自动配置工具**：新增 `Tools > Ember > Setup OpenUPM Registry` 菜单一键配置 OpenUPM registry。
- **包安装工具**：新增 `Tools > Ember > Install Ember Package` 菜单自动添加依赖。
- **安装脚本**：新增 `Tools~/setup-openupm.sh` 命令行脚本，支持批量配置。

### Fixed
- **Gitee 同步工作流**：修复 GitHub Actions 中缺少 checkout 步骤导致的同步失败。

### Changed
- **安装文档**：README 更新为双模式安装说明（包名安装 + Git URL 安装）。
- **包仓库结构**：移除包仓库中的 `.github` 目录，同步逻辑移至主仓库。

## [0.12.1] — Source Generator 兼容性修复

### Fixed
- **生成代码命名空间限定**：ComponentPack adapter 和 chunk meta 生成代码使用 `global::Ember` 限定核心类型，避免用户工程存在同名类型时解析到错误符号。
- **抽象/泛型 JobSystem 跳过**：Chunk meta generator 不再为 abstract 或开放泛型 JobSystem 生成包装代码，避免无效生成输出。
- **注册表 sealed 幂等性**：`ComponentTypeRegistry` sealed 后允许已注册类型重复返回原 id，避免重复扫描生成注册器时误报新注册错误。

### Perf
- **ChunkJobMeta 访问器内联**：生成的 chunk wrapper 直接内联 offset/stride 访问逻辑，减少热路径上的泛型 helper 调用。

## [0.12.0] — MCP 命令全量覆盖 + Editor 控制

### Added
- **MCP 命令全量覆盖**：从 26 个命令扩展到 54 个，覆盖 Read (15)、Write (9)、Buffer (6)、Diag (8)、System (4)、Editor Control (4)、Hierarchy (4)。AI Agent 可通过 `ember_execute` 执行几乎所有 ECS 和 Editor 操作。
- **Editor 控制命令**：`playmode_control`（进入/退出 Play Mode）、`set_time_scale`、`reload_scene`、`reload_domain`，AI Agent 可控制 Unity Editor 运行状态。
- **层次结构命令**：`create_child_entity`、`attach_child`、`detach_child`、`get_hierarchy`，通过 MCP 管理父子实体关系。
- **场景内省命令**：`get_scene_info`、`get_gameobject_info`、`read_console`，提供 Unity 场景层级和控制台日志访问。
- **SimpleJson.GetRawValue**：提取字段原始 JSON 文本，支持嵌套对象和数组的完整保留。
- **ConvertValue 类型扩展**：枚举类型、自定义 struct 的自动解析，新增 uint/short/ushort/byte/sbyte/ulong 类型支持。

### Fixed
- **Buffer 元素序列化**：`get_buffer` 输出改为 `JsonValue(elem)` 序列化，生成有效 JSON 替代 `ToString()` 可能的非法输出。
- **EmberSafeWriteBatchTool apply 模式**：apply 模式现在正确执行所有操作，而非仅验证。
- **数值解析区域设置**：所有数字解析统一使用 `CultureInfo.InvariantCulture`，修复非英语系统上的解析失败。
- **Editor 控制命令权限**：`playmode_control` 等命令不再要求 Play Mode 前置条件。
- **query_entities_v2 重命名**：旧名称 `query_entities_v2` 统一为 `query_entities`。

### Changed
- **MCP 架构**：从自研 MCP Server 迁移回 self-hosted 方案，保留完整源码控制和调试能力。

### Changed
- **MCP JSON 引擎**：MCP Server 从 `System.Text.Json` 迁移到 `Newtonsoft.Json`（Unity 内置包 `com.unity.nuget.newtonsoft-json@3.2.1`），消除手写 JSON 字段解析代码。
- **package.json**：新增 `com.unity.nuget.newtonsoft-json` 依赖，用户安装包时自动解析。

### Removed
- **TcpBridge 手写解析**：删除 `ParseHandshakeManually`、`ExtractJsonField`、`ExtractJsonInt`、`ExtractJsonBool` 方法（~45 行），Newtonsoft 宽容解析已覆盖所有兜底场景。

---

## [0.11.3] — MCP 连接可靠性

### Fixed
- **MCP 自动重连**：MCP Server 不再只在启动时固定连接一次端口。`ember_execute` 调用前会按当前项目状态文件重新解析端口并确保连接，覆盖 Unity reload、端口变化和初始未连接场景。
- **Reload 状态等待**：Unity Play Mode/domain reload 期间写入 `reloading` 状态，MCP Server 不会绕过状态文件误连旧监听，等待 Bridge 恢复到 `ready` 后再连接。

### Added
- **Bridge v2 状态文件**：`~/.ember/ember-status-{projectHash}.json` 记录 `ready/starting/reloading/port_busy`、`seq`、`lastHeartbeatUnixMs`、协议版本和包版本，方便 Agent 精确诊断连接状态。
- **MCP 连接回归测试**：新增独立 `tests/Mcp` 测试项目，覆盖 status 解析、reloading 等待、首次调用自动连接、断线后下一次调用重连且不重放失败请求。

### Changed
- **端口发现策略**：Unity Bridge 记录上次成功端口并优先复用；失败时再扫描 9090-9099。MCP Server 支持 per-project status、显式 `--project-root` 和端口扫描兜底。
- **发布稳定性**：MCP Server 禁用 apphost 生成，避免 macOS apphost code signing 问题；引用 Ember 时关闭 profiling，避免普通 .NET 环境触发 Unity Profiler ECall。

---

## [0.11.2] — 层次结构对称清理

### Fixed
- **销毁子实体残留**：`DestroyEntity(child)` 时自动从父实体的 `ChildEntity` buffer 中移除引用，不再残留已删除实体的孤儿条目。

---

## [0.11.1] — 实体模板 + 层次结构

### Added
- **实体模板**：`EntityTemplate` 支持 `Add<T>(value)`、`AddTag<T>()`、`AddChild(tag, template)`，注册后通过 `world.Instantiate(name)` 一键创建实体及其子层级。
- **父子层次**：`ParentComponent` + `ChildEntity : IBufferElement` 建立双向引用。`GetChildren`/`GetParent`/`RemoveChild` API。
- **级联销毁**：`DestroyEntity` 时递归销毁所有子实体。
- **孤儿检测**：`ValidateConsistency` 在 DEBUG 下检测 `ParentComponent` 指向不存在的实体。

---

## [0.11.0] — API 精简

### Changed — Breaking
- **System 重命名**：`SystemBase` → `SimpleSystem`，`DeclaredSystemBase` → `DeclaredSystem`。名称直观反映用途：SimpleSystem = 简单串行 + 全局 barrier，DeclaredSystem = 声明访问 + 参与依赖图。

### Added
- **`Chunk.At<T>(index)`**：直接按类型访问组件 ref，无需手算 compIndex。`chunk.At<Position>(i)` 替代 `chunk.Get<Position>(0).At(i)`。

---

## [0.10.11] — MCP 性能诊断

### Added
- **`perf_summary` MCP 命令**：一键性能诊断，采样 N 帧自动排名最慢系统，返回帧级耗时分解和 Top-N 慢系统。支持 `tickerIndex`/`sampleFrames`/`topN` 参数。
- **轻量 PerfCollect**：`EmberEditorGuard.ForcePerfCollect` 标志，MCP 命令临时开启系统计时收集而不需打开 Debug 窗口。
- **性能 Skill 更新**：`ember-perf-optimize` 诊断工作流加入 `perf_summary` 作为首选入口。

---

## [0.10.10] — 热路径性能修复

### Fixed
- **Tick 性能回归**：`ValidateConsistency()` 从 `Tick()` 热路径中移除（改为按需调用），消除每 Tick 的 O(N) 遍历和 `HashSet` 分配。

---

## [0.10.9] — 资源边界保护

### Added
- **实体上限**：`World.MaxEntities`（默认 1,000,000），`CreateEntity` 触达上限时抛出 `InvalidOperationException`，避免无限制创建导致 OOM。
- **Chunk 上限**：`World.MaxTotalChunks`（默认 20,000），新 Chunk 分配时检查，保护 Native 内存不被耗尽。
- **活跃实体计数**：`World.AliveEntityCount` 实时追踪当前 alive 实体数量。

---

## [0.10.8] — ECB 健壮性

### Fixed
- **ECB Dispose 安全**：6 个公共方法添加 `ThrowIfDisposed()` 守卫，Dispose 后调用不再访问已释放 NativeList，改为 `ObjectDisposedException`。
- **ECB SetComponent 实体校验**：回放 `SetComponent` 命令前检查实体存活状态，避免对已销毁实体的 hard crash。
- **ECB 临时实体跨缓冲区分辨**：未解析的临时 ID 在 DEBUG 下 `LogWarning`，帮助诊断 ECB 间实体引用错误。

---

## [0.10.7] — 结构变更异常安全

### Fixed
- **批处理预分配**：`AddComponentBatch`/`RemoveComponentBatch` 迁移实体前先确保所有目标 Chunk slot 存在，避免中途分配失败导致部分实体已迁移的不一致状态。

### Added
- **一致性反向校验**：`ValidateConsistency` 增加 Chunk→Record 回指验证，检测双重放置和过时 Record 的 EntityRecord→Archetype→Chunk 三方不一致。
- **结构变更测试**：8 个单元测试覆盖一致性验证、批处理边界、守卫顺序。

---

## [0.10.6] — 崩溃防护补充

### Fixed
- **遗漏的 ThrowIfDisposed 守卫**：`World.Exists`、5 个 BufferElement 方法、4 个 UNITY_EDITOR Buffer 内省方法添加守卫。
- **Dispose 顺序**：`m_Disposed = true` 移至 finally 块，确保异常路径也正确标记。`DisposeEcsCore` 同样移入 finally。
- **SystemTicker 入口保护**：`Tick()` 和 `TickSerialFlat()` 增加 `world.IsDisposed` 早期返回。

### Changed
- **DestroyEntity 内部拆分**：`DestroyEntity` 公开方法调用 `ThrowIfDisposed` 后委托给 `DestroyEntityInternal`，World.Dispose 中直接走内部路径避免重复检查。

---

## [0.10.5] — 崩溃防护加固

### Fixed
- **World Dispose 后操作崩溃**：32 个公共 API 入口添加 `ThrowIfDisposed()` 守卫，Dispose 后调用不再抛 `NullReferenceException`，改为明确的 `ObjectDisposedException`。
- **Dispose 幂等**：重复调用 `World.Dispose()` 不再抛异常。

### Added
- **`World.IsDisposed`**：查询 World 是否已释放。
- **内部一致性自检**：`World.ValidateConsistency()` 在 DEBUG 模式下自动校验 EntityRecord → Archetype → Chunk 三方一致性，提前发现内部状态损坏。
- **崩溃场景测试**：24 个单元测试覆盖 Dispose 后 API 调用、无效 Entity、Batch null 参数等边界条件。

---

## [0.10.4] — 安装文档

### Added
- **Unity 安装说明**：README 新增安装章节

---

## [0.10.3] — Chunk 池化 + GC 热路径消除

### Fixed
- **TypeIdEnumerator off-by-one**：`MoveNext()` 未在移出 set bit 后递增 `m_BitPos`，导致同一 word 内首个 bit 之后的所有 bit 偏移 -1，Archetype 创建丢失组件类型。
- **ECB Allocator.Temp→Persistent**：ECB 池化后 `Clear()` 跨帧复用，但 `Allocator.Temp` 每帧释放，导致 use-after-free。修复：默认 `Allocator.Persistent` + `DisposeECB()` 正确清理。
- **Tag GetComponent 错误**：`Chunk.GetComponent<T>()` 对 Tag 组件抛出 "cannot get data for tag" 异常。修复：合并到 `offset<0` 分支，Editor 和 Release 均正确处理。
- **Tag SetComponent 兼容**：业务代码对 Tag 调用 `SetComponent<T>()` 导致异常。修复：检测 `ComponentKind.Tag`，已有 Tag → no-op，缺少 Tag → `AddComponentAt` 自动添加。

### Added
- **archetype_layout_report MCP 命令**：布局分析、浪费检测、组件拆分分析。返回 topByEntities、topByWaste、emptyChunks、componentSplitAnalysis、summary。
- **Profiling 运行时开关**：`EmberProfiler.Enabled` 静态开关，MCP 窗口一键开启/关闭 ProfilerMarker，无需重新编译。
- **EMBER_ENABLE_PROFILING 条件编译**：csproj 默认 `EMBER_ENABLE_PROFILING` 启用，可通过 `-p:EmberEnableProfiling=false` 关闭。单元测试默认关闭。

### Perf
- **4 项 CPU 吞吐优化**：扩展内联索引 512 槽（减少 Dictionary 查找）、GetChunks 缓存命中跳过 O(N) 重验证、De Bruijn TZ 表替代 BitOperations、Tag check guard 跳过无数据路径。
- **ECB 池化**：`SystemContext` 中 ECB 的 `Clear()` 替代 `Dispose()+null`，消除每帧 ECB 分配。
- **CreateArchetype List 消除**：`CreateArchetype` 和 `GetOrBuildCopyPlan` 中用两遍计数+预分配数组替代 `List<T>`；修复 `ComponentMask.ExtraWords` 共享修改 bug（struct 复制后共享引用）。
- **EmberEditorGuard**：Debug 窗口关闭时跳过所有 Editor 追踪（结构变更计数、访问验证 BitSet），`DebugWindowRefCount` 引用计数。
- **Editor CPU 优化**：`Texture2D` 创建替换为 `GUI.backgroundColor`（零分配）、`MethodInfo` 缓存避免每帧反射、SystemsWindow cached views 300ms 刷新、Repaint 节流 50ms。
- **4 项 GC 修复**：enum-based `ThrowIfEntityIndexNotAlive`（避免字符串插值）、`TryGetComponentRef<T>` 零分配 TryGet、`EntityQueryCache` 预创建常用查询、`GetSetTypes()` 零分配枚举器。
- **per-system result cache**：`GetOrCopyResult` 为每个 system 独立缓存验证结果，消除 system 间互相 invalidate 导致的频繁分配。
- **ValidateAccess 零分配**：`List<string>` 替换为预分配 `string[]` 缓冲区，声明正确时零分配。
- **Chunk 池化**：空 Chunk 不 Dispose 而是进入池（上限 8），`FindOrCreateChunkSlot` 优先从池取，消除 ECB 创建/销毁循环中的 ~4.5KB GC 抖动。
- **CompiledQueryCore List 预分配**：`m_Chunks` 初始容量 0→64，消除 0→4→8→16→32→64 级联扩容中的 ~1KB GC。
- **GetColumnFast 快速路径**：内部热路径（`ComponentPackColumnCache`、`ApplyDeferredComponentWrites`）使用无 Profiling 标记的 `GetColumnFast<T>()`，减少 96B 微分配。

### Perf
- **组件类型名缓存**：`ValidateAccess` 循环中每帧调用 `Type.Name` 产生 ~12.5KB GC。修复：`Init()` 时一次性缓存到 `m_CachedTypeNames[]`，热路径直接索引访问（零分配）。

## [0.10.1] — ValidateAccess GC 分配修复

### Perf
- **ValidateAccess 零分配**：4 个 `new List<string>()` + 4 个 `.ToArray()` 替换为复用缓存 + `Array.Empty<string>()`。访问声明正确时每帧零分配，消除 ~56 次/帧的 GC 压力。

## [0.10.0] — Access 验证 + 实体命名 + 编辑器代码隔离

### Added
- **Access 运行时验证**：`SystemContext` 自动追踪 Get/Set/Add/Remove 的实际组件访问，tick 结束后对比 DeclareAccess 声明。漏声明（红色）→ Console Warning；过度声明（黄色）→ 限制并行度提示。全部 `#if UNITY_EDITOR` 零运行时开销。
- **Systems Window 验证着色**：Graph 节点按访问一致性染色——🔴 红色 = 漏声明、🟡 黄色 = 过度声明、⚪ 默认 = 一致。鼠标悬停 Tooltip 列出具体差异。选中节点详情面板显示完整验证报告。
- **实体命名**：新增 `EntityName : IDataComponent`（FixedString64Bytes，零 GC）。有名称的实体在 Entities Window / Inspector 中优先显示名称，无则回退 `E(Index, vVersion)`。
- **原型自动命名**：Archetypes Window 显示可读名称（如 `Position+Velocity+…(+3)`），替代 `Arch #0`。

### Changed
- **Editor 代码隔离**：所有运行时中为 Editor 调试增加的代码统一包裹 `#if UNITY_EDITOR`（15 文件，csproj + 14 源文件）。`DefineConstants` 新增 `UNITY_EDITOR`。

### Fixed
- **Systems Window 点击检测**：节点点击改为使用完整节点 Rect，修复"点不中"问题。
- **Marquee 动画卡顿**：OnGUI 末尾添加 Repaint()，滚动不再依赖鼠标移动。
- **节点信息精简**：组件显示改为 `R:3 W:1` + `Entities: 42`（计数替代完整列表），详情面板保留完整信息。

### Other
- **ember-perf-optimize skill**：新增 §2b Access Validation 优化章节——着色规则、Tooltip、Console 警告、优化流程、代码示例。

### Added
- **Graph 独显**：Systems Window 移除 Table 视图，Graph 为唯一展示模式。简化 Toolbar，仅保留 Ticker 下拉。
- **性能数据显示**：Graph 节点上直接展示 Avg ms，超过 1ms 红色高亮。点击节点，详情面板展示 Last Tick / Average / Max / Tick Count 四项性能指标。
- **跑马灯自动滚动**：系统名称超出节点宽度时自动左右往复滚动（40px/s），两端各暂停 1 秒以便阅读。

### Changed
- **Systems Window 精简**：移除 Table 视图、Graph/Table 切换按钮、Lifecycle/Layers 勾选框。净减 83 行。

## [0.8.0] — 依赖图可视化 + MCP 稳定性修复

### Added
- **依赖图视图**：Systems Window 新增 Graph/Table 切换按钮，Graph 视图以分层节点图展示依赖关系。并行层绿色背景、串行层灰色背景，系统节点显示类型和 Read/Write 组件访问列表。箭头标识依赖方向，选中节点底部详情面板展示 Hook、组件访问、层信息。

### Fixed
- **MCP 连接稳定性**：修复 `s_Client.Connected` 在 macOS 不可靠导致的响应静默丢弃、`ListenLoop` 异常未 break 导致 TCP 连接被 finally 关闭、`Execute()` 抛异常而非返回 error JSON 等多个连接重置问题。
- **MCP 安装流程**：修复 `--port` 写死、路径依赖绝对路径、缺少 `runtimeconfig.json` 导致 `dotnet exec` 崩溃、JSON 合并时多出逗号等问题。新增一键 Install/Uninstall、自动路径更新。

---

## [0.7.5] — Skills 一键安装 + 数据流视图优化

### Added
- **Skills 一键安装**：MCP 窗口新增 Skills foldout，一键安装 `ember-perf-optimize`（性能优化）和 `ember-architecture`（架构指南）到项目 `.claude/skills/`，Claude Code 和 Codex 自动发现。`EmberSkillManager` 内嵌完整 SKILL.md 内容为编译时常量，`IsInstalled()` 运行时文件存在性检查。
- **ember-perf-optimize skill**：覆盖 System 类型选择、DeclareAccess 精确度、Job 结构体设计、ChunkJobMeta 访问、Structural Change 优化、NativeArray 生命周期等 8 个优化域。MCP 诊断工作流：world_info → system_status → get_dependency_graph → get_archetypes。
- **ember-architecture skill**：覆盖存储模型（Entity/Component/Archetype/Chunk/SOA）、System 类型体系（SystemBase/DeclaredSystemBase/JobSystem/SystemGroup）、查询管线（ctx.QueryChunks/QueryBuilder/Aspect）、ECB/Buffer/Singleton、DependencyGraph 并行调度、MCP 调试命令速查表。

### Changed
- **数据流视图**：按执行层排序展示（refine: data flow view — display by execution layer order）

---

## [0.7.1] — Editor 窗口列对齐修复 + Entities 界面简化

### Fixed
- **4 个 Editor 窗口列对齐**：`SystemsWindow`/`EntitiesWindow`/`ArchetypesWindow`/`ComponentTypesWindow` 表头与数据行宽度错位。根因：表头在 `ScrollView` 外用 `EditorStyles.toolbar`，数据行在内用 `EditorStyles.helpBox`，滚动条 + 内边距差异导致对齐偏移。修复：表头统一移入 `BeginScrollView`，用 `EditorGUI.DrawRect` + 手动 `Rect` 定位，列宽常量化。

### Changed
- **EntitiesWindow 简化**：移除内联 Components 列，点击 Entity 自动打开 `EntityInspectorWindow` 独立查看组件详情。工具栏 Filter 改用 `EditorStyles.toolbarSearchField`。

---

## [0.7.0] — 开发 Agent 体系 + Editor 工具增强

### Added
- **开发 Agent 体系**：`ember-dev` 主入口 + `ember-code-review`/`ember-perf-check`/`ember-unit-test`/`ember-release` 子 Agent，覆盖代码审查、性能检查、单元测试、发布流程。
- **ComponentInspector 可编辑**：Play Mode 下 int/float/double/bool/long/string 字段直接编辑，`World.SetComponent<T>` 通过反射自动回写。
- **SystemsWindow 计时列**：LastTick(ms)、Avg、Max、TickCount、LastError 列，>1ms 红色高亮。
- **SystemsWindow 并行层视图**：Toggle `DrawParallelLayers` 显示每层系统列表，并行层绿色标识，串行层默认色。
- **Bridge 自动重连**：`EditorApplication.playModeStateChanged` 回调，退出 PlayMode 优雅断连，进入 PlayMode 自动重启。
- **SystemBase 公开接口统一**：`DeclaredSystemBase` 替代 `SystemBase` 作为用户继承入口，`SystemBase` 改为 internal。

### Fixed
- **8 个 Write Command 修复**：struct 副本修复（`AddComponentToMask` 传 ref）、NRE 守卫、`FindWorldMethod` 消除 Entity/int 重载歧义、batch 验证、`remove_component` 加 HasComponent 检查。
- **3 个 JSON/Parsing 修复**：`SimpleJson.IsNumeric()` 全量校验消除 `"10_ECSVsOOP"` 误判、stale ops 清理、`advance_frame deltaTime` GetFloat。
- **4 个 MCP Bridge 稳定性修复**：初始连接失败不退出、渐进重连延迟 70s、Heartbeat BOM 修复、并行层 EndTick 执行顺序。

### Changed
- **EmberBridgeCommands.cs 拆分**：2872 行 monolith → 主文件 2788 行 + `EmberBridgeCommands.Helpers.cs`（93 行），8 个 helper 方法提取为 partial class。
- **CLAUDE.md 更新**：补充并行调度、MCP bridge、开发 workflow 文档。

### Perf
- **并行层零分配计时**：`GetTimestamp()` 替代 `Stopwatch.StartNew()`，消除 per-system tick 分配。

---

## [0.6.0] — 真并行调度 + MCP 同步

### Added
- **ComponentInspector 可编辑**：Play Mode 下 int/float/double/bool/long/string 字段直接编辑，`World.SetComponent<T>` 自动回写。
- **SystemsWindow 计时列**：LastTick(ms)、Avg、Max、TickCount、LastError，>1ms 红色高亮。
- **SystemsWindow 并行层视图**：Toggle 显示每层系统列表，并行层绿色标识，串行层默认色。
- **Agent 体系**：`ember-dev` 主入口 + `ember-code-review`/`ember-perf-check`/`ember-unit-test`/`ember-release`。

### Fixed
- **PlayMode 自动重连**：`EditorApplication.playModeStateChanged` 回调 — 退出 PlayMode/域重载时优雅断连，进入 PlayMode 时自动重启 bridge。不再需要手动 `EmberBridge.Stop(); EmberBridge.Start();`。
- **SimpleJson.BuildJson 数字误判**：`char.IsDigit(v[0])` 导致 `"10_ECSVsOOP"` 输出为非法 JSON `10_ECSVsOOP`。改为 `IsNumeric()` 全量校验。
- **McpTools 命令列表过期**：描述改为分类引用，不再硬编码 26 个旧命令。
- **advance_frame deltaTime**：`GetInt` → `GetFloat`，正确解析 `0.0167`。
- **MCP Server 初始连接失败不退出**：改为重试而非直接 exit。
- **MCP Server domain reload 超时不足**：渐进延迟 70s（5×2s + 12×5s）。
- **并行层 EndSystemExecution 顺序**：移到 `EndParallelLayer` 之前执行。

### Added
- **WorldSafety 并行层**：`BeginParallelJobLayer()`/`EndParallelJobLayer()` 允许多系统同层并发。
- **JobHandle 依赖链**：`JobSystem<TJob>.ScheduleJob` 返回 `JobHandle`，Ticker 收集→`CombineDependencies`→`Complete`。
- **注册顺序定向依赖**：`DependsOn(a,b)` 改为 `hasConflict && a > b`，后注册依赖先注册。
- **QueryMask 拆分**：`GetQueryMask()` 虚拟属性，默认 = AllMask，可重写缩小查询范围。
- **MCP `get_system_info`**：按 tickerIndex+systemName 查系统类型/计时/hooks。
- **MCP `capabilities` 更新**：`supportsParallelism`/`supportsJobSystem`/`supportsDependencyGraph`。
- **MCP `get_dependency_graph` 增强**：每层输出含系统类型（`{name, type}`）。

### Perf
- **systemIndices 字段复用**：`List<int>` 类字段，跨层复用。
- **移除 LINQ**：`layer.Systems.All()` → 手动 for 循环，消除 delegate 分配。
- **移除 `System.Linq`**：`SystemTicker` + `DependencyGraph` 无 LINQ 依赖。

### Changed
- `JobSystemBase.ScheduleJob` 返回值 `void` → `JobHandle`。
- `ChunkJobScheduler.Schedule<T>` 保持兼容（同步 Complete），`ScheduleAsync<T>` 供框架内部。

## [0.5.2] — 性能 + 稳健性扫除

### Perf
- **ComponentMask >256 COW 消除**：`EnsureExtraCapacityForWrite` 容量足够时不再 `CloneExtraForWrite`。
- **DeferredDestroy O(1)**：`List` 线性扫描 → `Dictionary` O(1) 查找。
- **GetDebugView 缓存**：数组只在系统数量变化时重建。

### Fixed
- **12 处裸 `catch {}`** 改为日志：异常不再静默吞。
- **Chunk disposed guard**：`AllocRow`/`RemoveAtSwapBack` 加 `ObjectDisposedException`。
- **Entity version overflow**：`int.MaxValue` wrap 正确重置到 1。
- **FreeEntityIndices cap**：上限 65536，防止无界增长。
- **Error message context**：`ComponentTypeRegistry` 异常加 `max registered` 范围。
- **BufferElement 类型安全**：`Dictionary<Type, object>` → `IBufferElementStore` 泛型接口。

## [0.5.1] — 混合层语义修复 + 零分配加固

### Fixed
- **SystemTicker 混合层**：混入 SystemBase/DeclaredSystemBase 的层整层串行执行，不再跳过非 JobSystem。
- **NativeArray 泄漏**：`ScheduleAsync` + `SystemTicker` 加 try-finally/catch 保护，异常路径不泄漏。

### Added
- **`DeclaredSystemBase`**：串行 System 声明读写访问后参与依赖图，不被当作全局 barrier。
- **`Slot<TComponent>()`**：`JobSystemBase` 提供组件槽位索引查询，用户不再手算 Comp0-3。
- **`MovementChunkMeta.Wrap()`**：Source Generator 编译期生成类型安全 wrapper。
- **ChunkJobMeta overflow**：≤4 固定槽位零开销，>4 透明溢出缓冲（内部指针，用户无感知）。

### Perf
- **预计算 AllComponentTypes[]**：`BuildAccess` 时排序一次，调度时不再每帧 `new List` + registry 扫描。
- **Warning 一次**：overflow warning 改为 static bool，每次 session 只打一次。
- **systemIndices 复用**：`List<int>(8)` 跨层复用。
- **`GetTimestamp()`**：替代 `Stopwatch.StartNew()`，零分配计时。

## [0.5.0] — IJobParallelFor 默认路径 + 零分配调度

### Changed — Breaking
- **`IEmberChunkJob.Execute` 签名变更**：`Execute(Chunk chunk, int)` → `Execute(ChunkJobMeta meta, int)`。ChunkJobMeta 含 BufferPtr、EntityCount、Comp0-3 Offset/Stride，通过 unsafe 指针直接访问组件数据。
- **`JobSystem<TJob>` 替代 `JobSystemBase`**：并行 System 继承 `JobSystem<MoveJob>`（泛型），`CompileJob` 返回具体 struct 类型，`Schedule<T>` 自动走 IJobParallelFor（零 delegate/closure/装箱）。
- **移除 `Parallel.ForEach` 路径**：默认调度改为 `ChunkJobWrapper<T> : IJobParallelFor`，消除托管调度分配。
- **移除 `ExecuteUnsafe`**：不再需要双路径，IJobParallelFor 是唯一默认路径。

## [0.4.1] — GC 零分配 + IJobParallelFor 接入 + MCP 多实例修复

### Fixed — GC
- **Stopwatch.StartNew() → GetTimestamp()**：每 system tick 零分配计时。
- **IEmberChunkJob struct 装箱**：新增 `Schedule<T>()` 泛型重载，struct job 直传不装箱。
- **No-op 双调度**：新增 `HandlesOwnScheduling` 属性，系统自行调度时跳过默认路径。

### Added — 并行
- **IJobParallelFor 接入**：`ScheduleUnsafe<T>` 自动从 `ArchetypeLayout` 提取组件 offset/stride 填入 `ChunkJobMeta`，`ChunkJobWrapper<T> : IJobParallelFor` 包装调度。
- **SystemTicker JobHandle 依赖链**：并行层 `CombineDependencies + Complete` 层边界同步。

### Fixed — MCP
- **多 Unity 实例端口发现**：`SimpleJson.GetString` 同时解析字符串值和整数值；`ScanPorts` 不再空吞异常。
- **Heartbeat BOM**：`WriteHeartbeat` 改为 `new UTF8Encoding(false)`，不再写 BOM。
- **Handshake 容错**：`System.Text.Json` 失败时用 `ParseHandshakeManually` 逐字段提取。
- **TOML RemoveEmberFromConfig**：修复 `\n[` 误匹配 array bracket 导致裸 JSON 残留。
- **activeScene null guard**：handshake 和 ProcessQueue 加空串兜底。

---

## [0.4.0] — 并行化 + MCP v0.4.0

### Added — 并行化
- **EcsSystem 抽象基类**：提取 OnCreate/OnDestroy/生命周期钩子/ECB，SystemBase 和 JobSystemBase 兄弟类共享。
- **JobSystemBase**：声明读写访问 + CompileJob → IEmberChunkJob，框架自动依赖图 + 并行调度。
- **AccessBuilder**：`access.Read<T>().Write<T>()` fluent 声明，框架据此推导依赖图。
- **DependencyGraph**：拓扑分层 + 保守掩码互斥（未声明 = 与所有系统串行）。同层无冲突系统并行。
- **SystemTicker 层调度**：`Tick()` 按 Layer 执行，并行层走 ChunkJobScheduler，串行层走 TickSystemAt。
- **ChunkJobScheduler**：双路径 — `Schedule()`（Parallel.ForEach，默认）+ `ScheduleUnsafe<T>()`（IJobParallelFor + Burst-ready）。
- **SystemTicker 计时环**：per-system 20-tick 环 avg/max，3-entry 错误环，tickCount。

### Added — MCP v0.4.0
- **统一 `ember_execute` 协议**：12 分散工具 → 40 命令入口，一次 TCP 往返批量执行。
- **BufferHandle 内省**：`get_buffer`（entity+fieldPath / singleton+fieldPath）、BufferStore 分布统计。
- **统一 envelope**：`{ok, world, data/error, warnings, truncated, nextCursor}` + 结构化错误码。
- **新增命令**：`capabilities`、`list_worlds`、`component_schema`（isBufferHandle/isEntity/isWritable）、`validate_component_payload`（fieldPath 级错误）、`query_entities_v2`（all/any/none）、`get_entity_full`（BufferHandle 摘要）、`get_singletons`（namesOnly）、`system_status`（avg/max/tickCount/error 环）、`world_snapshot`（snapshotId + 分布）、`snapshot_diff`、`trace_entity`、`query_archetypes`、`safe_write_batch`（默认 dryRun）。
- **World introspection API**：`EnumerateBufferStores()`、`GetBufferInfo()`、`ReadBufferSample()`、`FindBufferOwners()`。

### Fixed
- MCP Server 断线后自动重连（10 次 × 2s），不再致命退出。
- 重连后 warmup ping 防首包超时。
- `ECSManager.Start()` 自动设置 `Active = this`，Dispose 自动清理。
- `get_ecs_status` null manager 守卫。
- `safe_write_batch` ECB create_entity tempIndex 修复 → 直接执行。
- `AccessBuilder` struct 副本修复。

### Changed
- `SystemBase` 移除了 `OnCreate`/`OnDestroy`/钩子 → 迁移到 `EcsSystem`（向后兼容，零改动）。
- `SystemTicker.Register<T>()` 约束从 `SystemBase` 改为 `EcsSystem`。
- `SystemGroup : SystemBase : EcsSystem` 继承链不变。

---

## [0.3.0] — Editor 可视化调试工具

### Added
- **Systems 窗口** (`Window > Ember > Systems`)：Ticker 下拉切换，系统执行顺序列表，生命周期钩子标识（EC/ED/CA/CR），SystemGroup 高亮显示。
- **Entities 窗口** (`Window > Ember > Entities`)：组件名过滤 + 分页（200条/页），实体列表含 Archetype/Components/Placed 列，选中实体下方展开组件值面板。
- **Archetypes 窗口** (`Window > Ember > Archetypes`)：全局填充率条，原型分布列表，Chunk Fill Histogram 直方图，选中原型展开各 Chunk 详情。
- **Component Types 窗口** (`Window > Ember > Component Types`)：组件注册表全览，TypeId/Kind/Size/Alignment 列，搜索过滤，选中显示完整类型信息。
- **Component Inspector**：反射读取 Chunk 原始字节渲染组件 struct 字段，支持 IDataComponent/ITagComponent/IBufferElement 区分显示。
- **DebugView 系统**：`WorldDebugView`、`EntityDebugView`、`ArchetypeDebugView`、`ChunkDebugView`、`SystemTickerDebugView`、`SystemInfoDebugView` — 只读快照 struct，仅在 Editor 窗口打开时构造，关闭 = 零开销。
- **ECSManager.Active**：静态引用，Editor 窗口通过此属性获取运行时的 Manager 实例。
- **ECSManager.GetDebugViews()** / **World.Debug** / **World.GetComponentBoxed()** / **World.GetEntityComponentTypes()**：Debug API 层。

### Changed
- **ECSManager**：新增 `Active` 静态属性和 `GetDebugViews()` 公共方法。
- **SystemTicker**：新增 `GetDebugView(int)` 内部方法。
- **World.Listeners**：`IsOverridden` 从 private 改为 internal static，供 SystemTicker 复用。
- **csproj**：新增 `InternalsVisibleTo("Ember.Editor")`，排除 `Editor/**` 编译。
- **包结构**：新增 `Editor/Ember.Editor.dll` (~20KB) + `Editor/Ember.Editor.asmdef` + `.meta` 文件。

---

## [0.2.1] — API 精简 / 性能优化 / 单元测试

### Added
- **EntityQuery 静态工厂**：`EntityQuery.With<Health, Position>().None<DeadTag>()` 链式构造，0GC struct builder。
- **SystemContext 快捷方法**：`ctx.Get<T>(e)` / `ctx.Set<T>(e,v)` / `ctx.Has<T>(e)` 直接变组件，零开销 wrapper。
- **6 个新 ProfilerMarker**：CreateEntity、DestroyEntity、ChunkColumn.Access、ECB.Playback、FlushDeferredCreates、QueryMatches。
- **NUnit 单元测试项目**：`tests/Unit/`，205 tests，12 个纯 C# 类型全覆盖，`dotnet test` 一键运行。

### Changed
- **移除 ColumnAccessor&lt;T&gt;**：消除每个 column×chunk 的堆分配和冗余 Dictionary 查找，`SystemChunk.Get<T>()` 直通 `Chunk.GetColumn<T>()`（O(1) 数组索引）。
- **ChunkColumn.At() + AggressiveInlining**：保证 JIT 内联指针运算。
- **EMBER003 诊断从 Warning 升级为 Error**。
- **README**：Buffer/BufferElement 区分为两章，EntityQuery 示例更新，ComponentMask With vs WithAdded 警告。

### Fixed
- **ECB 异常时静默丢弃**：系统 OnTick 抛异常后 ECB 始终回放。

---

## [0.2.0] — 生命周期钩子 / DeferredDestroy / ComponentPack Generator / PairQuery

### Added
- **迭代中创建实体**：`SystemContext.CreateEntity()` 允许在 query 遍历中创建实体并立即获取真实 `Entity` 引用，chunk placement 自动延迟到 `foreach` 结束时执行。解决了 ECB 临时 ID 无法存入组件数据的限制。
- **EntityRecord.Placed 标志**：区分已分配但尚未放入 chunk 的实体，所有组件访问方法对 pending 实体返回明确错误。
- **ComponentPackAdapterGenerator**：编译期自动生成 `IComponentPackAdapter<T>.Describe()`，通过 Roslyn SemanticModel 分析 Read/Write 方法体中的 `ctx.Read<T>()` / `ctx.Write<T>()` 调用，消除手写 Describe() 与代码不一致的风险。与 `ComponentRegistrationGenerator` 同 DLL，支持 HybridCLR。
- **Entity/Component 生命周期钩子**：`SystemBase` 新增 4 个 `protected virtual` 钩子——`OnEntityCreated`、`OnEntityDestroyed`、`OnComponentAdded`、`OnComponentRemoved`。按需 override，不 override = 零开销。World 维护独立监听者列表，精确投递。
- **DeferredDestroy 自动 flush**：每个系统 Tick 结束后（ECB playback 之前）自动执行延迟销毁实体的真正销毁。之前标记了延迟销毁的实体只在 World.Dispose 全量销毁时才清理。
- **World.cs 拆分**：1615 行拆为 10 个 partial 文件，按 #region 职责分文件，零逻辑改动。
- **结构变更错误信息升级**：修复 `AddComponent<T>` 缺失的 `Placed` 守卫；数字 typeId 替换为组件类型名；Chunk 内部错误加上下文和 "this is a framework bug" 指引。

### Removed
- **Aspect 子系统**：`IAspect`、`AspectRegistry`、`AspectQueryBuilder` 等全部移除。该功能从未被实际使用，查询统一通过 `SystemContext.QueryChunks()` / `EcsAPI.Query()` 完成。
- **SystemBase.CreateQuery / GetQuery / GetChunks**：旧查询声明模式移除。系统内查询统一使用 `SystemContext.QueryChunks()`。
- **SystemTicker.runOnce**：`Register<T>(runOnce: true)` 参数移除。一次性初始化逻辑改用 `OnCreate()` 或系统内标志位。
- **QueryBuilder.Any<T> / None<T> / GetEnumerator()**：`QueryBuilder` 上的 `Any`/`None` 链式方法和隐式 `foreach` 支持移除，简化 API 表面积。
- **文件删除**：`SparseSet<T>`、`ListPool<T>`、`IBufferStore`、`ReadOnlyChunkView` 等从未集成或已被替代的文件移除。
- **World 死代码**：`GetReadOnlyChunkView()`、`TryGetEntityLocation()`、`CollectAliveIndices()`、`EnsureEntityCapacity()` 等无调用者的方法移除。
- **Chunk(NativeArray<int>) 构造函数**：有缺陷且从未使用的重载移除。

### Changed
- **IComponent 不再继承 IDisposable**：组件 struct 不再需要实现 `Dispose()` 方法。
- **SystemBase 精简**：`OnTick(World, float)` 重载移除，唯一入口为 `OnTick(SystemContext ctx)`。通过 `ctx.World` / `ctx.DeltaTime` 访问。
- **IBufferStore → IDisposable**：`BufferStore<T>` 的内部接口简化，`IBufferStore` 移除，直接实现 `IDisposable`。

### Fixed
- **Native 内存泄漏**：修复 `World.Dispose()` 在异常场景下跳过 `DisposeBufferStores()` 和 `DisposeEcsCore()` 导致 Native 容器泄漏的问题。三层防御：`SystemTicker.Dispose` 中每个系统的 `OnDestroy` 独立 try-catch，`ECSManager.Dispose` 以 try-finally 保证 World 必定销毁，`World.Dispose` 以 try-finally 保证 BufferStore 和 Archetype/Chunk 的 Native 内存必定释放。
- **README 章节编号**：多次重构后的编号偏移修复，所有子节编号与父章节对齐。
- **Benchmark 编译**：`StructuralChangeBenchmarks` 中对已删除的 `QueryBuilder.GetEnumerator()` 的 `foreach` 调用修复为 `.AsRows()`。
- **ECB 异常时静默丢弃**：修复系统 `OnTick` 抛异常时 ECB 命令被静默丢弃的问题。ECB（和 DeferredDestroy flush）现在始终在 `EndTick` 中执行，无论系统是否成功完成。

---

## [0.1.0] — 架构统一

### Added
- **ECSManager**：顶层的系统管理器，持有多个整数索引的 `SystemTicker`，由用户决定在 Unity 哪个生命周期驱动（`FixedUpdate` / `Update` / `LateUpdate`）。
- **SystemTicker**：零分配 Tick 循环，按注册顺序保守执行系统，自动回放 ECB。
- **SystemGroup**：系统组合模式，`Configure(SystemTicker)` 展开子系统和嵌套组，注册顺序即执行顺序。
- **SystemContext**：统一的系统查询入口。提供 `QueryChunks<T>()`、`Lookup<T>()`、`Pack<T>()`、`ECB` 等复用缓存。
- **ComponentPack**：将查询结果打包为连续数组进行高频计算，通过 `IComponentPackAdapter<T>` 描述读写映射。
- **IBufferElement**：实体级动态数组组件，实体内可携带多个同类型元素。
- **Source Generator**：编译期自动扫描 `IComponent` 实现生成注册代码（`src/Generator/`）。
- **ArchetypeIndex**：基于 `BitSet` 的组件类型到 archetype 位图索引，加速查询匹配。
- **ComponentTypeRegistry.Seal()**：注册完成后锁定，防止运行时意外注册。
- **EmberProfiler**：Unity ProfilerMarker 插桩支持，通过 `EmberEnableProfiling=true` 编译开关启用。
- **DeferredDestroySet**：O(1) 去重的延迟销毁集合。

### Changed
- **`ECSManager` 替代 `ECSServer`**：系统生命周期管理从单体 Server 改为多 Ticker 架构。
- **`SystemBase` 统一**：`TickSystem`、`ChunkSystem`、`EntitySystem` 三种系统子类型合并为单一 `SystemBase`，全部通过 `OnTick(SystemContext)` 表达。
- **手动注册替代特性标注**：移除所有执行顺序特性，系统通过 `ticker.Register<T>()` 显式注册。

### Removed
- `ECSServer`（由 `ECSManager` 替代）
- `TickSystem` / `ChunkSystem` / `EntitySystem`（统一为 `SystemBase`）
- 系统执行顺序特性及反射调用
- `InitSystem`（由 `SystemBase.OnCreate()` 替代）
- `ChunkReadLease` / `ReadOnlyChunkView`（不再使用的旧线程安全模型）

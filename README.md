# Ember 使用手册

## 安装

### 方式一：通过包名安装（推荐）

1. 打开项目的 `Packages/manifest.json`
2. 添加 OpenUPM registry 和依赖：

```json
{
  "scopedRegistries": [
    {
      "name": "OpenUPM",
      "url": "https://package.openupm.com",
      "scopes": [
        "com.ember.ecs",
        "com.unity.collections",
        "com.unity.mathematics",
        "com.unity.nuget.newtonsoft-json"
      ]
    }
  ],
  "dependencies": {
    "com.ember.ecs": "1.17.0"
  }
}
```

3. 保存文件，Unity 会自动下载并安装

### 方式二：通过 Git URL 安装

1. 打开 `Window > Package Manager`
2. 点击 `+` → `Install package from git URL`
3. 输入以下 URL：

```
https://github.com/NormanYUE/Ember-Framework.git
```

> 依赖项：`com.unity.collections` 2.4.3+、`com.unity.mathematics` 1.3.2+

---

## 目录

1. [快速开始](#1-快速开始)
2. [组件定义与注册](#2-组件定义与注册)
3. [实体操作](#3-实体操作)
4. [系统（System）](#4-系统system)
5. [查询（Query）](#5-查询query)
6. [Buffer 句柄（BufferHandle）](#6-buffer-句柄bufferhandle)
7. [实体动态数组（IBufferElement）](#7-实体动态数组ibufferelement)
8. [单例实体（Singleton）](#8-单例实体singleton)
9. [延迟命令缓冲区（ECB）](#9-延迟命令缓冲区ecb)
10. [延迟销毁](#10-延迟销毁)
11. [系统组合（SystemGroup）](#11-系统组合systemgroup)
12. [性能与诊断](#12-性能与诊断)
13. [架构概览](#13-架构概览)
14. [MCP Server](#14-mcp-server)
15. [确定性随机与变更记录](#15-确定性随机与变更记录)

---

## 1. 快速开始

### 1.1 创建 ECSManager 并注册系统

```csharp
using Ember;

var manager = new ECSManager();
ECSManager.Active = manager; // 让 Editor 调试工具和 MCP 发现此实例

// 创建 Ticker（返回整数索引，热路径零开销）
int fixedIdx = manager.CreateTicker();
int updateIdx = manager.CreateTicker();
int lateIdx = manager.CreateTicker();

// 注册系统到指定 Ticker
manager.GetTicker(fixedIdx).Register<MovementSystem>();
manager.GetTicker(updateIdx).Register<DamageSystem>();
manager.GetTicker(lateIdx).Register<CameraSystem>();
manager.GetTicker(updateIdx).Register<SpawnSystem>();
manager.Start();
```

### 1.2 Unity 中驱动

```csharp
public class BattleBootstrap : MonoBehaviour
{
    private ECSManager m_Manager;
    private int m_FixedIdx, m_UpdateIdx, m_LateIdx;

    void Start()
    {
        m_Manager = new ECSManager();
        ECSManager.Active = m_Manager; // 让 Editor 调试工具和 MCP 发现此实例

        m_FixedIdx = m_Manager.CreateTicker();
        m_UpdateIdx = m_Manager.CreateTicker();
        m_LateIdx = m_Manager.CreateTicker();

        m_Manager.GetTicker(m_FixedIdx).Register<MovementSystem>();
        m_Manager.GetTicker(m_UpdateIdx).Register<DamageSystem>();
        m_Manager.GetTicker(m_LateIdx).Register<CameraSystem>();

        m_Manager.Start();
    }

    void FixedUpdate()
    {
        m_Manager.Tick(m_FixedIdx, Time.fixedDeltaTime);
    }

    void Update()
    {
        m_Manager.Tick(m_UpdateIdx, Time.deltaTime);
    }

    void LateUpdate()
    {
        m_Manager.Tick(m_LateIdx, Time.deltaTime);
    }

    void OnDestroy()
    {
        if (ECSManager.Active == m_Manager)
            ECSManager.Active = null;
        m_Manager.Dispose();
    }
}
```

---

## 2. 组件定义与注册

### 2.1 定义组件

组件必须是 `unmanaged` struct，并且实现且只实现一种组件用途接口：`IDataComponent`、`ITagComponent`、`ISingletonComponent` 或 `IBufferElement`。
可以按业务继续定义子接口，例如 `ICombatStateComponent : IDataComponent`；但同一个组件最终只能归入一个分类分支。

| 接口 | 语义 | 存储 |
|------|------|------|
| `IDataComponent` | 数据组件 | Chunk SOA 列，可读写 |
| `ITagComponent` | 标记组件 | 仅存于 ComponentMask，无数据列，不占内存 |
| `ISingletonComponent` | 单例组件 | 同数据组件，全局唯一实体 |
| `IBufferElement` | 缓冲区元素 | 实体级动态数组，可携带多个同类型元素 |

```csharp
using Ember;

public struct Health : IDataComponent
{
    public float Current;
    public float Max;
}

public struct Position : IDataComponent
{
    public float X;
    public float Y;
    public float Z;
}

public struct DeadTag : ITagComponent
{
    // 标记组件，零字段，不占内存
}
```

### 2.2 注册组件

`ComponentTypeId` 是框架内部自动管理的类型 ID。`ComponentMask` 前 256 个组件使用内联位，超过后自动扩展，用户无需手动定义枚举或关心容量。

**方式一：Source Generator 自动注册（推荐）**

框架内置 Source Generator，编译时自动扫描当前程序集里的 `IComponent` 实现并生成注册代码。
注册时会校验组件分类；`ITagComponent` 必须是零字段 struct。

```csharp
// World 创建时自动调用，无需手动干预
```

`World` 创建时会优先调用已加载程序集里的生成注册代码；没有生成注册代码的程序集会走反射扫描兜底。热更新程序集只要在 `World` 创建前加载，就会被自动注册。

**方式二：手动注册**

```csharp
ComponentTypeRegistry.Register<Health>();   // → ComponentTypeId(1)
ComponentTypeRegistry.Register<Position>(); // → ComponentTypeId(2)
```

注册是幂等的，重复注册同一类型不会报错，返回已分配的 ID。

---

## 3. 实体操作

### 3.1 创建与销毁

```csharp
World world = m_Manager.World;

// 创建空实体
Entity entity = world.CreateEntity();

// 创建带初始组件的实体
var mask = new ComponentMask();
mask.Add<Health>();
mask.Add<Position>();
Entity player = world.CreateEntity(mask);

// 检查实体是否存活
if (world.Exists(player)) { ... }

// 立即销毁
world.DestroyEntity(player);

// 延迟销毁（帧末统一处理，遍历中安全）
world.DestroyEntityDeferred(player.Index);

// 批量创建：一次 archetype 查找 + 一次行预留，结果写入 destination
Entity[] workers = new Entity[1000];
world.CreateEntityBatch(mask, workers.Length, workers);

// 批量销毁：逐实体语义一致；无 buffer/父子/监听器时走快路径
world.DestroyEntityBatch(workers);
```

### 3.2 组件增删改查

```csharp
// 添加组件
world.AddComponent(entity, new Health { Current = 100, Max = 100 });

// 设置组件值
world.SetComponent(entity, new Health { Current = 80, Max = 100 });

// 获取组件引用（可直接修改）
ref var hp = ref world.GetComponent<Health>(entity);
hp.Current -= 10;

// 检查组件
if (world.HasComponent<Health>(entity)) { ... }

// 移除组件
world.RemoveComponent<DeadTag>(entity);

// 批量结构变化：同一批实体加/删同一个组件时优先使用
world.AddComponentBatch(entities, new Health { Current = 100, Max = 100 });
world.RemoveComponentBatch<DeadTag>(entities);
```

已知组件存在时可直接调用 `SetComponent`。存在性不确定时用 `AddOrSetComponent`。Tag 只表示存在性，`TryGetComponentRef<T>` 对 Tag 返回 `false`，请用 `HasComponent<T>` 查询。

反复批量创建和销毁时，可复用实体数组和已有空行。各原型的空块池默认最多保留 8 块。需要回收内存时，在查询和作业结束后调用 `world.TrimExcess()`，释放尾部空块和池内空块。下一次增长可能重新分配存储。

### 3.3 高性能 int 索引访问

在系统遍历中，可直接用 `entityIndex`（Entity.Index）访问，避免 Exists 检查：

```csharp
ref var hp = ref world.GetComponent<Health>(entityIndex);
world.SetComponent<Health>(entityIndex, newHp);

if (world.HasComponent<Health>(entityIndex)) { ... }

bool found = world.TryGetComponent<Health>(entityIndex, out var health);
```

### 3.4 查询实体数量

```csharp
int alive = world.GetAliveCount();
bool alive = world.IsAlive(entityIndex);
Entity entity = world.GetEntity(entityIndex); // index → Entity 句柄
```

### 3.5 模板与批量实例化

注册后的 `EntityTemplate` 会被冻结，并预编译完整子树计划。单个实例继续使用原 API；批量场景应复用调用方数组，避免为返回值分配新数组：

```csharp
var projectileTemplate = new EntityTemplate("Projectile")
    .Add(new Position { X = 0, Y = 0 })
    .Add(new Velocity { X = 0, Y = 12 });

world.RegisterTemplate(projectileTemplate);

Entity projectile = world.Instantiate("Projectile");

var roots = new Entity[240]; // 建议长期复用
world.Instantiate("Projectile", roots.AsSpan());
```

批量 API 会一次性预检实体上限、Singleton 和 Chunk 预算，并按模板树的最终 Archetype 预留行。每棵树完成默认组件与父子层级初始化后才发送 created 回调。批量 created 回调期间禁止创建/销毁实体、增删组件或释放 World；listener 抛异常时当前 root 保留，后续 roots 不创建。

### 3.6 带版本号的实体句柄与判活

`Entity` 是 `(Index, Version)` 两个 `int`，总共 8 字节，可直接放进 `NativeArray<Entity>` / `NativeHashSet<Entity>`。实体销毁时槽位版本自增，索引随后被回收复用 —— 所以**只存 `int` 索引会失去 stale 检测**。

```csharp
// 版本感知判活：槽位被复用时旧句柄自动失效
if (world.IsAlive(handle)) { /* 仍是同一个实体 */ }

// 或一次性拿到当前存活句柄
if (world.TryResolve(handle, out var live))
    world.SetComponent(live, new Health { Value = 10 });
```

`world.IsAlive(int entityIndex)` 保留原有语义（**只看存档位是否被占用，忽略版本**），持有句柄时应改用 `IsAlive(Entity)` 或 `TryResolve`。传 stale 句柄给 `GetComponent` / `SetComponent` 会抛 `InvalidOperationException`，异常消息里带 `Entity(index, vN)`，不会静默命中复用后的新实体。

---

## 4. 系统（System）

### 4.1 系统基类

业务系统可直接继承 `SystemBase`，重写 `OnTick(SystemContext ctx)`。需要为多个 Burst 阶段共用一组列时可用第 4.9 节的 `ChunkPipelineSystem<TChunk>`。

系统通过 `ticker.Register<T>()` 注册到指定 Ticker，由用户决定在 Unity 哪个生命周期驱动。

### 4.2 SystemContext 查询

推荐在 `SystemBase` 中重写 `OnTick(SystemContext ctx)`。`SystemContext` 会复用查询缓存、Chunk 列表和列访问缓存，并自动管理查询遍历 safety guard：

```csharp
using Ember;

public class DamageSystem : SystemBase
{
    protected override void OnTick(SystemContext ctx)
    {
        var query = EntityQuery.With<Health>().None<DeadTag>();

        foreach (var chunk in ctx.QueryChunks(query))
        {
            var health = chunk.Get<Health>();
            for (var i = 0; i < chunk.Count; i++)
            {
                ref var hp = ref health[i];
                hp.Current -= 10 * ctx.DeltaTime;
                if (hp.Current <= 0)
                    ctx.ECB.AddComponent(chunk.EntityAt(i), default(DeadTag));
            }
        }
    }
}
```

### 4.3 列式 Chunk 遍历

```csharp
public class PhysicsSystem : SystemBase
{
    protected override void OnTick(SystemContext ctx)
    {
        foreach (var chunk in ctx.QueryChunks<Position, Velocity>())
        {
            var positions = chunk.Get<Position>();
            var velocities = chunk.Get<Velocity>();

            for (var i = 0; i < chunk.Count; i++)
            {
                positions[i].X += velocities[i].X * ctx.DeltaTime;
                positions[i].Y += velocities[i].Y * ctx.DeltaTime;
            }
        }
    }
}
```

### 4.4 直接 World 访问

通过 `SystemContext` 可直接访问组件，无需经过 `ctx.World`：

```csharp
public class InputSystem : SystemBase
{
    protected override void OnTick(SystemContext ctx)
    {
        var world = ctx.World;
        var dt = ctx.DeltaTime;
        // ctx.Get<T>(entity) / ctx.Set<T>(entity, value) 等同 ctx.World.GetComponent / SetComponent
    }
}
```

`ctx.Get<T>(entity)`、`ctx.Set<T>(entity, value)`、`ctx.Has<T>(entity)` 是 `ctx.World.GetComponent` 等的零开销快捷方法。

### 4.5 ComponentPack

当一个系统需要把查询结果打包成连续数组做高频计算，再批量写回组件列时，可以使用 `SystemContext.Pack<TItem, TAdapter>()`。Pack 会复用 compiled query、列 accessor、内部 item 数组和 chunk range；每帧 `Build()` / `WriteBack()` 不会重新创建 pack 对象。

```csharp
public struct AgentItem
{
    public float X;
    public float Y;
    public float VX;
    public float VY;
}

public struct AgentPackAdapter : IComponentPackAdapter<AgentItem>
{
    public ComponentPackDescriptor Describe()
    {
        return ComponentPackDescriptor.Create()
            .Read<Position>()
            .Read<Velocity>()
            .Write<Position>()
            .Write<Velocity>()
            .None<DeadTag>();
    }

    public void Read(in PackReadContext ctx, int row, ref AgentItem item)
    {
        ref readonly var position = ref ctx.Read<Position>(row);
        ref readonly var velocity = ref ctx.Read<Velocity>(row);
        item.X = position.X;
        item.Y = position.Y;
        item.VX = velocity.X;
        item.VY = velocity.Y;
    }

    public void Write(in PackWriteContext ctx, int row, in AgentItem item)
    {
        ref var position = ref ctx.Write<Position>(row);
        ref var velocity = ref ctx.Write<Velocity>(row);
        position.X = item.X;
        position.Y = item.Y;
        velocity.X = item.VX;
        velocity.Y = item.VY;
    }
}

public class AgentSystem : SystemBase
{
    protected override void OnTick(SystemContext ctx)
    {
        var pack = ctx.Pack<AgentItem, AgentPackAdapter>();
        pack.Build();

        AgentSolver.Apply(pack.Items, pack.Count, ctx.DeltaTime);

        pack.WriteBack();
    }
}
```

`Read<T>()` 只能读取 adapter 在 `Describe()` 中声明为 `Read<T>()` 的组件，`Write<T>()` 只能写入声明为 `Write<T>()` 的组件。`Build()` 和 `WriteBack()` 之间不能发生结构变化，否则 `WriteBack()` 会抛出明确异常。

### 4.6 结构变更规则

普通系统不需要声明组件访问模式，也不需要声明是否会执行结构变更。Ticker 默认按注册顺序保守执行系统，保证上一系统的变更对下一系统可见。

唯一需要注意的是：不要在 `SystemContext.QueryChunks(...)`、`EcsAPI.Query(...).AsRows()` 或其他 query 遍历过程中直接创建/销毁实体、添加/移除组件。遍历中需要结构变更时，先记录到列表或 `EntityCommandBuffer`，遍历结束后再执行。

**例外**：`ctx.CreateEntity()` 可以在遍历中安全创建实体，立即返回真实 `Entity`（chunk placement 自动延迟到当前 query iteration 结束时执行）。详见 §4.7。

### 4.7 迭代中创建实体

`ctx.CreateEntity()` 允许在 query 遍历过程中创建实体并立即拿到真实 `Entity` 引用——解决 ECB 临时 ID 无法存入组件数据的问题。实体 index 和 version 立即分配，chunk placement 延迟到 `foreach` 结束时自动执行。

```csharp
public class SpawnMinionSystem : SystemBase
{
    protected override void OnTick(SystemContext ctx)
    {
        foreach (var chunk in ctx.QueryChunks<Enemy, MinionSquad>())
        {
            var enemies = chunk.Get<Enemy>();
            var squads = chunk.Get<MinionSquad>();

            for (var i = 0; i < chunk.Count; i++)
            {
                if (enemies[i].Health >= 50) continue;

                // 在 foreach 体内直接创建，拿到真实 Entity
                var minion = ctx.CreateEntity(minionMask);
                ctx.ECB.AddComponent(minion, new Minion { Owner = chunk.EntityAt(i) });
                squads[i].MinionA = minion; // 真实 ID 立即存入
            }
        }
        // ← foreach 结束，minion 自动进入 chunk，本系统后续查询可见
    }
}
```

约束：当前 `foreach` 体内不能对 pending 实体调用 `GetComponent` / `SetComponent`——实体的初始状态应通过 `ctx.ECB` 设置，ECB 会在系统 Tick 结束后回放。`ctx.CreateEntity()` 也接受可选的 `ComponentMask` 参数指定初始 archetype。

### 4.8 并行 System（JobSystem&lt;TJob&gt;）

继承 `JobSystem<TJob>` 声明读写访问并实现 `CompileJob`，框架会按 Chunk 通过 Unity Jobs 并行调度。消费程序集直接引用 `Unity.Burst` 时，Source Generator 会为具体系统生成非泛型 Burst 入口；稳定 Tick 路径复用缓存 delegate 和调度缓冲，**零 managed allocation**。

包含 Ember JobSystem 的 asmdef 必须显式引用 Burst。Unity asmdef 引用不传递，仅安装 `com.unity.collections` 不足以让生成器看到 `Unity.Burst`：

```json
{
  "references": [
    "Ember",
    "Unity.Collections",
    "Unity.Burst"
  ]
}
```

默认 `Auto` 在可见 `Unity.Burst` 时生成 Burst 入口，否则使用兼容的泛型 Unity Jobs 路径。可在程序集或系统类型上显式选择策略：

```csharp
// 以下四项是互斥示例，每个程序集只选择一项。
[assembly: EmberJobCompilation(EmberJobCompilationMode.Auto)]
// [assembly: EmberJobCompilation(EmberJobCompilationMode.Managed)]
// [assembly: EmberJobCompilation(EmberJobCompilationMode.Burst)]
// [assembly: EmberJobCompilation(EmberJobCompilationMode.BurstHotUpdate, "battle-jobs-v1")]
```

`Burst` / `BurstHotUpdate` 不允许静默回退，缺少直接 Burst 引用或无法生成入口会产生明确错误。具体泛型系统无法生成唯一的非泛型入口：`Auto` 会给出警告并回退，显式 Burst 策略会报错；需要 Burst 时应增加非泛型具体子类。

```csharp
public class MovementSystem : JobSystem<MoveJob>
{
    protected override void DeclareAccess(AccessBuilder a)
    {
        a.Read<Velocity>().Write<Position>();
    }

    protected override MoveJob CompileJob(SystemContext ctx)
    {
        return new MoveJob { DeltaTime = ctx.DeltaTime };
    }

    public struct MoveJob : IEmberChunkJob
    {
        public float DeltaTime;

        // meta 含 BufferPtr、EntityCount、Comp0-3Offset/Stride
        // 列槽按程序集名 + 组件 metadata name 稳定排序
        public void Execute(ChunkJobMeta meta, int chunkIndex)
        {
            // Source Generator 自动生成 MovementSystemChunkMeta
            var m = MovementSystemChunkMeta.Wrap(meta);
            for (int i = 0; i < m.EntityCount; i++)
            {
                ref var pos = ref m.Position(i);
                ref readonly var vel = ref m.Velocity(i);
                pos.X += vel.X * DeltaTime;
            }
        }
    }
}
```

**类层次：**
```
EcsSystem（共享生命周期）
  ├── SystemBase       — OnTick 手写循环（单线程）
  └── JobSystemBase     — DeclareAccess（基类，测试用）
       └── JobSystem<T>  — CompileJob → IJobParallelFor（零分配）
```

**调度路径：** Burst 可用时走生成的具体非泛型 `IJobParallelFor`；否则走 `ChunkJobWrapper<TJob>` 兼容路径。两者都复用 `ChunkJobScheduleCache`，无每帧 delegate、closure 或装箱。

**HybridCLR：** AOT 程序集使用普通 `Burst`；标准热更新程序集使用 `Managed`，仍由 Unity Jobs 调度但不进行 Burst 编译；支持热更新 Burst 的 HybridCLR 版本可使用 `BurstHotUpdate`。外部 Burst 依赖变化时必须递增版本盐，例如从 `battle-jobs-v1` 改为 `battle-jobs-v2`。

`SystemBase` 未声明访问时自动保守策略（与所有系统互斥）。

### 4.9 在一次查询中执行多个 Burst 阶段

当多个阶段操作同一批实体时，可继承 `ChunkPipelineSystem<TChunk>`。框架每帧为非空 chunk 各调用一次 `BindChunk`，复用描述符列表，然后调用一次 `ExecutePipeline`。空查询也会执行回调，两个计数均为零。固定查询可在 `OnPipelineCreate` 中缓存，业务容器在 `OnPipelineDestroy` 中释放。创建中途失败时也会调用清理钩子。

以下示例使用第 2 节的 `Position` 和 `Health`。把各声明放在消费方的独立 C# 文件中，按需导入 `Ember`、`Unity.Burst`、`Unity.Collections` 和 `Unity.Jobs`，通过 `ticker.Register<MovePipeline>()` 注册。

```csharp
public struct MoveColumns
{
    public JobColumn<Position> Positions;
    public ReadOnlyJobColumn<Health> Health;
}

[BurstCompile]
public struct MoveRows : IJob
{
    [ReadOnly] public NativeArray<MoveColumns> Chunks;
    public float DeltaTime;

    public void Execute()
    {
        for (int c = 0; c < Chunks.Length; c++)
        {
            var columns = Chunks[c];
            for (int i = 0; i < columns.Positions.Count; i++)
            {
                if (columns.Health.IsCreated && columns.Health[i].Current <= 0) continue;
                columns.Positions[i].X += DeltaTime;
            }
        }
    }
}

public sealed class MovePipeline : ChunkPipelineSystem<MoveColumns>
{
    private EntityQuery m_Query;

    protected override void OnPipelineCreate() =>
        m_Query = new EntityQuery(new ComponentMask().With<Position>());

    protected override void DeclareAccess(AccessBuilder access) =>
        access.Write<Position>().Read<Health>();

    protected override EntityQuery GetQuery() => m_Query;

    protected override MoveColumns BindChunk(SystemChunk chunk) => new MoveColumns
    {
        Positions = chunk.BindWrite<Position>(),
        Health = chunk.BindOptionalRead<Health>()
    };

    protected override void ExecutePipeline(SystemContext ctx, NativeArray<MoveColumns> chunks, int entityCount)
    {
        new MoveRows { Chunks = chunks, DeltaTime = ctx.DeltaTime }.Run();
    }
}
```

- `BindRead<T>` 绑定必需的只读列，`BindWrite<T>` 允许原地写入。`BindOptionalRead<T>` 在缺列时返回 `IsCreated == false`，仍须声明读权限。Tag 没有数据列。
- `[ReadOnly]` 只约束描述符数组。列是借用的内存，Unity 无法替你检查别名。多个阶段可在同一回调内通过 JobHandle 串联，所有作业都必须在返回或异常退出前完成。禁止跨帧保存视图，结构变更通过 `ctx.ECB` 延后执行。
- 默认索引检查行号。仅当所有列源于同一 chunk，且已验证可选列存在、行号在有效范围内时，才考虑 `UnsafeRows`。越界或使用过期地址可能损坏内存。
- 分桶时将各桶计数写入长度至少为 `bucketCount + 1` 的 `offsets`。先调用 `BucketPacking.TryBuildEnds(offsets, bucketCount, itemCount)`，再按原顺序串行调用 `PushReverse(offsets, bucketCount, bucket, items, item)`。调用方须保证每桶写入次数与计数严格相等。完成后桶 b 的区间为 `[offsets[b], offsets[b + 1])`，桶内顺序等同于逐项头插。

## 5. 查询（Query）

Ember 提供以下查询入口，按场景选择：

| 场景 | 入口 | 说明 |
|------|------|------|
| **系统内遍历** | `ctx.QueryChunks<A, B>()` | 首选，每帧使用 |
| **系统外一次性查询** | `EcsAPI.Query(world).Read<A>().AsRows()` | 初始化或一次性操作 |
| **缓存查询对象** | `new EntityQuery(mask)` → `world.GetChunks()` | 跨 Tick 复用以避免每次重建查询 |

**构造 EntityQuery**——使用 `EntityQuery.With<T>()` 链式 builder：

```csharp
var query = EntityQuery.With<Health, Position>().None<DeadTag>().Build();
```

`EntityQueryBuilder` 是 struct，按值传递无分配。

### 5.1 外部查询（QueryBuilder + EcsAPI）

在系统外部或自定义逻辑中使用 `EcsAPI.Query()`：

```csharp
World world = m_Manager.World;

// 遍历所有有 Health 的实体
foreach (var row in EcsAPI.Query(world).Read<Health>().AsRows())
{
    ref readonly var hp = ref row.RO<Health>();
    Debug.Log($"Entity {row.Entity}: HP = {hp.Current}");
}

// 读写查询
foreach (var row in EcsAPI.Query(world).Write<Health>().AsRows())
{
    ref var hp = ref row.RW<Health>();
    hp.Current = Mathf.Min(hp.Current + healAmount, hp.Max);
}

// 按 Chunk 遍历（更高效）
foreach (var chunkView in EcsAPI.Query(world).Read<Position>().AsChunks())
{
    var positions = chunkView.Column<Position>();
    for (int i = 0; i < chunkView.Count; i++)
    {
        ref readonly var pos = ref positions[i];
        // ...
    }
}

// 读写查询
foreach (var row in EcsAPI.Query(world)
    .Read<Position>()
    .Write<Health>()
    .AsRows())
{
    ref readonly var pos = ref row.RO<Position>();
    ref var hp = ref row.RW<Health>();
    // ...
}
```

### 5.2 QueryBuilder 方法说明

| 方法 | 作用 |
|------|------|
| `Read<T>()` | 组件加入 All 掩码 + 读掩码 |
| `Write<T>()` | 组件加入 All 掩码 + 写掩码 |
| `Build()` | 返回 EntityQuery |
| `Compile()` | 返回 CompiledQuery |
| `AsRows()` | 返回行级枚举（foreach） |
| `AsChunks()` | 返回 Chunk 级枚举（foreach） |

---

## 6. Buffer 句柄（BufferHandle）

通过 `BufferHandle` 引用、全局池化管理的动态数组。适合共享数据池（如帧数据缓存、事件队列）。**不绑定实体**，由 `BufferStore<T>` (NativeList) 底层存储，通过句柄访问。

> 如果需要**每个实体独立**的动态数组，见 §7 IBufferElement。

### 6.1 创建与销毁

```csharp
World world = m_Manager.World;

// 创建缓冲区 —— 注意：**逻辑长度是 0**，只是容量给了 16
BufferHandle damageLog = world.CreateBuffer<DamageRecord>(initialCapacity: 16);

// 想要「建出来就有 N 个元素、可以直接按下标用」，用这个
BufferHandle health = world.CreateSizedBuffer<float>(entityCount);

// 销毁缓冲区
world.DestroyBuffer<DamageRecord>(damageLog);
```

### 6.2 读写操作

```csharp
// 添加元素
world.AppendBufferElement(damageLog, new DamageRecord { Target = entity, Amount = 50 });

// 读取
BufferSpan<DamageRecord> span = world.GetBuffer<DamageRecord>(damageLog);
for (int i = 0; i < span.Length; i++)
{
    ref readonly var record = ref span[i];
    Debug.Log($"Damage: {record.Amount}");
}

// 设置元素
world.SetBufferElement(damageLog, 0, newRecord);

// 删除元素（与最后一个交换）
world.RemoveBufferElementAtSwapBack(damageLog, 0);

// 清空
world.ClearBuffer<DamageRecord>(damageLog);

// 一次设置长度（按需扩容，增长区已清零）
// 注意：扩容会搬移地址，必须在调度任何 Job 之前调用
world.ResizeBuffer<DamageRecord>(damageLog, 1024);

// 获取长度
int len = world.GetBufferLength<DamageRecord>(damageLog);
```

### 6.3 BufferSpan 直接指针访问

```csharp
BufferSpan<DamageRecord> span = world.GetBuffer<DamageRecord>(damageLog);
unsafe
{
    DamageRecord* ptr = span.UnsafePtr;
    for (int i = 0; i < span.Length; i++)
    {
        // 直接指针操作，零开销
    }
}
```

---

## 7. 实体动态数组（IBufferElement）

`IBufferElement` 允许**每个实体独立携带**多个同类型元素，类似 per-entity 动态数组。适用于技能列表、伤害队列、Buff 叠加等场景。

底层存储与 §6 是**同一套** `BufferStore<T>`（原生 `NativeList<T>` + 范围句柄），区别只在句柄存在谁那里：句柄式由你持有并手动销毁，实体式由 World 内部持有、随 `DestroyEntity` 自动回收。所以两边的扩容、删除、碎片策略完全一致，实体 buffer 扩容也不产生托管分配。

### 7.0 两族 API 对照

句柄式（§6，共享池）与实体式（§7，每实体独立）方法名前缀不同，避免同名重载误用：

| 语义 | 句柄式 | 实体式 |
| --- | --- | --- |
| 取视图 | `GetBuffer(handle)` → `BufferSpan<T>` | `GetEntityBuffer(entity)` → `BufferElementAccessor<T>` |
| 追加 | `AppendBufferElement(handle, v)` | `AppendEntityBufferElement(entity, v)` |
| 设值 | `SetBufferElement(handle, i, v)` | `SetEntityBufferElement(entity, i, v)` |
| 删除（swap-back） | `RemoveBufferElementAtSwapBack(handle, i)` | `RemoveEntityBufferElementAt(entity, i)` |
| 清空 | `ClearBuffer(handle)` | `ClearEntityBuffer(entity)` |
| 长度 | `GetBufferLength(handle)` | `GetEntityBufferCount(entity)` |
| 创建 / 销毁 | `CreateBuffer` / `DestroyBuffer` | 随实体创建与销毁 |

> 旧名 `GetBufferElement` / `AddBufferElement` / `RemoveBufferElementAt` / `ClearBufferElements` / `GetBufferElementCount` 保留为 `[Obsolete]` 转发，用于兼容已有调用；下一个大版本再移除。

### 7.1 预分配与 Job/Burst 快速视图

`BufferView<T>` 是固定容量的原生租约，可作为 Unity Job 字段。`TryAppend` 容量不足时返回 `false`，不会在循环里扩容；`RemoveAtSwapBack` 不保持顺序。容量预留、获取/归还租约与 Job 调度应放在逐元素循环之外。

```csharp
var handle = world.CreateBuffer<long>(initialCapacity: 100_000);
world.ReserveBufferCapacity(handle, 100_000);   // setup 阶段冻结该 buffer 容量，数据区不再搬移
// 或在 store 级别冻结：world.ReserveBufferStoreCapacity<long>(200_000);
// 用完解除：world.ReleaseBufferStoreCapacityReservation<long>();

var view = world.GetBufferView<long>(handle);
world.AssertBufferViewValid(view);              // 调度前显式检查（IsBufferViewValid 返回 bool）
try
{
    var job = new FillBufferJob { View = view };
    job.Schedule().Complete();
}
finally
{
    world.ReleaseBufferView(view);
}

// Job 源码放在 Unity 编译的消费方程序集里。
[BurstCompile(CompileSynchronously = true)]
public struct FillBufferJob : IJob
{
    public BufferView<long> View;
    public void Execute()
    {
        for (int i = 0; i < 100_000; i++)
            if (!View.TryAppend(i)) break;
    }
}
```

实体访问器也可用 `AcquireView()` / `ReleaseView(view)` 获取同一存储上的租约。单线程 `IJob` 可增删元素；`IJobParallelFor` 只能在预先确定的长度内按互不重叠的下标读写，不能并行修改长度。

租约持有期间，框架拒绝对应 buffer 的 World/accessor 修改、实体销毁与 World 释放；先完成 Job、再归还租约。Unity 原生容器安全检查开启时，也会拒绝在 Job 完成前释放令牌或从主线程访问在用视图。Player 关闭这些检查时，调用方仍须遵守依赖和释放顺序。`UnsafePtr` 是显式的无检查访问入口：取出的指针不得在租约归还、存储释放或 Job 仍在使用时访问。

性能比较应分开报告安全索引器、批量指针和 Burst 内核；后两者的结果不代表每次调用 World API 的成本。原生内存也需要分配和释放，预分配后操作窗口的 0 GC 不包含初始化、扩容及租约获取成本。

### 定义缓冲区元素

```csharp
public struct DamageRecord : IBufferElement
{
    public Entity Source;
    public float Amount;
}
```

### 使用缓冲区元素

```csharp
var entity = world.CreateEntity();

// 追加元素（buffer 不存在时自动创建，容量不足按 2 的幂扩容）
world.AppendEntityBufferElement(entity, new DamageRecord { Source = attacker, Amount = 50 });
world.AppendEntityBufferElement(entity, new DamageRecord { Source = attacker, Amount = 30 });

// 取访问器：Add / RemoveAt / Clear 与索引器都在它上面
BufferElementAccessor<DamageRecord> buffer = world.GetEntityBuffer<DamageRecord>(entity);
buffer.Add(new DamageRecord { Source = attacker, Amount = 10 });
buffer[0] = new DamageRecord { Source = attacker, Amount = 100 };   // 值语义，赋回整元素
int count = buffer.Length;

// 热循环：取 span（快照，增删/扩容后必须重新取）
var span = buffer.AsSpan();
for (int i = 0; i < span.Length; i++)
    span[i].Amount *= 2;

// 删除（与最后一个交换，不保序）与清空
buffer.RemoveAt(0);
buffer.Clear();

// 也可以只走 World 的单次接口
int n = world.GetEntityBufferCount<DamageRecord>(entity);
world.RemoveEntityBufferElementAt<DamageRecord>(entity, 0);
world.ClearEntityBuffer<DamageRecord>(entity);
```

缓冲区元素在实体销毁时自动清理。

---

## 8. 单例实体（Singleton）

单例实体用于存储全局共享数据（如游戏状态、配置）。

### 8.1 定义单例组件

```csharp
public struct GameState : ISingletonComponent
{
    public int Score;
    public float TimeRemaining;
}
```

单例组件同类型全局只允许存在一个实体实例。

### 8.2 使用单例

```csharp
World world = m_Manager.World;

// 获取或创建（不存在则自动创建）
Entity stateEntity = world.GetOrCreateSingleton<GameState>();

// 读写
ref var state = ref world.GetComponent<GameState>(stateEntity);
state.Score += 10;

// 仅获取（不存在则抛异常）
Entity e = world.GetSingleton<GameState>();

// 安全获取
if (world.TryGetSingleton<GameState>(out Entity e))
{
    ref var s = ref world.GetComponent<GameState>(e);
}
```

---

## 9. 延迟命令缓冲区（ECB）

ECB 用于在遍历中收集结构变更（创建/销毁实体、添加/移除组件），并在遍历结束后统一回放。

> **重要**：系统内优先使用 `SystemBase.ECB`，框架会在当前系统 Tick 结束后自动回放并释放。只有系统外或需要自定义回放时机时，才手动创建并 `World.Playback(ecb)`。

### 9.1 系统中使用自动 ECB

```csharp
public class DeathSystem : SystemBase
{
    protected override void OnTick(SystemContext ctx)
    {
        var query = EntityQuery.With<Health>().None<DeadTag>();

        foreach (var chunk in ctx.QueryChunks(query))
        {
            var health = chunk.Get<Health>();
            for (var i = 0; i < chunk.Count; i++)
            {
                if (health[i].Current <= 0)
                    ctx.ECB.AddComponent(chunk.EntityAt(i), default(DeadTag));
            }
        }
    }
}
```

系统 Tick 正常结束后，框架会自动回放 `ECB` 并释放它。系统执行异常时，本帧已记录的自动 ECB 不会回放。

### 9.2 手动 ECB

系统外或需要自定义回放时机时，可以手动创建 ECB：

```csharp
EntityCommandBuffer ecb = world.CreateCommandBuffer();

foreach (var row in EcsAPI.Query(world).Read<Health>().AsRows())
{
    ref readonly var hp = ref row.RO<Health>();
    if (hp.Current <= 0)
    {
        ecb.AddComponent(row.Entity, default(DeadTag));
    }
}

world.Playback(ecb);
ecb.Dispose();
```

播放失败默认抛出异常，确保结构变更错误不会被静默忽略。

### 9.3 创建临时实体

```csharp
EntityCommandBuffer ecb = world.CreateCommandBuffer();

// 创建临时实体（返回负 Index 的临时句柄）
Entity tempEntity = ecb.CreateEntity(ComponentMask.Empty);
ecb.AddComponent(tempEntity, new Health { Current = 100, Max = 100 });

// 回放时自动映射为真实 Entity
```

---

## 10. 延迟销毁

### 10.1 标记销毁

```csharp
// 在遍历中标记（不立即销毁）
world.DestroyEntityDeferred(entityIndex);
```

### 10.2 检查待销毁

```csharp
// 在系统遍历中，框架自动跳过待销毁实体
// 手动检查：
if (world.CachedNeedRemoveIndices.Contains(entityIndex))
{
    // 该实体已标记为待销毁
}
```

### 10.3 批量处理

```csharp
world.TryGetDeferredDestroyEntities(out BufferSpan<int> entities);
for (int i = 0; i < entities.Length; i++)
{
    int entityId = entities[i];
    // 处理待销毁实体
}

// 清空标记（帧末调用）
world.ClearDeferredDestroyEntities();
```

### 10.4 迭代时跳过待销毁实体

已标记 deferred destroy、但本帧还没真正销毁的实体默认仍会出现在查询结果里。需要「只处理不会消失的实体」时显式跳过：

```csharp
foreach (var row in query.AsRows().WithoutPendingDestroy())
    row.RW<Velocity>() = ...;
```

这是**行级**过滤（每行一次 marker 查表），默认关闭；`EntityQuery` 的 `All/Any/None` 是 archetype 级条件，pending destroy 是逐实体标记，两者粒度不同，所以不能写进查询条件里。内部判定走 `world.ContainsDeferredDestroyEntity(entity)`，本身是版本感知的。

### 10.5 销毁前置钩子

```csharp
protected override void OnEntityDestroying(Entity entity)
{
    // 实体仍存活、组件可读：在这里记账、转移数据、结算掉落
    ref readonly var loot = ref ctx.Read<LootTable>(entity);
}
```

在 teardown（`Alive=false`、`Version++`、行移出 chunk）**之前**调用，所以能读到组件；通知期间禁止结构变更（会抛 `InvalidOperationException`），需要增删改请写 `ECB`，在 tick 结束回放。

`OnEntityDestroyed` 仍是 teardown **之后**的通知：只能知道它没了，读不到数据，两者不要混用。覆写了新钩子的系统在 `system_status` / `get_system_info` 的 `hooks.entityDestroying` 中可见。

---

## 11. 系统组合（SystemGroup）

### 11.1 定义系统组合

`SystemGroup` 用于将多个系统注册到同一个 Ticker，方便批量注册。组合可以嵌套。

```csharp
public class CombatGroup : SystemGroup
{
    public override void Configure(SystemTicker ticker)
    {
        ticker.Register<DamageSystem>();
        ticker.Register<HealthSystem>();
    }
}
```

### 11.2 嵌套组合

```csharp
public class GameplayGroup : SystemGroup
{
    public override void Configure(SystemTicker ticker)
    {
        ticker.Register<MovementGroup>();   // 嵌套子组合
        ticker.Register<CombatGroup>();     // 嵌套子组合
        ticker.Register<AudioSystem>();     // 单个系统
    }
}

public class MovementGroup : SystemGroup
{
    public override void Configure(SystemTicker ticker)
    {
        ticker.Register<PhysicsSystem>();
        ticker.Register<MovementSystem>();
    }
}
```

### 11.3 注册与执行顺序

```csharp
var manager = new ECSManager();
int updateIdx = manager.CreateTicker();
var updateTicker = manager.GetTicker(updateIdx);
updateTicker.Register<GameplayGroup>();   // 展开为：PhysicsSystem → MovementSystem → DamageSystem → HealthSystem → AudioSystem
manager.Start();
```

注册顺序即执行顺序。通过 `SystemGroup` 组合可以清晰地组织系统层级，同时保持精确的执行顺序控制。

### 11.4 可复用系统清单（SystemProfile）

`SystemProfile` 用于描述一组可复制、可增删替换的系统。它适合做“基础玩法清单 + 测试/平台/模式差异”的组合；`SystemGroup` 更适合固定代码组合和嵌套展开。

```csharp
var baseProfile = new SystemProfile()
    .Add<PhysicsSystem>()
    .Add<MovementSystem>()
    .Add<DamageSystem>();

var debugProfile = baseProfile.Copy()
    .InsertAfter<DamageSystem, DebugDrawSystem>()
    .Replace<MovementSystem, DeterministicMovementSystem>();

manager.GetTicker(updateIdx).ApplyProfile(debugProfile);
manager.Start();
```

`ApplyProfile` 会先完整构造 profile 内的系统，再注册到 ticker，避免构造失败后留下部分注册状态。`SystemProfile` 不直接接受 `SystemGroup`；需要复用组合时，先把 group 展开成叶子系统再加入 profile。

工具或编辑器路径可以使用 `ticker.Register(typeof(MySystem))` 动态注册系统。普通运行时代码仍优先使用 `Register<T>()`；如果在 IL2CPP + managed stripping 环境中使用 `Register(Type)`，消费工程需要保留目标系统的 public 无参构造函数。

---

## 12. 性能与诊断

### 12.1 热路径建议

优先在系统中使用 `Chunk.GetColumn<T>()` 做列式读写。`World.GetComponent<T>(Entity)` 和 `World.GetComponent<T>(int)` 适合少量随机访问；对同一查询结果批量处理时，不要在内层循环反复走 `World.GetComponent`。

结构变化会触发 archetype 迁移、共享组件复制、旧 chunk swap-back 和实体记录更新。对同一批实体添加或移除同一个组件时，优先使用：

```csharp
world.AddComponentBatch(entities, value);
world.RemoveComponentBatch<MyComponent>(entities);
```

`ITagComponent` 没有数据列，但 add/remove tag 仍然是结构变化。高频状态切换不要用频繁添加/移除 tag 表达，优先使用普通数据组件中的 `bool` 或 `enum` 字段。

### 12.2 ComponentMask API

`ComponentMask` 是可变 struct。`With<T>()` / `Without<T>()` **修改当前变量并返回它**——这是性能优化（避免 struct 拷贝），但意味着它们不纯函数：对已有变量调 `With<T>()` 会改变它。适合链式构造新 mask：

> ⚠️ `With<T>()` / `Without<T>()` 就地修改。从已有 mask 派生新 mask 请用 `WithAdded<T>()` / `WithRemoved<T>()`（复制后修改）。

```csharp
var queryMask = new ComponentMask()
    .With<Health>()
    .With<Position>();
```

如果需要从已有 mask 派生新 mask，不要直接对原变量调用 `With<T>()`。使用不可污染原变量的 API：

```csharp
var baseMask = new ComponentMask().With<Health>();
var energyMask = baseMask.WithAdded<Energy>();
var withoutEnergy = energyMask.WithRemoved<Energy>();
```

需要明确原地修改时，使用：

```csharp
baseMask.Add<Position>();
baseMask.Remove<DeadTag>();
```

### 12.3 ProfilerMarker

框架内置 Unity Profiler marker，但默认生产包不编译 marker 代码，避免空跑分析逻辑。需要分析时用 MSBuild 属性启用：

```bash
dotnet build -c Release /p:EmberEnableProfiling=true
```

启用后 marker 名称保持稳定，便于 Unity Profiler 过滤：

- `Ember.World.GetChunks`
- `Ember.QueryCache.Rebuild`
- `Ember.World.MigrateEntity`
- `Ember.Chunk.MoveEntityTo`
- `Ember.Chunk.RemoveAtSwapBack`
- `Ember.World.AddComponent`
- `Ember.World.RemoveComponent`
- `Ember.SystemTicker.Tick`

### 12.4 微基准

仓库包含框架微基准工程：

```bash
dotnet build tests/Performance/Ember.Performance.csproj -c Release
```

基准覆盖组件读写、chunk 列访问、query cache、AddComponent/RemoveComponent、tag add/remove、批量结构变化、ComponentPack 和 GC allocation。基准使用真实 `World` / `Chunk` / `Unity.Collections.NativeArray` 路径，实际跑分需要 Unity 兼容运行时；普通 .NET CLI 可编译工程，但不能执行 Unity native ECall-backed `NativeArray` 分配。cached query、chunk column 读写与 warmed ComponentPack build/write 应保持 0 GC。

### 12.5 单实体诊断与查询解释

```csharp
var view = world.Describe(entity);
// → Alive / Version / Placed / ArchetypeIndex / ChunkIndex / Row / ComponentNames

var why = QueryExplainer.Explain(world, EntityQuery.With<Position, Velocity>().Build(), entity);
// why.Matched      : 是否命中
// why.MissingAll   : All 里缺的组件名
// why.BlockedByNone: 被 None 排除的组件名
// why.Reason       : 一句话原因（可直接打日志）
```

`Describe` 对 stale 句柄返回 `Alive=false` + **当前槽位版本**，不暴露当前占用者的组件名；`QueryExplainer` 会区分「索引越界（从未存在）」「版本不匹配（已销毁/被复用）」「存活但未落位（迭代中新创建）」。两者只在诊断路径调用，不进热路径。

### 12.6 依赖边原因与运行期访问校验

`SystemTicker.GetDependencyGraphDebugView()` 的每条边现在带原因：

```csharp
var graph = ticker.GetDependencyGraphDebugView();
foreach (var layer in graph.Layers)
    foreach (var edge in layer.Edges)
        Debug.Log($"{edge.FromIndex}->{edge.ToIndex} {edge.Reason} {edge.ConflictType.Value}");
// Reason: UndeclaredAccess / StructuralChanges / MaskConflict
```

访问校验（实际访问 vs `DeclareAccess` 声明）在调试窗口打开或 `EmberEditorGuard.ForcePerfCollect` 为 true 时录制，可直接调用：

```csharp
var results = ticker.GetAllValidationResults();
// MissingReads / MissingWrites / OverDeclaredReads / OverDeclaredWrites / MissingStructuralChanges
```

Editor 侧对应命令是 `validate_access`，也接受 `tickerIndex` 过滤。

---

## 13. 架构概览

### 13.1 存储模型

```
ECSManager (系统管理)
 ├── CreateTicker()             创建 Ticker，返回索引
 ├── GetTicker(index)           获取 Ticker 实例
 ├── Start()                    创建 World，初始化所有 Ticker
 ├── Tick(index, dt)            驱动指定 Ticker（整数索引，零开销）
 ├── Dispose()                  清理 Ticker + World
 └── World                      ECS 数据容器
      ├── EntityRecord[]         实体 → Archetype/Chunk 映射
      ├── Archetype[]            组件组合模板
      │    ├── ArchetypeLayout   类型 → 列索引/偏移量 O(1) 查找
      │    └── Chunk[]           128 实体/块，SOA 布局
      │         └── NativeArray<byte>   连续内存，按组件类型分区（Tag 无数据列）
      ├── QueryCache             查询缓存（按 EntityQueryKey 字典查找，Archetype 版本号失效）
      ├── BufferStore<T>         动态缓冲区池
      ├── BufferElement          实体级实体动态数组（IBufferElement）
      └── Singleton              单例实体映射

SystemTicker (系统调度)
 ├── Register<T>()             注册系统/组合
 ├── Init()                     OnCreate 调用
 ├── Tick(world, dt)            按注册顺序保守执行：
 │    ├── 调用 OnTick
 │    └── 成功结束后自动回放系统 ECB
 └── Dispose()                  OnDestroy + 清理
```

### 13.2 组件类型语义

| 类型 | 存储 | 查询 | 数据访问 |
|------|------|------|---------|
| `IDataComponent` | Chunk SOA 列 | ✓ | `GetComponent<T>` / `GetColumn<T>` |
| `ITagComponent` | 仅 ComponentMask | ✓ | ✗（抛异常） |
| `ISingletonComponent` | 同数据组件 | ✓ | 全局唯一实体 |
| `IBufferElement` | 实体级动态数组 | ✗ | `GetBufferElement<T>` |

### 13.3 系统调度

```
ECSManager.CreateTicker()
  → 创建 SystemTicker 实例，返回整数索引

ticker.Register<T>()
  → 触发组件类型注册（全程序集扫描 ComponentTypeRegistry + Seal）
  → SystemGroup 子类展开其 Configure(this)
  → SystemBase 子类**立即构造**（字段初始化器在此求值）并加入待注册列表

ECSManager.Start()
  → 创建 World 实例（组件类型此时已注册并 Seal，不再重复扫描）
  → 调用每个 Ticker.Init() → OnCreate()

ECSManager.Tick(index, dt)
  → ticker.Tick(world, dt)
  → 逐系统执行：
     1. 进入系统安全上下文
     2. 调用 OnTick
     3. 系统成功结束后自动回放 ECB
     4. 退出系统安全上下文

ECSManager.TickerCount
  → 返回已创建的 Ticker 数量，适合工具/诊断代码验证 tickerIndex

结构变更只在查询遍历过程中被禁止；需要在遍历中修改结构时，先记录到系统 `ECB` 或临时列表，遍历结束后再执行。

ECSManager.Dispose()
  → Ticker.Dispose() → OnDestroy()
  → World.Dispose() → 清理 ECS 数据
```

### 13.4 关键类型关系

```
IComponent
  ↓ 分类为
IDataComponent / ITagComponent / ISingletonComponent / IBufferElement
  ↓ 注册到
ComponentTypeRegistry (Type ↔ ComponentTypeId + Size/Alignment + Kind)
  ↓ 引用
ComponentMask (inline 256-bit + dynamic extra words) + EntityQuery (All/Any/None)
  ↓ 匹配
Archetype.Layout (O(1) 查找) → Chunk[] → ChunkColumn<T>
  ↓ 遍历
SystemBase / SystemContext
```

---

## 14. MCP Server

MCP Server 让 AI 编码助手（Claude Code、Codex 等）通过标准 [Model Context Protocol](https://modelcontextprotocol.io) 直接操作运行中的 ECS World——查询实体、检查 Archetype、修改组件，全部由 AI 自动完成，无需手动编写调试脚本。

### MCP 智能诊断

Ember 深度集成了 MCP，让 AI Agent 能通过 50+ 个 `ember_execute` 命令直接读写运行中的 Unity ECS 世界。

**三大诊断能力：**

| | |
|---|---|
| **🔍 实时侦查** | `get_entity_full`、`query_entities`、`get_archetypes` — 直接透视运行时 ECS 世界 |
| **📊 性能定位** | `perf_summary` — 一键采样，支持 `trackingMode="total"` 低扰动总耗时采样或默认 `trackingMode="systems"` 系统分解；`system_status` — 每系统 avg/max Tick 耗时 |
| **🛠️ 运行时介入** | `add_component`、`set_singleton`、`safe_write_batch` — 不写代码就能修改运行时数据 |

**诊断实战：**

```
用户：帮我分析性能
```

AI 调用 `perf_summary`，采样 10 帧数据，不到一分钟出具完整报告——系统耗时分布、并行层拓扑、Archetype 碎片分析、按优先级排序的优化方案及预期效果。一个 `InteractionBuild` 系统占帧预算 91%，AI 给出将 Pack.Build 并行化和 Grid.Apply 空间哈希的具体方案，预期总帧耗时从 9.4ms 降到 3-5ms。

不打断点，不翻日志，一个对话完成诊断+方案+验证。

### 14.1 架构概览

```
AI Client            MCP Server           Unity Editor
(Claude Code/Codex)  (.NET console app)   (EmberBridge TCP)
    │                     │                     │
    │── JSON-RPC stdio ──▶│                     │
    │                     │── TCP (127.0.0.1) ─▶│
    │                     │                     │── ECSManager.Active
    │                     │◀── JSON response ───│
    │◀── JSON-RPC stdio ──│                     │
```

- **EmberBridge**：Unity Editor 内的 TCP 服务器，在 9090-9099 范围内自动扫描可用端口，将请求分派到主线程执行，结果通过 TCP 返回。Bridge 会写入 `~/.ember/ember-status-{projectHash}.json`，记录当前端口、项目根目录、`ready/reloading/port_busy` 状态和心跳时间
- **MCP Server**（`ember-mcp`）：以 `Ember.Mcp.Server` NuGet global tool 形式安装的 .NET 控制台应用，作为 AI 客户端和 Unity 之间的标准 MCP 协议适配层。Server 会发现 `~/.ember/ember-status-{projectHash}.json` 中的 Unity Bridge 实例；Unity reload、端口变化或首次未连接时会自动恢复。`Tools~/Ember.Mcp.Server.dll` 仅作为过渡 fallback 保留
- **安全模型**：写操作由 Unity 端按命令类型和 Play Mode 状态控制。读操作可在 Edit Mode 执行；创建/销毁实体、增删组件、写组件等写操作必须在 Play Mode 下执行

### 14.2 安装与配置

#### 14.2.1 Unity 侧（EmberBridge）

打开 Ember MCP 窗口：**`Window > Ember > MCP`**

窗口顶部状态栏显示当前状态：

- `● Connected`（绿色）— MCP Server 已连接，可以处理请求
- `◉ Waiting`（黄色）— Bridge 已启动，等待客户端连接
- `○ Stopped`（灰色）— Bridge 未运行

点击 **`Start`** 启动 TCP 监听，点击 **`Stop`** 关闭。如果你希望每次打开 Unity 项目时自动启动，在 **`Settings`** 折叠区勾选 `AutoStart`。

> Bridge 仅在 Unity Editor 中运行。读操作无需 Play Mode，但写操作（创建/销毁实体、增删组件）必须在 Play Mode 下执行。

#### 14.2.2 环境依赖

`Ember.Mcp.Server` 是 .NET global tool，当前目标框架为 **.NET 9**。安装和运行前需要满足：

| 依赖 | 要求 |
|------|------|
| Unity | 安装并启用 `com.ember.ecs` 包，Unity Editor 中运行 EmberBridge |
| .NET | 安装 .NET 9 SDK 或 Runtime；执行 `dotnet --info` 应能看到 .NET 9 runtime |
| PATH | `ember-mcp` 位于 global tool 目录，默认是 `~/.dotnet/tools` |
| 非交互启动 | Codex / Claude Code / OpenCode 等 GUI 客户端可能不读取 shell 配置，必要时显式设置 `DOTNET_ROOT` 和 `PATH` |

macOS/Linux 常见配置：

```bash
export DOTNET_ROOT="$HOME/.dotnet"
export PATH="$HOME/.dotnet:$HOME/.dotnet/tools:$PATH"
```

如果 AI 客户端不是从 shell 启动，请在客户端的 MCP server 配置里设置同等环境变量，或把 `command` 写成 `ember-mcp` 的绝对路径，例如 `~/.dotnet/tools/ember-mcp`。

#### 14.2.3 安装 MCP Server

先安装全局 MCP Server：

```bash
dotnet tool install -g Ember.Mcp.Server
```

已安装时更新：

```bash
dotnet tool update -g Ember.Mcp.Server
```

验证安装：

```bash
ember-mcp --version
ember-mcp list-instances
```

`ember-mcp --version` 应输出当前包版本；`list-instances` 会读取 `~/.ember/ember-status-*.json` 并列出正在运行的 Unity Bridge。列表为空通常表示 Unity MCP 窗口未启动 Bridge。

#### 14.2.4 AI 客户端配置

AI 客户端配置使用各客户端自己的配置系统。以 Codex 为例：

```toml
[mcp_servers.ember]
command = "ember-mcp"
args = ["stdio"]
startup_timeout_sec = 10
```

如果客户端无法继承 shell 环境，可以把环境变量写入客户端配置（具体语法以客户端为准）：

```toml
[mcp_servers.ember]
command = "ember-mcp"
args = ["stdio"]
startup_timeout_sec = 10

[mcp_servers.ember.env]
DOTNET_ROOT = "/Users/your-name/.dotnet"
PATH = "/Users/your-name/.dotnet:/Users/your-name/.dotnet/tools:/usr/bin:/bin:/usr/sbin:/sbin"
```

Ember MCP 窗口不再写入客户端配置；配置旧的 `Tools~/Ember.Mcp.Server.dll` 启动路径时，请手动迁移为上面的全局 `ember-mcp stdio` 命令。

#### 14.2.5 项目级 Skills 安装

在 Ember MCP 窗口的 **`Skills`** 折叠区，用 `Install For` 下拉菜单选择目标 AI 工具，然后点击每个 Skill 的 `Install/Reinstall`。

| AI 工具 | 项目级安装目录 |
|---------|----------------|
| Codex | `.agents/skills/<skill>/SKILL.md` |
| Claude Code | `.claude/skills/<skill>/SKILL.md` |
| OpenCode | `.opencode/skills/<skill>/SKILL.md` |

Skills 是项目级文件，适合随 Unity 项目提交和共享；安装后重启对应 AI 客户端让新 Skill 生效。

**启动参数：**

| 参数 | 说明 |
|------|------|
| `stdio` | 以 MCP stdio server 模式运行。AI 客户端默认使用 |
| `list-instances` | 列出当前可用 Unity Bridge 实例，返回 JSON |
| `--project-root <path>` | 可选定向参数。指定 Unity 项目根目录，避免多个 Unity 项目同时打开时产生歧义 |
| `--project-hash <hash>` | 可选定向参数。指定 Bridge status 中的 `projectHash` |
| `--port <n>` | 手动指定端口。通常不需要；只有在状态文件不可用且明确知道端口时使用 |
| `--status-dir <path>` | 指定 Bridge status 文件目录，默认 `~/.ember` |

### 14.3 Command Reference (55 commands via `ember_execute`)

The `ember_execute` tool accepts a `commands` array. Each command has an `op` field.

**Read (15):** world_info, query_entities, get_entity, get_entity_full, get_archetypes, get_systems, get_component_types, has_component, get_singleton, get_singletons, get_buffer_elements, entity_counts, read_console, get_scene_info, get_gameobject_info
**Write (9):** create_entity, destroy_entity, add_component, remove_component, set_component, set_singleton, create_child_entity, attach_child, detach_child
**Batch (2):** add_component_batch, remove_component_batch
**Buffer (5):** add_buffer_element, remove_buffer_element, clear_buffer_elements, set_buffer_element, get_buffer
**Diagnostic (13):** mcp_status, component_schema, validate_component_payload, resolve_component, world_snapshot, snapshot_diff, get_ecs_status, capabilities, perf_summary, archetype_layout_report, get_hierarchy, get_dependency_graph, validate_access
**System (3):** system_status, get_system_info, advance_frame
**Editor Control (4):** playmode_control, set_time_scale, reload_scene, reload_domain
**Entity (2):** trace_entity, query_archetypes
**Write Safety (1):** safe_write_batch
**World (1):** list_worlds

Example: `{"op": "query_entities", "all": ["Position"], "limit": 10}`
Example: `{"op": "get_system_info", "tickerIndex": 0, "systemName": "MovementSystem"}`

`get_singletons` 默认不展开字段。需要字段时显式传 `{"op":"get_singletons","includeFields":true}`；含 `NativeArray<>`、`NativeList<>`、`NativeParallel*` 等 Unity Native 容器的字段只返回安全摘要，避免调试查询递归展开运行时容器。

### 14.4 使用示例

以下是 AI 客户端中一次典型的交互流程：

> **用户**: 查询所有有 Health 组件的实体，看看谁血量低  
> **AI** 调用 `ember_execute({"commands":[{"op":"query_entities","all":["Health"]}]})`  
> → 返回 3 个实体，实体 #1 的 Health.Current = 80，实体 #2 的 Health.Current = 5  
>
> **用户**: 实体 #2 快死了，看看它的详细信息  
> **AI** 调用 `ember_execute({"commands":[{"op":"get_entity_full","entityIndex":2}]})`  
> → 返回 Entity #2 的全部组件：Health { Current: 5, Max: 100 }，Position { X: 10, Y: 2, Z: 0 }，DeadTag（标记）  
>
> **用户**: 给我在它旁边（X+3）创建一个新实体，带相同的组件  
> **AI** 调用 `ember_execute({"commands":[{"op":"create_entity","components":["Health","Position"]}]})` → 拿到新 entityIndex=15  
> **AI** 调用 `ember_execute({"commands":[{"op":"set_component","entityIndex":15,"component":"Health","value":{"Current":100,"Max":100}}]})`  
> **AI** 调用 `ember_execute({"commands":[{"op":"set_component","entityIndex":15,"component":"Position","value":{"X":13,"Y":2,"Z":0}}]})`  
> → 实体 #15 创建完成

### 14.5 调试与故障排查

#### 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| "No fresh Ember bridge status was found" | Bridge 未启动、状态文件过期，或 `--project-root` 指向了错误项目 | `Window > Ember > MCP` → Start，并确认配置里的 `--project-root` 是 Unity 项目根目录 |
| "Unity bridge is reloading" | Unity 正在切换 Play Mode 或 domain reload | 等待 Bridge 恢复到 `ready` 后重试；MCP Server 会自动重连 |
| "Write operations require Play Mode" | 写操作必须在 Play Mode 执行 | 进入 Play Mode |
| "You must install .NET to run this application" | AI 客户端启动 `ember-mcp` 时找不到 .NET runtime 或 `DOTNET_ROOT` | 安装 .NET 9，并在客户端配置里设置 `DOTNET_ROOT` / `PATH` |
| `ember-mcp: command not found` | `~/.dotnet/tools` 不在客户端进程的 PATH 中 | 把 `~/.dotnet/tools` 加入 PATH，或在配置里使用 `ember-mcp` 的绝对路径 |
| 客户端启动后卡住 / 无响应 | 端口冲突或旧连接残留 | Bridge 会优先复用上次端口并在 9090-9099 内重试；必要时重启 Ember MCP 窗口 |
| 包更新后配置失效 | 客户端仍指向旧的 `Tools~` DLL 路径 | 将配置改为全局 `command = "ember-mcp"`、`args = ["stdio"]`，然后重启 AI 客户端 |

#### 日志诊断

- **Unity Console**：过滤 `[Ember MCP]` 前缀，可查看 Bridge 启动状态、客户端连接/断开、请求方法名和截断的 JSON 内容
- **Ember MCP 窗口 → Request Log**：实时显示最近 100 条请求的方法名、响应耗时（ms）和结果预览
- **`mcp_status` 命令**：返回 `running/state/reason/reloading/statusFile/statusSeq/clientCount`，用于区分 Bridge 未启动、Unity reloading、端口占用和客户端未连接等状态

---

## 15. 确定性随机与变更记录

### 15.1 world.Rng

```csharp
world.SetRandomSeed(20260101);              // 同种子 → 同序列
var snapshot = world.Rng;                   // 值类型拷贝即快照

var dice = world.Rng.NextInt(1, 7);         // [1, 7)
var speed = world.Rng.NextFloat(0.8f, 1.2f);

world.Rng = snapshot;                       // 回滚到采样点
world.RestoreRandomState(state, sequence);  // 或用 Pcg32.FromState 按精确状态还原
```

- PCG32，零分配、Burst 友好；`default(Pcg32)` 在首次取值时自动归一化序列，不会退化成恒 0。
- `NextInt(max)` 用拒绝采样，避免取模偏差（有重试上限，不会无界循环）。
- 需要复现「为什么它选了那一块」时，系统里不要再调 `UnityEngine.Random` —— 它无法快照。

### 15.2 组件变更环形缓冲

```csharp
var log = world.TrackChanges<Health>(capacity: 4096);  // opt-in，按类型注册
world.ChangeLogTick = frame;                           // World 无帧概念，帧号由调用方写入
world.SetComponent(e, new Health { Value = 5 });

var change = log[log.Count - 1];
// change.Entity / Kind / Tick / Sequence / OldValue / NewValue：一次定位「哪帧、哪个系统、从多少变到多少」
world.UntrackChanges<Health>();                        // 关闭并丢弃记录
```

覆盖范围：`SetComponent` / `AddComponent` / `RemoveComponent`（Entity 与 int 两个重载）以及经由它们转发的 `SystemContext.Set`。
**不覆盖**：`AddComponentBatch` / `RemoveComponentBatch`、ECB 回放、`SetComponentRaw`，以及通过 `ref T` 就地改字段的写入。

缓冲定长环形，写满覆盖最旧，写入零分配；`TotalRecorded` 是累计条数（含已被覆盖的）。未注册的类型不记录、不分配。

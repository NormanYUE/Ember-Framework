# Ember User Manual

## Installation

### Method 1: Install by Package Name (Recommended)

1. Open your project's `Packages/manifest.json`
2. Add OpenUPM registry and dependency:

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

3. Save the file, Unity will automatically download and install

### Method 2: Install via Git URL

1. Open `Window > Package Manager`
2. Click `+` → `Install package from git URL`
3. Enter the following URL:

```
https://github.com/NormanYUE/Ember-Framework.git
```

> Dependencies: `com.unity.collections` 2.4.3+, `com.unity.mathematics` 1.3.2+

---

## Table of Contents

1. [Quick Start](#1-quick-start)
2. [Component Definition and Registration](#2-component-definition-and-registration)
3. [Entity Operations](#3-entity-operations)
4. [Systems](#4-systems)
5. [Queries](#5-queries)
6. [BufferHandle](#6-bufferhandle)
7. [Entity Dynamic Arrays (IBufferElement)](#7-entity-dynamic-arrays-ibufferelement)
8. [Singleton Entities](#8-singleton-entities)
9. [EntityCommandBuffer (ECB)](#9-entitycommandbuffer-ecb)
10. [Deferred Destruction](#10-deferred-destruction)
11. [SystemGroup](#11-systemgroup)
12. [Performance and Diagnostics](#12-performance-and-diagnostics)
13. [Architecture Overview](#13-architecture-overview)
14. [MCP Server](#14-mcp-server)
15. [Deterministic Random and Change Log](#15-deterministic-random-and-change-log)

---

## 1. Quick Start

### 1.1 Create ECSManager and Register Systems

```csharp
using Ember;

var manager = new ECSManager();
ECSManager.Active = manager; // Make this instance discoverable by Editor debugging tools and MCP

// Create Tickers (returns integer index, zero-overhead on hot paths)
int fixedIdx = manager.CreateTicker();
int updateIdx = manager.CreateTicker();
int lateIdx = manager.CreateTicker();

// Register systems on the appropriate Ticker
manager.GetTicker(fixedIdx).Register<MovementSystem>();
manager.GetTicker(updateIdx).Register<DamageSystem>();
manager.GetTicker(lateIdx).Register<CameraSystem>();
manager.GetTicker(updateIdx).Register<SpawnSystem>();
manager.Start();
```

### 1.2 Driving from Unity

```csharp
public class BattleBootstrap : MonoBehaviour
{
    private ECSManager m_Manager;
    private int m_FixedIdx, m_UpdateIdx, m_LateIdx;

    void Start()
    {
        m_Manager = new ECSManager();
        ECSManager.Active = m_Manager; // Make this instance discoverable by Editor debugging tools and MCP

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

## 2. Component Definition and Registration

### 2.1 Defining Components

Components must be `unmanaged` structs and must implement exactly one component-purpose interface: `IDataComponent`, `ITagComponent`, `ISingletonComponent`, or `IBufferElement`. You may define domain-specific subinterfaces for organizational purposes, e.g. `ICombatStateComponent : IDataComponent`; however, each concrete component must ultimately resolve to exactly one category branch.

| Interface | Semantics | Storage |
|-----------|-----------|---------|
| `IDataComponent` | Data component | Chunk SOA column, read/write |
| `ITagComponent` | Tag component | ComponentMask only, no data column, zero memory |
| `ISingletonComponent` | Singleton component | Same as data component, globally unique entity |
| `IBufferElement` | Buffer element | Per-entity dynamic array, multiple elements of the same type |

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
    // Tag component, zero fields, zero memory
}
```

### 2.2 Registering Components

`ComponentTypeId` is an internal type ID automatically managed by the framework. `ComponentMask` uses inline bits for the first 256 components and automatically expands beyond that — users never need to manually define enums or worry about capacity.

**Method 1: Source Generator auto-registration (Recommended)**

The framework includes a Source Generator that automatically scans the current assembly for `IComponent` implementations at compile time and generates registration code. Registration validates the component category; `ITagComponent` must be a zero-field struct.

```csharp
// Automatically invoked during World creation — no manual intervention required
```

During `World` creation, the generated registration code from loaded assemblies is called first; assemblies without generated registration code fall back to reflection-based scanning. Hot-reload assemblies loaded before `World` creation are automatically registered.

**Method 2: Manual registration**

```csharp
ComponentTypeRegistry.Register<Health>();   // → ComponentTypeId(1)
ComponentTypeRegistry.Register<Position>(); // → ComponentTypeId(2)
```

Registration is idempotent — re-registering the same type does not error and returns the already-assigned ID.

---

## 3. Entity Operations

### 3.1 Creation and Destruction

```csharp
World world = m_Manager.World;

// Create an empty entity
Entity entity = world.CreateEntity();

// Create an entity with initial components
var mask = new ComponentMask();
mask.Add<Health>();
mask.Add<Position>();
Entity player = world.CreateEntity(mask);

// Check if an entity is alive
if (world.Exists(player)) { ... }

// Immediate destruction
world.DestroyEntity(player);

// Deferred destruction (batched at end of frame, safe during iteration)
world.DestroyEntityDeferred(player.Index);

// Batch create: one archetype lookup + one row reservation, results written to destination
Entity[] workers = new Entity[1000];
world.CreateEntityBatch(mask, workers.Length, workers);

// Batch destroy: same semantics as per-entity; fast path when no buffers/parent-child/listeners
world.DestroyEntityBatch(workers);
```

### 3.2 Component Add / Remove / Get / Set

```csharp
// Add a component
world.AddComponent(entity, new Health { Current = 100, Max = 100 });

// Set component value
world.SetComponent(entity, new Health { Current = 80, Max = 100 });

// Get component reference (directly mutable)
ref var hp = ref world.GetComponent<Health>(entity);
hp.Current -= 10;

// Check for a component
if (world.HasComponent<Health>(entity)) { ... }

// Remove a component
world.RemoveComponent<DeadTag>(entity);

// Batch structural changes: prefer these when adding/removing the same component
// to a batch of entities at once
world.AddComponentBatch(entities, new Health { Current = 100, Max = 100 });
world.RemoveComponentBatch<DeadTag>(entities);
```

Use `SetComponent` when the entity already has the component. Use `AddOrSetComponent` when presence is uncertain. Tags have no storage, so `TryGetComponentRef<T>` returns `false` for a tag. Check its presence with `HasComponent<T>`.

Repeated batches can reuse the entity array and vacant rows. The pool keeps up to eight empty chunks per archetype by default. To free trailing empty chunks and pooled chunks, call `world.TrimExcess()` after queries and jobs finish. Later growth may allocate new storage.

### 3.3 High-Performance int Index Access

During system iteration, use `entityIndex` (Entity.Index) directly to avoid Exists checks:

```csharp
ref var hp = ref world.GetComponent<Health>(entityIndex);
world.SetComponent<Health>(entityIndex, newHp);

if (world.HasComponent<Health>(entityIndex)) { ... }

bool found = world.TryGetComponent<Health>(entityIndex, out var health);
```

### 3.4 Querying Entity Count

```csharp
int alive = world.GetAliveCount();
bool alive = world.IsAlive(entityIndex);
Entity entity = world.GetEntity(entityIndex); // index → Entity handle
```

### 3.5 Templates and Batch Instantiation

Registered `EntityTemplate` trees are frozen and precompiled. Keep using the existing API for one instance; for batches, reuse a caller-owned array so no result array is allocated per call:

```csharp
var projectileTemplate = new EntityTemplate("Projectile")
    .Add(new Position { X = 0, Y = 0 })
    .Add(new Velocity { X = 0, Y = 12 });

world.RegisterTemplate(projectileTemplate);

Entity projectile = world.Instantiate("Projectile");

var roots = new Entity[240]; // Keep and reuse this buffer
world.Instantiate("Projectile", roots.AsSpan());
```

The batch API validates entity limits, singleton ownership, and chunk budget once, then reserves rows for the final archetypes of the complete template tree. Created callbacks run only after each root has complete defaults and hierarchy. Creating or destroying entities, adding or removing components, and disposing the World are blocked during batch-created callbacks. If a listener throws, the current root remains committed and later roots are not created.

### 3.6 Versioned Entity Handles

`Entity` is `(Index, Version)` — two `int`s, 8 bytes total — so it fits directly into `NativeArray<Entity>` / `NativeHashSet<Entity>`. Destroying an entity increments the slot version and the index is later recycled, so **storing only the `int` index loses stale detection**.

```csharp
// Version-aware liveness: a recycled slot invalidates the old handle
if (world.IsAlive(handle)) { /* still the same entity */ }

// Or resolve to the current live handle in one call
if (world.TryResolve(handle, out var live))
    world.SetComponent(live, new Health { Value = 10 });
```

`world.IsAlive(int entityIndex)` keeps its original meaning (**slot occupied or not, version ignored**); use `IsAlive(Entity)` or `TryResolve` when you hold a handle. Passing a stale handle to `GetComponent` / `SetComponent` throws `InvalidOperationException` whose message carries `Entity(index, vN)` — it never silently resolves to the recycled entity.

---

## 4. Systems

### 4.1 System Base Classes

Use `SystemBase` and override `OnTick(SystemContext ctx)` for a general system. See section 4.9 for `ChunkPipelineSystem<TChunk>` when several Burst stages share the same columns.

Systems are registered to a specific Ticker via `ticker.Register<T>()`, and the user decides which Unity lifecycle drives each Ticker.

### 4.2 SystemContext Queries

The recommended approach is to override `OnTick(SystemContext ctx)` in `SystemBase`. `SystemContext` reuses the query cache, Chunk lists, column access caches, and automatically manages query traversal safety guards:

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

### 4.3 Columnar Chunk Iteration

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

### 4.4 Direct World Access

Access components directly through `SystemContext` without going through `ctx.World`:

```csharp
public class InputSystem : SystemBase
{
    protected override void OnTick(SystemContext ctx)
    {
        var world = ctx.World;
        var dt = ctx.DeltaTime;
        // ctx.Get<T>(entity) / ctx.Set<T>(entity, value) are equivalent to
        // ctx.World.GetComponent / SetComponent
    }
}
```

`ctx.Get<T>(entity)`, `ctx.Set<T>(entity, value)`, `ctx.Has<T>(entity)` are zero-overhead shortcuts for `ctx.World.GetComponent` etc.

### 4.5 ComponentPack

When a system needs to pack query results into a contiguous array for high-frequency computation and then write results back to component columns in bulk, use `SystemContext.Pack<TItem, TAdapter>()`. Pack reuses the compiled query, column accessors, internal item array, and chunk ranges; `Build()` and `WriteBack()` do not recreate the pack object each frame.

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

`Read<T>()` can only read components declared as `Read<T>()` in the adapter's `Describe()`, and `Write<T>()` can only write components declared as `Write<T>()`. No structural changes may occur between `Build()` and `WriteBack()` — otherwise `WriteBack()` throws an explicit exception.

### 4.6 Structural Change Rules

Ordinary systems do not need to declare component access patterns or whether they perform structural changes. The Ticker conservatively executes systems in registration order by default, guaranteeing that one system's changes are visible to the next.

The only rule to remember: do not create/destroy entities or add/remove components directly during `SystemContext.QueryChunks(...)`, `EcsAPI.Query(...).AsRows()`, or any other query traversal. When structural changes are needed mid-iteration, record them to a list or `EntityCommandBuffer` first, then execute after the iteration finishes.

**Exception**: `ctx.CreateEntity()` can safely create entities during iteration, immediately returning a real `Entity` (chunk placement is automatically deferred to the end of the current query iteration). See Section 4.7.

### 4.7 Creating Entities During Iteration

`ctx.CreateEntity()` allows creating entities during query traversal and immediately obtaining a real `Entity` reference — solving the problem where ECB temporary IDs cannot be stored in component data. The entity index and version are assigned immediately; chunk placement is automatically performed when the `foreach` loop ends.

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

                // Create directly inside the foreach body, get a real Entity
                var minion = ctx.CreateEntity(minionMask);
                ctx.ECB.AddComponent(minion, new Minion { Owner = chunk.EntityAt(i) });
                squads[i].MinionA = minion; // Real ID stored immediately
            }
        }
        // ← foreach ends, minion is automatically placed in chunk, visible to subsequent queries in this system
    }
}
```

Constraints: within the current `foreach` body, you cannot call `GetComponent` / `SetComponent` on pending entities — the entity's initial state should be set via `ctx.ECB`, which the system will play back after the Tick completes. `ctx.CreateEntity()` also accepts an optional `ComponentMask` parameter to specify the initial archetype.

### 4.8 Parallel Systems (JobSystem&lt;TJob&gt;)

Inherit from `JobSystem<TJob>`, declare read/write access, and implement `CompileJob`; Ember schedules the job across Chunks through Unity Jobs. When the consumer compilation directly references `Unity.Burst`, the Source Generator emits a non-generic Burst entry point for each concrete system. The steady-state Tick path reuses a cached delegate and scheduling buffers with **zero managed allocation**.

An asmdef containing Ember job systems must reference Burst explicitly. Unity asmdef references are not transitive, so installing `com.unity.collections` alone does not make `Unity.Burst` visible to the generator:

```json
{
  "references": [
    "Ember",
    "Unity.Collections",
    "Unity.Burst"
  ]
}
```

The default `Auto` policy generates Burst entry points when `Unity.Burst` is visible and otherwise uses the compatible generic Unity Jobs path. Select a policy at assembly or system scope when explicit behavior is required:

```csharp
// These are mutually exclusive examples; select one per assembly.
[assembly: EmberJobCompilation(EmberJobCompilationMode.Auto)]
// [assembly: EmberJobCompilation(EmberJobCompilationMode.Managed)]
// [assembly: EmberJobCompilation(EmberJobCompilationMode.Burst)]
// [assembly: EmberJobCompilation(EmberJobCompilationMode.BurstHotUpdate, "battle-jobs-v1")]
```

`Burst` and `BurstHotUpdate` never silently fall back: a missing direct Burst reference or unavailable generated entry point produces a clear error. A concrete generic system cannot produce one unique non-generic entry point; `Auto` warns and falls back, while explicit Burst policies report an error. Add a non-generic concrete subclass when Burst is required.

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

        // meta contains BufferPtr, EntityCount, Comp0-3Offset/Stride
        // Column slots use a stable assembly-name + component-metadata-name order
        public void Execute(ChunkJobMeta meta, int chunkIndex)
        {
            // Source Generator auto-generates MovementSystemChunkMeta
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

**Class hierarchy:**
```
EcsSystem (shared lifecycle)
  ├── SystemBase       — OnTick manual loop (single-threaded)
  └── JobSystemBase     — DeclareAccess (base class, for testing)
       └── JobSystem<T>  — CompileJob → IJobParallelFor (zero allocation)
```

**Scheduling path:** with Burst available, Ember uses the generated concrete non-generic `IJobParallelFor`; otherwise it uses the compatible `ChunkJobWrapper<TJob>` path. Both reuse `ChunkJobScheduleCache` with no per-frame delegates, closures, or boxing.

**HybridCLR:** use regular `Burst` for AOT assemblies; use `Managed` for standard hot-update assemblies, which remain scheduled through Unity Jobs without Burst compilation; HybridCLR editions that support hot-update Burst can use `BurstHotUpdate`. Increment the version salt when an external Burst dependency changes, for example from `battle-jobs-v1` to `battle-jobs-v2`.

`SystemBase` with undeclared access automatically adopts a conservative strategy (mutually exclusive with all other systems).

### 4.9 Running several Burst stages over one query

Use `ChunkPipelineSystem<TChunk>` when several stages work on the same entities. Each tick, Ember calls `BindChunk` once per nonempty chunk, reuses the descriptor list, and calls `ExecutePipeline` once. Empty results still invoke the callback with both counts at zero. Cache a fixed query in `OnPipelineCreate`. Release your own resources in `OnPipelineDestroy`, which also runs if creation fails partway through.

This example uses `Position` and `Health` from section 2. Place each declaration in its own C# file in the consuming Unity assembly. Import `Ember`, `Unity.Burst`, `Unity.Collections` and `Unity.Jobs` as needed. Register with `ticker.Register<MovePipeline>()`.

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

- `BindRead<T>` requires a read-only column. `BindWrite<T>` allows in-place writes. `BindOptionalRead<T>` returns a view with `IsCreated == false` for absent data and still requires declared read access. Tags have no column.
- `[ReadOnly]` applies to the descriptor array. Unity cannot check aliases to the borrowed columns. Chain stages with JobHandle dependencies and complete every job before returning or throwing. Never keep views across ticks. Defer structural changes through `ctx.ECB`.
- Indexers check bounds by default. Only use `UnsafeRows` after establishing that the columns belong to the same chunk, optional data is present and row indices are valid. Stale or out-of-bounds access can corrupt memory.
- To pack by bucket, put the counts in an `offsets` array with at least `bucketCount + 1` slots. Call `BucketPacking.TryBuildEnds(offsets, bucketCount, itemCount)` and then call `PushReverse(offsets, bucketCount, bucket, items, item)` serially in input order. Supply exactly the declared number of items per bucket. The resulting range for bucket b is `[offsets[b], offsets[b + 1])`, in reverse insertion order.

## 5. Queries

Ember provides the following query entry points — choose by context:

| Context | Entry Point | Notes |
|---------|-------------|-------|
| **Inside a System** | `ctx.QueryChunks<A, B>()` | Primary choice, used every frame |
| **Outside Systems (one-shot)** | `EcsAPI.Query(world).Read<A>().AsRows()` | Initialization or ad-hoc queries |
| **Cached query object** | `new EntityQuery(mask)` → `world.GetChunks()` | Reuse across Ticks to avoid rebuilding |

**Constructing an EntityQuery** — use the `EntityQuery.With<T>()` chainable builder:

```csharp
var query = EntityQuery.With<Health, Position>().None<DeadTag>().Build();
```

`EntityQueryBuilder` is a struct — pass by value with no allocation.

### 5.1 External Queries (QueryBuilder + EcsAPI)

Use `EcsAPI.Query()` outside of systems or in custom logic:

```csharp
World world = m_Manager.World;

// Iterate all entities with Health
foreach (var row in EcsAPI.Query(world).Read<Health>().AsRows())
{
    ref readonly var hp = ref row.RO<Health>();
    Debug.Log($"Entity {row.Entity}: HP = {hp.Current}");
}

// Read-write query
foreach (var row in EcsAPI.Query(world).Write<Health>().AsRows())
{
    ref var hp = ref row.RW<Health>();
    hp.Current = Mathf.Min(hp.Current + healAmount, hp.Max);
}

// Chunk-level iteration (more efficient)
foreach (var chunkView in EcsAPI.Query(world).Read<Position>().AsChunks())
{
    var positions = chunkView.Column<Position>();
    for (int i = 0; i < chunkView.Count; i++)
    {
        ref readonly var pos = ref positions[i];
        // ...
    }
}

// Read-write query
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

### 5.2 QueryBuilder Method Reference

| Method | Effect |
|--------|--------|
| `Read<T>()` | Adds component to All mask + Read mask |
| `Write<T>()` | Adds component to All mask + Write mask |
| `Build()` | Returns an EntityQuery |
| `Compile()` | Returns a CompiledQuery |
| `AsRows()` | Returns row-level enumeration (foreach) |
| `AsChunks()` | Returns Chunk-level enumeration (foreach) |

---

## 6. BufferHandle

A dynamically-sized array managed through `BufferHandle` references from a global pool. Suitable for shared data pools (frame data caches, event queues). **Not bound to a specific entity** — backed by `BufferStore<T>` (NativeList) storage, accessed via handle.

> If you need **per-entity** dynamic arrays, see Section 7 (IBufferElement).

### 6.1 Creation and Destruction

```csharp
World world = m_Manager.World;

// Create a buffer — note: its **logical length is 0**, only the capacity is 16
BufferHandle damageLog = world.CreateBuffer<DamageRecord>(initialCapacity: 16);

// If you want N elements ready to index, use this instead
BufferHandle health = world.CreateSizedBuffer<float>(entityCount);

// Destroy a buffer
world.DestroyBuffer<DamageRecord>(damageLog);
```

### 6.2 Read and Write Operations

```csharp
// Add an element
world.AppendBufferElement(damageLog, new DamageRecord { Target = entity, Amount = 50 });

// Read
BufferSpan<DamageRecord> span = world.GetBuffer<DamageRecord>(damageLog);
for (int i = 0; i < span.Length; i++)
{
    ref readonly var record = ref span[i];
    Debug.Log($"Damage: {record.Amount}");
}

// Set an element
world.SetBufferElement(damageLog, 0, newRecord);

// Remove an element (swap-back with last)
world.RemoveBufferElementAtSwapBack(damageLog, 0);

// Clear
world.ClearBuffer<DamageRecord>(damageLog);

// Set length in one call (grows capacity as needed, grown region zero-filled)
// Note: resizing may relocate addresses — must be called before scheduling any Job
world.ResizeBuffer<DamageRecord>(damageLog, 1024);

// Get length
int len = world.GetBufferLength<DamageRecord>(damageLog);
```

### 6.3 Direct Pointer Access via BufferSpan

```csharp
BufferSpan<DamageRecord> span = world.GetBuffer<DamageRecord>(damageLog);
unsafe
{
    DamageRecord* ptr = span.UnsafePtr;
    for (int i = 0; i < span.Length; i++)
    {
        // Direct pointer operations, zero overhead
    }
}
```

---

## 7. Entity Dynamic Arrays (IBufferElement)

`IBufferElement` allows **each entity** to independently carry multiple elements of the same type — analogous to per-entity dynamic arrays. Suitable for skill lists, damage queues, buff stacking, etc.

Storage is the **same** `BufferStore<T>` as Section 6 (native `NativeList<T>` + range handles). The only difference is who holds the handle: for handle-based buffers you hold it and destroy it explicitly; for entity buffers the World holds it and releases it on `DestroyEntity`. Growth, removal and fragmentation behaviour are therefore identical, and growing an entity buffer allocates no managed memory.

### 7.0 API Family Mapping

Handle-based (Section 6, shared pool) and entity-based (Section 7, per-entity) methods use different prefixes so the two never collide:

| Semantics | Handle-based | Entity-based |
| --- | --- | --- |
| View | `GetBuffer(handle)` → `BufferSpan<T>` | `GetEntityBuffer(entity)` → `BufferElementAccessor<T>` |
| Append | `AppendBufferElement(handle, v)` | `AppendEntityBufferElement(entity, v)` |
| Set | `SetBufferElement(handle, i, v)` | `SetEntityBufferElement(entity, i, v)` |
| Remove (swap-back) | `RemoveBufferElementAtSwapBack(handle, i)` | `RemoveEntityBufferElementAt(entity, i)` |
| Clear | `ClearBuffer(handle)` | `ClearEntityBuffer(entity)` |
| Length | `GetBufferLength(handle)` | `GetEntityBufferCount(entity)` |
| Create / destroy | `CreateBuffer` / `DestroyBuffer` | tied to entity creation/destruction |

> The old `GetBufferElement` / `AddBufferElement` / `RemoveBufferElementAt` / `ClearBufferElements` / `GetBufferElementCount` names remain as `[Obsolete]` forwarding aliases for compatibility. Removal is deferred to the next major version.

### 7.1 Preallocated Job/Burst views

`BufferView<T>` is a fixed-capacity native lease that can be stored in a Unity Job. `TryAppend` returns `false` when full and never grows storage inside the loop. `RemoveAtSwapBack` does not preserve order. Reserve capacity, acquire/release the lease and schedule Jobs outside the per-element loop.

```csharp
var handle = world.CreateBuffer<long>(initialCapacity: 100_000);
world.ReserveBufferCapacity(handle, 100_000);   // freeze this buffer during setup so storage never relocates
// Or freeze the whole store: world.ReserveBufferStoreCapacity<long>(200_000);
// Release when done: world.ReleaseBufferStoreCapacityReservation<long>();

var view = world.GetBufferView<long>(handle);
world.AssertBufferViewValid(view);              // explicit pre-schedule check (IsBufferViewValid returns bool)
try
{
    var job = new FillBufferJob { View = view };
    job.Schedule().Complete();
}
finally
{
    world.ReleaseBufferView(view);
}

// Keep Job source in a Unity-compiled consumer assembly.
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

Entity accessors also expose `AcquireView()` / `ReleaseView(view)` over the same storage. A serial `IJob` may append/remove elements. An `IJobParallelFor` may only access distinct fixed indices within a length established before scheduling; parallel length changes are not supported.

While a lease is outstanding, corresponding World/accessor mutations, entity destruction and World disposal are rejected. Complete the Job before releasing its view. With Unity native collection safety checks enabled, disposing the token early or accessing an in-use view from the main thread is also rejected. Players with these checks disabled still require the caller to obey dependencies and release order. `UnsafePtr` explicitly bypasses checks: do not access escaped pointers after releasing the lease or storage, or concurrently with a Job that uses them.

Report checked indexing, batch pointer access and Burst kernels separately; their results do not represent repeated World API calls. Native memory still has allocation/disposal costs. A zero-GC preallocated operation window excludes initialization, growth and lease acquisition.

### Defining Buffer Elements

```csharp
public struct DamageRecord : IBufferElement
{
    public Entity Source;
    public float Amount;
}
```

### Using Buffer Elements

```csharp
var entity = world.CreateEntity();

// Append elements (the buffer is created on demand and grows by powers of two)
world.AppendEntityBufferElement(entity, new DamageRecord { Source = attacker, Amount = 50 });
world.AppendEntityBufferElement(entity, new DamageRecord { Source = attacker, Amount = 30 });

// Get the accessor: Add / RemoveAt / Clear and the indexer live on it
BufferElementAccessor<DamageRecord> buffer = world.GetEntityBuffer<DamageRecord>(entity);
buffer.Add(new DamageRecord { Source = attacker, Amount = 10 });
buffer[0] = new DamageRecord { Source = attacker, Amount = 100 };   // value semantics: assign the whole element
int count = buffer.Length;

// Hot loop: take a snapshot span (re-acquire after add/remove/growth)
var span = buffer.AsSpan();
for (int i = 0; i < span.Length; i++)
    span[i].Amount *= 2;

// Remove (swap-back, order is not preserved) and clear
buffer.RemoveAt(0);
buffer.Clear();

// The World-level one-shot calls are also available
int n = world.GetEntityBufferCount<DamageRecord>(entity);
world.RemoveEntityBufferElementAt<DamageRecord>(entity, 0);
world.ClearEntityBuffer<DamageRecord>(entity);
```

Buffer elements are automatically cleaned up when the entity is destroyed.

---

## 8. Singleton Entities

Singleton entities store globally shared data (game state, configuration, etc.).

### 8.1 Defining Singleton Components

```csharp
public struct GameState : ISingletonComponent
{
    public int Score;
    public float TimeRemaining;
}
```

Only one entity instance of a given singleton component type is allowed globally.

### 8.2 Using Singletons

```csharp
World world = m_Manager.World;

// Get or create (auto-creates if it does not exist)
Entity stateEntity = world.GetOrCreateSingleton<GameState>();

// Read and write
ref var state = ref world.GetComponent<GameState>(stateEntity);
state.Score += 10;

// Get only (throws if not found)
Entity e = world.GetSingleton<GameState>();

// Safe get
if (world.TryGetSingleton<GameState>(out Entity e))
{
    ref var s = ref world.GetComponent<GameState>(e);
}
```

---

## 9. EntityCommandBuffer (ECB)

ECB collects structural changes (create/destroy entities, add/remove components) during iteration and plays them back in bulk after iteration finishes.

> **Important**: Within a system, prefer using `SystemBase.ECB` — the framework automatically plays it back and disposes it after the current system Tick completes. Only create a manual ECB via `World.Playback(ecb)` when you are outside a system or need custom playback timing.

### 9.1 Using the Automatic ECB in Systems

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

After the system Tick completes normally, the framework automatically plays back the `ECB` and disposes it. If the system throws an exception, the automatic ECB recorded for that frame is not played back.

### 9.2 Manual ECB

Use manual ECB when outside a system or when custom playback timing is needed:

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

Playback failure throws an exception by default, ensuring structural change errors are not silently ignored.

### 9.3 Creating Temporary Entities

```csharp
EntityCommandBuffer ecb = world.CreateCommandBuffer();

// Create a temporary entity (returns a temporary handle with a negative Index)
Entity tempEntity = ecb.CreateEntity(ComponentMask.Empty);
ecb.AddComponent(tempEntity, new Health { Current = 100, Max = 100 });

// Automatically mapped to a real Entity during playback
```

---

## 10. Deferred Destruction

### 10.1 Marking for Destruction

```csharp
// Mark during iteration (not destroyed immediately)
world.DestroyEntityDeferred(entityIndex);
```

### 10.2 Checking Pending Destruction

```csharp
// During system iteration, the framework automatically skips entities pending destruction
// Manual check:
if (world.CachedNeedRemoveIndices.Contains(entityIndex))
{
    // This entity has been marked for deferred destruction
}
```

### 10.3 Batch Processing

```csharp
world.TryGetDeferredDestroyEntities(out BufferSpan<int> entities);
for (int i = 0; i < entities.Length; i++)
{
    int entityId = entities[i];
    // Process entities pending destruction
}

// Clear markers (call at end of frame)
world.ClearDeferredDestroyEntities();
```

### 10.4 Skipping Pending-Destroy Entities During Iteration

Entities marked for deferred destruction but not yet destroyed still appear in query results for the rest of the frame. Skip them explicitly when you need "only entities that will still be there":

```csharp
foreach (var row in query.AsRows().WithoutPendingDestroy())
    row.RW<Velocity>() = ...;
```

This is a **row-level** filter (one marker lookup per row) and is off by default. `EntityQuery`'s `All/Any/None` are archetype-level conditions while pending destroy is a per-entity marker, so it cannot be expressed as a query condition. The check routes through `world.ContainsDeferredDestroyEntity(entity)`, which is itself version-aware.

### 10.5 Pre-Destroy Hook

```csharp
protected override void OnEntityDestroying(Entity entity)
{
    // Entity is still alive and components are readable: book keeps, move data, resolve drops
    ref readonly var loot = ref ctx.Read<LootTable>(entity);
}
```

Runs **before** teardown (`Alive=false`, `Version++`, row removed from the chunk), so component data is readable. Structural changes are rejected while the hook runs (they throw `InvalidOperationException`) — record them in the `ECB` and let playback apply them at the end of the system tick.

`OnEntityDestroyed` remains the **post**-teardown notification: it only tells you the entity is gone and cannot read data. Do not mix the two. Systems overriding the new hook surface as `hooks.entityDestroying` in `system_status` / `get_system_info`.

---

## 11. SystemGroup

### 11.1 Defining a System Group

`SystemGroup` registers multiple systems to the same Ticker for convenient batch registration. Groups can be nested.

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

### 11.2 Nested Groups

```csharp
public class GameplayGroup : SystemGroup
{
    public override void Configure(SystemTicker ticker)
    {
        ticker.Register<MovementGroup>();   // Nested sub-group
        ticker.Register<CombatGroup>();     // Nested sub-group
        ticker.Register<AudioSystem>();     // Individual system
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

### 11.3 Registration and Execution Order

```csharp
var manager = new ECSManager();
int updateIdx = manager.CreateTicker();
var updateTicker = manager.GetTicker(updateIdx);
updateTicker.Register<GameplayGroup>();   // Expands to: PhysicsSystem → MovementSystem → DamageSystem → HealthSystem → AudioSystem
manager.Start();
```

Registration order is execution order. `SystemGroup` allows you to clearly organize the system hierarchy while maintaining precise execution order control.

### 11.4 Reusable System Lists (SystemProfile)

`SystemProfile` describes a copyable system list that can be edited with add/remove/replace operations. It is useful for "base gameplay profile + test/platform/mode variants"; `SystemGroup` remains the better fit for fixed code-side composition and nested expansion.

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

`ApplyProfile` constructs all systems in the profile before registering them into the ticker, so construction failures do not leave partially registered ticker state. `SystemProfile` does not accept `SystemGroup` entries directly; expand groups into leaf systems before adding them to a profile.

Tooling and editor paths can use `ticker.Register(typeof(MySystem))` for dynamic registration. Regular runtime code should still prefer `Register<T>()`; if `Register(Type)` is used in IL2CPP + managed stripping builds, the consuming project must preserve the target system's public parameterless constructor.

---

## 12. Performance and Diagnostics

### 12.1 Hot Path Recommendations

Prefer using `Chunk.GetColumn<T>()` for columnar read/write within systems. `World.GetComponent<T>(Entity)` and `World.GetComponent<T>(int)` are fine for occasional random access; when processing batched results from a query, do not repeatedly call `World.GetComponent` in inner loops.

Structural changes trigger archetype migration, shared component copying, old chunk swap-back, and entity record updates. When adding or removing the same component on a batch of entities, prefer:

```csharp
world.AddComponentBatch(entities, value);
world.RemoveComponentBatch<MyComponent>(entities);
```

`ITagComponent` has no data column, but adding/removing a tag is still a structural change. Do not express high-frequency state toggling through frequent tag add/remove; prefer a `bool` or `enum` field in a regular data component.

### 12.2 ComponentMask API

`ComponentMask` is a mutable struct. `With<T>()` / `Without<T>()` **modify the current variable and return it** — this is a performance optimization (avoiding struct copies), but means they are impure: calling `With<T>()` on an existing variable mutates it. Suitable for chaining to construct a new mask:

> Warning: `With<T>()` / `Without<T>()` mutate in place. To derive a new mask from an existing one, use `WithAdded<T>()` / `WithRemoved<T>()` (copy then modify).

```csharp
var queryMask = new ComponentMask()
    .With<Health>()
    .With<Position>();
```

If you need to derive a new mask from an existing mask, do not call `With<T>()` directly on the original variable. Use the non-mutating APIs:

```csharp
var baseMask = new ComponentMask().With<Health>();
var energyMask = baseMask.WithAdded<Energy>();
var withoutEnergy = energyMask.WithRemoved<Energy>();
```

When you explicitly intend in-place mutation, use:

```csharp
baseMask.Add<Position>();
baseMask.Remove<DeadTag>();
```

### 12.3 ProfilerMarker

The framework includes built-in Unity Profiler markers, but profiling marker code is excluded from production builds by default to avoid running analysis logic unnecessarily. Enable profiling with the MSBuild property:

```bash
dotnet build -c Release /p:EmberEnableProfiling=true
```

When enabled, marker names are stable for easy Unity Profiler filtering:

- `Ember.World.GetChunks`
- `Ember.QueryCache.Rebuild`
- `Ember.World.MigrateEntity`
- `Ember.Chunk.MoveEntityTo`
- `Ember.Chunk.RemoveAtSwapBack`
- `Ember.World.AddComponent`
- `Ember.World.RemoveComponent`
- `Ember.SystemTicker.Tick`

### 12.4 Microbenchmarks

The repository includes a framework microbenchmark project:

```bash
dotnet build tests/Performance/Ember.Performance.csproj -c Release
```

Benchmarks cover component read/write, chunk column access, query cache, AddComponent/RemoveComponent, tag add/remove, batch structural changes, ComponentPack, and GC allocation. Benchmarks use real `World` / `Chunk` / `Unity.Collections.NativeArray` paths. Actual profiling requires a Unity-compatible runtime; plain .NET CLI can compile the project but cannot execute Unity native ECall-backed `NativeArray` allocations. Cached queries, chunk column reads/writes, and warmed ComponentPack build/write should maintain 0 GC.

### 12.5 Single-Entity Diagnostics and Query Explanation

```csharp
var view = world.Describe(entity);
// -> Alive / Version / Placed / ArchetypeIndex / ChunkIndex / Row / ComponentNames

var why = QueryExplainer.Explain(world, EntityQuery.With<Position, Velocity>().Build(), entity);
// why.Matched      : whether the query matches
// why.MissingAll   : component names missing from All
// why.BlockedByNone: component names that None excludes
// why.Reason       : one-line reason, safe to log
```

`Describe` returns `Alive=false` plus the **current slot version** for a stale handle and never exposes the current occupant's component names. `QueryExplainer` distinguishes "index out of range (never existed)", "version mismatch (destroyed or recycled)", and "alive but not yet placed (created during iteration)". Both are diagnostic-path calls, not hot path.

### 12.6 Dependency Edge Reasons and Runtime Access Validation

Every edge from `SystemTicker.GetDependencyGraphDebugView()` now carries a reason:

```csharp
var graph = ticker.GetDependencyGraphDebugView();
foreach (var layer in graph.Layers)
    foreach (var edge in layer.Edges)
        Debug.Log($"{edge.FromIndex}->{edge.ToIndex} {edge.Reason} {edge.ConflictType.Value}");
// Reason: UndeclaredAccess / StructuralChanges / MaskConflict
```

Access validation (actual access vs `DeclareAccess`) is recorded while the debug window is open or `EmberEditorGuard.ForcePerfCollect` is true:

```csharp
var results = ticker.GetAllValidationResults();
// MissingReads / MissingWrites / OverDeclaredReads / OverDeclaredWrites / MissingStructuralChanges
```

The matching Editor command is `validate_access`, which also accepts a `tickerIndex` filter.

---

## 13. Architecture Overview

### 13.1 Storage Model

```
ECSManager (system management)
 ├── CreateTicker()             Create a Ticker, returns index
 ├── GetTicker(index)           Get Ticker instance
 ├── Start()                    Create World, initialize all Tickers
 ├── Tick(index, dt)            Drive the specified Ticker (integer index, zero overhead)
 ├── Dispose()                  Clean up Tickers + World
 └── World                      ECS data container
      ├── EntityRecord[]         Entity → Archetype/Chunk mapping
      ├── Archetype[]            Component combination templates
      │    ├── ArchetypeLayout   Type → column index/offset O(1) lookup
      │    └── Chunk[]           128 entities / chunk, SOA layout
      │         └── NativeArray<byte>   Contiguous memory, partitioned by component type (Tags have no data column)
      ├── QueryCache             Query cache (dictionary lookup by EntityQueryKey, invalidated by Archetype version)
      ├── BufferStore<T>         Dynamic buffer pool
      ├── BufferElement          Entity-level dynamic arrays (IBufferElement)
      └── Singleton              Singleton entity mapping

SystemTicker (system scheduling)
 ├── Register<T>()             Register system/group
 ├── Init()                    Call OnCreate
 ├── Tick(world, dt)            Conservative execution in registration order:
 │    ├── Call OnTick
 │    └── Auto-playback system ECB after successful completion
 └── Dispose()                 OnDestroy + cleanup
```

### 13.2 Component Type Semantics

| Type | Storage | Queryable | Data Access |
|------|---------|-----------|-------------|
| `IDataComponent` | Chunk SOA column | Yes | `GetComponent<T>` / `GetColumn<T>` |
| `ITagComponent` | ComponentMask only | Yes | No (throws) |
| `ISingletonComponent` | Same as data component | Yes | Globally unique entity |
| `IBufferElement` | Per-entity dynamic array | No | `GetBufferElement<T>` |

### 13.3 System Scheduling

```
ECSManager.CreateTicker()
  → Creates a SystemTicker instance, returns an integer index

ticker.Register<T>()
  → Triggers component type registration (full assembly scan of ComponentTypeRegistry + Seal)
  → SystemGroup subclasses expand via Configure(this)
  → SystemBase subclasses are **constructed immediately** (field initializers run here)
    and added to the pending registration list

ECSManager.Start()
  → Creates a World instance (component types are already registered and sealed,
    so no second scan happens)
  → Calls each Ticker.Init() → OnCreate()

ECSManager.Tick(index, dt)
  → ticker.Tick(world, dt)
  → Executes systems sequentially:
     1. Enter system safety context
     2. Call OnTick
     3. Auto-playback ECB after system completes successfully
     4. Exit system safety context

ECSManager.TickerCount
  → Returns the number of created tickers, useful for tools/diagnostics validating tickerIndex

Structural changes are only prohibited during query traversal; when structural modifications
are needed mid-iteration, record them to the system `ECB` or a temporary list first, then
execute after iteration finishes.

ECSManager.Dispose()
  → Ticker.Dispose() → OnDestroy()
  → World.Dispose() → Clean up ECS data
```

### 13.4 Key Type Relationships

```
IComponent
  ↓ categorized as
IDataComponent / ITagComponent / ISingletonComponent / IBufferElement
  ↓ registered with
ComponentTypeRegistry (Type ↔ ComponentTypeId + Size/Alignment + Kind)
  ↓ referenced by
ComponentMask (inline 256-bit + dynamic extra words) + EntityQuery (All/Any/None)
  ↓ matched against
Archetype.Layout (O(1) lookup) → Chunk[] → ChunkColumn<T>
  ↓ iterated by
SystemBase / SystemContext
```

---

## 14. MCP Server

The MCP Server lets AI coding assistants (Claude Code, Codex, etc.) directly operate on a running ECS World via the standard [Model Context Protocol](https://modelcontextprotocol.io) — query entities, inspect Archetypes, modify components, all automated by AI without writing manual debug scripts.

### MCP Intelligent Diagnostics

Ember deeply integrates MCP, allowing AI agents to read and write the running Unity ECS world through 50+ `ember_execute` commands.

**Three Diagnostic Capabilities:**

| | |
|---|---|
| **🔍 Live Inspection** | `get_entity_full`, `query_entities`, `get_archetypes` — see inside the runtime ECS world |
| **📊 Performance Profiling** | `perf_summary` — one-click sampling with `trackingMode="total"` for low-intrusion total timing or default `trackingMode="systems"` for per-system breakdown; `system_status` — per-system avg/max Tick times |
| **🛠️ Runtime Intervention** | `add_component`, `set_singleton`, `safe_write_batch` — modify runtime data without writing code |

**Diagnostic in Action:**

```
User: "Help me analyze performance"
```

AI calls `perf_summary`, samples 10 frames, and produces a complete report in under a minute — system timing breakdown, parallel layer topology, Archetype fragmentation analysis, prioritized optimization recommendations with projected improvements. One `InteractionBuild` system consuming 91% of the frame budget prompts AI to suggest parallelizing Pack.Build and spatial-hashing Grid.Apply, projecting total tick reduction from 9.4ms to 3-5ms.

No breakpoints, no log diving. One conversation for diagnosis + solution + verification.

### 14.1 Architecture Overview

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

- **EmberBridge**: A TCP server inside the Unity Editor that automatically scans ports 9090-9099 for an available one, dispatches requests to the main thread for execution, and returns results over TCP. The Bridge writes `~/.ember/ember-status-{projectHash}.json` with the current port, project root, `ready/reloading/port_busy` state, and heartbeat timestamp
- **MCP Server** (`ember-mcp`): A .NET console application installed as the `Ember.Mcp.Server` NuGet global tool, serving as the standard MCP protocol adaptation layer between the AI client and Unity. The server discovers Unity Bridge instances from `~/.ember/ember-status-{projectHash}.json`; Unity reloads, port changes, and initially disconnected sessions recover automatically. `Tools~/Ember.Mcp.Server.dll` remains only as a transition fallback
- **Security model**: Write access is enforced on the Unity side by command type and Play Mode state. Read operations can run in Edit Mode; creating/destroying entities, adding/removing components, and writing components require Play Mode.

### 14.2 Installation and Configuration

#### 14.2.1 Unity Side (EmberBridge)

Open the Ember MCP window: **`Window > Ember > MCP`**

The status bar at the top displays the current state:

- `● Connected` (green) — MCP Server connected, ready to process requests
- `◉ Waiting` (yellow) — Bridge started, waiting for client connection
- `○ Stopped` (gray) — Bridge not running

Click **`Start`** to begin TCP listening, **`Stop`** to shut down. If you want the Bridge to start automatically each time you open the Unity project, enable `AutoStart` in the **`Settings`** foldout.

> The Bridge runs only in the Unity Editor. Read operations do not require Play Mode, but write operations (create/destroy entities, add/remove components) must be performed in Play Mode.

#### 14.2.2 Environment Requirements

`Ember.Mcp.Server` is a .NET global tool. The current target framework is **.NET 9**. Before installing or running it, make sure the environment provides:

| Dependency | Requirement |
|------------|-------------|
| Unity | `com.ember.ecs` installed and EmberBridge running in the Unity Editor |
| .NET | .NET 9 SDK or Runtime installed; `dotnet --info` should show a .NET 9 runtime |
| PATH | `ember-mcp` is in the global tool directory, usually `~/.dotnet/tools` |
| Non-interactive launch | GUI clients such as Codex, Claude Code, or OpenCode may not read shell startup files; set `DOTNET_ROOT` and `PATH` explicitly when needed |

Common macOS/Linux setup:

```bash
export DOTNET_ROOT="$HOME/.dotnet"
export PATH="$HOME/.dotnet:$HOME/.dotnet/tools:$PATH"
```

If the AI client is not launched from a shell, set equivalent environment variables in the client's MCP server configuration, or use the absolute path to `ember-mcp`, for example `~/.dotnet/tools/ember-mcp`.

#### 14.2.3 MCP Server Installation

Install the global MCP Server first:

```bash
dotnet tool install -g Ember.Mcp.Server
```

Update an existing install:

```bash
dotnet tool update -g Ember.Mcp.Server
```

Verify the installation:

```bash
ember-mcp --version
ember-mcp list-instances
```

`ember-mcp --version` should print the current package version. `list-instances` reads `~/.ember/ember-status-*.json` and lists running Unity Bridge instances. An empty list usually means the Unity MCP window has not started the Bridge.

#### 14.2.4 AI Client Configuration

AI client configuration is managed by each client. Example for Codex:

```toml
[mcp_servers.ember]
command = "ember-mcp"
args = ["stdio"]
startup_timeout_sec = 10
```

If the client cannot inherit the shell environment, add environment variables to the client config when supported:

```toml
[mcp_servers.ember]
command = "ember-mcp"
args = ["stdio"]
startup_timeout_sec = 10

[mcp_servers.ember.env]
DOTNET_ROOT = "/Users/your-name/.dotnet"
PATH = "/Users/your-name/.dotnet:/Users/your-name/.dotnet/tools:/usr/bin:/bin:/usr/sbin:/sbin"
```

The Ember MCP window no longer writes AI-client configuration. If an existing configuration still launches `Tools~/Ember.Mcp.Server.dll`, migrate it manually to the global `ember-mcp stdio` command above.

#### 14.2.5 Project-Level Skills

In the Ember MCP window **`Skills`** foldout, use the `Install For` dropdown to choose the target AI tool, then click `Install/Reinstall` for each Skill.

| AI Tool | Project-level install directory |
|---------|---------------------------------|
| Codex | `.agents/skills/<skill>/SKILL.md` |
| Claude Code | `.claude/skills/<skill>/SKILL.md` |
| OpenCode | `.opencode/skills/<skill>/SKILL.md` |

Skills are project-level files intended to be committed and shared with the Unity project. Restart the selected AI client after installation.

**Launch arguments:**

| Argument | Description |
|----------|-------------|
| `stdio` | Run as an MCP stdio server. This is the default mode for AI clients |
| `list-instances` | List currently available Unity Bridge instances as JSON |
| `--project-root <path>` | Optional target selector. Specifies the Unity project root to avoid ambiguity when multiple Unity projects are open |
| `--project-hash <hash>` | Optional target selector. Specifies the `projectHash` from the Bridge status file |
| `--port <n>` | Manually specify a port. Usually unnecessary; use only when the status file is unavailable and the port is known |
| `--status-dir <path>` | Override the Bridge status directory. Defaults to `~/.ember` |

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

`get_singletons` does not expand fields by default. Pass `{"op":"get_singletons","includeFields":true}` when field inspection is required. Fields containing Unity Native containers such as `NativeArray<>`, `NativeList<>`, and `NativeParallel*` are returned as safe summaries instead of recursively expanding runtime containers.

### 14.4 Usage Examples

A typical interaction flow in an AI client:

> **User**: Query all entities with a Health component and find low-health ones
> **AI** calls `ember_execute({"commands":[{"op":"query_entities","all":["Health"]}]})`
> → Returns 3 entities: Entity #1 Health.Current = 80, Entity #2 Health.Current = 5
>
> **User**: Entity #2 is nearly dead, show its details
> **AI** calls `ember_execute({"commands":[{"op":"get_entity_full","entityIndex":2}]})`
> → Returns all components on Entity #2: Health { Current: 5, Max: 100 }, Position { X: 10, Y: 2, Z: 0 }, DeadTag (tag)
>
> **User**: Create a new entity next to it (X+3) with the same components
> **AI** calls `ember_execute({"commands":[{"op":"create_entity","components":["Health","Position"]}]})` → gets new entityIndex=15
> **AI** calls `ember_execute({"commands":[{"op":"set_component","entityIndex":15,"component":"Health","value":{"Current":100,"Max":100}}]})`
> **AI** calls `ember_execute({"commands":[{"op":"set_component","entityIndex":15,"component":"Position","value":{"X":13,"Y":2,"Z":0}}]})`
> → Entity #15 created

### 14.5 Debugging and Troubleshooting

#### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| "No fresh Ember bridge status was found" | Bridge not started, status file stale, or `--project-root` points to the wrong project | `Window > Ember > MCP` → Start, and confirm `--project-root` is the Unity project root |
| "Unity bridge is reloading" | Unity is switching Play Mode or doing a domain reload | Wait until the Bridge returns to `ready`; the MCP Server reconnects automatically |
| "Write operations require Play Mode" | Write operations must be in Play Mode | Enter Play Mode |
| "You must install .NET to run this application" | The AI client starts `ember-mcp` without a discoverable .NET runtime or `DOTNET_ROOT` | Install .NET 9 and set `DOTNET_ROOT` / `PATH` in the client configuration |
| `ember-mcp: command not found` | `~/.dotnet/tools` is not in the client process PATH | Add `~/.dotnet/tools` to PATH, or use the absolute path to `ember-mcp` in the config |
| Client hangs / unresponsive after launch | Port conflict or stale connection | The Bridge retries the last successful port first, then 9090-9099; restart the Ember MCP window if needed |
| Configuration broken after package update | Client still points to an old `Tools~` DLL path | Change the config to global `command = "ember-mcp"` and `args = ["stdio"]`, then restart the AI client |

#### Log Diagnostics

- **Unity Console**: Filter by `[Ember MCP]` prefix to view Bridge startup status, client connect/disconnect events, request method names, and truncated JSON content
- **Ember MCP Window → Request Log**: Real-time display of the most recent 100 requests showing method name, response time (ms), and result preview
- **`mcp_status` command**: Returns `running/state/reason/reloading/statusFile/statusSeq/clientCount`, useful for distinguishing Bridge stopped, Unity reloading, port busy, and no-client states

---

## 15. Deterministic Random and Change Log

### 15.1 world.Rng

```csharp
world.SetRandomSeed(20260101);              // same seed -> same sequence
var snapshot = world.Rng;                   // copying the struct is a snapshot

var dice = world.Rng.NextInt(1, 7);         // [1, 7)
var speed = world.Rng.NextFloat(0.8f, 1.2f);

world.Rng = snapshot;                       // roll back to the sample point
world.RestoreRandomState(state, sequence);  // or Pcg32.FromState for an exact restore
```

- PCG32, zero-allocation and Burst-friendly. `default(Pcg32)` normalises its sequence on first draw, so it never degenerates into an all-zero stream.
- `NextInt(max)` uses rejection sampling to avoid modulo bias (bounded retries, no unbounded loop).
- Stop calling `UnityEngine.Random` inside systems when you need to reproduce "why did it pick that one" — it cannot be snapshotted.

### 15.2 Component Change Ring Buffer

```csharp
var log = world.TrackChanges<Health>(capacity: 4096);  // opt-in, per type
world.ChangeLogTick = frame;                           // World has no frame concept; the caller stamps it
world.SetComponent(e, new Health { Value = 5 });

var change = log[log.Count - 1];
// change.Entity / Kind / Tick / Sequence / OldValue / NewValue
world.UntrackChanges<Health>();                        // stop tracking and drop the log
```

Covered: `SetComponent` / `AddComponent` / `RemoveComponent` (both the `Entity` and `int` overloads) and `SystemContext.Set`, which forwards into them.
**Not covered**: `AddComponentBatch` / `RemoveComponentBatch`, ECB playback, `SetComponentRaw`, and in-place writes through `ref T`.

The buffer is a fixed-size ring: writing past capacity overwrites the oldest entry, writes allocate nothing, and `TotalRecorded` counts every write including overwritten ones. Unregistered types are neither recorded nor allocated for.

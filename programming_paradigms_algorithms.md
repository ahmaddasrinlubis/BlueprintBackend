# Programming Paradigms and Algorithms Technical Specification for SMIAS (School Asset Inventory Management System)

## 1. Executive Summary

SMIAS (School Asset Inventory Management System)服务于印度尼西亚 K–12 学校场景,目标是在网络不稳定、设备性能有限、合规要求严格的现实条件下,提供一套工程化、可落地、可审计的资产管理与运维平台。本技术规范从编程范式、核心算法、数据结构优化、离线优先（offline-first）性能策略、本地化（印尼语和 IDR 货币）、SOLID 原则落地（Java 21）、复杂度分析、以及 PWA 内存管理八个维度,给出可实现的系统设计与代码蓝图。

本研究聚焦于把编程范式的抽象争论转化为资产域的具体设计准则:哪些模块应当以面向对象编程（OOP）组织，哪些环节适合函数式编程（FP）方法,如何用 Java 21 的新特性（如记录模式、全匹配模式、虚拟线程、序列集合）提升可维护性与吞吐;并以哈希、树、列表等基础结构的组合优化检索与筛选;在此基础上,给出离线缓存策略与冲突解决的事件溯源（event sourcing）实现;以统一接口实现印尼语本地化与 IDR 货币格式化;以 SOLID 原则组织代码,满足合规审计与扩展性需求;最后给出 50–2000 学生规模下的复杂度与资源评估,以及 PWA 内存管理策略。

我们以 ADRs（Architecture Decision Records）中“模块化单体 + 事件驱动组件”“离线优先 + 事件溯源”“DDD 六限界上下文”“RBAC 细粒度权限”“React PWA 前端 + Service Worker + IndexedDB”“MySQL 8.0 + 事件存储表”等既定决策为锚点,提出工程化落地方案与代码示例,以便直接指导交付团队实施与验收。PWA 离线能力与缓存策略参考业界成熟实践与最佳实践[^1],Java 21 新特性为构建清晰、可扩展的领域模型提供了语言层面的支撑[^2][^3]。

## 2. Methodology and Source Base

本规范采用领域驱动设计（DDD）与证据驱动工程决策的方法,信息来源包括:
- 系统现状与约束:已有的 ADRs（模块化单体、事件驱动、DDD 六限界上下文、RBAC、PWA、MySQL 8.0 + Event Store）;SMIA 需求与合规蓝图。
- 权威技术实践:PWA 离线缓存与 Service Worker 指南[^1][^4];Java 21 新特性语言与库层面的增强[^2][^3];集合与哈希/树的性能与调优[^5][^6][^7][^8];优先级队列算法[^9][^10];RBAC 范式与教育系统访问控制经验[^11][^12][^13];本地化与 IDR 货币格式化实践[^14][^15][^16]。
- 评估方法:以大 O 复杂度为主线,结合数据结构操作成本、离线场景读写路径与缓存策略、Service Worker 与 IndexedDB 的资源与持久化特征,形成可测、可监控、可改进的性能与内存管理指标体系。

范围与限制:
- 目标平台:Java 21 后端,React PWA 前端,MySQL 8.0 + Event Store,离线优先能力。
- 规模假设:学生规模 50–2000;资产条目与操作频率相应增长;设备多样、网络不稳定。
- 信息缺口（需后续补充）:
  - 官方完整的 KIB/KIR 表格列定义与区域差异。
  - Dapodik/教育局系统的正式 API 端点与数据模型。
  - BOS 资金拨付节奏与格式的权威 PMK 引用。
  - 资产折旧政策与政府会计标准的对接规范。
  - 学生/家长个人数据隐私细则与学校隐私政策条款。

## 3. Domain Overview and Constraints for SMIAS

SMIAS 的核心实体包括:Asset、Location、Transaction（采购、转移、处置）、MaintenanceOrder、Report（KIB/KIR、BOS）、User、Role、Permission、AuditLog。围绕这些实体,系统需支持完整的生命周期管理:创建、变更、转移、维护、处置,并始终以审计为第一优先。

合规与审计需求是系统设计的硬约束。KIB（Inventaris Barang）和 KIR（Inventaris Ruang）要求对资产条目和空间进行双维度登记;BOS（ Bantuan Operasional Sekolah）要求资金来源与支出的可追溯性;审计日志要求不可变（append-only）、记录变更前后值、行动者、时间戳与理由;事件必须与证据（发票、照片、验收单、维护报告）关联。RBAC（Role-Based Access Control）以角色为粒度分配权限,确保最小特权与职责分离[^11][^12][^13]。安全与缓存方面,PWA 必须在安全上下文（HTTPS）下运行,Service Worker 拦截请求并实施缓存策略,避免缓存敏感信息[^1][^4]。

## 4. Programming Paradigm Choices: OOP vs Functional for Asset Management

资产管理的实体模型与状态转移非常适合 OOP:以领域对象（Asset、Location、Transaction 等）封装数据与行为,强调不变式、生命周期状态机与审计;而检索、聚合、映射、过滤等管道式操作更适合 FP 风格:将查询条件、排序、分页等组合为纯函数,避免副作用,便于测试与复用。Java 21 进一步弥合了两者的边界:记录（record）和记录模式（record patterns）用于清晰建模与解构;序列集合（sequenced collections）简化有序处理;虚拟线程（virtual threads）提升 I/O 并发能力;全匹配模式（pattern matching for switch）让策略分发更清晰[^2][^3][^17][^18][^19]。RBAC 与访问控制可作为横切关注点,通过职责链或策略模式组合实现授权判定[^11][^12][^13]。

为便于工程团队按模块选择范式,下面给出范式决策矩阵。

表 1 范式决策矩阵:模块/需求 → 首选范式 → 理由 → 示例操作
| 模块/需求 | 首选范式 | 理由 | 示例操作 |
|---|---|---|---|
| Asset/Location/Transaction 领域建模与生命周期 | OOP | 封装不变式、状态机、审计事件;继承/多态组织策略 | 状态转移、审计日志附加 |
| 审计事件与事件存储 | FP + OOP 混合 | 事件是不可变记录;处理器纯函数组合 | appendEvent、replay、project |
| 复杂查询、报表聚合 | FP | 管道式组合、纯函数、无副作用 | filter、map、sort、paginate |
| 授权/访问控制（RBAC） | FP + 策略模式 | 决策可组合与可测试;避免ifs | authorize(actor, resource, op) |
| 维护计划与调度 | FP + 算法 | 以优先级/约束纯函数组合 | prioritize、schedule |
| 同步与缓存管线 | FP | 明确输入输出与重试策略 | fetch、retry、merge |
| 本地化格式化 | FP | 纯函数、线程安全 | formatIDR、formatDate |

### 4.1 领域建模与不变式（OOP 主责）

资产状态机、生命周期转移与校验规则是 OOP 的强项。我们以记录（record）表达不可变领域事实,以实体类承载状态与方法,统一在构造函数或静态工厂中校验领域不变式。示例：

```java
// Domain: Asset record (immutable fact)
public record AssetId(String value) {}
public record InventoryNumber(String value) {}
public enum AssetStatus { ACTIVE, IN_MAINTENANCE, TRANSFERRED, DISPOSED }
public enum AssetCategory { EQUIPMENT, FURNITURE, BOOKS, IT_ASSETS, LAB_EQUIPMENT }

public final class Asset {
    private final AssetId id;
    private final InventoryNumber inventoryNumber;
    private final AssetCategory category;
    private final AssetStatus status;
    // Additional fields: make/model, serial, acquisitionDate, value, financingSource, locationId, custodianId, condition, lastInventoryDate

    public Asset(AssetId id, InventoryNumber inventoryNumber, AssetCategory category, AssetStatus status) {
        // Invariants: non-null, status transition rules, etc.
        this.id = Objects.requireNonNull(id);
        this.inventoryNumber = Objects.requireNonNull(inventoryNumber);
        this.category = Objects.requireNonNull(category);
        this.status = Objects.requireNonNull(status);
        // More invariants...
    }

    public Asset changeStatus(AssetStatus newStatus) {
        // State transition rules encapsulated here
        return new Asset(id, inventoryNumber, category, newStatus);
    }
}
```

这一设计遵循单一职责与不变式内聚原则:对象自身保证一致性,避免“半成品状态”流入系统。借助记录模式,我们可以对事件或查询结果进行直观的解构与匹配,减少强制类型转换与ifs[^2][^3]。

### 4.2 查询与管道（FP 适配）

查询、过滤、排序、分页应设计为纯函数组合,便于测试与复用。例如:

```java
public sealed interface AssetQuery permits AssetQuery.All, AssetQuery.ByStatus, AssetQuery.ByLocation, AssetQuery.Composite {
}

public record All() implements AssetQuery {}

public record ByStatus(Set<AssetStatus> statuses) implements AssetQuery {}

public record ByLocation(LocationId locationId) implements AssetQuery {}

public record Composite(List<AssetQuery> terms, AssetSorter sorter, Page page) implements AssetQuery {}

public record AssetSorter(SortField field, SortDirection direction) {}
public enum SortField { INVENTORY_NUMBER, ACQUISITION_DATE, CONDITION }
public enum SortDirection { ASC, DESC }

public record Page(int index, int size) {}

public final class AssetQueryService {
    public Flux<Asset> query(AssetRepository repo, AssetQuery q) {
        return switch (q) {
            case All all -> repo.findAll();
            case ByStatus by -> repo.findByStatuses(by.statuses());
            case ByLocation by -> repo.findByLocation(by.locationId());
            case Composite comp -> repo.findAll()
                    .filter(AssetPredicates.match(comp.terms()))
                    .sort(AssetSorters.toComparator(comp.sorter()))
                    .paginate(comp.page());
        };
    }
}
```

这里的 FP 风格让查询逻辑可组合、可测试,并与 OOP 领域模型协作:领域模型管理状态与规则,FP 管道负责数据流动与变换。RBAC 授权也可实现为纯函数:

```java
public interface AuthorizationService {
    Either<PermissionDenied, Void> authorize(User user, Resource resource, Operation op);
}

public record PermissionDenied(String message) {}

public final class RbacAuthorizationService implements AuthorizationService {
    private final Map<Role, Set<Permission>> rolePermissions;
    public RbacAuthorizationService(Map<Role, Set<Permission>> rp) { this.rolePermissions = Map.copyOf(rp); }

    @Override
    public Either<PermissionDenied, Void> authorize(User user, Resource resource, Operation op) {
        return user.roles().stream()
            .flatMap(r -> rolePermissions.getOrDefault(r, Set.of()).stream())
            .filter(p -> p.matches(resource, op))
            .findAny()
            .map(p -> (Either<PermissionDenied, Void>) Either.right(null))
            .orElseGet(() -> Either.left(new PermissionDenied("Access denied")));
    }
}
```

上述实现策略遵循业界 RBAC 原则与教育系统实践[^11][^12][^13]。

## 5. Algorithm Design: Tracking, Search/Filter, and Maintenance Scheduling

资产管理涉及多维检索、空间盘点、跨条件过滤与维护调度。我们按场景设计算法,并在复杂度、I/O 模式与离线友好度上做权衡。

为便于整体把握,先给出核心操作与复杂度概览。

表 2 核心操作与复杂度概览
| 操作 | 数据结构/算法 | 期望复杂度 | 备注 |
|---|---|---|---|
| 通过扫码检索单个资产 | HashMap<barcode, assetId> + 快照索引 | O(1) 平均 | 离线快照更新需版本控制 |
| 多条件过滤与排序 | 预过滤 + HashSet/HashMap 裁剪 + 归并 | 近似 O(n) | 预裁剪 + 合并减少重复扫描 |
| 空间盘点（KIR） | TreeMap<locationPath, Set<assetId>> | O(log m + k) | 有序遍历易生成报告 |
| 维护计划 | 优先级队列（堆） + 抢占规则 | O(log w) | w 为待处理工单数 |
| 事件回放（审计） | 事件存储投影 | O(e) | e 为事件数,支持并发与断点续放 |
| 模糊搜索 | n-gram 索引 + 候选裁剪 | 近似 O(n) | 英文/印尼语文本适用 |

### 5.1 Asset Tracking（QR/条码 + 位置）

以条码/二维码承载 assetId 或 inventoryNumber,扫描即lookup,离线缓存采用“快照索引 + 版本戳”。离线扫码仍可工作;重连后按时间戳合并冲突。

```java
// Backend snapshot index for quick lookup (read-heavy)
public final class BarcodeIndex {
    private final ConcurrentHashMap<String, AssetId> barcodeToId;
    private final AtomicLong version;

    public BarcodeIndex() { this.barcodeToId = new ConcurrentHashMap<>(); this.version = new AtomicLong(0); }

    public void refreshFromDatabase(Stream<Asset> assets) {
        long newVersion = version.incrementAndGet();
        var newMap = assets.collect(Collectors.toMap(a -> a.barcode().value(), Asset::id, (oldV, newV) -> newV));
        this.barcodeToId.clear(); this.barcodeToId.putAll(newMap);
        // broadcast version change
    }

    public Optional<AssetId> resolve(String barcode) { return Optional.ofNullable(barcodeToId.get(barcode)); }
}

// Offline-first PWA scan pipeline
// Service Worker side (simplified)
self.addEventListener('fetch', event => {
  if (event.request.url.endsWith('/scan') && event.request.method === 'POST') {
    event.respondWith((async () => {
      try {
        const res = await fetch(event.request);
        const data = await res.json();
        await idbPut('scanEvents', { id: crypto.randomUUID(), payload: data, ts: Date.now() });
        return res;
      } catch (err) {
        // offline: queue to IndexedDB, tag for background sync
        const body = await event.request.clone().json();
        await idbPut('scanQueue', { id: crypto.randomUUID(), body, ts: Date.now() });
        if ('sync' in self.registration) await self.registration.sync.register('scan-sync');
        return new Response(JSON.stringify({ queued: true }), { headers: { 'Content-Type': 'application/json' } });
      }
    })());
  }
});
```

二维码资产标签的核心价值在于把“快速定位与核对”变为日常操作,配合离线扫描与事件记录,实现低摩擦的资产追踪[^20][^21][^22]。

### 5.2 Search & Filter（查询管道 + 排序分页）

多条件过滤采用“先行裁剪、后归并”的策略:用 HashSet/HashMap 迅速缩小候选集,再用组合条件过滤与排序,减少全表扫描。

```java
public final class AssetPredicates {
    public static Predicate<Asset> match(List<AssetQuery> terms) {
        return terms.stream()
            .map(AssetPredicates::termPredicate)
            .reduce(Predicate::and)
            .orElse(t -> true);
    }

    private static Predicate<Asset> termPredicate(AssetQuery q) {
        return switch (q) {
            case AssetQuery.ByStatus by -> a -> by.statuses().contains(a.status());
            case AssetQuery.ByLocation by -> a -> a.locationId().equals(by.locationId());
            default -> t -> true;
        };
    }
}

public final class AssetSorters {
    public static Comparator<Asset> toComparator(AssetSorter s) {
        return switch (s.field()) {
            case INVENTORY_NUMBER -> compareBy(Asset::inventoryNumber, s.direction());
            case ACQUISITION_DATE -> compareBy(Asset::acquisitionDate, s.direction());
            case CONDITION -> compareBy(Asset::condition, s.direction());
        };
    }

    private static <T extends Comparable<? super T>> Comparator<Asset> compareBy(
            Function<Asset, T> getter, SortDirection d) {
        var cmp = Comparator.comparing(getter);
        return d == SortDirection.ASC ? cmp : cmp.reversed();
    }
}

public static Flux<Asset> paginate(Flux<Asset> flux, Page page) {
    return flux.skip(page.index() * (long) page.size()).take(page.size());
}
```

### 5.3 Maintenance Scheduling（优先级队列与抢占）

维护调度采用优先级队列（堆）实现;队列元素可随优先级变化而更新（移除/插入）;关键工单支持抢占;资源冲突通过简单锁与时间段避让解决。算法参考优先级队列经典实现[^9][^10]。

```java
public final class MaintenanceScheduler {
    public static final class WorkOrder {
        private final WorkOrderId id;
        private final AssetId assetId;
        private final MaintenanceType type; // PREVENTIVE, CORRECTIVE, EMERGENCY
        private final LocalDateTime due;
        private final Priority priority; // e.g., 1..5
        private volatile boolean cancelled;

        public WorkOrder(WorkOrderId id, AssetId assetId, MaintenanceType type, LocalDateTime due, Priority priority) {
            this.id = id; this.assetId = assetId; this.type = type; this.due = due; this.priority = priority;
        }

        public void recalcPriority(UsageProfile usage, SafetyRisk risk) {
            // Example: base priority adjusted by usage intensity and safety risk
            int newLevel = priority.level() + usage.usageIndex() + risk.riskIndex();
            this.priority = Priority.of(Math.min(Math.max(newLevel, 1), 5));
        }

        public boolean nonPreemptableBy(WorkOrder other) {
            // Example rule: in-progress orders cannot be preempted unless emergency
            return !this.type.equals(MaintenanceType.EMERGENCY) && other.type().equals(MaintenanceType.EMERGENCY);
        }
    }

    public enum MaintenanceType { PREVENTIVE, CORRECTIVE, EMERGENCY }
    public record Priority(int level) { public static Priority of(int l) { return new Priority(Math.max(1, Math.min(l, 5))); } }
    public record UsageProfile(int usageIndex) {}
    public record SafetyRisk(int riskIndex) {}
}
```

调度器使用 PriorityQueue,并在优先级或依赖变化时移除旧条目并重新插入,保持堆性质。

```java
public final class SchedulerEngine {
    private final PriorityQueue<WorkOrder> queue = new PriorityQueue<>(
            Comparator.comparing((WorkOrder w) -> w.priority().level())
                    .thenComparing(WorkOrder::due)
    );

    public void schedule(WorkOrder w) { queue.offer(w); }
    public void update(WorkOrder w) { queue.remove(w); schedule(w); } // remove+re-insert pattern
    public List<WorkOrder> next(int n) {
        List<WorkOrder> result = new ArrayList<>(n);
        for (int i=0; i<n && !queue.isEmpty(); i++) result.add(queue.poll());
        return result;
    }
}
```

## 6. Data Structures Optimization for Efficient Queries

在规模 50–2000 学生、资产条目相应增长的现实下,查询路径需要明确数据结构与索引策略,以获得稳定的延迟与吞吐。

- HashMap:用于键查找（inventoryNumber → assetId,barcode → assetId）。在线程安全场景可用 ConcurrentHashMap;针对哈希碰撞,Java 8+ 在桶过大时会树化以保持性能[^5][^6][^7]。
- TreeMap:用于层级（gedung/room）路径与范围查询,可输出有序遍历,便于 KIR 报告生成[^8]。
- List/Set:预过滤后的候选集与排序分页;List 用于稳定排序与分页,Set 用于去重与快速存在性判断。
- 复合索引与物化视图:在 MySQL 上组合索引支持多条件过滤;针对常用报表（如 KIB、KIR）预建物化视图并周期刷新。
- 冷热数据分层:热数据缓存为快照索引;冷数据查询走数据库;以版本戳控制快照刷新。

表 3 数据结构操作与复杂度对比
| 结构 | 查找 | 插入/删除 | 范围/顺序 | 排序 | 备注 |
|---|---|---|---|---|---|
| HashMap | O(1) 平均 | O(1) 平均 | 无 | 外部排序 | 碰撞树化缓解退化[^5][^6] |
| ConcurrentHashMap | O(1) 平均 | O(1) 平均 | 无 | 外部排序 | 线程安全、减少锁竞争 |
| TreeMap | O(log m) | O(log m) | O(k + log m) | 内建顺序 | 层级/范围查询友好[^8] |
| ArrayList | O(n) | O(n) | 线性 | O(n log n) | 分页稳定,适合排序后呈现 |
| HashSet | O(1) 平均 | O(1) 平均 | 无 | 外部排序 | 去重与成员检测 |

表 4 索引策略与查询场景映射
| 查询场景 | 索引策略 | 说明 |
|---|---|---|
| 单资产精确查找 | HashMap/唯一索引 | 扫码或编号直接命中 |
| 多条件过滤 | 组合索引 + 预裁剪 | 走组合索引,辅以缓存裁剪 |
| 空间盘点（KIR） | TreeMap/层级索引 | 路径前缀范围扫描 |
| 报表生成 | 物化视图 | 预聚合,异步刷新 |
| 维护计划 | 堆索引 | 优先级快速取用 |

示例快照索引实现:

```java
public final class LocationIndex {
    private final TreeMap<String, Set<AssetId>> buildingRoomToAssets = new TreeMap<>(String::compareTo);

    public void reindex(Stream<Asset> assets) {
        buildingRoomToAssets.clear();
        assets.forEach(a -> buildingRoomToAssets.merge(a.locationPath(), Set.of(a.id()), (s1, s2) -> {
            var set = new HashSet<>(s1); set.addAll(s2); return set;
        }));
    }

    public Set<AssetId> range(String fromRoomPath, String toRoomPath) {
        return buildingRoomToAssets.subMap(fromRoomPath, true, toRoomPath, true).values().stream()
                .flatMap(Set::stream).collect(Collectors.toSet());
    }
}
```

## 7. Offline-First Performance Strategies（Event Sourcing + PWA Caching）

离线优先是 SMIAS 的核心非功能性能力。我们采用“事件溯源 + 队列同步”的后端策略,配合 PWA 的多层级缓存与背景同步,确保在网络不稳定时仍可顺畅操作并最终一致。

表 5 资源类型与缓存策略映射
| 资源类型 | 缓存策略 | 过期/更新策略 |
|---|---|---|
| 静态资源（CSS/JS/字体） | Cache-first | 版本化缓存名;activate 清理旧缓存[^1][^23][^24] |
| HTML shell | Cache-first + 更新提示 | Stale-while-revalidate 保持新鲜度[^1][^23] |
| API 查询（动态数据） | Network-first + fallback | 超时回退缓存;定期刷新[^1][^4] |
| 事件队列页面/增量 | Stale-while-revalidate | 并发刷新,避免阻塞[^1][^23] |
| 敏感数据 | 不缓存或加密缓存 | 仅 HTTPS;不缓存凭证[^1][^4] |

表 6 同步阶段与冲突解决策略
| 阶段 | 说明 | 冲突策略 |
|---|---|---|
| 收集（离线队列） | 将操作写入本地 IndexedDB 队列 | 打时间戳与设备 ID |
| 上传（Background Sync） | 网络可用时批量上传 | 服务器端幂等校验[^23] |
| 合并（一致性处理） | 事件重放与投影 | 基于版本戳与行动者;拒绝/人工裁决 |
| 审计（不可变日志） | append-only 写入审计 | 保留证据与关联事件 |

事件溯源后端实现:

```java
@Component
public final class AssetEventStore {
    private final Map<UUID, List<Event>> store = new ConcurrentHashMap<>();

    public void appendEvent(UUID aggregateId, Event e) {
        store.computeIfAbsent(aggregateId, k -> new CopyOnWriteArrayList<>()).add(e);
    }

    public List<Event> getEvents(UUID aggregateId) {
        return List.copyOf(store.getOrDefault(aggregateId, List.of()));
    }
}

public sealed interface Event permits AssetAcquired, AssetTransferred, AssetMaintained, AssetDisposed {}

public record AssetAcquired(AssetId id, InventoryNumber invNo, AssetCategory category, LocalDateTime ts, String actor) implements Event {}
public record AssetTransferred(AssetId id, LocationId from, LocationId to, LocalDateTime ts, String actor) implements Event {}
public record AssetMaintained(AssetId id, WorkOrderId wo, LocalDateTime ts, String actor, MaintenanceReport report) implements Event {}
public record AssetDisposed(AssetId id, DisposalMethod method, LocalDateTime ts, String actor) implements Event {}
```

PWA 缓存与背景同步实现（Workbox 风格或原生）:

```javascript
// Workbox configuration (conceptual)
const RUNTIME = 'runtime-v1';
workbox.routing.registerRoute(
  ({request}) => request.destination === 'image' || request.destination === 'script',
  new workbox.strategies.StaleWhileRevalidate({ cacheName: RUNTIME })
);

workbox.routing.registerRoute(
  ({url}) => url.pathname.startsWith('/api/asset'),
  new workbox.strategies.NetworkFirst({ cacheName: RUNTIME, networkTimeoutSeconds: 3 })
);

// Background sync
self.addEventListener('sync', event => {
  if (event.tag === 'scan-sync') event.waitUntil(flushScanQueue());
});
```

该策略遵循业界 PWA 最佳实践:缓存分层、版本化、过期与清理、背景同步与安全上下文[^1][^4][^23][^24]。

## 8. Indonesian Localization Algorithms（Bahasa Indonesia & IDR）

SMIAS 必须提供一致的印尼语用户界面、日期与时间格式、以及 IDR 货币格式化与解析。核心原则是:统一使用 `Locale("in", "ID")`;通过 `NumberFormat` 与 `DecimalFormat` 获得标准与自定义格式;日期采用 `dd/MM/yyyy`;时间采用 24 小时制;在 UI 侧缓存格式化器并注意线程安全。

表 7 常用本地化格式模板
| 类型 | 模式 | 示例输出 |
|---|---|---|
| 货币（IDR） | `#,##0.00` | Rp 1.234.567,00 |
| 日期 | `dd/MM/yyyy` | 06/11/2025 |
| 时间 | `HH:mm` | 14:30 |
| 整数 | `#,##0` | 1.234.567 |

货币格式化与解析:

```java
public final class Idr {
    private static final Locale LOCALE_ID = new Locale("in", "ID");
    private static final Currency IDR = Currency.getInstance("IDR");
    private static final NumberFormat CURRENCY = NumberFormat.getCurrencyInstance(LOCALE_ID);
    private static final DecimalFormat DECIMAL = (DecimalFormat) DecimalFormat.getInstance(LOCALE_ID);

    static {
        CURRENCY.setCurrency(IDR);
        CURRENCY.setMaximumFractionDigits(2);
        CURRENCY.setMinimumFractionDigits(2);
        DECIMAL.setMaximumFractionDigits(2);
        DECIMAL.setMinimumFractionDigits(2);
    }

    public static String formatCurrency(long value) { return CURRENCY.format(value); }
    public static String formatCurrency(BigDecimal value) { return CURRENCY.format(value); }

    // Parsing robust to both "Rp 1.234.567,00" and "1234567.89"
    public static BigDecimal parseCurrency(String input) {
        if (input == null) throw new IllegalArgumentException("Null input");
        var cleaned = input.replaceAll("[^\\d,.-]", "").replace(".", "").replace(",", ".");
        try { return new BigDecimal(cleaned); }
        catch (NumberFormatException e) { throw new IdrParseException("Invalid IDR amount: " + input, e); }
    }

    public static class IdrParseException extends RuntimeException {
        public IdrParseException(String msg, Throwable cause) { super(msg, cause); }
    }
}
```

日期时间格式化:

```java
public final class IndonesianDateTime {
    private static final Locale LOCALE_ID = new Locale("in", "ID");
    private static final DateTimeFormatter DATE_FMT = DateTimeFormatter.ofPattern("dd/MM/yyyy", LOCALE_ID);
    private static final DateTimeFormatter TIME_FMT = DateTimeFormatter.ofPattern("HH:mm", LOCALE_ID);

    public static String formatDate(LocalDate d) { return d.format(DATE_FMT); }
    public static String formatDateTime(LocalDateTime dt) { return dt.format(DATE_FMT) + " " + dt.format(TIME_FMT); }
}
```

在 UI 侧,需确保线程安全地使用这些格式化器,并遵循浏览器安全上下文（HTTPS）以保障 Service Worker 与缓存安全[^14][^15][^16]。

## 9. SOLID Principles Implementation Patterns in Java 21

SOLID 原则在 Java 21 的特性加持下更具可操作性。我们以仓储（Repository）、用例（Use Case）、领域服务（Domain Service）、策略（Strategy）、横切（Interceptor/Decorator）组织代码,确保单一职责、开放封闭、里氏替换、接口隔离、依赖倒置的落地。

表 8 SOLID 实践清单:原则 → 反例 → 重构 → 测试支撑
| 原则 | 反例 | 重构 | 测试支撑 |
|---|---|---|---|
| SRP | God 类兼做校验、仓储、审计 | 分离为 AssetValidator、AssetRepository、AuditLogger | 单元测试拆分,覆盖率提升 |
| OCP | switch 硬编码类型分发 | 使用接口 + 多态 + 记录模式 | 新类型无需修改现有测试 |
| LSP | 子类破坏父类不变式 | 以组合替代继承;约束契约 | 契约测试检查行为一致 |
| ISP | 胖接口强迫实现无用方法 | 拆分小接口按角色 | 针对接口测试替代实现 |
| DIP | 业务层 new 低层实现 | 构造注入/方法注入;容器管理 | 替身/模拟对象易替换 |

示例重构:

```java
// SRP: Validators
public interface AssetValidator { void validate(CreateAssetRequest req); }
public final class AssetValidator implements AssetValidator {
    public void validate(CreateAssetRequest req) { /* ... invariants ... */ }
}

// OCP: Handlers
public sealed interface AssetHandler permits EquipmentHandler, ItHandler, FurnitureHandler {
    void handle(Asset asset);
}

@Component
public final class EquipmentHandler implements AssetHandler {
    public void handle(Asset a) { /* equipment-specific logic */ }
}

// DIP: Repository
public interface AssetRepository { Asset save(Asset a); List<Asset> findBy(AssetQuery q); }

@Service
public final class AssetService {
    private final AssetRepository repo;
    private final AssetValidator validator;
    private final List<AssetHandler> handlers;

    public AssetService(AssetRepository repo, AssetValidator validator, List<AssetHandler> handlers) {
        this.repo = repo; this.validator = validator; this.handlers = List.copyOf(handlers);
    }

    public Asset createAsset(CreateAssetRequest req) {
        validator.validate(req);
        var asset = AssetMapper.toDomain(req);
        var saved = repo.save(asset);
        handlers.forEach(h -> h.handle(saved));
        return saved;
    }
}
```

Java 21 的记录模式与全匹配模式让策略分发更清晰[^3][^25][^26]。

## 10. Algorithm Complexity Analysis for School Context（50–2000 学生）

我们以数据规模 S 与资产条目 A 的关系（S 与 A 同向增长）进行复杂度分析,并给出延迟预算与吞吐估算,以指导性能目标与优化优先级。

表 9 操作 → 复杂度 → 典型输入规模 → 延迟预算 → 备注
| 操作 | 复杂度 | 规模（示例） | 延迟预算 | 备注 |
|---|---|---|---|---|
| 扫码查找资产 | O(1) | 5k–50k 资产 | < 50 ms | 哈希快照命中 |
| KIR 空间扫描 | O(log m + k) | 100–1000 空间 | < 200 ms | TreeMap 顺序输出 |
| 多条件过滤 | 近似 O(n) | 5k–50k 资产 | < 300 ms | 预裁剪 + 合并 |
| 维护调度取用 | O(log w) | 50–500 工单 | < 100 ms | 堆顶弹出 |
| 事件回放 | O(e) | 10k–100k 事件 | < 500 ms | 分批投影 |

估算方法参考大 O 复杂度分析[^27],HashMap/TreeMap 复杂度基于官方与权威指南[^5][^8]。离线路径引入网络回退与本地队列成本,需对超时与重试进行配置[^1][^4]。

表 10 PWA 资源使用与性能预算
| 资源 | 预算 | 策略 |
|---|---|---|
| 缓存大小（静态） | 10–20 MB | 版本化 + activate 清理[^1][^23] |
| 动态缓存 | 50–200 MB | 配额监控 + 过期策略[^1] |
| IndexedDB | 200–500 MB | 分区存储 + 定期清理[^23] |
| 同步延迟 | < 2 s（联网） | Background Sync + 幂等 |
| 扫描响应 | < 100 ms（离线） | 本地索引命中 |

## 11. Memory Management Strategies for PWA Implementation

浏览器端的内存管理同样关键。我们从缓存治理、IndexedDB 持久化、虚拟列表与批处理、Worker 隔离与安全五个维度控制内存占用与稳定性。

表 11 缓存治理:命名/版本/策略/清理
| 要素 | 策略 | 说明 |
|---|---|---|
| 命名与版本 | 语义化版本缓存名 | 清晰识别与回滚 |
| 策略 | 静态 cache-first;动态 network-first | 分层管理[^1][^4] |
| 清理 | activate 事件清理旧缓存 | 避免膨胀 |
| 配额 | Storage Estimate 监控 | 超限即清理最久未用[^23] |

IndexedDB 使用模式与持久化注意事项:

```javascript
// Minimal IndexedDB helpers
function openDB() {
  return new Promise((resolve, reject) => {
    const req = indexedDB.open('smias', 1);
    req.onupgradeneeded = () => {
      const db = req.result;
      if (!db.objectStoreNames.contains('assets')) db.createObjectStore('assets', { keyPath: 'id' });
      if (!db.objectStoreNames.contains('scanQueue')) db.createObjectStore('scanQueue', { keyPath: 'id' });
    };
    req.onsuccess = () => resolve(req.result);
    req.onerror = () => reject(req.error);
  });
}

async function idbPut(store, value) {
  const db = await openDB();
  return new Promise((resolve, reject) => {
    const tx = db.transaction(store, 'readwrite');
    tx.objectStore(store).put(value);
    tx.oncomplete = () => resolve();
    tx.onerror = () => reject(tx.error);
  });
}
```

虚拟滚动与分块加载示例:

```javascript
// Virtualized list rendering
function renderVirtual(items, rowHeight, container) {
  const scrollTop = container.scrollTop;
  const height = container.clientHeight;
  const start = Math.floor(scrollTop / rowHeight);
  const visibleCount = Math.ceil(height / rowHeight) + 5; // buffer
  const slice = items.slice(start, start + visibleCount);
  container.innerHTML = slice.map((it, idx) => `<div style="height:${rowHeight}px">${it.label}</div>`).join('');
  container.scrollTo(0, start * rowHeight);
}
```

表 12 IndexedDB 模式:对象仓/键路径/索引/清理策略
| 对象仓 | 键路径 | 索引 | 清理策略 |
|---|---|---|---|
| assets | assetId | category, locationId | 定期重建与增量更新 |
| scanQueue | eventId | timestamp | 同步后清理 |
| auditLog | eventId | aggregateId, ts | 按窗口期归档 |

安全与上下文:Service Worker 要求 HTTPS;避免缓存敏感数据;遵循最小化数据收集原则[^1][^23][^4]。

## 12. Security, Compliance, and Auditability

RBAC 与职责分离是安全治理的基础。不同角色对资产的创建、更新、维护与报告拥有不同权限;审计要求不可变日志与证据绑定;数据最小化原则要求不采集与存取非必要敏感信息。

表 13 权限与资源矩阵（角色 → 操作 → 数据范围 → 审计要求）
| 角色 | 操作 | 数据范围 | 审计要求 |
|---|---|---|---|
| Administrator Sekolah | 批准/撤销转移/处置;生成报告 | 全校 | 完整审计日志与证据 |
| Staff IT | 更新 TI 资产与维护 | TI 范围 | 维护记录与日志 |
| Petugas Keuangan | 财务审批与 BOS 链接 | 财务相关 | 发票/凭证绑定 |
| Staff Pemeliharaan | 执行工单 | 维护相关 | 工单完成与证据 |
| Guru/Siswa/Orang Tua | 查看与请求 | 分配范围 | 访问日志 |
| Auditor Pemerintah | 只读访问 | 审计范围 | 访问日志与导出 |

RBAC 设计与教育系统实践显示,按角色分配权限与约束,结合审计日志与访问控制,可显著降低风险并满足合规要求[^11][^12][^13][^10][^11]。

## 13. Implementation Roadmap and Validation

我们建议按功能里程碑推进,从核心资产到维护与报表,再到集成优化;每阶段设置验收标准与质量门槛,并进行性能压测与审计演练。

表 14 里程碑 → 关键功能 → 验收标准 → 测试覆盖 → 性能目标
| 里程碑 | 关键功能 | 验收标准 | 测试覆盖 | 性能目标 |
|---|---|---|---|---|
| M1 资产与审计 | CRUD + 审计日志 | 规则与审计完整 | 单元/集成 90% | 查询 < 100 ms |
| M2 维护计划 | 调度与工单 | 抢占与 SLA 可观测 | 工单流程测试 | 调度 < 100 ms |
| M3 报表 | KIB/KIR/BOS 导出 | 字段映射与导出一致 | 数据一致性与导出测试 | 报表生成 < 2 s |
| M4 集成 | 同步与冲突解决 | 幂等与重试可用 | 端到端与故障注入 | 同步 < 2 s |

Java 21 新特性在实现与测试自动化中的引入顺序:先以记录与记录模式稳定领域模型;再以虚拟线程提升 I/O 并发;最后以全匹配模式优化策略分发;确保每次引入都有对应测试与回归保障[^2][^3]。缓存策略与版本化在每次前端发布时进行回归与审计检查[^1]。

---

## 参考文献

[^1]: Caching - Progressive Web Apps | MDN. https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Caching  
[^2]: Java 21 is here: Virtual threads, string templates, and more. https://blogs.oracle.com/javamagazine/java-21-now-available/  
[^3]: New Features in Java 21 | Baeldung. https://www.baeldung.com/java-lts-21-new-features  
[^4]: Best Practices for PWA Offline Caching Strategies. https://blog.pixelfreestudio.com/best-practices-for-pwa-offline-caching-strategies/  
[^5]: Optimizing HashMap's Performance | Baeldung. https://www.baeldung.com/java-hashmap-optimize-performance  
[^6]: Java TreeMap vs HashMap | Baeldung. https://www.baeldung.com/java-treemap-vs-hashmap  
[^7]: Optimizing HashMap's Performance | Baeldung (Java 8+ bucket treeification). https://www.baeldung.com/java-hashmap-optimize-performance  
[^8]: Priority Queues - Algorithms, 4th Edition. https://algs4.cs.princeton.edu/24pq/  
[^9]: PriorityQueue in Java - GeeksforGeeks. https://www.geeksforgeeks.org/java/priority-queue-in-java/  
[^10]: UNODC - Income and Asset Declaration Systems in Indonesia. https://www.unodc.org/roseap/uploads/archive/documents/topics/anti-corruption/Indonesia_Asset_declaration_systems_Country_report_revised_TH_1.pdf  
[^11]: Frontegg - What Is Role-Based Access Control (RBAC)? https://frontegg.com/guides/rbac  
[^12]: IBM - What Is Role-Based Access Control (RBAC)? https://www.ibm.com/think/topics/rbac  
[^13]: Role-based Access Control in Educational Administration System. https://www.matec-conferences.org/articles/matecconf/pdf/2017/53/matecconf_icmite2017_00120.pdf  
[^14]: Indonesia - Formatting standards & code snippets. https://www.freeformatter.com/indonesia-standards-code-snippets.html  
[^15]: Java 8 Supported Locales - Oracle. https://www.oracle.com/java/technologies/javase/java8locales.html  
[^16]: How to format a number as currency depending on Locale in Java. https://www.educative.io/answers/how-to-format-a-number-as-currency-depending-on-locale-in-java  
[^17]: Enhancing Functional Programming in Java 21 - Talent500. https://talent500.com/blog/java-21-functional-programming-capabilities/  
[^18]: JDK 21 Delivers Virtual Threads - Azul. https://www.azul.com/blog/jdk-21-delivers-virtual-threads-other-new-features-and-long-term-support/  
[^19]: Looking at Java 21: Virtual Threads | belief driven design. https://belief-driven-design.com/looking-at-java-21-virtual-threads-bd181/  
[^20]: The Beginner's Guide to QR Code Inventory Management. https://www.qr-code-generator.com/blog/qr-code-inventory-management/  
[^21]: How to Use QR Codes for Asset Management | Sortly. https://www.sortly.com/blog/asset-management-qr-code/  
[^22]: Using Barcodes and QR Codes in IT Asset Management. https://www.crowcanyon.com/blog/using-barcodes-and-qr-codes-in-it-asset-management/  
[^23]: How to Use IndexedDB for Data Storage in PWAs. https://blog.pixelfreestudio.com/how-to-use-indexeddb-for-data-storage-in-pwas/  
[^24]: PWA Offline-First Strategies - Medium. https://tianyaschool.medium.com/pwa-offline-first-strategies-key-steps-to-enhance-user-experience-4c10de780446  
[^25]: A Solid Guide to SOLID Principles - Baeldung. https://www.baeldung.com/solid-principles  
[^26]: SOLID Design Principle Java - Medium. https://medium.com/@javatechie/solid-design-principle-java-ae96a48db97  
[^27]: Big O Notation Tutorial - GeeksforGeeks. https://www.geeksforgeeks.org/dsa/analysis-algorithms-big-o-analysis/
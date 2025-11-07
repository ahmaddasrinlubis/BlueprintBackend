# Architecture Decision Records (ADR) - Sistem Manajemen Informasi Aset Sekolah (SMIAS)

**Proyek**: Sistem Manajemen Informasi Aset Sekolah (SMIAS)  
**Organisasi**: Sekolah-sekolah K-12 Indonesia  
**Tanggal**: 6 November 2025  
**Status**: active  
**Decision Maker**: Tim Arsitektur Sistem  

---

## ADR-001: Pemilihan Arsitektur Sistem - Modular Monolith dengan Event-Driven Components

**Status**: Accepted  
**Tanggal**: 6 November 2025  
**Keputusan**: Mengadopsi Modular Monolith dengan komponen event-driven untuk sistem SMIAS

### Konteks
SMIAS harus mendukung sekolah-sekolah di Indonesia dengan infrastruktur IT yang terbatas, kebutuhan offline-first, dan anggaran yang terbatas. Sistem harus menangani 50-2000 siswa dengan 99% uptime dan kemampuan sinkronisasi offline.

### Keputusan
Menggunakan **Modular Monolith dengan Event-Driven Components** alih-alih Microservices penuh atau Monolith tradisional.

### Alasan
1. **Kompleksitas vs Manfaat**: Microservices memberikan overhead operasional yang tidak proporsional dengan manfaat untuk sekolah Indonesia
2. **Biaya Implementasi**: Modular monolith memerlukan biaya 5x lebih rendah dibanding microservices
3. **Tim Kompetensi**: Tim kecil dapat memelihara modular monolith lebih efektif
4. **Offline-First**: Event sourcing memudahkan sinkronisasi offline-online
5. **Skalabilitas**: Modular monolith dapat diskalakan secara vertikal sesuai kebutuhan

### Konsekuensi
- **Positif**: Implementasi lebih cepat, maintenance lebih mudah, biaya operasional rendah
- **Negatif**: Scaling horizontal terbatas, coupling antar modul harus dikelola dengan ketat
- **Risiko**: Risk of monolithic sprawl, perlu disiplin arsitektur yang kuat

### Trade-offs
- **Performance vs Kompleksitas**: Sacrificing some performance untuk kesederhanaan operasional
- **Flexibility vs Maintainability**: Menorobos fleksibilitas untuk kemudahan maintenance

### Confidence Level
**Tinggi (90%)** - Berdasarkan analisis cost-benefit dan contexto Indonesia

---

## ADR-002: Strategi Offline-First dengan Event Sourcing

**Status**: Accepted  
**Tanggal**: 6 November 2025  
**Keputusan**: Implementasi offline-first menggunakan Event Sourcing pattern dengan queue-based synchronization

### Konteks
Sekolah-sekolah di Indonesia sering mengalami konektivitas internet yang tidak stabil. Sistem harus tetap berfungsi ketika offline dan menyinkronkan data ketika konektivitas tersedia.

### Keputusan
Menggunakan **Event Sourcing dengan Queue-Based Synchronization** untuk offline-first capability.

### Alasan
1. **Data Consistency**: Event sourcing memastikan konsistensi data saat offline
2. **Conflict Resolution**: Timestamp-based conflict resolution otomatis
3. **Audit Trail**: Every change tersimpan sebagai event, memudahkan audit
4. **Performance**: Local-first operations memberikan response time yang cepat
5. **Reliability**: Queue-based sync memastikan data tidak hilang

### Konsekuensi
- **Positif**: User experience offline yang excellent, audit trail lengkap, data consistency tinggi
- **Negatif**: Increased storage requirements, complex event replay mechanism
- **Risiko**: Event schema evolution complexity, potential event replay errors

### Implementasi Details
```java
// Event sourcing untuk Asset Management
@Component
public class AssetEventStore {
    private final Map<UUID, List<Event>> eventStore = new ConcurrentHashMap<>();
    
    public void appendEvent(UUID aggregateId, Event event) {
        eventStore.computeIfAbsent(aggregateId, k -> new ArrayList<>())
                  .add(event);
    }
    
    public List<Event> getEvents(UUID aggregateId) {
        return eventStore.getOrDefault(aggregateId, Collections.emptyList());
    }
}
```

### Confidence Level
**Sangat Tinggi (95%)** - Proven pattern untuk offline-first systems

---

## ADR-003: Domain-Driven Design dengan 6 Bounded Contexts

**Status**: Accepted  
**Tanggal**: 6 November 2025  
**Keputusan**: Mengimplementasikan DDD dengan 6 bounded contexts yang terpisah untuk SMIAS

### Konteks
SMIAS harus menangani berbagai domain yang kompleks: asset management, user access, maintenance, reporting, compliance, dan notification. Setiap domain memiliki rules dan terminology yang berbeda.

### Keputusan
Menggunakan **6 Bounded Contexts yang terpisah**:
1. AssetManagement Context
2. UserAccess Context  
3. MaintenanceScheduling Context
4. Reporting Context
5. Compliance Context
6. Notification Context

### Alasan
1. **Clear Boundaries**: Setiap context memiliki ubiquitous language yang jelas
2. **Regulatory Compliance**: Compliance context dapat menghandle regulasi Indonesia secara terpisah
3. **Team Organization**: Different teams dapat bekerja pada context yang berbeda
4. **Performance**: Each context dapat di-optimize secara independen
5. **Maintainability**: Changes dalam satu context tidak mempengaruhi context lain

### Context Mapping
- **AssetManagement** → **UserAccess**: Customer-Supplier (Asset Management depends on User Access)
- **AssetManagement** → **MaintenanceScheduling**: Partnership (Bidirectional integration)
- **Reporting** → **AssetManagement**: Conformist (Reporting uses Asset Management data model)
- **Compliance** → **All Contexts**: Anti-Corruption Layer (Compliance validates semua contexts)

### Konsekuensi
- **Positif**: Clear separation of concerns, better maintainability, regulatory compliance
- **Negatif**: Integration complexity between contexts, potential data duplication
- **Risiko**: Context drift over time, need for regular bounded context reviews

### Ubiquitous Language Examples
```java
// AssetManagement Context
public class Asset {
    private AssetId id;
    private AssetName name;
    private AssetCategory category;
    private AssetStatus status;
}

// MaintenanceScheduling Context  
public class WorkOrder {
    private WorkOrderId id;
    private AssetId assetId;
    private MaintenanceType maintenanceType;
    private ScheduledDate scheduledDate;
}
```

### Confidence Level
**Tinggi (85%)** - DDD best practices, proven in educational domain

---

## ADR-004: RBAC dengan Fine-Grained Permissions

**Status**: Accepted  
**Tanggal**: 6 November 2025  
**Keputusan**: Implementasi Role-Based Access Control (RBAC) dengan fine-grained permissions untuk 9 peran pengguna

### Konteks
SMIAS harus mendukung berbagai peran di sekolah: Administrator Sekolah, Staff IT, Guru, Petugas Keuangan, Staff Pemeliharaan, Siswa, Orang Tua, Auditor Pemerintah, dan Administrator Sistem.

### Keputusan
Menggunakan **RBAC dengan Permission-Based Access Control (PBAC)** híbrido untuk fleksibilitas maksimal.

### Roles dan Permissions
```yaml
Roles:
  Administrator_Sekolah:
    permissions: [*, asset.*, user.*, report.*, compliance.*, maintenance.*, notification.*]
    constraints: [school_scope]
    
  Staff_IT:
    permissions: [asset.manage, user.manage, system.config, report.view, maintenance.manage]
    constraints: [technical_scope]
    
  Guru:
    permissions: [asset.view, report.view, notification.view]
    constraints: [classroom_scope]
    
  Petugas_Keuangan:
    permissions: [asset.view, report.view, report.generate, compliance.view]
    constraints: [financial_scope]
    
  Auditor_Pemerintah:
    permissions: [asset.view, report.view, compliance.view, maintenance.view]
    constraints: [audit_scope, read_only]
```

### Alasan
1. **Security**: Fine-grained permissions mengurangi risk of unauthorized access
2. **Compliance**: Meets Indonesian data protection regulations (UU PDP)
3. **Auditability**: Complete audit trail untuk semua user actions
4. **Flexibility**: Easy to modify permissions tanpa mengubah code
5. **Separation of Duties**: Different roles untuk financial vs operational tasks

### Konsekuensi
- **Positif**: Security tinggi, regulatory compliance, audit-ready
- **Negatif**: Increased complexity dalam permission management
- **Risiko**: Permission creep over time, need for regular access reviews

### Implementation Pattern
```java
@Entity
public class UserRole {
    @Id
    private UUID id;
    private UserId userId;
    private RoleName roleName;
    private Set<Permission> permissions;
    private Set<Constraint> constraints;
    private LocalDateTime assignedDate;
}
```

### Confidence Level
**Sangat Tinggi (95%)** - Industry standard untuk educational systems

---

## ADR-005: React PWA Frontend dengan Offline Capabilities

**Status**: Accepted  
**Tanggal**: 6 November 2025  
**Keputusan**: Menggunakan React PWA (Progressive Web App) dengan Service Workers untuk offline capability

### Konteks
Frontend SMIAS harus mendukung akses offline, instalasi sebagai app, dan performance yang tinggi di device dengan spesifikasi rendah.

### Keputusan
Menggunakan **React 18+ dengan PWA capabilities** menggunakan Workbox untuk service worker management.

### Alasan
1. **Offline-First**: PWA memberikan native-like offline experience
2. **Cross-Platform**: Satu codebase untuk semua platform (Web, Mobile, Desktop)
3. **Performance**: Service workers memberikan caching dan background sync
4. **Indonesian Context**: many schools menggunakan Android devices dengan limited resources
5. **User Experience**: Install prompt, push notifications, app-like interface

### Technical Stack
```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-router-dom": "^6.8.0",
    "workbox-precaching": "^6.5.4",
    "workbox-routing": "^6.5.4",
    "workbox-strategies": "^6.5.4",
    "dexie": "^3.2.4"
  }
}
```

### Offline Strategy
1. **Cache-First**: untuk static assets (CSS, JS, images)
2. **Network-First**: untuk dynamic data dengan fallback cache
3. **Background Sync**: untuk offline actions (asset updates, work orders)
4. **IndexedDB**: untuk local data storage

### Konsekuensi
- **Positif**: Excellent offline experience, cross-platform, installable
- **Negatif**: Increased complexity dalam service worker management
- **Risiko**: Browser compatibility issues, service worker update challenges

### Confidence Level
**Tinggi (90%)** - Proven technology untuk offline-first applications

---

## ADR-006: MySQL 8.0 dengan Event Store Table

**Status**: Accepted  
**Tanggal**: 6 November 2025  
**Keputusan**: Menggunakan MySQL 8.0 sebagai primary database dengan dedicated event store table untuk event sourcing

### Konteks
Database SMIAS harus mendukung ACID transactions, complex queries untuk reporting, event sourcing untuk offline sync, dan compliance dengan Indonesian data regulations.

### Keputusan
Menggunakan **MySQL 8.0 dengan hybrid approach**: RDBMS untuk core data + Event Store untuk audit dan offline sync.

### Database Architecture
```sql
-- Core Asset Management Tables
CREATE TABLE assets (
    id CHAR(36) PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    category ENUM('EQUIPMENT', 'FURNITURE', 'BOOKS', 'IT_ASSETS', 'LAB_EQUIPMENT'),
    status ENUM('ACTIVE', 'INACTIVE', 'MAINTENANCE', 'DISPOSED'),
    location_id CHAR(36),
    purchase_date DATE,
    purchase_price DECIMAL(15,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Event Store for Offline Sync
CREATE TABLE event_store (
    event_id CHAR(36) PRIMARY KEY,
    aggregate_id CHAR(36) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    event_data JSON NOT NULL,
    event_version INT NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by CHAR(36)
);
```

### Alasan
1. **Maturity**: MySQL 8.0 proven untuk educational institutions
2. **ACID Compliance**: Critical untuk financial dan compliance reporting
3. **JSON Support**: MySQL 8.0 JSON untuk flexible event data storage
4. **Performance**: Excellent performance untuk read-heavy reporting queries
5. **Indonesia Support**: MySQL widely supported di Indonesia, local expertise tersedia

### Konsekuensi
- **Positif**: Proven technology, strong community, good performance
- **Negatif**: Scaling limitations untuk very large datasets
- **Risiko**: Event store growth over time, need for archiving strategy

### Data Archiving Strategy
```sql
-- Archive events older than 2 years
CREATE TABLE event_store_archive LIKE event_store;

CREATE PROCEDURE ArchiveOldEvents()
BEGIN
    INSERT INTO event_store_archive 
    SELECT * FROM event_store 
    WHERE timestamp < DATE_SUB(NOW(), INTERVAL 2 YEAR);
    
    DELETE FROM event_store 
    WHERE timestamp < DATE_SUB(NOW(), INTERVAL 2 YEAR);
END;
```

### Confidence Level
**Sangat Tinggi (95%)** - MySQL proven dalam educational sector

---

## ADR-007: Compliance dengan UU PDP dan Regulation Indonesia

**Status**: Accepted  
**Tanggal**: 6 November 2025  
**Keputusan**: Implementasi comprehensive compliance framework untuk Indonesian regulations

### Konteks
SMIAS harus comply dengan berbagai regulasi Indonesia: UU PDP, GASB 34, BOS requirements, Permendikdasmen No. 8/2025, PMK 22/2025, PMK 67/2024.

### Keputusan
Mengimplementasikan **Compliance-as-Code** dengan dedicated Compliance Context dan automated compliance checking.

### Compliance Framework
```java
@Component
public class ComplianceEngine {
    
    // UU PDP Compliance
    public void enforcePersonalDataProtection(UserData userData) {
        validateConsent(userData);
        implementDataEncryption(userData);
        enableAuditTrail(userData);
        setupDataRetentionPolicy(userData);
    }
    
    // BOS Tracking Compliance
    public void validateBOSTracking(Asset asset) {
        validateBudgetOrigin(asset);
        trackUsageByBOSFund(asset);
        generateBOSComplianceReport(asset);
    }
    
    // GASB 34 Compliance
    public void enforceGASB34Reporting(Asset asset) {
        categorizeFinancialAsset(asset);
        calculateDepreciation(asset);
        generateFinancialReports(asset);
    }
}
```

### Alasan
1. **Legal Requirement**: Mandatory compliance dengan Indonesian regulations
2. **Audit Readiness**: Automated compliance ensures audit readiness
3. **Risk Mitigation**: Avoid penalties dan legal issues
4. **Transparency**: Clear compliance reporting untuk stakeholders
5. **Automated Enforcement**: Reduce human error dalam compliance

### Key Compliance Requirements
1. **UU PDP**: Data consent, encryption, audit trail, right to be forgotten
2. **BOS**: Budget tracking, usage monitoring, disbursement tracking
3. **GASB 34**: Financial asset classification, depreciation, reporting
4. **Permendikdasmen No. 8/2025**: Digitalization standards, data security
5. **PMK 22/2025**: Financial reporting standards for educational institutions
6. **PMK 67/2024**: Asset management standards

### Konsekuensi
- **Positif**: Full regulatory compliance, audit readiness, risk mitigation
- **Negatif**: Increased complexity, ongoing compliance maintenance
- **Risiko**: Regulation changes, need for continuous compliance updates

### Confidence Level
**Tinggi (90%)** - Based on current Indonesian regulations, subject to updates

---

## ADR-008: SOLID Principles Implementation Strategy

**Status**: Accepted  
**Tanggal**: 6 November 2025  
**Keputusan**: Mengimplementasikan SOLID principles secara ketat untuk memastikan maintainable dan extensible code

### Konteks
SMIAS codebase harus maintainable, testable, dan extensible oleh berbagai tim developer dengan different skill levels.

### Keputusan
Mengimplementasikan **SOLID principles** dengan strict coding standards dan automated code quality checks.

### Implementation Examples
```java
// Single Responsibility Principle (SRP)
@Component
public class AssetService {
    private final AssetRepository assetRepository;
    private final ValidationService validationService;
    
    // One responsibility: Asset business logic only
    public Asset createAsset(CreateAssetRequest request) {
        validationService.validateAssetRequest(request);
        Asset asset = AssetMapper.toDomain(request);
        return assetRepository.save(asset);
    }
}

// Open/Closed Principle (OCP)
public interface AssetCategoryHandler {
    AssetCategory getSupportedCategory();
    void processAsset(Asset asset);
}

@Component
public class EquipmentAssetHandler implements AssetCategoryHandler {
    @Override
    public AssetCategory getSupportedCategory() {
        return AssetCategory.EQUIPMENT;
    }
    
    @Override
    public void processAsset(Asset asset) {
        // Equipment-specific processing
    }
}

// Dependency Inversion Principle (DIP)
@Service
public class AssetManagementFacade {
    private final List<AssetCategoryHandler> handlers;
    
    // Depends on abstraction, not concrete implementation
    public AssetManagementFacade(List<AssetCategoryHandler> handlers) {
        this.handlers = handlers;
    }
    
    public void processAsset(Asset asset) {
        handlers.stream()
            .filter(handler -> handler.getSupportedCategory().equals(asset.getCategory()))
            .findFirst()
            .ifPresent(handler -> handler.processAsset(asset));
    }
}
```

### Alasan
1. **Maintainability**: SOLID principles membuat code lebih mudah untuk dimodifikasi
2. **Testability**: SOLID code easier untuk ditest dengan unit tests
3. **Team Collaboration**: Clear separation of concerns memudahkan team work
4. **Extensibility**: Open for extension, closed for modification
5. **Indonesian Context**: Ensures code quality maintained by various skill levels

### Quality Gates
```yaml
# GitHub Actions Quality Gate
code_quality:
  - spotbugs: strict
  - sonarqube: quality_gate_strict
  - test_coverage: minimum 90%
  - cyclomatic_complexity: maximum 10
```

### Konsekuensi
- **Positif**: High code quality, maintainable codebase, easier debugging
- **Negatif**: Initial development time lebih lama
- **Risiko**: Over-engineering if not carefully applied

### Confidence Level
**Sangat Tinggi (100%)** - Industry best practices

---

## Summary ADR Decisions

| ADR | Decision | Confidence | Impact |
|-----|----------|------------|---------|
| 001 | Modular Monolith dengan Event-Driven | 90% | High |
| 002 | Event Sourcing untuk Offline-First | 95% | High |
| 003 | DDD dengan 6 Bounded Contexts | 85% | High |
| 004 | RBAC dengan Fine-Grained Permissions | 95% | High |
| 005 | React PWA Frontend | 90% | Medium |
| 006 | MySQL 8.0 dengan Event Store | 95% | High |
| 007 | Comprehensive Compliance Framework | 90% | High |
| 008 | Strict SOLID Principles Implementation | 100% | Medium |

**Overall Architecture Confidence: 92.5%** - Tinggi dengan risk mitigation strategies yang jelas.

---

**Reviewed by**: Tim Arsitektur Sistem  
**Next Review Date**: 6 Mei 2026  
**Document Version**: 1.0
# EXECUTION

------------------------------------------------------------------------------

# DOCUMENT PURPOSE

Bu belge, projenin geliştirme planını tanımlar.

Amaç;

- Geliştirme sürecini fazlara ayırmak
- İş sıralamasını belirlemek
- Teknik bağımlılıkları yönetmek
- Teslim kriterlerini oluşturmak
- Projenin uygulanabilir yol haritasını hazırlamaktır.

Bu belge Execution Agent tarafından üretilir.

------------------------------------------------------------------------------

# EXECUTION OVERVIEW

## Purpose

Geliştirme planının genel özetini sunar.

## Instructions

Aşağıdaki bilgileri belirtin.

- Toplam Faz Sayısı
- Tahmini Geliştirme Yaklaşımı
- MVP Tanımı
- Genel Yol Haritası

------------------------------------------------------------------------------

# DEVELOPMENT PHASES

## Purpose

Projeyi mantıksal geliştirme fazlarına ayırır.

## Instructions

Her faz için benzersiz ID oluşturun.

Format

PHASE-001

## Output

| Phase ID | Phase Name | Priority | Status |
|----------|------------|----------|--------|
| PHASE-001 | | Critical | Planned |

------------------------------------------------------------------------------

# PHASE DETAILS

## Purpose

Her fazın ayrıntılı açıklamasını içerir.

## Output

| Field | Value |
|--------|-------|
| Phase ID | |
| Name | |
| Goal | |
| Scope | |
| Related Modules | |
| Estimated Complexity | Low / Medium / High |

------------------------------------------------------------------------------

# TASK BREAKDOWN

## Purpose

Her faz içerisindeki ana görevleri listeler.

## Instructions

Görevler kod seviyesinde değil, iş paketi seviyesinde yazılmalıdır.

## Output

| Task ID | Description | Related Module | Status |
|----------|-------------|----------------|--------|
| TASK-001 | | MOD-001 | Planned |

------------------------------------------------------------------------------

# DEPENDENCIES

## Purpose

Fazlar arası bağımlılıkları tanımlar.

## Output

| Phase | Depends On | Reason |
|--------|------------|--------|
| PHASE-002 | PHASE-001 | |

------------------------------------------------------------------------------

# MILESTONES

## Purpose

Projedeki önemli kilometre taşlarını belirler.

## Instructions

Örnekler;

- İlk çalışan Backend
- İlk çalışan Frontend
- İlk uçtan uca akış
- MVP Tamamlandı
- Beta Hazır
- Yayına Hazır

## Output

| Milestone | Related Phase | Success Criteria |
|------------|---------------|------------------|
| | | |

------------------------------------------------------------------------------

# DELIVERY CRITERIA

## Purpose

Her fazın tamamlanma kriterlerini açıklar.

## Output

| Phase | Completion Criteria |
|--------|---------------------|
| PHASE-001 | |

------------------------------------------------------------------------------

# RISK MANAGEMENT

## Purpose

Geliştirme sürecindeki riskleri açıklar.

## Instructions

Her risk için;

- Etki
- Olasılık
- Azaltma Planı

belirtilmelidir.

## Output

| Risk ID | Description | Impact | Mitigation |
|----------|-------------|--------|------------|
| EXR-001 | | | |

------------------------------------------------------------------------------

# TRACEABILITY

## Purpose

Geliştirme planının kaynaklarını gösterir.

## Output

| Phase | Modules | Functional Requirements |
|--------|----------|-------------------------|
| PHASE-001 | MOD-001 | FR-001 |

------------------------------------------------------------------------------

# EXECUTION SUMMARY

## Purpose

Geliştirme planını en fazla 10 madde ile özetler.

------------------------------------------------------------------------------

# TRACEABILITY CHECK

Aşağıdaki kontroller yapılmalıdır.

✓ Tüm fazlar ID aldı mı?

✓ Fazlar doğru sırada mı?

✓ Modül referansları yazıldı mı?

✓ Functional Requirement referansları yazıldı mı?

✓ Bağımlılıklar tanımlandı mı?

✓ Milestone'lar oluşturuldu mu?

✓ Tamamlanma kriterleri yazıldı mı?

✓ Riskler değerlendirildi mi?

------------------------------------------------------------------------------

# DOCUMENT STATUS

| Item | Status |
|------|--------|
| Execution Completed | ☐ |
| Reviewed | ☐ |
| Approved | ☐ |

------------------------------------------------------------------------------
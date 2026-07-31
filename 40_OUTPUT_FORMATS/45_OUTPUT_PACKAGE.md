# OUTPUT PACKAGE

------------------------------------------------------------------------------

# DOCUMENT PURPOSE

Bu belge, AI Project OS tarafından üretilen proje çıktılarının teslim
özetidir.

Amaç;

- Üretilen belgeleri listelemek
- Belge durumlarını raporlamak
- Teslim paketini doğrulamak
- Eksikleri görünür hale getirmek
- Son kalite kontrolünü desteklemektir.

Bu belge Output Agent tarafından üretilir.

------------------------------------------------------------------------------

# PROJECT INFORMATION

## Purpose

Teslim edilen proje hakkında temel bilgileri içerir.

## Output

| Field | Value |
|--------|-------|
| Project Name | |
| Date | |
| Output Agent | Output Agent |
| Overall Status | |

------------------------------------------------------------------------------

# GENERATED DOCUMENTS

## Purpose

Gerçekten oluşturulan belgeleri listeler.

## Instructions

Yalnızca oluşturulmuş belgeler burada yer almalıdır.

## Output

| Document | Status | Notes |
|----------|--------|-------|
| 40_DISCOVERY.md | Generated | |
| 41_ARCHITECTURE.md | Generated | |

Status;

- Generated
- Updated

------------------------------------------------------------------------------

# PENDING DOCUMENTS

## Purpose

Henüz oluşturulmamış belgeleri listeler.

## Instructions

Tahmin yapılmamalıdır.

Gerçekte üretilmeyen belgeler burada yer almalıdır.

## Output

| Document | Reason |
|----------|--------|
| | |

------------------------------------------------------------------------------

# REVIEW REQUIRED

## Purpose

Gözden geçirilmesi gereken belgeleri listeler.

## Instructions

Aşağıdaki durumlarda kullanılmalıdır.

- Çelişki
- Eksik bilgi
- Tutarsızlık
- Düşük güven seviyesi

## Output

| Document | Reason |
|----------|--------|
| | |

------------------------------------------------------------------------------

# BLOCKED ITEMS

## Purpose

Tamamlanamayan belgeleri listeler.

## Instructions

Her engel için nedeni belirtilmelidir.

## Output

| Document | Blocking Reason |
|----------|-----------------|
| | |

------------------------------------------------------------------------------

# CONSISTENCY CHECK

## Purpose

Belgeler arası tutarlılığı değerlendirir.

## Output

| Check | Status | Notes |
|--------|--------|-------|
| Discovery → Architecture | ✔ | |
| Architecture → Modules | ✔ | |
| Modules → Database | ✔ | |
| Database → Execution | ✔ | |

Status;

✔ Pass

⚠ Review

✖ Failed

------------------------------------------------------------------------------

# TRACEABILITY REPORT

## Purpose

Referans zincirini doğrular.

## Instructions

Kontrol edilmesi gerekenler.

- FR Referansları

- ADR Referansları

- MOD Referansları

- TBL Referansları

- PHASE Referansları

## Output

| Reference Type | Status |
|----------------|--------|
| FR | ✔ |
| ADR | ✔ |
| MOD | ✔ |
| TBL | ✔ |
| PHASE | ✔ |

------------------------------------------------------------------------------

# PROJECT STATUS

## Purpose

Projenin mevcut durumunu özetler.

## Output

| Stage | Status |
|--------|--------|
| Discovery | Completed |
| Architecture | Completed |
| Modules | Completed |
| Database | Completed |
| Execution | Completed |
| Output Package | Completed |
| Challenge | Pending |

Status;

- Completed
- In Progress
- Pending
- Review Required
- Blocked

------------------------------------------------------------------------------

# DELIVERY SUMMARY

## Purpose

Teslim paketini kısa şekilde özetler.

## Instructions

En fazla 10 madde yaz.

------------------------------------------------------------------------------

# QUALITY GATE

Aşağıdaki kontroller yapılmalıdır.

✓ Tüm oluşturulan belgeler listelendi mi?

✓ Eksik belgeler belirtildi mi?

✓ Review gereken belgeler yazıldı mı?

✓ Blocked durumları belirtildi mi?

✓ Referans zinciri doğrulandı mı?

✓ Teslim paketi güncel mi?

------------------------------------------------------------------------------

# DOCUMENT STATUS

| Item | Status |
|------|--------|
| Output Package Completed | ☐ |
| Reviewed | ☐ |
| Approved | ☐ |

------------------------------------------------------------------------------
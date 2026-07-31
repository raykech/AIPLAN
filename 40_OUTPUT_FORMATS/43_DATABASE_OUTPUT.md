# DATABASE

------------------------------------------------------------------------------

# DOCUMENT PURPOSE

Bu belge, projenin mantıksal veri modelini tanımlar.

Amaç;

- Veritabanı yapısını oluşturmak
- Veri bütünlüğünü sağlamak
- Modüller ile veri ilişkisini göstermek
- Performans kararlarını belgelemek
- Sonraki geliştirme aşamaları için referans oluşturmaktır.

Bu belge Database Agent tarafından üretilir.

------------------------------------------------------------------------------

# DATABASE OVERVIEW

## Purpose

Veritabanının genel yapısını özetler.

## Instructions

Aşağıdaki bilgileri yazın.

- Veritabanı tipi
- Genel yaklaşım
- Veri modelleme stratejisi
- Kullanılan temel prensipler

------------------------------------------------------------------------------

# DATABASE TECHNOLOGY

## Purpose

Kullanılan veritabanı teknolojisini açıklar.

## Output

| Item | Value |
|------|-------|
| Database | |
| Version | |
| ORM / Driver | |
| Migration Tool | |

------------------------------------------------------------------------------

# ENTITY LIST

## Purpose

Projedeki tüm ana tabloları listeler.

## Instructions

Her tablo için benzersiz ID oluştur.

Format

TBL-001

## Output

| Table ID | Table Name | Module | Status |
|----------|------------|--------|--------|
| TBL-001 | | MOD-001 | Proposed |

------------------------------------------------------------------------------

# ENTITY DETAILS

## Purpose

Her tabloyu ayrıntılı açıklar.

## Instructions

Her tablo için aşağıdaki bilgiler yazılmalıdır.

## Output

| Field | Value |
|-------|-------|
| Table ID | |
| Table Name | |
| Purpose | |
| Module Reference | |
| Functional Requirement References | |
| Estimated Record Volume | |

------------------------------------------------------------------------------

# COLUMN DEFINITIONS

## Purpose

Alanları tanımlar.

## Output

| Column | Type | Nullable | Default | Description |
|--------|------|----------|----------|-------------|
| | | | | |

------------------------------------------------------------------------------

# PRIMARY KEYS

## Purpose

Primary Key yapısını açıklar.

## Output

| Table | Primary Key | Strategy |
|--------|-------------|----------|
| | | UUID / Auto Increment |

------------------------------------------------------------------------------

# FOREIGN KEYS

## Purpose

Tablolar arası ilişkileri açıklar.

## Output

| Table | Foreign Key | References | Relationship |
|--------|-------------|------------|--------------|
| | | | One-to-Many |

------------------------------------------------------------------------------

# INDEX STRATEGY

## Purpose

Performans amacıyla oluşturulan indeksleri açıklar.

## Instructions

Her indeks için gerekçe belirtilmelidir.

## Output

| Table | Index | Reason |
|--------|-------|--------|
| | | |

------------------------------------------------------------------------------

# CONSTRAINTS

## Purpose

Veri bütünlüğünü sağlayan kuralları açıklar.

## Output

| Constraint | Description |
|------------|-------------|
| NOT NULL | |
| UNIQUE | |
| CHECK | |
| FOREIGN KEY | |

------------------------------------------------------------------------------

# AUDIT STRATEGY

## Purpose

Kayıtların yaşam döngüsünü tanımlar.

## Instructions

Aşağıdaki alanların kullanımı değerlendirilmelidir.

- created_at
- updated_at
- deleted_at
- created_by
- updated_by

Kullanılmayacaksa nedeni belirtilmelidir.

------------------------------------------------------------------------------

# NORMALIZATION

## Purpose

Normalizasyon seviyesini açıklar.

## Instructions

- Normalizasyon seviyesi
- Denormalizasyon varsa gerekçesi

------------------------------------------------------------------------------

# PERFORMANCE CONSIDERATIONS

## Purpose

Performans kararlarını açıklar.

## Instructions

Örneğin;

- Büyük tablolar
- Sık sorgular
- Partition
- Cache desteği
- Arşivleme

------------------------------------------------------------------------------

# DATABASE RISKS

## Purpose

Veritabanına ait teknik riskleri açıklar.

## Output

| Risk ID | Description | Impact | Mitigation |
|----------|-------------|--------|------------|
| DBR-001 | | | |

------------------------------------------------------------------------------

# TRACEABILITY

## Purpose

Veri modelinin kaynaklarını gösterir.

## Output

| Table | Module | Functional Requirements |
|--------|--------|-------------------------|
| TBL-001 | MOD-001 | FR-001 |

------------------------------------------------------------------------------

# DATABASE SUMMARY

## Purpose

Veritabanını en fazla 10 maddeyle özetler.

------------------------------------------------------------------------------

# TRACEABILITY CHECK

Aşağıdaki kontroller yapılmalıdır.

✓ Tüm tablolar ID aldı mı?

✓ Modül referansları yazıldı mı?

✓ Functional Requirement referansları yazıldı mı?

✓ Foreign Key ilişkileri tanımlandı mı?

✓ Veri bütünlüğü açıklandı mı?

✓ Performans kararları yazıldı mı?

✓ Riskler değerlendirildi mi?

------------------------------------------------------------------------------

# DOCUMENT STATUS

| Item | Status |
|------|--------|
| Database Completed | ☐ |
| Reviewed | ☐ |
| Approved | ☐ |

------------------------------------------------------------------------------
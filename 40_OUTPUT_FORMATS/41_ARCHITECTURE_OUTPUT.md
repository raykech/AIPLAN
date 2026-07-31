# ARCHITECTURE

------------------------------------------------------------------------------

# DOCUMENT PURPOSE

Bu belge, Discovery çıktılarından türetilen teknik mimariyi tanımlar.

Amaç;

- Sistem mimarisini açıklamak
- Teknik kararları kayıt altına almak
- Katmanları tanımlamak
- Teknoloji seçimlerini gerekçelendirmek
- Sonraki Agent'lar için teknik referans oluşturmaktır.

Bu belge Architecture Agent tarafından üretilir.

------------------------------------------------------------------------------

# PROJECT OVERVIEW

## Purpose

Projenin teknik mimarisini kısa şekilde özetler.

## Instructions

Aşağıdaki konuları açıklayın.

- Genel mimari yaklaşımı
- Kullanılan mimari desen
- Temel teknoloji seçimi

------------------------------------------------------------------------------

# ARCHITECTURE STYLE

## Purpose

Seçilen mimari yaklaşımı açıklar.

## Instructions

Örneğin;

- Monolith
- Modular Monolith
- Microservice
- Event Driven
- Serverless

## Output

| Item | Value |
|------|-------|
| Style | |
| Reason | |

------------------------------------------------------------------------------

# SYSTEM LAYERS

## Purpose

Sistem katmanlarını tanımlar.

## Instructions

Katmanlar ve sorumlulukları yazılmalıdır.

## Output

| Layer | Responsibility |
|--------|----------------|
| Presentation | |
| Application | |
| Domain | |
| Infrastructure | |
| Data | |

------------------------------------------------------------------------------

# ARCHITECTURE DECISION RECORDS (ADR)

## Purpose

Önemli mimari kararları kayıt altına alır.

## Instructions

Her karar aşağıdaki formatta yazılmalıdır.

## Output

| ADR ID | Decision | Reason | Discovery Reference | Expected Impact |
|--------|----------|--------|---------------------|-----------------|
| ADR-001 | | | FR-001 | |

------------------------------------------------------------------------------

# TECHNOLOGY STACK

## Purpose

Kullanılan teknolojileri ve gerekçelerini açıklar.

## Instructions

Her teknoloji için;

- Amaç
- Gerekçe
- Alternatifler (varsa)

belirtilmelidir.

## Output

| Technology | Purpose | Reason | Alternative |
|------------|---------|--------|-------------|
| | | | |

------------------------------------------------------------------------------

# SYSTEM COMPONENTS

## Purpose

Ana sistem bileşenlerini tanımlar.

## Instructions

Her bileşenin görevi yazılmalıdır.

## Output

| Component | Responsibility |
|-----------|----------------|
| | |

------------------------------------------------------------------------------

# DATA FLOW

## Purpose

Sistemde verinin nasıl aktığını açıklar.

## Instructions

İstemci → Sunucu → Veritabanı vb. akış açıklanmalıdır.

------------------------------------------------------------------------------

# SECURITY CONSIDERATIONS

## Purpose

Temel güvenlik kararlarını açıklar.

## Instructions

Örneğin;

- Authentication
- Authorization
- Encryption
- Input Validation
- Secrets Management

## Output

| Topic | Decision | Reason |
|-------|----------|--------|
| | | |

------------------------------------------------------------------------------

# PERFORMANCE CONSIDERATIONS

## Purpose

Performans hedeflerini açıklar.

## Instructions

Örneğin;

- Cache
- Pagination
- Lazy Loading
- Queue
- CDN

## Output

| Topic | Strategy | Reason |
|-------|----------|--------|
| | | |

------------------------------------------------------------------------------

# SCALABILITY CONSIDERATIONS

## Purpose

Büyüme stratejisini açıklar.

## Instructions

Yatay ve dikey ölçeklenebilirlik değerlendirilmelidir.

------------------------------------------------------------------------------

# ARCHITECTURE RISKS

## Purpose

Teknik riskleri listeler.

## Instructions

Her risk için;

- Etki
- Olasılık
- Çözüm önerisi

belirtilmelidir.

## Output

| Risk ID | Description | Impact | Mitigation |
|---------|-------------|--------|------------|
| AR-001 | | | |

------------------------------------------------------------------------------

# ARCHITECTURE SUMMARY

## Purpose

Mimariyi kısa şekilde özetler.

## Instructions

En fazla 10 madde yaz.

------------------------------------------------------------------------------

# TRACEABILITY CHECK

Aşağıdaki kontroller yapılmalıdır.

✓ Tüm ADR kayıtları oluşturuldu mu?

✓ Discovery referansları eklendi mi?

✓ Teknoloji seçimleri gerekçelendirildi mi?

✓ Katmanlar tanımlandı mı?

✓ Güvenlik değerlendirildi mi?

✓ Performans değerlendirildi mi?

✓ Riskler yazıldı mı?

------------------------------------------------------------------------------

# DOCUMENT STATUS

| Item | Status |
|------|--------|
| Architecture Completed | ☐ |
| Reviewed | ☐ |
| Approved | ☐ |

------------------------------------------------------------------------------
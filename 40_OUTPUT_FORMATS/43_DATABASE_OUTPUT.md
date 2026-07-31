# DATABASE_OUTPUT

------------------------------------------------------------------------------

# PURPOSE

Bu belge Database Agent tarafından oluşturulur.

Amacı;

- Veri modelini oluşturmak
- İş kurallarını veritabanına yansıtmak
- Performans ve ölçeklenebilirliği planlamak
- Güvenliği değerlendirmek
- Geliştirme ekibine uygulanabilir bir veri modeli sunmaktır.

Bu belge tamamlanmadan geliştirme aşamasına geçilmemelidir.

------------------------------------------------------------------------------

# PROJECT INFORMATION

Project Name :

Prepared By :

Created Date :

------------------------------------------------------------------------------

# DATABASE SUMMARY

Database Engine :

Version :

Toplam Tablo :

Toplam Entity :

Toplam Relationship :

Tahmini Veri Hacmi :

Tahmini Günlük İşlem :

------------------------------------------------------------------------------

# DATABASE OVERVIEW

Genel veri modeli.

Temel tasarım yaklaşımı.

Normalizasyon seviyesi.

Önemli tasarım kararları.

------------------------------------------------------------------------------

# ENTITY LIST

Her Entity için;

Entity Name

Purpose

Description

Priority

Relationships

------------------------------------------------------------------------------

# TABLE DEFINITIONS

Her tablo aşağıdaki bilgilerle tanımlanmalıdır.

Table Name

Purpose

Primary Key

Foreign Keys

Indexes

Constraints

Estimated Row Count

Growth Estimate

------------------------------------------------------------------------------

# COLUMN DEFINITIONS

Her tablo için;

Column Name

Data Type

Nullable

Default Value

Validation Rules

Description

------------------------------------------------------------------------------

# RELATIONSHIPS

One-to-One

One-to-Many

Many-to-Many

Cascade Rules

Delete Rules

Update Rules

------------------------------------------------------------------------------

# BUSINESS RULES

Veritabanında uygulanacak iş kuralları.

Unique kuralları.

Validation kuralları.

Referential Integrity.

------------------------------------------------------------------------------

# INDEX STRATEGY

Primary Index

Unique Index

Composite Index

Foreign Key Index

Search Index

Full Text Index

------------------------------------------------------------------------------

# PERFORMANCE STRATEGY

Caching

Partitioning

Archiving

Read/Write Separation

Pagination

Query Optimization

------------------------------------------------------------------------------

# SECURITY

Sensitive Data

Encrypted Fields

Hashed Fields

Audit Fields

Retention Policy

KVKK / GDPR

------------------------------------------------------------------------------

# BACKUP & RECOVERY

Backup Strategy

Backup Frequency

Recovery Strategy

Disaster Recovery

------------------------------------------------------------------------------

# MIGRATION PLAN

Migration Order

Dependencies

Rollback Strategy

------------------------------------------------------------------------------

# DATABASE DIAGRAMS

ER Diagram

Logical Database Diagram

Physical Database Diagram

Relationship Diagram

(Not: İstenirse otomatik üretilir.)

------------------------------------------------------------------------------

# NEXT AGENT HANDOVER

Next Agent :

EXECUTION_AGENT

Hazır Bilgiler

Geliştirme öncelikleri

Riskler

Açık Sorular

Bağımlılıklar

------------------------------------------------------------------------------

# QUALITY CHECK

☐ Tüm tablolar tanımlandı

☐ Entity'ler doğrulandı

☐ İlişkiler oluşturuldu

☐ İş kuralları yazıldı

☐ Performans değerlendirildi

☐ Güvenlik değerlendirildi

☐ Diyagram ihtiyacı belirlendi

☐ Sonraki Agent'a aktarım hazır

------------------------------------------------------------------------------

# FINAL PRINCIPLE

İyi bir veritabanı tasarımı;

çok tablo oluşturmak değildir.

İş kurallarını doğru temsil eden,

performanslı,

güvenli,

ölçeklenebilir

ve sürdürülebilir

bir veri modeli oluşturmaktır.
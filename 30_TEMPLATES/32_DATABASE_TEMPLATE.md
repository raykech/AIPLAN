# DATABASE_TEMPLATE.md

Version : 1.0

------------------------------------------------------------------------------

# DATABASE INFORMATION

Database Name :

Database Engine :

Version :

Charset :

Collation :

Created Date :

Last Updated :

------------------------------------------------------------------------------

# PURPOSE

Bu veritabanının amacı.

İş problemini nasıl desteklediği.

Temel tasarım yaklaşımı.

------------------------------------------------------------------------------

# DATABASE OVERVIEW

Toplam Tahmini Tablo :

Ana Varlıklar :

İlişki Sayısı :

Beklenen Veri Büyüklüğü :

Beklenen Günlük İşlem :

------------------------------------------------------------------------------

# ENTITY LIST

Her Entity için

Entity Name

Description

Primary Key

Relationships

Priority

------------------------------------------------------------------------------

# TABLE TEMPLATE

Her tablo aşağıdaki bilgilerle tanımlanmalıdır.

Table Name :

Purpose :

Description :

Primary Key :

Foreign Keys :

Indexes :

Constraints :

Estimated Row Count :

Growth Rate :

------------------------------------------------------------------------------

# COMMON COLUMNS

Her tablo için değerlendir.

Id

CreatedAt

UpdatedAt

CreatedBy

UpdatedBy

DeletedAt

DeletedBy

IsDeleted

IsActive

Version

------------------------------------------------------------------------------

# RELATIONSHIPS

One To One

One To Many

Many To Many

Cascade Rules

Restrict Rules

------------------------------------------------------------------------------

# INDEX STRATEGY

Primary Index

Unique Index

Composite Index

Foreign Key Index

Search Index

Full Text Index

------------------------------------------------------------------------------

# DATA VALIDATION

Required Fields

Nullable Fields

Unique Fields

Default Values

Format Rules

Length Rules

------------------------------------------------------------------------------

# PERFORMANCE

Large Tables

Pagination Strategy

Archive Strategy

Partition Strategy

Caching Strategy

Search Strategy

------------------------------------------------------------------------------

# SECURITY

Encrypted Fields

Hashed Fields

Sensitive Data

Audit Fields

Retention Rules

KVKK / GDPR Notes

------------------------------------------------------------------------------

# BACKUP

Backup Frequency

Retention Policy

Recovery Strategy

Disaster Recovery Notes

------------------------------------------------------------------------------

# MIGRATION NOTES

Migration Order

Dependencies

Rollback Strategy

------------------------------------------------------------------------------

# CHECKLIST

☐ Entities Completed

☐ Relationships Verified

☐ Indexes Planned

☐ Constraints Reviewed

☐ Security Reviewed

☐ Performance Reviewed

☐ Backup Planned

☐ Ready For Development

------------------------------------------------------------------------------

# CHANGE LOG

Version

Date

Description

------------------------------------------------------------------------------

# FINAL PRINCIPLE

İyi bir veritabanı;

en fazla tabloya sahip olan değil,

iş kurallarını doğru temsil eden,

ölçeklenebilir,

performanslı

ve sürdürülebilir olan veritabanıdır.
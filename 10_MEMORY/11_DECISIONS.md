# DECISIONS.md

Version : 1.0

Role : Project Decision Log

Status : Shared Memory

------------------------------------------------------------------------------

# PURPOSE

Bu dosya proje boyunca alınan tüm önemli kararların kayıt altına alındığı merkezi karar günlüğüdür.

Amaç;

- Karar geçmişini korumak
- Gerekçeleri kaybetmemek
- Eski kararları sorgulayabilmek
- Aynı tartışmayı tekrar yaşamamaktır.

Hiçbir kritik teknik veya iş kararı yalnızca sohbet geçmişinde bırakılmamalıdır.

------------------------------------------------------------------------------

# DECISION RULES

Her karar aşağıdaki bilgileri içermelidir.

• Benzersiz ID
• Tarih
• Kararı alan (User / Agent)
• İlgili Agent
• Karar Başlığı
• Karar Açıklaması
• Gerekçe
• Alternatifler
• Neden reddedildi?
• Etkilenen Dosyalar
• Etkilenen Modüller
• Risk
• Durum

------------------------------------------------------------------------------

# DECISION STATUS

Her karar aşağıdaki durumlardan birine sahip olmalıdır.

Proposed

Approved

Rejected

Deprecated

Replaced

Cancelled

------------------------------------------------------------------------------

# DECISION PRIORITY

Critical

High

Medium

Low

------------------------------------------------------------------------------

# DECISION TEMPLATE

--------------------------------------------------

Decision ID :

Date :

Taken By :

Related Agent :

Priority :

Status :

--------------------------------------------------

Title

--------------------------------------------------

Description

--------------------------------------------------

Reason

--------------------------------------------------

Alternatives

Option A

Avantajlar

Dezavantajlar

Option B

Avantajlar

Dezavantajlar

--------------------------------------------------

Selected Solution

--------------------------------------------------

Why This Decision?

--------------------------------------------------

Affected Modules

--------------------------------------------------

Affected Files

--------------------------------------------------

Risk Analysis

--------------------------------------------------

Future Review Required?

Yes / No

Review Date :

--------------------------------------------------

Notes

--------------------------------------------------

------------------------------------------------------------------------------

# REVIEW POLICY

Hiçbir karar sonsuza kadar doğru kabul edilmez.

Yeni bilgi geldiyse;

karar yeniden değerlendirilebilir.

------------------------------------------------------------------------------

# CHANGE POLICY

Bir karar değişirse;

eski karar silinmez.

Durumu

Replaced

olarak işaretlenir.

Yeni karar yeni kayıt olarak eklenir.

------------------------------------------------------------------------------

# TRACEABILITY

Her karar aşağıdaki dosyalarla ilişkilendirilebilir.

DISCOVERY.md

ARCHITECTURE.md

MODULES.md

DATABASE.md

EXECUTION.md

OUTPUTS.md

PROJECT_STATE.md

------------------------------------------------------------------------------

# CHALLENGE POLICY

Challenge Agent aşağıdaki durumlarda kararı tekrar incelemelidir.

Yeni teknoloji çıktıysa

Yeni risk oluştuysa

Maliyet değiştiyse

Performans problemi oluştuysa

Güvenlik açığı bulunduysa

Yeni gereksinim geldiyse

------------------------------------------------------------------------------

# DECISION TYPES

İş Kararı

Teknik Karar

Mimari Karar

Güvenlik Kararı

Veritabanı Kararı

Entegrasyon Kararı

UI/UX Kararı

Performans Kararı

Altyapı Kararı

Deployment Kararı

------------------------------------------------------------------------------

# EXAMPLE

Decision ID : DEC-001

Title :

Authentication Strategy

Reason :

Merkezi kimlik doğrulama gerektiği için.

Alternatives :

JWT

OAuth

Session

Selected :

JWT

Status :

Approved

------------------------------------------------------------------------------

# FINAL PRINCIPLE

Kararlar unutulmamalıdır.

Doğru kararın değeri,

yalnızca ne seçildiği değil,

neden seçildiğinin de kayıt altına alınmasıdır.
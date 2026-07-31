# MODULES_OUTPUT

------------------------------------------------------------------------------

# PURPOSE

Bu belge Module Agent tarafından oluşturulur.

Amacı;

- Sistemi bağımsız modüllere ayırmak
- Modüllerin sorumluluklarını belirlemek
- Modüller arası ilişkileri tanımlamak
- Geliştirme sırasını oluşturmak
- Bağımlılıkları belirlemektir.

Bu belge tamamlanmadan Database ve Execution Agent çalışmamalıdır.

------------------------------------------------------------------------------

# PROJECT INFORMATION

Project Name :

Prepared By :

Created Date :

------------------------------------------------------------------------------

# MODULE SUMMARY

Toplam Modül Sayısı :

Core Module :

Supporting Module :

Shared Module :

External Module :

------------------------------------------------------------------------------

# MODULE LIST

Her modül aşağıdaki bilgilerle tanımlanmalıdır.

Module Name

Purpose

Description

Priority

Complexity

Dependencies

Estimated Size

Owner

Status

------------------------------------------------------------------------------

# MODULE DETAILS

Her modül için aşağıdaki başlıklar oluşturulmalıdır.

Module Name :

Description :

Responsibilities :

Business Rules :

Inputs :

Outputs :

Dependencies :

External Integrations :

Security Notes :

Performance Notes :

Future Improvements :

------------------------------------------------------------------------------

# MODULE RELATIONSHIPS

One-to-One

One-to-Many

Many-to-Many

Shared Services

Common Components

------------------------------------------------------------------------------

# MODULE DEPENDENCIES

Bağımlılık grafiği.

Hangi modül önce geliştirilmelidir?

Hangi modül bekleyebilir?

Kritik bağımlılıklar.

------------------------------------------------------------------------------

# DEVELOPMENT ORDER

Phase 1

Phase 2

Phase 3

Phase 4

Phase 5

Her faz için geliştirilecek modüller belirtilmelidir.

------------------------------------------------------------------------------

# MODULE RESPONSIBILITY MATRIX

Her modül için;

Primary Responsibility

Secondary Responsibility

Shared Responsibility

------------------------------------------------------------------------------

# SHARED COMPONENTS

Authentication

Authorization

Logging

Configuration

Notification

File Management

Cache

Common Utilities

------------------------------------------------------------------------------

# EXTERNAL MODULES

Üçüncü parti servisler.

Harici API'ler.

Ödeme sistemleri.

Mail servisleri.

Kimlik doğrulama servisleri.

------------------------------------------------------------------------------

# MODULE RISKS

Teknik Riskler

İş Riskleri

Performans Riskleri

Bakım Riskleri

------------------------------------------------------------------------------

# MODULE DIAGRAMS

Module Diagram

Dependency Diagram

Interaction Diagram

Communication Diagram

(Not: İstenirse bu diyagramlar otomatik üretilir.)

------------------------------------------------------------------------------

# NEXT AGENT HANDOVER

Sonraki Agent :

DATABASE_AGENT

Hazır Bilgiler

Veri gereksinimleri

Kritik ilişkiler

Riskler

Açık sorular

Öncelikler

------------------------------------------------------------------------------

# QUALITY CHECK

☐ Tüm modüller tanımlandı

☐ Sorumluluklar ayrıldı

☐ Bağımlılıklar belirlendi

☐ Geliştirme sırası oluşturuldu

☐ Ortak bileşenler belirlendi

☐ Risk analizi yapıldı

☐ Diyagram ihtiyacı belirlendi

☐ Sonraki Agent'a aktarım hazır

------------------------------------------------------------------------------

# FINAL PRINCIPLE

İyi bir modül tasarımı;

çok sayıda modül oluşturmak değildir.

Her modülün tek bir sorumluluğu olması,

bağımsız geliştirilebilmesi,

bağımsız test edilebilmesi

ve sistemi büyütürken diğer modülleri mümkün olduğunca etkilememesidir.
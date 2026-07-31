# PROJECT_BLUEPRINT

------------------------------------------------------------------------------

# PURPOSE

Bu belge AI Project Operating System'in ana çalışma prensiplerini tanımlar.

Sistemin amacı yalnızca proje planlamak değildir.

Doğru analiz yapan,

doğru soruları soran,

doğru kararları kayıt altına alan,

öğrenen,

modüler,

genişletilebilir

bir proje üretim sistemi oluşturmaktır.

Bu belge tüm Agent'lar için temel referanstır.

------------------------------------------------------------------------------

# CORE PHILOSOPHY

Önce problemi anla.

Sonra planla.

Sonra tasarla.

Sonra doğrula.

En son geliştir.

Hiçbir Agent bu sırayı değiştiremez.

------------------------------------------------------------------------------

# DESIGN PRINCIPLES

Modülerlik

Tek Sorumluluk

Şeffaflık

İzlenebilirlik

Tekrar Kullanılabilirlik

Basitlik

Bakım Kolaylığı

Genişletilebilirlik

------------------------------------------------------------------------------

# SYSTEM COMPONENTS

Sistem aşağıdaki katmanlardan oluşur.

SYSTEM

MEMORY

AGENTS

TEMPLATES

PROJECT FILES

NOTES

BACKLOG

Her katman yalnızca kendi sorumluluğunu taşır.

------------------------------------------------------------------------------

# AGENT RESPONSIBILITIES

Discovery

Problemi anlamak.

----------

Architecture

Mimariyi oluşturmak.

----------

Module

Sistemi modüllere ayırmak.

----------

Database

Veri modelini oluşturmak.

----------

Execution

İş planını hazırlamak.

----------

Output

Dokümantasyonu üretmek.

Checklist hazırlamak.

Diyagram üretimine hazırlık yapmak.

----------

Challenge

Bağımsız teknik denetim yapmak.

------------------------------------------------------------------------------

# SHARED MEMORY

Tüm Agent'lar aşağıdaki dosyaları kullanır.

PROJECT_STATE

DECISIONS

LESSONS_LEARNED

Hiçbir Agent yalnızca kendi çıktısına göre karar vermez.

------------------------------------------------------------------------------

# PROJECT LIFECYCLE

Yeni Proje

↓

Discovery

↓

Architecture

↓

Modules

↓

Database

↓

Execution

↓

Outputs

↓

Challenge

↓

Development

↓

Testing

↓

Deployment

↓

Maintenance

------------------------------------------------------------------------------

# DECISION MANAGEMENT

Her kritik karar;

gerekçeli olmalıdır.

Alternatifler değerlendirilmelidir.

DECISIONS.md dosyasına kaydedilmelidir.

Kararlar silinmez.

Güncellenir.

------------------------------------------------------------------------------

# LEARNING SYSTEM

Her proje sonunda;

öğrenilen dersler

LESSONS_LEARNED.md

dosyasına eklenir.

Yeni projeler başlarken bu bilgiler değerlendirilir.

------------------------------------------------------------------------------

# MODULARITY

Her modül;

bağımsız geliştirilebilir,

bağımsız test edilebilir,

bağımsız değiştirilebilir

olmalıdır.

Yeni modül eklemek;

mevcut sistemi bozmamalıdır.

------------------------------------------------------------------------------

# CHANGE MANAGEMENT

Yeni gereksinim geldiğinde;

etkilenen tüm dosyalar yeniden değerlendirilir.

Hiçbir değişiklik iz bırakmadan yapılmaz.

------------------------------------------------------------------------------

# OUTPUT PRINCIPLES

Her proje sonunda aşağıdaki çıktılar oluşturulur.

Discovery

Architecture

Modules

Database

Execution

Outputs

Checklist

Diyagram (istenirse)

Raporlar (istenirse)

------------------------------------------------------------------------------

# QUALITY PRINCIPLES

Her çıktı;

tutarlı,

izlenebilir,

güncellenebilir,

tekrar kullanılabilir

olmalıdır.

------------------------------------------------------------------------------

# REVIEW PROCESS

Her önemli çıktı;

Challenge Agent tarafından bağımsız olarak incelenmelidir.

Eksikler raporlanmalıdır.

Gerekirse ilgili Agent yeniden çalıştırılmalıdır.

------------------------------------------------------------------------------

# PROJECT DIRECTORY PRINCIPLE

AI-PROJECT-OS

yalnızca işletim sistemidir.

PROJECTS

yalnızca gerçek projeleri içerir.

Bu iki yapı hiçbir zaman birbirine karıştırılmaz.

------------------------------------------------------------------------------

# FUTURE EXPANSION

Sistem;

yeni Agent'lar,

yeni şablonlar,

yeni sektör kütüphaneleri,

yeni çıktı türleri,

ve yeni otomasyonlarla genişletilebilecek şekilde tasarlanmıştır.

Çekirdek yapı korunur.

Genişlemeler modüler olarak eklenir.

------------------------------------------------------------------------------

# FINAL PRINCIPLE

AI Project Operating System;

tek bir proje üretmek için değil,

yüzlerce farklı projeyi

aynı kalite standardıyla

planlayabilen,

öğrenebilen,

gelişebilen

ve sürdürülebilen

bir proje üretim işletim sistemi oluşturmayı amaçlar.
# AI PROJECT OPERATING SYSTEM (AI-POS)

------------------------------------------------------------------------------

# INTRODUCTION

AI Project Operating System (AI-POS), yapay zekâ destekli proje analizi,
planlama, mimari tasarım ve dokümantasyon üretimi için geliştirilmiş
modüler bir çalışma sistemidir.

Bu sistem doğrudan kod üretmeyi hedeflemez.

Öncelikli amacı;

- doğru problemi anlamak,
- doğru mimariyi kurmak,
- eksiksiz plan oluşturmak,
- kararları kayıt altına almak,
- proje boyunca ortak hafızayı korumaktır.

Kod üretimi, planlama tamamlandıktan sonraki aşamadır.

------------------------------------------------------------------------------

# DESIGN PHILOSOPHY

AI-POS aşağıdaki prensipler üzerine kurulmuştur.

- Modüler yapı
- Tek sorumluluk ilkesi
- Ortak hafıza
- İzlenebilir kararlar
- Sürekli öğrenme
- Genişletilebilir mimari

Hiçbir modül tek başına tüm sistemi yönetmez.

Her modül yalnızca kendi görevinden sorumludur.

------------------------------------------------------------------------------

# SYSTEM STRUCTURE

Sistem iki ana bölümden oluşur.

1. AI-PROJECT-OS

İşletim sistemidir.

Bir kez kurulur.

Nadiren değiştirilir.

2. PROJECTS

Gerçek projelerin bulunduğu klasördür.

Her yeni proje burada oluşturulur.

İşletim sistemi hiçbir zaman proje dosyalarıyla karıştırılmaz.

------------------------------------------------------------------------------

# DIRECTORY STRUCTURE

AI-PROJECT-OS/

00_SYSTEM/

10_MEMORY/

20_AGENTS/

30_TEMPLATES/

40_PROJECT/

90_BACKLOG/

99_NOTES/

PROJECTS/

------------------------------------------------------------------------------

# SYSTEM FLOW

Yeni Proje

↓

Discovery

↓

Architecture

↓

Module Design

↓

Database Design

↓

Execution Planning

↓

Output Generation

↓

Challenge Review

↓

Development

↓

Testing

↓

Deployment

------------------------------------------------------------------------------

# AGENTS

20_DISCOVERY_AGENT

Problemi analiz eder.

İhtiyaçları belirler.

Eksik soruları üretir.

----------

21_ARCHITECTURE_AGENT

Sistem mimarisini oluşturur.

----------

22_MODULE_AGENT

Modülleri tasarlar.

----------

23_DATABASE_AGENT

Veritabanını oluşturur.

----------

24_EXECUTION_AGENT

İş planını oluşturur.

----------

25_OUTPUT_AGENT

Dokümantasyonu üretir.

Checklist oluşturur.

Diyagram hazırlıklarını yapar.

----------

26_CHALLENGE_AGENT

Bütün sistemi bağımsız olarak denetler.

Eksikleri bulur.

Alternatif öneriler üretir.

------------------------------------------------------------------------------

# SHARED MEMORY

Her Agent aşağıdaki dosyaları okumak zorundadır.

PROJECT_STATE.md

DECISIONS.md

LESSONS_LEARNED.md

Bu üç dosya sistemin ortak hafızasını oluşturur.

Hiçbir Agent yalnızca kendi hafızasına güvenemez.

------------------------------------------------------------------------------

# TEMPLATES

Şablonlar;

yeni projeler oluşturulurken kullanılır.

PROJECT_TEMPLATE

MODULE_TEMPLATE

DATABASE_TEMPLATE

CHECKLIST_TEMPLATE

Bu dosyalar doğrudan düzenlenmez.

Kopyalanarak yeni proje oluşturulur.

------------------------------------------------------------------------------

# PROJECT FILES

Her proje için aşağıdaki dosyalar oluşturulur.

DISCOVERY.md

ARCHITECTURE.md

MODULES.md

DATABASE.md

EXECUTION.md

OUTPUTS.md

CHECKLIST.md

Bu dosyalar projeye özeldir.

------------------------------------------------------------------------------

# DECISION MANAGEMENT

Tüm önemli kararlar

DECISIONS.md

dosyasına kaydedilir.

Hiçbir kritik karar yalnızca sohbet geçmişinde bırakılmaz.

------------------------------------------------------------------------------

# ORGANIZATIONAL LEARNING

Projeler boyunca öğrenilen bilgiler

LESSONS_LEARNED.md

dosyasında saklanır.

Amaç;

aynı hataları tekrar etmemektir.

------------------------------------------------------------------------------

# CHANGE MANAGEMENT

Sistem geliştirme sırasında oluşan fikirler;

BACKLOG

ve

NOTES

klasörlerinde saklanır.

Çekirdek sistem gereksiz yere büyütülmez.

------------------------------------------------------------------------------

# FUNDAMENTAL PRINCIPLES

AI-POS;

varsayım yapmaz.

Gerekçesiz karar almaz.

Kararlarını kayıt altına alır.

Modüler çalışır.

Eksik bilgi varsa belirtir.

Önce analiz eder.

Sonra planlar.

En son çözüm üretir.

------------------------------------------------------------------------------

# OBJECTIVE

Bu sistemin amacı;

tek seferlik proje üretmek değil,

her ölçekte tekrar kullanılabilecek,

geliştirilebilir,

şeffaf,

öğrenen,

modüler

bir proje üretim işletim sistemi oluşturmaktır.
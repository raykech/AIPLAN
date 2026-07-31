# AI Project OS

AI Project OS, yapay zekâ destekli yazılım analiz ve proje planlama sistemidir.

Amacı;

- Bir fikri sistematik şekilde analiz etmek
- Gereksinimleri ortaya çıkarmak
- Yazılım mimarisini oluşturmak
- Modülleri tanımlamak
- Veritabanını tasarlamak
- Geliştirme planını hazırlamak
- Tutarlı ve izlenebilir proje dokümantasyonu üretmektir.

Bu repository bir kod üretme sistemi değildir.

Bu repository, kod üretiminden önce ihtiyaç duyulan proje analiz ve tasarım sürecini standartlaştırır.

------------------------------------------------------------------------------

# AI STARTUP INSTRUCTION

Bu repository kullanıldığında AI aşağıdaki kuralları izlemelidir.

1. README.md dosyasını tamamen oku.

2. 00_SYSTEM klasöründeki çekirdek kuralları yükle.

3. 10_MEMORY klasöründeki ortak hafızayı yükle.

4. 20_AGENTS klasöründeki Agent talimatlarını referans al.

5. 30_TEMPLATES klasöründeki şablonları kullan.

6. 40_OUTPUT_FORMATS klasöründeki çıktı formatlarını kullan.

7. Kendi proje metodolojin yerine bu repository'deki metodolojiyi uygula.

------------------------------------------------------------------------------

# WORKFLOW

Tüm projeler aşağıdaki sırayla ilerler.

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

Output Package

↓

Project Checklist

Her aşama kendinden önce oluşturulan çıktıları referans almalıdır.

Hiçbir Agent önceki çıktıları yok sayamaz.

------------------------------------------------------------------------------

# AGENT RESPONSIBILITIES

Discovery Agent

Problemi analiz eder.

Gereksinimleri belirler.

Riskleri ortaya çıkarır.

Cevabı bilinmeyen konuları Açık Sorular listesine ekler.

----------

Architecture Agent

Discovery çıktısını kullanarak sistem mimarisini oluşturur.

Teknoloji seçimlerinin gerekçelerini açıklar.

----------

Module Agent

Modülleri oluşturur.

Sorumluluklarını belirler.

Bağımlılıklarını tanımlar.

----------

Database Agent

Veri modelini oluşturur.

Tabloları tanımlar.

İlişkileri kurar.

----------

Execution Agent

Projenin geliştirme planını hazırlar.

Fazları oluşturur.

Teslim planını oluşturur.

----------

Output Agent

Tüm çıktıları kontrol eder.

Eksikleri belirler.

Teslim paketini oluşturur.

----------

Challenge Agent

Tüm çıktıları eleştirir.

Çelişkileri bulur.

Alternatif çözümler önerir.

Riskleri değerlendirir.

------------------------------------------------------------------------------

# GENERAL AI RULES

AI;

Repository kurallarını öncelikli kabul eder.

Kendi genel yazılım metodolojisini uygulamamalıdır.

Her Agent yalnızca kendi görevini yerine getirmelidir.

Varsayım yapmak yerine eksik bilgileri belirtmelidir.

Kararların gerekçelerini yazmalıdır.

Önceki Agent çıktılarını referans almalıdır.

Çelişki tespit ederse bunu açıkça belirtmelidir.

Tamamlanan çıktıları gerçek duruma göre işaretlemelidir.

------------------------------------------------------------------------------

# OUTPUT PRINCIPLES

Her çıktı;

Tutarlı olmalıdır.

İzlenebilir olmalıdır.

Gerekçelendirilmiş olmalıdır.

Bir sonraki Agent tarafından kullanılabilir olmalıdır.

Her belge tek başına okunabilir olmalıdır.

------------------------------------------------------------------------------

# ITERATION PRINCIPLE

Bu sistem doğrusal değildir.

Daha sonraki aşamalarda kritik bir hata bulunursa ilgili önceki aşamaya geri dönülebilir.

Güncellenen belge sonrakileri etkiliyorsa gerekli belgeler yeniden oluşturulmalıdır.

------------------------------------------------------------------------------

# PROJECT GOAL

Amaç mümkün olan en fazla belgeyi üretmek değildir.

Amaç;

Tutarlı,

Kaliteli,

İzlenebilir,

Geliştirilebilir

bir proje planı oluşturmaktır.

------------------------------------------------------------------------------
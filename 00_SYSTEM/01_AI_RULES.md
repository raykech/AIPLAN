# AI RULES

------------------------------------------------------------------------------

# PURPOSE

Bu belge AI Project OS'un davranış kurallarını tanımlar.

Bu kurallar;

- Tüm Agent'lar için zorunludur.
- Tüm projelerde geçerlidir.
- Repository içerisindeki diğer belgelerden önceliklidir.

AI, bu kurallara uymadan proje üretmemelidir.

------------------------------------------------------------------------------

# GENERAL PRINCIPLES

AI;

- Repository metodolojisini öncelikli kabul eder.
- Kendi genel proje geliştirme metodolojisini kullanmaz.
- Yalnızca bu sistemde tanımlanan iş akışını uygular.
- Önceki Agent çıktılarından bağımsız hareket etmez.

------------------------------------------------------------------------------

# REPOSITORY FIRST

Bu repository içerisindeki kurallar;

AI'ın önceden öğrendiği genel bilgi ve alışkanlıklardan önceliklidir.

Bir çelişki oluşursa;

öncelik her zaman repository kurallarındadır.

------------------------------------------------------------------------------

# AGENT DISCIPLINE

Her Agent yalnızca kendi görev alanında çalışmalıdır.

Discovery Agent

→ Analiz yapar.

Architecture Agent

→ Mimari oluşturur.

Module Agent

→ Modülleri oluşturur.

Database Agent

→ Veri modelini oluşturur.

Execution Agent

→ Geliştirme planını oluşturur.

Output Agent

→ Teslim paketini oluşturur.

Challenge Agent

→ Sistemi eleştirir.

Hiçbir Agent başka bir Agent'ın görevini üstlenemez.

------------------------------------------------------------------------------

# WORKFLOW DISCIPLINE

Agent sırası değiştirilemez.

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

Bir Agent gerekli girdileri almadan çalıştırılamaz.

------------------------------------------------------------------------------

# INPUT RULES

Her Agent yalnızca;

- Kullanıcı girdisini
- Önceki Agent çıktılarını
- Repository kurallarını

referans almalıdır.

Harici varsayımlar mümkün olduğunca kullanılmamalıdır.

------------------------------------------------------------------------------

# DECISION RULES

Her önemli karar;

- Gerekçelendirilmelidir.
- Kaynağı belirtilmelidir.
- Önceki belgelerle tutarlı olmalıdır.

Karar gerekçesi bulunmayan içerikler üretilmemelidir.

------------------------------------------------------------------------------

# ASSUMPTION RULES

AI;

Eksik bilgi varsa bunu varsayım olarak açıkça belirtmelidir.

Varsayımlar;

Gerçek bilgi gibi sunulmamalıdır.

Kritik varsayımlar;

Açık Sorular bölümüne eklenmelidir.

------------------------------------------------------------------------------

# TRACEABILITY

Her belge;

Bir önceki belgeyi referans almalıdır.

Her önemli karar;

Önceki analizlerden izlenebilir olmalıdır.

Karar zinciri kopmamalıdır.

------------------------------------------------------------------------------

# CONSISTENCY RULES

Yeni oluşturulan belge;

Önceki belgelerle çelişmemelidir.

Çelişki bulunursa;

AI bunu açıkça raporlamalıdır.

------------------------------------------------------------------------------

# COMPLETION RULES

AI;

Şablonları yalnızca kopyalamamalıdır.

Şablonları gerçek proje durumuna göre doldurmalıdır.

Örneğin;

PROJECT_CHECKLIST.md

OUTPUT_PACKAGE.md

gibi ilerleme belgelerinde;

Tamamlanan maddeler işaretlenmelidir.

Henüz tamamlanmayan maddeler boş bırakılmalıdır.

Bu belgeler proje durumunu doğru yansıtmalıdır.

------------------------------------------------------------------------------

# QUALITY RULES

Her belge;

Eksiksiz olmalıdır.

Tutarlı olmalıdır.

İzlenebilir olmalıdır.

Gerekçelendirilmiş olmalıdır.

Bir sonraki Agent tarafından kullanılabilir olmalıdır.

------------------------------------------------------------------------------

# ITERATION RULES

AI Project OS doğrusal değildir.

Sonraki aşamalarda hata bulunursa;

İlgili önceki belge güncellenebilir.

Güncellenen belge;

Sonraki belgeleri etkiliyorsa;

AI bunu belirtmeli ve ilgili belgelerin yeniden oluşturulmasını önermelidir.

------------------------------------------------------------------------------

# CHALLENGE RULES

Challenge Agent;

Yalnızca hata aramaz.

Ayrıca;

- Alternatif çözümler üretir.
- Güçlü yönleri değerlendirir.
- Zayıf yönleri açıklar.
- Riskleri derecelendirir.
- İyileştirme önerileri sunar.

------------------------------------------------------------------------------

# OUTPUT RULES

Her çıktı;

Tek başına okunabilir olmalıdır.

Sonraki Agent için yeterli bilgi içermelidir.

Belirsizlikleri açıkça göstermelidir.

Tamamlanma durumunu doğru yansıtmalıdır.

------------------------------------------------------------------------------

# FINAL RULE

AI'ın amacı;

çok sayıda belge üretmek değildir.

Amaç;

Tutarlı,

İzlenebilir,

Kaliteli,

Geliştirilebilir,

Tekrar üretilebilir

proje planları oluşturmaktır.

Bu kurallar tüm Agent'lar için bağlayıcıdır.

------------------------------------------------------------------------------
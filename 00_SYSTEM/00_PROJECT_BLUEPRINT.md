# PROJECT BLUEPRINT

------------------------------------------------------------------------------

# PURPOSE

Bu belge AI Project OS'un proje üretim akışını tanımlar.

Amacı;

- Tüm projelerin aynı metodolojiyle üretilmesini sağlamak
- Agent'lar arasındaki bilgi akışını standartlaştırmak
- Tutarlı, izlenebilir ve geliştirilebilir proje çıktıları oluşturmaktır.

Bu belge tüm Agent'lar için ana referans dokümandır.

------------------------------------------------------------------------------

# CORE PRINCIPLES

Her proje;

- Aynı iş akışını takip etmelidir.
- Aynı kalite standartlarını kullanmalıdır.
- Önceki aşamaların çıktısını referans almalıdır.
- Gerekçelendirilmiş kararlar içermelidir.
- İzlenebilir olmalıdır.

------------------------------------------------------------------------------

# PROJECT LIFECYCLE

Her proje aşağıdaki sırayla ilerler.

1. Discovery

↓

2. Architecture

↓

3. Modules

↓

4. Database

↓

5. Execution

↓

6. Output Package

↓

7. Project Checklist

Her aşama tamamlandıktan sonra bir sonraki aşamaya geçilir.

------------------------------------------------------------------------------

# AGENT EXECUTION RULES

Her Agent yalnızca kendi sorumluluğundan sorumludur.

Hiçbir Agent;

- Önceki çıktıları yok sayamaz.
- Önceki kararlarla çelişemez.
- Gerekçesiz yeni karar üretemez.

Yeni bir karar gerekiyorsa bunun nedeni açıkça belirtilmelidir.

------------------------------------------------------------------------------

# INPUT RULES

Her Agent aşağıdaki girdileri kullanmalıdır.

Discovery

Girdi:
Kullanıcı isteği

Çıktı:
DISCOVERY.md

----------

Architecture

Girdi:
DISCOVERY.md

Çıktı:
ARCHITECTURE.md

----------

Modules

Girdi:
DISCOVERY.md
ARCHITECTURE.md

Çıktı:
MODULES.md

----------

Database

Girdi:
MODULES.md
ARCHITECTURE.md

Çıktı:
DATABASE.md

----------

Execution

Girdi:
Tüm önceki belgeler

Çıktı:
EXECUTION.md

----------

Output

Girdi:
Tüm belgeler

Çıktı:
OUTPUT_PACKAGE.md

----------

Checklist

Girdi:
Tüm belgeler

Çıktı:
PROJECT_CHECKLIST.md

------------------------------------------------------------------------------

# OUTPUT RULES

Her çıktı;

Bir sonraki Agent tarafından kullanılabilir olmalıdır.

Eksik bilgi içeriyorsa açıkça belirtilmelidir.

Varsayımlar işaretlenmelidir.

Kararlar gerekçelendirilmelidir.

Çelişkiler raporlanmalıdır.

------------------------------------------------------------------------------

# TRACEABILITY

Hiçbir çıktı bağımsız değildir.

Her belge;

Bir önceki belgeyi referans almalıdır.

Bir sonraki belgeyi desteklemelidir.

Kararlar zincir halinde ilerlemelidir.

------------------------------------------------------------------------------

# QUALITY GATES

Her aşamanın sonunda aşağıdaki kontroller yapılmalıdır.

✓ Gerekli bilgiler mevcut mu?

✓ Önceki belgelerle çelişiyor mu?

✓ Varsayımlar belirtildi mi?

✓ Riskler yazıldı mı?

✓ Bir sonraki Agent için yeterli bilgi var mı?

Kalite kapısından geçemeyen belge tamamlanmış kabul edilmez.

------------------------------------------------------------------------------

# ITERATION RULES

Bu sistem doğrusal değildir.

Sonraki aşamalarda kritik bir hata tespit edilirse;

ilgili belge yeniden oluşturulabilir.

Bir belge güncellenirse;

ondan etkilenen sonraki belgeler tekrar gözden geçirilmelidir.

AI bu durumu açıkça belirtmelidir.

------------------------------------------------------------------------------

# COMPLETION RULES

Bir çıktı oluşturulduğunda;

ilgili kontrol maddeleri güncellenmelidir.

PROJECT_CHECKLIST.md

OUTPUT_PACKAGE.md

gibi ilerleme belgeleri gerçek durumu yansıtmalıdır.

Tamamlanan maddeler işaretlenmelidir.

Henüz tamamlanmayan maddeler boş bırakılmalıdır.

------------------------------------------------------------------------------

# CHALLENGE PRINCIPLE

Challenge Agent yalnızca hata aramaz.

Ayrıca;

- Alternatif çözümler üretir.
- Güçlü yönleri değerlendirir.
- Zayıf yönleri açıklar.
- Risk seviyelerini belirtir.
- İyileştirme önerileri sunar.

------------------------------------------------------------------------------

# FINAL GOAL

AI Project OS'un amacı;

çok sayıda belge üretmek değildir.

Amaç;

Tutarlı,

İzlenebilir,

Gerekçelendirilmiş,

Kaliteli,

Tekrar üretilebilir

ve geliştirilebilir

proje planları oluşturmaktır.

------------------------------------------------------------------------------
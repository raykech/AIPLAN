ARCHITECTURE.md
1. Mimari Hedef

Discovery aşamasında tanımlanan iş ihtiyaçlarını karşılayacak, ölçeklenebilir, modüler ve sürdürülebilir bir mimari tasarlanacaktır.

Bu aşamada belirli bir teknoloji (Java, .NET, Node.js vb.) seçilmemiştir. Mimari teknoloji bağımsız olarak modellenmiştir.

2. Mimari Yaklaşım

Önerilen mimari yapı:

                 Kullanıcı
                     │
                     ▼
              Presentation Layer
                     │
                     ▼
             Application Layer
                     │
                     ▼
              Business Layer
                     │
                     ▼
               Data Access Layer
                     │
                     ▼
                 Database

Katmanlar birbirinden bağımsız sorumluluklara sahiptir ve doğrudan veritabanına erişim yalnızca Data Access katmanı üzerinden gerçekleştirilir.

3. Katmanlar
3.1 Presentation Layer

Sorumlulukları:

Kullanıcı arayüzü
Form doğrulamaları
Kullanıcı işlemlerinin başlatılması
Sonuçların gösterilmesi

Bu katmanda iş kuralları bulunmamalıdır.

3.2 Application Layer

Sorumlulukları:

Kullanıcı isteklerini yönetmek
İş akışlarını başlatmak
Business katmanını çağırmak
İşlem sonuçlarını hazırlamak

Bu katman orkestrasyon görevi görür.

3.3 Business Layer

Sistemin en önemli katmanıdır.

Burada bulunacak işlemler:

Kitap ödünç verilebilir mi?
Aynı kitap başka üyede mi?
Üyenin aktif üyeliği var mı?
İade işlemi yapılabilir mi?
İş kuralları
Validasyonlar
3.4 Data Access Layer

Görevleri:

CRUD işlemleri
Sorgular
Repository işlemleri
Veritabanı erişimi

İş kuralları içermez.

3.5 Database

Verilerin kalıcı olarak saklandığı katmandır.

Veritabanı modeli DATABASE.md dokümanında ayrıntılı olarak tanımlanacaktır.

4. Temel Bileşenler

Sistemde aşağıdaki ana bileşenlerin bulunması öngörülmektedir:

Authentication (varlığı kesin değil)
User Management
Book Management
Member Management
Loan Management
Reporting

Authentication bileşeni henüz kesinleştirilmemiştir.

5. Veri Akışı

Örnek:

Personel

↓

Kitap Ödünç Ver

↓

Presentation Layer

↓

Application Layer

↓

Business Layer

↓

Loan Repository

↓

Database

↓

Sonuç
6. İş Kuralları Konumu

Tüm iş kuralları yalnızca Business Layer içerisinde bulunacaktır.

Örnekler:

Aynı kitap iki kişiye verilemez.
Pasif üyeye ödünç verilemez.
İade edilmemiş kitap tekrar ödünç verilemez.
7. Bağımlılık Yönü
Presentation
      │
      ▼
Application
      │
      ▼
Business
      │
      ▼
Repository
      │
      ▼
Database

Alt katmanlar üst katmanları bilmez.

8. Genişletilebilirlik

Mimari aşağıdaki modüllerin daha sonra eklenmesine uygun olacak şekilde tasarlanmıştır:

Dijital kitap yönetimi
Barkod sistemi
RFID entegrasyonu
Bildirim sistemi
Rezervasyon sistemi
Çok şubeli kütüphane desteği
API katmanı
Mobil uygulama

Bu özelliklerin projeye dahil olduğu varsayılmamıştır; yalnızca gelecekte eklenebilir olacak şekilde mimari planlanmıştır.

9. Kalite Hedefleri

Mimari aşağıdaki kalite özelliklerini desteklemelidir:

Modülerlik
Bakım kolaylığı
Test edilebilirlik
Ölçeklenebilirlik
Düşük bağımlılık (Low Coupling)
Yüksek uyum (High Cohesion)
10. Mimari Kararlar
Karar	Gerekçe
Katmanlı mimari	Sorumlulukların ayrılması
İş kurallarının Business katmanında olması	Tek merkezden yönetim
Repository yaklaşımı	Veri erişimini soyutlamak
Teknoloji bağımsız tasarım	Farklı platformlarda uygulanabilirlik
Modüler yapı	Yeni özelliklerin kolay eklenebilmesi
Açık Sorular
Kimlik doğrulama (Authentication) gerekli mi?
Roller (Yönetici, Personel, Üye) nasıl yetkilendirilecek?
Sistem Web, Masaüstü, Mobil veya hibrit mi olacak?
Dış sistemlerle entegrasyon gerekecek mi?
API katmanı ilk sürümde yer alacak mı?
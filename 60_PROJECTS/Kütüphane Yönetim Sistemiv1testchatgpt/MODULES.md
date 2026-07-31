MODULES.md
1. Amaç

Bu doküman, Kütüphane Yönetim Sistemi'nin işlevsel modüllerini, her modülün sorumluluklarını, diğer modüllerle ilişkilerini ve kapsamını tanımlar.

Bu aşamada yalnızca işlevsel modüller tanımlanır. Veritabanı tasarımı ve teknik detaylar sonraki belgelerde ele alınacaktır.

2. Modül Genel Görünümü
+------------------------------------------------------+
|                Library Management System             |
+------------------------------------------------------+
|                                                      |
|  User Management                                     |
|  Member Management                                   |
|  Book Management                                     |
|  Loan Management                                     |
|  Reporting                                           |
|  Configuration (Opsiyonel)                           |
|                                                      |
+------------------------------------------------------+
3. Modül Detayları
3.1 User Management
Amaç

Sistemi kullanan personel ve yöneticilerin yönetimi.

Sorumluluklar
Kullanıcı oluşturma
Kullanıcı güncelleme
Kullanıcı silme
Kullanıcı listeleme
Rol atama (varsa)
Kullanıcı durumu yönetimi
Diğer Modüllerle İlişkisi
Authentication (varsa)
Reporting
Bağımlılık

Bağımsız çalışabilir.

3.2 Member Management
Amaç

Kütüphane üyelerinin yönetimi.

Sorumluluklar
Üye oluşturma
Üye güncelleme
Üye silme
Üye arama
Üye detay görüntüleme
Üyelik durumu yönetimi
Kullanılan Bilgiler
Kimlik bilgileri
İletişim bilgileri
Üyelik durumu
İlişkiler
Loan Management
Reporting
3.3 Book Management
Amaç

Kitap envanterinin yönetimi.

Sorumluluklar
Kitap ekleme
Kitap güncelleme
Kitap silme
Kitap arama
Kitap detay görüntüleme
Kitap durumunu güncelleme
Yönetilecek Bilgiler
Kitap adı
ISBN
Yazar
Yayın bilgisi
Kategori
Durum
İlişkiler
Loan Management
Reporting
3.4 Loan Management
Amaç

Ödünç alma ve iade süreçlerinin yönetimi.

Sorumluluklar
Kitap ödünç verme
Kitap iade alma
Aktif ödünçleri listeleme
Geciken kitapları listeleme
Üye geçmişini görüntüleme
İş Kuralları

Business Layer tarafından uygulanacaktır.

Örneğin;

Aynı kitap aynı anda iki üyeye verilemez.
Pasif üyeye ödünç verilmez.
İade edilmemiş kitap yeniden ödünç verilemez.
İlişkiler

Book Management

↓

Member Management

↓

Reporting

3.5 Reporting
Amaç

Yöneticilere sistem hakkında özet bilgiler sunmak.

Muhtemel Raporlar
Kitap sayısı
Aktif üyeler
Pasif üyeler
Ödünç verilen kitaplar
Geciken kitaplar
En çok ödünç alınan kitaplar
En aktif üyeler

Bu raporların tamamı kesinleşmemiştir.

3.6 Configuration (Opsiyonel)

Discovery aşamasında istenmediği için zorunlu modül değildir.

İleride eklenebilir.

Örnekler:

Sistem ayarları
Ceza politikası
Ödünç süresi
Maksimum kitap limiti
4. Modüller Arası İlişki
                 User

                  │

                  ▼

      +-----------------------+

      | Presentation Layer    |

      +-----------------------+

                  │

                  ▼

      +-----------------------+

      | User Management       |

      | Member Management     |

      | Book Management       |

      | Loan Management       |

      | Reporting             |

      +-----------------------+

                  │

                  ▼

          Business Layer

                  │

                  ▼

            Database Layer
5. Modül Bağımlılıkları
Modül	Bağımlı Olduğu Modüller
User Management	Yok
Member Management	Yok
Book Management	Yok
Loan Management	Member Management, Book Management
Reporting	Tüm modüller
6. Öncelik Sırası
Öncelik	Modül
Yüksek	Member Management
Yüksek	Book Management
Yüksek	Loan Management
Orta	Reporting
Düşük	Configuration
7. Gelecekte Eklenebilecek Modüller

Bu modüller mevcut kapsamda değildir.

Barkod Yönetimi
RFID Yönetimi
Dijital Kitap Yönetimi
Rezervasyon Sistemi
Bildirim Sistemi
Mobil Servisler
REST API
Çok Şubeli Yönetim
8. Modül Tasarım Kararları
Karar	Gerekçe
Üye ve kullanıcı yönetiminin ayrılması	Personel ile kütüphane üyelerinin farklı sorumlulukları vardır.
Ödünç işlemlerinin ayrı modül olması	İş kurallarının tek merkezde toplanmasını sağlar.
Raporlama modülünün bağımsız olması	Yeni raporların mevcut modülleri etkilemeden eklenebilmesini sağlar.
Configuration modülünün opsiyonel tutulması	İlk sürümde gerekmeyebilir, ancak ileride sistem ayarlarının merkezi yönetimine olanak tanır.
Açık Sorular
Kullanıcı (Personel) yönetimi ilk sürümde gerekli mi, yoksa yalnızca tek yönetici hesabı mı olacak?
Kitapların fiziksel kopyaları ayrı ayrı takip edilecek mi, yoksa her kitap tek kayıt olarak mı tutulacak?
Bir üyenin aynı anda alabileceği maksimum kitap sayısı olacak mı?
Ödünç süresi sabit mi olacak, kategoriye göre değişebilecek mi?
Raporlar yalnızca ekranda mı görüntülenecek, yoksa PDF/Excel olarak dışa aktarılabilecek mi?
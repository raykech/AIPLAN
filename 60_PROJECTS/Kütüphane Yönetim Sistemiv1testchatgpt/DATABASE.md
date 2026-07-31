DATABASE.md

1. Amaç

Bu doküman, Kütüphane Yönetim Sistemi'nin mantıksal veri modelini tanımlar.

Bu aşamada;

veri varlıkları (entities),
alanlar (fields),
ilişkiler,
birincil anahtarlar (Primary Keys),
yabancı anahtarlar (Foreign Keys),
veri bütünlüğü kuralları

tanımlanır.

Veritabanı teknolojisi (PostgreSQL, MySQL, SQL Server vb.) bu aşamada bilinçli olarak seçilmemiştir.

2. Veri Modeli

Sistemde şu temel varlıklar belirlenmiştir:

User
Member
Book
Loan
Category
Author
Publisher

Bu model, mevcut gereksinimleri karşılayacak minimum mantıksal yapıyı temsil eder.

3. Entity Tanımları
3.1 User
Amaç

Sistemi kullanan personel veya yöneticileri temsil eder.

Alan	Tip	Açıklama
Id	PK	Benzersiz kimlik
FirstName	String	Ad
LastName	String	Soyad
Username	String	Kullanıcı adı
PasswordHash	String	Şifre özeti
Status	Boolean	Aktif/Pasif
CreatedAt	DateTime	Oluşturma tarihi
3.2 Member
Amaç

Kütüphane üyelerini temsil eder.

Alan	Tip
Id	PK
FirstName	String
LastName	String
Email	String
Phone	String
Address	String
MembershipDate	Date
Status	Boolean
3.3 Author
Alan	Tip
Id	PK
Name	String
Biography	Text (Opsiyonel)
3.4 Publisher
Alan	Tip
Id	PK
Name	String
Address	String (Opsiyonel)
3.5 Category
Alan	Tip
Id	PK
Name	String
Description	String
3.6 Book
Amaç

Kütüphane envanterindeki kitap kayıtlarını temsil eder.

Alan	Tip
Id	PK
Title	String
ISBN	String
PublishYear	Integer
CategoryId	FK
AuthorId	FK
PublisherId	FK
Status	Enum
CreatedAt	DateTime
3.7 Loan
Amaç

Ödünç alma işlemlerini temsil eder.

Alan	Tip
Id	PK
MemberId	FK
BookId	FK
LoanDate	Date
DueDate	Date
ReturnDate	Date (Nullable)
Status	Enum
4. Entity İlişkileri
Author
   │
   │1
   │
   └───────────────∞
                   Book
                     │
                     │∞
                     │
Category ────────────┘

Publisher ───────────┘

Book
 │
 │1
 │
 └──────────────∞ Loan ∞──────────────1 Member
5. Cardinality
İlişki	Cardinality
Author → Book	1 : N
Category → Book	1 : N
Publisher → Book	1 : N
Member → Loan	1 : N
Book → Loan	1 : N
6. Veri Bütünlüğü Kuralları
Member
Silinmeden önce aktif ödünçleri kontrol edilmelidir.
Pasif üyeye yeni ödünç oluşturulmamalıdır.
Book
ISBN benzersiz olmalıdır. (Tek fiziksel kopya modeli varsayılırsa; bkz. Açık Sorular.)
Silinmeden önce aktif ödünç bulunmamalıdır.
Kitap durumu Business Layer tarafından yönetilmelidir.
Loan
ReturnDate boş olabilir.
Aynı kitap aktif olarak yalnızca bir ödünç işleminde bulunabilir.
DueDate, LoanDate'den önce olamaz.
User
Username benzersiz olmalıdır.
Şifre düz metin olarak saklanmamalıdır.
7. İndeks Önerileri
Tablo	Alan
Book	ISBN
Book	Title
Member	Email
Member	LastName
Loan	MemberId
Loan	BookId
Loan	Status
8. Silme Stratejisi

Bu aşamada silme stratejisi kesinleştirilmemiştir.

Olası yaklaşımlar:

Soft Delete
Hard Delete

Karar sonraki analiz sonucunda verilmelidir.

9. Gelecekte Eklenebilecek Entity'ler

Şu an kapsam dışıdır.

Reservation
Fine
Notification
Branch
BookCopy
Shelf
Language
BookImage
AuditLog
10. ER Özeti
User

Member -------- Loan -------- Book

                     │
             ┌───────┼────────┐
             │       │        │
        Author   Category  Publisher
11. Tasarım Kararları
Karar	Gerekçe
Author ayrı tablo	Aynı yazarın birden fazla kitabını tekrar eden veri oluşturmadan yönetebilmek.
Category ayrı tablo	Esnek kategori yönetimi sağlamak.
Publisher ayrı tablo	Yayınevi bilgilerinin merkezi yönetimi.
Loan tablosunun ayrı tutulması	Ödünç geçmişinin korunması ve raporlama yapılabilmesi.
User ile Member ayrımı	Sistem kullanıcıları ile kütüphane üyelerinin farklı sorumluluklara sahip olması.
Açık Sorular
Aynı kitabın birden fazla fiziksel kopyası olacak mı? Eğer olacaksa BookCopy tablosu gerekecektir.
Bir kitabın birden fazla yazarı olabilir mi? Gerekirse BookAuthor ara tablosu tasarlanmalıdır.
Kategoriler hiyerarşik (alt kategori/üst kategori) olacak mı?
Ceza (Fine) kayıtları ayrı tabloda mı tutulacak?
Silme işlemleri Soft Delete mi, Hard Delete mi olacak?
ISBN zorunlu olacak mı? Bazı eski eserlerde ISBN bulunmayabilir.
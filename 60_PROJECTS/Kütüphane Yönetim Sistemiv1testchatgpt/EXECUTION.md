EXECUTION.md
1. Amaç

Bu doküman, Kütüphane Yönetim Sistemi'nin geliştirme sürecini tanımlar.

Amaç;

geliştirme sırasını belirlemek,
modüller arasındaki bağımlılıkları yönetmek,
test süreçlerini planlamak,
teslim edilebilir (incremental) sürümler oluşturmaktır.

Bu belge teknoloji bağımsız hazırlanmıştır.

2. Geliştirme Stratejisi

Proje aşamalı (Incremental Development) yaklaşımı ile geliştirilecektir.

Her aşama çalışır durumda teslim edilebilir olacaktır.

Her yeni modül önceki modüllerin üzerine inşa edilir.

3. Fazlar (Phases)
Phase 1 — Proje Altyapısı
Amaç

Temel proje iskeletinin oluşturulması.

Yapılacaklar
Proje oluşturma
Katmanların oluşturulması
Ortak modeller
Ortak hata yönetimi
Ortak yapılandırmalar
Dependency yönetimi
Çıktılar
Çalışan proje iskeleti
Katmanlı mimari
Ortak yapı
Phase 2 — User Management
Amaç

Sistem kullanıcılarının yönetimi.

İşler
Kullanıcı CRUD
Kullanıcı doğrulama
Kullanıcı listeleme
Durum yönetimi
Bağımlılık

Phase 1

Phase 3 — Member Management
Amaç

Üye yönetiminin tamamlanması.

İşler
Üye oluşturma
Güncelleme
Silme
Listeleme
Arama
Çıktılar

Tam çalışan üye yönetimi.

Phase 4 — Book Management
Amaç

Kitap yönetiminin geliştirilmesi.

İşler
Kitap ekleme
Güncelleme
Silme
Arama
Kategori yönetimi
Yazar yönetimi
Yayınevi yönetimi
Phase 5 — Loan Management
Amaç

Ödünç alma süreçlerinin tamamlanması.

İşler
Kitap ödünç verme
İade alma
Aktif ödünçler
Gecikenler
Geçmiş işlemler

Bu faz sistemin en kritik bölümüdür.

Phase 6 — Reporting
İşler
Genel istatistikler
Aktif üyeler
Geciken kitaplar
Kitap raporları
Ödünç raporları
Phase 7 — Stabilizasyon
İşler
Bug düzeltmeleri
Performans iyileştirmeleri
Refactoring
Dokümantasyon güncellemeleri
Son testler
4. Modül Bağımlılıkları
Infrastructure

↓

User

↓

Member

↓

Book

↓

Loan

↓

Reporting

Loan modülü, Member ve Book modülleri tamamlanmadan geliştirilemez.

5. Milestone Planı
Milestone	Teslim İçeriği
M1	Proje iskeleti
M2	User Management
M3	Member Management
M4	Book Management
M5	Loan Management
M6	Reporting
M7	Final Release
6. Test Stratejisi

Her faz sonunda aşağıdaki testler uygulanmalıdır.

Unit Test

Her Business kuralı test edilmelidir.

Örnek:

Aynı kitap iki kez ödünç verilemez.
Pasif üyeye ödünç verilemez.
İade edilen kitap tekrar ödünç verilebilir.
Integration Test

Test edilecek ilişkiler:

Member ↔ Loan
Book ↔ Loan
Category ↔ Book
Author ↔ Book
System Test

Tam iş akışları test edilir.

Örnek senaryo:

Üye oluştur

↓

Kitap oluştur

↓

Kitabı ödünç ver

↓

İade et

↓

Tekrar ödünç ver

↓

Rapor oluştur
Regression Test

Yeni özellikler mevcut işlevleri bozmamalıdır.

7. Risk Yönetimi
Risk	Önlem
İş kurallarının değişmesi	Business Layer'ın merkezi yapıda tutulması
Veri tutarsızlığı	Foreign Key ve doğrulama kuralları
Modüller arası bağımlılık	Katmanlı mimari ve modüler geliştirme
Performans sorunları	İndeksleme ve sorgu optimizasyonu
Kapsam genişlemesi	Modüler tasarım sayesinde kontrollü genişleme
8. Kalite Kontrol

Her faz sonunda aşağıdaki kontroller yapılmalıdır:

Kod standartlarına uygunluk
Katman ihlali kontrolü
Kod tekrarının kontrolü
Test kapsamı kontrolü
Dokümantasyon güncelliği
9. Teslim Kriterleri

Bir faz tamamlanmış sayılabilmesi için:

İlgili modül geliştirilmiş olmalıdır.
Unit testleri başarılı olmalıdır.
Integration testleri başarılı olmalıdır.
Kritik hata bulunmamalıdır.
Dokümantasyon güncellenmiş olmalıdır.
10. Gelecek Sürümler

İlk sürüm sonrasında değerlendirilebilecek geliştirmeler:

Barkod entegrasyonu
RFID desteği
Rezervasyon sistemi
Ceza yönetimi
Bildirim sistemi
REST API
Mobil uygulama
Çok şubeli yönetim

Bu özellikler mevcut sürüm kapsamına dahil edilmemiştir.

11. Açık Sorular
İlk sürüm için hedef kullanıcı sayısı nedir?
Proje tek ekip tarafından mı geliştirilecek, yoksa birden fazla geliştirici eş zamanlı çalışacak mı?
Sürekli entegrasyon (CI) ve sürekli dağıtım (CD) süreci planlanıyor mu?
Test otomasyonu zorunlu olacak mı?
İlk sürümde raporlama kapsamı ne kadar geniş olacak?
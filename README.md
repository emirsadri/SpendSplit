<div align="center">

# 💸 SpendSplit

### Ortak harcamaları kaydet. Paylaşımı kolaylaştır.

Arkadaşlar, ev arkadaşları, aileler ve ekipler için ortak harcama yönetimi.

<br>

![Durum](https://img.shields.io/badge/durum-geliştirme%20aşamasında-orange)
![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-REST%20API-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript-3178C6?logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-veritabanı-4169E1?logo=postgresql&logoColor=white)

</div>

---

## 📖 Proje hakkında

SpendSplit, ortak harcama yapan kişilerin masraflarını tek bir yerde takip etmesine yardımcı olacak bir web uygulamasıdır.

Bir grup harcama kaydı oluşturabilir, masrafı katılımcılar arasında paylaştırabilir ve grup üyelerinin güncel borç/alacak durumunu görebilir.

> 🚧 **Proje geliştirme aşamasında.** Özellikler aşamalı olarak eklenecektir.

## ✨ Planlanan özellikler

| Özellik | Açıklama |
|---|---|
| 👤 Kullanıcı hesabı | Kullanıcı adı ve şifreyle kayıt ve giriş |
| 👥 Gruplar | Ortak harcamalar için grup oluşturma ve üyeleri yönetme |
| 🧾 Harcamalar | Harcama ekleme, listeleme ve detaylarını görüntüleme |
| ⚖️ Paylaştırma | Tutarı eşit veya yüzdeye göre bölüştürme |
| 💰 Bakiye takibi | Grup üyelerinin borç ve alacak durumunu görme |
| 🤝 Borç kapatma | Üyeler arasındaki ödemeleri kaydetme |
| 🔎 Filtreleme | Tarih, kategori ve ödeyen kişiye göre arama |
| 📊 Analiz | Toplam harcama ve kategori/kişi bazlı özetler |
| 📄 PDF raporu | Seçilen filtrelere göre rapor indirme |
| 📷 Fiş ekleme | Harcamaya isteğe bağlı fiş fotoğrafı ekleme |

## 🧰 Teknoloji planı

| Alan | Teknoloji |
|---|---|
| Backend | Java 21, Spring Boot |
| REST API | Spring Web |
| Veri erişimi | Spring Data JPA / Hibernate |
| Güvenlik | Spring Security |
| Veritabanı | PostgreSQL |
| Şema yönetimi | Flyway |
| API dokümantasyonu | OpenAPI / Swagger |
| Frontend | React, TypeScript, Vite |
| Yerel veritabanı | Docker Compose |

## 🏗️ Proje yapısı

```text
SpendSplit/
├── backend/                 # Spring Boot REST API
│   └── src/
│       ├── main/
│       │   ├── java/        # Backend kaynak kodları
│       │   └── resources/   # Uygulama ayarları ve migration dosyaları
│       └── test/            # Backend testleri
├── frontend/                # React + TypeScript web uygulaması
│   └── src/
│       ├── components/      # Ortak arayüz bileşenleri
│       ├── features/        # Özellik bazlı ekran ve bileşenler
│       ├── services/        # Backend API istekleri
│       └── styles/          # Stil dosyaları
├── data/                    # Yerel dosyalar (fiş görselleri Git dışında tutulur)`n├── docs/                    # Proje dokümanları`n├── docker-compose.yml       # Yerel geliştirme servisleri
├── README.md
└── .gitignore

## 📁 Dosya saklama

Yerel geliştirmede fiş görselleri data/receipts/ altında tutulabilir. Bu dizindeki yüklenen dosyalar .gitignore ile GitHub dışında bırakılır. PDF raporları indirme isteği sırasında üretilir; kalıcı saklama gerektirmez. Proje notları ve diyagramlar docs/ altında tutulur.


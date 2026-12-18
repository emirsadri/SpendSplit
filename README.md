<div align="center">

# 💸 SpendSplit

### Ortak harcamaları kaydet. Paylaşımı kolaylaştır.

Arkadaşlar, ev arkadaşları, aileler ve ekipler için ortak harcama yönetim platformu.

![Durum](https://img.shields.io/badge/Durum-Geliştirme%20Aşamasında-orange)
![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-REST%20API-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

</div>

---

## 📖 Proje hakkında

SpendSplit, ortak harcama yapan kişilerin masraflarını kaydetmesini, katılımcılar arasında paylaştırmasını ve borç/alacak durumlarını takip etmesini sağlayacak bir web uygulamasıdır.

Kullanıcılar grup oluşturabilecek, harcamaları görüntüleyebilecek, borç kapatma ödemelerini kaydedebilecek ve seçtikleri tarih aralığı için PDF raporu indirebilecektir.

> 🚧 **Proje geliştirme aşamasındadır.** Özellikler aşamalı olarak geliştirilecektir.

---

## 💡 Harcama paylaşımı örneği

Emir, Eda ve Furkan ortak bir harcama yapıyor. Toplam 900,00 TL tutarındaki ödemeyi Emir gerçekleştiriyor.

Harcama üç katılımcı arasında eşit paylaştırılıyor.

| Katılımcı | Ödenen Tutar | Kişi Payı | Net Bakiye | Durum |
|---|---:|---:|---:|---|
| Emir | 900,00 TL | 300,00 TL | +600,00 TL | 🟢 Alacaklı |
| Eda | 0,00 TL | 300,00 TL | -300,00 TL | 🔴 Borçlu |
| Furkan | 0,00 TL | 300,00 TL | -300,00 TL | 🔴 Borçlu |
| **Toplam** | **900,00 TL** | **900,00 TL** | **0,00 TL** | ✅ Dengeli |

### Hesaplama kuralları

| Hesaplama | Formül | Örnek |
|---|---|---|
| Kişi payı | Toplam harcama / Katılımcı sayısı | 900 / 3 = 300 TL |
| Net bakiye | Ödenen tutar − Kişi payı | 900 − 300 = +600 TL |
| Grup dengesi | Net bakiyelerin toplamı | 600 − 300 − 300 = 0 TL |

### Borç kapatma işlemi

Eda ve Furkan kendi borçlarını Emir'e öder.

| Ödeme Yapan | Ödeme Alan | Tutar |
|---|---|---:|
| Eda | Emir | 300,00 TL |
| Furkan | Emir | 300,00 TL |
| **Toplam** | | **600,00 TL** |

Ödemeler kaydedildikten sonra bakiyeler aşağıdaki gibi olur.

| Katılımcı | Önceki Bakiye | Kapatma Etkisi | Yeni Bakiye |
|---|---:|---:|---:|
| Emir | +600,00 TL | -600,00 TL | 0,00 TL |
| Eda | -300,00 TL | +300,00 TL | 0,00 TL |
| Furkan | -300,00 TL | +300,00 TL | 0,00 TL |

> **Hesaplama kontrolü:** Grup üyelerinin net bakiyeleri toplamı her zaman 0 olmalıdır. Harcama paylarının toplamı da harcama tutarına eşit olmalıdır.

---

## ✨ Planlanan özellikler

| Özellik | Açıklama |
|---|---|
| 👤 Kullanıcı hesabı | Kullanıcı adı ve şifreyle kayıt ve giriş |
| 👥 Grup yönetimi | Grup oluşturma ve üyeleri yönetme |
| 🧾 Harcama yönetimi | Harcama ekleme, düzenleme, silme ve görüntüleme |
| ⚖️ Eşit paylaşım | Harcamayı katılımcılar arasında eşit bölme |
| 📊 Yüzdeli paylaşım | Harcamayı belirlenen yüzdelere göre bölme |
| 💰 Bakiye takibi | Üyelerin net borç ve alacaklarını hesaplama |
| 🤝 Borç kapatma | Üyeler arasındaki ödemeleri kaydetme |
| 🔎 Filtreleme | Tarih, kategori ve ödeyen kişiye göre filtreleme |
| 📈 Analiz | Toplam harcama ve kategori dağılımını gösterme |
| 📄 PDF raporu | Seçilen filtrelere göre rapor indirme |
| 📷 Fiş yükleme | Harcamalara isteğe bağlı fiş fotoğrafı ekleme |

---

## 🧰 Teknoloji yığını

| Alan | Teknoloji |
|---|---|
| Programlama dili | Java 21 |
| Backend | Spring Boot |
| REST API | Spring Web |
| Güvenlik | Spring Security |
| Veri doğrulama | Bean Validation |
| Veri erişimi | Spring Data JPA / Hibernate |
| Veritabanı | PostgreSQL |
| Şema yönetimi | Flyway |
| API dokümantasyonu | OpenAPI / Swagger |
| Backend yapı aracı | Maven |
| Frontend | React |
| Frontend dili | TypeScript |
| Frontend yapı aracı | Vite |
| Arayüz stilleri | Tailwind CSS |
| Yerel servis yönetimi | Docker Compose |
| Sürüm kontrolü | Git ve GitHub |

---

## 🏗️ Proje mimarisi

```text
┌─────────────────────────────┐
│     React + TypeScript      │
│        Web arayüzü          │
└──────────────┬──────────────┘
               │ HTTP / JSON
               ▼
┌─────────────────────────────┐
│     Java + Spring Boot      │
│                             │
│  • Kullanıcı ve güvenlik    │
│  • Grup yönetimi            │
│  • Harcama paylaşımı        │
│  • Bakiye hesaplama         │
│  • Analiz ve PDF raporu     │
└──────────────┬──────────────┘
               │ Spring Data JPA
               ▼
┌─────────────────────────────┐
│         PostgreSQL          │
│     Veritabanı servisi       │
└─────────────────────────────┘
```

Backend, REST API üzerinden web arayüzüne hizmet verecektir. PostgreSQL yerel geliştirme ortamında Docker Compose ile çalıştırılacaktır.

---

## 📁 Proje yapısı

```text
SpendSplit/
├── backend/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   │   └── com/spendsplit/
│       │   │       ├── SpendSplitApplication.java
│       │   │       ├── config/
│       │   │       ├── security/
│       │   │       ├── common/
│       │   │       ├── auth/
│       │   │       ├── user/
│       │   │       ├── group/
│       │   │       ├── expense/
│       │   │       ├── settlement/
│       │   │       └── report/
│       │   └── resources/
│       │       ├── application.yml
│       │       └── db/
│       │           └── migration/
│       └── test/
│           └── java/
│
├── frontend/
│   ├── package.json
│   ├── index.html
│   ├── vite.config.ts
│   ├── tsconfig.json
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── app/
│       ├── components/
│       ├── features/
│       │   ├── auth/
│       │   ├── groups/
│       │   ├── expenses/
│       │   ├── balances/
│       │   └── reports/
│       ├── services/
│       ├── types/
│       └── styles/
│
├── data/
│   └── receipts/
├── docs/
├── docker-compose.yml
├── .gitignore
└── README.md
```

### Klasörlerin görevleri

| Klasör | Görevi |
|---|---|
| `backend/` | REST API, güvenlik ve hesaplama işlemleri |
| `frontend/` | Kullanıcının tarayıcıda gördüğü ekranlar |
| `data/receipts/` | Yerel fiş dosyalarının saklanması |
| `docs/` | Proje notları ve mimari diyagramlar |
| `backend/src/test/` | Backend otomatik testleri |
| `backend/src/main/resources/db/migration/` | Flyway veritabanı değişiklik dosyaları |

> Bu ağaç hedef proje düzenini gösterir. Dosyaların içerikleri ve özellikler geliştirme sırasında tamamlanacaktır.

---

## 🔒 Güvenlik ve dosya saklama

- Şifreler güvenli bir hash algoritmasıyla saklanacaktır.
- Kullanıcılar yalnızca üyesi oldukları gruplara erişebilecektir.
- Fiş dosyalarının türü ve boyutu doğrulanacaktır.
- Fişler yerel geliştirmede `data/receipts/` altında saklanabilecektir.
- Kullanıcıların yüklediği fişler GitHub'a gönderilmeyecektir.
- PDF raporları indirme sırasında oluşturulabilecektir.
- Para hesaplarında kuruş hassasiyeti korunacaktır.

---

## 🛠️ Geliştirme ortamı

| Araç | Kullanım amacı |
|---|---|
| JDK 21 | Java backend geliştirme |
| IntelliJ IDEA | Kod geliştirme |
| Maven | Java bağımlılık ve derleme yönetimi |
| Docker Desktop | PostgreSQL servisini çalıştırma |
| Node.js ve npm | React geliştirme araçları |
| Git | Kod geçmişini yönetme |

---

## 🚦 Geliştirme durumu

| Aşama | Durum |
|---|---|
| Proje klasör yapısı | ✅ Hazır |
| GitHub deposu | ✅ Hazır |
| Spring Boot yapılandırması | ⏳ Bekliyor |
| PostgreSQL bağlantısı | ⏳ Bekliyor |
| Kullanıcı ve grup yönetimi | ⏳ Bekliyor |
| Harcama ve paylaşım işlemleri | ⏳ Bekliyor |
| Borç ve alacak takibi | ⏳ Bekliyor |
| Analiz ve PDF raporları | ⏳ Bekliyor |
| React web arayüzü | ⏳ Bekliyor |

---

## 📄 Lisans

Henüz lisans belirlenmedi.

---

<div align="center">

**SpendSplit**

Ortak harcamalarda daha net hesaplar.

</div>
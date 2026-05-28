# 🛡️ Secure Coding Lab & Patching Practice (Formerly TicketBuy)

**Proje Türü:** Vulnerable Web Application & Remediation (Zafiyetli Uygulama ve İyileştirme)
**Odak Alanı:** Secure Code Review, White-Box Pentest, OWASP Top 10

## 🎯 Projenin Amacı ve Güvenlik Vizyonu
Bu proje, başlangıçta standart bir **Bilet Satış Platformu** olarak geliştirilmiş, ardından **Web Güvenliği** yetkinliklerimi sergilemek amacıyla bir laboratuvar ortamına dönüştürülmüştür.

Proje üzerinde iki aşamalı bir çalışma yapılmıştır:
1.  **Red Team (Saldırı):** Uygulama üzerinde SQL Injection, XSS ve IDOR gibi zafiyetler tespit edilmiştir.
2.  **Blue Team (Savunma):** Tespit edilen zafiyetler kaynak kod seviyesinde analiz edilmiş ve güvenli kodlama standartlarına (Secure Coding Principles) göre patch'lenmiştir.

---

## 🔒 Güvenlik İyileştirmeleri (Vulnerability & Patch Log)

Bu projede aşağıdaki zafiyetler tespit edilip kapatılmıştır:

| Zafiyet Türü | Tespit Edilen Nokta | Uygulanan Çözüm (Patch) |
| :--- | :--- | :--- |
| **SQL Injection (SQLi)** | Login Formu & Bilet Arama | `mysqli_query` yerine **PDO Prepared Statements** yapısına geçildi. |
| **XSS (Stored)** | Kullanıcı Yorumları | Girdiler veritabanına yazılmadan önce ve ekrana basılırken `htmlspecialchars()` fonksiyonu ile temizlendi. |
| **Broken Access Control (IDOR)** | Bilet İptal & Görüntüleme | `$_GET['id']` parametresi alınırken, biletin o anki oturum sahibine (`$_SESSION['user_id']`) ait olup olmadığı kontrolü eklendi. |
| **Sensitive Data Exposure** | Veritabanı | Şifreler düz metin (plain-text) yerine `password_hash()` (Argon2/Bcrypt) ile saklanmaya başlandı. |

---

## ⚙️ Uygulama Özellikleri (Fonksiyonel Kapsam)

Güvenlik testlerinin gerçekleştirildiği temel uygulama özellikleri:

### 👥 Rol Tabanlı Erişim Kontrolü (RBAC)
* **Ziyaretçi:** Sefer listeleme (Public Access).
* **User (Yolcu):** Kayıt olma, bilet satın alma (Sanal POS simülasyonu), PDF bilet dökümü alma.
* **Firma Admin:** Sadece kendi firma seferlerini yönetme (Segregation of Duties).
* **Süper Admin:** Tüm sistem, firma ve kupon yönetimi.

### 🛠 Teknoloji Yığını
* **Dil:** PHP (Native)
* **Veritabanı:** SQLite (Hafif mimari)
* **Container:** Docker & Docker Compose (Kolay Kurulum)

---

## 🚀 Kurulum ve Test (Docker)

Bu laboratuvarı kendi lokalinizde ayağa kaldırmak ve güvenlik testlerini incelemek için:

```bash
# 1. Depoyu Klonla
git clone [https://github.com/MustafaTalhadgn/Secure-Coding-Lab-PHP](https://github.com/MustafaTalhadgn/Secure-Coding-Lab-PHP)
cd Secure-Coding-Lab-PHP

# 2. Container’ı Başlat
docker-compose up --build -d

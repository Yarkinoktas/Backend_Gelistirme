# TaskFlow – Proje Tanıtım Dokümanı

## 1. Projenin Amacı
TaskFlow, görevlerin oluşturulup takip edilebildiği basit bir REST API'dir. Node.js ve Express.js ile geliştirilmiştir. Amaç; sunucu kurulumu, routing, middleware, CRUD işlemleri ve API testi gibi backend temellerini uygulamalı olarak göstermektir.

## 2. Kullanılan Teknolojiler
- **Node.js:** JavaScript çalışma ortamı
- **Express.js:** Web framework'ü (routing ve middleware)
- **Postman:** API testleri
- **Git / GitHub:** Sürüm kontrolü ve teslim

## 3. Proje Yapısı
| Dosya / Klasör | Görevi |
|----------------|--------|
| `server.js` | Sunucuyu başlatır, middleware ve rotaları bağlar, 404 ve hata yakalamayı içerir |
| `routes/tasks.js` | Görev CRUD endpoint'lerini barındırır |
| `middleware/logger.js` | Gelen istekleri kaydeder |
| `postman/` | Postman test koleksiyonu |
| `screenshots/` | Test ve log ekran görüntüleri |

## 4. API Endpoint'leri
Tüm görev işlemleri `/api/tasks` altında toplanmıştır.

| Metot | Adres | İşlev | Başarılı Kod |
|-------|-------|-------|--------------|
| POST | /api/tasks | Görev oluşturur | 201 |
| GET | /api/tasks | Görevleri listeler | 200 |
| GET | /api/tasks/:id | Görev detayını getirir | 200 |
| PUT | /api/tasks/:id | Görevi günceller | 200 |
| DELETE | /api/tasks/:id | Görevi siler | 200 |

Hata durumları: eksik veya geçersiz veri için `400`, bulunamayan görev ya da adres için `404`.

## 5. Görev Modeli
```json
{
  "id": 1,
  "title": "Rapor yaz",
  "description": "Haftalık rapor",
  "status": "todo",
  "createdAt": "2026-12-12T10:00:00.000Z",
  "updatedAt": "2026-12-12T10:00:00.000Z"
}
```

## 6. Logger Middleware
Gelen her isteğin zaman damgası, HTTP metodu ve adresi terminale ve `requests.log` dosyasına yazılır. Middleware, rotalardan önce tanımlandığı için tüm isteklere uygulanır.
```
[2026-12-12T10:15:30.000Z] GET /api/tasks
```

## 7. Test Süreci
Tüm endpoint'ler Postman ile test edilmiştir. Koleksiyonda 8 istek bulunur ve başarılı senaryolar (201, 200) ile hata senaryoları (400, 404) kapsanır. Testlerin tamamı başarıyla geçmiştir. Sonuç görüntüleri `screenshots/` klasöründedir.

## 8. Çalıştırma
```bash
npm install
node server.js
```
Sunucu `http://localhost:3000` adresinde çalışır.

## 9. Sınırlılıklar
Veriler bellekte tutulur, sunucu yeniden başlatıldığında sıfırlanır. İleride bir veritabanı (MongoDB, SQLite vb.) eklenebilir.

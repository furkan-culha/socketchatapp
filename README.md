# 💬 Real-Time Chat App

Socket.io kullanılarak geliştirilmiş, oda (room) tabanlı gerçek zamanlı mesajlaşma uygulaması. React tabanlı bir frontend ve Node.js/Express tabanlı bir backend'den oluşur.

## 📸 Ekran Görüntüsü

![](./socketapp.gif)


## 🚀 Özellikler

- Gerçek zamanlı mesajlaşma (Socket.io)
- Oda (room) bazlı sohbet sistemi
- Kullanıcı adı ile giriş
- Kendi mesajların ve karşı tarafın mesajlarının farklı renklerde gösterimi
- Mesaj zaman damgası
- Tailwind CSS ile responsive arayüz

## 🛠️ Kullanılan Teknolojiler

**Backend**
- Node.js
- Express
- Socket.io
- CORS
- Nodemon

**Frontend**
- React
- Socket.io-client
- Tailwind CSS

## 📁 Proje Yapısı

```
├── server/          # Backend (Express + Socket.io)
│   ├── index.js
│   └── package.json
└── client/          # Frontend (React)
    ├── src/
    └── package.json
```

## ⚙️ Kurulum

### Gereksinimler

- Node.js (v18 veya üzeri önerilir)
- npm

### 1. Repoyu klonla

```bash
git clone https://github.com/kullanici-adin/repo-adi.git
cd repo-adi
```

### 2. Backend'i kur ve çalıştır

```bash
cd server
npm install
npm start
```

Backend `http://localhost:5001` adresinde çalışmaya başlayacaktır.

### 3. Frontend'i kur ve çalıştır

Yeni bir terminalde:

```bash
cd client
npm install
npm start
```

Frontend `http://localhost:3000` adresinde açılacaktır.

## 🎮 Kullanım

1. Uygulamayı açtığında bir **kullanıcı adı** ve **oda adı** gir.
2. "CHAT!!!" butonuna tıklayarak odaya katıl.
3. Aynı oda adını kullanan başka bir kullanıcı (başka bir sekmede/tarayıcıda) ile gerçek zamanlı mesajlaşmaya başla.

## 🔌 Socket.io Events

| Event | Yön | Açıklama |
|---|---|---|
| `room` | Client → Server | Kullanıcının bir odaya katılmasını sağlar |
| `message` | Client → Server | Yeni mesaj gönderir |
| `messageReturn` | Server → Client | Odadaki diğer kullanıcılara mesajı iletir |





## 📝 Lisans

ISC
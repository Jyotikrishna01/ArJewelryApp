# AR Jewelry Virtual Try-On App 💍

एक आधुनिक AR/VR आधारित ज्वेलरी व्हर्चुअल ट्राय-ऑन अ्यापलिकेशन जेथे तुम्ही तुमचे फोटो अपलोड करून किंवा कॅमेरा वापरून रिअल-टाइममध्ये ज्वेलरी ट्राय करू शकता.

---

## 📋 Features

✅ **Photo Upload** - तुमचा फोटो अपलोड करा
✅ **Live Camera** - कॅमेरा वापरून रिअल-टाइम ट्राय-ऑन
✅ **Face Detection** - AI-powered face detection
✅ **Jewelry Try-On**:
   - Earrings (कान घड्याळ)
   - Necklace (हार)
   - Bracelet (कंकण)
   - Ring (अंगठी)
✅ **Responsive Design** - सर्व डिव्हाइसवर काम करते
✅ **Database Storage** - तुमचे favorites save करा

---

## 🛠️ Technology Stack

**Frontend:**
- React.js
- Axios (API calls)
- Face-api.js (Face Detection)
- Three.js (3D Models)
- Tailwind CSS (Styling)

**Backend:**
- ASP.NET Core 6.0+
- Entity Framework Core
- MySQL Database

**Database:**
- MySQL 8.0+

---

## 📦 Project Structure

```
ArJewelryApp/
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── PhotoUpload.jsx
│   │   │   ├── CameraFeed.jsx
│   │   │   ├── JewelryViewer.jsx
│   │   │   └── Navigation.jsx
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── TryOn.jsx
│   │   │   └── Dashboard.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   └── index.css
│   ├── package.json
│   └── vite.config.js
│
├── Backend/
│   ├── ArJewelryApp.API/
│   │   ├── Controllers/
│   │   │   ├── FaceDetectionController.cs
│   │   │   ├── JewelryController.cs
│   │   │   └── UserController.cs
│   │   ├── Models/
│   │   │   ├── User.cs
│   │   │   ├── Jewelry.cs
│   │   │   └── FaceDetectionRequest.cs
│   │   ├── Services/
│   │   │   └── FaceDetectionService.cs
│   │   ├── Data/
│   │   │   └── AppDbContext.cs
│   │   ├── appsettings.json
│   │   └── Program.cs
│   └── ArJewelryApp.API.csproj
│
├── Database/
│   └── schema.sql
│
└── README.md
```

---

## 🚀 Installation & Setup

### Prerequisites
- Node.js 16+
- .NET 6.0 SDK+
- MySQL 8.0+
- Git

### Frontend Setup

```bash
cd Frontend
npm install
npm run dev
```

Frontend runs on: `http://localhost:5173`

### Backend Setup

```bash
cd Backend/ArJewelryApp.API
dotnet restore
dotnet ef database update
dotnet run
```

Backend runs on: `http://localhost:5000`

### Database Setup

```bash
mysql -u root -p < Database/schema.sql
```

---

## 📱 Usage

1. **Home Page** - अ्यापला होम पेजवर आपले स्वागत आहे
2. **Photo Upload** - अपना फोटो चुनें या ड्रैग करें
3. **Live Camera** - कैमरा खोलें
4. **Select Jewelry** - अपनी पसंद की ज्वेलरी चुनें
5. **Try & Save** - ट्राई करें और अपने पसंद के डिज़ाइन सेव करें

---

## 🔧 API Endpoints

```
POST   /api/face-detection/detect        - Face detect करा
GET    /api/jewelry/list                 - सर्व jewelry list करा
POST   /api/jewelry/save-favorite        - Favorite save करा
GET    /api/user/profile                 - User profile मिळवा
```

---

## 📸 Screenshots

(Screenshots येथे जोडायचे आहेत)

---

## 🤝 Contributing

Pull requests welcome! कृपया मुख्य मार्गदर्शन follow करा.

---

## 📄 License

MIT License - मुक्त वापरण्यासाठी

---

## 📞 Support

समस्या असल्यास GitHub Issues वर message करा.

---

**Happy Jewelry Try-On! 💍✨**

<p align="center">
  <img src="https://img.shields.io/badge/Project-LogEthix-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/github/license/Manan-78581/LogEthix?style=for-the-badge" />
</p>

<h1 align="center">🛡️ LogEthix</h1>

<p align="center">
  <b>Advanced Keylogger System with User Behavior Analytics</b><br/>
  A full-stack keylogging system that captures keystrokes, user metadata, and device info in real-time using Node.js and MongoDB.
</p>

---

## 🧩 Features

- 🔐 **Keystroke Logging** — Capture all key events with timestamp and keycode.
- 🌍 **IP & Location Tracking** — Detects public IP, city, and country.
- 💻 **Device Fingerprinting** — Logs browser and OS info.
- ⏱️ **Timestamped Records** — All logs are stored with ISO timestamp.
- 💾 **MongoDB Integration** — Persist logs with location/device/session data.
- 🗑️ **Data Cleanup Tools** — Optional TTL indexing & delete-by-date features.
- 🔐 **Secure Architecture** — Rate-limiting & validation included.

---
## 🌐 Live Architecture


```mermaid
flowchart TD

  %% 🎯 Frontend Layer
  A1[User Login Form] --> A2[Capture Keystrokes via script.js]
  A2 --> A3[Send Data via Fetch API]

  %% 🛠️ Backend Layer
  A3 --> B1[Express.js Server Entry Point]
  B1 --> B2[Format Keystrokes - formatKeystrokes]
  B2 --> B3[Extract IP and Device Info]
  B3 --> B4[GeoIP Lookup using geoip-lite]
  B4 --> B5[Save Data to MongoDB]

  %% 🗄️ Database Layer
  B5 --> C1[KeystrokeLog Collection in MongoDB]

  %% Future Scope (Optional)
  C1 --> D1[Admin_Dashboard_Analytics_Planned]

  %% Style Groups
  classDef frontend fill:#42A5F5,color:#fff,stroke:#1E88E5;
  classDef backend fill:#66BB6A,color:#fff,stroke:#388E3C;
  classDef database fill:#FFA726,color:#fff,stroke:#F57C00;
  class A1,A2,A3 frontend;
  class B1,B2,B3,B4,B5 backend;
  class C1 database;

  ```
---

## 📂 Project Structure

```
LogEthix/
├── backend/
│   ├── models/
│   │   └── KeystrokeLog.js
│   ├── routes/
│   │   └── log.js
│   └── services/
│       └── keystrokeProcessor.js
├── public/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── .env
├── package.json
└── server.js
```

## 🛠️ Installation & Setup
1. Clone the repository
```
git clone https://github.com/Manan-78581/LogEthix.git
cd LogEthix
```
2. Install dependencies
```
npm install
```
3. Create .env file
```
MONGO_URI=mongodb://localhost:27017/logethix
PORT=3000
```
4. Run the server
```
node server.js
The server will start on http://localhost:3000
```

## 🧪 How It Works

```mermaid
flowchart TD
    A[User Opens Login Form] --> B[Keystrokes Recorded via script.js]
    B --> C[On Form Submit]
    C --> D[Format Keystrokes with Timestamps]
    D --> E[Capture IP Address & User-Agent]
    E --> F[Get Geo Location using geoip-lite]
    F --> G[Save to MongoDB KeystrokeLog Collection]
```

## 🛡️ Technologies Used

- **Node.js** – JavaScript runtime for backend
- **Express.js** – Web framework for Node.js
- **MongoDB** – NoSQL database for storing logs
- **Mongoose** – ODM for MongoDB
- **geoip-lite** – Lightweight IP geolocation
- **useragent** – Parses browser and OS info
- **dotenv** – Loads environment variables
- **Vanilla JavaScript, HTML & CSS** – Frontend form and keystroke capture

--- 

## 🔮 Future Enhancements
- Admin dashboard with login and analytics
- Downloadable CSV logs
- Email alerts on activity
- Pagination and log search API
- Rate limiting and bot detection
- Redis-based message queue for async logging

---

## 📸 Screenshots

![image](https://github.com/user-attachments/assets/f9e8b215-946d-473d-8e16-93dacd2205b7)


---

## 📄 License
This project is open-source and licensed under the MIT License.

---

## ✨ Acknowledgements
Project ideation, development, and architecture by **Manan Kathuria**. 

---

## 🙋‍♂️ Author
Made with 🖤 by Manan Kathuria
    
```


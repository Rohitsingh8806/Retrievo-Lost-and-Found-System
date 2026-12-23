# 🎓 RETRIVO

A full-stack Lost & Found Management System developed for university campuses. The platform helps students report lost items, upload found items, search listings, and claim belongings efficiently.

---

# 📌 Project Overview

RETRIVO is designed to digitize the traditional lost-and-found process inside a university campus.

Instead of depending on manual notices or WhatsApp groups, users can:

- Report lost items
- Upload found items
- Search items easily
- Claim belongings
- Manage authentication securely

The project uses a Node.js + Express backend with MongoDB database integration.

---

# 🚀 Features

| Feature | Description |
|---|---|
| User Authentication | Mandatory Phone Number + Password Login |
| Lost Item Reporting | Users can upload lost item details |
| Found Item Upload | Users can upload found items |
| Claim Request System | Users can claim matched items |
| Dashboard | Manage user activities |
| MongoDB Database | Stores users and item information |
| REST APIs | Backend APIs using Express.js |
| Responsive UI | Simple and user-friendly interface |
| Search Functionality | Search lost/found items |
| Notification Pages | Notification-related UI pages |

---

# 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JWT Authentication |
| API Testing | Postman |
| Version Control | Git & GitHub |
| Environment Variables | dotenv |

---

# 📂 Complete Project Structure

```bash
RETRIVO/
│
├── lost-found-backend/
│   ├── models/
│   │   ├── item.js
│   │   └── user.js
│   │
│   ├── routes/
│   │   ├── auth.js
│   │   ├── claims.js
│   │   └── items.js
│   │
│   ├── utils/
│   │
│   ├── .env
│   ├── server.js
│   └── node_modules/
│
├── .gitignore
├── dashboard.html
├── index.html
├── lost_item_found2.html
├── srm.png
├── notification2.html
├── package-lock.json
├── package.json
├── project documentation.pdf
├── PBL-3 END TERM FINAL.pptx
├── profile.html
├── README.md
├── search_matching_result.html
└── signup.html
```

---

# 📖 File Explanation

## 🔹 Backend Folder

### `lost-found-backend/`

Contains the complete backend logic of the project.

---

## 🔹 Models Folder

### `models/item.js`

Defines the MongoDB schema for lost and found items.

Purpose:

- Stores item information
- Saves item name, description, category, image, status, etc.

---

### `models/user.js`

Defines the MongoDB schema for users.

Purpose:

- Stores user authentication details
- Saves email, password, username, etc.

---

## 🔹 Routes Folder

### `routes/auth.js`

Handles authentication APIs.

Functions:

- User Signup with Phone Number and Password
- Mandatory User Login using Phone Number and Password
- JWT Token generation

---

### `routes/claims.js`

Handles item claiming functionality.

Functions:

- Submit claim requests
- Manage claimed items

---

### `routes/items.js`

Handles item-related APIs.

Functions:

- Add lost item
- Add found item
- Fetch all items
- Search items

---

## 🔹 Utility Folder

### `utils/`

Contains reusable helper functions and utility logic.

---

## 🔹 Important Backend Files

### `.env`

Stores secret environment variables.

Example:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=3000
```

---

### `server.js`

Main backend entry point.

Responsibilities:

- Connects MongoDB
- Starts Express server
- Loads routes
- Handles middleware

---

# 🌐 Frontend Files Explanation

| File Name | Purpose |
|---|---|
| `index.html` | Login page of the application |
| `signup.html` | User registration page |
| `dashboard.html` | Main dashboard after login |
| `profile.html` | User profile page |
| `notification2.html` | Notifications UI |
| `lost_item_found2.html` | Upload lost/found item page |
| `search_matching_result.html` | Search and matching results page |
| `srm.png` | Image/logo asset |

---

# ⚙️ Installation & Setup Guide

## 1️⃣ Clone Repository

```bash
git clone <YOUR_REPOSITORY_URL>
```

---

## 2️⃣ Navigate Into Project Folder

```bash
cd RETRIVO
```

---

## 3️⃣ Install Dependencies

```bash
npm install
```

If backend dependencies are inside backend folder:

```bash
cd lost-found-backend
npm install
```

---

# ▶️ Run the Project

## Start Backend Server

```bash
node server.js
```

OR

```bash
npm start
```

---

# ✅ Expected Terminal Output

```bash
MongoDB Connected Successfully
Server listening on port 3000
```

---

# 🔐 Authentication Flow

| Step | Process |
|---|---|
| 1 | User signs up |
| 2 | Password stored securely |
| 3 | User logs in |
| 4 | JWT token generated |
| 5 | Protected routes accessed |

---

# 🔄 Project Workflow

```text
User → Frontend UI → Express API → MongoDB Database
```

Detailed Flow:

1. User fills form in frontend.
2. Request goes to Express backend.
3. Backend validates data.
4. MongoDB stores/fetches data.
5. Response sent back to frontend.
6. Data displayed dynamically.

---

# 📸 Project Preview

| Page | Preview |
|---|---|
| Login Page | Add Screenshot |
| Signup Page | Add Screenshot |
| Dashboard | Add Screenshot |
| Lost/Found Upload Page | Add Screenshot |

---

# 🧪 API Testing

The APIs were tested using Postman.

Sample APIs:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/signup` | Register user |
| POST | `/login` | Login user |
| GET | `/items` | Fetch items |
| POST | `/claim` | Claim item |

---

# 🎯 Future Improvements

- AI-based item matching
- Email notifications
- Real-time chat system
- Admin dashboard
- Image recognition support
- OTP verification
- Advanced filters

---

# 👩‍💻 Author

| Name | Role |
|---|---|
| Project Team | Full Stack Development |

---

# 📄 License

This project is developed for educational and learning purposes.

---

# ⭐ Clone Repository

```bash
git clone <YOUR_REPOSITORY_URL>
```

---

# 🔗 GitHub Repository Link

<YOUR_REPOSITORY_URL>

## 🔐 Computer-Based Item Verification (Added)

RETRIVO now includes an owner-verification mechanism:

1. When a student reports a **lost item**, they create a private verification question and answer.
2. The answer is stored as a **bcrypt hash**, not plain text.
3. When somebody clicks **Claim This Item**, the backend finds the closest matching lost report using item category and name.
4. The system shows the private question but never reveals the stored answer.
5. The claimant submits an answer.
6. The backend compares the answer with the stored hash and automatically marks the claim **approved** or **rejected**.
7. A verification score is shown to the claimant.

Example:
- Private question: `What sticker is on the back of your laptop?`
- Owner answer: `NASA`
- Claimant enters `NASA` → **Verified**
- Claimant enters `Apple` → **Verification Failed**

This is a rule-based computer verification feature. It is not face recognition or AI image recognition.


## 🔍 Computer Image Similarity Verification

RETRIVO now includes a privacy-friendly image verification layer. When a student reports a lost item or a found item, the browser creates a **16×16 average perceptual hash** from the uploaded photo. The original image is not sent to the verification API for comparison; only the compact fingerprint is stored in MongoDB.

During a claim, the backend compares the found-item hash with the best matching lost-item hash using Hamming distance. The system then combines:

- **Name similarity** – checks whether the found and lost item names are similar.
- **Image similarity** – checks whether their photos have similar visual patterns.
- **Private owner answer** – confirms information only the real owner should know.

When both images are available, the default score is **20% name + 50% image + 30% private answer**. A claim is approved only when the private answer matches and the image similarity is at least **65%**. Older records without image fingerprints can still use the private-answer verification.

### Viva explanation

> “Our system does not rely only on the item name. It creates a perceptual fingerprint of the lost-item photo and the found-item photo. The backend compares these fingerprints and produces an image similarity percentage. This score is combined with the item-name match and a private question known by the owner, so the computer performs multiple checks before approving a claim.”

---

# 🤖 AI Visual Similarity Verification

RETRIVO now includes a real AI-based image comparison feature. When a user uploads an item photo, the browser runs a pretrained **MobileNetV2 convolutional neural network (CNN)** using TensorFlow.js. The network converts the photo into a numerical feature embedding representing visual characteristics such as shape, texture, edges and object appearance.

During a claim, the backend compares the lost-item and found-item embeddings using **cosine similarity**. This is different from a basic pixel or perceptual-hash comparison because the CNN learns higher-level visual features.

### Verification logic

- 20% — item-name similarity
- 50% — MobileNetV2 AI visual similarity
- 30% — private owner verification answer
- Claim approval requires the private answer to match and the AI visual similarity to be at least 65% when both AI embeddings are available.

### AI model

- Model: MobileNetV2
- Framework: TensorFlow.js
- Feature extraction: pretrained CNN embedding
- Comparison: cosine similarity
- Original images are not uploaded to the backend by this feature; the numerical embedding is stored instead.

### Viva explanation

> “Our project uses a pretrained MobileNetV2 CNN to extract visual features from the lost and found item photographs. The model converts each image into a feature vector. The backend calculates cosine similarity between these vectors. A high similarity means the two photographs have similar learned visual features. We combine this AI score with item-name matching and a private owner question to reduce false claims.”



## Updated Access Flow

RETRIVO now requires every user to log in with their registered phone number and password. Guest access has been removed from the login page.

## Administration Building Handover
After RETRIVO's computer/AI verification approves a claim, the item is marked **Ready for Handover**. The claimant must collect it at the **Administration Building – Lost & Found Desk**. The administrator verifies the claimant's identity document (Student ID, Faculty ID, Staff ID, Visitor/Government ID as applicable) and then uses the **HAND OVER ITEM** button. The claim becomes **RETURNED** and records the admin name, handover date/time, location, and verification confirmation.

# 🌐 Run RETRIVO and Open the Website

The project now serves the frontend and backend from the same Node.js server. You do **not** need to search for a separate host manually in Chrome.

1. Open the RETRIVO project folder in VS Code.
2. Open **Terminal → New Terminal**.
3. Run:

```bash
npm install
npm start
```

4. After MongoDB connects, VS Code will show a clickable line like:

```text
🌐 Open RETRIVO: http://localhost:3000
```

5. **Ctrl + Click** that `http://localhost:3000` link in the VS Code terminal. It will open RETRIVO in Chrome.

If port 3000 is already busy, the server will use the `PORT` value from `.env`; open the URL printed by VS Code.

The backend health check is available at `http://localhost:3000/api/health`.

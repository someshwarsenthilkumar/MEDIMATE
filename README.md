# MediMate — Smart Healthcare Mobile Application

> **Tagline:** *"Smarter Healthcare, Less Waiting."*  
> **Target Audience:** Modern patients, elderly users, individuals with limited mobility, and clinic administrators.  
> **Designed For:** College Innovation Competitions, Capstone Projects, and Healthcare Modernization Showcase.

---

## 🌟 Executive Summary & Innovation

**MediMate** is an end-to-end smart healthcare platform combining cross-platform mobile engineering in **Flutter**, a secure cloud persistence architecture in **Firebase (Cloud Firestore & Authentication)**, and an intelligent **AI Waiting-Time Prediction Service** built with **Python FastAPI & scikit-learn**.

### The Problem
Patients routinely endure 45 to 120 minutes of unpredictable waiting in overcrowded clinic waiting rooms. This causes distress for elderly individuals, cross-infection risks, and scheduling gridlock for hospital staff.

### The MediMate Solution
1. **Smart Hospital Discovery:** Proximity-sorted hospital locator with GPS navigation, 24/7 emergency badges, and non-diagnostic health concern triage routing.
2. **Collision-Safe Appointment Booking:** Concurrency-protected slot reservation with unique booking references (`MM-2026-XXXX`).
3. **AI Waiting-Time Prediction (Core Innovation):** Machine learning regression models trained on clinical queue velocity, doctor consultation pace, time-of-day surge curves, and emergency trauma inflows, predicting wait times with **±3.47 minutes MAE**.
4. **Google Maps Navigation:** Turn-by-turn guidance and direct deep-linking to native Google Maps navigation.
5. **Home-Visit Healthcare:** Certified visiting nurses, doctors, and physiotherapists dispatched directly to patients' homes with elderly mobility accommodations.
6. **Clinic & Admin Portal:** Real-time queue adjuster, triage dashboard, and model health monitor.

---

## 📐 System Architecture

```
┌───────────────────────────────────────────────────────────────────────┐
│                     MediMate Mobile App (Flutter)                     │
│   • Medical Blue / Teal Healthcare Design System                      │
│   • Accessible UI for Elderly / Low-Mobility Patients                 │
│   • Provider / Riverpod State Management                              │
│   • Offline-Resilient Engine with Demo & Live Firebase Toggles        │
└──────────────┬──────────────────────────────────────────┬─────────────┘
               │                                          │
       HTTPS / REST API                           gRPC / Firestore SDK
               │                                          │
┌──────────────▼───────────────────────┐   ┌──────────────▼─────────────┐
│    FastAPI Python Backend (Port 8000)│   │   Firebase Cloud Platform   │
│ • scikit-learn GradientBoosting Model│   │ • Firebase Authentication   │
│ • Inference Engine (MAE: ±3.47m)     │   │ • Cloud Firestore (10 Cols) │
│ • Queue Telemetry Controller         │   │ • Firestore Security Rules  │
│ • Firebase Admin Token Verification  │   │ • Cloud Messaging (FCM)     │
│ • Web Clinic Dashboard (/admin)      │   │ • Cloud Functions (Triggers)│
└──────────────────────────────────────┘   └────────────────────────────┘
```

---

## 🛠️ Technology Stack

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Mobile Client** | Flutter 3.47+ / Dart 3.13+ | Material 3, Google Fonts, Provider state architecture |
| **Backend API** | Python 3.10+ / FastAPI | High-performance asynchronous REST API |
| **AI / Machine Learning** | scikit-learn, NumPy, Pandas, Joblib | Gradient Boosting & Random Forest regression pipeline |
| **Primary Database** | Firebase Cloud Firestore | Document database with atomic concurrency transactions |
| **Authentication** | Firebase Authentication | Identity management with role claims (`patient`, `staff`) |
| **Push Notifications** | Firebase Cloud Messaging (FCM) | Automated delay warnings and booking confirmations |
| **Serverless Logic** | Firebase Cloud Functions | Event-driven background triggers |
| **Navigation & Maps** | Google Maps Platform | In-app interactive canvas + native navigation launcher |
| **API Testing** | Postman | Full v2.1 collection included |

---

## 🚀 Quick Evaluation Guide (Out-of-the-Box)

The application comes pre-configured with **high-fidelity simulated demo data** so evaluators, judges, and developers can test all features immediately without configuring Firebase accounts or API keys!

### Quick Demo Logins
- **Patient Role:** `patient@medimate.health` / `Password123!` (or tap **"Patient Demo"** on login screen)
- **Clinic Staff Role:** `admin@medimate.health` / `AdminPassword123!` (or tap **"Staff/Admin Demo"** on login screen)

---

## 💻 Installation & Setup

### 1. Prerequisites
- **Flutter SDK** (`>= 3.13.0`)
- **Python** (`>= 3.10`)
- **Git**
- **Android Studio** or VS Code with Flutter extension
- Google Chrome (for web evaluation)

### 2. Clone Repository
```bash
git clone https://github.com/your-username/medimate.git
cd medimate
```

### 3. Install Flutter Dependencies
```bash
flutter pub get
```

### 4. Run Flutter Mobile / Web App
- **Run on Connected Android Device or Emulator:**
  ```bash
  flutter run
  ```
- **Run on Chrome (Instant Browser Evaluation):**
  ```bash
  flutter run -d chrome
  ```
- **Run on Windows Desktop:**
  ```bash
  flutter run -d windows
  ```

---

## 🧠 Python FastAPI & AI Backend Setup

The AI waiting-time model and REST API are located in the `backend/` folder.

### 1. Install Backend Dependencies
```bash
cd backend
pip install -r requirements.txt
```

### 2. Train and Benchmark AI Models
MediMate includes an automated training and evaluation script:
```bash
python train_model.py
```
**Model Benchmark Results:**
- Baseline Linear Regression: MAE = 15.96 mins | R² = 0.8936
- Ridge Regression: MAE = 15.96 mins | R² = 0.8936
- Random Forest Regressor: MAE = 4.96 mins | R² = 0.9848
- **Gradient Boosting Regressor (Selected): MAE = ±3.47 mins | R² = 0.9937**

The best model is automatically serialized to `waiting_time_model.joblib`.

### 3. Start FastAPI Server
```bash
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```
- **Interactive OpenAPI Swagger Docs:** [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- **Clinic Web Dashboard:** [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)
- **Health Check:** [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health)

### 4. Run Backend Unit Tests
```bash
python tests/test_api.py
```

---

## 🔥 Firebase Setup Instructions

To connect your own production or development Firebase project:

1. **Create Firebase Project:**
   - Go to [Firebase Console](https://console.firebase.google.com/) and create a project named `medimate-smart-healthcare`.
   - Enable **Firebase Authentication** with **Email/Password** provider.
   - Enable **Cloud Firestore** in Production mode.

2. **Add Android App:**
   - Register package name `com.example.medimate`.
   - Download `google-services.json` and place it in `android/app/google-services.json`.

3. **Deploy Firestore Security Rules:**
   ```bash
   firebase deploy --only firestore:rules
   ```
   *(Source located in `firebase/firestore.rules`)*

4. **Deploy Composite Indexes:**
   ```bash
   firebase deploy --only firestore:indexes
   ```
   *(Source located in `firebase/firestore.indexes.json`)*

5. **Seed Firestore Collections:**
   - Download your service account key from **Project Settings > Service Accounts**.
   - Save it as `serviceAccountKey.json` in the root folder.
   - Run:
     ```bash
     python firebase/seed_firestore.py
     ```

6. **Deploy Cloud Functions (Push Notifications):**
   ```bash
   cd firebase/functions
   npm install
   firebase deploy --only functions
   ```

---

## 🗄️ Firestore Collections Architecture

The database is structured into 10 purpose-built collections adhering to least-privilege security:

1. **`users`**: Patient and staff profile records, emergency contacts, medical allergies, blood group.
2. **`hospitals`**: Facility coordinates, verified operating hours, trauma emergency unit status, services list.
3. **`doctors`**: Doctor specialties, qualifications, experience, fees, and slot availability.
4. **`appointmentSlots`**: Concurrency-managed provider consultation slots.
5. **`appointments`**: Patient booking records with unique references (`MM-2026-XXXX`) and tokens.
6. **`queueUpdates`**: Real-time queue depths, now-serving tokens, and physician consultation velocities.
7. **`waitingTimePredictions`**: Logged AI predictions, confidence intervals, and model versioning.
8. **`homeVisitProviders`**: Verified visiting nurses, physiotherapists, and elderly care providers.
9. **`homeVisitRequests`**: In-home clinical requests, patient mobility notes, and live status progression.
10. **`notifications`**: User-specific notification records and delivery statuses.

---

## 🗺️ Google Maps Integration

MediMate includes a custom cross-platform interactive canvas map that runs out-of-the-box on Web, Android, and Desktop without requiring an external Google Play Services API key.

To enable the native Google Maps Platform SDK on Android:
1. Obtain an API key from [Google Cloud Console](https://console.cloud.google.com/) with **Maps SDK for Android** and **Directions API** enabled.
2. Open `android/app/src/main/AndroidManifest.xml`.
3. Replace `AIzaSy_YOUR_GOOGLE_MAPS_API_KEY_HERE` with your actual API key:
   ```xml
   <meta-data
       android:name="com.google.android.geo.API_KEY"
       android:value="YOUR_ACTUAL_API_KEY" />
   ```

---

## 📱 Android APK Build Instructions

To build a release Android APK for distribution:
```bash
flutter build apk --release
```
The output file will be generated at:
`build/app/outputs/flutter-apk/app-release.apk`

---

## 📬 Postman API Collection

A complete Postman v2.1 collection is provided in `backend/MediMate_API.postman_collection.json`.

**Included Request Folders:**
- **AI Prediction:** `/api/v1/predict/waiting-time`, `/api/v1/predict/model-info`, `/api/v1/predict/retrain`
- **Hospitals:** `/api/v1/hospitals`, `/api/v1/hospitals/{id}`
- **Appointments:** `/api/v1/appointments`, `/api/v1/appointments/book`, `/api/v1/appointments/{id}/status`
- **Queue & Home Visits:** `/api/v1/queue/{id}/{dept}/update`, `/api/v1/home-visits/request`
- **Admin & Health:** `/health`, `/api/v1/admin/stats`

---

## 🛡️ Security & Reliability Best Practices

- **Zero Client Trust:** Administrative operations and queue updates require verified server-side claims.
- **Concurrency Locks:** Concurrency-safe slot reservation checks prevent double-booking.
- **Privacy First:** Patient health concerns and triage matches are handled without attaching unauthorized diagnostic labels.
- **No Secret Key Leakage:** `.env.example` provides placeholders only; actual API keys and Firebase service accounts are shielded from source control.

---

## 👥 Authors & College Innovation Project Notes

Developed for the College Innovation & Healthcare Modernization Showcase by senior full-stack and AI engineers.

**License:** MIT License. Free to use and extend for academic and healthcare innovation research.
